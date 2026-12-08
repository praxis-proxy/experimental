# Semantic model selection with Praxis

The same follow-up can ask for a fact or a mathematical proof. Praxis can use
the messages that came before it to select a model. The application keeps
using the Chat Completions API, and the operator controls which models can
serve each request.

By default, Praxis preserves the model the application asks for and makes no
classifier call. An administrator can enable automatic model selection for a
configured listener. That listener can use either classifier:

| Classifier | When to use it |
| --- | --- |
| **Praxis native** | The default for enabled auto-routing. A standalone Rust service runs MiniLM and returns ranked evidence over HTTP. The native run requires zero llm-d runtime components. |
| **Optional llm-d** | Select this adapter explicitly to use an existing llm-d Semantic Classifier over gRPC. Praxis applies the same model-selection policy. |

[Architecture](architecture.md) explains how both paths handle eligibility,
evidence, and backend selection.

## Video

<!-- Add the hosted walkthrough link here before opening the PR. -->

## Replay the native dashboard

The [native replay dashboard][native-ui] only needs Git, Python 3.8 or newer,
and a browser.

```sh
git clone --branch demo/native-semantic-routing --single-branch https://github.com/nerdalert/praxis-tracing.git
cd praxis-tracing/praxis-semantic-routing/native-demo
./serve.sh
```

Open <http://127.0.0.1:4184/>. Choose a scene and click **Replay request**. Watch
the classifier ranking and highlighted route, then check the backend receipt
for the model and token cap. **Reset requests** clears the ledger. Replay sends
no inference traffic.

| Replay scene | Leading label | Model received | Output cap |
| --- | --- | --- | ---: |
| Factual question · full history | MEDIUM | Qwen3-0.6B | 32 |
| Math proof · full history | REASONING | Qwen3-1.7B | 32 |
| Math proof · final message only | MEDIUM | Qwen3-0.6B | 32 |
| Streaming response | SIMPLE | Qwen3-0.6B | 8 |

The first three scenes share the final message, “For this comparison, give
me the answer.” Including the earlier induction-proof discussion changes the
ranking and the selected model. A sufficiently complex standalone question
can also qualify for the larger model. The last scene shows the first
server-sent event arriving before the terminal event.

## Reproduce the Kubernetes run

Use the [AI qualification branch][ai] for the xtask, the
[standalone classifier branch][router] for MiniLM serving, and the
[Praxis Core branch][core] to verify the gateway's resolved dependency.
The xtask checks the Core checkout against the gateway lockfile and verifies
its fixture and model artifact digests.

You need Rust and Cargo, Docker, Kind, kubectl, Python, CMake, a compatible
Protobuf compiler, and enough disk and memory for the release builds and
container images. See the [xtask prerequisites][xtask] for the supported tool
versions and exact `PROTOC` binary. Export its executable path in `PROTOC`
before running the preflight. No inference-provider credentials are needed.

From an empty working directory:

```sh
git clone --branch test/native-default-kind-qualification --single-branch https://github.com/nerdalert/ai.git
git clone --branch feat/semantic-router-trusted-pilot --single-branch https://github.com/nerdalert/praxis.git
git clone --branch feat/semantic-router-native-default --single-branch https://github.com/nerdalert/praxis-semantic-router.git
demo_root="$PWD"
cd ai

demo_xtask() {
  cargo run --locked -p xtask --no-default-features --features semantic-routing-e2e -- e2e semantic-routing "$@"
}

demo_xtask prepare-artifacts --artifact-dir "$demo_root/model-artifacts"
demo_xtask preflight --runtime --artifact-dir "$demo_root/model-artifacts"
```

The native service uses the same taxonomy data as the optional adapter.
Fetch that JSON using the fixture identity declared in the AI checkout. The
native runner verifies its digest before building the classifier image.

```sh
taxonomy_url="$(python3 - <<'PY'
import json
from pathlib import Path

pins = json.loads(Path("tests/e2e/semantic-routing/pins.json").read_text())
revision = pins["classifier"]["revision"]
base = "https://raw.githubusercontent.com/llm-d-incubation/llm-d-semantic-classifier"
print(f"{base}/{revision}/classifiers/complexity.json")
PY
)"
curl -fsSL "$taxonomy_url" -o "$demo_root/model-artifacts/complexity.json"
```

### Native classifier

```sh
demo_xtask run \
  --artifact-dir "$demo_root/model-artifacts" \
  --core-checkout "$demo_root/praxis" \
  --native-checkout "$demo_root/praxis-semantic-router" \
  --native-anchors "$demo_root/model-artifacts/complexity.json" \
  --evidence-dir "$demo_root/native-$(date -u +%Y%m%dT%H%M%SZ)"
```

The runner builds the gateway and standalone classifier, deploys two vLLM
VCR backends and receipt recorders, then checks the traffic and cleans up its
cluster and images. Review the run report, pod inventory, and classifier and
backend receipts in the evidence directory.

### Optional llm-d adapter

Run the same xtask without the native arguments. The xtask fetches the llm-d
fixture declared in its source and starts a separate cluster.

```sh
demo_xtask run \
  --artifact-dir "$demo_root/model-artifacts" \
  --core-checkout "$demo_root/praxis" \
  --evidence-dir "$demo_root/llmd-$(date -u +%Y%m%dT%H%M%SZ)"
```

Run the two modes sequentially. Each evidence directory must be new. The
optional lane also exercises configuration rollback and emergency disclosure
stop.

## What the demo verifies

Both modes passed Kubernetes traffic checks with a real classifier and
simulated generation. The native run verified explicit-model preservation,
denials before classifier disclosure, model eligibility, artifact and token
limits, controlled fallback, progressive streaming, and HTTP/1 cancellation
without backend dispatch. Native configuration rollback and deployed HTTP/2
cancellation with a healthy sibling stream remain outside the demonstrated
scope. The simulators establish routing and streaming behavior. Real model
quality, inference costs, and production authorization need separate
evaluation.

[ai]: https://github.com/nerdalert/ai/tree/test/native-default-kind-qualification
[xtask]: https://github.com/nerdalert/ai/tree/test/native-default-kind-qualification/tests/e2e/semantic-routing
[core]: https://github.com/nerdalert/praxis/tree/feat/semantic-router-trusted-pilot
[router]: https://github.com/nerdalert/praxis-semantic-router/tree/feat/semantic-router-native-default
[native-ui]: https://github.com/nerdalert/praxis-tracing/tree/demo/native-semantic-routing/praxis-semantic-routing/native-demo

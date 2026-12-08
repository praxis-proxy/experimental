# Semantic model selection with Praxis

This demo shows how Praxis can choose a model for a Chat Completions request.
When automatic selection is enabled, Praxis uses classifier evidence from the
supplied messages and selects a model from the pool the operator has approved.

<!-- markdownlint-disable-next-line MD034 -->
https://github.com/user-attachments/assets/f8e3ee45-7b06-4e6b-a949-bd80bdf5cbc2

By default, Praxis honors the application's model choice and skips
classification. Operators can enable automatic selection on a listener
and choose one of two classifier backends.

| Classifier | When to use it |
| --- | --- |
| **Praxis native** | The default for enabled auto-routing. A standalone Rust service runs MiniLM and returns ranked evidence over HTTP. The native run requires zero llm-d runtime components. |
| **Optional llm-d** | Select this adapter explicitly to use an existing llm-d Semantic Classifier over gRPC. Praxis applies the same model-selection policy. |

[Architecture](architecture.md) explains how both paths handle eligibility,
evidence, and backend selection.

## What to watch

- **Classifier ranking.** See how the supplied conversation changes the
  leading complexity label.
- **Selected route.** Follow the highlighted path to the smaller or larger
  model.
- **Backend receipt.** Check which model and output cap actually reached the
  backend. The streaming scene also shows when the first and final events
  arrived.

## Replay the native dashboard

The [native replay dashboard][native-ui] only needs Git, Python 3.8 or newer,
and a browser.

```sh
git clone --branch demo/native-semantic-routing --single-branch https://github.com/nerdalert/praxis-tracing.git
cd praxis-tracing/praxis-semantic-routing/native-demo
./serve.sh
```

1. Open <http://127.0.0.1:4184/>.
2. Choose a scene and click **Replay request**.
3. Use **Reset requests** to clear the ledger. Replay sends no inference traffic.

### The four scenes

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

### Prerequisites

- Rust and Cargo, Docker, Kind, kubectl, Python, and CMake.
- The [xtask's supported tool versions and pinned Protobuf compiler][xtask].
  Set `PROTOC` to the compiler's executable path before preflight.
- Disk and memory for release builds and container images.

The demo uses simulated inference and requires no provider credentials.

### Get the branches and model artifacts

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

- **Both modes.** Real classifier evidence drives model selection and backend
  dispatch. Simulated generation exercises progressive streaming.
- **Native mode.** The run also verified explicit-model preservation, disclosure
  denials, model eligibility, artifact and token limits, controlled fallback,
  and HTTP/1 cancellation without backend dispatch.
- **Outside the demonstrated scope.** Native configuration rollback, deployed
  HTTP/2 cancellation with a healthy sibling stream, production authorization,
  real generation quality, and inference costs.

[ai]: https://github.com/nerdalert/ai/tree/test/native-default-kind-qualification
[xtask]: https://github.com/nerdalert/ai/tree/test/native-default-kind-qualification/tests/e2e/semantic-routing
[core]: https://github.com/nerdalert/praxis/tree/feat/semantic-router-trusted-pilot
[router]: https://github.com/nerdalert/praxis-semantic-router/tree/feat/semantic-router-native-default
[native-ui]: https://github.com/nerdalert/praxis-tracing/tree/demo/native-semantic-routing/praxis-semantic-routing/native-demo

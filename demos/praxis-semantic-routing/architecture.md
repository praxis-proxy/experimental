# Praxis semantic-routing architecture

Praxis owns model selection and inference delivery. A classifier describes
the conversation and returns evidence for the gateway to evaluate. The
native classifier runs in its own process, so the gateway carries no model
weights or encoder runtime. The optional llm-d adapter feeds the same
gateway policy.

## Request flow

```mermaid
flowchart TD
    App["Application sends Chat Completions request"] --> Mode{"Listener mode"}
    Mode -->|Explicit model| Explicit["Preserve the requested model"]
    Mode -->|Administrator-enabled auto-routing| Auth["Check identity, model entitlement, and disclosure"]
    Auth --> History["Validate and normalize supplied messages in order"]
    History --> Adapter{"Configured classifier"}
    Adapter -->|Native default| Native["Praxis Rust classifier over HTTP"]
    Adapter -->|Optional| Llmd["llm-d Semantic Classifier over gRPC"]
    Native --> Evidence["Validate ranking, correlation, and artifact identity"]
    Llmd --> Evidence
    Evidence --> Policy["Praxis model_selection applies policy"]
    Explicit --> Destination["Select an eligible backend"]
    Policy --> Destination
    Destination --> Send["Commit the model and output cap, then forward"]
    Send --> Backend["Generation backend"]
```

The diagram shows the classifier call and return as part of the gateway's
decision. The generation request flows from Praxis to the selected backend.
Praxis checks disclosure permission before sending conversation text to a
classifier. The pilot can buffer request bytes before authentication, and
its test policy uses synthetic Basic Auth and explicit allowlists.

## The two classifier modes

| Responsibility | Native Praxis | Optional llm-d |
| --- | --- | --- |
| Gateway feature | `semantic-classifier-native` | `semantic-classifier` |
| Selection | Default when auto-routing is enabled and the classifier has no backend override or legacy endpoint | `backend: llmd` with an approved endpoint |
| Transport | Evidence-only HTTP JSON through a configured Core outbound chain | Existing gRPC adapter |
| Runtime | Standalone Rust service using Candle and MiniLM | Separate llm-d Semantic Classifier service |
| Decision owner | Praxis `model_selection` | Praxis `model_selection` |

A request calls one configured classifier. When the classifier is
unavailable, Praxis follows the configured failure policy. It never silently
switches classifier services. A legacy configuration with an explicit gRPC
endpoint retains its llm-d behavior.

## From classifier score to backend

1. **Prepare the input.** Use the ordered messages the client supplied in
   this request. The tested profile checks the tokenizer and input limits
   without silently truncating. The final-message-only replay deliberately
   removes earlier messages from its input.
2. **Rank complexity.** MiniLM embeds the text. The classifier compares that
   embedding against labeled examples and returns cosine scores for SIMPLE,
   MEDIUM, COMPLEX, and REASONING. The scores express similarity.
3. **Apply policy.** Praxis verifies the classifier response and maps the
   evidence to an eligible logical model. The demo maps SIMPLE and MEDIUM
   to the smaller model and COMPLEX and REASONING to the larger one.
   Configured thresholds can cause abstention. An eligible fallback can
   handle supported outcomes such as a gateway-local deadline after input
   validation. Stale evidence and remote failures remain distinct.
4. **Commit and send.** `intelligent_route` selects a destination for the
   effective model. Praxis verifies the selected route, commits the model
   and output limit to the forwarded body, and preserves response streaming.
   Independent backend receipts verify what arrived.

## Where models run

Operators decide which models serve each tier. A deployment can run routine
requests on premises and reserve approved off-premises frontier models for
harder work. OpenAI and Anthropic are examples of off-premises providers an operator
could configure in an appropriate deployment. Actual savings
depend on answer quality, utilization, pricing, and the workload. The
Kubernetes demo uses two Qwen model identities served by vLLM VCR.

See the [demo and reproduction instructions](README.md).

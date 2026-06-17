# Archetype: ML / agent pipeline

The hard contract is **the quality of the output and the cost of producing it** — neither of which a type checker can verify. You can't unit-test "the answer is good," so the spec's job is to define *how good is good enough*, build the harness that measures it, and budget the tokens/latency/dollars before wiring the orchestration. Without an eval, you're tuning blind.

## Spec emphasis

Add to the universal spine:

- **Eval harness** — the labeled/golden set, the metrics, and the pass bar, defined *before* the pipeline. What's a good output? How is it scored (exact match, rubric, LLM-judge, human spot-check)? This is the spine of an ML/agent project — write it first.
- **Data contracts** — the shape of data entering and leaving each stage; where it's validated. Schema drift between stages is the silent killer.
- **Orchestration & durability** — the step graph, what's retryable, idempotency, where state is checkpointed (e.g. a durable-step / workflow runner), and human-in-the-loop checkpoints.
- **Budgets** — explicit per-request token, latency, and cost budgets, plus a degradation plan when a model is slow/down (fallback model, cache, queue).
- **Prompt / model registry** — which model and prompt version per stage, versioned so a regression is traceable to a change.
- **Failure & non-determinism handling** — timeouts, partial failures, retries with backoff, and how non-deterministic output is made safe to consume downstream.

## Build strategy for the agent

- **Eval harness first, on a tiny labeled set**, before any pipeline logic. It's the regression net and the definition of done; everything else is tuned against it.
- **Walking skeleton, mocked models**: wire the full orchestration end to end with stubbed model calls returning fixtures, so the data contracts, retries, and checkpoints are proven before spending a token on real inference.
- **One stage real at a time**, each gated by the eval; don't move on until a stage clears its bar.
- **Make every model call observable from commit one**: log inputs, outputs, tokens, latency, cost. You cannot tune what you can't see.
- Cache aggressively in dev (same input → cached output) to keep the loop fast and cheap.
- Pin model + prompt versions; treat a model swap as a change that must re-clear evals.

## Guardrails to write into the spec

- No shipping a stage that hasn't cleared its eval bar ("Never: merge a pipeline change without re-running evals").
- Every external model call is wrapped with timeout, retry, and a budget check.
- Validate data at every stage boundary; never assume an upstream stage's output shape.
- All model outputs treated as untrusted input to the next stage (injection, malformed JSON, refusals).
- Token/cost/latency logged per call and visible in a dashboard or log query.

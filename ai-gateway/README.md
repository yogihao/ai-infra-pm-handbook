# AI Gateway

How can we make model access reliable, controlled, and cost-transparent?

This module covers the layer between applications and model services. Models may be externally hosted or self-hosted. Each topic connects a technical mechanism to a product decision. Tool/MCP gateways are outside the initial scope.

## Start here

[AI Gateway: Problems, Users, and Product Boundaries](problems-users-and-product-boundaries.md)

## Interface design

[One Interface, Many Models: What Should an AI Gateway Standardize?](one-interface-many-models.md)

How a PM can decide what to unify and what to keep provider-specific.

## Identity and access

[Who Should Own an AI Gateway API Key?](api-key-ownership.md)

Separate user and application identities from project usage. Design self-service credentials and offboarding without relying on one shared secret.

## Metrics and evaluation

[Model API Metrics: Traffic, Limits, and Latency](model-api-metrics.md)

Understand tokens, RPM, TPM, concurrency, TTFT, generation speed, and measurement boundaries.

[Token Accounting for Agent Loops: Why Total Tokens Misleads](token-accounting-for-agent-loops.md)

Split `total_tokens` into uncached input, cached input, and output so long-context agent dashboards and cost alerts reflect real spend.

[How to Evaluate a Model API: From Benchmarks to Product Fit](../evaluation/evaluating-model-apis.md)

Compare task quality, service behavior, capacity, and cost against the needs of a real workload.

## Cost optimization

[Cheaper Model Calls, More Expensive Tasks?](cheaper-model-calls-more-expensive-tasks.md)

Separate caching, compression, and model routing from their hidden costs. Compare cost per successful task rather than token spend alone.

[Model Routing: Who Should Choose, and How Do We Know It Works?](model-routing-decisions-and-evaluation.md)

Separate task-aware model selection from endpoint routing. Decide what belongs in the application or gateway, and evaluate the complete workflow.

## Traffic controls

[AI Gateway Rate Limits: What Should Each Limit Control?](rate-limit-scopes.md)

Separate upstream capacity from user allowances, and choose model and API-key caps deliberately.

[Cache-Aware Rate Limiting: Protecting Capacity Without Blocking Healthy Agents](cache-aware-rate-limiting.md)

Match upstream cache-accounting rules and pair Effective TPM with RPM and concurrency for internal tenant policies.

## Quick concept links

| Topic | Jump to |
| --- | --- |
| Traffic and capacity | [Tokens](model-api-metrics.md#2-tokens-are-units-of-model-input-and-output) · [RPM](model-api-metrics.md#3-traffic-allowances-and-concurrency) · [TPM](model-api-metrics.md#3-traffic-allowances-and-concurrency) · [Concurrency](model-api-metrics.md#3-traffic-allowances-and-concurrency) · [Throughput](model-api-metrics.md#3-traffic-allowances-and-concurrency) |
| Response speed | [TTFT](model-api-metrics.md#4-response-speed-has-several-parts) · [TPOT](model-api-metrics.md#4-response-speed-has-several-parts) · [Inter-token latency](model-api-metrics.md#4-response-speed-has-several-parts) · [End-to-end latency](model-api-metrics.md#4-response-speed-has-several-parts) |
| Reading results | [Average](model-api-metrics.md#6-look-beyond-averages) · [p50](model-api-metrics.md#6-look-beyond-averages) · [p95](model-api-metrics.md#6-look-beyond-averages) |
| Evaluation | [Task quality versus service quality](../evaluation/evaluating-model-apis.md#2-evaluate-the-model-and-the-service) · [Evaluation sets and model judges](../evaluation/evaluating-model-apis.md#4-build-a-representative-evaluation-set) · [Cost per successful task](cheaper-model-calls-more-expensive-tasks.md#3-measure-the-task-not-just-the-call) |
| Cost optimization | [Caching versus compression](cheaper-model-calls-more-expensive-tasks.md#1-what-actually-gets-cheaper) · [Hidden costs](cheaper-model-calls-more-expensive-tasks.md#2-where-does-the-hidden-bill-appear) |
| Model routing | [Application versus gateway](model-routing-decisions-and-evaluation.md#1-separate-intent-capability-and-destination) · [Routing overhead](model-routing-decisions-and-evaluation.md#2-does-choosing-a-model-require-another-call) · [Cascades](model-routing-decisions-and-evaluation.md#3-choose-before-generation-or-escalate-afterward) · [Whole-task evaluation](model-routing-decisions-and-evaluation.md#4-evaluate-decisions-and-whole-tasks) |
| Rate-limit scopes | [Upstream quotas](rate-limit-scopes.md#3-learn-upstream-limits-do-not-assume-them) · [User limits](rate-limit-scopes.md#5-give-each-user-a-shared-allowance) · [Per-model caps](rate-limit-scopes.md#5-give-each-user-a-shared-allowance) |
| Agent token accounting | [Three token buckets](token-accounting-for-agent-loops.md#2-split-total_tokens-into-three-buckets) · [Cache hit sensitivity](token-accounting-for-agent-loops.md#3-why-cache-hit-rate-changes-the-bill-by-an-order-of-magnitude) · [Derived FinOps metrics](token-accounting-for-agent-loops.md#4-derived-metrics-for-agent-finops) |
| Cache-aware rate limiting | [Provider cache rules](cache-aware-rate-limiting.md#2-upstream-providers-do-not-count-cached-tokens-the-same-way) · [Effective TPM + RPM/Concurrency](cache-aware-rate-limiting.md#3-pair-effective-tpm-with-rpm-and-concurrency) · [Admission and reconciliation](cache-aware-rate-limiting.md#4-handle-admission-reconciliation-and-fallback-explicitly) |

[Back to the handbook](../README.md)

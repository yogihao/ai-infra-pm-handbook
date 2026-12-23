# Cache-Aware Rate Limiting: Protecting Capacity Without Blocking Healthy Agents

This is a product design guide, not a provider specification. Provider rate-limit policies were checked on 2026-12-23 and can change.

For rate-limit scopes, upstream quota pools, and admission basics, start with [AI Gateway Rate Limits](rate-limit-scopes.md). For why prompt caching inflates raw token counts, see [Token Accounting for Agent Loops](token-accounting-for-agent-loops.md).

## 1. Problem: a `total_tokens` TPM limit punishes high-cache agents

Consider the sanitized agent workload from [Token Accounting for Agent Loops](token-accounting-for-agent-loops.md#1-problem-96-billion-tokens-in-one-hour): roughly 100 agents generating **160 million raw tokens per minute** across 34,000 calls per hour.

At a 95% cache hit rate, only about **8 million input tokens per minute** require fresh prefill computation, alongside ~0.8 million output tokens per minute.

A naive gateway TPM limit based on `total_tokens` fails in both directions:

- **Set it tight** (for example, 40M TPM) and you immediately throttle healthy, low-cost agent loops even though actual compute load is modest.
- **Set it loose** (for example, 200M TPM) to let cached agents through, and a sudden prefix change that drops cache hits to 0% can flood your upstream quota or self-hosted GPUs before the limiter reacts.

**Raw TPM cannot tell a 95%-cached agent loop apart from a 0%-cached compute spike.**

## 2. Upstream providers do not count cached tokens the same way

Before designing gateway rules, check how each upstream provider accounts for cached input in its own limits. Policies differ sharply across providers (checked 2026-12-23):

| Provider | Primary limit dimensions | How cached input counts toward rate limits | Official reference |
| --- | --- | --- | --- |
| **Anthropic Claude** | RPM, ITPM, OTPM | Default ITPM excludes `cache_read_input_tokens`; only uncached input and cache writes count. Workspace limits can be configured as either cache-aware or cache-inclusive. | [Claude rate limits](https://platform.claude.com/docs/en/api/rate-limits) |
| **OpenAI** | RPM, TPM, TPD across usage tiers (Free, Build, Launch, Grow; e.g., Grow allows 40M TPM on flagship models and 180M TPM on lightweight models) | Standard TPM limits apply per model and tier; verify account-level rules rather than assuming cache reads are exempt. | [OpenAI rate limits](https://developers.openai.com/api/docs/guides/rate-limits) |
| **Google Gemini API** | RPM, input TPM, RPD | Standard TPM counts cached input tokens at a **1:1 ratio**; spend-based rate limits count them at the discounted cached rate. | [Gemini rate limits](https://aistudio.google.com/docs/rate-limits) |
| **DeepSeek** | Account-level concurrency (e.g., 2,500 concurrent requests on `deepseek-flash`, 500 on `deepseek-v4-pro`, plus per-`user_id` isolation at higher quotas) | No published static TPM table; excess concurrent requests receive HTTP `429`. | [DeepSeek rate limits](https://api-docs.deepseek.com/quick_start/rate_limit/) |

**Separate upstream quota tracking from internal consumer allowances.** At the upstream boundary, the gateway must mirror the provider's exact counting rule—otherwise it will either hit unexpected `429` errors (treating Gemini standard TPM as cache-exempt) or under-utilize paid capacity (counting Claude cache reads against ITPM). For internal user or project policies, the gateway can choose a cleaner model.

## 3. Pair Effective TPM with RPM and Concurrency

For internal tenant policies (and self-hosted serving protection), no single counter covers every bottleneck. Ignoring cached tokens completely would let a tenant send thousands of high-cache requests that exhaust gateway connections, upstream RPM/concurrency pools, or KV-cache read bandwidth.

Our design recommendation is a **two-part guardrail**:

| Guardrail | What it counts | What it protects |
| --- | --- | --- |
| **Effective TPM** (or separate Uncached Input TPM + Output TPM) | `uncached_input + cache_write + output`, optionally plus a small weight (e.g., `0.05–0.10`) on `cached_input`. | Compute-bound prefill, expensive decode, and sudden cost spikes when cache hits drop. |
| **RPM and Concurrency** | Request arrival rate and simultaneous in-flight requests. | Gateway connection pools, upstream RPM/concurrency limits, and KV-cache read pressure. |

Separating output TPM from input TPM is also worth considering when a model's output is much slower or costlier than input, similar to Anthropic's ITPM/OTPM split.

## 4. Handle admission, reconciliation, and fallback explicitly

Cache-aware limiting adds one operational wrinkle: **at request admission, the gateway does not yet know exact cache hits or output length.**

- **Admission vs. reconciliation:** As covered in [AI Gateway Rate Limits](rate-limit-scopes.md#6-define-enforcement-behavior-not-just-configuration-fields), token limiters reserve at admission and reconcile against actual upstream usage afterward. Assuming 0% cache hit at admission protects against bursts but over-rejects healthy cached loops. Using a bounded rolling cache-hit estimate (or post-response reconciliation with a small debt window) keeps cached agents running smoothly while capping brief overshoot if a prefix breaks.
- **Missing cache metadata:** If an upstream response omits cache-hit breakdown, count all input tokens as uncached by default. Never silently treat missing cache data as a 100% cache hit.
- **Policy ownership and placement:** Platform operators define the weighting formula, upstream-pool mappings, and failure behavior in the gateway control plane; the shared gateway enforces them across all tenants. Applications and SDKs cannot enforce shared fairness, but they own `429` backoff and prompt-prefix stability.

## 5. PM decisions

1. **Upstream pool or tenant policy?** Mirror each provider's exact cache-counting rule for upstream pools; use Effective TPM + RPM/Concurrency for internal tenant allowances.
2. **Zero weight or small weight for cached input?** Zero weight is simple and matches Claude's default ITPM; a small weight (such as `0.05–0.10`) still bounds extreme KV-read traffic and tracks discounted billing more closely.
3. **Strict admission or reconciled burst tolerance?** Decide whether brief overshoot during a sudden cache-miss event is acceptable in exchange for higher utilization on steady cached loops.
4. **How do errors explain the cause?** Distinguish cache-miss-driven Effective TPM throttling from RPM/concurrency rejections and upstream `429`s so developers fix prefix stability instead of asking for higher quotas.

**Reusable lesson:** enforce each provider's actual accounting rule at the upstream boundary, and protect internal capacity with Effective TPM paired with RPM and concurrency—never a single `total_tokens` cap.

Sources checked on 2026-12-23. Verify current provider rate-limit documentation before configuring production upstream pools.

[Previous: token accounting for agent loops](token-accounting-for-agent-loops.md) | [Back to the AI gateway module](README.md)

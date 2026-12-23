# Token Accounting for Agent Loops: Why Total Tokens Misleads

This is a product design guide grounded in a sanitized production observation. Pricing calculations use published rates checked on 2026-12-23 to illustrate cost sensitivity, not to predict future bills.

For basic definitions of input tokens, output tokens, and context windows, start with the [metrics primer](model-api-metrics.md#2-tokens-are-units-of-model-input-and-output).

## 1. Problem: 9.6 billion tokens in one hour

A gateway dashboard reported that roughly 100 active agents consumed **9.6 billion tokens in one hour** on a hosted model endpoint—about 160 million tokens per minute across 34,000 calls (~5.7 calls per agent per minute).

At first glance, that looked like a runaway loop or an imminent billing emergency.

Inspecting the usage breakdown told a different story:

| Observed hourly breakdown (sanitized case) | Volume | Share | Per-call average |
| --- | --- | --- | --- |
| Input tokens (with prompt caching active) | ~9.56B | ~99.5% | ~281K |
| Output tokens | ~47.5M | ~0.5% | ~1,400 |
| Total calls | ~34,000 | — | ~5.7 calls/agent/min |

The traffic was real, not a metering bug. Long-context agents resend a large, growing conversation and tool prefix on every turn. Because the dashboard summed cached input tokens into `total_tokens` at 1:1, high prefix reuse created **paper token inflation**: an alarming headline figure that hid what actually drove compute and spend.

## 2. Split `total_tokens` into three buckets

In agent workloads, a single `total_tokens` counter mixes three resources with very different compute and billing profiles.

| Bucket | What it represents | Compute and cost profile |
| --- | --- | --- |
| **Uncached input** (including cache writes) | New prompt tokens that require full prefill computation. | Base input rate; some providers charge a surcharge on explicit cache writes. |
| **Cached input** | Matching prompt prefixes served from provider-side KV cache. | Steeply discounted (often 80%–98% below base input depending on model and provider). |
| **Output** | Newly generated tokens (including visible text and reasoning tokens where billed as output). | Highest per-token price and slowest to generate. |

Provider APIs already expose these pieces, though field names and write charges differ. For example, [OpenAI's prompt-caching guide](https://developers.openai.com/api/docs/guides/prompt-caching) reports cached prefix tokens separately from standard input, while [Anthropic's prompt-caching guide](https://platform.claude.com/docs/en/build-with-claude/prompt-caching) splits input into `input_tokens`, `cache_creation_input_tokens` (billed at 1.25x for 5-minute TTL or 2x for 1-hour TTL), and `cache_read_input_tokens` (typically 0.1x base input).

**A cached input token is neither free nor equivalent to an uncached input token.** Summing all three into one headline metric makes healthy cached traffic look identical to an uncached compute spike.

## 3. Why cache hit rate changes the bill by an order of magnitude

To see why `total_tokens` cannot guide cost decisions, apply published `deepseek-flash` rates ([DeepSeek API pricing](https://api-docs.deepseek.com/quick_start/pricing/), checked 2026-12-23: `$0.30/1M` uncached input, `$0.006/1M` cached input, and `$1.20/1M` output at peak; half at off-peak) to the sanitized ~9.56B input / ~47.5M output hourly workload:

| Illustrative scenario (same 9.6B raw tokens/hour) | Uncached input | Cached input | Output | Estimated hourly spend |
| --- | --- | --- | --- | --- |
| **0% cache hit** (peak) | $2,868 | $0 | $57 | **~$2,925** |
| **95% cache hit** (peak) | $143 | $54 | $57 | **~$255** |
| **95% cache hit** (off-peak) | $72 | $27 | $29 | **~$127** |

The raw token count is identical in all three rows, yet hourly spend drops more than **11x** between 0% and 95% cache hit at peak rates.

This cuts both ways. If an application change quietly breaks prefix caching—such as injecting a per-turn timestamp or reordering tool definitions near the top of the prompt—`total_tokens` barely moves while the bill jumps an order of magnitude.

## 4. Derived metrics for agent FinOps

Once the gateway records the three buckets, four derived metrics give product and engineering teams actionable signals:

| Metric | Formula or definition | What it tells a PM or operator |
| --- | --- | --- |
| **Cache hit rate** | `cached_input / total_input` | Whether prefix reuse is healthy (long-context agent loops often run at 85%–95%+). A sudden drop signals prefix instability, TTL expiry, or routing that breaks cache locality. |
| **Input-to-output ratio (I/O ratio)** | `total_input / output` | How context-heavy the loop is (the case above reached ~201:1). Rising ratios signal a need to evaluate context compaction—while checking whether editing history hurts cache reuse. |
| **Effective tokens** | Uncached input + cache writes + output (plus an optional small weight on cached input) | A closer proxy for real compute load, useful for capacity planning and [cache-aware rate limiting](cache-aware-rate-limiting.md). |
| **Cost per successful task** | Total spend (including retries and failed calls) / completed tasks | Whether an optimization actually saves money at the workflow level. |

Shortening context is not automatically cheaper than caching it. See [Cheaper Model Calls, More Expensive Tasks?](cheaper-model-calls-more-expensive-tasks.md#2-where-does-the-hidden-bill-appear) for how context edits can reduce cache reuse or shift costs into retries and rework.

## 5. What belongs in the gateway versus the application

Separating observability from prompt design keeps ownership clear:

- **Shared gateway:** Normalize provider usage payloads into the three canonical buckets (keeping `cache_write` distinct where billed separately), retain raw provider fields for billing reconciliation, and alert on estimated spend and cache-hit-rate drops rather than raw token spikes.
- **Application or agent SDK:** Keep static system prompts and tool schemas at the front of the prefix, manage context compaction deliberately, and tag requests with a task or session ID so the gateway can roll token spend up to completed tasks.

## 6. PM decisions

1. **What is the default usage view?** Replace a single `total_tokens` chart with stacked uncached input, cached input, and output alongside cache hit rate.
2. **What triggers a spend alarm?** Alert on estimated dollars and cache-hit-rate regressions, not raw token volume.
3. **How strict is schema normalization?** Standardize the three buckets for cross-provider dashboards, but preserve provider-specific write/read fields so invoices match gateway reports.
4. **How do we act on high I/O ratios?** Test whether stabilizing prefixes or compacting older turns lowers total cost per successful task under the same quality bar.

**Reusable lesson:** in long-context agent workloads, `total_tokens` is a vanity sum; split uncached input, cached input, and output before diagnosing cost or capacity.

Sources checked on 2026-12-23. Provider pricing and cache rules change over time; verify current terms before modeling production budgets.

[Next: cache-aware rate limiting](cache-aware-rate-limiting.md) | [Back to the AI gateway module](README.md)

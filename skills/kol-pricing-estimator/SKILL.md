---
name: kol-pricing-estimator
description: Estimates reasonable KOL or influencer collaboration pricing with transparent Agent assumptions, versioned pricing models, and reusable case logs. Use when evaluating YouTube, TikTok, X, Instagram, or similar creator sponsorship quotes.
version: 0.1.2
---

# KOL 网红报价估算

根据创作者近期相关内容表现、平台、内容类型、受众匹配、竞品推广记录、转化假设和单个用户目标获客成本，估算合理合作报价区间。

本 skill 第一版是纯 Agent 估算，不使用脚本。不要把公式或比例视为固定真理；必须输出假设、计算过程和 case log，方便后续用真实投放结果优化模型。

## User Input Tools

When this skill prompts the user, follow this tool-selection rule (priority order):

1. **Prefer built-in user-input tools** exposed by the current agent runtime — e.g., `AskUserQuestion`, `request_user_input`, `clarify`, `ask_user`, or any equivalent.
2. **Fallback**: if no such tool exists, emit a numbered plain-text message and ask the user to reply with the chosen number/answer for each question.
3. **Batching**: if the tool supports multiple questions per call, combine all applicable questions into a single call; if only single-question, ask them one at a time in priority order.

Concrete `AskUserQuestion` references below are examples — substitute the local equivalent in other runtimes.

## Preferences (EXTEND.md)

Check EXTEND.md in priority order — the first one found wins:

| Priority | Path | Scope |
|----------|------|-------|
| 1 | `.kol-influencer-marketing-skills/kol-pricing-estimator/EXTEND.md` | Project |
| 2 | `${XDG_CONFIG_HOME:-$HOME/.config}/kol-influencer-marketing-skills/kol-pricing-estimator/EXTEND.md` | XDG |
| 3 | `$HOME/.kol-influencer-marketing-skills/kol-pricing-estimator/EXTEND.md` | User home |

If none found, use documented defaults from `references/pricing-models.md` and `references/platform-benchmarks.md`. The default target CPA per acquired user is `25 USD`.

Supported preference keys: `currency`, `target_cpa_per_acquired_user`, `value_per_signup`, `max_recommended_price`, `preferred_model_version`, `platform_benchmarks`, `coefficient_guidance`, `default_safety_margin`.

## Workflow

### Step 1: Collect Inputs

Collect:

- Platform
- Content type
- Deliverable duration or format; default assumptions are YouTube around 5 minutes and TikTok within 1 minute
- Recent relevant content views, ideally latest 10 comparable posts/videos
- Which content is relevant and why
- Product category and target ICP
- Target CPA per acquired user, also accepted as value per signup; default to `25 USD` if not provided
- Maximum recommended quote cap; default to `400 USD`
- Known competitor or adjacent product promotion history
- Offsite click-through rate assumption, if known
- Signup conversion rate assumption, if known
- Vertical fit coefficient, if known
- Competitor promotion coefficient, if known
- Optional currency, negotiation safety margin, and campaign goal

If inputs are incomplete, proceed with labeled defaults only when the missing values are not critical. Ask for more information when views or platform are missing. If target CPA per acquired user is missing, use the labeled default `25 USD` instead of asking, unless the user explicitly requires a precise budget model.

### Step 2: Select Pricing Model

Read [references/pricing-models.md](references/pricing-models.md). Default to `v0.1-agent-estimate`.

Use the reference formula:

```text
estimatedSignups =
  effectiveRelevantViews
  × offsiteCtr
  × signupConversionRate
  × verticalFitCoefficient
  × competitorPromotionCoefficient

priceUpperBound = estimatedSignups × targetCpaPerAcquiredUser
recommendedUpperBound = min(priceUpperBound, maxRecommendedPrice)
```

Adjust assumptions when the user's actual data is stronger than the defaults. Explain each adjustment.
Treat `valuePerSignup` as a backward-compatible alias for `targetCpaPerAcquiredUser`.

### Step 3: Choose Effective Views

When multiple recent relevant content items are provided:

- Prefer median views as `effectiveRelevantViews`.
- Mention average, min, and max when they materially affect confidence.
- Lower confidence if there are fewer than 10 relevant examples.
- Exclude irrelevant viral or unrelated content when the user provides enough context to justify exclusion.

### Step 4: Select Benchmarks and Coefficients

Read [references/platform-benchmarks.md](references/platform-benchmarks.md).

For each parameter, state:

- Deliverable content spec used for the quote, such as YouTube about 5 minutes or TikTok within 1 minute
- Value used
- Source: user-provided, EXTEND.md, platform baseline, or Agent judgment
- Reason for using it
- Risk if the value is wrong

### Step 5: Calculate and Explain

Do the arithmetic directly in the response. Show each calculation step with numbers.

Use a practical recommendation range:

- Formula upper bound: `priceUpperBound`
- Recommended upper bound: `recommendedUpperBound`, capped at `400 USD` by default
- Suggested range: apply safety margin or negotiation discount when appropriate
- Confidence: `low`, `medium`, or `high`

### Step 6: Output Case Log

Use [references/case-log-template.md](references/case-log-template.md) and include a structured case log block every time. Keep `actualSignups` and `actualCpa` as `null` unless the user provides real campaign results.

### Step 7: Produce Final Answer

Use [references/output-template.md](references/output-template.md). Include:

- Recommendation
- Input summary
- Model version
- Formula
- Assumptions
- Calculation steps
- Risk notes
- Case log

## Quality Checks

Before responding, verify:

- No hidden formula changes: the formula or model version is named.
- Target CPA per acquired user is present; if absent, the default `25 USD` is clearly labeled.
- Recommended quote does not exceed the default `400 USD` cap unless the user explicitly overrides it.
- Content duration assumptions are visible: YouTube around 5 minutes, TikTok within 1 minute, unless user-provided terms differ.
- Every coefficient and conversion rate has a reason.
- Defaults are labeled as defaults.
- The calculation is arithmetically consistent.
- Case log values match the explanation.
- Missing data and uncertainty are visible to the user.
- No claim implies platform data was scraped automatically.

## Extension Support

Custom configurations via EXTEND.md. See **Preferences (EXTEND.md)** for paths and supported options.

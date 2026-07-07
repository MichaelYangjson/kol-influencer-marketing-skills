# Pricing Models

Pricing models are versioned because influencer pricing assumptions will change as real campaign data accumulates.

## v0.1-agent-estimate

Use this as the default first-version model.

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

`targetCpaPerAcquiredUser` is the primary field name. `valuePerSignup` is kept as a backward-compatible alias. If the user does not provide either value, default to `25 USD` and label it as a default.

Default cap:

- `maxRecommendedPrice = 400 USD`
- Always show the uncapped formula result when useful, but the recommended quote upper bound must not exceed `400 USD` unless the user explicitly overrides the cap.

Always record the deliverable content spec used for the quote. Defaults:

- YouTube sponsored/tutorial content: about 5 minutes.
- TikTok short video: within 1 minute.

## Parameter Definitions

| Field | Meaning |
|-------|---------|
| `effectiveRelevantViews` | Views from comparable, relevant recent content. Prefer median when multiple samples exist. |
| `deliverableContentSpec` | Content duration or format used for pricing. Defaults: YouTube about 5 minutes; TikTok within 1 minute. |
| `offsiteCtr` | Estimated share of viewers who click from the platform to the product site or landing page. |
| `signupConversionRate` | Estimated share of offsite visitors who register or convert. |
| `verticalFitCoefficient` | Multiplier for audience and category match. |
| `competitorPromotionCoefficient` | Multiplier for proven ability to promote comparable products. |
| `targetCpaPerAcquiredUser` | Maximum acceptable cost per acquired user. Default: `25 USD` when not provided. |
| `valuePerSignup` | Backward-compatible alias for `targetCpaPerAcquiredUser`. |
| `maxRecommendedPrice` | Default quote cap. Use `400 USD` unless the user explicitly overrides it. |

## Amazon/Ecommerce AI Reference Scenario

This scenario is a reference, not a fixed industry constraint.

Competitor or adjacent tools may include Helium 10, Jungle Scout, Photoroom, Glorify, Claid.ai, PicCopilot, and similar tools.

### Competitor Promotion Coefficient

| Situation | Coefficient | Guidance |
|-----------|-------------|----------|
| Strong competitor or affiliate collaboration with relevant median views >= 5,000 | `1.2` | Audience has shown tool-purchase or tool-trial intent. |
| Mentioned or reviewed related tools with weaker proof | `1.0` | Use as baseline unless stronger evidence exists. |

### Vertical Fit Coefficient

| Creator Type | Coefficient | Guidance |
|--------------|-------------|----------|
| Direct niche match | `1.2` | Audience is closely aligned with the product buyer. |
| Broad ecommerce or broad AI audience | `0.5` | Audience is less concentrated, so expected conversion is lower. |

## Future Versions

| Version | Purpose |
|---------|---------|
| `v0.2-segmented-benchmarks` | Split CTR and conversion assumptions by industry, platform, and content type. |
| `v0.3-case-calibrated` | Use accumulated case logs with actual signup and CPA outcomes to calibrate assumptions. |
| `v1.0-calculator-supported` | Add a calculator or evaluator only after formulas and case schema stabilize. |

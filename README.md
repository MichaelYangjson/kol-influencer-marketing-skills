# KOL Influencer Marketing Skills

Agent skills for KOL/influencer marketing workflows.

## Skills

| Skill | Purpose |
|-------|---------|
| `kol-keyword-generator` | Generates short-tail KOL discovery keywords from product, ICP, competitors, and target platforms. |
| `kol-pricing-estimator` | Estimates influencer collaboration pricing with transparent Agent assumptions, versioned models, and case logs. |

## Repository Layout

```text
skills/
├── kol-keyword-generator/
└── kol-pricing-estimator/

.agents/skills/
├── kol-keyword-generator -> ../../skills/kol-keyword-generator
└── kol-pricing-estimator -> ../../skills/kol-pricing-estimator
```

`skills/` is the canonical source. `.agents/skills/` exposes the same skills for Codex project-level discovery.

## Codex Project-Level Use

Codex can discover skills from `.agents/skills` in this project. Use the skill names directly when asking the agent:

```text
Use kol-keyword-generator to generate YouTube, X, TikTok, and Instagram KOL search keywords for this product...
```

```text
Use kol-pricing-estimator to estimate a reasonable YouTube sponsorship price from these 10 recent video views...
```

## Plugin-Style Registration

The `.claude-plugin/marketplace.json` file registers both canonical skill directories:

```text
./skills/kol-keyword-generator
./skills/kol-pricing-estimator
```

## Example: Keyword Generation

```text
Product: AI product photography tool for ecommerce sellers
ICP: Amazon and Shopify sellers who need better listing images
Platforms: YouTube, X, TikTok, Instagram
Competitors: Photoroom, Glorify, Claid.ai, PicCopilot
Output: 10 short-tail keywords per type per platform
```

The skill outputs platform-specific keyword tables, recommended search priority, negative keywords, and assumptions.

## Example: Pricing Estimate

```text
Platform: YouTube
Content type: dedicated tutorial
Recent relevant views: 12000, 9800, 15100, 8700, 10200
Product: ecommerce AI image tool
Value per signup: 25 USD
Known competitor history: mentioned Photoroom in one review
```

The skill outputs a recommended price range, formula, assumptions, calculation steps, confidence, risks, and a structured case log.

## Pricing Model Notes

`kol-pricing-estimator` is Agent-only in v1. It does not include a calculator script because the formula, CTR assumptions, conversion rates, and coefficients are expected to evolve.

Every estimate should include a `modelVersion` and case log. Later, real campaign results can be added to the case log fields such as `actualSignups`, `actualCpa`, and `actualRevenue` to calibrate future pricing models.

## Limitations

- No automatic scraping of YouTube, X, TikTok, Instagram, or other platforms in v1.
- No hardcoded pricing calculator in v1.
- Inputs such as recent views, content relevance, and campaign outcomes must be provided by the user or gathered separately.

## Development Verification

Run these checks after changes:

```bash
python3 -m json.tool .claude-plugin/marketplace.json >/dev/null
test "$(readlink .agents/skills/kol-keyword-generator)" = "../../skills/kol-keyword-generator"
test "$(readlink .agents/skills/kol-pricing-estimator)" = "../../skills/kol-pricing-estimator"
find skills -name SKILL.md -print
rg -n "references/" skills/*/SKILL.md
test ! -d skills/kol-pricing-estimator/scripts
```

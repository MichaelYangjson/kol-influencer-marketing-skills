# KOL Influencer Marketing Skills Design

## Purpose

Build a lightweight skills repository for KOL/influencer marketing workflows, modeled after the `baoyu-skills` repository structure while also supporting Codex project-level skill discovery.

The repository will provide two independent Agent skills:

- `kol-keyword-generator`: generate short-tail KOL discovery keywords from product, ICP, and platform context.
- `kol-pricing-estimator`: estimate reasonable influencer collaboration pricing through transparent Agent reasoning, versioned assumptions, and reusable case logs.

The first version prioritizes clear skill instructions, reproducible outputs, and future model improvement over premature automation.

## Confirmed Decisions

- Use English skill names with Chinese user-facing documentation.
- Use a baoyu-skills-style canonical `skills/` directory.
- Add `.agents/skills/` entries for Codex project-level discovery.
- Keep `kol-keyword-generator` as a pure Agent skill.
- Keep `kol-pricing-estimator` as a pure Agent skill in v1; do not add a calculator script yet.
- Preserve the provided KOL pricing formula as a reference model, not as hardcoded code.
- Record each pricing estimate as a structured case log so future model accuracy can be evaluated and improved.

## Repository Structure

```text
.
├── README.md
├── .claude-plugin/
│   └── marketplace.json
├── .agents/
│   └── skills/
│       ├── kol-keyword-generator -> ../../skills/kol-keyword-generator
│       └── kol-pricing-estimator -> ../../skills/kol-pricing-estimator
├── docs/
│   └── superpowers/
│       └── specs/
│           └── 2026-07-06-kol-influencer-marketing-skills-design.md
└── skills/
    ├── kol-keyword-generator/
    │   ├── SKILL.md
    │   └── references/
    │       ├── keyword-types.md
    │       └── output-template.md
    └── kol-pricing-estimator/
        ├── SKILL.md
        └── references/
            ├── pricing-models.md
            ├── platform-benchmarks.md
            ├── case-log-template.md
            └── output-template.md
```

`skills/` is the canonical source for published skills. `.agents/skills/` provides Codex project-level discovery and should point to the canonical skill directories, preferably through symlinks. If symlinks are unsuitable for a target environment, the implementation may copy the directories and document the tradeoff.

## Skill: kol-keyword-generator

### Intent

Generate platform-specific short-tail keyword lists for finding KOLs/influencers on YouTube, X, TikTok, and Instagram.

### Inputs

The skill should collect:

- Product website URL or product description
- Core product keywords
- ICP or target customer profile
- Target platforms
- Optional competitors or adjacent products
- Optional geography, language, and excluded terms

The skill must not require all optional fields. If a product website cannot be accessed or the user only provides a description, the Agent should proceed from the provided context and make assumptions explicit.

### Workflow

1. Identify the product category, user pain points, purchase intent, and likely influencer niches.
2. Translate the ICP into search intent and creator identity signals.
3. Generate short-tail keywords grouped by type.
4. Adapt wording to each platform:
   - YouTube: tutorials, reviews, comparisons, niche educator terms.
   - X: expert identity, topic terms, tool discussions, threads.
   - TikTok: short scene terms, hashtags, creator niche terms.
   - Instagram: hashtag-like terms, creator identity, visual niche terms.
5. Output structured Markdown tables with priority order and exclusion guidance.

### Keyword Types

The first version should support these default groups, with 10 keywords per group unless the user configures otherwise:

- Product/category keywords
- Problem/pain keywords
- Scenario/use-case keywords
- Competitor/alternative keywords
- Creator identity keywords
- Platform-native hashtags or short phrases

The skill should favor short-tail keywords. Long-tail phrases may appear only when they are platform-native or highly useful for discovery.

### Output

The output should include:

- Product and ICP interpretation
- Platform-specific keyword tables
- Recommended search priority
- Negative keywords or exclusions
- Notes about weak assumptions or missing input

## Skill: kol-pricing-estimator

### Intent

Estimate a reasonable influencer collaboration price using Agent reasoning, transparent assumptions, and a structured case log that can be used for later accuracy review.

### Rationale for Agent-Only v1

The pricing formula, CTR benchmarks, conversion rates, coefficients, and industry assumptions are not stable yet. Hardcoding them in a script would make iteration slower without improving the hardest part of the problem: choosing the right assumptions.

For v1, the Agent should perform the calculation directly and explain every assumption. The skill should focus on repeatable reasoning and case logging. A script or evaluator can be added later after enough historical cases exist.

### Inputs

The skill should collect:

- Platform
- Content type
- Recent relevant content views, ideally the latest 10 comparable posts/videos
- Which content was considered relevant and why
- Product category and target ICP
- Known competitor or adjacent product promotion history
- Offsite click-through rate assumption
- Signup conversion rate assumption
- Vertical fit coefficient
- Competitor promotion coefficient
- Value per signup or target CPA
- Optional currency, negotiation safety margin, and campaign goal

If the user lacks exact assumptions, the Agent may use reference benchmarks but must label them clearly as defaults.

### Reference Formula

The first reference model is `v0.1-agent-estimate`:

```text
estimatedSignups =
  effectiveRelevantViews
  × offsiteCtr
  × signupConversionRate
  × verticalFitCoefficient
  × competitorPromotionCoefficient

priceUpperBound = estimatedSignups × valuePerSignup
recommendedUpperBound = min(priceUpperBound, maxRecommendedPrice)
```

Default `maxRecommendedPrice`: `400 USD`. The skill should show the formula result when useful, but the final recommended quote upper bound must not exceed `400 USD` unless the user explicitly overrides the cap.

The provided Amazon/ecommerce AI example should be included as a reference scenario, not as the only supported industry:

- Competitor promotion coefficient examples:
  - Strong direct competitor or affiliate record with meaningful views: `1.2`
  - Mentioned or reviewed related tools with weaker proof: `1.0`
- Vertical fit examples:
  - Directly matched niche: `1.2`
  - Broad ecommerce or broad AI audience: `0.5`
- Platform baseline examples:
  - YouTube dedicated tutorial: CTR `2%`, signup conversion `6%`
  - YouTube integration: CTR `2%`, signup conversion `5%`
  - TikTok short video: CTR `0.2%`, signup conversion `4%`
  - X post/thread: CTR `2%`, signup conversion `5%`

Default deliverable assumptions:

- YouTube sponsored/tutorial content: about 5 minutes.
- TikTok short video: within 1 minute.

These values are defaults for reasoning, not permanent truth. The Agent must adjust them when user-provided data or campaign context justifies a different assumption.

### Effective Views

If multiple recent relevant content items are provided, the Agent should prefer the median as the default effective view count and also mention the average, minimum, and maximum when useful. This reduces overpricing caused by one unusually successful post.

If fewer than 10 data points are available, the Agent should still estimate but lower confidence or explain the sample-size risk.

### Output

The output should include:

- Short recommendation: suggested price range and upper bound
- Input summary
- Selected model version
- Formula used
- Effective views and how they were chosen
- All conversion assumptions and coefficients
- Calculation steps
- Confidence level
- Risks and negotiation notes
- Structured case log block

### Case Log

Each pricing estimate should include a reusable case log block, suitable for saving as JSON or Markdown frontmatter later:

```json
{
  "modelVersion": "v0.1-agent-estimate",
  "platform": "youtube",
  "contentType": "dedicated_tutorial",
  "viewsSample": [12000, 9800, 15100],
  "effectiveViews": 12000,
  "offsiteCtr": 0.02,
  "signupConversionRate": 0.06,
  "verticalFitCoefficient": 1.0,
  "competitorPromotionCoefficient": 1.0,
  "valuePerSignup": 25,
  "maxRecommendedPrice": 400,
  "estimatedSignups": 14.4,
  "priceUpperBound": 360,
  "recommendedUpperBound": 360,
  "recommendedPriceRange": [250, 360],
  "confidence": "medium",
  "actualSignups": null,
  "actualCpa": null,
  "notes": "缺少真实点击数据，使用平台基准"
}
```

The `actualSignups` and `actualCpa` fields are intentionally included so future campaign results can be added for model evaluation.

## Model Evolution

Pricing model assumptions should live in `skills/kol-pricing-estimator/references/pricing-models.md` and be versioned.

Expected evolution path:

1. `v0.1-agent-estimate`: transparent Agent estimate using platform baselines and explicit coefficients.
2. `v0.2-segmented-benchmarks`: split CTR and conversion assumptions by industry, platform, and content type.
3. `v0.3-case-calibrated`: adjust assumptions from accumulated case logs with actual signup and CPA outcomes.
4. `v1.0-calculator-supported`: introduce a calculator or evaluator only after formulas and case schema stabilize.

This keeps the first implementation simple while preserving a path toward measurable pricing accuracy.

## Skill Document Requirements

Each `SKILL.md` should include:

- YAML frontmatter with `name`, `description`, and `version`
- Chinese main instructions with English skill names
- A `User Input Tools` section compatible with common Agent runtimes
- A `Preferences (EXTEND.md)` section
- Workflow steps
- Output requirements
- Quality checks
- References to one-level-deep files under `references/`

## EXTEND.md Support

Both skills should support preferences in this priority order:

1. `.kol-influencer-marketing-skills/<skill-name>/EXTEND.md`
2. `${XDG_CONFIG_HOME:-$HOME/.config}/kol-influencer-marketing-skills/<skill-name>/EXTEND.md`
3. `$HOME/.kol-influencer-marketing-skills/<skill-name>/EXTEND.md`

`kol-keyword-generator` preferences may include:

- Default platforms
- Default language
- Keyword groups
- Keywords per group
- Excluded words

`kol-pricing-estimator` preferences may include:

- Default currency
- Default value per signup
- Preferred model version
- Platform benchmarks
- Coefficient guidance
- Default safety margin

If no `EXTEND.md` exists, the skills should use documented defaults and continue.

## README Requirements

The README should explain:

- What the repository provides
- How to use the skills from Codex via `.agents/skills`
- How to install or publish using the `skills/` and `.claude-plugin/marketplace.json` structure
- Example calls for both skills
- The limitation that v1 does not scrape platform data automatically
- How pricing case logs support future model improvement

## Verification Plan

Implementation should verify:

- Both `SKILL.md` files have valid frontmatter.
- All referenced `references/` files exist.
- `.agents/skills` exposes both skills through symlinks or documented copies.
- `.claude-plugin/marketplace.json` registers both skills.
- README examples match the implemented skill names and paths.
- A sample keyword-generation request produces grouped platform-specific keywords.
- A sample pricing request produces calculation steps, assumptions, a price range, confidence, risks, and a case log.

No real YouTube, X, TikTok, or Instagram scraping is required for v1.

## Completion Criteria

The implementation is complete when:

- The repository contains the two skills and all referenced documentation.
- Codex can discover the skills through `.agents/skills`.
- The baoyu-skills-style canonical `skills/` structure is present.
- Pricing remains Agent-only, with versioned models and case-log output.
- The README documents installation, usage, limitations, and future model-optimization path.
- Verification checks pass without missing references or broken skill paths.

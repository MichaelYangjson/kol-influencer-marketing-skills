# KOL Influencer Marketing Skills Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Build a lightweight KOL/influencer marketing skills repository with Codex project-level discovery and baoyu-skills-style canonical skill directories.

**Architecture:** The canonical implementation lives under `skills/`, with one directory per skill and one-level-deep `references/` files for detailed templates and model guidance. `.agents/skills/` exposes the same skills to Codex through symlinks, and `.claude-plugin/marketplace.json` registers both skills for plugin-style discovery. Both first-version skills are pure Agent skills; no pricing calculator script is added.

**Tech Stack:** Markdown skill files, JSON plugin manifest, POSIX symlinks for Codex discovery, shell verification commands using `find`, `test`, `readlink`, and `rg`.

## Global Constraints

- Use English skill names with Chinese user-facing documentation.
- Use a baoyu-skills-style canonical `skills/` directory.
- Add `.agents/skills/` entries for Codex project-level discovery.
- Keep `kol-keyword-generator` as a pure Agent skill.
- Keep `kol-pricing-estimator` as a pure Agent skill in v1; do not add a calculator script yet.
- Preserve the provided KOL pricing formula as a reference model, not as hardcoded code.
- Record each pricing estimate as a structured case log so future model accuracy can be evaluated and improved.
- References must be one level deep from each `SKILL.md`.
- Do not add new runtime dependencies.
- Do not implement scraping for YouTube, X, TikTok, or Instagram in v1.

---

## File Structure

- Create `README.md`: repository overview, installation/discovery instructions, usage examples, limitations, and model evolution notes.
- Create `.claude-plugin/marketplace.json`: registers the two canonical skill directories under one plugin.
- Create `.agents/skills/kol-keyword-generator`: symlink to `../../skills/kol-keyword-generator`.
- Create `.agents/skills/kol-pricing-estimator`: symlink to `../../skills/kol-pricing-estimator`.
- Create `skills/kol-keyword-generator/SKILL.md`: Chinese Agent workflow for keyword generation.
- Create `skills/kol-keyword-generator/references/keyword-types.md`: keyword group definitions and platform adaptation guidance.
- Create `skills/kol-keyword-generator/references/output-template.md`: Markdown output template and sample structure.
- Create `skills/kol-pricing-estimator/SKILL.md`: Chinese Agent workflow for pricing estimates.
- Create `skills/kol-pricing-estimator/references/pricing-models.md`: versioned model assumptions and provided reference formula.
- Create `skills/kol-pricing-estimator/references/platform-benchmarks.md`: baseline CTR and conversion assumptions.
- Create `skills/kol-pricing-estimator/references/case-log-template.md`: case log schema and field meanings.
- Create `skills/kol-pricing-estimator/references/output-template.md`: Markdown output template and sample calculation structure.

---

### Task 1: Repository Discovery Skeleton

**Files:**
- Create: `.claude-plugin/marketplace.json`
- Create: `.agents/skills/kol-keyword-generator`
- Create: `.agents/skills/kol-pricing-estimator`
- Create directories: `skills/kol-keyword-generator/references`, `skills/kol-pricing-estimator/references`

**Interfaces:**
- Consumes: approved design at `docs/superpowers/specs/2026-07-06-kol-influencer-marketing-skills-design.md`
- Produces: canonical skill paths and discovery links used by all later tasks:
  - `skills/kol-keyword-generator`
  - `skills/kol-pricing-estimator`
  - `.agents/skills/kol-keyword-generator`
  - `.agents/skills/kol-pricing-estimator`

- [ ] **Step 1: Create canonical directories**

Run:

```bash
mkdir -p .claude-plugin .agents/skills \
  skills/kol-keyword-generator/references \
  skills/kol-pricing-estimator/references
```

Expected: command exits `0`.

- [ ] **Step 2: Create Codex project-level symlinks**

Run:

```bash
ln -s ../../skills/kol-keyword-generator .agents/skills/kol-keyword-generator
ln -s ../../skills/kol-pricing-estimator .agents/skills/kol-pricing-estimator
```

Expected: both symlinks are created. If either path already exists, inspect it with `ls -la .agents/skills` and keep it only if it points to the same canonical directory.

- [ ] **Step 3: Create plugin manifest**

Create `.claude-plugin/marketplace.json` with exactly:

```json
{
  "name": "kol-influencer-marketing-skills",
  "owner": {
    "name": "KOL Influencer Marketing Skills",
    "email": ""
  },
  "metadata": {
    "description": "Agent skills for KOL discovery keyword generation and influencer pricing estimation",
    "version": "0.1.0"
  },
  "plugins": [
    {
      "name": "kol-influencer-marketing-skills",
      "description": "KOL discovery keyword generation and influencer pricing estimation skills",
      "source": "./",
      "strict": false,
      "skills": [
        "./skills/kol-keyword-generator",
        "./skills/kol-pricing-estimator"
      ]
    }
  ]
}
```

- [ ] **Step 4: Verify skeleton paths**

Run:

```bash
test -d skills/kol-keyword-generator/references
test -d skills/kol-pricing-estimator/references
test "$(readlink .agents/skills/kol-keyword-generator)" = "../../skills/kol-keyword-generator"
test "$(readlink .agents/skills/kol-pricing-estimator)" = "../../skills/kol-pricing-estimator"
python3 -m json.tool .claude-plugin/marketplace.json >/dev/null
```

Expected: all commands exit `0`.

- [ ] **Step 5: Commit**

Run:

```bash
git add .claude-plugin/marketplace.json .agents/skills skills
git commit -m "Expose KOL skills through canonical and Codex paths" \
  -m "This creates the repository discovery skeleton before adding skill behavior. The canonical source remains under skills/ while Codex sees the same directories through project-level .agents/skills symlinks." \
  -m "Constraint: Support both baoyu-skills-style publication and Codex project-level discovery" \
  -m "Confidence: high" \
  -m "Scope-risk: narrow" \
  -m "Tested: Verified symlink targets and JSON manifest parsing" \
  -m "Not-tested: Skill content, added in later tasks"
```

Expected: commit succeeds.

---

### Task 2: Keyword Generator Skill

**Files:**
- Create: `skills/kol-keyword-generator/SKILL.md`
- Create: `skills/kol-keyword-generator/references/keyword-types.md`
- Create: `skills/kol-keyword-generator/references/output-template.md`

**Interfaces:**
- Consumes: canonical directory from Task 1 at `skills/kol-keyword-generator`
- Produces:
  - Skill frontmatter name: `kol-keyword-generator`
  - Reference links:
    - `references/keyword-types.md`
    - `references/output-template.md`
  - Output contract: product/ICP interpretation, platform keyword tables, search priority, exclusions, assumptions

- [ ] **Step 1: Create keyword skill main file**

Create `skills/kol-keyword-generator/SKILL.md` with:

```markdown
---
name: kol-keyword-generator
description: Generates short-tail KOL discovery keyword lists from product, ICP, competitors, and target platforms. Use when the user needs search keywords for finding influencers on YouTube, X, TikTok, Instagram, or similar platforms.
version: 0.1.0
---

# KOL 查询关键词生成

根据产品网站、产品描述、核心关键词、ICP 用户画像和目标平台，生成可用于查找 KOL/网红/创作者的短尾搜索关键词列表。

本 skill 不抓取平台数据，不自动搜索创作者；它负责把业务输入转成高质量、可执行的搜索关键词。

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
| 1 | `.kol-influencer-marketing-skills/kol-keyword-generator/EXTEND.md` | Project |
| 2 | `${XDG_CONFIG_HOME:-$HOME/.config}/kol-influencer-marketing-skills/kol-keyword-generator/EXTEND.md` | XDG |
| 3 | `$HOME/.kol-influencer-marketing-skills/kol-keyword-generator/EXTEND.md` | User home |

If none found, use these defaults:

| Setting | Default |
|---------|---------|
| `platforms` | `youtube,x,tiktok,instagram` |
| `language` | Match user's language |
| `keywords_per_group` | `10` |
| `keyword_style` | Short-tail first |

Supported preference keys: `platforms`, `language`, `keyword_groups`, `keywords_per_group`, `excluded_words`.

## Workflow

### Step 1: Collect Inputs

Collect the minimum useful context:

- Product website URL or product description
- Core product keywords
- ICP or target customer profile
- Target platforms

Optional context:

- Competitors or adjacent products
- Region or language
- Excluded terms
- Preferred number of keywords per group

If the product URL cannot be accessed, continue from the user's provided description and mark that assumption in the output.

### Step 2: Interpret Market Context

Summarize:

- Product category
- Core jobs-to-be-done
- ICP pains and buying intent
- Creator niches likely to influence the ICP
- Platform-specific search behavior

Keep this concise. The output is a keyword work product, not a market research memo.

### Step 3: Generate Keyword Groups

Read [references/keyword-types.md](references/keyword-types.md), then generate short-tail keywords for each applicable group:

- Product/category keywords
- Problem/pain keywords
- Scenario/use-case keywords
- Competitor/alternative keywords
- Creator identity keywords
- Platform-native hashtags or short phrases

Default to 10 keywords per group. Favor 1-4 word phrases. Use longer phrases only when they are natural platform search terms.

### Step 4: Adapt by Platform

For each target platform:

- YouTube: prioritize tutorial, review, comparison, niche educator, and use-case terms.
- X: prioritize expert identity, topic discussion, tool category, and thread-friendly terms.
- TikTok: prioritize short scene terms, creator niches, and hashtag-like phrases.
- Instagram: prioritize creator identity, niche tags, and visual use-case phrases.

### Step 5: Produce Output

Use [references/output-template.md](references/output-template.md). Include:

- Input interpretation
- Keyword tables by platform and type
- Recommended search priority
- Negative keywords or exclusions
- Assumptions and missing data notes

## Quality Checks

Before responding, verify:

- Each requested platform is covered.
- Each included keyword group has the requested count, defaulting to 10.
- Keywords are mostly short-tail.
- Competitor keywords are separated from generic category keywords.
- Exclusions are practical for search filtering.
- Assumptions are explicit when product, ICP, or platform context is incomplete.

## Extension Support

Custom configurations via EXTEND.md. See **Preferences (EXTEND.md)** for paths and supported options.
```

- [ ] **Step 2: Create keyword type reference**

Create `skills/kol-keyword-generator/references/keyword-types.md` with:

```markdown
# Keyword Types

Use these groups when generating KOL discovery keywords. Default to 10 keywords per group unless the user or EXTEND.md changes the count.

## Product/Category Keywords

Short product category terms that creators or users would use naturally.

Examples:

- AI product photography
- ecommerce tools
- Amazon seller tools
- listing optimization

## Problem/Pain Keywords

Short phrases describing the user's pain or bottleneck.

Examples:

- product photo editing
- listing conversion
- ad creative fatigue
- ecommerce automation

## Scenario/Use-Case Keywords

Search phrases tied to concrete workflows or contexts.

Examples:

- Amazon listing images
- Shopify product photos
- TikTok shop creatives
- marketplace launch

## Competitor/Alternative Keywords

Competitor names, alternative tools, or adjacent brands. Keep these separate because they are high-intent but can bias discovery.

Examples:

- Helium 10
- Jungle Scout
- Photoroom
- Glorify
- Claid.ai
- PicCopilot

## Creator Identity Keywords

Terms that identify creators with the right audience.

Examples:

- Amazon FBA coach
- ecommerce creator
- Shopify expert
- AI tools reviewer

## Platform-Native Hashtags or Short Phrases

Terms that fit platform search behavior.

Examples:

- #amazonfba
- #ecommercetips
- #aitools
- #productphotography

## Platform Adaptation Notes

| Platform | Keyword Bias |
|----------|--------------|
| YouTube | Tutorials, reviews, comparisons, educator niches |
| X | Expert identity, category discussions, build-in-public topics, tool commentary |
| TikTok | Hashtags, short scene terms, creator niches, trends |
| Instagram | Hashtags, visual niches, creator identity, use cases |
```

- [ ] **Step 3: Create keyword output template**

Create `skills/kol-keyword-generator/references/output-template.md` with:

```markdown
# Keyword Output Template

Use this structure for the final answer.

## 输入理解

- 产品/品类：
- ICP：
- 目标平台：
- 关键假设：

## 推荐搜索优先级

| Priority | Platform | Search Focus | Why |
|----------|----------|--------------|-----|
| 1 |  |  |  |
| 2 |  |  |  |
| 3 |  |  |  |

## 关键词列表

### Platform: YouTube

| Type | Keywords |
|------|----------|
| Product/category | `keyword 1`, `keyword 2`, `keyword 3`, `keyword 4`, `keyword 5`, `keyword 6`, `keyword 7`, `keyword 8`, `keyword 9`, `keyword 10` |
| Problem/pain | `keyword 1`, `keyword 2`, `keyword 3`, `keyword 4`, `keyword 5`, `keyword 6`, `keyword 7`, `keyword 8`, `keyword 9`, `keyword 10` |
| Scenario/use-case | `keyword 1`, `keyword 2`, `keyword 3`, `keyword 4`, `keyword 5`, `keyword 6`, `keyword 7`, `keyword 8`, `keyword 9`, `keyword 10` |
| Competitor/alternative | `keyword 1`, `keyword 2`, `keyword 3`, `keyword 4`, `keyword 5`, `keyword 6`, `keyword 7`, `keyword 8`, `keyword 9`, `keyword 10` |
| Creator identity | `keyword 1`, `keyword 2`, `keyword 3`, `keyword 4`, `keyword 5`, `keyword 6`, `keyword 7`, `keyword 8`, `keyword 9`, `keyword 10` |
| Platform-native | `keyword 1`, `keyword 2`, `keyword 3`, `keyword 4`, `keyword 5`, `keyword 6`, `keyword 7`, `keyword 8`, `keyword 9`, `keyword 10` |

Repeat the same table for X, TikTok, and Instagram when requested.

## 排除词

- `job`
- `hiring`
- `free`
- `course`

Adjust exclusions to the actual product and search goal.

## 使用建议

- Start with high-intent category and competitor terms.
- Use creator identity terms to find accounts, then inspect their recent content.
- Combine one category term with one platform-native term for broader discovery.

## 数据不足或假设

- List missing product, ICP, competitor, language, or geography context.
```

- [ ] **Step 4: Verify keyword skill references**

Run:

```bash
test -f skills/kol-keyword-generator/SKILL.md
test -f skills/kol-keyword-generator/references/keyword-types.md
test -f skills/kol-keyword-generator/references/output-template.md
rg -n "references/keyword-types.md|references/output-template.md" skills/kol-keyword-generator/SKILL.md
rg -n "^name: kol-keyword-generator$|^version: 0.1.0$" skills/kol-keyword-generator/SKILL.md
```

Expected: all commands exit `0`; `rg` prints matching lines.

- [ ] **Step 5: Commit**

Run:

```bash
git add skills/kol-keyword-generator
git commit -m "Define KOL keyword generation skill" \
  -m "This adds the Agent workflow and reference templates for generating platform-specific short-tail influencer discovery keywords from product and ICP context." \
  -m "Constraint: Keep keyword generation as a pure Agent skill without platform scraping" \
  -m "Confidence: high" \
  -m "Scope-risk: narrow" \
  -m "Tested: Verified SKILL.md frontmatter and reference links" \
  -m "Not-tested: Runtime skill invocation"
```

Expected: commit succeeds.

---

### Task 3: Pricing Estimator Skill

**Files:**
- Create: `skills/kol-pricing-estimator/SKILL.md`
- Create: `skills/kol-pricing-estimator/references/pricing-models.md`
- Create: `skills/kol-pricing-estimator/references/platform-benchmarks.md`
- Create: `skills/kol-pricing-estimator/references/case-log-template.md`
- Create: `skills/kol-pricing-estimator/references/output-template.md`

**Interfaces:**
- Consumes: canonical directory from Task 1 at `skills/kol-pricing-estimator`
- Produces:
  - Skill frontmatter name: `kol-pricing-estimator`
  - Model version: `v0.1-agent-estimate`
  - Required output fields: recommendation, input summary, formula, assumptions, calculation steps, confidence, risks, case log
  - Reference links:
    - `references/pricing-models.md`
    - `references/platform-benchmarks.md`
    - `references/case-log-template.md`
    - `references/output-template.md`

- [ ] **Step 1: Create pricing skill main file**

Create `skills/kol-pricing-estimator/SKILL.md` with:

````markdown
---
name: kol-pricing-estimator
description: Estimates reasonable KOL or influencer collaboration pricing with transparent Agent assumptions, versioned pricing models, and reusable case logs. Use when evaluating YouTube, TikTok, X, Instagram, or similar creator sponsorship quotes.
version: 0.1.0
---

# KOL 网红报价估算

根据创作者近期相关内容表现、平台、内容类型、受众匹配、竞品推广记录和转化假设，估算合理合作报价区间。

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

If none found, use documented defaults from `references/pricing-models.md` and `references/platform-benchmarks.md`.

Supported preference keys: `currency`, `value_per_signup`, `preferred_model_version`, `platform_benchmarks`, `coefficient_guidance`, `default_safety_margin`.

## Workflow

### Step 1: Collect Inputs

Collect:

- Platform
- Content type
- Recent relevant content views, ideally latest 10 comparable posts/videos
- Which content is relevant and why
- Product category and target ICP
- Known competitor or adjacent product promotion history
- Offsite click-through rate assumption, if known
- Signup conversion rate assumption, if known
- Vertical fit coefficient, if known
- Competitor promotion coefficient, if known
- Value per signup or target CPA
- Optional currency, negotiation safety margin, and campaign goal

If inputs are incomplete, proceed with labeled defaults only when the missing values are not critical. Ask for more information when views, platform, or value per signup are missing.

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

priceUpperBound = estimatedSignups × valuePerSignup
```

Adjust assumptions when the user's actual data is stronger than the defaults. Explain each adjustment.

### Step 3: Choose Effective Views

When multiple recent relevant content items are provided:

- Prefer median views as `effectiveRelevantViews`.
- Mention average, min, and max when they materially affect confidence.
- Lower confidence if there are fewer than 10 relevant examples.
- Exclude irrelevant viral or unrelated content when the user provides enough context to justify exclusion.

### Step 4: Select Benchmarks and Coefficients

Read [references/platform-benchmarks.md](references/platform-benchmarks.md).

For each parameter, state:

- Value used
- Source: user-provided, EXTEND.md, platform baseline, or Agent judgment
- Reason for using it
- Risk if the value is wrong

### Step 5: Calculate and Explain

Do the arithmetic directly in the response. Show each calculation step with numbers.

Use a practical recommendation range:

- Upper bound: `priceUpperBound`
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
- Every coefficient and conversion rate has a reason.
- Defaults are labeled as defaults.
- The calculation is arithmetically consistent.
- Case log values match the explanation.
- Missing data and uncertainty are visible to the user.
- No claim implies platform data was scraped automatically.

## Extension Support

Custom configurations via EXTEND.md. See **Preferences (EXTEND.md)** for paths and supported options.
````

- [ ] **Step 2: Create pricing models reference**

Create `skills/kol-pricing-estimator/references/pricing-models.md` with:

````markdown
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

priceUpperBound = estimatedSignups × valuePerSignup
```

## Parameter Definitions

| Field | Meaning |
|-------|---------|
| `effectiveRelevantViews` | Views from comparable, relevant recent content. Prefer median when multiple samples exist. |
| `offsiteCtr` | Estimated share of viewers who click from the platform to the product site or landing page. |
| `signupConversionRate` | Estimated share of offsite visitors who register or convert. |
| `verticalFitCoefficient` | Multiplier for audience and category match. |
| `competitorPromotionCoefficient` | Multiplier for proven ability to promote comparable products. |
| `valuePerSignup` | Maximum acceptable value per estimated registration or target CPA. |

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
````

- [ ] **Step 3: Create platform benchmarks reference**

Create `skills/kol-pricing-estimator/references/platform-benchmarks.md` with:

```markdown
# Platform Benchmarks

These are starting assumptions for `v0.1-agent-estimate`. They must be labeled as defaults when used.

| Platform / Content Type | Offsite CTR | Signup Conversion Rate | Notes |
|-------------------------|-------------|------------------------|-------|
| YouTube dedicated tutorial | `0.02` | `0.06` | Strongest fit when the content can explain workflow and value. |
| YouTube integration | `0.02` | `0.05` | Use for mid-roll, verbal mention, or lighter placement. |
| TikTok short video | `0.005` | `0.04` | Lower click depth; works better with simple, visual, impulse-friendly offers. |
| X post/thread | `0.02` | `0.05` | Works best when the creator has topic authority and clear CTA. |
| Instagram Reel/Post | `0.005` | `0.04` | Use as a provisional default; adjust when link mechanics or story placement are known. |

## Confidence Guidance

| Evidence | Confidence Impact |
|----------|-------------------|
| Recent comparable content sample size >= 10 | Increase confidence. |
| Only 1-3 relevant examples | Lower confidence. |
| Creator has direct competitor promotion history | Increase confidence for conversion assumptions. |
| Viral content is unrelated to the product category | Exclude it or lower effective views. |
| Real historical click or signup data is available | Prefer real data over platform defaults. |
```

- [ ] **Step 4: Create case log reference**

Create `skills/kol-pricing-estimator/references/case-log-template.md` with:

````markdown
# Case Log Template

Every pricing estimate should include a case log block. This makes later model evaluation possible.

```json
{
  "modelVersion": "v0.1-agent-estimate",
  "platform": "youtube",
  "contentType": "dedicated_tutorial",
  "creator": null,
  "viewsSample": [12000, 9800, 15100],
  "effectiveViews": 12000,
  "effectiveViewMethod": "median",
  "offsiteCtr": 0.02,
  "signupConversionRate": 0.06,
  "verticalFitCoefficient": 1.0,
  "competitorPromotionCoefficient": 1.0,
  "valuePerSignup": 25,
  "currency": "USD",
  "estimatedSignups": 14.4,
  "priceUpperBound": 360,
  "recommendedPriceRange": [250, 360],
  "confidence": "medium",
  "actualSignups": null,
  "actualCpa": null,
  "actualRevenue": null,
  "notes": "缺少真实点击数据，使用平台基准"
}
```

## Required Fields

| Field | Requirement |
|-------|-------------|
| `modelVersion` | Must be present. |
| `platform` | Must match the discussed platform. |
| `viewsSample` | Include all relevant view samples used. |
| `effectiveViews` | Must match the calculation. |
| `offsiteCtr` | Decimal format, e.g. `0.02` for 2%. |
| `signupConversionRate` | Decimal format, e.g. `0.06` for 6%. |
| `estimatedSignups` | Result of the model formula. |
| `priceUpperBound` | Result of `estimatedSignups × valuePerSignup`. |
| `actualSignups` | Keep `null` until real campaign data exists. |
| `actualCpa` | Keep `null` until real campaign data exists. |
````

- [ ] **Step 5: Create pricing output template**

Create `skills/kol-pricing-estimator/references/output-template.md` with:

````markdown
# Pricing Output Template

Use this structure for the final answer.

## 报价建议

- 建议报价区间：
- 合理报价上限：
- 置信度：
- 一句话理由：

## 输入摘要

| Field | Value |
|-------|-------|
| Platform |  |
| Content Type |  |
| Relevant Views |  |
| Product / ICP |  |
| Competitor Promotion Evidence |  |

## 使用模型

- `modelVersion`:
- Formula:

```text
estimatedSignups =
  effectiveRelevantViews
  × offsiteCtr
  × signupConversionRate
  × verticalFitCoefficient
  × competitorPromotionCoefficient

priceUpperBound = estimatedSignups × valuePerSignup
```

## 参数假设

| Parameter | Value | Source | Reason |
|-----------|-------|--------|--------|
| effectiveRelevantViews |  |  |  |
| offsiteCtr |  |  |  |
| signupConversionRate |  |  |  |
| verticalFitCoefficient |  |  |  |
| competitorPromotionCoefficient |  |  |  |
| valuePerSignup |  |  |  |

## 计算过程

```text
estimatedSignups = ...
priceUpperBound = ...
recommendedPriceRange = ...
```

## 风险和谈判建议

- 样本风险：
- 转化假设风险：
- 受众匹配风险：
- 谈判建议：

## Case Log

```json
{
  "modelVersion": "v0.1-agent-estimate",
  "platform": "",
  "contentType": "",
  "creator": null,
  "viewsSample": [],
  "effectiveViews": 0,
  "effectiveViewMethod": "median",
  "offsiteCtr": 0,
  "signupConversionRate": 0,
  "verticalFitCoefficient": 1,
  "competitorPromotionCoefficient": 1,
  "valuePerSignup": 0,
  "currency": "USD",
  "estimatedSignups": 0,
  "priceUpperBound": 0,
  "recommendedPriceRange": [0, 0],
  "confidence": "low",
  "actualSignups": null,
  "actualCpa": null,
  "actualRevenue": null,
  "notes": ""
}
```
````

- [ ] **Step 6: Verify pricing skill references and no script directory**

Run:

```bash
test -f skills/kol-pricing-estimator/SKILL.md
test -f skills/kol-pricing-estimator/references/pricing-models.md
test -f skills/kol-pricing-estimator/references/platform-benchmarks.md
test -f skills/kol-pricing-estimator/references/case-log-template.md
test -f skills/kol-pricing-estimator/references/output-template.md
test ! -d skills/kol-pricing-estimator/scripts
rg -n "references/pricing-models.md|references/platform-benchmarks.md|references/case-log-template.md|references/output-template.md" skills/kol-pricing-estimator/SKILL.md
rg -n "^name: kol-pricing-estimator$|^version: 0.1.0$|pure Agent|纯 Agent" skills/kol-pricing-estimator/SKILL.md
```

Expected: all commands exit `0`; `rg` prints matching lines.

- [ ] **Step 7: Commit**

Run:

```bash
git add skills/kol-pricing-estimator
git commit -m "Define Agent-only KOL pricing estimator skill" \
  -m "This adds a transparent Agent pricing workflow with versioned assumptions, platform benchmarks, and structured case logs for future calibration." \
  -m "Constraint: Pricing formula and coefficients are not stable enough for a v1 calculator script" \
  -m "Rejected: Add calculator script now | arithmetic is not the bottleneck and would slow model iteration" \
  -m "Confidence: high" \
  -m "Scope-risk: narrow" \
  -m "Directive: Keep pricing assumptions versioned in references until case data supports automation" \
  -m "Tested: Verified SKILL.md frontmatter, reference links, and absence of scripts directory" \
  -m "Not-tested: Runtime skill invocation"
```

Expected: commit succeeds.

---

### Task 4: README and End-to-End Verification

**Files:**
- Create: `README.md`
- Modify: none else unless verification reveals a broken path or reference from earlier tasks

**Interfaces:**
- Consumes:
  - `.claude-plugin/marketplace.json`
  - `.agents/skills/kol-keyword-generator`
  - `.agents/skills/kol-pricing-estimator`
  - `skills/kol-keyword-generator/SKILL.md`
  - `skills/kol-pricing-estimator/SKILL.md`
- Produces:
  - User-facing installation and usage guide
  - Final verification evidence

- [ ] **Step 1: Create README**

Create `README.md` with:

````markdown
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
````

- [ ] **Step 2: Verify all files exist**

Run:

```bash
test -f README.md
test -f .claude-plugin/marketplace.json
test -L .agents/skills/kol-keyword-generator
test -L .agents/skills/kol-pricing-estimator
test -f skills/kol-keyword-generator/SKILL.md
test -f skills/kol-keyword-generator/references/keyword-types.md
test -f skills/kol-keyword-generator/references/output-template.md
test -f skills/kol-pricing-estimator/SKILL.md
test -f skills/kol-pricing-estimator/references/pricing-models.md
test -f skills/kol-pricing-estimator/references/platform-benchmarks.md
test -f skills/kol-pricing-estimator/references/case-log-template.md
test -f skills/kol-pricing-estimator/references/output-template.md
```

Expected: all commands exit `0`.

- [ ] **Step 3: Verify manifest and discovery paths**

Run:

```bash
python3 -m json.tool .claude-plugin/marketplace.json >/dev/null
test "$(readlink .agents/skills/kol-keyword-generator)" = "../../skills/kol-keyword-generator"
test "$(readlink .agents/skills/kol-pricing-estimator)" = "../../skills/kol-pricing-estimator"
find .agents/skills -maxdepth 1 -type l -print
find skills -maxdepth 2 -name SKILL.md -print
```

Expected output includes:

```text
.agents/skills/kol-keyword-generator
.agents/skills/kol-pricing-estimator
skills/kol-keyword-generator/SKILL.md
skills/kol-pricing-estimator/SKILL.md
```

- [ ] **Step 4: Verify required references are linked**

Run:

```bash
rg -n "references/keyword-types.md|references/output-template.md" skills/kol-keyword-generator/SKILL.md
rg -n "references/pricing-models.md|references/platform-benchmarks.md|references/case-log-template.md|references/output-template.md" skills/kol-pricing-estimator/SKILL.md
```

Expected: matching lines for every reference file.

- [ ] **Step 5: Verify no v1 pricing script was added**

Run:

```bash
test ! -d skills/kol-pricing-estimator/scripts
rg -n "calculator script|scripts/main|main\\.ts" skills/kol-pricing-estimator README.md docs/superpowers/specs/2026-07-06-kol-influencer-marketing-skills-design.md
```

Expected: first command exits `0`. The `rg` output may mention that no calculator script exists in v1 or that a calculator is a future option; it must not instruct implementers to create `scripts/main.ts` for v1.

- [ ] **Step 6: Commit**

Run:

```bash
git add README.md .claude-plugin .agents skills
git commit -m "Document KOL skills usage and verify discovery paths" \
  -m "This completes the first usable skills repository by documenting Codex discovery, plugin-style registration, examples, limitations, and verification commands." \
  -m "Constraint: v1 skills are documentation-driven Agent workflows without platform scraping or pricing scripts" \
  -m "Confidence: high" \
  -m "Scope-risk: narrow" \
  -m "Tested: Manifest parsing, symlink targets, required files, reference links, and absence of pricing scripts" \
  -m "Not-tested: Live Agent runtime invocation"
```

Expected: commit succeeds.

---

## Final Verification

After all tasks are complete, run:

```bash
git status --short
python3 -m json.tool .claude-plugin/marketplace.json >/dev/null
test "$(readlink .agents/skills/kol-keyword-generator)" = "../../skills/kol-keyword-generator"
test "$(readlink .agents/skills/kol-pricing-estimator)" = "../../skills/kol-pricing-estimator"
find skills -maxdepth 2 -name SKILL.md -print
rg -n "^name: kol-keyword-generator$|^name: kol-pricing-estimator$" skills/*/SKILL.md
rg -n "references/" skills/*/SKILL.md
test ! -d skills/kol-pricing-estimator/scripts
```

Expected:

- `git status --short` shows only intentional untracked or modified files, if any.
- JSON manifest parses successfully.
- Both symlinks point to canonical skill directories.
- Both `SKILL.md` files exist and expose the expected names.
- Reference links are present in both skills.
- No pricing script directory exists.

## Self-Review Notes

- Spec coverage: Task 1 covers canonical and Codex discovery structure; Task 2 covers keyword generation; Task 3 covers Agent-only pricing, versioned models, platform benchmarks, and case logs; Task 4 covers README and end-to-end verification.
- Placeholder scan: the plan contains no unfinished placeholder markers or unspecified implementation steps. Template blanks are intentional output-template fields for runtime use.
- Type consistency: skill names, model version, symlink paths, and reference filenames are consistent across tasks.

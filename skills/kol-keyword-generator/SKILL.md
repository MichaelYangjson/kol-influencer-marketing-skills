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

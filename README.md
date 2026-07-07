# KOL Influencer Marketing Skills

English | [中文](#中文)

Agent skills for KOL / influencer marketing workflows. The repository follows a `baoyu-skills`-style structure and also supports Codex project-level discovery through `.agents/skills`.

## Available Skills

| Skill | Purpose |
|-------|---------|
| `kol-keyword-generator` | Generates short-tail KOL discovery keywords from product, ICP, competitors, and target platforms. |
| `kol-pricing-estimator` | Estimates influencer collaboration pricing with transparent Agent assumptions, versioned models, and reusable case logs. |

## Repository Layout

```text
skills/
├── kol-keyword-generator/
└── kol-pricing-estimator/

.agents/skills/
├── kol-keyword-generator -> ../../skills/kol-keyword-generator
└── kol-pricing-estimator -> ../../skills/kol-pricing-estimator
```

`skills/` is the canonical source for publishing and reuse. `.agents/skills/` exposes the same skills for Codex project-level discovery.

## Installation and Usage

### Option 1: Use This Repository Directly

Clone the repository and open Codex in the project directory. Codex can discover the skills from `.agents/skills`.

```bash
git clone <this-repo-url>
cd kol-influencer-marketing-skills
```

Then mention the skill by name:

```text
Use kol-keyword-generator to generate YouTube, X, TikTok, and Instagram KOL search keywords for this product...
```

```text
Use kol-pricing-estimator to estimate a reasonable YouTube sponsorship price from these recent video views, using 25 USD as the target CPA per acquired user...
```

### Option 2: Install Into Another Codex Project

To use these skills in another project, copy or symlink the skill directories into that project's `.agents/skills/` directory:

```bash
mkdir -p /path/to/your-project/.agents/skills
ln -s /path/to/kol-influencer-marketing-skills/skills/kol-keyword-generator \
  /path/to/your-project/.agents/skills/kol-keyword-generator
ln -s /path/to/kol-influencer-marketing-skills/skills/kol-pricing-estimator \
  /path/to/your-project/.agents/skills/kol-pricing-estimator
```

If symlinks are not suitable for your environment, copy the directories:

```bash
cp -R skills/kol-keyword-generator /path/to/your-project/.agents/skills/
cp -R skills/kol-pricing-estimator /path/to/your-project/.agents/skills/
```

### Option 3: Plugin-Style Registration

`.claude-plugin/marketplace.json` registers both canonical skill directories:

```text
./skills/kol-keyword-generator
./skills/kol-pricing-estimator
```

Agent runtimes that support plugin marketplace manifests can read skills from this file.

## Examples

### Keyword Generation

Example input:

```text
Product: AI product photography tool for ecommerce sellers
ICP: Amazon and Shopify sellers who need better listing images
Platforms: YouTube, X, TikTok, Instagram
Competitors: Photoroom, Glorify, Claid.ai, PicCopilot
Output: 10 short-tail keywords per type per platform
```

The skill outputs platform-specific keyword tables, recommended search priority, negative keywords, and assumptions.

### Pricing Estimate

Example input:

```text
Platform: YouTube
Content type: dedicated tutorial
Deliverable: about 5 minutes
Recent relevant views: 12000, 9800, 15100, 8700, 10200
Product: ecommerce AI image tool
Target CPA per acquired user: 25 USD
Known competitor history: mentioned Photoroom in one review
```

The skill outputs a recommended price range, formula, assumptions, calculation steps, confidence, risks, and a structured case log.

For TikTok estimates, use a short video within 1 minute by default. The baseline offsite CTR is `0.2%` (`0.002`), so 10,000 effective views produce about 20 landing visits before signup conversion.

Recommended quote upper bound is capped at `400 USD` by default, even when the formula produces a higher theoretical value. The skill should still show the uncapped formula result when it matters.

## Pricing Model Notes

`kol-pricing-estimator` is Agent-only in v1. It does not include a calculator script because CTR assumptions, signup conversion rates, vertical-fit coefficients, and competitor-promotion coefficients are expected to evolve.

Default reference formula:

```text
estimated signups = relevant effective views × offsite CTR × signup conversion rate × vertical fit coefficient × competitor promotion coefficient
price upper bound = estimated signups × target CPA per acquired user
```

Every estimate should include a `modelVersion` and case log. If target CPA per acquired user is not provided, the default is `25 USD`. Later, real campaign results can be added to fields such as `actualSignups`, `actualCpa`, and `actualRevenue` to calibrate future pricing models.

Default recommended quote cap: `400 USD`.

Default deliverable assumptions:

- YouTube sponsored/tutorial content: about 5 minutes.
- TikTok short video: within 1 minute.

## Limitations

- v1 does not automatically scrape YouTube, X, TikTok, Instagram, or other platforms.
- v1 does not include a hardcoded pricing calculator script.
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

---

## 中文

面向 KOL / influencer marketing 工作流的 Agent skills 仓库，参考 `baoyu-skills` 的目录组织方式，同时支持 Codex 项目级 `.agents/skills` 发现。

## 可用 Skills

| Skill | 用途 |
|-------|------|
| `kol-keyword-generator` | 根据产品、ICP、竞品和目标平台，生成用于查找 KOL/网红/创作者的短尾关键词列表。 |
| `kol-pricing-estimator` | 基于近期内容播放量、平台、内容类型、受众匹配和转化假设，估算 KOL 合作报价区间，并输出可回测 case log。 |

## 仓库结构

```text
skills/
├── kol-keyword-generator/
└── kol-pricing-estimator/

.agents/skills/
├── kol-keyword-generator -> ../../skills/kol-keyword-generator
└── kol-pricing-estimator -> ../../skills/kol-pricing-estimator
```

`skills/` 是 canonical source，适合发布和复用；`.agents/skills/` 是 Codex 项目级入口，指向同一份 skill 内容。

## 安装和使用

### 方式一：直接使用本仓库

克隆仓库后，在仓库目录里打开 Codex。Codex 会从 `.agents/skills` 发现这两个 skills。

```bash
git clone <this-repo-url>
cd kol-influencer-marketing-skills
```

然后直接在 Codex 里指定 skill 名称：

```text
Use kol-keyword-generator to generate YouTube, X, TikTok, and Instagram KOL search keywords for this product...
```

```text
Use kol-pricing-estimator to estimate a reasonable YouTube sponsorship price from these recent video views, using 25 USD as the target CPA per acquired user...
```

### 方式二：安装到其他 Codex 项目

如果你想在另一个项目中使用这些 skills，把需要的 skill 目录复制或软链接到目标项目的 `.agents/skills/`：

```bash
mkdir -p /path/to/your-project/.agents/skills
ln -s /path/to/kol-influencer-marketing-skills/skills/kol-keyword-generator \
  /path/to/your-project/.agents/skills/kol-keyword-generator
ln -s /path/to/kol-influencer-marketing-skills/skills/kol-pricing-estimator \
  /path/to/your-project/.agents/skills/kol-pricing-estimator
```

如果你的环境不适合使用软链接，也可以复制目录：

```bash
cp -R skills/kol-keyword-generator /path/to/your-project/.agents/skills/
cp -R skills/kol-pricing-estimator /path/to/your-project/.agents/skills/
```

### 方式三：插件式注册

`.claude-plugin/marketplace.json` 已注册两个 canonical skill 目录：

```text
./skills/kol-keyword-generator
./skills/kol-pricing-estimator
```

支持 plugin marketplace 的 Agent runtime 可以基于该 manifest 读取 skills。

## 使用示例

### KOL 查询关键词生成

输入示例：

```text
Product: AI product photography tool for ecommerce sellers
ICP: Amazon and Shopify sellers who need better listing images
Platforms: YouTube, X, TikTok, Instagram
Competitors: Photoroom, Glorify, Claid.ai, PicCopilot
Output: 10 short-tail keywords per type per platform
```

输出会包含：

- 产品和 ICP 理解
- 按平台和关键词类型组织的关键词表
- 推荐搜索优先级
- 排除词
- 数据不足或假设说明

### KOL 网红报价估算

输入示例：

```text
Platform: YouTube
Content type: dedicated tutorial
Deliverable: about 5 minutes
Recent relevant views: 12000, 9800, 15100, 8700, 10200
Product: ecommerce AI image tool
Target CPA per acquired user: 25 USD
Known competitor history: mentioned Photoroom in one review
```

输出会包含：

- 建议报价区间
- 合理报价上限
- 使用的公式和模型版本
- 每个参数的来源和理由
- 计算过程
- 置信度和风险说明
- 可保存的 case log

如果估算 TikTok 报价，默认内容规格是 1 分钟以内短视频。基准站外点击率使用 `0.2%`（`0.002`），所以 10,000 有效 views 约对应 20 次落地页访问，再进入注册转化计算。

默认推荐报价上限不超过 `400 USD`。即使公式算出的理论报价更高，也要展示未封顶结果，并把最终推荐上限控制在 `400 USD` 以内，除非用户明确覆盖该限制。

## 报价模型说明

`kol-pricing-estimator` v1 是纯 Agent skill，不包含报价脚本。原因是 CTR、注册转化率、垂直领域系数、竞品推广系数等假设仍需要通过实际投放结果持续校准。

默认参考公式：

```text
预估注册数 = 相关内容有效观看量 × 站外点击率 × 注册转化率 × 垂直领域系数 × 竞品推广系数
合理报价上限 = 预估注册数 × 单用户目标获客成本
```

每次报价都应输出 `modelVersion` 和 case log。如果没有提前提供单用户目标获客成本，默认使用 `25 USD`。后续可以把真实投放结果补充到 `actualSignups`、`actualCpa`、`actualRevenue` 等字段，用于优化模型。

默认推荐报价封顶：`400 USD`。

默认内容规格：

- YouTube 赞助/教程内容：约 5 分钟。
- TikTok 短视频：1 分钟以内。

## 限制

- v1 不自动抓取 YouTube、X、TikTok、Instagram 或其他平台数据。
- v1 不提供硬编码报价计算脚本。
- 近期播放量、内容相关性、实际投放结果等数据需要用户提供或另行收集。

## 开发验证

修改后可以运行：

```bash
python3 -m json.tool .claude-plugin/marketplace.json >/dev/null
test "$(readlink .agents/skills/kol-keyword-generator)" = "../../skills/kol-keyword-generator"
test "$(readlink .agents/skills/kol-pricing-estimator)" = "../../skills/kol-pricing-estimator"
find skills -name SKILL.md -print
rg -n "references/" skills/*/SKILL.md
test ! -d skills/kol-pricing-estimator/scripts
```

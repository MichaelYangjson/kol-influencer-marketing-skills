# Pricing Output Template

Use this structure for the final answer.

## 报价建议

- 建议报价区间：
- 公式报价上限：
- 推荐报价上限：
- 报价封顶：
- 置信度：
- 一句话理由：

## 输入摘要

| Field | Value |
|-------|-------|
| Platform |  |
| Content Type |  |
| Deliverable Duration / Format |  |
| Relevant Views |  |
| Product / ICP |  |
| Target CPA Per Acquired User |  |
| Max Recommended Price | 400 USD |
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

priceUpperBound = estimatedSignups × targetCpaPerAcquiredUser
recommendedUpperBound = min(priceUpperBound, maxRecommendedPrice)
```

## 参数假设

| Parameter | Value | Source | Reason |
|-----------|-------|--------|--------|
| deliverableContentSpec |  |  | YouTube default is about 5 minutes; TikTok default is within 1 minute |
| effectiveRelevantViews |  |  |  |
| offsiteCtr |  |  |  |
| signupConversionRate |  |  |  |
| verticalFitCoefficient |  |  |  |
| competitorPromotionCoefficient |  |  |  |
| targetCpaPerAcquiredUser | 25 USD | default unless user-provided | Single acquired-user CPA used to calculate the upper bound |
| maxRecommendedPrice | 400 USD | default unless user-provided | Recommended quote cap |

## 计算过程

```text
estimatedSignups = ...
priceUpperBound = ...
recommendedUpperBound = min(priceUpperBound, 400 USD)
recommendedPriceRange = ... to recommendedUpperBound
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
  "deliverableContentSpec": "",
  "creator": null,
  "viewsSample": [],
  "effectiveViews": 0,
  "effectiveViewMethod": "median",
  "offsiteCtr": 0,
  "signupConversionRate": 0,
  "verticalFitCoefficient": 1,
  "competitorPromotionCoefficient": 1,
  "targetCpaPerAcquiredUser": 25,
  "valuePerSignup": 25,
  "currency": "USD",
  "maxRecommendedPrice": 400,
  "estimatedSignups": 0,
  "priceUpperBound": 0,
  "recommendedUpperBound": 0,
  "recommendedPriceRange": [0, 0],
  "confidence": "low",
  "actualSignups": null,
  "actualCpa": null,
  "actualRevenue": null,
  "notes": ""
}
```

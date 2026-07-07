# Case Log Template

Every pricing estimate should include a case log block. This makes later model evaluation possible.

```json
{
  "modelVersion": "v0.1-agent-estimate",
  "platform": "youtube",
  "contentType": "dedicated_tutorial",
  "deliverableContentSpec": "about 5 minutes",
  "creator": null,
  "viewsSample": [12000, 9800, 15100],
  "effectiveViews": 12000,
  "effectiveViewMethod": "median",
  "offsiteCtr": 0.02,
  "signupConversionRate": 0.06,
  "verticalFitCoefficient": 1.0,
  "competitorPromotionCoefficient": 1.0,
  "targetCpaPerAcquiredUser": 25,
  "valuePerSignup": 25,
  "currency": "USD",
  "maxRecommendedPrice": 400,
  "estimatedSignups": 14.4,
  "priceUpperBound": 360,
  "recommendedUpperBound": 360,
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
| `deliverableContentSpec` | Content duration or format used for the quote. Defaults: YouTube about 5 minutes; TikTok within 1 minute. |
| `viewsSample` | Include all relevant view samples used. |
| `effectiveViews` | Must match the calculation. |
| `offsiteCtr` | Decimal format, e.g. `0.02` for 2%. |
| `signupConversionRate` | Decimal format, e.g. `0.06` for 6%. |
| `targetCpaPerAcquiredUser` | Maximum acceptable cost per acquired user. Default to `25` USD when missing. |
| `valuePerSignup` | Backward-compatible alias for `targetCpaPerAcquiredUser`. |
| `maxRecommendedPrice` | Quote cap. Default to `400` USD unless explicitly overridden. |
| `estimatedSignups` | Result of the model formula. |
| `priceUpperBound` | Result of `estimatedSignups × targetCpaPerAcquiredUser`. |
| `recommendedUpperBound` | Result of `min(priceUpperBound, maxRecommendedPrice)`. |
| `actualSignups` | Keep `null` until real campaign data exists. |
| `actualCpa` | Keep `null` until real campaign data exists. |

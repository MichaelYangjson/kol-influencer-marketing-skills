# Platform Benchmarks

These are starting assumptions for `v0.1-agent-estimate`. They must be labeled as defaults when used.

## Baseline Conversion Funnel

Use 10,000 effective views or impressions as the normalized comparison unit.

| Platform / Content Type | Default Content Spec | Effective Exposure Unit | Offsite CTR | Landing Visits | Signup Conversion Rate | Estimated Signups |
|-------------------------|----------------------|-------------------------|-------------|----------------|------------------------|-------------------|
| YouTube dedicated tutorial | About 5 minutes | 10,000 views | `0.02` | 200 | `0.06` | About 12 |
| YouTube integration | About 5 minutes or a clear integrated segment | 10,000 views | `0.02` | 200 | `0.05` | About 10 |
| TikTok short video | Within 1 minute | 10,000 views | `0.002` | 20 | `0.04` | About 0.8 |
| X post/thread | Post or thread | 10,000 impressions | `0.02` | 200 | `0.05` | About 10 |
| Instagram Reel/Post | Short-form reel or post | 10,000 views/impressions | `0.005` | 50 | `0.04` | About 2 |

## Notes

- `Landing Visits = Effective Exposure Unit × Offsite CTR`.
- `Estimated Signups = Landing Visits × Signup Conversion Rate`.
- TikTok defaults use `0.2%` offsite CTR (`0.002`) and content within 1 minute.
- YouTube quote estimates assume roughly 5-minute sponsored/tutorial content unless the user provides a different deliverable.
- When a creator proposes a different content length or deliverable bundle, adjust the quote range explicitly instead of silently reusing the baseline.

## Confidence Guidance

| Evidence | Confidence Impact |
|----------|-------------------|
| Recent comparable content sample size >= 10 | Increase confidence. |
| Only 1-3 relevant examples | Lower confidence. |
| Creator has direct competitor promotion history | Increase confidence for conversion assumptions. |
| Viral content is unrelated to the product category | Exclude it or lower effective views. |
| Real historical click or signup data is available | Prefer real data over platform defaults. |

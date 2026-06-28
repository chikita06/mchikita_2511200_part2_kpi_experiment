# Hypothesis Test Notes

## Business Decision

Determine whether the new landing page (Treatment) leads to a higher paid conversion rate than the existing landing page (Control). If the treatment significantly improves conversions, it should be considered for rollout to all users.

## Null Hypothesis (H₀)

There is no statistically significant difference in the paid conversion rate between the Control group and the Treatment group.

**H₀:** pₜᵣₑₐₜₘₑₙₜ = p꜀ₒₙₜᵣₒₗ

## Alternative Hypothesis (H₁)

The Treatment group has a higher paid conversion rate than the Control group.

**H₁:** pₜᵣₑₐₜₘₑₙₜ > p꜀ₒₙₜᵣₒₗ

## Type of Test

**One-tailed Two-Proportion Z-Test**

A one-tailed test is appropriate because the business objective is to determine whether the new landing page improves the paid conversion rate compared to the existing version.

## Significance Level

**α = 0.05 (5%)**

A 5% significance level is commonly used in A/B testing to determine whether the observed improvement is statistically significant.

## Metric Being Tested

**Paid Conversion Rate**

Formula:

Paid Conversion Rate = Number of Converted Users ÷ Total Users

## Reason for Choosing This Metric

Paid conversion rate is the primary business success metric because it directly measures the percentage of users who become paying customers. An increase in this metric directly impacts revenue and business growth, making it the most appropriate metric for evaluating the effectiveness of the new landing page.

## Interpretation Logic

* If the p-value is less than 0.05, reject the null hypothesis.
* Conclude that the Treatment page significantly improves the paid conversion rate.
* Recommend deploying the Treatment version to all users.

Otherwise:

* Fail to reject the null hypothesis.
* Conclude that there is insufficient statistical evidence that the Treatment improves paid conversions.
* Recommend further experimentation or collecting additional data before rollout.

---

# Hypothesis Test Results

## Test Summary

| Group     | Converted Users | Total Users | Paid Conversion Rate |
| --------- | --------------: | ----------: | -------------------: |
| Control   |              22 |         693 |                3.17% |
| Treatment |              50 |         715 |                6.99% |

## Statistical Test

* **Test Used:** One-tailed Two-Proportion Z-Test
* **Pooled Proportion:** 0.051136364
* **Standard Error:** 0.011742174
* **Z Statistic:** 3.251871262
* **P-value:** 0.00057324
* **Significance Level (α):** 0.05

## Decision Rule

Reject the null hypothesis if the p-value is less than the significance level (0.05).

## Test Result

The calculated p-value (0.00057324) is significantly lower than the significance level of 0.05. Therefore, the null hypothesis is rejected.

This indicates that the increase in paid conversion rate observed in the Treatment group is statistically significant and is unlikely to have occurred by random chance.

## Business Interpretation

The Treatment group achieved a paid conversion rate of **6.99%**, compared with **3.17%** for the Control group. The hypothesis test confirms that this improvement is statistically significant.

Based on these results, the new landing page demonstrates a meaningful improvement in paid conversions. Therefore, the business should consider rolling out the Treatment version to all users while continuing to monitor other key metrics such as revenue, refunds, and customer support after deployment.
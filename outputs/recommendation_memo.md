# Recommendation Memo - Part 2 KPI Framework and Experiment Analysis

## Executive summary
The treatment onboarding campaign produced a statistically meaningful improvement in paid conversion rate. Paid conversion increased from **3.19%** in Control to **7.04%** in Treatment, an absolute lift of **3.85%**. The one-tailed two-proportion z-test produced p-value **0.000549**, which is below the 0.05 threshold.

The recommendation is: **Launch only for selected segments with support safeguards**. The campaign should not be launched blindly to all users until the support burden is addressed.

## North Star metric
The North Star metric is **paid conversion rate** because the business decision is whether the new onboarding experience converts more users into paying customers.

Supporting metrics include landing visit rate, trial start rate, onboarding completion, ARPU, engagement score, support tickets, refunds, and days to convert. These are drivers or guardrails rather than the main decision metric.

## KPI tree explanation
The KPI tree in `outputs/kpi_tree.png` breaks paid conversion rate into activation drivers, revenue drivers, and experience drivers. Guardrails include refund rate, support ticket rate, and days to convert.

## Experiment result summary
- Control users: 690
- Treatment users: 710
- Control paid conversions: 22
- Treatment paid conversions: 50
- Paid conversion absolute lift: 3.85%
- Treatment ARPU: 54.25; Control ARPU: 51.97

## Hypothesis test interpretation
The test rejects the null hypothesis at alpha 0.05. The result supports the view that the treatment improves conversion.

## Guardrail analysis
- Refund rate increased from 0.00% to 0.42%; monitor closely.
- Support ticket rate increased from 14.78% to 24.79%; this is the largest risk.
- Average days to convert improved from 8.86 to 6.40 days.
- Engagement score improved from 57.03 to 62.94.

## Segment-level insight
The strongest conversion lift appears in Free plan users and Referral traffic, while Social traffic does not show the same positive conversion lift. This supports a controlled rollout rather than a universal launch.

## Final recommendation
**Launch only for selected segments with support safeguards.** Prioritise segments showing conversion lift and acceptable revenue quality, then improve the onboarding support experience before broader rollout.

## Risks and limitations
- Duplicate users were exact duplicates and removed from analysis.
- Missing device type and traffic source were filled as `Unknown` for segment analysis.
- The test supports association between treatment and conversion lift within this experiment, but operational rollout may change behavior.
- The support ticket increase could raise costs or hurt user experience.

## Next steps
- Investigate why support tickets increased.
- Review onboarding content, FAQs, and in-product help.
- Launch to high-performing segments first, then retest after support fixes.

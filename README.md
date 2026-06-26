# Part 2: KPI Framework, Business Experiment Analysis & Decision Recommendation

## Business context
A subscription-based digital product company tested a new onboarding and activation campaign. Users were split between Control and Treatment groups. Leadership needs to decide whether the treatment should be launched more broadly.

## Dataset description
- Dataset: `data/campaign_experiment_data.xlsx`
- Raw rows: 1,408
- Rows after exact duplicate removal: 1,400
- Control users: 690
- Treatment users: 710

## North Star metric selected
The North Star metric is **paid conversion rate**. It directly measures whether users become paying customers after exposure to the onboarding experience.

Optimising this metric blindly could create risk if conversion increases by pushing low-quality customers, increasing refund requests, or creating support burden.

## KPI tree summary
The KPI tree breaks paid conversion into activation drivers, revenue drivers, and experience drivers. Guardrails include refund rate, support ticket rate, and days to convert.

## Experiment analysis approach
- Removed exact duplicate user rows.
- Checked group counts and segment balance.
- Validated binary fields.
- Filled missing device type and traffic source as `Unknown` for segment reporting.
- Flagged missing engagement score and prepared a median-filled version for analysis.
- Compared Control vs Treatment across conversion, engagement, revenue, refunds, and support metrics.

## Hypothesis test summary
A one-tailed two-proportion z-test was used for paid conversion rate.
- Control conversion rate: 3.19%
- Treatment conversion rate: 7.04%
- P-value: 0.000549
- Result: Reject H0; treatment conversion is higher.

## Guardrail metrics considered
- Refund rate
- Support ticket rate
- Average days to convert
- Average engagement score
- Revenue per converted user
- Segment-level declines

## Final recommendation
**Launch only for selected segments with support safeguards.** The treatment improves conversion, but the increased support ticket rate means a full launch should wait until support issues are addressed.

## Assumptions and limitations
- Exact duplicate users were removed.
- Missing days to convert for non-converted users were considered expected.
- Segment-level findings are directional and should be treated carefully where sample sizes are small.
- The result is experimental evidence, but operational rollout should still be monitored.

## Screenshots included
- `screenshots/summary_metrics.png`
- `screenshots/hypothesis_test_output.png`
- `screenshots/kpi_tree_preview.png`

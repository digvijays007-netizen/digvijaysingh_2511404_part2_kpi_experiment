# Hypothesis Test Notes - Part 2

## Metric being tested
The primary metric tested is **paid conversion rate**, calculated as converted paid users divided by total users.

## Hypotheses
- Null hypothesis (H0): The treatment paid conversion rate is less than or equal to the control paid conversion rate.
- Alternate hypothesis (H1): The treatment paid conversion rate is greater than the control paid conversion rate.

## Test direction and significance level
- Test type: One-tailed two-proportion z-test.
- Significance level: 0.05.
- Reason: Leadership is deciding whether the new onboarding campaign improves conversion, so the evidence needed is directional improvement.

## Test inputs
- Control users: 690
- Treatment users: 710
- Control paid conversions: 22
- Treatment paid conversions: 50
- Control paid conversion rate: 3.19%
- Treatment paid conversion rate: 7.04%

## Test output
- Absolute lift: 3.85%
- Relative lift: 120.87%
- Z statistic: 3.2640
- One-tailed p-value: 0.000549
- 95% confidence interval for absolute lift: 1.56% to 6.15%

## Decision rule
If p-value < 0.05, reject H0 and conclude that the treatment improved paid conversion rate.

## Interpretation
The p-value is below 0.05, so the experiment provides statistically meaningful evidence that the treatment improves paid conversion. However, business launch should also consider guardrails because support ticket rate increased materially in the treatment group.

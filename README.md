# Simple Linear Regression & Statistical Inference from Scratch (R)

An implementation of **Ordinary Least Squares (OLS) Simple Linear Regression** and **Regression Through the Origin (RTO)** in **R**, demonstrating manual analytical derivations of standard errors, confidence intervals, and two-sided $t$-test $p$-values alongside built-in `lm()` diagnostics.

## Key Analytical Components

1. **OLS vs. Regression Through the Origin (`Salary ~ YearsExperience`):**
   - Fitted both a standard linear model (`lm(Salary ~ YearsExperience)`) and a zero-intercept specification (`lm(Salary ~ 0 + YearsExperience)`), visualizing fitted regression lines, predicted values, and residuals.

2. **From-Scratch Confidence Intervals & Hypothesis Testing:**
   - Manually computed Mean Squared Error ($MSE$), sum of squares ($SS_X$), and 95% Student-$t$ confidence intervals for both slope ($\hat{\beta}_1$) and intercept ($\hat{\beta}_0$), verifying exact alignment with `confint()`.
   - Derived $t$-statistics ($t_0$) and two-tailed $p$-values analytically using the cumulative $t$-distribution (`pt()`) to test parameter significance ($H_0: \beta_j = 0$).
   - Extended manual variance ($MSE = \frac{\mathbf{e}^T\mathbf{e}}{n-1}$) and confidence interval calculations to the no-intercept model.

## Tech Stack
- **Language:** Base R (`stats`, `graphics`)

## Files
- `simple_linear_regression_inference.R`: Complete R script containing OLS and zero-intercept modeling, diagnostic plots, and manual inference calculations.

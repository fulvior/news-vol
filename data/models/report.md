# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-09, 1786 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9311 | – | – | – | – | – |
| LHAR + attention | 0.9325 | +0.0014 | 0.0104 | – | – | – |
| LHAR + attention + tone | 0.9469 | +0.0158 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9475 | +0.0164 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9334 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9359 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0072 (95% bootstrap -0.0116 to -0.0022)
- equity_markets tone: +0.0395 (95% bootstrap +0.0343 to +0.0463)

**Forecast** (2019-09-23 to 2026-12-09, 1789 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9315 | – | – | – | – | – |
| LHAR + attention | 0.9318 | +0.0003 | 0.4091 | -0.0088 | 0.875 | 0.959 |
| LHAR + attention + tone | 0.9324 | +0.0009 | 0.0280 | -0.0141 | 0.901 | 0.952 |
| LHAR + attention, tone, dispersion, novelty | 0.9336 | +0.0021 | 0.0004 | -0.0400 | 0.998 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9322 | +0.0008 | 0.0237 | -0.0130 | 0.915 | 0.953 |
| LHAR + GDELT theme shares and tone | 0.9321 | +0.0007 | 0.2345 | -0.0333 | 0.996 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-09, 1787 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9395 | – | – | – | – | – |
| LHAR + attention | 0.9405 | +0.0010 | 0.0426 | – | – | – |
| LHAR + attention + tone | 0.9624 | +0.0229 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9631 | +0.0236 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9418 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9497 | +0.0102 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0441 (95% bootstrap +0.0387 to +0.0496)

**Forecast** (2019-09-23 to 2026-12-09, 1790 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9398 | – | – | – | – | – |
| LHAR + attention | 0.9402 | +0.0004 | 0.2596 | -0.0252 | 0.969 | 0.964 |
| LHAR + attention + tone | 0.9406 | +0.0008 | 0.0382 | -0.0445 | 0.992 | 0.991 |
| LHAR + attention, tone, dispersion, novelty | 0.9413 | +0.0014 | 0.0211 | -0.0804 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9404 | +0.0006 | 0.2481 | -0.0435 | 0.996 | 0.993 |
| LHAR + GDELT theme shares and tone | 0.9406 | +0.0007 | 0.0807 | -0.0427 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-09, 1786 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5199 | – | – | – | – | – |
| LHAR + attention | 0.5341 | +0.0142 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5807 | +0.0608 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5893 | +0.0695 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5348 | +0.0149 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5592 | +0.0393 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0403 (95% bootstrap +0.0242 to +0.0612)
- equity_markets tone: +0.1350 (95% bootstrap +0.1139 to +0.1544)

**Forecast** (2019-09-23 to 2026-12-09, 1789 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5190 | – | – | – | – | – |
| LHAR + attention | 0.5225 | +0.0036 | 0.0339 | -0.0044 | 0.767 | 0.002 |
| LHAR + attention + tone | 0.5327 | +0.0137 | 0.0000 | +0.0105 | 0.157 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5374 | +0.0185 | 0.0000 | -0.0097 | 0.772 | 0.125 |
| LHAR + attention + tone, without equity-market news | 0.5249 | +0.0059 | 0.0364 | -0.0067 | 0.792 | 0.067 |
| LHAR + GDELT theme shares and tone | 0.5317 | +0.0128 | 0.0000 | -0.0150 | 0.862 | 0.909 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0617 (95% bootstrap +0.0326 to +0.0886)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-09, 1787 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4824 | – | – | – | – | – |
| LHAR + attention | 0.4927 | +0.0102 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5359 | +0.0535 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5448 | +0.0623 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4944 | +0.0120 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5270 | +0.0446 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1123 (95% bootstrap +0.0877 to +0.1361)

**Forecast** (2019-09-23 to 2026-12-09, 1790 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4817 | – | – | – | – | – |
| LHAR + attention | 0.4873 | +0.0056 | 0.0052 | -0.0188 | 0.964 | 0.484 |
| LHAR + attention + tone | 0.4960 | +0.0142 | 0.0000 | -0.0135 | 0.842 | 0.632 |
| LHAR + attention, tone, dispersion, novelty | 0.5009 | +0.0191 | 0.0000 | -0.0477 | 0.996 | 0.920 |
| LHAR + attention + tone, without equity-market news | 0.4924 | +0.0107 | 0.0000 | -0.0201 | 0.935 | 0.863 |
| LHAR + GDELT theme shares and tone | 0.4901 | +0.0084 | 0.0030 | -0.0170 | 0.947 | 0.019 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0392 (95% bootstrap +0.0159 to +0.0635)

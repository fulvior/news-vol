# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-08, 1785 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9311 | – | – | – | – | – |
| LHAR + attention | 0.9325 | +0.0014 | 0.0108 | – | – | – |
| LHAR + attention + tone | 0.9469 | +0.0158 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9475 | +0.0164 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9334 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9360 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0072 (95% bootstrap -0.0113 to -0.0020)
- equity_markets tone: +0.0395 (95% bootstrap +0.0335 to +0.0462)

**Forecast** (2019-09-23 to 2026-12-08, 1788 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9315 | – | – | – | – | – |
| LHAR + attention | 0.9318 | +0.0003 | 0.4233 | -0.0090 | 0.878 | 0.960 |
| LHAR + attention + tone | 0.9324 | +0.0009 | 0.0297 | -0.0143 | 0.904 | 0.953 |
| LHAR + attention, tone, dispersion, novelty | 0.9336 | +0.0021 | 0.0005 | -0.0402 | 0.998 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9322 | +0.0008 | 0.0248 | -0.0132 | 0.917 | 0.954 |
| LHAR + GDELT theme shares and tone | 0.9322 | +0.0007 | 0.2352 | -0.0333 | 0.996 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-08, 1786 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9395 | – | – | – | – | – |
| LHAR + attention | 0.9406 | +0.0010 | 0.0438 | – | – | – |
| LHAR + attention + tone | 0.9624 | +0.0229 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9631 | +0.0236 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9418 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9498 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0442 (95% bootstrap +0.0388 to +0.0499)

**Forecast** (2019-09-23 to 2026-12-08, 1789 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9399 | – | – | – | – | – |
| LHAR + attention | 0.9403 | +0.0004 | 0.2585 | -0.0253 | 0.969 | 0.964 |
| LHAR + attention + tone | 0.9406 | +0.0008 | 0.0364 | -0.0443 | 0.992 | 0.990 |
| LHAR + attention, tone, dispersion, novelty | 0.9413 | +0.0014 | 0.0180 | -0.0800 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9404 | +0.0006 | 0.2480 | -0.0436 | 0.996 | 0.993 |
| LHAR + GDELT theme shares and tone | 0.9406 | +0.0007 | 0.0793 | -0.0426 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-08, 1785 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5201 | – | – | – | – | – |
| LHAR + attention | 0.5340 | +0.0139 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5807 | +0.0605 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5893 | +0.0692 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5348 | +0.0147 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5591 | +0.0390 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0395 (95% bootstrap +0.0228 to +0.0605)
- equity_markets tone: +0.1350 (95% bootstrap +0.1116 to +0.1562)

**Forecast** (2019-09-23 to 2026-12-08, 1788 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5192 | – | – | – | – | – |
| LHAR + attention | 0.5228 | +0.0036 | 0.0347 | -0.0045 | 0.768 | 0.002 |
| LHAR + attention + tone | 0.5332 | +0.0139 | 0.0000 | +0.0110 | 0.145 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5378 | +0.0186 | 0.0000 | -0.0094 | 0.765 | 0.119 |
| LHAR + attention + tone, without equity-market news | 0.5253 | +0.0061 | 0.0327 | -0.0064 | 0.782 | 0.061 |
| LHAR + GDELT theme shares and tone | 0.5318 | +0.0126 | 0.0000 | -0.0156 | 0.872 | 0.916 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0621 (95% bootstrap +0.0307 to +0.0900)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-08, 1786 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4824 | – | – | – | – | – |
| LHAR + attention | 0.4927 | +0.0102 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5359 | +0.0535 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5448 | +0.0623 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4944 | +0.0120 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5271 | +0.0446 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1124 (95% bootstrap +0.0892 to +0.1364)

**Forecast** (2019-09-23 to 2026-12-08, 1789 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4817 | – | – | – | – | – |
| LHAR + attention | 0.4873 | +0.0056 | 0.0052 | -0.0188 | 0.964 | 0.484 |
| LHAR + attention + tone | 0.4960 | +0.0143 | 0.0000 | -0.0134 | 0.840 | 0.631 |
| LHAR + attention, tone, dispersion, novelty | 0.5009 | +0.0192 | 0.0000 | -0.0477 | 0.996 | 0.920 |
| LHAR + attention + tone, without equity-market news | 0.4924 | +0.0107 | 0.0000 | -0.0201 | 0.935 | 0.863 |
| LHAR + GDELT theme shares and tone | 0.4901 | +0.0084 | 0.0030 | -0.0169 | 0.947 | 0.019 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0394 (95% bootstrap +0.0155 to +0.0620)

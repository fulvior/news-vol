# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-29, 1799 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9305 | – | – | – | – | – |
| LHAR + attention | 0.9319 | +0.0014 | 0.0087 | – | – | – |
| LHAR + attention + tone | 0.9462 | +0.0158 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9468 | +0.0164 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9328 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9352 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0070 (95% bootstrap -0.0111 to -0.0019)
- equity_markets tone: +0.0393 (95% bootstrap +0.0341 to +0.0457)

**Forecast** (2019-09-23 to 2026-12-29, 1802 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9308 | – | – | – | – | – |
| LHAR + attention | 0.9311 | +0.0003 | 0.4747 | -0.0092 | 0.887 | 0.965 |
| LHAR + attention + tone | 0.9317 | +0.0009 | 0.0447 | -0.0151 | 0.919 | 0.959 |
| LHAR + attention, tone, dispersion, novelty | 0.9329 | +0.0021 | 0.0003 | -0.0399 | 0.999 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9315 | +0.0007 | 0.0446 | -0.0141 | 0.933 | 0.961 |
| LHAR + GDELT theme shares and tone | 0.9314 | +0.0006 | 0.3727 | -0.0343 | 0.997 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-29, 1799 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9391 | – | – | – | – | – |
| LHAR + attention | 0.9402 | +0.0010 | 0.0437 | – | – | – |
| LHAR + attention + tone | 0.9622 | +0.0231 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9629 | +0.0238 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9414 | +0.0022 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9494 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0443 (95% bootstrap +0.0392 to +0.0500)

**Forecast** (2019-09-23 to 2026-12-29, 1802 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9395 | – | – | – | – | – |
| LHAR + attention | 0.9399 | +0.0004 | 0.2609 | -0.0250 | 0.969 | 0.965 |
| LHAR + attention + tone | 0.9402 | +0.0008 | 0.0541 | -0.0445 | 0.993 | 0.991 |
| LHAR + attention, tone, dispersion, novelty | 0.9409 | +0.0014 | 0.0252 | -0.0796 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9400 | +0.0005 | 0.3051 | -0.0435 | 0.996 | 0.994 |
| LHAR + GDELT theme shares and tone | 0.9402 | +0.0007 | 0.0796 | -0.0423 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-29, 1799 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5192 | – | – | – | – | – |
| LHAR + attention | 0.5336 | +0.0144 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5797 | +0.0605 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5884 | +0.0692 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5348 | +0.0155 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5578 | +0.0386 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0406 (95% bootstrap +0.0243 to +0.0609)
- equity_markets tone: +0.1337 (95% bootstrap +0.1129 to +0.1538)

**Forecast** (2019-09-23 to 2026-12-29, 1802 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5183 | – | – | – | – | – |
| LHAR + attention | 0.5219 | +0.0036 | 0.0288 | -0.0043 | 0.760 | 0.002 |
| LHAR + attention + tone | 0.5321 | +0.0138 | 0.0000 | +0.0105 | 0.154 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5369 | +0.0186 | 0.0000 | -0.0093 | 0.765 | 0.120 |
| LHAR + attention + tone, without equity-market news | 0.5247 | +0.0064 | 0.0205 | -0.0052 | 0.739 | 0.052 |
| LHAR + GDELT theme shares and tone | 0.5311 | +0.0128 | 0.0000 | -0.0147 | 0.858 | 0.900 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0601 (95% bootstrap +0.0294 to +0.0872)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-29, 1799 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4809 | – | – | – | – | – |
| LHAR + attention | 0.4916 | +0.0107 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5346 | +0.0538 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5437 | +0.0628 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4933 | +0.0124 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5257 | +0.0448 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- growth_labor attention: +0.0286 (95% bootstrap +0.0090 to +0.0477)
- equity_markets tone: +0.1119 (95% bootstrap +0.0879 to +0.1360)

**Forecast** (2019-09-23 to 2026-12-29, 1802 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4801 | – | – | – | – | – |
| LHAR + attention | 0.4857 | +0.0055 | 0.0058 | -0.0187 | 0.965 | 0.490 |
| LHAR + attention + tone | 0.4941 | +0.0140 | 0.0000 | -0.0139 | 0.852 | 0.632 |
| LHAR + attention, tone, dispersion, novelty | 0.4987 | +0.0186 | 0.0000 | -0.0489 | 0.997 | 0.924 |
| LHAR + attention + tone, without equity-market news | 0.4907 | +0.0105 | 0.0000 | -0.0202 | 0.937 | 0.866 |
| LHAR + GDELT theme shares and tone | 0.4880 | +0.0079 | 0.0086 | -0.0185 | 0.962 | 0.019 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0390 (95% bootstrap +0.0176 to +0.0625)

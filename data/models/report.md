# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-31, 1801 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9304 | – | – | – | – | – |
| LHAR + attention | 0.9319 | +0.0014 | 0.0079 | – | – | – |
| LHAR + attention + tone | 0.9462 | +0.0158 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9468 | +0.0164 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9328 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9352 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0070 (95% bootstrap -0.0113 to -0.0020)
- equity_markets tone: +0.0394 (95% bootstrap +0.0338 to +0.0458)

**Forecast** (2019-09-23 to 2026-12-31, 1804 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9308 | – | – | – | – | – |
| LHAR + attention | 0.9311 | +0.0003 | 0.5171 | -0.0095 | 0.896 | 0.967 |
| LHAR + attention + tone | 0.9316 | +0.0008 | 0.0516 | -0.0154 | 0.923 | 0.961 |
| LHAR + attention, tone, dispersion, novelty | 0.9329 | +0.0021 | 0.0003 | -0.0397 | 0.998 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9315 | +0.0007 | 0.0498 | -0.0143 | 0.937 | 0.963 |
| LHAR + GDELT theme shares and tone | 0.9314 | +0.0006 | 0.3343 | -0.0340 | 0.997 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-30, 1800 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9392 | – | – | – | – | – |
| LHAR + attention | 0.9402 | +0.0010 | 0.0437 | – | – | – |
| LHAR + attention + tone | 0.9622 | +0.0231 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9629 | +0.0237 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9414 | +0.0022 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9494 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0443 (95% bootstrap +0.0387 to +0.0500)

**Forecast** (2019-09-23 to 2026-12-30, 1803 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9395 | – | – | – | – | – |
| LHAR + attention | 0.9399 | +0.0004 | 0.2608 | -0.0250 | 0.969 | 0.965 |
| LHAR + attention + tone | 0.9403 | +0.0008 | 0.0541 | -0.0445 | 0.993 | 0.991 |
| LHAR + attention, tone, dispersion, novelty | 0.9409 | +0.0014 | 0.0253 | -0.0796 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9400 | +0.0005 | 0.3056 | -0.0436 | 0.996 | 0.994 |
| LHAR + GDELT theme shares and tone | 0.9402 | +0.0007 | 0.0812 | -0.0423 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-31, 1801 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5187 | – | – | – | – | – |
| LHAR + attention | 0.5333 | +0.0146 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5796 | +0.0609 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5882 | +0.0696 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5342 | +0.0155 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5576 | +0.0389 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0408 (95% bootstrap +0.0246 to +0.0611)
- equity_markets tone: +0.1342 (95% bootstrap +0.1124 to +0.1562)
- energy tone: +0.0267 (95% bootstrap +0.0054 to +0.0437)

**Forecast** (2019-09-23 to 2026-12-31, 1804 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5178 | – | – | – | – | – |
| LHAR + attention | 0.5214 | +0.0036 | 0.0284 | -0.0043 | 0.765 | 0.002 |
| LHAR + attention + tone | 0.5318 | +0.0140 | 0.0000 | +0.0111 | 0.141 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5366 | +0.0188 | 0.0000 | -0.0085 | 0.746 | 0.110 |
| LHAR + attention + tone, without equity-market news | 0.5241 | +0.0064 | 0.0208 | -0.0053 | 0.744 | 0.054 |
| LHAR + GDELT theme shares and tone | 0.5307 | +0.0130 | 0.0000 | -0.0141 | 0.848 | 0.894 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0607 (95% bootstrap +0.0287 to +0.0879)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-30, 1800 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4813 | – | – | – | – | – |
| LHAR + attention | 0.4920 | +0.0107 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5348 | +0.0535 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5438 | +0.0625 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4936 | +0.0124 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5254 | +0.0441 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- growth_labor attention: +0.0288 (95% bootstrap +0.0081 to +0.0462)
- equity_markets tone: +0.1116 (95% bootstrap +0.0888 to +0.1361)

**Forecast** (2019-09-23 to 2026-12-30, 1803 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4805 | – | – | – | – | – |
| LHAR + attention | 0.4862 | +0.0056 | 0.0049 | -0.0183 | 0.962 | 0.485 |
| LHAR + attention + tone | 0.4946 | +0.0140 | 0.0000 | -0.0137 | 0.848 | 0.629 |
| LHAR + attention, tone, dispersion, novelty | 0.4991 | +0.0186 | 0.0000 | -0.0488 | 0.997 | 0.924 |
| LHAR + attention + tone, without equity-market news | 0.4912 | +0.0106 | 0.0000 | -0.0198 | 0.933 | 0.864 |
| LHAR + GDELT theme shares and tone | 0.4883 | +0.0077 | 0.0119 | -0.0189 | 0.965 | 0.020 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0387 (95% bootstrap +0.0170 to +0.0606)

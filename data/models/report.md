# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-10, 1787 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9308 | – | – | – | – | – |
| LHAR + attention | 0.9323 | +0.0015 | 0.0092 | – | – | – |
| LHAR + attention + tone | 0.9468 | +0.0159 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9474 | +0.0165 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9331 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9356 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0070 (95% bootstrap -0.0111 to -0.0017)
- equity_markets tone: +0.0397 (95% bootstrap +0.0339 to +0.0462)

**Forecast** (2019-09-23 to 2026-12-10, 1790 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9312 | – | – | – | – | – |
| LHAR + attention | 0.9315 | +0.0003 | 0.4999 | -0.0096 | 0.894 | 0.966 |
| LHAR + attention + tone | 0.9321 | +0.0009 | 0.0304 | -0.0143 | 0.906 | 0.954 |
| LHAR + attention, tone, dispersion, novelty | 0.9333 | +0.0022 | 0.0004 | -0.0394 | 0.998 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9319 | +0.0008 | 0.0253 | -0.0132 | 0.919 | 0.956 |
| LHAR + GDELT theme shares and tone | 0.9319 | +0.0007 | 0.2519 | -0.0332 | 0.996 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-10, 1788 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9395 | – | – | – | – | – |
| LHAR + attention | 0.9405 | +0.0010 | 0.0448 | – | – | – |
| LHAR + attention + tone | 0.9624 | +0.0229 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9631 | +0.0236 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9417 | +0.0022 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9497 | +0.0102 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0442 (95% bootstrap +0.0390 to +0.0501)

**Forecast** (2019-09-23 to 2026-12-10, 1791 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9398 | – | – | – | – | – |
| LHAR + attention | 0.9402 | +0.0004 | 0.2674 | -0.0253 | 0.969 | 0.965 |
| LHAR + attention + tone | 0.9406 | +0.0008 | 0.0424 | -0.0447 | 0.993 | 0.991 |
| LHAR + attention, tone, dispersion, novelty | 0.9412 | +0.0014 | 0.0202 | -0.0803 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9403 | +0.0006 | 0.2564 | -0.0437 | 0.996 | 0.993 |
| LHAR + GDELT theme shares and tone | 0.9405 | +0.0007 | 0.0787 | -0.0425 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-10, 1787 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5198 | – | – | – | – | – |
| LHAR + attention | 0.5345 | +0.0147 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5812 | +0.0614 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5897 | +0.0698 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5350 | +0.0152 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5594 | +0.0396 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0409 (95% bootstrap +0.0240 to +0.0630)
- equity_markets tone: +0.1354 (95% bootstrap +0.1128 to +0.1561)

**Forecast** (2019-09-23 to 2026-12-10, 1790 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5189 | – | – | – | – | – |
| LHAR + attention | 0.5226 | +0.0037 | 0.0265 | -0.0040 | 0.745 | 0.002 |
| LHAR + attention + tone | 0.5328 | +0.0139 | 0.0000 | +0.0110 | 0.145 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5374 | +0.0185 | 0.0000 | -0.0095 | 0.767 | 0.121 |
| LHAR + attention + tone, without equity-market news | 0.5250 | +0.0061 | 0.0282 | -0.0061 | 0.774 | 0.057 |
| LHAR + GDELT theme shares and tone | 0.5319 | +0.0130 | 0.0000 | -0.0143 | 0.850 | 0.899 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0616 (95% bootstrap +0.0310 to +0.0897)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-10, 1788 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4825 | – | – | – | – | – |
| LHAR + attention | 0.4927 | +0.0103 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5358 | +0.0533 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5447 | +0.0622 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4945 | +0.0120 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5270 | +0.0445 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1119 (95% bootstrap +0.0875 to +0.1355)

**Forecast** (2019-09-23 to 2026-12-10, 1791 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4818 | – | – | – | – | – |
| LHAR + attention | 0.4873 | +0.0056 | 0.0053 | -0.0188 | 0.964 | 0.485 |
| LHAR + attention + tone | 0.4960 | +0.0142 | 0.0000 | -0.0135 | 0.842 | 0.632 |
| LHAR + attention, tone, dispersion, novelty | 0.5009 | +0.0191 | 0.0000 | -0.0477 | 0.996 | 0.920 |
| LHAR + attention + tone, without equity-market news | 0.4925 | +0.0107 | 0.0000 | -0.0201 | 0.935 | 0.863 |
| LHAR + GDELT theme shares and tone | 0.4900 | +0.0083 | 0.0034 | -0.0174 | 0.951 | 0.020 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0391 (95% bootstrap +0.0148 to +0.0631)

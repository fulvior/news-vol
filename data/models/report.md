# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-04, 1783 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9312 | – | – | – | – | – |
| LHAR + attention | 0.9326 | +0.0014 | 0.0118 | – | – | – |
| LHAR + attention + tone | 0.9469 | +0.0157 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9475 | +0.0163 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9334 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9360 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0072 (95% bootstrap -0.0116 to -0.0021)
- equity_markets tone: +0.0395 (95% bootstrap +0.0340 to +0.0462)

**Forecast** (2019-09-23 to 2026-12-04, 1786 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9315 | – | – | – | – | – |
| LHAR + attention | 0.9318 | +0.0003 | 0.4292 | -0.0089 | 0.877 | 0.960 |
| LHAR + attention + tone | 0.9324 | +0.0009 | 0.0307 | -0.0144 | 0.905 | 0.954 |
| LHAR + attention, tone, dispersion, novelty | 0.9336 | +0.0021 | 0.0005 | -0.0402 | 0.998 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9323 | +0.0008 | 0.0255 | -0.0133 | 0.919 | 0.955 |
| LHAR + GDELT theme shares and tone | 0.9322 | +0.0007 | 0.2484 | -0.0335 | 0.996 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-04, 1784 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9396 | – | – | – | – | – |
| LHAR + attention | 0.9406 | +0.0010 | 0.0457 | – | – | – |
| LHAR + attention + tone | 0.9625 | +0.0229 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9632 | +0.0236 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9418 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9498 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0442 (95% bootstrap +0.0390 to +0.0501)

**Forecast** (2019-09-23 to 2026-12-04, 1787 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9399 | – | – | – | – | – |
| LHAR + attention | 0.9403 | +0.0004 | 0.2639 | -0.0254 | 0.969 | 0.965 |
| LHAR + attention + tone | 0.9407 | +0.0008 | 0.0344 | -0.0443 | 0.992 | 0.990 |
| LHAR + attention, tone, dispersion, novelty | 0.9413 | +0.0014 | 0.0206 | -0.0805 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9404 | +0.0006 | 0.2473 | -0.0437 | 0.996 | 0.993 |
| LHAR + GDELT theme shares and tone | 0.9406 | +0.0007 | 0.0856 | -0.0427 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-04, 1783 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5203 | – | – | – | – | – |
| LHAR + attention | 0.5342 | +0.0139 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5808 | +0.0606 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5895 | +0.0692 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5349 | +0.0146 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5593 | +0.0390 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0396 (95% bootstrap +0.0232 to +0.0600)
- equity_markets tone: +0.1350 (95% bootstrap +0.1127 to +0.1541)

**Forecast** (2019-09-23 to 2026-12-04, 1786 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5194 | – | – | – | – | – |
| LHAR + attention | 0.5230 | +0.0036 | 0.0335 | -0.0044 | 0.766 | 0.002 |
| LHAR + attention + tone | 0.5334 | +0.0140 | 0.0000 | +0.0113 | 0.141 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5380 | +0.0187 | 0.0000 | -0.0092 | 0.758 | 0.118 |
| LHAR + attention + tone, without equity-market news | 0.5254 | +0.0060 | 0.0339 | -0.0065 | 0.786 | 0.062 |
| LHAR + GDELT theme shares and tone | 0.5320 | +0.0126 | 0.0000 | -0.0156 | 0.870 | 0.916 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0624 (95% bootstrap +0.0300 to +0.0887)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-04, 1784 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4828 | – | – | – | – | – |
| LHAR + attention | 0.4932 | +0.0104 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5370 | +0.0542 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5460 | +0.0632 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4948 | +0.0120 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5275 | +0.0446 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1133 (95% bootstrap +0.0897 to +0.1372)

**Forecast** (2019-09-23 to 2026-12-04, 1787 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4821 | – | – | – | – | – |
| LHAR + attention | 0.4877 | +0.0056 | 0.0045 | -0.0186 | 0.962 | 0.476 |
| LHAR + attention + tone | 0.4965 | +0.0144 | 0.0000 | -0.0130 | 0.833 | 0.621 |
| LHAR + attention, tone, dispersion, novelty | 0.5013 | +0.0192 | 0.0000 | -0.0475 | 0.996 | 0.918 |
| LHAR + attention + tone, without equity-market news | 0.4929 | +0.0108 | 0.0000 | -0.0199 | 0.932 | 0.857 |
| LHAR + GDELT theme shares and tone | 0.4905 | +0.0084 | 0.0031 | -0.0171 | 0.948 | 0.020 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0393 (95% bootstrap +0.0146 to +0.0622)

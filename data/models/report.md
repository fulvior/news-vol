# Model results

## VIX

**Explain** (2019-09-23 to 2026-11-30, 1779 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9314 | – | – | – | – | – |
| LHAR + attention | 0.9328 | +0.0014 | 0.0111 | – | – | – |
| LHAR + attention + tone | 0.9472 | +0.0158 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9478 | +0.0164 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9337 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9362 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0074 (95% bootstrap -0.0118 to -0.0022)
- equity_markets tone: +0.0397 (95% bootstrap +0.0337 to +0.0462)

**Forecast** (2019-09-23 to 2026-11-30, 1782 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9318 | – | – | – | – | – |
| LHAR + attention | 0.9321 | +0.0003 | 0.4818 | -0.0094 | 0.888 | 0.963 |
| LHAR + attention + tone | 0.9326 | +0.0008 | 0.0448 | -0.0157 | 0.924 | 0.962 |
| LHAR + attention, tone, dispersion, novelty | 0.9339 | +0.0021 | 0.0005 | -0.0403 | 0.998 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9325 | +0.0007 | 0.0354 | -0.0144 | 0.935 | 0.963 |
| LHAR + GDELT theme shares and tone | 0.9325 | +0.0007 | 0.2504 | -0.0335 | 0.996 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-11-30, 1780 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9397 | – | – | – | – | – |
| LHAR + attention | 0.9407 | +0.0010 | 0.0426 | – | – | – |
| LHAR + attention + tone | 0.9626 | +0.0229 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9633 | +0.0235 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9420 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9501 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0442 (95% bootstrap +0.0390 to +0.0502)

**Forecast** (2019-09-23 to 2026-11-30, 1783 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9400 | – | – | – | – | – |
| LHAR + attention | 0.9404 | +0.0004 | 0.2846 | -0.0256 | 0.970 | 0.965 |
| LHAR + attention + tone | 0.9408 | +0.0008 | 0.0364 | -0.0446 | 0.992 | 0.991 |
| LHAR + attention, tone, dispersion, novelty | 0.9415 | +0.0014 | 0.0158 | -0.0808 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9406 | +0.0005 | 0.2647 | -0.0442 | 0.996 | 0.993 |
| LHAR + GDELT theme shares and tone | 0.9407 | +0.0007 | 0.0872 | -0.0432 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-01, 1780 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5207 | – | – | – | – | – |
| LHAR + attention | 0.5345 | +0.0138 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5813 | +0.0606 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5900 | +0.0693 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5352 | +0.0145 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5596 | +0.0389 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0393 (95% bootstrap +0.0215 to +0.0583)
- equity_markets attention: +0.0300 (95% bootstrap +0.0079 to +0.0493)
- equity_markets tone: +0.1355 (95% bootstrap +0.1139 to +0.1552)

**Forecast** (2019-09-23 to 2026-12-01, 1783 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5198 | – | – | – | – | – |
| LHAR + attention | 0.5234 | +0.0036 | 0.0293 | -0.0042 | 0.757 | 0.002 |
| LHAR + attention + tone | 0.5336 | +0.0138 | 0.0000 | +0.0108 | 0.151 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5383 | +0.0185 | 0.0000 | -0.0096 | 0.768 | 0.122 |
| LHAR + attention + tone, without equity-market news | 0.5257 | +0.0060 | 0.0347 | -0.0066 | 0.790 | 0.062 |
| LHAR + GDELT theme shares and tone | 0.5323 | +0.0125 | 0.0000 | -0.0159 | 0.875 | 0.918 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0619 (95% bootstrap +0.0323 to +0.0896)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-11-30, 1780 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4832 | – | – | – | – | – |
| LHAR + attention | 0.4937 | +0.0105 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5371 | +0.0539 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5464 | +0.0632 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4952 | +0.0120 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5278 | +0.0446 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1130 (95% bootstrap +0.0895 to +0.1390)

**Forecast** (2019-09-23 to 2026-11-30, 1783 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4825 | – | – | – | – | – |
| LHAR + attention | 0.4883 | +0.0058 | 0.0036 | -0.0182 | 0.959 | 0.468 |
| LHAR + attention + tone | 0.4969 | +0.0144 | 0.0000 | -0.0130 | 0.832 | 0.618 |
| LHAR + attention, tone, dispersion, novelty | 0.5017 | +0.0192 | 0.0000 | -0.0477 | 0.996 | 0.918 |
| LHAR + attention + tone, without equity-market news | 0.4933 | +0.0109 | 0.0000 | -0.0197 | 0.930 | 0.855 |
| LHAR + GDELT theme shares and tone | 0.4908 | +0.0083 | 0.0034 | -0.0174 | 0.951 | 0.021 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- growth_labor attention: +0.0290 (95% bootstrap +0.0083 to +0.0480)
- equity_markets tone: +0.0388 (95% bootstrap +0.0131 to +0.0598)

# Model results

## VIX

**Explain** (2019-09-23 to 2026-11-27, 1778 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9315 | – | – | – | – | – |
| LHAR + attention | 0.9329 | +0.0014 | 0.0099 | – | – | – |
| LHAR + attention + tone | 0.9472 | +0.0158 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9479 | +0.0164 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9337 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9362 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0074 (95% bootstrap -0.0119 to -0.0023)
- equity_markets tone: +0.0397 (95% bootstrap +0.0339 to +0.0461)

**Forecast** (2019-09-23 to 2026-11-27, 1781 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9318 | – | – | – | – | – |
| LHAR + attention | 0.9321 | +0.0003 | 0.5034 | -0.0095 | 0.891 | 0.964 |
| LHAR + attention + tone | 0.9326 | +0.0008 | 0.0620 | -0.0164 | 0.932 | 0.965 |
| LHAR + attention, tone, dispersion, novelty | 0.9340 | +0.0022 | 0.0003 | -0.0396 | 0.998 | 0.996 |
| LHAR + attention + tone, without equity-market news | 0.9325 | +0.0007 | 0.0489 | -0.0150 | 0.943 | 0.966 |
| LHAR + GDELT theme shares and tone | 0.9325 | +0.0007 | 0.2460 | -0.0334 | 0.996 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-11-27, 1779 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9397 | – | – | – | – | – |
| LHAR + attention | 0.9408 | +0.0010 | 0.0430 | – | – | – |
| LHAR + attention + tone | 0.9626 | +0.0229 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9633 | +0.0235 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9420 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9501 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0442 (95% bootstrap +0.0389 to +0.0499)

**Forecast** (2019-09-23 to 2026-11-27, 1782 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9401 | – | – | – | – | – |
| LHAR + attention | 0.9405 | +0.0004 | 0.2771 | -0.0255 | 0.969 | 0.965 |
| LHAR + attention + tone | 0.9408 | +0.0008 | 0.0352 | -0.0446 | 0.992 | 0.990 |
| LHAR + attention, tone, dispersion, novelty | 0.9415 | +0.0014 | 0.0132 | -0.0806 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9406 | +0.0005 | 0.2725 | -0.0444 | 0.996 | 0.994 |
| LHAR + GDELT theme shares and tone | 0.9408 | +0.0007 | 0.0822 | -0.0432 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-11-27, 1778 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5210 | – | – | – | – | – |
| LHAR + attention | 0.5348 | +0.0138 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5815 | +0.0605 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5902 | +0.0692 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5354 | +0.0144 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5597 | +0.0387 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0390 (95% bootstrap +0.0218 to +0.0587)
- equity_markets attention: +0.0304 (95% bootstrap +0.0098 to +0.0483)
- equity_markets tone: +0.1354 (95% bootstrap +0.1125 to +0.1546)

**Forecast** (2019-09-23 to 2026-11-27, 1781 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5201 | – | – | – | – | – |
| LHAR + attention | 0.5237 | +0.0037 | 0.0278 | -0.0042 | 0.756 | 0.002 |
| LHAR + attention + tone | 0.5338 | +0.0137 | 0.0000 | +0.0104 | 0.161 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5384 | +0.0183 | 0.0000 | -0.0102 | 0.783 | 0.126 |
| LHAR + attention + tone, without equity-market news | 0.5259 | +0.0058 | 0.0431 | -0.0071 | 0.807 | 0.065 |
| LHAR + GDELT theme shares and tone | 0.5326 | +0.0125 | 0.0000 | -0.0159 | 0.875 | 0.918 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0620 (95% bootstrap +0.0318 to +0.0877)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-11-27, 1779 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4832 | – | – | – | – | – |
| LHAR + attention | 0.4937 | +0.0105 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5371 | +0.0539 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5464 | +0.0631 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4953 | +0.0120 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5278 | +0.0446 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1130 (95% bootstrap +0.0873 to +0.1373)

**Forecast** (2019-09-23 to 2026-11-27, 1782 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4825 | – | – | – | – | – |
| LHAR + attention | 0.4883 | +0.0058 | 0.0034 | -0.0182 | 0.959 | 0.466 |
| LHAR + attention + tone | 0.4969 | +0.0144 | 0.0000 | -0.0130 | 0.832 | 0.618 |
| LHAR + attention, tone, dispersion, novelty | 0.5017 | +0.0192 | 0.0000 | -0.0476 | 0.996 | 0.917 |
| LHAR + attention + tone, without equity-market news | 0.4934 | +0.0109 | 0.0000 | -0.0197 | 0.930 | 0.855 |
| LHAR + GDELT theme shares and tone | 0.4908 | +0.0083 | 0.0034 | -0.0174 | 0.951 | 0.021 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- growth_labor attention: +0.0291 (95% bootstrap +0.0098 to +0.0497)
- equity_markets tone: +0.0387 (95% bootstrap +0.0139 to +0.0623)

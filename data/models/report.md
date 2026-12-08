# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-07, 1784 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9311 | – | – | – | – | – |
| LHAR + attention | 0.9325 | +0.0014 | 0.0108 | – | – | – |
| LHAR + attention + tone | 0.9469 | +0.0157 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9475 | +0.0164 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9334 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9360 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0072 (95% bootstrap -0.0118 to -0.0023)
- equity_markets tone: +0.0395 (95% bootstrap +0.0339 to +0.0463)

**Forecast** (2019-09-23 to 2026-12-07, 1787 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9315 | – | – | – | – | – |
| LHAR + attention | 0.9318 | +0.0003 | 0.4403 | -0.0091 | 0.882 | 0.961 |
| LHAR + attention + tone | 0.9324 | +0.0009 | 0.0310 | -0.0145 | 0.907 | 0.954 |
| LHAR + attention, tone, dispersion, novelty | 0.9336 | +0.0021 | 0.0005 | -0.0403 | 0.998 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9322 | +0.0008 | 0.0256 | -0.0133 | 0.919 | 0.955 |
| LHAR + GDELT theme shares and tone | 0.9322 | +0.0007 | 0.2409 | -0.0333 | 0.996 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-07, 1785 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9395 | – | – | – | – | – |
| LHAR + attention | 0.9406 | +0.0010 | 0.0437 | – | – | – |
| LHAR + attention + tone | 0.9625 | +0.0230 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9632 | +0.0236 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9418 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9498 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0443 (95% bootstrap +0.0386 to +0.0502)

**Forecast** (2019-09-23 to 2026-12-07, 1788 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9399 | – | – | – | – | – |
| LHAR + attention | 0.9403 | +0.0004 | 0.2584 | -0.0253 | 0.969 | 0.964 |
| LHAR + attention + tone | 0.9406 | +0.0008 | 0.0361 | -0.0443 | 0.992 | 0.990 |
| LHAR + attention, tone, dispersion, novelty | 0.9413 | +0.0014 | 0.0179 | -0.0800 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9404 | +0.0006 | 0.2481 | -0.0436 | 0.996 | 0.993 |
| LHAR + GDELT theme shares and tone | 0.9406 | +0.0007 | 0.0794 | -0.0425 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-07, 1784 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5202 | – | – | – | – | – |
| LHAR + attention | 0.5340 | +0.0139 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5807 | +0.0605 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5893 | +0.0692 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5348 | +0.0146 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5592 | +0.0390 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0394 (95% bootstrap +0.0228 to +0.0591)
- equity_markets tone: +0.1350 (95% bootstrap +0.1132 to +0.1542)

**Forecast** (2019-09-23 to 2026-12-07, 1787 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5192 | – | – | – | – | – |
| LHAR + attention | 0.5228 | +0.0036 | 0.0345 | -0.0045 | 0.768 | 0.002 |
| LHAR + attention + tone | 0.5332 | +0.0139 | 0.0000 | +0.0111 | 0.144 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5378 | +0.0186 | 0.0000 | -0.0094 | 0.763 | 0.119 |
| LHAR + attention + tone, without equity-market news | 0.5253 | +0.0060 | 0.0333 | -0.0064 | 0.783 | 0.062 |
| LHAR + GDELT theme shares and tone | 0.5318 | +0.0126 | 0.0000 | -0.0156 | 0.871 | 0.916 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0621 (95% bootstrap +0.0332 to +0.0896)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-07, 1785 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4828 | – | – | – | – | – |
| LHAR + attention | 0.4931 | +0.0104 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5369 | +0.0542 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5461 | +0.0633 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4949 | +0.0121 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5273 | +0.0445 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1131 (95% bootstrap +0.0887 to +0.1378)

**Forecast** (2019-09-23 to 2026-12-07, 1788 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4821 | – | – | – | – | – |
| LHAR + attention | 0.4877 | +0.0057 | 0.0043 | -0.0185 | 0.962 | 0.475 |
| LHAR + attention + tone | 0.4965 | +0.0144 | 0.0000 | -0.0130 | 0.833 | 0.621 |
| LHAR + attention, tone, dispersion, novelty | 0.5013 | +0.0192 | 0.0000 | -0.0476 | 0.996 | 0.919 |
| LHAR + attention + tone, without equity-market news | 0.4929 | +0.0108 | 0.0000 | -0.0197 | 0.931 | 0.856 |
| LHAR + GDELT theme shares and tone | 0.4904 | +0.0084 | 0.0032 | -0.0171 | 0.949 | 0.020 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- growth_labor attention: +0.0290 (95% bootstrap +0.0093 to +0.0488)
- equity_markets tone: +0.0390 (95% bootstrap +0.0149 to +0.0632)

# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-03, 1782 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9313 | – | – | – | – | – |
| LHAR + attention | 0.9327 | +0.0013 | 0.0138 | – | – | – |
| LHAR + attention + tone | 0.9469 | +0.0156 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9475 | +0.0162 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9336 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9361 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0072 (95% bootstrap -0.0115 to -0.0022)
- equity_markets tone: +0.0394 (95% bootstrap +0.0332 to +0.0459)

**Forecast** (2019-09-23 to 2026-12-03, 1785 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9317 | – | – | – | – | – |
| LHAR + attention | 0.9320 | +0.0003 | 0.4433 | -0.0091 | 0.880 | 0.960 |
| LHAR + attention + tone | 0.9325 | +0.0009 | 0.0359 | -0.0151 | 0.916 | 0.958 |
| LHAR + attention, tone, dispersion, novelty | 0.9338 | +0.0021 | 0.0005 | -0.0401 | 0.998 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9324 | +0.0007 | 0.0292 | -0.0139 | 0.928 | 0.960 |
| LHAR + GDELT theme shares and tone | 0.9323 | +0.0007 | 0.2647 | -0.0340 | 0.996 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-03, 1783 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9396 | – | – | – | – | – |
| LHAR + attention | 0.9406 | +0.0010 | 0.0460 | – | – | – |
| LHAR + attention + tone | 0.9625 | +0.0230 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9632 | +0.0236 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9418 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9498 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0443 (95% bootstrap +0.0389 to +0.0500)

**Forecast** (2019-09-23 to 2026-12-03, 1786 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9399 | – | – | – | – | – |
| LHAR + attention | 0.9403 | +0.0004 | 0.2657 | -0.0254 | 0.969 | 0.965 |
| LHAR + attention + tone | 0.9407 | +0.0008 | 0.0348 | -0.0443 | 0.992 | 0.990 |
| LHAR + attention, tone, dispersion, novelty | 0.9413 | +0.0014 | 0.0205 | -0.0805 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9404 | +0.0006 | 0.2513 | -0.0437 | 0.996 | 0.993 |
| LHAR + GDELT theme shares and tone | 0.9406 | +0.0007 | 0.0839 | -0.0427 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-03, 1782 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5205 | – | – | – | – | – |
| LHAR + attention | 0.5342 | +0.0137 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5808 | +0.0603 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5894 | +0.0689 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5350 | +0.0145 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5593 | +0.0388 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0396 (95% bootstrap +0.0228 to +0.0595)
- equity_markets tone: +0.1349 (95% bootstrap +0.1120 to +0.1553)

**Forecast** (2019-09-23 to 2026-12-03, 1785 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5196 | – | – | – | – | – |
| LHAR + attention | 0.5232 | +0.0037 | 0.0296 | -0.0042 | 0.756 | 0.002 |
| LHAR + attention + tone | 0.5335 | +0.0139 | 0.0000 | +0.0110 | 0.147 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5381 | +0.0186 | 0.0000 | -0.0094 | 0.765 | 0.121 |
| LHAR + attention + tone, without equity-market news | 0.5256 | +0.0060 | 0.0330 | -0.0064 | 0.783 | 0.061 |
| LHAR + GDELT theme shares and tone | 0.5321 | +0.0125 | 0.0000 | -0.0158 | 0.874 | 0.918 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0620 (95% bootstrap +0.0304 to +0.0906)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-03, 1783 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4829 | – | – | – | – | – |
| LHAR + attention | 0.4933 | +0.0104 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5371 | +0.0541 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5461 | +0.0632 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4950 | +0.0120 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5275 | +0.0446 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1132 (95% bootstrap +0.0901 to +0.1365)

**Forecast** (2019-09-23 to 2026-12-03, 1786 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4822 | – | – | – | – | – |
| LHAR + attention | 0.4880 | +0.0057 | 0.0040 | -0.0184 | 0.961 | 0.470 |
| LHAR + attention + tone | 0.4967 | +0.0144 | 0.0000 | -0.0129 | 0.831 | 0.618 |
| LHAR + attention, tone, dispersion, novelty | 0.5015 | +0.0193 | 0.0000 | -0.0474 | 0.996 | 0.917 |
| LHAR + attention + tone, without equity-market news | 0.4931 | +0.0108 | 0.0000 | -0.0197 | 0.930 | 0.855 |
| LHAR + GDELT theme shares and tone | 0.4906 | +0.0083 | 0.0034 | -0.0173 | 0.950 | 0.021 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- growth_labor attention: +0.0291 (95% bootstrap +0.0093 to +0.0500)
- equity_markets tone: +0.0391 (95% bootstrap +0.0165 to +0.0629)

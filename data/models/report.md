# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-02, 1781 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9313 | – | – | – | – | – |
| LHAR + attention | 0.9327 | +0.0013 | 0.0138 | – | – | – |
| LHAR + attention + tone | 0.9470 | +0.0157 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9476 | +0.0163 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9336 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9361 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0074 (95% bootstrap -0.0118 to -0.0023)
- equity_markets tone: +0.0396 (95% bootstrap +0.0336 to +0.0459)

**Forecast** (2019-09-23 to 2026-12-02, 1784 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9317 | – | – | – | – | – |
| LHAR + attention | 0.9320 | +0.0003 | 0.4455 | -0.0091 | 0.880 | 0.961 |
| LHAR + attention + tone | 0.9325 | +0.0009 | 0.0360 | -0.0151 | 0.916 | 0.958 |
| LHAR + attention, tone, dispersion, novelty | 0.9338 | +0.0021 | 0.0005 | -0.0401 | 0.998 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9324 | +0.0007 | 0.0293 | -0.0139 | 0.928 | 0.960 |
| LHAR + GDELT theme shares and tone | 0.9323 | +0.0007 | 0.2648 | -0.0340 | 0.996 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-02, 1782 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9396 | – | – | – | – | – |
| LHAR + attention | 0.9406 | +0.0010 | 0.0457 | – | – | – |
| LHAR + attention + tone | 0.9625 | +0.0230 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9632 | +0.0236 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9418 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9498 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0443 (95% bootstrap +0.0389 to +0.0501)

**Forecast** (2019-09-23 to 2026-12-02, 1785 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9399 | – | – | – | – | – |
| LHAR + attention | 0.9403 | +0.0004 | 0.2685 | -0.0254 | 0.969 | 0.965 |
| LHAR + attention + tone | 0.9407 | +0.0008 | 0.0357 | -0.0443 | 0.992 | 0.990 |
| LHAR + attention, tone, dispersion, novelty | 0.9413 | +0.0014 | 0.0208 | -0.0805 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9404 | +0.0006 | 0.2521 | -0.0437 | 0.996 | 0.993 |
| LHAR + GDELT theme shares and tone | 0.9406 | +0.0007 | 0.0840 | -0.0427 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-02, 1781 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5205 | – | – | – | – | – |
| LHAR + attention | 0.5342 | +0.0137 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5808 | +0.0603 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5895 | +0.0690 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5350 | +0.0145 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5593 | +0.0388 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0396 (95% bootstrap +0.0222 to +0.0597)
- equity_markets tone: +0.1351 (95% bootstrap +0.1114 to +0.1546)

**Forecast** (2019-09-23 to 2026-12-02, 1784 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5196 | – | – | – | – | – |
| LHAR + attention | 0.5232 | +0.0037 | 0.0296 | -0.0042 | 0.755 | 0.002 |
| LHAR + attention + tone | 0.5335 | +0.0139 | 0.0000 | +0.0110 | 0.147 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5381 | +0.0186 | 0.0000 | -0.0094 | 0.765 | 0.121 |
| LHAR + attention + tone, without equity-market news | 0.5256 | +0.0060 | 0.0328 | -0.0064 | 0.783 | 0.061 |
| LHAR + GDELT theme shares and tone | 0.5321 | +0.0125 | 0.0000 | -0.0158 | 0.874 | 0.918 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0620 (95% bootstrap +0.0311 to +0.0891)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-02, 1782 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4829 | – | – | – | – | – |
| LHAR + attention | 0.4933 | +0.0104 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5370 | +0.0541 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5461 | +0.0632 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4950 | +0.0121 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5275 | +0.0446 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1132 (95% bootstrap +0.0891 to +0.1384)

**Forecast** (2019-09-23 to 2026-12-02, 1785 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4822 | – | – | – | – | – |
| LHAR + attention | 0.4879 | +0.0057 | 0.0039 | -0.0184 | 0.960 | 0.470 |
| LHAR + attention + tone | 0.4967 | +0.0145 | 0.0000 | -0.0129 | 0.830 | 0.617 |
| LHAR + attention, tone, dispersion, novelty | 0.5015 | +0.0193 | 0.0000 | -0.0474 | 0.996 | 0.917 |
| LHAR + attention + tone, without equity-market news | 0.4931 | +0.0109 | 0.0000 | -0.0197 | 0.930 | 0.855 |
| LHAR + GDELT theme shares and tone | 0.4905 | +0.0083 | 0.0034 | -0.0172 | 0.950 | 0.021 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- growth_labor attention: +0.0291 (95% bootstrap +0.0093 to +0.0492)
- equity_markets tone: +0.0391 (95% bootstrap +0.0151 to +0.0633)

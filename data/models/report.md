# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-21, 1794 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9305 | – | – | – | – | – |
| LHAR + attention | 0.9319 | +0.0014 | 0.0090 | – | – | – |
| LHAR + attention + tone | 0.9464 | +0.0159 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9470 | +0.0165 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9328 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9353 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0070 (95% bootstrap -0.0111 to -0.0019)
- equity_markets tone: +0.0397 (95% bootstrap +0.0332 to +0.0461)

**Forecast** (2019-09-23 to 2026-12-21, 1797 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9308 | – | – | – | – | – |
| LHAR + attention | 0.9311 | +0.0003 | 0.4955 | -0.0093 | 0.889 | 0.965 |
| LHAR + attention + tone | 0.9317 | +0.0009 | 0.0490 | -0.0152 | 0.919 | 0.959 |
| LHAR + attention, tone, dispersion, novelty | 0.9329 | +0.0021 | 0.0005 | -0.0409 | 0.999 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9315 | +0.0007 | 0.0504 | -0.0143 | 0.935 | 0.962 |
| LHAR + GDELT theme shares and tone | 0.9315 | +0.0006 | 0.3607 | -0.0339 | 0.997 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-21, 1795 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9391 | – | – | – | – | – |
| LHAR + attention | 0.9401 | +0.0010 | 0.0438 | – | – | – |
| LHAR + attention + tone | 0.9622 | +0.0231 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9629 | +0.0238 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9413 | +0.0022 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9494 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0443 (95% bootstrap +0.0391 to +0.0500)

**Forecast** (2019-09-23 to 2026-12-21, 1798 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9394 | – | – | – | – | – |
| LHAR + attention | 0.9398 | +0.0004 | 0.2644 | -0.0251 | 0.969 | 0.965 |
| LHAR + attention + tone | 0.9402 | +0.0008 | 0.0527 | -0.0445 | 0.993 | 0.991 |
| LHAR + attention, tone, dispersion, novelty | 0.9409 | +0.0014 | 0.0257 | -0.0797 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9400 | +0.0006 | 0.2756 | -0.0432 | 0.996 | 0.993 |
| LHAR + GDELT theme shares and tone | 0.9402 | +0.0007 | 0.0789 | -0.0421 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-21, 1794 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5195 | – | – | – | – | – |
| LHAR + attention | 0.5341 | +0.0145 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5810 | +0.0614 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5895 | +0.0700 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5348 | +0.0152 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5589 | +0.0393 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0409 (95% bootstrap +0.0240 to +0.0610)
- equity_markets tone: +0.1355 (95% bootstrap +0.1121 to +0.1567)

**Forecast** (2019-09-23 to 2026-12-21, 1797 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5186 | – | – | – | – | – |
| LHAR + attention | 0.5222 | +0.0036 | 0.0299 | -0.0043 | 0.761 | 0.002 |
| LHAR + attention + tone | 0.5325 | +0.0139 | 0.0000 | +0.0109 | 0.147 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5372 | +0.0186 | 0.0000 | -0.0093 | 0.764 | 0.119 |
| LHAR + attention + tone, without equity-market news | 0.5248 | +0.0062 | 0.0250 | -0.0058 | 0.762 | 0.055 |
| LHAR + GDELT theme shares and tone | 0.5318 | +0.0132 | 0.0000 | -0.0135 | 0.836 | 0.895 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0611 (95% bootstrap +0.0313 to +0.0882)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-21, 1795 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4807 | – | – | – | – | – |
| LHAR + attention | 0.4912 | +0.0104 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5349 | +0.0541 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5439 | +0.0632 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4929 | +0.0122 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5258 | +0.0451 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- growth_labor attention: +0.0273 (95% bootstrap +0.0076 to +0.0440)
- equity_markets tone: +0.1127 (95% bootstrap +0.0879 to +0.1366)

**Forecast** (2019-09-23 to 2026-12-21, 1798 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4800 | – | – | – | – | – |
| LHAR + attention | 0.4855 | +0.0055 | 0.0061 | -0.0188 | 0.966 | 0.490 |
| LHAR + attention + tone | 0.4939 | +0.0138 | 0.0000 | -0.0145 | 0.861 | 0.636 |
| LHAR + attention, tone, dispersion, novelty | 0.4987 | +0.0187 | 0.0000 | -0.0487 | 0.997 | 0.923 |
| LHAR + attention + tone, without equity-market news | 0.4904 | +0.0103 | 0.0000 | -0.0209 | 0.944 | 0.869 |
| LHAR + GDELT theme shares and tone | 0.4883 | +0.0083 | 0.0040 | -0.0173 | 0.952 | 0.017 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0391 (95% bootstrap +0.0148 to +0.0630)

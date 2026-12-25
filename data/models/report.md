# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-24, 1797 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9304 | – | – | – | – | – |
| LHAR + attention | 0.9318 | +0.0014 | 0.0089 | – | – | – |
| LHAR + attention + tone | 0.9463 | +0.0159 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9469 | +0.0165 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9328 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9352 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0071 (95% bootstrap -0.0112 to -0.0017)
- equity_markets tone: +0.0395 (95% bootstrap +0.0338 to +0.0463)

**Forecast** (2019-09-23 to 2026-12-24, 1800 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9308 | – | – | – | – | – |
| LHAR + attention | 0.9311 | +0.0003 | 0.4703 | -0.0091 | 0.885 | 0.964 |
| LHAR + attention + tone | 0.9316 | +0.0009 | 0.0454 | -0.0151 | 0.919 | 0.959 |
| LHAR + attention, tone, dispersion, novelty | 0.9329 | +0.0021 | 0.0003 | -0.0399 | 0.999 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9315 | +0.0007 | 0.0452 | -0.0141 | 0.934 | 0.962 |
| LHAR + GDELT theme shares and tone | 0.9314 | +0.0006 | 0.3660 | -0.0342 | 0.997 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-23, 1797 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9391 | – | – | – | – | – |
| LHAR + attention | 0.9401 | +0.0010 | 0.0435 | – | – | – |
| LHAR + attention + tone | 0.9622 | +0.0231 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9629 | +0.0238 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9414 | +0.0022 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9494 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0443 (95% bootstrap +0.0390 to +0.0504)

**Forecast** (2019-09-23 to 2026-12-23, 1800 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9394 | – | – | – | – | – |
| LHAR + attention | 0.9398 | +0.0004 | 0.2655 | -0.0250 | 0.969 | 0.965 |
| LHAR + attention + tone | 0.9402 | +0.0008 | 0.0530 | -0.0445 | 0.993 | 0.991 |
| LHAR + attention, tone, dispersion, novelty | 0.9409 | +0.0014 | 0.0255 | -0.0796 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9400 | +0.0005 | 0.2952 | -0.0435 | 0.996 | 0.994 |
| LHAR + GDELT theme shares and tone | 0.9402 | +0.0007 | 0.0707 | -0.0419 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-24, 1797 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5190 | – | – | – | – | – |
| LHAR + attention | 0.5335 | +0.0145 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5802 | +0.0611 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5888 | +0.0697 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5345 | +0.0155 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5582 | +0.0392 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0406 (95% bootstrap +0.0244 to +0.0607)
- equity_markets tone: +0.1347 (95% bootstrap +0.1131 to +0.1552)

**Forecast** (2019-09-23 to 2026-12-24, 1800 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5181 | – | – | – | – | – |
| LHAR + attention | 0.5217 | +0.0036 | 0.0299 | -0.0043 | 0.763 | 0.002 |
| LHAR + attention + tone | 0.5320 | +0.0139 | 0.0000 | +0.0109 | 0.146 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5368 | +0.0187 | 0.0000 | -0.0090 | 0.757 | 0.117 |
| LHAR + attention + tone, without equity-market news | 0.5244 | +0.0063 | 0.0220 | -0.0054 | 0.749 | 0.054 |
| LHAR + GDELT theme shares and tone | 0.5310 | +0.0129 | 0.0000 | -0.0143 | 0.851 | 0.898 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0608 (95% bootstrap +0.0298 to +0.0896)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-23, 1797 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4807 | – | – | – | – | – |
| LHAR + attention | 0.4912 | +0.0104 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5347 | +0.0540 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5438 | +0.0631 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4929 | +0.0122 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5258 | +0.0451 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- growth_labor attention: +0.0275 (95% bootstrap +0.0075 to +0.0452)
- equity_markets tone: +0.1125 (95% bootstrap +0.0863 to +0.1371)

**Forecast** (2019-09-23 to 2026-12-23, 1800 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4800 | – | – | – | – | – |
| LHAR + attention | 0.4855 | +0.0055 | 0.0061 | -0.0189 | 0.966 | 0.492 |
| LHAR + attention + tone | 0.4939 | +0.0138 | 0.0000 | -0.0145 | 0.861 | 0.636 |
| LHAR + attention, tone, dispersion, novelty | 0.4987 | +0.0187 | 0.0000 | -0.0487 | 0.997 | 0.923 |
| LHAR + attention + tone, without equity-market news | 0.4903 | +0.0103 | 0.0000 | -0.0210 | 0.944 | 0.869 |
| LHAR + GDELT theme shares and tone | 0.4883 | +0.0083 | 0.0038 | -0.0173 | 0.952 | 0.017 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0392 (95% bootstrap +0.0151 to +0.0623)

# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-28, 1798 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9304 | – | – | – | – | – |
| LHAR + attention | 0.9318 | +0.0014 | 0.0087 | – | – | – |
| LHAR + attention + tone | 0.9463 | +0.0158 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9469 | +0.0164 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9328 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9352 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0071 (95% bootstrap -0.0112 to -0.0018)
- equity_markets tone: +0.0394 (95% bootstrap +0.0332 to +0.0462)

**Forecast** (2019-09-23 to 2026-12-28, 1801 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9308 | – | – | – | – | – |
| LHAR + attention | 0.9311 | +0.0003 | 0.4756 | -0.0092 | 0.887 | 0.965 |
| LHAR + attention + tone | 0.9316 | +0.0009 | 0.0448 | -0.0151 | 0.919 | 0.959 |
| LHAR + attention, tone, dispersion, novelty | 0.9329 | +0.0021 | 0.0003 | -0.0399 | 0.999 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9315 | +0.0007 | 0.0446 | -0.0141 | 0.934 | 0.961 |
| LHAR + GDELT theme shares and tone | 0.9314 | +0.0006 | 0.3652 | -0.0342 | 0.997 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-28, 1798 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9391 | – | – | – | – | – |
| LHAR + attention | 0.9401 | +0.0010 | 0.0438 | – | – | – |
| LHAR + attention + tone | 0.9623 | +0.0231 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9629 | +0.0238 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9414 | +0.0022 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9494 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0443 (95% bootstrap +0.0388 to +0.0499)

**Forecast** (2019-09-23 to 2026-12-28, 1801 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9394 | – | – | – | – | – |
| LHAR + attention | 0.9398 | +0.0004 | 0.2602 | -0.0250 | 0.969 | 0.965 |
| LHAR + attention + tone | 0.9402 | +0.0008 | 0.0531 | -0.0445 | 0.993 | 0.991 |
| LHAR + attention, tone, dispersion, novelty | 0.9409 | +0.0014 | 0.0234 | -0.0795 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9400 | +0.0005 | 0.3009 | -0.0435 | 0.996 | 0.994 |
| LHAR + GDELT theme shares and tone | 0.9402 | +0.0007 | 0.0686 | -0.0418 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-28, 1798 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5191 | – | – | – | – | – |
| LHAR + attention | 0.5336 | +0.0144 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5799 | +0.0607 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5886 | +0.0694 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5347 | +0.0155 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5580 | +0.0388 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0406 (95% bootstrap +0.0235 to +0.0602)
- equity_markets tone: +0.1341 (95% bootstrap +0.1137 to +0.1554)
- energy tone: +0.0265 (95% bootstrap +0.0055 to +0.0450)

**Forecast** (2019-09-23 to 2026-12-28, 1801 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5182 | – | – | – | – | – |
| LHAR + attention | 0.5218 | +0.0036 | 0.0286 | -0.0042 | 0.759 | 0.002 |
| LHAR + attention + tone | 0.5321 | +0.0139 | 0.0000 | +0.0108 | 0.148 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5368 | +0.0186 | 0.0000 | -0.0091 | 0.760 | 0.118 |
| LHAR + attention + tone, without equity-market news | 0.5246 | +0.0063 | 0.0217 | -0.0053 | 0.744 | 0.053 |
| LHAR + GDELT theme shares and tone | 0.5311 | +0.0129 | 0.0000 | -0.0144 | 0.853 | 0.899 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0605 (95% bootstrap +0.0324 to +0.0880)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-28, 1798 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4805 | – | – | – | – | – |
| LHAR + attention | 0.4911 | +0.0106 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5344 | +0.0538 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5433 | +0.0628 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4928 | +0.0123 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5254 | +0.0449 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- growth_labor attention: +0.0279 (95% bootstrap +0.0087 to +0.0455)
- equity_markets tone: +0.1122 (95% bootstrap +0.0890 to +0.1362)

**Forecast** (2019-09-23 to 2026-12-28, 1801 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4798 | – | – | – | – | – |
| LHAR + attention | 0.4853 | +0.0055 | 0.0061 | -0.0188 | 0.966 | 0.492 |
| LHAR + attention + tone | 0.4938 | +0.0140 | 0.0000 | -0.0140 | 0.853 | 0.632 |
| LHAR + attention, tone, dispersion, novelty | 0.4984 | +0.0186 | 0.0000 | -0.0490 | 0.997 | 0.924 |
| LHAR + attention + tone, without equity-market news | 0.4903 | +0.0105 | 0.0000 | -0.0204 | 0.940 | 0.867 |
| LHAR + GDELT theme shares and tone | 0.4880 | +0.0082 | 0.0043 | -0.0174 | 0.953 | 0.017 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0395 (95% bootstrap +0.0162 to +0.0623)

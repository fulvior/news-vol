# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-15, 1790 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9308 | – | – | – | – | – |
| LHAR + attention | 0.9323 | +0.0015 | 0.0091 | – | – | – |
| LHAR + attention + tone | 0.9468 | +0.0159 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9474 | +0.0165 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9331 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9356 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0071 (95% bootstrap -0.0112 to -0.0020)
- equity_markets tone: +0.0397 (95% bootstrap +0.0338 to +0.0463)

**Forecast** (2019-09-23 to 2026-12-15, 1793 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9311 | – | – | – | – | – |
| LHAR + attention | 0.9314 | +0.0003 | 0.5049 | -0.0096 | 0.895 | 0.967 |
| LHAR + attention + tone | 0.9321 | +0.0009 | 0.0303 | -0.0143 | 0.905 | 0.954 |
| LHAR + attention, tone, dispersion, novelty | 0.9333 | +0.0021 | 0.0005 | -0.0403 | 0.999 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9319 | +0.0008 | 0.0260 | -0.0132 | 0.920 | 0.956 |
| LHAR + GDELT theme shares and tone | 0.9318 | +0.0007 | 0.2516 | -0.0330 | 0.996 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-15, 1791 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9394 | – | – | – | – | – |
| LHAR + attention | 0.9404 | +0.0010 | 0.0431 | – | – | – |
| LHAR + attention + tone | 0.9624 | +0.0230 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9631 | +0.0236 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9417 | +0.0022 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9497 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0442 (95% bootstrap +0.0388 to +0.0500)

**Forecast** (2019-09-23 to 2026-12-15, 1794 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9397 | – | – | – | – | – |
| LHAR + attention | 0.9401 | +0.0004 | 0.2760 | -0.0254 | 0.970 | 0.966 |
| LHAR + attention + tone | 0.9405 | +0.0008 | 0.0510 | -0.0450 | 0.993 | 0.991 |
| LHAR + attention, tone, dispersion, novelty | 0.9412 | +0.0014 | 0.0203 | -0.0802 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9403 | +0.0005 | 0.2779 | -0.0439 | 0.996 | 0.994 |
| LHAR + GDELT theme shares and tone | 0.9405 | +0.0007 | 0.0806 | -0.0426 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-15, 1790 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5199 | – | – | – | – | – |
| LHAR + attention | 0.5342 | +0.0143 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5810 | +0.0611 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5895 | +0.0697 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5350 | +0.0151 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5591 | +0.0393 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0406 (95% bootstrap +0.0243 to +0.0613)
- equity_markets tone: +0.1352 (95% bootstrap +0.1129 to +0.1556)

**Forecast** (2019-09-23 to 2026-12-15, 1793 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5189 | – | – | – | – | – |
| LHAR + attention | 0.5225 | +0.0036 | 0.0306 | -0.0043 | 0.761 | 0.002 |
| LHAR + attention + tone | 0.5327 | +0.0138 | 0.0000 | +0.0106 | 0.153 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5374 | +0.0185 | 0.0000 | -0.0095 | 0.768 | 0.121 |
| LHAR + attention + tone, without equity-market news | 0.5249 | +0.0060 | 0.0324 | -0.0064 | 0.785 | 0.059 |
| LHAR + GDELT theme shares and tone | 0.5320 | +0.0130 | 0.0000 | -0.0140 | 0.845 | 0.898 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0616 (95% bootstrap +0.0312 to +0.0867)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-15, 1791 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4812 | – | – | – | – | – |
| LHAR + attention | 0.4916 | +0.0104 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5351 | +0.0539 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5441 | +0.0629 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4934 | +0.0122 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5262 | +0.0450 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1125 (95% bootstrap +0.0880 to +0.1361)

**Forecast** (2019-09-23 to 2026-12-15, 1794 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4805 | – | – | – | – | – |
| LHAR + attention | 0.4861 | +0.0055 | 0.0061 | -0.0188 | 0.965 | 0.490 |
| LHAR + attention + tone | 0.4946 | +0.0141 | 0.0000 | -0.0137 | 0.847 | 0.628 |
| LHAR + attention, tone, dispersion, novelty | 0.4994 | +0.0189 | 0.0000 | -0.0481 | 0.997 | 0.920 |
| LHAR + attention + tone, without equity-market news | 0.4911 | +0.0105 | 0.0000 | -0.0204 | 0.938 | 0.866 |
| LHAR + GDELT theme shares and tone | 0.4890 | +0.0084 | 0.0027 | -0.0168 | 0.946 | 0.017 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0395 (95% bootstrap +0.0166 to +0.0624)

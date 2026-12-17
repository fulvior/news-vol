# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-16, 1791 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9308 | – | – | – | – | – |
| LHAR + attention | 0.9323 | +0.0014 | 0.0093 | – | – | – |
| LHAR + attention + tone | 0.9467 | +0.0159 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9473 | +0.0165 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9331 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9356 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0071 (95% bootstrap -0.0113 to -0.0017)
- equity_markets tone: +0.0396 (95% bootstrap +0.0339 to +0.0464)

**Forecast** (2019-09-23 to 2026-12-16, 1794 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9311 | – | – | – | – | – |
| LHAR + attention | 0.9314 | +0.0003 | 0.4890 | -0.0094 | 0.892 | 0.966 |
| LHAR + attention + tone | 0.9321 | +0.0009 | 0.0310 | -0.0143 | 0.905 | 0.954 |
| LHAR + attention, tone, dispersion, novelty | 0.9333 | +0.0021 | 0.0005 | -0.0403 | 0.999 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9319 | +0.0008 | 0.0270 | -0.0133 | 0.921 | 0.956 |
| LHAR + GDELT theme shares and tone | 0.9318 | +0.0007 | 0.2575 | -0.0331 | 0.996 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-16, 1792 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9394 | – | – | – | – | – |
| LHAR + attention | 0.9404 | +0.0010 | 0.0469 | – | – | – |
| LHAR + attention + tone | 0.9623 | +0.0230 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9630 | +0.0236 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9416 | +0.0022 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9496 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0442 (95% bootstrap +0.0386 to +0.0496)

**Forecast** (2019-09-23 to 2026-12-16, 1795 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9397 | – | – | – | – | – |
| LHAR + attention | 0.9401 | +0.0004 | 0.2945 | -0.0256 | 0.971 | 0.967 |
| LHAR + attention + tone | 0.9404 | +0.0008 | 0.0524 | -0.0451 | 0.993 | 0.991 |
| LHAR + attention, tone, dispersion, novelty | 0.9411 | +0.0014 | 0.0208 | -0.0802 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9402 | +0.0005 | 0.2820 | -0.0439 | 0.996 | 0.994 |
| LHAR + GDELT theme shares and tone | 0.9404 | +0.0007 | 0.0726 | -0.0423 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-16, 1791 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5201 | – | – | – | – | – |
| LHAR + attention | 0.5344 | +0.0143 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5812 | +0.0611 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5897 | +0.0696 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5352 | +0.0151 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5593 | +0.0392 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0406 (95% bootstrap +0.0227 to +0.0614)
- equity_markets tone: +0.1352 (95% bootstrap +0.1121 to +0.1565)

**Forecast** (2019-09-23 to 2026-12-16, 1794 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5192 | – | – | – | – | – |
| LHAR + attention | 0.5228 | +0.0036 | 0.0306 | -0.0043 | 0.762 | 0.002 |
| LHAR + attention + tone | 0.5329 | +0.0138 | 0.0000 | +0.0106 | 0.154 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5376 | +0.0184 | 0.0000 | -0.0095 | 0.769 | 0.121 |
| LHAR + attention + tone, without equity-market news | 0.5251 | +0.0060 | 0.0325 | -0.0064 | 0.785 | 0.059 |
| LHAR + GDELT theme shares and tone | 0.5322 | +0.0130 | 0.0000 | -0.0140 | 0.845 | 0.898 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0615 (95% bootstrap +0.0303 to +0.0891)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-16, 1792 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4811 | – | – | – | – | – |
| LHAR + attention | 0.4916 | +0.0105 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5349 | +0.0539 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5439 | +0.0628 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4933 | +0.0123 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5260 | +0.0449 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1123 (95% bootstrap +0.0866 to +0.1352)

**Forecast** (2019-09-23 to 2026-12-16, 1795 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4804 | – | – | – | – | – |
| LHAR + attention | 0.4858 | +0.0055 | 0.0067 | -0.0189 | 0.966 | 0.492 |
| LHAR + attention + tone | 0.4943 | +0.0140 | 0.0000 | -0.0141 | 0.855 | 0.633 |
| LHAR + attention, tone, dispersion, novelty | 0.4991 | +0.0188 | 0.0000 | -0.0485 | 0.997 | 0.922 |
| LHAR + attention + tone, without equity-market news | 0.4908 | +0.0104 | 0.0000 | -0.0207 | 0.942 | 0.868 |
| LHAR + GDELT theme shares and tone | 0.4887 | +0.0083 | 0.0031 | -0.0170 | 0.949 | 0.017 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0394 (95% bootstrap +0.0164 to +0.0630)

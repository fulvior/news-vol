# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-11, 1788 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9308 | – | – | – | – | – |
| LHAR + attention | 0.9322 | +0.0014 | 0.0095 | – | – | – |
| LHAR + attention + tone | 0.9467 | +0.0159 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9473 | +0.0165 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9331 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9356 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0071 (95% bootstrap -0.0114 to -0.0022)
- equity_markets tone: +0.0397 (95% bootstrap +0.0339 to +0.0463)

**Forecast** (2019-09-23 to 2026-12-11, 1791 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9311 | – | – | – | – | – |
| LHAR + attention | 0.9314 | +0.0003 | 0.4942 | -0.0095 | 0.892 | 0.966 |
| LHAR + attention + tone | 0.9320 | +0.0009 | 0.0317 | -0.0144 | 0.907 | 0.955 |
| LHAR + attention, tone, dispersion, novelty | 0.9332 | +0.0021 | 0.0006 | -0.0407 | 0.999 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9319 | +0.0008 | 0.0267 | -0.0133 | 0.921 | 0.957 |
| LHAR + GDELT theme shares and tone | 0.9318 | +0.0007 | 0.2449 | -0.0331 | 0.996 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-11, 1789 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9395 | – | – | – | – | – |
| LHAR + attention | 0.9405 | +0.0010 | 0.0435 | – | – | – |
| LHAR + attention + tone | 0.9624 | +0.0229 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9631 | +0.0236 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9417 | +0.0022 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9497 | +0.0102 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0442 (95% bootstrap +0.0386 to +0.0496)

**Forecast** (2019-09-23 to 2026-12-11, 1792 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9398 | – | – | – | – | – |
| LHAR + attention | 0.9402 | +0.0004 | 0.2688 | -0.0253 | 0.969 | 0.965 |
| LHAR + attention + tone | 0.9406 | +0.0008 | 0.0445 | -0.0449 | 0.993 | 0.991 |
| LHAR + attention, tone, dispersion, novelty | 0.9412 | +0.0014 | 0.0201 | -0.0803 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9403 | +0.0006 | 0.2571 | -0.0438 | 0.996 | 0.993 |
| LHAR + GDELT theme shares and tone | 0.9405 | +0.0007 | 0.0786 | -0.0425 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-11, 1788 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5198 | – | – | – | – | – |
| LHAR + attention | 0.5343 | +0.0146 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5811 | +0.0613 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5896 | +0.0698 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5349 | +0.0151 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5594 | +0.0396 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0407 (95% bootstrap +0.0243 to +0.0615)
- equity_markets attention: +0.0297 (95% bootstrap +0.0083 to +0.0493)
- equity_markets tone: +0.1354 (95% bootstrap +0.1124 to +0.1568)

**Forecast** (2019-09-23 to 2026-12-11, 1791 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5189 | – | – | – | – | – |
| LHAR + attention | 0.5224 | +0.0036 | 0.0332 | -0.0045 | 0.769 | 0.002 |
| LHAR + attention + tone | 0.5327 | +0.0138 | 0.0000 | +0.0107 | 0.151 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5374 | +0.0185 | 0.0000 | -0.0095 | 0.768 | 0.121 |
| LHAR + attention + tone, without equity-market news | 0.5249 | +0.0060 | 0.0309 | -0.0064 | 0.783 | 0.059 |
| LHAR + GDELT theme shares and tone | 0.5318 | +0.0129 | 0.0000 | -0.0143 | 0.850 | 0.899 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0616 (95% bootstrap +0.0297 to +0.0896)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-11, 1789 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4818 | – | – | – | – | – |
| LHAR + attention | 0.4922 | +0.0104 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5355 | +0.0537 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5443 | +0.0625 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4939 | +0.0121 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5266 | +0.0447 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1123 (95% bootstrap +0.0891 to +0.1363)

**Forecast** (2019-09-23 to 2026-12-11, 1792 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4811 | – | – | – | – | – |
| LHAR + attention | 0.4867 | +0.0055 | 0.0060 | -0.0188 | 0.965 | 0.490 |
| LHAR + attention + tone | 0.4954 | +0.0143 | 0.0000 | -0.0132 | 0.838 | 0.624 |
| LHAR + attention, tone, dispersion, novelty | 0.5003 | +0.0192 | 0.0000 | -0.0474 | 0.996 | 0.918 |
| LHAR + attention + tone, without equity-market news | 0.4918 | +0.0107 | 0.0000 | -0.0201 | 0.936 | 0.865 |
| LHAR + GDELT theme shares and tone | 0.4896 | +0.0085 | 0.0025 | -0.0165 | 0.943 | 0.016 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0399 (95% bootstrap +0.0150 to +0.0626)

# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-18, 1793 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9305 | – | – | – | – | – |
| LHAR + attention | 0.9319 | +0.0014 | 0.0091 | – | – | – |
| LHAR + attention + tone | 0.9464 | +0.0159 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9470 | +0.0165 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9328 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9353 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0070 (95% bootstrap -0.0113 to -0.0015)
- equity_markets tone: +0.0397 (95% bootstrap +0.0341 to +0.0461)

**Forecast** (2019-09-23 to 2026-12-18, 1796 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9308 | – | – | – | – | – |
| LHAR + attention | 0.9311 | +0.0003 | 0.5014 | -0.0093 | 0.890 | 0.965 |
| LHAR + attention + tone | 0.9317 | +0.0009 | 0.0472 | -0.0151 | 0.918 | 0.958 |
| LHAR + attention, tone, dispersion, novelty | 0.9329 | +0.0021 | 0.0004 | -0.0406 | 0.999 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9315 | +0.0007 | 0.0486 | -0.0142 | 0.935 | 0.962 |
| LHAR + GDELT theme shares and tone | 0.9315 | +0.0007 | 0.3479 | -0.0338 | 0.997 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-18, 1794 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9391 | – | – | – | – | – |
| LHAR + attention | 0.9401 | +0.0010 | 0.0432 | – | – | – |
| LHAR + attention + tone | 0.9622 | +0.0231 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9629 | +0.0238 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9413 | +0.0022 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9494 | +0.0103 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0443 (95% bootstrap +0.0389 to +0.0499)

**Forecast** (2019-09-23 to 2026-12-18, 1797 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9394 | – | – | – | – | – |
| LHAR + attention | 0.9398 | +0.0004 | 0.2613 | -0.0250 | 0.969 | 0.965 |
| LHAR + attention + tone | 0.9402 | +0.0008 | 0.0471 | -0.0444 | 0.993 | 0.991 |
| LHAR + attention, tone, dispersion, novelty | 0.9409 | +0.0014 | 0.0224 | -0.0795 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9400 | +0.0006 | 0.2616 | -0.0431 | 0.996 | 0.993 |
| LHAR + GDELT theme shares and tone | 0.9402 | +0.0007 | 0.0728 | -0.0420 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-18, 1793 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5200 | – | – | – | – | – |
| LHAR + attention | 0.5343 | +0.0143 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5811 | +0.0611 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5897 | +0.0697 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5350 | +0.0150 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5590 | +0.0390 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0407 (95% bootstrap +0.0231 to +0.0607)
- equity_markets tone: +0.1354 (95% bootstrap +0.1129 to +0.1560)

**Forecast** (2019-09-23 to 2026-12-18, 1796 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5191 | – | – | – | – | – |
| LHAR + attention | 0.5227 | +0.0036 | 0.0294 | -0.0042 | 0.759 | 0.002 |
| LHAR + attention + tone | 0.5328 | +0.0138 | 0.0000 | +0.0107 | 0.152 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5376 | +0.0185 | 0.0000 | -0.0094 | 0.767 | 0.120 |
| LHAR + attention + tone, without equity-market news | 0.5252 | +0.0061 | 0.0264 | -0.0060 | 0.771 | 0.056 |
| LHAR + GDELT theme shares and tone | 0.5322 | +0.0131 | 0.0000 | -0.0137 | 0.839 | 0.895 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0611 (95% bootstrap +0.0301 to +0.0895)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-18, 1794 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4808 | – | – | – | – | – |
| LHAR + attention | 0.4912 | +0.0104 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5348 | +0.0540 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5438 | +0.0630 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4929 | +0.0122 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5259 | +0.0451 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1126 (95% bootstrap +0.0894 to +0.1355)

**Forecast** (2019-09-23 to 2026-12-18, 1797 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4801 | – | – | – | – | – |
| LHAR + attention | 0.4856 | +0.0055 | 0.0061 | -0.0188 | 0.965 | 0.490 |
| LHAR + attention + tone | 0.4939 | +0.0138 | 0.0000 | -0.0145 | 0.860 | 0.636 |
| LHAR + attention, tone, dispersion, novelty | 0.4987 | +0.0187 | 0.0000 | -0.0488 | 0.997 | 0.923 |
| LHAR + attention + tone, without equity-market news | 0.4904 | +0.0103 | 0.0000 | -0.0209 | 0.944 | 0.869 |
| LHAR + GDELT theme shares and tone | 0.4883 | +0.0083 | 0.0037 | -0.0173 | 0.952 | 0.017 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0391 (95% bootstrap +0.0155 to +0.0633)

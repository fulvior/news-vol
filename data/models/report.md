# Model results

## VIX

**Explain** (2019-09-23 to 2026-12-17, 1792 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9307 | – | – | – | – | – |
| LHAR + attention | 0.9321 | +0.0014 | 0.0092 | – | – | – |
| LHAR + attention + tone | 0.9466 | +0.0160 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9472 | +0.0166 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9330 | +0.0023 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9355 | +0.0048 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- inflation attention: -0.0071 (95% bootstrap -0.0111 to -0.0019)
- equity_markets tone: +0.0397 (95% bootstrap +0.0341 to +0.0458)

**Forecast** (2019-09-23 to 2026-12-17, 1795 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9310 | – | – | – | – | – |
| LHAR + attention | 0.9313 | +0.0003 | 0.5116 | -0.0095 | 0.894 | 0.966 |
| LHAR + attention + tone | 0.9319 | +0.0009 | 0.0347 | -0.0146 | 0.911 | 0.956 |
| LHAR + attention, tone, dispersion, novelty | 0.9331 | +0.0021 | 0.0005 | -0.0409 | 0.999 | 0.997 |
| LHAR + attention + tone, without equity-market news | 0.9317 | +0.0008 | 0.0305 | -0.0136 | 0.926 | 0.958 |
| LHAR + GDELT theme shares and tone | 0.9317 | +0.0007 | 0.2685 | -0.0331 | 0.996 | 1.000 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## VSTOXX

**Explain** (2019-09-23 to 2026-12-17, 1793 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9392 | – | – | – | – | – |
| LHAR + attention | 0.9402 | +0.0010 | 0.0453 | – | – | – |
| LHAR + attention + tone | 0.9623 | +0.0231 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.9630 | +0.0237 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.9414 | +0.0022 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.9496 | +0.0104 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0443 (95% bootstrap +0.0388 to +0.0500)

**Forecast** (2019-09-23 to 2026-12-17, 1796 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.9395 | – | – | – | – | – |
| LHAR + attention | 0.9399 | +0.0004 | 0.2947 | -0.0255 | 0.971 | 0.967 |
| LHAR + attention + tone | 0.9403 | +0.0008 | 0.0510 | -0.0448 | 0.993 | 0.991 |
| LHAR + attention, tone, dispersion, novelty | 0.9410 | +0.0014 | 0.0210 | -0.0797 | 1.000 | 1.000 |
| LHAR + attention + tone, without equity-market news | 0.9401 | +0.0005 | 0.2820 | -0.0436 | 0.996 | 0.993 |
| LHAR + GDELT theme shares and tone | 0.9403 | +0.0007 | 0.0751 | -0.0422 | 0.998 | 0.994 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- none

## S&P 500 realized volatility

**Explain** (2019-09-23 to 2026-12-17, 1792 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5199 | – | – | – | – | – |
| LHAR + attention | 0.5341 | +0.0142 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5810 | +0.0611 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5896 | +0.0697 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.5349 | +0.0150 | 0.0000 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5591 | +0.0392 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- monetary_policy attention: +0.0404 (95% bootstrap +0.0230 to +0.0601)
- equity_markets tone: +0.1354 (95% bootstrap +0.1129 to +0.1571)

**Forecast** (2019-09-23 to 2026-12-17, 1795 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.5190 | – | – | – | – | – |
| LHAR + attention | 0.5226 | +0.0036 | 0.0309 | -0.0043 | 0.764 | 0.002 |
| LHAR + attention + tone | 0.5327 | +0.0137 | 0.0000 | +0.0106 | 0.154 | 0.000 |
| LHAR + attention, tone, dispersion, novelty | 0.5374 | +0.0184 | 0.0000 | -0.0096 | 0.771 | 0.122 |
| LHAR + attention + tone, without equity-market news | 0.5250 | +0.0061 | 0.0292 | -0.0062 | 0.777 | 0.058 |
| LHAR + GDELT theme shares and tone | 0.5321 | +0.0131 | 0.0000 | -0.0138 | 0.843 | 0.897 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0613 (95% bootstrap +0.0291 to +0.0901)

## EURO STOXX 50 realized volatility

**Explain** (2019-09-23 to 2026-12-17, 1793 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4808 | – | – | – | – | – |
| LHAR + attention | 0.4912 | +0.0104 | 0.0000 | – | – | – |
| LHAR + attention + tone | 0.5348 | +0.0540 | 0.0000 | – | – | – |
| LHAR + attention, tone, dispersion, novelty | 0.5439 | +0.0630 | 0.0000 | – | – | – |
| LHAR + attention + tone, without equity-market news | 0.4930 | +0.0121 | 0.0001 | – | – | – |
| LHAR + GDELT theme shares and tone | 0.5259 | +0.0451 | 0.0000 | – | – | – |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.1126 (95% bootstrap +0.0872 to +0.1372)

**Forecast** (2019-09-23 to 2026-12-17, 1796 days)

| Model | R² | Gain over baseline | News jointly zero, p (HAC Wald) | Out-of-sample R² vs baseline | DM p (MSE) | DM p (QLIKE) |
|---|---|---|---|---|---|---|
| LHAR baseline | 0.4801 | – | – | – | – | – |
| LHAR + attention | 0.4856 | +0.0055 | 0.0065 | -0.0189 | 0.966 | 0.492 |
| LHAR + attention + tone | 0.4939 | +0.0138 | 0.0000 | -0.0146 | 0.861 | 0.637 |
| LHAR + attention, tone, dispersion, novelty | 0.4987 | +0.0186 | 0.0000 | -0.0489 | 0.997 | 0.924 |
| LHAR + attention + tone, without equity-market news | 0.4904 | +0.0103 | 0.0000 | -0.0211 | 0.945 | 0.870 |
| LHAR + GDELT theme shares and tone | 0.4884 | +0.0082 | 0.0040 | -0.0174 | 0.953 | 0.018 |

Main model, news coefficients significant after Holm adjustment (log volatility per standard deviation of the regressor):

- equity_markets tone: +0.0392 (95% bootstrap +0.0144 to +0.0630)

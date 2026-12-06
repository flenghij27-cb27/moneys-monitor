# Moneys Monitor - Report di mercato

Generato: `2026-12-06T15:21:38+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-06T15:21:07+00:00` (603 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 2.00% | 0.00% | **2.00 pp** |
| 1w | -5.32% | 0.00% | **-5.32 pp** |
| 1m | -7.09% | 0.00% | **-7.09 pp** |
| 3m | -15.42% | 0.00% | **-15.42 pp** |
| 6m | -6.81% | 15.90% | **-22.72 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Solana | 8.56% | | Gas naturale | -4.85% |
| 2 | Ethereum | 7.38% | | Nasdaq Composite | -2.37% |
| 3 | Petrolio Brent | 7.06% | | Dow Jones | -0.77% |
| 4 | Bitcoin | 6.41% | | GBP/USD | -0.62% |
| 5 | Petrolio WTI | 5.45% | | EUR/USD | -0.24% |
| 6 | VIX (volatilita) | 0.44% | | FTSE MIB | 0.00% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.77% | | VIX (volatilita) | -31.12% |
| 2 | US 5Y Treasury Yield | 5.81% | | Bitcoin | -24.21% |
| 3 | US 10Y Treasury Yield | 4.74% | | Petrolio Brent | -20.16% |
| 4 | US 30Y Treasury Yield | 3.44% | | Solana | -16.34% |
| 5 | S&P 500 | 3.11% | | Petrolio WTI | -16.11% |
| 6 | Indice dollaro Fed (broad) | 2.20% | | Ethereum | -15.96% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.15% | | Bitcoin | -28.98% |
| 2 | Petrolio Brent | 7.54% | | Ethereum | -21.63% |
| 3 | US 5Y Treasury Yield | 4.68% | | Solana | -14.59% |
| 4 | US 10Y Treasury Yield | 3.46% | | VIX (volatilita) | -11.38% |
| 5 | Petrolio WTI | 3.04% | | Dow Jones | -4.86% |
| 6 | US 30Y Treasury Yield | 2.65% | | Nasdaq Composite | -3.88% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | 0.038 | -1.80% | -28.98% | **27.18 pp** |
| S&P 500 vs VIX (volatilita) | -0.251 | -1.80% | -11.38% | **9.58 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | 3.04% | 7.54% | **-4.50 pp** |
| EUR/USD vs Indice dollaro DXY | 0.081 | -3.77% | 0.00% | **-3.77 pp** |
| US 10Y Treasury Yield vs Oro (spot) | -0.040 | 3.46% | 0.00% | **3.46 pp** |
| S&P 500 vs Nasdaq Composite | 0.634 | -1.80% | -3.88% | **2.08 pp** |
| S&P 500 vs Oro (spot) | -0.039 | -1.80% | 0.00% | **-1.80 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.48 | 2026-10-01 | 1.18 |
| CPI Core USA (indice) | 339.90 | 2026-10-01 | 1.00 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.86 | 2026-12-03 | 0.00 |
| US 10Y Treasury Rate | 5.08 | 2026-12-03 | 0.01 |
| US 30Y Treasury Rate | 5.42 | 2026-12-03 | 0.00 |
| Spread 10Y-2Y USA | 0.22 | 2026-12-04 | 0.00 |
| Bund Germania 10Y | 3.42 | 2026-10-01 | -0.06 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **22.0 bp**, 30Y-10Y **34.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 18.4600 | -11.38% | 324.74% | -48.79% |
| Petrolio Brent | 98.2800 | 7.54% | 139.84% | -29.82% |
| Petrolio WTI | 86.7200 | 3.04% | 94.24% | -23.77% |
| Gas naturale | 3.1400 | 13.15% | 93.90% | -19.84% |
| Solana | 61.4315 | -14.59% | 78.26% | -53.65% |
| Bitcoin | 46 169.4290 | -28.98% | 74.87% | -49.97% |
| Ethereum | 1 431.4373 | -21.63% | 72.61% | -51.89% |
| S&P 500 | 7 405.9800 | -1.80% | 32.46% | -11.62% |
| Nasdaq Composite | 24 186.7800 | -3.88% | 30.94% | -14.54% |
| US 5Y Treasury Yield | 4.9200 | 4.68% | 25.61% | -9.82% |
| US 10Y Treasury Yield | 5.0800 | 3.46% | 20.72% | -8.85% |
| Dow Jones | 50 760.7900 | -4.86% | 20.62% | -11.41% |
| US 30Y Treasury Yield | 5.4200 | 2.65% | 15.56% | -7.58% |
| USD/JPY | 159.2800 | -0.23% | 14.58% | -6.19% |
| GBP/USD | 1.3023 | -3.75% | 8.08% | -4.58% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

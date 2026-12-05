# Moneys Monitor - Report di mercato

Generato: `2026-12-05T15:18:08+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-05T15:17:36+00:00` (600 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -3.87% | 0.00% | **-3.87 pp** |
| 1w | -6.61% | 0.00% | **-6.61 pp** |
| 1m | -9.32% | 0.00% | **-9.32 pp** |
| 3m | -16.75% | 0.00% | **-16.75 pp** |
| 6m | -9.73% | 14.09% | **-23.82 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 7.06% | | Ethereum | -14.68% |
| 2 | Petrolio WTI | 5.45% | | Bitcoin | -11.56% |
| 3 | VIX (volatilita) | 0.44% | | Solana | -10.13% |
| 4 | USD/JPY | 0.33% | | Gas naturale | -4.85% |
| 5 | Indice dollaro Fed (broad) | 0.32% | | Nasdaq Composite | -2.37% |
| 6 | US 10Y Treasury Yield | 0.20% | | Dow Jones | -0.77% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.77% | | VIX (volatilita) | -31.12% |
| 2 | US 5Y Treasury Yield | 5.81% | | Bitcoin | -27.06% |
| 3 | US 10Y Treasury Yield | 4.74% | | Solana | -22.15% |
| 4 | US 30Y Treasury Yield | 3.44% | | Ethereum | -20.28% |
| 5 | S&P 500 | 3.11% | | Petrolio Brent | -20.16% |
| 6 | Indice dollaro Fed (broad) | 2.20% | | Petrolio WTI | -16.11% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.15% | | Bitcoin | -35.08% |
| 2 | Petrolio Brent | 7.54% | | Ethereum | -28.71% |
| 3 | US 5Y Treasury Yield | 4.68% | | Solana | -23.76% |
| 4 | US 10Y Treasury Yield | 3.46% | | VIX (volatilita) | -11.38% |
| 5 | Petrolio WTI | 3.04% | | Dow Jones | -4.86% |
| 6 | US 30Y Treasury Yield | 2.65% | | Nasdaq Composite | -3.88% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | -0.042 | -1.80% | -35.08% | **33.28 pp** |
| S&P 500 vs VIX (volatilita) | -0.251 | -1.80% | -11.38% | **9.58 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | 3.04% | 7.54% | **-4.50 pp** |
| EUR/USD vs Indice dollaro DXY | -0.075 | -3.77% | 0.00% | **-3.77 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.031 | 3.46% | 0.00% | **3.46 pp** |
| S&P 500 vs Nasdaq Composite | 0.634 | -1.80% | -3.88% | **2.08 pp** |
| S&P 500 vs Oro (spot) | -0.032 | -1.80% | 0.00% | **-1.80 pp** |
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
| Solana | 54.8797 | -23.76% | 74.22% | -55.05% |
| Bitcoin | 42 529.2615 | -35.08% | 71.89% | -50.96% |
| Ethereum | 1 301.3469 | -28.71% | 70.39% | -53.04% |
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

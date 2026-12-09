# Moneys Monitor - Report di mercato

Generato: `2026-12-09T05:59:56+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-09T05:59:23+00:00` (609 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.04% | 0.00% | **-0.04 pp** |
| 1w | -1.47% | 0.00% | **-1.47 pp** |
| 1m | -7.13% | 0.00% | **-7.13 pp** |
| 3m | -15.03% | 0.00% | **-15.03 pp** |
| 6m | -6.87% | 15.52% | **-22.38 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 7.34% | | Gas naturale | -4.85% |
| 2 | Petrolio Brent | 7.06% | | S&P 500 | -2.48% |
| 3 | Petrolio WTI | 5.45% | | Solana | -0.22% |
| 4 | Bitcoin | 1.57% | | US 5Y Treasury Yield | -0.21% |
| 5 | Nasdaq Composite | 0.84% | | EUR/USD | -0.17% |
| 6 | USD/JPY | 0.80% | | Ethereum | -0.15% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.77% | | Petrolio Brent | -20.16% |
| 2 | VIX (volatilita) | 5.92% | | Petrolio WTI | -16.11% |
| 3 | Indice dollaro Fed (broad) | 2.40% | | Ethereum | -6.93% |
| 4 | USD/JPY | 1.96% | | Nasdaq Composite | -3.12% |
| 5 | US 5Y Treasury Yield | 1.68% | | GBP/USD | -2.93% |
| 6 | US 10Y Treasury Yield | 1.62% | | Solana | -2.50% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.15% | | Bitcoin | -23.39% |
| 2 | Petrolio Brent | 7.54% | | Ethereum | -18.92% |
| 3 | US 5Y Treasury Yield | 3.20% | | Solana | -17.72% |
| 4 | Petrolio WTI | 3.04% | | VIX (volatilita) | -17.46% |
| 5 | US 10Y Treasury Yield | 2.24% | | Nasdaq Composite | -6.65% |
| 6 | US 30Y Treasury Yield | 1.70% | | S&P 500 | -4.58% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | 0.120 | -4.58% | -23.39% | **18.81 pp** |
| S&P 500 vs VIX (volatilita) | 0.103 | -4.58% | -17.46% | **12.88 pp** |
| S&P 500 vs Oro (spot) | 0.050 | -4.58% | 0.00% | **-4.58 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | 3.04% | 7.54% | **-4.50 pp** |
| EUR/USD vs Indice dollaro DXY | -0.047 | -3.10% | 0.00% | **-3.10 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.037 | 2.24% | 0.00% | **2.24 pp** |
| S&P 500 vs Nasdaq Composite | 0.078 | -4.58% | -6.65% | **2.07 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.48 | 2026-10-01 | 1.18 |
| CPI Core USA (indice) | 339.90 | 2026-10-01 | 1.00 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.79 | 2026-12-07 | 0.00 |
| US 10Y Treasury Rate | 5.01 | 2026-12-07 | 0.00 |
| US 30Y Treasury Rate | 5.37 | 2026-12-07 | 0.00 |
| Spread 10Y-2Y USA | 0.18 | 2026-12-08 | -0.04 |
| Bund Germania 10Y | 3.42 | 2026-10-01 | -0.06 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **22.0 bp**, 30Y-10Y **36.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 23.2600 | -17.46% | 214.43% | -48.79% |
| Petrolio Brent | 98.2800 | 7.54% | 139.84% | -29.82% |
| Petrolio WTI | 86.7200 | 3.04% | 94.24% | -23.77% |
| Gas naturale | 3.1400 | 13.15% | 93.90% | -19.84% |
| Bitcoin | 47 550.5984 | -23.39% | 76.54% | -49.97% |
| Solana | 59.5359 | -17.72% | 73.71% | -53.65% |
| Ethereum | 1 419.4604 | -18.92% | 72.79% | -51.89% |
| S&P 500 | 7 222.5400 | -4.58% | 32.88% | -11.62% |
| US 5Y Treasury Yield | 4.8400 | 3.20% | 24.46% | -9.82% |
| Nasdaq Composite | 24 026.1000 | -6.65% | 24.01% | -14.54% |
| US 10Y Treasury Yield | 5.0100 | 2.24% | 20.43% | -8.85% |
| Dow Jones | 50 738.8000 | -1.07% | 19.16% | -11.41% |
| US 30Y Treasury Yield | 5.3700 | 1.70% | 15.51% | -7.58% |
| USD/JPY | 160.5500 | 1.50% | 14.70% | -6.19% |
| GBP/USD | 1.3006 | -4.40% | 7.94% | -4.70% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

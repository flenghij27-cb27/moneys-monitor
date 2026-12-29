# Moneys Monitor - Report di mercato

Generato: `2026-12-29T14:40:33+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-29T14:40:02+00:00` (662 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 0.14% | 0.00% | **0.14 pp** |
| 1w | 0.28% | 0.00% | **0.28 pp** |
| 1m | 2.60% | 0.00% | **2.60 pp** |
| 3m | -12.59% | 0.00% | **-12.59 pp** |
| 6m | -11.59% | -0.76% | **-10.83 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 11.66% | | Gas naturale | -17.93% |
| 2 | Petrolio WTI | 11.46% | | Bitcoin | -0.76% |
| 3 | VIX (volatilita) | 4.12% | | Indice dollaro Fed (broad) | -0.40% |
| 4 | Solana | 1.19% | | Nasdaq Composite | -0.38% |
| 5 | S&P 500 | 0.71% | | EUR/USD | -0.17% |
| 6 | Ethereum | 0.64% | | Dow Jones | -0.11% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | S&P 500 | 3.26% | | Gas naturale | -12.90% |
| 2 | US 10Y Treasury Yield | 2.86% | | VIX (volatilita) | -11.27% |
| 3 | US 5Y Treasury Yield | 2.75% | | Petrolio WTI | -3.23% |
| 4 | US 30Y Treasury Yield | 2.45% | | GBP/USD | -2.31% |
| 5 | USD/JPY | 1.93% | | Solana | -0.99% |
| 6 | Dow Jones | 1.83% | | Bitcoin | -0.60% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 9.01% | | VIX (volatilita) | -42.43% |
| 2 | S&P 500 | 7.53% | | GBP/USD | -6.21% |
| 3 | Nasdaq Composite | 6.38% | | Gas naturale | -3.95% |
| 4 | Bitcoin | 3.09% | | EUR/USD | -2.72% |
| 5 | US 30Y Treasury Yield | 2.65% | | Petrolio Brent | -1.42% |
| 6 | US 5Y Treasury Yield | 2.53% | | Petrolio WTI | -0.48% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.149 | 7.53% | -42.43% | **49.96 pp** |
| S&P 500 vs Oro (spot) | -0.028 | 7.53% | 0.00% | **7.53 pp** |
| S&P 500 vs Bitcoin | 0.157 | 7.53% | 3.09% | **4.44 pp** |
| EUR/USD vs Indice dollaro DXY | 0.036 | -2.72% | 0.00% | **-2.72 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.051 | 2.44% | 0.00% | **2.44 pp** |
| S&P 500 vs Nasdaq Composite | -0.054 | 7.53% | 6.38% | **1.15 pp** |
| Petrolio WTI vs Petrolio Brent | 0.795 | -0.48% | -1.42% | **0.94 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.85 | 2026-12-24 | -0.01 |
| US 10Y Treasury Rate | 5.04 | 2026-12-24 | 0.01 |
| US 30Y Treasury Rate | 5.43 | 2026-12-24 | 0.01 |
| Spread 10Y-2Y USA | 0.19 | 2026-12-28 | 0.00 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **19.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 15.4300 | -42.43% | 166.25% | -58.71% |
| Petrolio Brent | 93.0500 | -1.42% | 160.42% | -36.29% |
| Gas naturale | 2.7000 | -3.95% | 117.57% | -19.84% |
| Petrolio WTI | 86.6400 | -0.48% | 107.31% | -27.95% |
| Ethereum | 1 549.7718 | 9.01% | 65.57% | -52.72% |
| Bitcoin | 48 261.7546 | 3.09% | 53.30% | -50.82% |
| Solana | 59.6722 | 0.00% | 49.72% | -56.10% |
| Nasdaq Composite | 25 090.6300 | 6.38% | 25.92% | -16.28% |
| S&P 500 | 7 430.9300 | 7.53% | 23.01% | -11.84% |
| US 5Y Treasury Yield | 4.8600 | 2.53% | 18.07% | -9.82% |
| US 10Y Treasury Yield | 5.0400 | 2.44% | 17.81% | -8.85% |
| Dow Jones | 50 481.9200 | 0.60% | 17.62% | -12.21% |
| USD/JPY | 161.8300 | 1.82% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.4300 | 2.65% | 14.24% | -7.58% |
| GBP/USD | 1.2801 | -6.21% | 8.44% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

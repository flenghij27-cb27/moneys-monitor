# Moneys Monitor - Report di mercato

Generato: `2026-12-29T22:02:34+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-29T22:01:29+00:00` (663 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.11% | 0.00% | **-0.11 pp** |
| 1w | -0.05% | 0.00% | **-0.05 pp** |
| 1m | 1.93% | 0.00% | **1.93 pp** |
| 3m | -12.85% | 0.00% | **-12.85 pp** |
| 6m | -11.75% | -0.76% | **-10.99 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 11.66% | | Gas naturale | -17.93% |
| 2 | Petrolio WTI | 11.46% | | Bitcoin | -1.11% |
| 3 | VIX (volatilita) | 4.12% | | Indice dollaro Fed (broad) | -0.40% |
| 4 | Solana | 0.60% | | Nasdaq Composite | -0.38% |
| 5 | US 5Y Treasury Yield | 0.21% | | S&P 500 | -0.16% |
| 6 | US 30Y Treasury Yield | 0.18% | | EUR/USD | -0.14% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | USD/JPY | 1.93% | | Gas naturale | -12.90% |
| 2 | Dow Jones | 1.83% | | VIX (volatilita) | -11.27% |
| 3 | S&P 500 | 1.61% | | Petrolio WTI | -3.23% |
| 4 | Indice dollaro Fed (broad) | 1.44% | | GBP/USD | -2.31% |
| 5 | US 30Y Treasury Yield | 1.12% | | Solana | -1.56% |
| 6 | US 5Y Treasury Yield | 1.04% | | Bitcoin | -0.94% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 8.29% | | VIX (volatilita) | -42.43% |
| 2 | Nasdaq Composite | 6.38% | | GBP/USD | -6.21% |
| 3 | US 5Y Treasury Yield | 3.84% | | Gas naturale | -3.95% |
| 4 | Bitcoin | 2.74% | | EUR/USD | -2.69% |
| 5 | US 10Y Treasury Yield | 2.65% | | Petrolio Brent | -1.42% |
| 6 | US 30Y Treasury Yield | 2.64% | | Solana | -0.58% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.024 | 2.51% | -42.43% | **44.94 pp** |
| S&P 500 vs Nasdaq Composite | 0.161 | 2.51% | 6.38% | **-3.87 pp** |
| EUR/USD vs Indice dollaro DXY | -0.150 | -2.69% | 0.00% | **-2.69 pp** |
| US 10Y Treasury Yield vs Oro (spot) | -0.049 | 2.65% | 0.00% | **2.65 pp** |
| S&P 500 vs Oro (spot) | 0.030 | 2.51% | 0.00% | **2.51 pp** |
| Petrolio WTI vs Petrolio Brent | 0.795 | -0.48% | -1.42% | **0.94 pp** |
| S&P 500 vs Bitcoin | 0.079 | 2.51% | 2.74% | **-0.23 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.85 | 2026-12-28 | 0.00 |
| US 10Y Treasury Rate | 5.04 | 2026-12-28 | 0.00 |
| US 30Y Treasury Rate | 5.44 | 2026-12-28 | 0.01 |
| Spread 10Y-2Y USA | 0.19 | 2026-12-28 | 0.00 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **19.0 bp**, 30Y-10Y **40.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 15.4300 | -42.43% | 166.25% | -58.71% |
| Petrolio Brent | 93.0500 | -1.42% | 160.42% | -36.29% |
| Gas naturale | 2.7000 | -3.95% | 117.57% | -19.84% |
| Petrolio WTI | 86.6400 | -0.48% | 107.31% | -27.95% |
| Ethereum | 1 539.5019 | 8.29% | 65.57% | -52.72% |
| Bitcoin | 48 095.0162 | 2.74% | 53.37% | -50.82% |
| Solana | 59.3266 | -0.58% | 49.56% | -56.10% |
| Nasdaq Composite | 25 090.6300 | 6.38% | 25.92% | -16.28% |
| S&P 500 | 7 418.9700 | 2.51% | 22.91% | -11.84% |
| US 5Y Treasury Yield | 4.8700 | 3.84% | 17.65% | -9.82% |
| Dow Jones | 50 481.9200 | 0.60% | 17.62% | -12.21% |
| US 10Y Treasury Yield | 5.0400 | 2.65% | 17.09% | -8.85% |
| USD/JPY | 161.8300 | 1.82% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.4400 | 2.64% | 13.44% | -7.58% |
| GBP/USD | 1.2801 | -6.21% | 8.44% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

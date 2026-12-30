# Moneys Monitor - Report di mercato

Generato: `2026-12-30T13:47:47+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-30T13:47:18+00:00` (665 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 0.43% | 0.00% | **0.43 pp** |
| 1w | -0.19% | 0.00% | **-0.19 pp** |
| 1m | 0.67% | 0.00% | **0.67 pp** |
| 3m | -12.59% | 0.00% | **-12.59 pp** |
| 6m | -11.62% | -0.53% | **-11.09 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 11.66% | | Gas naturale | -17.93% |
| 2 | Petrolio WTI | 11.46% | | Nasdaq Composite | -0.61% |
| 3 | VIX (volatilita) | 4.12% | | Indice dollaro Fed (broad) | -0.40% |
| 4 | Ethereum | 2.41% | | S&P 500 | -0.34% |
| 5 | Solana | 1.69% | | EUR/USD | -0.14% |
| 6 | Bitcoin | 1.19% | | Dow Jones | -0.05% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | USD/JPY | 1.93% | | Gas naturale | -12.90% |
| 2 | Indice dollaro Fed (broad) | 1.44% | | VIX (volatilita) | -11.27% |
| 3 | Dow Jones | 1.32% | | Petrolio WTI | -3.23% |
| 4 | US 30Y Treasury Yield | 1.12% | | GBP/USD | -2.31% |
| 5 | US 5Y Treasury Yield | 1.04% | | Bitcoin | -1.49% |
| 6 | US 10Y Treasury Yield | 1.00% | | Solana | -0.88% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 5.45% | | VIX (volatilita) | -42.43% |
| 2 | US 5Y Treasury Yield | 3.84% | | GBP/USD | -6.21% |
| 3 | Nasdaq Composite | 3.34% | | Gas naturale | -3.95% |
| 4 | S&P 500 | 2.67% | | EUR/USD | -2.69% |
| 5 | US 10Y Treasury Yield | 2.65% | | Bitcoin | -2.60% |
| 6 | US 30Y Treasury Yield | 2.64% | | Solana | -2.19% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.012 | 2.67% | -42.43% | **45.10 pp** |
| S&P 500 vs Bitcoin | 0.078 | 2.67% | -2.60% | **5.27 pp** |
| EUR/USD vs Indice dollaro DXY | 0.036 | -2.69% | 0.00% | **-2.69 pp** |
| S&P 500 vs Oro (spot) | 0.031 | 2.67% | 0.00% | **2.67 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.052 | 2.65% | 0.00% | **2.65 pp** |
| Petrolio WTI vs Petrolio Brent | 0.795 | -0.48% | -1.42% | **0.94 pp** |
| S&P 500 vs Nasdaq Composite | 0.162 | 2.67% | 3.34% | **-0.67 pp** |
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
| Spread 10Y-2Y USA | 0.22 | 2026-12-29 | 0.03 |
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
| Ethereum | 1 576.5818 | 5.45% | 65.31% | -52.72% |
| Bitcoin | 48 668.6167 | -2.60% | 50.04% | -50.82% |
| Solana | 60.3300 | -2.19% | 46.98% | -56.10% |
| Nasdaq Composite | 24 936.3300 | 3.34% | 25.65% | -16.28% |
| S&P 500 | 7 393.4000 | 2.67% | 22.94% | -11.84% |
| US 5Y Treasury Yield | 4.8700 | 3.84% | 17.65% | -9.82% |
| Dow Jones | 50 455.9400 | -0.63% | 17.61% | -12.21% |
| US 10Y Treasury Yield | 5.0400 | 2.65% | 17.09% | -8.85% |
| USD/JPY | 161.8300 | 1.82% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.4400 | 2.64% | 13.44% | -7.58% |
| GBP/USD | 1.2801 | -6.21% | 8.44% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

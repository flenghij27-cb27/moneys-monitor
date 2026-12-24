# Moneys Monitor - Report di mercato

Generato: `2026-12-24T01:41:56+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-24T01:41:27+00:00` (646 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 0.01% | 0.00% | **0.01 pp** |
| 1w | 0.86% | 0.00% | **0.86 pp** |
| 1m | -2.47% | 0.00% | **-2.47 pp** |
| 3m | -13.11% | 0.00% | **-13.11 pp** |
| 6m | -7.59% | 7.01% | **-14.60 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 11.66% | | Gas naturale | -17.93% |
| 2 | Petrolio WTI | 11.46% | | Nasdaq Composite | -1.08% |
| 3 | VIX (volatilita) | 2.06% | | GBP/USD | -1.01% |
| 4 | S&P 500 | 0.82% | | Solana | -0.23% |
| 5 | Dow Jones | 0.65% | | EUR/USD | -0.11% |
| 6 | Indice dollaro Fed (broad) | 0.58% | | FTSE MIB | 0.00% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Nasdaq Composite | 7.10% | | VIX (volatilita) | -31.69% |
| 2 | S&P 500 | 5.80% | | Gas naturale | -12.90% |
| 3 | Dow Jones | 4.57% | | Petrolio WTI | -3.23% |
| 4 | US 5Y Treasury Yield | 4.29% | | GBP/USD | -3.22% |
| 5 | US 10Y Treasury Yield | 3.72% | | Ethereum | -2.32% |
| 6 | US 30Y Treasury Yield | 3.24% | | Solana | -2.04% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | US 5Y Treasury Yield | 3.18% | | VIX (volatilita) | -51.66% |
| 2 | S&P 500 | 2.82% | | Solana | -13.39% |
| 3 | US 10Y Treasury Yield | 2.03% | | Bitcoin | -10.02% |
| 4 | US 30Y Treasury Yield | 1.88% | | GBP/USD | -6.28% |
| 5 | USD/JPY | 1.74% | | Ethereum | -5.37% |
| 6 | Nasdaq Composite | 1.29% | | Gas naturale | -3.95% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.007 | 2.82% | -51.66% | **54.48 pp** |
| S&P 500 vs Bitcoin | 0.115 | 2.82% | -10.02% | **12.84 pp** |
| S&P 500 vs Oro (spot) | 0.066 | 2.82% | 0.00% | **2.82 pp** |
| EUR/USD vs Indice dollaro DXY | 0.002 | -2.60% | 0.00% | **-2.60 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.009 | 2.03% | 0.00% | **2.03 pp** |
| S&P 500 vs Nasdaq Composite | 0.643 | 2.82% | 1.29% | **1.53 pp** |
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
| US 2Y Treasury Rate | 4.85 | 2026-12-22 | -0.01 |
| US 10Y Treasury Rate | 5.02 | 2026-12-22 | 0.00 |
| US 30Y Treasury Rate | 5.41 | 2026-12-22 | 0.00 |
| Spread 10Y-2Y USA | 0.17 | 2026-12-23 | 0.00 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **17.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 17.3500 | -51.66% | 165.86% | -52.63% |
| Petrolio Brent | 93.0500 | -1.42% | 160.42% | -36.29% |
| Gas naturale | 2.7000 | -3.95% | 117.57% | -19.84% |
| Petrolio WTI | 86.6400 | -0.48% | 107.31% | -27.95% |
| Ethereum | 1 528.2818 | -5.37% | 85.58% | -52.72% |
| Bitcoin | 47 084.3235 | -10.02% | 71.73% | -50.82% |
| Solana | 59.0515 | -13.39% | 63.01% | -56.10% |
| S&P 500 | 7 378.4400 | 2.82% | 28.17% | -11.84% |
| Nasdaq Composite | 24 745.9800 | 1.29% | 27.01% | -16.28% |
| US 5Y Treasury Yield | 4.8600 | 3.18% | 18.59% | -9.82% |
| Dow Jones | 50 106.4600 | 1.03% | 17.90% | -12.21% |
| US 10Y Treasury Yield | 5.0200 | 2.03% | 17.82% | -8.85% |
| USD/JPY | 161.6700 | 1.74% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.4100 | 1.88% | 14.21% | -7.58% |
| GBP/USD | 1.2787 | -6.28% | 8.32% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

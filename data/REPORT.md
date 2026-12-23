# Moneys Monitor - Report di mercato

Generato: `2026-12-23T21:07:19+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-23T21:06:44+00:00` (645 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.45% | 0.00% | **-0.45 pp** |
| 1w | 2.08% | 0.00% | **2.08 pp** |
| 1m | -4.76% | 0.00% | **-4.76 pp** |
| 3m | -13.88% | 0.00% | **-13.88 pp** |
| 6m | -8.29% | 4.20% | **-12.49 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 11.66% | | Gas naturale | -17.93% |
| 2 | Petrolio WTI | 11.46% | | Solana | -1.62% |
| 3 | VIX (volatilita) | 2.06% | | Nasdaq Composite | -1.08% |
| 4 | US 5Y Treasury Yield | 0.83% | | GBP/USD | -1.01% |
| 5 | US 10Y Treasury Yield | 0.80% | | Bitcoin | -0.71% |
| 6 | US 30Y Treasury Yield | 0.74% | | Ethereum | -0.71% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Nasdaq Composite | 7.10% | | VIX (volatilita) | -31.69% |
| 2 | S&P 500 | 6.16% | | Gas naturale | -12.90% |
| 3 | Dow Jones | 4.33% | | Petrolio WTI | -3.23% |
| 4 | US 5Y Treasury Yield | 3.40% | | GBP/USD | -3.22% |
| 5 | US 10Y Treasury Yield | 3.29% | | EUR/USD | -0.24% |
| 6 | US 30Y Treasury Yield | 3.24% | | FTSE MIB | 0.00% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Dow Jones | 3.39% | | VIX (volatilita) | -51.66% |
| 2 | USD/JPY | 1.74% | | Bitcoin | -21.35% |
| 3 | Nasdaq Composite | 1.29% | | Solana | -18.31% |
| 4 | US 30Y Treasury Yield | 0.19% | | Ethereum | -9.14% |
| 5 | FTSE MIB | 0.00% | | GBP/USD | -6.28% |
| 6 | Euro Stoxx 50 | 0.00% | | Gas naturale | -3.95% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.015 | -0.08% | -51.66% | **51.58 pp** |
| S&P 500 vs Bitcoin | 0.115 | -0.08% | -21.35% | **21.27 pp** |
| EUR/USD vs Indice dollaro DXY | -0.007 | -2.60% | 0.00% | **-2.60 pp** |
| S&P 500 vs Nasdaq Composite | 0.155 | -0.08% | 1.29% | **-1.37 pp** |
| Petrolio WTI vs Petrolio Brent | 0.795 | -0.48% | -1.42% | **0.94 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.009 | -0.40% | 0.00% | **-0.40 pp** |
| S&P 500 vs Oro (spot) | 0.067 | -0.08% | 0.00% | **-0.08 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.86 | 2026-12-21 | 0.05 |
| US 10Y Treasury Rate | 5.02 | 2026-12-21 | 0.04 |
| US 30Y Treasury Rate | 5.41 | 2026-12-21 | 0.04 |
| Spread 10Y-2Y USA | 0.17 | 2026-12-22 | 0.01 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **16.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 17.3500 | -51.66% | 165.86% | -52.63% |
| Petrolio Brent | 93.0500 | -1.42% | 160.42% | -36.29% |
| Gas naturale | 2.7000 | -3.95% | 117.57% | -19.84% |
| Petrolio WTI | 86.6400 | -0.48% | 107.31% | -27.95% |
| Ethereum | 1 520.2579 | -9.14% | 87.92% | -52.72% |
| Bitcoin | 47 040.4135 | -21.35% | 77.27% | -50.82% |
| Solana | 59.1850 | -18.31% | 72.94% | -56.10% |
| S&P 500 | 7 318.0700 | -0.08% | 31.52% | -11.84% |
| Nasdaq Composite | 24 745.9800 | 1.29% | 27.01% | -16.28% |
| US 5Y Treasury Yield | 4.8600 | 0.00% | 18.67% | -9.82% |
| Dow Jones | 49 781.2300 | 3.39% | 18.01% | -12.21% |
| US 10Y Treasury Yield | 5.0200 | -0.40% | 17.82% | -8.85% |
| USD/JPY | 161.6700 | 1.74% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.4100 | 0.19% | 14.31% | -7.58% |
| GBP/USD | 1.2787 | -6.28% | 8.32% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

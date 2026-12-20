# Moneys Monitor - Report di mercato

Generato: `2026-12-20T16:57:40+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-20T16:57:11+00:00` (636 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 0.23% | 0.00% | **0.23 pp** |
| 1w | 2.95% | 0.00% | **2.95 pp** |
| 1m | -4.55% | 0.00% | **-4.55 pp** |
| 3m | -13.16% | 0.00% | **-13.16 pp** |
| 6m | -7.98% | 5.63% | **-13.61 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.47% | | Petrolio Brent | -17.79% |
| 2 | S&P 500 | 3.19% | | VIX (volatilita) | -14.26% |
| 3 | Nasdaq Composite | 1.92% | | Petrolio WTI | -7.70% |
| 4 | US 5Y Treasury Yield | 1.90% | | Ethereum | -1.45% |
| 5 | US 10Y Treasury Yield | 1.84% | | Bitcoin | -0.81% |
| 6 | US 30Y Treasury Yield | 1.51% | | GBP/USD | -0.68% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 11.94% | | VIX (volatilita) | -22.30% |
| 2 | Gas naturale | 9.67% | | Petrolio WTI | -13.27% |
| 3 | Solana | 8.68% | | Petrolio Brent | -9.56% |
| 4 | Nasdaq Composite | 5.51% | | GBP/USD | -3.39% |
| 5 | Bitcoin | 4.19% | | EUR/USD | -1.07% |
| 6 | Indice dollaro Fed (broad) | 2.69% | | S&P 500 | -0.85% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.96% | | Bitcoin | -21.45% |
| 2 | Nasdaq Composite | 1.54% | | VIX (volatilita) | -19.95% |
| 3 | USD/JPY | 1.39% | | Solana | -14.86% |
| 4 | FTSE MIB | 0.00% | | Petrolio Brent | -11.29% |
| 5 | Euro Stoxx 50 | 0.00% | | Petrolio WTI | -10.33% |
| 6 | Nikkei 225 | 0.00% | | Ethereum | -5.93% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | 0.120 | -4.83% | -21.45% | **16.62 pp** |
| S&P 500 vs VIX (volatilita) | 0.001 | -4.83% | -19.95% | **15.12 pp** |
| S&P 500 vs Nasdaq Composite | -0.054 | -4.83% | 1.54% | **-6.37 pp** |
| S&P 500 vs Oro (spot) | 0.069 | -4.83% | 0.00% | **-4.83 pp** |
| EUR/USD vs Indice dollaro DXY | -0.006 | -2.62% | 0.00% | **-2.62 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.023 | -2.16% | 0.00% | **-2.16 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | -10.33% | -11.29% | **0.96 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.81 | 2026-12-17 | 0.10 |
| US 10Y Treasury Rate | 4.99 | 2026-12-17 | 0.09 |
| US 30Y Treasury Rate | 5.38 | 2026-12-17 | 0.08 |
| Spread 10Y-2Y USA | 0.17 | 2026-12-18 | -0.01 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **18.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 20.3800 | -19.95% | 215.61% | -48.79% |
| Petrolio Brent | 83.3300 | -11.29% | 154.82% | -36.29% |
| Petrolio WTI | 77.7300 | -10.33% | 98.71% | -27.95% |
| Gas naturale | 3.2900 | 17.96% | 96.50% | -19.84% |
| Ethereum | 1 541.9178 | -5.93% | 88.82% | -52.72% |
| Bitcoin | 46 685.4904 | -21.45% | 87.51% | -50.82% |
| Solana | 59.9474 | -14.86% | 75.11% | -56.10% |
| S&P 500 | 7 196.6000 | -4.83% | 32.01% | -11.84% |
| Nasdaq Composite | 24 888.1800 | 1.54% | 28.03% | -16.28% |
| Dow Jones | 49 574.6300 | -1.24% | 22.14% | -12.21% |
| US 5Y Treasury Yield | 4.8200 | -1.63% | 21.84% | -9.82% |
| US 10Y Treasury Yield | 4.9900 | -2.16% | 19.75% | -8.85% |
| US 30Y Treasury Yield | 5.3800 | -1.47% | 15.39% | -7.58% |
| USD/JPY | 161.3300 | 1.39% | 14.77% | -6.19% |
| GBP/USD | 1.2918 | -5.22% | 7.99% | -5.35% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

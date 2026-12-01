# Moneys Monitor - Report di mercato

Generato: `2026-12-01T10:05:48+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-01T10:05:18+00:00` (591 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 1.51% | 0.00% | **1.51 pp** |
| 1w | 1.24% | 0.00% | **1.24 pp** |
| 1m | -5.79% | 0.00% | **-5.79 pp** |
| 3m | -11.23% | 0.00% | **-11.23 pp** |
| 6m | -0.38% | 15.61% | **-15.99 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.45% | | VIX (volatilita) | -11.16% |
| 2 | Bitcoin | 4.47% | | Petrolio WTI | -8.14% |
| 3 | Ethereum | 4.34% | | Petrolio Brent | -1.23% |
| 4 | Solana | 4.16% | | GBP/USD | -0.62% |
| 5 | US 5Y Treasury Yield | 1.94% | | EUR/USD | -0.57% |
| 6 | US 10Y Treasury Yield | 1.86% | | FTSE MIB | 0.00% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.45% | | Petrolio WTI | -23.77% |
| 2 | S&P 500 | 6.29% | | Petrolio Brent | -20.33% |
| 3 | Dow Jones | 5.56% | | VIX (volatilita) | -16.28% |
| 4 | Solana | 3.91% | | GBP/USD | -2.63% |
| 5 | Indice dollaro Fed (broad) | 2.20% | | US 5Y Treasury Yield | -2.47% |
| 6 | USD/JPY | 1.54% | | US 10Y Treasury Yield | -1.98% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 40.80% | | Bitcoin | -17.50% |
| 2 | Gas naturale | 18.53% | | Ethereum | -17.19% |
| 3 | Petrolio Brent | 0.87% | | Solana | -11.88% |
| 4 | US 30Y Treasury Yield | 0.57% | | Nasdaq Composite | -6.46% |
| 5 | FTSE MIB | 0.00% | | S&P 500 | -4.89% |
| 6 | Euro Stoxx 50 | 0.00% | | GBP/USD | -3.75% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.401 | -4.89% | 40.80% | **-45.69 pp** |
| S&P 500 vs Bitcoin | -0.063 | -4.89% | -17.50% | **12.61 pp** |
| S&P 500 vs Oro (spot) | -0.038 | -4.89% | 0.00% | **-4.89 pp** |
| Petrolio WTI vs Petrolio Brent | 0.778 | -2.28% | 0.87% | **-3.15 pp** |
| EUR/USD vs Indice dollaro DXY | -0.073 | -2.49% | 0.00% | **-2.49 pp** |
| S&P 500 vs Nasdaq Composite | -0.070 | -4.89% | -6.46% | **1.57 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.035 | -1.00% | 0.00% | **-1.00 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-10-01 | 0.13 |
| CPI USA (indice) | 337.48 | 2026-10-01 | 1.18 |
| CPI Core USA (indice) | 339.90 | 2026-10-01 | 1.00 |
| Disoccupazione USA | 4.10 | 2026-10-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 293.00 | 2026-10-01 | 165.00 |
| US 2Y Treasury Rate | 4.69 | 2026-11-27 | 0.08 |
| US 10Y Treasury Rate | 4.94 | 2026-11-27 | 0.09 |
| US 30Y Treasury Rate | 5.33 | 2026-11-27 | 0.09 |
| Spread 10Y-2Y USA | 0.19 | 2026-11-30 | -0.06 |
| Bund Germania 10Y | 3.42 | 2026-10-01 | -0.06 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **25.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 23.8100 | 40.80% | 330.61% | -37.93% |
| Petrolio Brent | 91.8000 | 0.87% | 137.94% | -29.82% |
| Petrolio WTI | 82.2400 | -2.28% | 92.73% | -23.77% |
| Gas naturale | 3.3000 | 18.53% | 91.67% | -19.84% |
| Solana | 73.4276 | -11.88% | 61.69% | -44.65% |
| Ethereum | 1 703.1860 | -17.19% | 51.34% | -41.49% |
| Bitcoin | 60 918.3406 | -17.50% | 43.60% | -32.79% |
| S&P 500 | 7 344.7300 | -4.89% | 33.10% | -11.62% |
| Nasdaq Composite | 24 479.2100 | -6.46% | 32.70% | -14.54% |
| Dow Jones | 50 823.7300 | -2.90% | 26.32% | -11.41% |
| US 5Y Treasury Yield | 4.7400 | -1.66% | 25.02% | -9.82% |
| US 10Y Treasury Yield | 4.9400 | -1.00% | 19.63% | -8.85% |
| US 30Y Treasury Yield | 5.3300 | 0.57% | 14.79% | -7.58% |
| USD/JPY | 159.2800 | -0.23% | 14.58% | -6.19% |
| GBP/USD | 1.3023 | -3.75% | 8.08% | -4.58% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

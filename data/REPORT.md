# Moneys Monitor - Report di mercato

Generato: `2026-12-02T01:29:22+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-02T01:28:42+00:00` (592 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.41% | 0.00% | **-0.41 pp** |
| 1w | 0.56% | 0.00% | **0.56 pp** |
| 1m | -6.51% | 0.00% | **-6.51 pp** |
| 3m | -11.55% | 0.00% | **-11.55 pp** |
| 6m | -1.84% | 15.71% | **-17.55 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.45% | | Petrolio WTI | -8.14% |
| 2 | Nasdaq Composite | 1.45% | | VIX (volatilita) | -7.77% |
| 3 | S&P 500 | 0.65% | | Ethereum | -2.58% |
| 4 | US 5Y Treasury Yield | 0.42% | | Bitcoin | -2.02% |
| 5 | USD/JPY | 0.33% | | Solana | -1.61% |
| 6 | Indice dollaro Fed (broad) | 0.32% | | Petrolio Brent | -1.23% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.45% | | VIX (volatilita) | -38.81% |
| 2 | S&P 500 | 6.29% | | Petrolio WTI | -23.77% |
| 3 | Dow Jones | 2.70% | | Petrolio Brent | -20.33% |
| 4 | Indice dollaro Fed (broad) | 2.20% | | GBP/USD | -2.63% |
| 5 | USD/JPY | 1.54% | | Ethereum | -0.67% |
| 6 | US 5Y Treasury Yield | 1.06% | | EUR/USD | -0.51% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 27.67% | | Ethereum | -19.82% |
| 2 | Gas naturale | 18.53% | | Bitcoin | -19.61% |
| 3 | Petrolio Brent | 0.87% | | Solana | -14.32% |
| 4 | FTSE MIB | 0.00% | | Nasdaq Composite | -6.46% |
| 5 | Euro Stoxx 50 | 0.00% | | S&P 500 | -4.89% |
| 6 | Nikkei 225 | 0.00% | | GBP/USD | -3.75% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.245 | -4.89% | 27.67% | **-32.56 pp** |
| S&P 500 vs Bitcoin | -0.015 | -4.89% | -19.61% | **14.72 pp** |
| S&P 500 vs Oro (spot) | -0.030 | -4.89% | 0.00% | **-4.89 pp** |
| Petrolio WTI vs Petrolio Brent | 0.778 | -2.28% | 0.87% | **-3.15 pp** |
| EUR/USD vs Indice dollaro DXY | -0.072 | -2.75% | 0.00% | **-2.75 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.035 | -2.38% | 0.00% | **-2.38 pp** |
| S&P 500 vs Nasdaq Composite | -0.070 | -4.89% | -6.46% | **1.57 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.48 | 2026-10-01 | 1.18 |
| CPI Core USA (indice) | 339.90 | 2026-10-01 | 1.00 |
| Disoccupazione USA | 4.10 | 2026-10-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 293.00 | 2026-10-01 | 165.00 |
| US 2Y Treasury Rate | 4.74 | 2026-11-30 | 0.05 |
| US 10Y Treasury Rate | 4.93 | 2026-11-30 | -0.01 |
| US 30Y Treasury Rate | 5.31 | 2026-11-30 | -0.02 |
| Spread 10Y-2Y USA | 0.19 | 2026-11-30 | -0.06 |
| Bund Germania 10Y | 3.42 | 2026-10-01 | -0.06 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **19.0 bp**, 30Y-10Y **38.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 21.9600 | 27.67% | 330.88% | -38.81% |
| Petrolio Brent | 91.8000 | 0.87% | 137.94% | -29.82% |
| Petrolio WTI | 82.2400 | -2.28% | 92.73% | -23.77% |
| Gas naturale | 3.3000 | 18.53% | 91.67% | -19.84% |
| Solana | 72.2472 | -14.32% | 60.87% | -44.65% |
| Ethereum | 1 659.3215 | -19.82% | 51.31% | -41.49% |
| Bitcoin | 59 688.2484 | -19.61% | 42.54% | -32.79% |
| S&P 500 | 7 344.7300 | -4.89% | 33.10% | -11.62% |
| Nasdaq Composite | 24 479.2100 | -6.46% | 32.70% | -14.54% |
| Dow Jones | 50 935.3300 | -1.61% | 26.29% | -11.41% |
| US 5Y Treasury Yield | 4.7600 | -1.86% | 24.56% | -9.82% |
| US 10Y Treasury Yield | 4.9300 | -2.38% | 19.04% | -8.85% |
| USD/JPY | 159.2800 | -0.23% | 14.58% | -6.19% |
| US 30Y Treasury Yield | 5.3100 | -1.12% | 14.47% | -7.58% |
| GBP/USD | 1.3023 | -3.75% | 8.08% | -4.58% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

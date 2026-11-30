# Moneys Monitor - Report di mercato

Generato: `2026-11-30T02:52:18+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-11-30T02:51:44+00:00` (589 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 0.77% | 0.00% | **0.77 pp** |
| 1w | 0.93% | 0.00% | **0.93 pp** |
| 1m | -7.11% | 0.00% | **-7.11 pp** |
| 3m | -11.87% | 0.00% | **-11.87 pp** |
| 6m | -0.50% | 15.61% | **-16.11 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.45% | | Petrolio WTI | -8.14% |
| 2 | Nasdaq Composite | 2.31% | | Petrolio Brent | -1.23% |
| 3 | Solana | 2.02% | | US 10Y Treasury Yield | -1.22% |
| 4 | Ethereum | 1.86% | | US 30Y Treasury Yield | -1.13% |
| 5 | Bitcoin | 1.77% | | US 5Y Treasury Yield | -0.85% |
| 6 | VIX (volatilita) | 1.67% | | GBP/USD | -0.82% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 9.12% | | Petrolio WTI | -23.77% |
| 2 | Gas naturale | 6.45% | | Petrolio Brent | -20.33% |
| 3 | Solana | 6.28% | | US 5Y Treasury Yield | -4.91% |
| 4 | Bitcoin | 3.78% | | US 10Y Treasury Yield | -4.34% |
| 5 | Dow Jones | 3.42% | | US 30Y Treasury Yield | -3.14% |
| 6 | Ethereum | 1.96% | | S&P 500 | -1.92% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 52.97% | | Ethereum | -21.68% |
| 2 | Gas naturale | 18.53% | | Bitcoin | -19.63% |
| 3 | Petrolio Brent | 0.87% | | Solana | -17.01% |
| 4 | FTSE MIB | 0.00% | | Nasdaq Composite | -7.03% |
| 5 | Euro Stoxx 50 | 0.00% | | S&P 500 | -5.78% |
| 6 | Nikkei 225 | 0.00% | | US 5Y Treasury Yield | -3.93% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.230 | -5.78% | 52.97% | **-58.75 pp** |
| S&P 500 vs Bitcoin | -0.042 | -5.78% | -19.63% | **13.85 pp** |
| S&P 500 vs Oro (spot) | -0.027 | -5.78% | 0.00% | **-5.78 pp** |
| Petrolio WTI vs Petrolio Brent | 0.778 | -2.28% | 0.87% | **-3.15 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.038 | -3.00% | 0.00% | **-3.00 pp** |
| EUR/USD vs Indice dollaro DXY | -0.072 | -1.55% | 0.00% | **-1.55 pp** |
| S&P 500 vs Nasdaq Composite | 0.642 | -5.78% | -7.03% | **1.25 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-10-01 | 0.13 |
| CPI USA (indice) | 337.48 | 2026-10-01 | 1.18 |
| CPI Core USA (indice) | 339.90 | 2026-10-01 | 1.00 |
| Disoccupazione USA | 4.10 | 2026-10-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 293.00 | 2026-10-01 | 165.00 |
| US 2Y Treasury Rate | 4.61 | 2026-11-25 | -0.02 |
| US 10Y Treasury Rate | 4.85 | 2026-11-25 | -0.06 |
| US 30Y Treasury Rate | 5.24 | 2026-11-25 | -0.06 |
| Spread 10Y-2Y USA | 0.25 | 2026-11-27 | 0.01 |
| Bund Germania 10Y | 3.42 | 2026-10-01 | -0.06 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **24.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 26.8000 | 52.97% | 326.22% | -37.93% |
| Petrolio Brent | 91.8000 | 0.87% | 137.94% | -29.82% |
| Petrolio WTI | 82.2400 | -2.28% | 92.73% | -23.77% |
| Gas naturale | 3.3000 | 18.53% | 91.67% | -19.84% |
| Solana | 71.8330 | -17.01% | 60.26% | -44.65% |
| Ethereum | 1 669.6019 | -21.68% | 48.97% | -41.49% |
| Bitcoin | 60 484.6512 | -19.63% | 40.33% | -32.79% |
| Nasdaq Composite | 24 129.5000 | -7.03% | 32.51% | -14.54% |
| S&P 500 | 7 182.7800 | -5.78% | 32.43% | -11.62% |
| Dow Jones | 50 774.9400 | -3.24% | 26.56% | -11.41% |
| US 5Y Treasury Yield | 4.6500 | -3.93% | 24.01% | -9.82% |
| US 10Y Treasury Yield | 4.8500 | -3.00% | 18.89% | -8.85% |
| USD/JPY | 158.7600 | -0.45% | 14.93% | -6.19% |
| US 30Y Treasury Yield | 5.2400 | -1.32% | 14.23% | -7.58% |
| GBP/USD | 1.3104 | -3.25% | 8.35% | -3.99% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

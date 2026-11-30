# Moneys Monitor - Report di mercato

Generato: `2026-11-30T18:36:05+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-11-30T18:35:33+00:00` (590 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 0.17% | 0.00% | **0.17 pp** |
| 1w | 0.49% | 0.00% | **0.49 pp** |
| 1m | -7.65% | 0.00% | **-7.65 pp** |
| 3m | -12.21% | 0.00% | **-12.21 pp** |
| 6m | -1.40% | 15.61% | **-17.00 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.45% | | VIX (volatilita) | -11.16% |
| 2 | Nasdaq Composite | 2.31% | | Petrolio WTI | -8.14% |
| 3 | S&P 500 | 1.60% | | Bitcoin | -1.89% |
| 4 | Dow Jones | 1.18% | | Petrolio Brent | -1.23% |
| 5 | Indice dollaro Fed (broad) | 0.77% | | US 10Y Treasury Yield | -1.22% |
| 6 | Solana | 0.13% | | US 30Y Treasury Yield | -1.13% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.45% | | Petrolio WTI | -23.77% |
| 2 | Solana | 4.31% | | Petrolio Brent | -20.33% |
| 3 | Dow Jones | 3.42% | | VIX (volatilita) | -16.28% |
| 4 | Indice dollaro Fed (broad) | 1.81% | | US 5Y Treasury Yield | -4.91% |
| 5 | S&P 500 | 1.70% | | US 10Y Treasury Yield | -4.34% |
| 6 | USD/JPY | 0.48% | | US 30Y Treasury Yield | -3.14% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 40.80% | | Ethereum | -23.42% |
| 2 | Gas naturale | 18.53% | | Bitcoin | -22.52% |
| 3 | Petrolio Brent | 0.87% | | Solana | -18.55% |
| 4 | FTSE MIB | 0.00% | | Nasdaq Composite | -7.03% |
| 5 | Euro Stoxx 50 | 0.00% | | S&P 500 | -4.94% |
| 6 | Nikkei 225 | 0.00% | | US 5Y Treasury Yield | -3.93% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.242 | -4.94% | 40.80% | **-45.74 pp** |
| S&P 500 vs Bitcoin | -0.075 | -4.94% | -22.52% | **17.58 pp** |
| S&P 500 vs Oro (spot) | -0.038 | -4.94% | 0.00% | **-4.94 pp** |
| Petrolio WTI vs Petrolio Brent | 0.778 | -2.28% | 0.87% | **-3.15 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.038 | -3.00% | 0.00% | **-3.00 pp** |
| EUR/USD vs Indice dollaro DXY | -0.025 | -2.49% | 0.00% | **-2.49 pp** |
| S&P 500 vs Nasdaq Composite | -0.076 | -4.94% | -7.03% | **2.09 pp** |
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
| VIX (volatilita) | 23.8100 | 40.80% | 330.61% | -37.93% |
| Petrolio Brent | 91.8000 | 0.87% | 137.94% | -29.82% |
| Petrolio WTI | 82.2400 | -2.28% | 92.73% | -23.77% |
| Gas naturale | 3.3000 | 18.53% | 91.67% | -19.84% |
| Solana | 70.4967 | -18.55% | 59.51% | -44.65% |
| Ethereum | 1 632.3895 | -23.42% | 47.87% | -41.49% |
| Bitcoin | 58 309.7638 | -22.52% | 39.12% | -32.79% |
| S&P 500 | 7 297.4900 | -4.94% | 33.00% | -11.62% |
| Nasdaq Composite | 24 129.5000 | -7.03% | 32.51% | -14.54% |
| Dow Jones | 50 774.9400 | -3.24% | 26.56% | -11.41% |
| US 5Y Treasury Yield | 4.6500 | -3.93% | 24.01% | -9.82% |
| US 10Y Treasury Yield | 4.8500 | -3.00% | 18.89% | -8.85% |
| USD/JPY | 158.7600 | -0.45% | 14.93% | -6.19% |
| US 30Y Treasury Yield | 5.2400 | -1.32% | 14.23% | -7.58% |
| GBP/USD | 1.3104 | -3.25% | 8.35% | -3.99% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

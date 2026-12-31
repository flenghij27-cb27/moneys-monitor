# Moneys Monitor - Report di mercato

Generato: `2026-12-31T01:50:43+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-31T01:50:10+00:00` (667 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 0.84% | 0.00% | **0.84 pp** |
| 1w | 0.69% | 0.00% | **0.69 pp** |
| 1m | 2.79% | 0.00% | **2.79 pp** |
| 3m | -11.27% | 0.00% | **-11.27 pp** |
| 6m | -11.65% | 0.00% | **-11.65 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 3.88% | | Petrolio WTI | -6.63% |
| 2 | Bitcoin | 3.46% | | Petrolio Brent | -5.33% |
| 3 | Solana | 2.47% | | Gas naturale | -2.96% |
| 4 | VIX (volatilita) | 0.78% | | Dow Jones | -0.98% |
| 5 | US 10Y Treasury Yield | 0.60% | | S&P 500 | -0.84% |
| 6 | US 5Y Treasury Yield | 0.41% | | Nasdaq Composite | -0.61% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 3.47% | | Gas naturale | -20.61% |
| 2 | Bitcoin | 2.50% | | VIX (volatilita) | -8.53% |
| 3 | USD/JPY | 1.93% | | Petrolio Brent | -4.04% |
| 4 | US 10Y Treasury Yield | 1.81% | | GBP/USD | -2.31% |
| 5 | US 30Y Treasury Yield | 1.68% | | Petrolio WTI | -1.63% |
| 6 | US 5Y Treasury Yield | 1.45% | | EUR/USD | -0.87% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 11.89% | | VIX (volatilita) | -34.69% |
| 2 | Bitcoin | 7.05% | | Petrolio WTI | -7.08% |
| 3 | US 5Y Treasury Yield | 5.16% | | Gas naturale | -6.79% |
| 4 | US 10Y Treasury Yield | 4.54% | | Petrolio Brent | -6.67% |
| 5 | US 30Y Treasury Yield | 4.20% | | GBP/USD | -6.21% |
| 6 | Solana | 3.59% | | EUR/USD | -2.73% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.012 | 2.07% | -34.69% | **36.76 pp** |
| S&P 500 vs Bitcoin | 0.070 | 2.07% | 7.05% | **-4.98 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.051 | 4.54% | 0.00% | **4.54 pp** |
| EUR/USD vs Indice dollaro DXY | 0.035 | -2.73% | 0.00% | **-2.73 pp** |
| S&P 500 vs Oro (spot) | 0.031 | 2.07% | 0.00% | **2.07 pp** |
| S&P 500 vs Nasdaq Composite | 0.644 | 2.07% | 3.34% | **-1.27 pp** |
| Petrolio WTI vs Petrolio Brent | 0.797 | -7.08% | -6.67% | **-0.41 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.85 | 2026-12-29 | 0.00 |
| US 10Y Treasury Rate | 5.07 | 2026-12-29 | 0.03 |
| US 30Y Treasury Rate | 5.46 | 2026-12-29 | 0.02 |
| Spread 10Y-2Y USA | 0.23 | 2026-12-30 | 0.01 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **22.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 15.5500 | -34.69% | 164.84% | -58.71% |
| Petrolio Brent | 88.0900 | -6.67% | 161.41% | -36.29% |
| Gas naturale | 2.6200 | -6.79% | 118.06% | -20.61% |
| Petrolio WTI | 80.9000 | -7.08% | 109.71% | -27.95% |
| Ethereum | 1 635.0605 | 11.89% | 66.10% | -52.72% |
| Bitcoin | 50 706.4978 | 7.05% | 51.30% | -50.82% |
| Solana | 60.9330 | 3.59% | 46.09% | -56.10% |
| Nasdaq Composite | 24 936.3300 | 3.34% | 25.65% | -16.28% |
| S&P 500 | 7 331.4400 | 2.07% | 22.53% | -11.84% |
| Dow Jones | 49 962.5100 | -1.69% | 17.90% | -12.21% |
| US 5Y Treasury Yield | 4.8900 | 5.16% | 16.50% | -9.82% |
| US 10Y Treasury Yield | 5.0700 | 4.54% | 16.02% | -8.85% |
| USD/JPY | 161.8300 | 1.82% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.4600 | 4.20% | 12.20% | -7.58% |
| GBP/USD | 1.2801 | -6.21% | 8.44% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

# Moneys Monitor - Report di mercato

Generato: `2026-12-31T13:59:49+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-31T13:59:16+00:00` (668 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 1.16% | 0.00% | **1.16 pp** |
| 1w | 1.06% | 0.00% | **1.06 pp** |
| 1m | 2.91% | 0.00% | **2.91 pp** |
| 3m | -11.13% | 0.00% | **-11.13 pp** |
| 6m | -11.38% | 0.00% | **-11.38 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Solana | 5.29% | | Petrolio WTI | -6.63% |
| 2 | Ethereum | 4.13% | | Petrolio Brent | -5.33% |
| 3 | Bitcoin | 3.83% | | Gas naturale | -2.96% |
| 4 | VIX (volatilita) | 0.78% | | Dow Jones | -0.98% |
| 5 | US 10Y Treasury Yield | 0.60% | | S&P 500 | -0.84% |
| 6 | US 5Y Treasury Yield | 0.41% | | Nasdaq Composite | -0.83% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Solana | 3.86% | | Gas naturale | -20.61% |
| 2 | Ethereum | 3.72% | | VIX (volatilita) | -8.53% |
| 3 | Bitcoin | 2.87% | | Petrolio Brent | -4.04% |
| 4 | USD/JPY | 1.93% | | GBP/USD | -2.31% |
| 5 | US 10Y Treasury Yield | 1.81% | | Petrolio WTI | -1.63% |
| 6 | US 30Y Treasury Yield | 1.68% | | EUR/USD | -0.87% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 12.16% | | VIX (volatilita) | -34.69% |
| 2 | Bitcoin | 7.44% | | Petrolio WTI | -7.08% |
| 3 | Solana | 6.44% | | Gas naturale | -6.79% |
| 4 | US 5Y Treasury Yield | 5.16% | | Petrolio Brent | -6.67% |
| 5 | US 10Y Treasury Yield | 4.54% | | GBP/USD | -6.21% |
| 6 | US 30Y Treasury Yield | 4.20% | | EUR/USD | -2.73% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.012 | 2.07% | -34.69% | **36.76 pp** |
| S&P 500 vs Bitcoin | 0.069 | 2.07% | 7.44% | **-5.37 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.051 | 4.54% | 0.00% | **4.54 pp** |
| EUR/USD vs Indice dollaro DXY | 0.035 | -2.73% | 0.00% | **-2.73 pp** |
| S&P 500 vs Oro (spot) | 0.031 | 2.07% | 0.00% | **2.07 pp** |
| S&P 500 vs Nasdaq Composite | 0.165 | 2.07% | 1.02% | **1.05 pp** |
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
| Ethereum | 1 639.0510 | 12.16% | 66.27% | -52.72% |
| Bitcoin | 50 890.6042 | 7.44% | 51.61% | -50.82% |
| Solana | 62.6057 | 6.44% | 48.80% | -56.10% |
| Nasdaq Composite | 24 729.8200 | 1.02% | 25.44% | -16.28% |
| S&P 500 | 7 331.4400 | 2.07% | 22.53% | -11.84% |
| Dow Jones | 49 962.5100 | -1.69% | 17.90% | -12.21% |
| US 5Y Treasury Yield | 4.8900 | 5.16% | 16.50% | -9.82% |
| US 10Y Treasury Yield | 5.0700 | 4.54% | 16.02% | -8.85% |
| USD/JPY | 161.8300 | 1.82% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.4600 | 4.20% | 12.20% | -7.58% |
| GBP/USD | 1.2801 | -6.21% | 8.44% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

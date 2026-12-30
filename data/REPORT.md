# Moneys Monitor - Report di mercato

Generato: `2026-12-30T21:51:59+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-30T21:51:28+00:00` (666 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 0.34% | 0.00% | **0.34 pp** |
| 1w | -0.28% | 0.00% | **-0.28 pp** |
| 1m | 0.58% | 0.00% | **0.58 pp** |
| 3m | -12.65% | 0.00% | **-12.65 pp** |
| 6m | -11.68% | -0.53% | **-11.15 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 2.24% | | Petrolio WTI | -6.63% |
| 2 | Bitcoin | 1.91% | | Petrolio Brent | -5.33% |
| 3 | VIX (volatilita) | 0.78% | | Gas naturale | -2.96% |
| 4 | US 10Y Treasury Yield | 0.60% | | Nasdaq Composite | -0.61% |
| 5 | US 5Y Treasury Yield | 0.41% | | EUR/USD | -0.61% |
| 6 | US 30Y Treasury Yield | 0.37% | | Indice dollaro Fed (broad) | -0.40% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | USD/JPY | 1.93% | | Gas naturale | -20.61% |
| 2 | US 10Y Treasury Yield | 1.81% | | VIX (volatilita) | -8.53% |
| 3 | US 30Y Treasury Yield | 1.68% | | Petrolio Brent | -4.04% |
| 4 | US 5Y Treasury Yield | 1.45% | | Solana | -2.31% |
| 5 | Indice dollaro Fed (broad) | 1.44% | | GBP/USD | -2.31% |
| 6 | Dow Jones | 1.32% | | Petrolio WTI | -1.63% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 5.28% | | VIX (volatilita) | -34.69% |
| 2 | US 5Y Treasury Yield | 5.16% | | Petrolio WTI | -7.08% |
| 3 | US 10Y Treasury Yield | 4.54% | | Gas naturale | -6.79% |
| 4 | US 30Y Treasury Yield | 4.20% | | Petrolio Brent | -6.67% |
| 5 | Nasdaq Composite | 3.34% | | GBP/USD | -6.21% |
| 6 | S&P 500 | 2.67% | | Solana | -3.60% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.024 | 2.67% | -34.69% | **37.36 pp** |
| S&P 500 vs Bitcoin | 0.077 | 2.67% | -1.91% | **4.58 pp** |
| US 10Y Treasury Yield vs Oro (spot) | -0.050 | 4.54% | 0.00% | **4.54 pp** |
| EUR/USD vs Indice dollaro DXY | -0.149 | -2.73% | 0.00% | **-2.73 pp** |
| S&P 500 vs Oro (spot) | 0.031 | 2.67% | 0.00% | **2.67 pp** |
| S&P 500 vs Nasdaq Composite | 0.162 | 2.67% | 3.34% | **-0.67 pp** |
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
| Spread 10Y-2Y USA | 0.22 | 2026-12-29 | 0.03 |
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
| Ethereum | 1 573.9991 | 5.28% | 65.25% | -52.72% |
| Bitcoin | 49 011.9521 | -1.91% | 50.30% | -50.82% |
| Solana | 59.4615 | -3.60% | 46.63% | -56.10% |
| Nasdaq Composite | 24 936.3300 | 3.34% | 25.65% | -16.28% |
| S&P 500 | 7 393.4000 | 2.67% | 22.94% | -11.84% |
| Dow Jones | 50 455.9400 | -0.63% | 17.61% | -12.21% |
| US 5Y Treasury Yield | 4.8900 | 5.16% | 16.50% | -9.82% |
| US 10Y Treasury Yield | 5.0700 | 4.54% | 16.02% | -8.85% |
| USD/JPY | 161.8300 | 1.82% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.4600 | 4.20% | 12.20% | -7.58% |
| GBP/USD | 1.2801 | -6.21% | 8.44% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

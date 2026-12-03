# Moneys Monitor - Report di mercato

Generato: `2026-12-03T21:05:51+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-03T21:05:10+00:00` (595 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -2.24% | 0.00% | **-2.24 pp** |
| 1w | -0.97% | 0.00% | **-0.97 pp** |
| 1m | -7.22% | 0.00% | **-7.22 pp** |
| 3m | -13.15% | 0.00% | **-13.15 pp** |
| 6m | -2.97% | 17.81% | **-20.78 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 7.06% | | Bitcoin | -12.51% |
| 2 | Petrolio WTI | 5.45% | | Solana | -5.90% |
| 3 | US 5Y Treasury Yield | 2.73% | | Gas naturale | -4.85% |
| 4 | US 10Y Treasury Yield | 2.64% | | VIX (volatilita) | -4.57% |
| 5 | US 30Y Treasury Yield | 1.88% | | Ethereum | -3.47% |
| 6 | Dow Jones | 0.63% | | GBP/USD | -0.62% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.77% | | VIX (volatilita) | -30.27% |
| 2 | Nasdaq Composite | 4.03% | | Petrolio Brent | -20.16% |
| 3 | US 5Y Treasury Yield | 3.16% | | Petrolio WTI | -16.11% |
| 4 | US 10Y Treasury Yield | 2.85% | | Bitcoin | -11.73% |
| 5 | S&P 500 | 2.78% | | Solana | -3.11% |
| 6 | Dow Jones | 2.48% | | GBP/USD | -2.63% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.15% | | Bitcoin | -26.77% |
| 2 | Petrolio Brent | 7.54% | | Ethereum | -19.84% |
| 3 | Petrolio WTI | 3.04% | | Solana | -16.19% |
| 4 | US 5Y Treasury Yield | 2.30% | | VIX (volatilita) | -13.10% |
| 5 | US 30Y Treasury Yield | 1.69% | | Nasdaq Composite | -7.01% |
| 6 | US 10Y Treasury Yield | 1.61% | | EUR/USD | -3.91% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | -0.058 | -2.36% | -26.77% | **24.41 pp** |
| S&P 500 vs VIX (volatilita) | -0.251 | -2.36% | -13.10% | **10.74 pp** |
| S&P 500 vs Nasdaq Composite | -0.062 | -2.36% | -7.01% | **4.65 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | 3.04% | 7.54% | **-4.50 pp** |
| EUR/USD vs Indice dollaro DXY | -0.027 | -3.91% | 0.00% | **-3.91 pp** |
| S&P 500 vs Oro (spot) | -0.039 | -2.36% | 0.00% | **-2.36 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.031 | 1.61% | 0.00% | **1.61 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.48 | 2026-10-01 | 1.18 |
| CPI Core USA (indice) | 339.90 | 2026-10-01 | 1.00 |
| Disoccupazione USA | 4.10 | 2026-10-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 293.00 | 2026-10-01 | 165.00 |
| US 2Y Treasury Rate | 4.84 | 2026-12-01 | 0.10 |
| US 10Y Treasury Rate | 5.06 | 2026-12-01 | 0.13 |
| US 30Y Treasury Rate | 5.41 | 2026-12-01 | 0.10 |
| Spread 10Y-2Y USA | 0.21 | 2026-12-02 | -0.01 |
| Bund Germania 10Y | 3.42 | 2026-10-01 | -0.06 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **22.0 bp**, 30Y-10Y **35.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 18.3800 | -13.10% | 334.39% | -48.79% |
| Petrolio Brent | 98.2800 | 7.54% | 139.84% | -29.82% |
| Petrolio WTI | 86.7200 | 3.04% | 94.24% | -23.77% |
| Gas naturale | 3.1400 | 13.15% | 93.90% | -19.84% |
| Solana | 68.1804 | -16.19% | 63.11% | -44.65% |
| Bitcoin | 52 330.1604 | -26.77% | 58.18% | -39.65% |
| Ethereum | 1 614.9816 | -19.84% | 50.23% | -41.72% |
| Nasdaq Composite | 24 689.0100 | -7.01% | 32.94% | -14.54% |
| S&P 500 | 7 401.2600 | -2.36% | 32.49% | -11.62% |
| Dow Jones | 51 257.3200 | -1.40% | 26.38% | -11.41% |
| US 5Y Treasury Yield | 4.8900 | 2.30% | 25.75% | -9.82% |
| US 10Y Treasury Yield | 5.0600 | 1.61% | 21.03% | -8.85% |
| US 30Y Treasury Yield | 5.4100 | 1.69% | 15.92% | -7.58% |
| USD/JPY | 159.2800 | -0.23% | 14.58% | -6.19% |
| GBP/USD | 1.3023 | -3.75% | 8.08% | -4.58% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

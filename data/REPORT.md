# Moneys Monitor - Report di mercato

Generato: `2026-12-03T06:28:54+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-03T06:28:21+00:00` (594 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -1.56% | 0.00% | **-1.56 pp** |
| 1w | -0.29% | 0.00% | **-0.29 pp** |
| 1m | -6.65% | 0.00% | **-6.65 pp** |
| 3m | -12.66% | 0.00% | **-12.66 pp** |
| 6m | -2.17% | 17.81% | **-19.98 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 7.06% | | VIX (volatilita) | -12.30% |
| 2 | Petrolio WTI | 5.45% | | Solana | -5.96% |
| 3 | US 5Y Treasury Yield | 2.73% | | Gas naturale | -4.85% |
| 4 | US 10Y Treasury Yield | 2.64% | | Ethereum | -4.59% |
| 5 | US 30Y Treasury Yield | 1.88% | | Bitcoin | -4.57% |
| 6 | Dow Jones | 0.63% | | GBP/USD | -0.62% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.77% | | VIX (volatilita) | -27.65% |
| 2 | Nasdaq Composite | 4.03% | | Petrolio Brent | -20.16% |
| 3 | US 5Y Treasury Yield | 3.16% | | Petrolio WTI | -16.11% |
| 4 | US 10Y Treasury Yield | 2.85% | | Bitcoin | -3.73% |
| 5 | S&P 500 | 2.78% | | Solana | -3.18% |
| 6 | Dow Jones | 2.48% | | Ethereum | -2.81% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.15% | | Ethereum | -20.77% |
| 2 | Petrolio Brent | 7.54% | | Bitcoin | -20.13% |
| 3 | Petrolio WTI | 3.04% | | Solana | -16.25% |
| 4 | US 5Y Treasury Yield | 2.30% | | Nasdaq Composite | -7.01% |
| 5 | US 30Y Treasury Yield | 1.69% | | GBP/USD | -3.75% |
| 6 | US 10Y Treasury Yield | 1.61% | | EUR/USD | -2.89% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | -0.066 | -2.36% | -20.13% | **17.77 pp** |
| S&P 500 vs Nasdaq Composite | -0.062 | -2.36% | -7.01% | **4.65 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | 3.04% | 7.54% | **-4.50 pp** |
| EUR/USD vs Indice dollaro DXY | -0.073 | -2.89% | 0.00% | **-2.89 pp** |
| S&P 500 vs Oro (spot) | -0.039 | -2.36% | 0.00% | **-2.36 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.031 | 1.61% | 0.00% | **1.61 pp** |
| S&P 500 vs VIX (volatilita) | -0.401 | -2.36% | -0.82% | **-1.54 pp** |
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
| VIX (volatilita) | 19.2600 | -0.82% | 333.87% | -46.34% |
| Petrolio Brent | 98.2800 | 7.54% | 139.84% | -29.82% |
| Petrolio WTI | 86.7200 | 3.04% | 94.24% | -23.77% |
| Gas naturale | 3.1400 | 13.15% | 93.90% | -19.84% |
| Solana | 68.1328 | -16.25% | 63.19% | -44.65% |
| Ethereum | 1 596.3737 | -20.77% | 51.16% | -42.39% |
| Bitcoin | 57 077.3015 | -20.13% | 42.53% | -34.18% |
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

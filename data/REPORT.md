# Moneys Monitor - Report di mercato

Generato: `2026-12-04T10:45:21+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-04T10:44:48+00:00` (597 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.52% | 0.00% | **-0.52 pp** |
| 1w | -1.40% | 0.00% | **-1.40 pp** |
| 1m | -6.51% | 0.00% | **-6.51 pp** |
| 3m | -13.32% | 0.00% | **-13.32 pp** |
| 6m | -2.67% | 16.04% | **-18.70 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 7.06% | | Gas naturale | -4.85% |
| 2 | Petrolio WTI | 5.45% | | VIX (volatilita) | -4.57% |
| 3 | US 5Y Treasury Yield | 0.41% | | Ethereum | -2.59% |
| 4 | Nasdaq Composite | 0.34% | | Bitcoin | -1.65% |
| 5 | USD/JPY | 0.33% | | Solana | -1.28% |
| 6 | Indice dollaro Fed (broad) | 0.32% | | GBP/USD | -0.62% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.77% | | VIX (volatilita) | -30.27% |
| 2 | Nasdaq Composite | 5.03% | | Petrolio Brent | -20.16% |
| 3 | US 5Y Treasury Yield | 4.69% | | Petrolio WTI | -16.11% |
| 4 | US 10Y Treasury Yield | 3.26% | | Bitcoin | -13.40% |
| 5 | S&P 500 | 2.78% | | Solana | -4.40% |
| 6 | US 30Y Treasury Yield | 2.26% | | Ethereum | -4.02% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.15% | | Bitcoin | -24.57% |
| 2 | Petrolio Brent | 7.54% | | Ethereum | -18.27% |
| 3 | US 5Y Treasury Yield | 4.25% | | Solana | -14.54% |
| 4 | Petrolio WTI | 3.04% | | VIX (volatilita) | -13.10% |
| 5 | US 10Y Treasury Yield | 2.63% | | Nasdaq Composite | -5.39% |
| 6 | US 30Y Treasury Yield | 2.07% | | EUR/USD | -3.91% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | -0.046 | -2.36% | -24.57% | **22.21 pp** |
| S&P 500 vs VIX (volatilita) | -0.251 | -2.36% | -13.10% | **10.74 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | 3.04% | 7.54% | **-4.50 pp** |
| EUR/USD vs Indice dollaro DXY | -0.074 | -3.91% | 0.00% | **-3.91 pp** |
| S&P 500 vs Nasdaq Composite | 0.645 | -2.36% | -5.39% | **3.03 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.031 | 2.63% | 0.00% | **2.63 pp** |
| S&P 500 vs Oro (spot) | -0.031 | -2.36% | 0.00% | **-2.36 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.48 | 2026-10-01 | 1.18 |
| CPI Core USA (indice) | 339.90 | 2026-10-01 | 1.00 |
| Disoccupazione USA | 4.10 | 2026-10-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 293.00 | 2026-10-01 | 165.00 |
| US 2Y Treasury Rate | 4.86 | 2026-12-02 | 0.02 |
| US 10Y Treasury Rate | 5.07 | 2026-12-02 | 0.01 |
| US 30Y Treasury Rate | 5.42 | 2026-12-02 | 0.01 |
| Spread 10Y-2Y USA | 0.22 | 2026-12-03 | 0.01 |
| Bund Germania 10Y | 3.42 | 2026-10-01 | -0.06 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **21.0 bp**, 30Y-10Y **35.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 18.3800 | -13.10% | 334.39% | -48.79% |
| Petrolio Brent | 98.2800 | 7.54% | 139.84% | -29.82% |
| Petrolio WTI | 86.7200 | 3.04% | 94.24% | -23.77% |
| Gas naturale | 3.1400 | 13.15% | 93.90% | -19.84% |
| Bitcoin | 51 468.8637 | -24.57% | 57.31% | -40.65% |
| Solana | 67.3087 | -14.54% | 55.77% | -44.87% |
| Ethereum | 1 573.1730 | -18.27% | 48.08% | -43.23% |
| S&P 500 | 7 401.2600 | -2.36% | 32.49% | -11.62% |
| Nasdaq Composite | 24 773.0200 | -5.39% | 30.07% | -14.54% |
| US 5Y Treasury Yield | 4.9100 | 4.25% | 25.72% | -9.82% |
| Dow Jones | 51 156.8700 | -1.22% | 23.76% | -11.41% |
| US 10Y Treasury Yield | 5.0700 | 2.63% | 20.85% | -8.85% |
| US 30Y Treasury Yield | 5.4200 | 2.07% | 15.73% | -7.58% |
| USD/JPY | 159.2800 | -0.23% | 14.58% | -6.19% |
| GBP/USD | 1.3023 | -3.75% | 8.08% | -4.58% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

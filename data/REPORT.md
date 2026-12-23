# Moneys Monitor - Report di mercato

Generato: `2026-12-23T13:15:45+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-23T13:15:09+00:00` (644 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.45% | 0.00% | **-0.45 pp** |
| 1w | 2.09% | 0.00% | **2.09 pp** |
| 1m | -4.76% | 0.00% | **-4.76 pp** |
| 3m | -13.88% | 0.00% | **-13.88 pp** |
| 6m | -8.28% | 4.20% | **-12.48 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.47% | | Petrolio Brent | -17.79% |
| 2 | US 5Y Treasury Yield | 0.83% | | Petrolio WTI | -7.70% |
| 3 | US 10Y Treasury Yield | 0.80% | | VIX (volatilita) | -2.24% |
| 4 | US 30Y Treasury Yield | 0.74% | | Solana | -1.93% |
| 5 | Indice dollaro Fed (broad) | 0.58% | | Nasdaq Composite | -1.08% |
| 6 | USD/JPY | 0.21% | | GBP/USD | -1.01% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 9.67% | | VIX (volatilita) | -30.92% |
| 2 | Nasdaq Composite | 7.10% | | Petrolio WTI | -13.27% |
| 3 | S&P 500 | 6.16% | | Petrolio Brent | -9.56% |
| 4 | Dow Jones | 4.33% | | GBP/USD | -3.22% |
| 5 | Bitcoin | 3.55% | | EUR/USD | -0.40% |
| 6 | US 5Y Treasury Yield | 3.40% | | FTSE MIB | 0.00% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.96% | | VIX (volatilita) | -40.23% |
| 2 | Dow Jones | 3.39% | | Bitcoin | -21.05% |
| 3 | USD/JPY | 1.74% | | Solana | -18.57% |
| 4 | Nasdaq Composite | 1.29% | | Petrolio Brent | -11.29% |
| 5 | US 30Y Treasury Yield | 0.19% | | Petrolio WTI | -10.33% |
| 6 | FTSE MIB | 0.00% | | Ethereum | -9.15% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.008 | -0.08% | -40.23% | **40.15 pp** |
| S&P 500 vs Bitcoin | 0.115 | -0.08% | -21.05% | **20.97 pp** |
| EUR/USD vs Indice dollaro DXY | 0.002 | -2.28% | 0.00% | **-2.28 pp** |
| S&P 500 vs Nasdaq Composite | 0.155 | -0.08% | 1.29% | **-1.37 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | -10.33% | -11.29% | **0.96 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.009 | -0.40% | 0.00% | **-0.40 pp** |
| S&P 500 vs Oro (spot) | 0.067 | -0.08% | 0.00% | **-0.08 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.86 | 2026-12-21 | 0.05 |
| US 10Y Treasury Rate | 5.02 | 2026-12-21 | 0.04 |
| US 30Y Treasury Rate | 5.41 | 2026-12-21 | 0.04 |
| Spread 10Y-2Y USA | 0.17 | 2026-12-22 | 0.01 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **16.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 17.0000 | -40.23% | 185.98% | -52.63% |
| Petrolio Brent | 83.3300 | -11.29% | 154.82% | -36.29% |
| Petrolio WTI | 77.7300 | -10.33% | 98.71% | -27.95% |
| Gas naturale | 3.2900 | 17.96% | 96.50% | -19.84% |
| Ethereum | 1 519.9618 | -9.15% | 87.92% | -52.72% |
| Bitcoin | 47 222.9747 | -21.05% | 77.26% | -50.82% |
| Solana | 59.0020 | -18.57% | 73.00% | -56.10% |
| S&P 500 | 7 318.0700 | -0.08% | 31.52% | -11.84% |
| Nasdaq Composite | 24 745.9800 | 1.29% | 27.01% | -16.28% |
| US 5Y Treasury Yield | 4.8600 | 0.00% | 18.67% | -9.82% |
| Dow Jones | 49 781.2300 | 3.39% | 18.01% | -12.21% |
| US 10Y Treasury Yield | 5.0200 | -0.40% | 17.82% | -8.85% |
| USD/JPY | 161.6700 | 1.74% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.4100 | 0.19% | 14.31% | -7.58% |
| GBP/USD | 1.2787 | -6.28% | 8.32% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

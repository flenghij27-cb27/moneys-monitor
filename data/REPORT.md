# Moneys Monitor - Report di mercato

Generato: `2026-12-22T13:38:05+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-22T13:37:32+00:00` (641 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.04% | 0.00% | **-0.04 pp** |
| 1w | 0.67% | 0.00% | **0.67 pp** |
| 1m | -6.04% | 0.00% | **-6.04 pp** |
| 3m | -13.85% | 0.00% | **-13.85 pp** |
| 6m | -8.74% | 5.32% | **-14.06 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.47% | | Petrolio Brent | -17.79% |
| 2 | S&P 500 | 1.46% | | VIX (volatilita) | -14.67% |
| 3 | Indice dollaro Fed (broad) | 0.58% | | Petrolio WTI | -7.70% |
| 4 | Nasdaq Composite | 0.52% | | Solana | -1.33% |
| 5 | Dow Jones | 0.45% | | Ethereum | -1.27% |
| 6 | USD/JPY | 0.21% | | GBP/USD | -1.01% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 9.67% | | VIX (volatilita) | -25.20% |
| 2 | Nasdaq Composite | 7.33% | | Petrolio WTI | -13.27% |
| 3 | S&P 500 | 3.62% | | Petrolio Brent | -9.56% |
| 4 | Dow Jones | 2.68% | | GBP/USD | -3.22% |
| 5 | Indice dollaro Fed (broad) | 2.63% | | Bitcoin | -1.62% |
| 6 | US 30Y Treasury Yield | 2.09% | | Ethereum | -1.45% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.96% | | VIX (volatilita) | -29.19% |
| 2 | Nasdaq Composite | 2.83% | | Bitcoin | -25.83% |
| 3 | USD/JPY | 1.74% | | Solana | -22.06% |
| 4 | Dow Jones | 1.43% | | Ethereum | -13.81% |
| 5 | FTSE MIB | 0.00% | | Petrolio Brent | -11.29% |
| 6 | Euro Stoxx 50 | 0.00% | | Petrolio WTI | -10.33% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.014 | -1.55% | -29.19% | **27.64 pp** |
| S&P 500 vs Bitcoin | 0.109 | -1.55% | -25.83% | **24.28 pp** |
| S&P 500 vs Nasdaq Composite | -0.050 | -1.55% | 2.83% | **-4.38 pp** |
| EUR/USD vs Indice dollaro DXY | 0.002 | -2.58% | 0.00% | **-2.58 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.009 | -1.78% | 0.00% | **-1.78 pp** |
| S&P 500 vs Oro (spot) | 0.023 | -1.55% | 0.00% | **-1.55 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | -10.33% | -11.29% | **0.96 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.81 | 2026-12-18 | 0.00 |
| US 10Y Treasury Rate | 4.98 | 2026-12-18 | -0.01 |
| US 30Y Treasury Rate | 5.37 | 2026-12-18 | -0.01 |
| Spread 10Y-2Y USA | 0.16 | 2026-12-21 | -0.01 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **17.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 17.3900 | -29.19% | 212.98% | -51.55% |
| Petrolio Brent | 83.3300 | -11.29% | 154.82% | -36.29% |
| Petrolio WTI | 77.7300 | -10.33% | 98.71% | -27.95% |
| Gas naturale | 3.2900 | 17.96% | 96.50% | -19.84% |
| Ethereum | 1 468.0025 | -13.81% | 87.89% | -52.72% |
| Bitcoin | 45 182.5284 | -25.83% | 85.62% | -50.82% |
| Solana | 57.2308 | -22.06% | 73.34% | -56.10% |
| S&P 500 | 7 301.3300 | -1.55% | 32.31% | -11.84% |
| Nasdaq Composite | 25 017.2800 | 2.83% | 28.05% | -16.28% |
| US 5Y Treasury Yield | 4.8200 | -1.43% | 21.74% | -9.82% |
| Dow Jones | 49 799.8300 | 1.43% | 20.88% | -12.21% |
| US 10Y Treasury Yield | 4.9800 | -1.78% | 19.66% | -8.85% |
| US 30Y Treasury Yield | 5.3700 | -0.74% | 15.39% | -7.58% |
| USD/JPY | 161.6700 | 1.74% | 14.77% | -6.19% |
| GBP/USD | 1.2787 | -6.28% | 8.32% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

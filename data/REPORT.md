# Moneys Monitor - Report di mercato

Generato: `2026-12-22T21:15:35+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-22T21:14:59+00:00` (642 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 1.29% | 0.00% | **1.29 pp** |
| 1w | 2.11% | 0.00% | **2.11 pp** |
| 1m | -4.75% | 0.00% | **-4.75 pp** |
| 3m | -12.94% | 0.00% | **-12.94 pp** |
| 6m | -7.67% | 5.32% | **-13.00 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.47% | | Petrolio Brent | -17.79% |
| 2 | Bitcoin | 5.06% | | Petrolio WTI | -7.70% |
| 3 | Solana | 3.72% | | VIX (volatilita) | -2.24% |
| 4 | Ethereum | 2.98% | | GBP/USD | -1.01% |
| 5 | S&P 500 | 0.66% | | US 10Y Treasury Yield | -0.20% |
| 6 | Indice dollaro Fed (broad) | 0.58% | | US 30Y Treasury Yield | -0.19% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 9.67% | | VIX (volatilita) | -30.92% |
| 2 | Nasdaq Composite | 7.33% | | Petrolio WTI | -13.27% |
| 3 | S&P 500 | 4.00% | | Petrolio Brent | -9.56% |
| 4 | Solana | 3.85% | | GBP/USD | -3.22% |
| 5 | Bitcoin | 3.16% | | EUR/USD | -0.40% |
| 6 | Ethereum | 2.79% | | FTSE MIB | 0.00% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.96% | | VIX (volatilita) | -40.23% |
| 2 | Nasdaq Composite | 2.83% | | Bitcoin | -22.23% |
| 3 | USD/JPY | 1.74% | | Solana | -18.07% |
| 4 | Dow Jones | 1.43% | | Petrolio Brent | -11.29% |
| 5 | S&P 500 | 0.12% | | Petrolio WTI | -10.33% |
| 6 | FTSE MIB | 0.00% | | Ethereum | -10.10% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.015 | 0.12% | -40.23% | **40.35 pp** |
| S&P 500 vs Bitcoin | 0.115 | 0.12% | -22.23% | **22.35 pp** |
| S&P 500 vs Nasdaq Composite | 0.153 | 0.12% | 2.83% | **-2.71 pp** |
| EUR/USD vs Indice dollaro DXY | -0.006 | -2.28% | 0.00% | **-2.28 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.009 | -1.78% | 0.00% | **-1.78 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | -10.33% | -11.29% | **0.96 pp** |
| S&P 500 vs Oro (spot) | 0.067 | 0.12% | 0.00% | **0.12 pp** |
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
| VIX (volatilita) | 17.0000 | -40.23% | 185.98% | -52.63% |
| Petrolio Brent | 83.3300 | -11.29% | 154.82% | -36.29% |
| Petrolio WTI | 77.7300 | -10.33% | 98.71% | -27.95% |
| Gas naturale | 3.2900 | 17.96% | 96.50% | -19.84% |
| Ethereum | 1 531.1024 | -10.10% | 88.70% | -52.72% |
| Bitcoin | 47 377.9975 | -22.23% | 88.41% | -50.82% |
| Solana | 60.1615 | -18.07% | 75.27% | -56.10% |
| S&P 500 | 7 349.1600 | 0.12% | 32.38% | -11.84% |
| Nasdaq Composite | 25 017.2800 | 2.83% | 28.05% | -16.28% |
| US 5Y Treasury Yield | 4.8200 | -1.43% | 21.74% | -9.82% |
| Dow Jones | 49 799.8300 | 1.43% | 20.88% | -12.21% |
| US 10Y Treasury Yield | 4.9800 | -1.78% | 19.66% | -8.85% |
| US 30Y Treasury Yield | 5.3700 | -0.74% | 15.39% | -7.58% |
| USD/JPY | 161.6700 | 1.74% | 14.77% | -6.19% |
| GBP/USD | 1.2787 | -6.28% | 8.32% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

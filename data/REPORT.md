# Moneys Monitor - Report di mercato

Generato: `2026-12-26T19:58:04+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-26T19:57:32+00:00` (654 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 0.10% | 0.00% | **0.10 pp** |
| 1w | 2.88% | 0.00% | **2.88 pp** |
| 1m | 4.80% | 0.00% | **4.80 pp** |
| 3m | -12.25% | 0.00% | **-12.25 pp** |
| 6m | -9.63% | 1.25% | **-10.88 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 11.66% | | Gas naturale | -17.93% |
| 2 | Petrolio WTI | 11.46% | | VIX (volatilita) | -9.63% |
| 3 | Dow Jones | 0.86% | | GBP/USD | -1.01% |
| 4 | S&P 500 | 0.82% | | Solana | -0.97% |
| 5 | Nasdaq Composite | 0.63% | | FTSE MIB | 0.00% |
| 6 | Indice dollaro Fed (broad) | 0.58% | | Euro Stoxx 50 | 0.00% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Bitcoin | 9.70% | | VIX (volatilita) | -34.03% |
| 2 | Ethereum | 6.28% | | Gas naturale | -12.90% |
| 3 | S&P 500 | 5.80% | | Petrolio WTI | -3.23% |
| 4 | US 5Y Treasury Yield | 4.29% | | GBP/USD | -3.22% |
| 5 | Solana | 3.92% | | EUR/USD | -0.15% |
| 6 | US 10Y Treasury Yield | 3.72% | | FTSE MIB | 0.00% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 18.54% | | VIX (volatilita) | -41.10% |
| 2 | Bitcoin | 14.01% | | GBP/USD | -6.28% |
| 3 | Solana | 6.52% | | Gas naturale | -3.95% |
| 4 | Nasdaq Composite | 6.12% | | EUR/USD | -2.19% |
| 5 | US 5Y Treasury Yield | 3.18% | | Petrolio Brent | -1.42% |
| 6 | S&P 500 | 2.82% | | Petrolio WTI | -0.48% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.021 | 2.82% | -41.10% | **43.92 pp** |
| S&P 500 vs Bitcoin | 0.120 | 2.82% | 14.01% | **-11.19 pp** |
| S&P 500 vs Nasdaq Composite | -0.053 | 2.82% | 6.12% | **-3.30 pp** |
| S&P 500 vs Oro (spot) | -0.009 | 2.82% | 0.00% | **2.82 pp** |
| EUR/USD vs Indice dollaro DXY | -0.042 | -2.19% | 0.00% | **-2.19 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.069 | 2.03% | 0.00% | **2.03 pp** |
| Petrolio WTI vs Petrolio Brent | 0.795 | -0.48% | -1.42% | **0.94 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.85 | 2026-12-22 | -0.01 |
| US 10Y Treasury Rate | 5.02 | 2026-12-22 | 0.00 |
| US 30Y Treasury Rate | 5.41 | 2026-12-22 | 0.00 |
| Spread 10Y-2Y USA | 0.19 | 2026-12-24 | 0.02 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **17.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 15.6800 | -41.10% | 168.24% | -56.31% |
| Petrolio Brent | 93.0500 | -1.42% | 160.42% | -36.29% |
| Gas naturale | 2.7000 | -3.95% | 117.57% | -19.84% |
| Petrolio WTI | 86.6400 | -0.48% | 107.31% | -27.95% |
| Ethereum | 1 580.1891 | 18.54% | 67.50% | -52.72% |
| Bitcoin | 49 469.8296 | 14.01% | 60.13% | -50.82% |
| Solana | 60.2780 | 6.52% | 49.96% | -56.10% |
| S&P 500 | 7 378.4400 | 2.82% | 28.17% | -11.84% |
| Nasdaq Composite | 25 187.1500 | 6.12% | 26.85% | -16.28% |
| US 5Y Treasury Yield | 4.8600 | 3.18% | 18.59% | -9.82% |
| Dow Jones | 50 539.1500 | 1.04% | 18.12% | -12.21% |
| US 10Y Treasury Yield | 5.0200 | 2.03% | 17.82% | -8.85% |
| USD/JPY | 161.6700 | 1.74% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.4100 | 1.88% | 14.21% | -7.58% |
| GBP/USD | 1.2787 | -6.28% | 8.32% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

# Moneys Monitor - Report di mercato

Generato: `2026-12-17T12:32:44+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-17T12:32:13+00:00` (626 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 2.63% | 0.00% | **2.63 pp** |
| 1w | -1.40% | 0.00% | **-1.40 pp** |
| 1m | -7.37% | 0.00% | **-7.37 pp** |
| 3m | -15.01% | 0.00% | **-15.01 pp** |
| 6m | -9.62% | 5.61% | **-15.23 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 9.98% | | Petrolio Brent | -17.79% |
| 2 | Bitcoin | 7.28% | | Petrolio WTI | -7.70% |
| 3 | Gas naturale | 6.47% | | US 5Y Treasury Yield | -0.85% |
| 4 | Solana | 6.35% | | GBP/USD | -0.68% |
| 5 | VIX (volatilita) | 3.21% | | US 10Y Treasury Yield | -0.41% |
| 6 | Nasdaq Composite | 1.48% | | EUR/USD | -0.27% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 16.35% | | Petrolio WTI | -13.27% |
| 2 | Gas naturale | 9.67% | | Petrolio Brent | -9.56% |
| 3 | Indice dollaro Fed (broad) | 2.69% | | Dow Jones | -5.56% |
| 4 | USD/JPY | 1.96% | | Bitcoin | -4.62% |
| 5 | FTSE MIB | 0.00% | | US 5Y Treasury Yield | -3.92% |
| 6 | Euro Stoxx 50 | 0.00% | | S&P 500 | -3.90% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 31.61% | | Bitcoin | -24.22% |
| 2 | Gas naturale | 17.96% | | Solana | -19.33% |
| 3 | USD/JPY | 1.39% | | Ethereum | -14.43% |
| 4 | FTSE MIB | 0.00% | | Petrolio Brent | -11.29% |
| 5 | Euro Stoxx 50 | 0.00% | | Petrolio WTI | -10.33% |
| 6 | Nikkei 225 | 0.00% | | S&P 500 | -8.14% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | 0.029 | -8.14% | 31.61% | **-39.75 pp** |
| S&P 500 vs Bitcoin | -0.031 | -8.14% | -24.22% | **16.08 pp** |
| S&P 500 vs Oro (spot) | 0.017 | -8.14% | 0.00% | **-8.14 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.007 | -6.02% | 0.00% | **-6.02 pp** |
| EUR/USD vs Indice dollaro DXY | -0.028 | -2.59% | 0.00% | **-2.59 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | -10.33% | -11.29% | **0.96 pp** |
| S&P 500 vs Nasdaq Composite | 0.072 | -8.14% | -7.56% | **-0.58 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.67 | 2026-12-15 | -0.05 |
| US 10Y Treasury Rate | 4.84 | 2026-12-15 | -0.02 |
| US 30Y Treasury Rate | 5.24 | 2026-12-15 | 0.00 |
| Spread 10Y-2Y USA | 0.19 | 2026-12-16 | 0.02 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **17.0 bp**, 30Y-10Y **40.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 25.4000 | 31.61% | 211.13% | -48.79% |
| Petrolio Brent | 83.3300 | -11.29% | 154.82% | -36.29% |
| Petrolio WTI | 77.7300 | -10.33% | 98.71% | -27.95% |
| Gas naturale | 3.2900 | 17.96% | 96.50% | -19.84% |
| Bitcoin | 45 754.3578 | -24.22% | 85.75% | -50.82% |
| Ethereum | 1 440.8215 | -14.43% | 79.80% | -52.72% |
| Solana | 57.0045 | -19.33% | 69.95% | -56.10% |
| S&P 500 | 6 974.0800 | -8.14% | 30.06% | -11.84% |
| Nasdaq Composite | 23 448.5000 | -7.56% | 23.94% | -16.28% |
| Dow Jones | 47 916.4200 | -7.15% | 21.59% | -12.21% |
| US 5Y Treasury Yield | 4.6600 | -6.43% | 19.63% | -9.82% |
| US 10Y Treasury Yield | 4.8400 | -6.02% | 17.69% | -8.85% |
| USD/JPY | 161.3300 | 1.39% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.2400 | -4.20% | 13.77% | -7.58% |
| GBP/USD | 1.2918 | -5.22% | 7.99% | -5.35% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

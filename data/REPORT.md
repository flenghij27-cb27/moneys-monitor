# Moneys Monitor - Report di mercato

Generato: `2026-12-17T01:52:57+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-17T01:52:23+00:00` (625 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 1.41% | 0.00% | **1.41 pp** |
| 1w | -2.42% | 0.00% | **-2.42 pp** |
| 1m | -8.28% | 0.00% | **-8.28 pp** |
| 3m | -15.57% | 0.00% | **-15.57 pp** |
| 6m | -10.44% | 5.61% | **-16.04 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.47% | | Petrolio Brent | -17.79% |
| 2 | Ethereum | 5.96% | | Petrolio WTI | -7.70% |
| 3 | Bitcoin | 5.20% | | Nasdaq Composite | -0.87% |
| 4 | VIX (volatilita) | 3.21% | | US 5Y Treasury Yield | -0.85% |
| 5 | Solana | 2.63% | | GBP/USD | -0.68% |
| 6 | S&P 500 | 1.17% | | US 10Y Treasury Yield | -0.41% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 16.35% | | Petrolio WTI | -13.27% |
| 2 | Gas naturale | 9.67% | | Petrolio Brent | -9.56% |
| 3 | Indice dollaro Fed (broad) | 2.69% | | Bitcoin | -6.47% |
| 4 | USD/JPY | 1.96% | | Dow Jones | -5.56% |
| 5 | FTSE MIB | 0.00% | | Ethereum | -5.38% |
| 6 | Euro Stoxx 50 | 0.00% | | Solana | -4.58% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 31.61% | | Bitcoin | -25.69% |
| 2 | Gas naturale | 17.96% | | Solana | -22.15% |
| 3 | USD/JPY | 1.39% | | Ethereum | -17.56% |
| 4 | FTSE MIB | 0.00% | | Petrolio Brent | -11.29% |
| 5 | Euro Stoxx 50 | 0.00% | | Petrolio WTI | -10.33% |
| 6 | Nikkei 225 | 0.00% | | Nasdaq Composite | -9.27% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | 0.029 | -8.14% | 31.61% | **-39.75 pp** |
| S&P 500 vs Bitcoin | -0.038 | -8.14% | -25.69% | **17.55 pp** |
| S&P 500 vs Oro (spot) | 0.017 | -8.14% | 0.00% | **-8.14 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.007 | -6.02% | 0.00% | **-6.02 pp** |
| EUR/USD vs Indice dollaro DXY | -0.028 | -2.59% | 0.00% | **-2.59 pp** |
| S&P 500 vs Nasdaq Composite | 0.648 | -8.14% | -9.27% | **1.13 pp** |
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
| Bitcoin | 44 867.7417 | -25.69% | 83.30% | -50.82% |
| Ethereum | 1 388.1261 | -17.56% | 73.76% | -52.72% |
| Solana | 55.0128 | -22.15% | 65.85% | -56.10% |
| S&P 500 | 6 974.0800 | -8.14% | 30.06% | -11.84% |
| Nasdaq Composite | 23 106.4300 | -9.27% | 23.02% | -16.28% |
| Dow Jones | 47 916.4200 | -7.15% | 21.59% | -12.21% |
| US 5Y Treasury Yield | 4.6600 | -6.43% | 19.63% | -9.82% |
| US 10Y Treasury Yield | 4.8400 | -6.02% | 17.69% | -8.85% |
| USD/JPY | 161.3300 | 1.39% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.2400 | -4.20% | 13.77% | -7.58% |
| GBP/USD | 1.2918 | -5.22% | 7.99% | -5.35% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

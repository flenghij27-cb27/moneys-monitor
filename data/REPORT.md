# Moneys Monitor - Report di mercato

Generato: `2026-12-16T16:48:17+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-16T16:47:41+00:00` (624 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -1.58% | 0.00% | **-1.58 pp** |
| 1w | -3.31% | 0.00% | **-3.31 pp** |
| 1m | -8.63% | 0.00% | **-8.63 pp** |
| 3m | -16.32% | 0.00% | **-16.32 pp** |
| 6m | -11.51% | 4.57% | **-16.09 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 3.21% | | Ethereum | -4.89% |
| 2 | Petrolio Brent | 3.13% | | Bitcoin | -4.82% |
| 3 | USD/JPY | 0.49% | | Petrolio WTI | -2.89% |
| 4 | Indice dollaro Fed (broad) | 0.46% | | Solana | -2.82% |
| 5 | FTSE MIB | 0.00% | | S&P 500 | -2.44% |
| 6 | Euro Stoxx 50 | 0.00% | | Dow Jones | -1.62% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.49% | | Petrolio WTI | -15.49% |
| 2 | VIX (volatilita) | 16.35% | | Ethereum | -9.43% |
| 3 | Indice dollaro Fed (broad) | 2.69% | | Bitcoin | -8.95% |
| 4 | USD/JPY | 1.96% | | Solana | -6.29% |
| 5 | FTSE MIB | 0.00% | | Dow Jones | -5.96% |
| 6 | Euro Stoxx 50 | 0.00% | | Petrolio Brent | -5.30% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 31.61% | | Bitcoin | -26.82% |
| 2 | Gas naturale | 11.96% | | Solana | -20.69% |
| 3 | Petrolio Brent | 8.45% | | Ethereum | -20.00% |
| 4 | USD/JPY | 1.39% | | S&P 500 | -9.53% |
| 5 | FTSE MIB | 0.00% | | Nasdaq Composite | -9.27% |
| 6 | Euro Stoxx 50 | 0.00% | | Dow Jones | -8.85% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | 0.041 | -9.53% | 31.61% | **-41.14 pp** |
| S&P 500 vs Bitcoin | -0.056 | -9.53% | -26.82% | **17.29 pp** |
| Petrolio WTI vs Petrolio Brent | 0.772 | -2.67% | 8.45% | **-11.12 pp** |
| S&P 500 vs Oro (spot) | 0.018 | -9.53% | 0.00% | **-9.53 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.006 | -4.71% | 0.00% | **-4.71 pp** |
| EUR/USD vs Indice dollaro DXY | -0.079 | -2.59% | 0.00% | **-2.59 pp** |
| S&P 500 vs Nasdaq Composite | 0.062 | -9.53% | -9.27% | **-0.26 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.72 | 2026-12-14 | -0.02 |
| US 10Y Treasury Rate | 4.86 | 2026-12-14 | -0.02 |
| US 30Y Treasury Rate | 5.24 | 2026-12-14 | -0.02 |
| Spread 10Y-2Y USA | 0.17 | 2026-12-15 | 0.03 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **14.0 bp**, 30Y-10Y **38.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 25.4000 | 31.61% | 211.13% | -48.79% |
| Petrolio Brent | 101.3600 | 8.45% | 140.13% | -29.82% |
| Petrolio WTI | 84.2100 | -2.67% | 94.87% | -23.77% |
| Gas naturale | 3.0900 | 11.96% | 94.28% | -19.84% |
| Bitcoin | 42 649.5719 | -26.82% | 79.75% | -50.82% |
| Ethereum | 1 310.0498 | -20.00% | 69.29% | -52.72% |
| Solana | 53.6022 | -20.69% | 65.40% | -56.10% |
| S&P 500 | 6 893.4600 | -9.53% | 29.49% | -11.84% |
| Nasdaq Composite | 23 106.4300 | -9.27% | 23.02% | -16.28% |
| Dow Jones | 47 713.5100 | -8.85% | 21.94% | -12.21% |
| US 5Y Treasury Yield | 4.7000 | -5.05% | 19.70% | -9.82% |
| US 10Y Treasury Yield | 4.8600 | -4.71% | 17.72% | -8.85% |
| USD/JPY | 161.3300 | 1.39% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.2400 | -3.50% | 13.75% | -7.58% |
| GBP/USD | 1.2918 | -5.22% | 7.99% | -5.35% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

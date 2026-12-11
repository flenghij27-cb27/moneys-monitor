# Moneys Monitor - Report di mercato

Generato: `2026-12-11T11:02:34+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-11T11:01:42+00:00` (613 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.69% | 0.00% | **-0.69 pp** |
| 1w | -0.93% | 0.00% | **-0.93 pp** |
| 1m | -5.41% | 0.00% | **-5.41 pp** |
| 3m | -14.98% | 0.00% | **-14.98 pp** |
| 6m | -9.04% | 9.38% | **-18.42 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 3.13% | | VIX (volatilita) | -5.04% |
| 2 | USD/JPY | 0.80% | | Dow Jones | -3.13% |
| 3 | Indice dollaro Fed (broad) | 0.48% | | Nasdaq Composite | -3.03% |
| 4 | S&P 500 | 0.01% | | Petrolio WTI | -2.89% |
| 5 | FTSE MIB | 0.00% | | Solana | -2.61% |
| 6 | Euro Stoxx 50 | 0.00% | | US 10Y Treasury Yield | -1.80% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.49% | | Petrolio WTI | -15.49% |
| 2 | VIX (volatilita) | 12.79% | | Solana | -6.20% |
| 3 | Indice dollaro Fed (broad) | 2.40% | | Nasdaq Composite | -5.81% |
| 4 | Bitcoin | 2.34% | | Petrolio Brent | -5.30% |
| 5 | Ethereum | 2.33% | | Dow Jones | -3.93% |
| 6 | USD/JPY | 1.96% | | US 10Y Treasury Yield | -2.96% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 11.96% | | Bitcoin | -20.69% |
| 2 | Petrolio Brent | 8.45% | | Solana | -17.05% |
| 3 | VIX (volatilita) | 4.07% | | Ethereum | -9.95% |
| 4 | US 5Y Treasury Yield | 3.02% | | Dow Jones | -5.90% |
| 5 | USD/JPY | 1.50% | | Nasdaq Composite | -5.07% |
| 6 | US 10Y Treasury Yield | 1.23% | | GBP/USD | -4.40% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | 0.074 | -1.30% | -20.69% | **19.39 pp** |
| Petrolio WTI vs Petrolio Brent | 0.772 | -2.67% | 8.45% | **-11.12 pp** |
| S&P 500 vs VIX (volatilita) | 0.100 | -1.30% | 4.07% | **-5.37 pp** |
| S&P 500 vs Nasdaq Composite | 0.077 | -1.30% | -5.07% | **3.77 pp** |
| EUR/USD vs Indice dollaro DXY | -0.046 | -2.44% | 0.00% | **-2.44 pp** |
| S&P 500 vs Oro (spot) | 0.049 | -1.30% | 0.00% | **-1.30 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.039 | 1.23% | 0.00% | **1.23 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.78 | 2026-12-09 | -0.05 |
| US 10Y Treasury Rate | 4.92 | 2026-12-09 | -0.09 |
| US 30Y Treasury Rate | 5.31 | 2026-12-09 | -0.07 |
| Spread 10Y-2Y USA | 0.15 | 2026-12-10 | 0.01 |
| Bund Germania 10Y | 3.42 | 2026-10-01 | -0.06 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **14.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 20.7300 | 4.07% | 199.71% | -48.79% |
| Petrolio Brent | 101.3600 | 8.45% | 140.13% | -29.82% |
| Petrolio WTI | 84.2100 | -2.67% | 94.87% | -23.77% |
| Gas naturale | 3.0900 | 11.96% | 94.28% | -19.84% |
| Bitcoin | 46 795.2817 | -20.69% | 80.27% | -49.97% |
| Solana | 57.2861 | -17.05% | 74.14% | -53.65% |
| Ethereum | 1 459.9668 | -9.95% | 69.57% | -51.89% |
| S&P 500 | 7 258.0700 | -1.30% | 27.42% | -11.62% |
| US 5Y Treasury Yield | 4.7800 | 3.02% | 24.93% | -9.82% |
| Nasdaq Composite | 23 334.3400 | -5.07% | 23.34% | -15.45% |
| Dow Jones | 49 148.5900 | -5.90% | 21.72% | -11.41% |
| US 10Y Treasury Yield | 4.9200 | 1.23% | 21.53% | -8.85% |
| US 30Y Treasury Yield | 5.3100 | 0.95% | 16.31% | -7.58% |
| USD/JPY | 160.5500 | 1.50% | 14.70% | -6.19% |
| GBP/USD | 1.3006 | -4.40% | 7.94% | -4.70% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

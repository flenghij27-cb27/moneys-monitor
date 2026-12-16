# Moneys Monitor - Report di mercato

Generato: `2026-12-16T01:59:32+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-16T01:59:00+00:00` (622 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.35% | 0.00% | **-0.35 pp** |
| 1w | -1.93% | 0.00% | **-1.93 pp** |
| 1m | -7.38% | 0.00% | **-7.38 pp** |
| 3m | -15.60% | 0.00% | **-15.60 pp** |
| 6m | -10.52% | 4.57% | **-15.10 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 5.85% | | Petrolio WTI | -2.89% |
| 2 | Petrolio Brent | 3.13% | | S&P 500 | -2.44% |
| 3 | Ethereum | 0.77% | | Dow Jones | -1.62% |
| 4 | USD/JPY | 0.49% | | Gas naturale | -1.59% |
| 5 | Indice dollaro Fed (broad) | 0.46% | | Nasdaq Composite | -1.18% |
| 6 | FTSE MIB | 0.00% | | GBP/USD | -0.68% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.49% | | Petrolio WTI | -15.49% |
| 2 | VIX (volatilita) | 5.80% | | Dow Jones | -5.96% |
| 3 | Indice dollaro Fed (broad) | 2.69% | | Petrolio Brent | -5.30% |
| 4 | USD/JPY | 1.96% | | Bitcoin | -4.85% |
| 5 | FTSE MIB | 0.00% | | S&P 500 | -4.56% |
| 6 | Euro Stoxx 50 | 0.00% | | Ethereum | -4.03% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 31.60% | | Bitcoin | -23.52% |
| 2 | Gas naturale | 11.96% | | Solana | -18.47% |
| 3 | Petrolio Brent | 8.45% | | Ethereum | -15.23% |
| 4 | USD/JPY | 1.39% | | S&P 500 | -9.53% |
| 5 | FTSE MIB | 0.00% | | Dow Jones | -8.85% |
| 6 | Euro Stoxx 50 | 0.00% | | Nasdaq Composite | -7.01% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | 0.027 | -9.53% | 31.60% | **-41.13 pp** |
| S&P 500 vs Bitcoin | -0.083 | -9.53% | -23.52% | **13.99 pp** |
| Petrolio WTI vs Petrolio Brent | 0.772 | -2.67% | 8.45% | **-11.12 pp** |
| S&P 500 vs Oro (spot) | 0.018 | -9.53% | 0.00% | **-9.53 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.006 | -4.71% | 0.00% | **-4.71 pp** |
| EUR/USD vs Indice dollaro DXY | -0.028 | -2.55% | 0.00% | **-2.55 pp** |
| S&P 500 vs Nasdaq Composite | 0.658 | -9.53% | -7.01% | **-2.52 pp** |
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
| VIX (volatilita) | 24.6100 | 31.60% | 219.93% | -48.79% |
| Petrolio Brent | 101.3600 | 8.45% | 140.13% | -29.82% |
| Petrolio WTI | 84.2100 | -2.67% | 94.87% | -23.77% |
| Gas naturale | 3.0900 | 11.96% | 94.28% | -19.84% |
| Bitcoin | 44 571.2961 | -23.52% | 78.90% | -49.97% |
| Ethereum | 1 388.0922 | -15.23% | 68.15% | -51.89% |
| Solana | 55.1036 | -18.47% | 65.27% | -54.87% |
| S&P 500 | 6 893.4600 | -9.53% | 29.49% | -11.84% |
| Nasdaq Composite | 23 308.7500 | -7.01% | 22.97% | -15.55% |
| Dow Jones | 47 713.5100 | -8.85% | 21.94% | -12.21% |
| US 5Y Treasury Yield | 4.7000 | -5.05% | 19.70% | -9.82% |
| US 10Y Treasury Yield | 4.8600 | -4.71% | 17.72% | -8.85% |
| USD/JPY | 161.3300 | 1.39% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.2400 | -3.50% | 13.75% | -7.58% |
| GBP/USD | 1.2918 | -5.22% | 7.99% | -5.35% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

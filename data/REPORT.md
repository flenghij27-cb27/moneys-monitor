# Moneys Monitor - Report di mercato

Generato: `2026-12-15T00:49:35+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-15T00:49:05+00:00` (620 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.88% | 0.00% | **-0.88 pp** |
| 1w | -2.10% | 0.00% | **-2.10 pp** |
| 1m | -7.15% | 0.00% | **-7.15 pp** |
| 3m | -15.65% | 0.00% | **-15.65 pp** |
| 6m | -10.15% | 7.11% | **-17.26 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 3.13% | | VIX (volatilita) | -11.36% |
| 2 | Nasdaq Composite | 1.09% | | Ethereum | -5.04% |
| 3 | USD/JPY | 0.49% | | Petrolio WTI | -2.89% |
| 4 | Indice dollaro Fed (broad) | 0.46% | | Solana | -2.64% |
| 5 | S&P 500 | 0.28% | | Bitcoin | -2.45% |
| 6 | FTSE MIB | 0.00% | | Gas naturale | -1.59% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.49% | | Petrolio WTI | -15.49% |
| 2 | VIX (volatilita) | 7.29% | | Solana | -5.33% |
| 3 | Indice dollaro Fed (broad) | 2.69% | | Petrolio Brent | -5.30% |
| 4 | USD/JPY | 1.96% | | Ethereum | -5.03% |
| 5 | FTSE MIB | 0.00% | | S&P 500 | -4.59% |
| 6 | Euro Stoxx 50 | 0.00% | | Dow Jones | -3.81% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 32.93% | | Bitcoin | -22.93% |
| 2 | Gas naturale | 11.96% | | Solana | -19.21% |
| 3 | Petrolio Brent | 8.45% | | Ethereum | -16.72% |
| 4 | USD/JPY | 1.39% | | Dow Jones | -7.26% |
| 5 | FTSE MIB | 0.00% | | Nasdaq Composite | -6.59% |
| 6 | Euro Stoxx 50 | 0.00% | | S&P 500 | -6.05% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | 0.037 | -6.05% | 32.93% | **-38.98 pp** |
| S&P 500 vs Bitcoin | -0.085 | -6.05% | -22.93% | **16.88 pp** |
| Petrolio WTI vs Petrolio Brent | 0.772 | -2.67% | 8.45% | **-11.12 pp** |
| S&P 500 vs Oro (spot) | 0.016 | -6.05% | 0.00% | **-6.05 pp** |
| EUR/USD vs Indice dollaro DXY | -0.027 | -2.70% | 0.00% | **-2.70 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.005 | -2.01% | 0.00% | **-2.01 pp** |
| S&P 500 vs Nasdaq Composite | 0.657 | -6.05% | -6.59% | **0.54 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.74 | 2026-12-11 | -0.04 |
| US 10Y Treasury Rate | 4.88 | 2026-12-11 | -0.05 |
| US 30Y Treasury Rate | 5.26 | 2026-12-11 | -0.04 |
| Spread 10Y-2Y USA | 0.14 | 2026-12-14 | 0.00 |
| Bund Germania 10Y | 3.42 | 2026-10-01 | -0.06 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **14.0 bp**, 30Y-10Y **38.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 23.2500 | 32.93% | 219.53% | -48.79% |
| Petrolio Brent | 101.3600 | 8.45% | 140.13% | -29.82% |
| Petrolio WTI | 84.2100 | -2.67% | 94.87% | -23.77% |
| Gas naturale | 3.0900 | 11.96% | 94.28% | -19.84% |
| Bitcoin | 45 680.9360 | -22.93% | 80.15% | -49.97% |
| Ethereum | 1 387.8294 | -16.72% | 68.55% | -51.89% |
| Solana | 55.6828 | -19.21% | 67.89% | -54.40% |
| S&P 500 | 7 066.1700 | -6.05% | 28.55% | -11.62% |
| Nasdaq Composite | 23 587.9600 | -6.59% | 23.87% | -15.45% |
| Dow Jones | 48 499.5500 | -7.26% | 21.80% | -11.41% |
| US 5Y Treasury Yield | 4.7300 | -1.66% | 19.90% | -9.82% |
| US 10Y Treasury Yield | 4.8800 | -2.01% | 18.26% | -8.85% |
| USD/JPY | 161.3300 | 1.39% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.2600 | -1.68% | 14.13% | -7.58% |
| GBP/USD | 1.2918 | -5.22% | 7.99% | -5.35% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

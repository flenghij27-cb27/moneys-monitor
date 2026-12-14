# Moneys Monitor - Report di mercato

Generato: `2026-12-14T09:37:51+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-14T09:37:18+00:00` (619 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.35% | 0.00% | **-0.35 pp** |
| 1w | -2.29% | 0.00% | **-2.29 pp** |
| 1m | -7.62% | 0.00% | **-7.62 pp** |
| 3m | -14.95% | 0.00% | **-14.95 pp** |
| 6m | -9.29% | 7.11% | **-16.41 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 26.53% | | Petrolio WTI | -2.89% |
| 2 | Petrolio Brent | 3.13% | | Bitcoin | -2.38% |
| 3 | Nasdaq Composite | 1.09% | | Gas naturale | -1.59% |
| 4 | USD/JPY | 0.80% | | Solana | -1.38% |
| 5 | Indice dollaro Fed (broad) | 0.48% | | Ethereum | -1.15% |
| 6 | S&P 500 | 0.28% | | EUR/USD | -0.32% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 42.09% | | Petrolio WTI | -15.49% |
| 2 | Gas naturale | 17.49% | | Solana | -7.28% |
| 3 | Indice dollaro Fed (broad) | 2.40% | | Bitcoin | -6.29% |
| 4 | USD/JPY | 1.96% | | Petrolio Brent | -5.30% |
| 5 | EUR/USD | 0.18% | | S&P 500 | -4.59% |
| 6 | FTSE MIB | 0.00% | | Dow Jones | -3.48% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 34.79% | | Bitcoin | -24.12% |
| 2 | Gas naturale | 11.96% | | Solana | -22.70% |
| 3 | Petrolio Brent | 8.45% | | Ethereum | -16.79% |
| 4 | US 5Y Treasury Yield | 2.36% | | Dow Jones | -6.65% |
| 5 | USD/JPY | 1.50% | | Nasdaq Composite | -6.59% |
| 6 | US 10Y Treasury Yield | 1.02% | | S&P 500 | -6.05% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.238 | -6.05% | 34.79% | **-40.84 pp** |
| S&P 500 vs Bitcoin | -0.042 | -6.05% | -24.12% | **18.07 pp** |
| Petrolio WTI vs Petrolio Brent | 0.772 | -2.67% | 8.45% | **-11.12 pp** |
| S&P 500 vs Oro (spot) | 0.016 | -6.05% | 0.00% | **-6.05 pp** |
| EUR/USD vs Indice dollaro DXY | -0.026 | -2.36% | 0.00% | **-2.36 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.004 | 1.02% | 0.00% | **1.02 pp** |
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
| US 2Y Treasury Rate | 4.78 | 2026-12-10 | 0.00 |
| US 10Y Treasury Rate | 4.93 | 2026-12-10 | 0.01 |
| US 30Y Treasury Rate | 5.30 | 2026-12-10 | -0.01 |
| Spread 10Y-2Y USA | 0.14 | 2026-12-11 | -0.01 |
| Bund Germania 10Y | 3.42 | 2026-10-01 | -0.06 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **15.0 bp**, 30Y-10Y **37.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 26.2300 | 34.79% | 214.32% | -48.79% |
| Petrolio Brent | 101.3600 | 8.45% | 140.13% | -29.82% |
| Petrolio WTI | 84.2100 | -2.67% | 94.87% | -23.77% |
| Gas naturale | 3.0900 | 11.96% | 94.28% | -19.84% |
| Bitcoin | 46 827.5505 | -24.12% | 80.02% | -49.97% |
| Solana | 57.1914 | -22.70% | 67.70% | -53.65% |
| Ethereum | 1 461.5612 | -16.79% | 66.77% | -51.89% |
| S&P 500 | 7 066.1700 | -6.05% | 28.55% | -11.62% |
| Nasdaq Composite | 23 587.9600 | -6.59% | 23.87% | -15.45% |
| US 5Y Treasury Yield | 4.7800 | 2.36% | 22.50% | -9.82% |
| Dow Jones | 48 993.8800 | -6.65% | 21.72% | -11.41% |
| US 10Y Treasury Yield | 4.9300 | 1.02% | 20.21% | -8.85% |
| US 30Y Treasury Yield | 5.3000 | 0.76% | 15.09% | -7.58% |
| USD/JPY | 160.5500 | 1.50% | 14.70% | -6.19% |
| GBP/USD | 1.3006 | -4.40% | 7.94% | -4.70% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

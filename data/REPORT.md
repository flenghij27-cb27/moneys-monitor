# Moneys Monitor - Report di mercato

Generato: `2026-12-10T09:53:01+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-10T09:52:23+00:00` (611 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.89% | 0.00% | **-0.89 pp** |
| 1w | 2.18% | 0.00% | **2.18 pp** |
| 1m | -6.48% | 0.00% | **-6.48 pp** |
| 3m | -14.27% | 0.00% | **-14.27 pp** |
| 6m | -7.36% | 13.90% | **-21.26 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 3.13% | | VIX (volatilita) | -6.15% |
| 2 | USD/JPY | 0.80% | | Bitcoin | -4.18% |
| 3 | S&P 500 | 0.48% | | Solana | -3.12% |
| 4 | Indice dollaro Fed (broad) | 0.48% | | Petrolio WTI | -2.89% |
| 5 | EUR/USD | 0.31% | | Ethereum | -2.26% |
| 6 | US 5Y Treasury Yield | 0.21% | | Gas naturale | -1.59% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.49% | | Petrolio WTI | -15.49% |
| 2 | VIX (volatilita) | 13.34% | | Petrolio Brent | -5.30% |
| 3 | Bitcoin | 10.35% | | GBP/USD | -2.93% |
| 4 | Ethereum | 9.62% | | Nasdaq Composite | -2.53% |
| 5 | Solana | 5.59% | | S&P 500 | -1.19% |
| 6 | Indice dollaro Fed (broad) | 2.40% | | Dow Jones | -1.02% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 11.96% | | Bitcoin | -22.96% |
| 2 | Petrolio Brent | 8.45% | | Solana | -18.22% |
| 3 | US 5Y Treasury Yield | 5.66% | | Ethereum | -16.96% |
| 4 | US 10Y Treasury Yield | 3.51% | | VIX (volatilita) | -14.86% |
| 5 | US 30Y Treasury Yield | 2.48% | | S&P 500 | -5.61% |
| 6 | USD/JPY | 1.50% | | GBP/USD | -4.40% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | 0.076 | -5.61% | -22.96% | **17.35 pp** |
| Petrolio WTI vs Petrolio Brent | 0.772 | -2.67% | 8.45% | **-11.12 pp** |
| S&P 500 vs VIX (volatilita) | 0.100 | -5.61% | -14.86% | **9.25 pp** |
| S&P 500 vs Oro (spot) | 0.049 | -5.61% | 0.00% | **-5.61 pp** |
| S&P 500 vs Nasdaq Composite | 0.079 | -5.61% | -1.03% | **-4.58 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.037 | 3.51% | 0.00% | **3.51 pp** |
| EUR/USD vs Indice dollaro DXY | -0.046 | -2.98% | 0.00% | **-2.98 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.48 | 2026-10-01 | 1.18 |
| CPI Core USA (indice) | 339.90 | 2026-10-01 | 1.00 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.83 | 2026-12-08 | 0.04 |
| US 10Y Treasury Rate | 5.01 | 2026-12-08 | 0.00 |
| US 30Y Treasury Rate | 5.38 | 2026-12-08 | 0.01 |
| Spread 10Y-2Y USA | 0.14 | 2026-12-09 | -0.04 |
| Bund Germania 10Y | 3.42 | 2026-10-01 | -0.06 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **18.0 bp**, 30Y-10Y **37.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 21.8300 | -14.86% | 198.84% | -48.79% |
| Petrolio Brent | 101.3600 | 8.45% | 140.13% | -29.82% |
| Petrolio WTI | 84.2100 | -2.67% | 94.87% | -23.77% |
| Gas naturale | 3.0900 | 11.96% | 94.28% | -19.84% |
| Bitcoin | 47 881.2514 | -22.96% | 80.56% | -49.97% |
| Solana | 59.7536 | -18.22% | 73.72% | -53.65% |
| Ethereum | 1 461.2700 | -16.96% | 71.42% | -51.89% |
| S&P 500 | 7 257.0800 | -5.61% | 29.23% | -11.62% |
| US 5Y Treasury Yield | 4.8500 | 5.66% | 24.28% | -9.82% |
| Nasdaq Composite | 24 063.3800 | -1.03% | 23.65% | -14.54% |
| US 10Y Treasury Yield | 5.0100 | 3.51% | 20.42% | -8.85% |
| Dow Jones | 50 735.1700 | -3.16% | 19.16% | -11.41% |
| US 30Y Treasury Yield | 5.3800 | 2.48% | 15.51% | -7.58% |
| USD/JPY | 160.5500 | 1.50% | 14.70% | -6.19% |
| GBP/USD | 1.3006 | -4.40% | 7.94% | -4.70% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

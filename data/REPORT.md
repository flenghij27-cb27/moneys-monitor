# Moneys Monitor - Report di mercato

Generato: `2026-12-10T22:05:01+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-10T22:04:28+00:00` (612 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -1.19% | 0.00% | **-1.19 pp** |
| 1w | 1.82% | 0.00% | **1.82 pp** |
| 1m | -6.26% | 0.00% | **-6.26 pp** |
| 3m | -14.52% | 0.00% | **-14.52 pp** |
| 6m | -7.67% | 13.90% | **-21.58 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 3.13% | | Bitcoin | -5.21% |
| 2 | USD/JPY | 0.80% | | VIX (volatilita) | -5.04% |
| 3 | Indice dollaro Fed (broad) | 0.48% | | Solana | -4.64% |
| 4 | Nasdaq Composite | 0.16% | | Petrolio WTI | -2.89% |
| 5 | S&P 500 | 0.01% | | Ethereum | -2.26% |
| 6 | FTSE MIB | 0.00% | | US 10Y Treasury Yield | -1.80% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.49% | | Petrolio WTI | -15.49% |
| 2 | VIX (volatilita) | 12.79% | | Petrolio Brent | -5.30% |
| 3 | Ethereum | 9.62% | | US 10Y Treasury Yield | -2.96% |
| 4 | Bitcoin | 9.17% | | GBP/USD | -2.93% |
| 5 | Solana | 3.94% | | US 5Y Treasury Yield | -2.65% |
| 6 | Indice dollaro Fed (broad) | 2.40% | | Nasdaq Composite | -2.53% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 11.96% | | Bitcoin | -23.79% |
| 2 | Petrolio Brent | 8.45% | | Solana | -19.50% |
| 3 | VIX (volatilita) | 4.07% | | Ethereum | -16.95% |
| 4 | US 5Y Treasury Yield | 3.02% | | GBP/USD | -4.40% |
| 5 | USD/JPY | 1.50% | | Dow Jones | -3.16% |
| 6 | US 10Y Treasury Yield | 1.23% | | Petrolio WTI | -2.67% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | -0.183 | -1.30% | -23.79% | **22.49 pp** |
| Petrolio WTI vs Petrolio Brent | 0.772 | -2.67% | 8.45% | **-11.12 pp** |
| S&P 500 vs VIX (volatilita) | 0.100 | -1.30% | 4.07% | **-5.37 pp** |
| EUR/USD vs Indice dollaro DXY | 0.081 | -2.44% | 0.00% | **-2.44 pp** |
| S&P 500 vs Oro (spot) | 0.074 | -1.30% | 0.00% | **-1.30 pp** |
| US 10Y Treasury Yield vs Oro (spot) | -0.034 | 1.23% | 0.00% | **1.23 pp** |
| S&P 500 vs Nasdaq Composite | 0.639 | -1.30% | -1.03% | **-0.27 pp** |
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
| Bitcoin | 47 367.9007 | -23.79% | 81.19% | -49.97% |
| Solana | 58.8186 | -19.50% | 74.59% | -53.65% |
| Ethereum | 1 461.3138 | -16.95% | 71.41% | -51.89% |
| S&P 500 | 7 258.0700 | -1.30% | 27.42% | -11.62% |
| US 5Y Treasury Yield | 4.7800 | 3.02% | 24.93% | -9.82% |
| Nasdaq Composite | 24 063.3800 | -1.03% | 23.65% | -14.54% |
| US 10Y Treasury Yield | 4.9200 | 1.23% | 21.53% | -8.85% |
| Dow Jones | 50 735.1700 | -3.16% | 19.16% | -11.41% |
| US 30Y Treasury Yield | 5.3100 | 0.95% | 16.31% | -7.58% |
| USD/JPY | 160.5500 | 1.50% | 14.70% | -6.19% |
| GBP/USD | 1.3006 | -4.40% | 7.94% | -4.70% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

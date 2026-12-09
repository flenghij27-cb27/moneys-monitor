# Moneys Monitor - Report di mercato

Generato: `2026-12-09T20:07:31+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-09T20:06:55+00:00` (610 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 1.66% | 0.00% | **1.66 pp** |
| 1w | -0.14% | 0.00% | **-0.14 pp** |
| 1m | -6.11% | 0.00% | **-6.11 pp** |
| 3m | -14.26% | 0.00% | **-14.26 pp** |
| 6m | -5.75% | 15.52% | **-21.26 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Bitcoin | 6.74% | | VIX (volatilita) | -6.15% |
| 2 | Ethereum | 5.16% | | Petrolio WTI | -2.89% |
| 3 | Solana | 3.37% | | Gas naturale | -1.59% |
| 4 | Petrolio Brent | 3.13% | | US 5Y Treasury Yield | -0.21% |
| 5 | Nasdaq Composite | 0.84% | | GBP/USD | -0.13% |
| 6 | USD/JPY | 0.80% | | FTSE MIB | 0.00% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.49% | | Petrolio WTI | -15.49% |
| 2 | VIX (volatilita) | 13.34% | | Petrolio Brent | -5.30% |
| 3 | Bitcoin | 3.91% | | Nasdaq Composite | -3.12% |
| 4 | Indice dollaro Fed (broad) | 2.40% | | GBP/USD | -2.93% |
| 5 | USD/JPY | 1.96% | | Ethereum | -1.98% |
| 6 | US 5Y Treasury Yield | 1.68% | | S&P 500 | -1.19% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 11.96% | | Bitcoin | -19.49% |
| 2 | Petrolio Brent | 8.45% | | VIX (volatilita) | -14.86% |
| 3 | US 5Y Treasury Yield | 3.20% | | Solana | -14.76% |
| 4 | US 10Y Treasury Yield | 2.24% | | Ethereum | -14.61% |
| 5 | US 30Y Treasury Yield | 1.70% | | Nasdaq Composite | -6.65% |
| 6 | USD/JPY | 1.50% | | S&P 500 | -5.61% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | -0.186 | -5.61% | -19.49% | **13.88 pp** |
| Petrolio WTI vs Petrolio Brent | 0.772 | -2.67% | 8.45% | **-11.12 pp** |
| S&P 500 vs VIX (volatilita) | 0.100 | -5.61% | -14.86% | **9.25 pp** |
| S&P 500 vs Oro (spot) | 0.074 | -5.61% | 0.00% | **-5.61 pp** |
| EUR/USD vs Indice dollaro DXY | 0.082 | -2.98% | 0.00% | **-2.98 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.037 | 2.24% | 0.00% | **2.24 pp** |
| S&P 500 vs Nasdaq Composite | 0.639 | -5.61% | -6.65% | **1.04 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.48 | 2026-10-01 | 1.18 |
| CPI Core USA (indice) | 339.90 | 2026-10-01 | 1.00 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.79 | 2026-12-07 | 0.00 |
| US 10Y Treasury Rate | 5.01 | 2026-12-07 | 0.00 |
| US 30Y Treasury Rate | 5.37 | 2026-12-07 | 0.00 |
| Spread 10Y-2Y USA | 0.18 | 2026-12-08 | -0.04 |
| Bund Germania 10Y | 3.42 | 2026-10-01 | -0.06 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **22.0 bp**, 30Y-10Y **36.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 21.8300 | -14.86% | 198.84% | -48.79% |
| Petrolio Brent | 101.3600 | 8.45% | 140.13% | -29.82% |
| Petrolio WTI | 84.2100 | -2.67% | 94.87% | -23.77% |
| Gas naturale | 3.0900 | 11.96% | 94.28% | -19.84% |
| Bitcoin | 49 968.8495 | -19.49% | 81.10% | -49.97% |
| Ethereum | 1 495.0537 | -14.61% | 75.96% | -51.89% |
| Solana | 61.6802 | -14.76% | 75.24% | -53.65% |
| S&P 500 | 7 257.0800 | -5.61% | 29.23% | -11.62% |
| US 5Y Treasury Yield | 4.8400 | 3.20% | 24.46% | -9.82% |
| Nasdaq Composite | 24 026.1000 | -6.65% | 24.01% | -14.54% |
| US 10Y Treasury Yield | 5.0100 | 2.24% | 20.43% | -8.85% |
| Dow Jones | 50 738.8000 | -1.07% | 19.16% | -11.41% |
| US 30Y Treasury Yield | 5.3700 | 1.70% | 15.51% | -7.58% |
| USD/JPY | 160.5500 | 1.50% | 14.70% | -6.19% |
| GBP/USD | 1.3006 | -4.40% | 7.94% | -4.70% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

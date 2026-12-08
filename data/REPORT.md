# Moneys Monitor - Report di mercato

Generato: `2026-12-08T17:47:55+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-08T17:47:20+00:00` (608 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -1.07% | 0.00% | **-1.07 pp** |
| 1w | -3.87% | 0.00% | **-3.87 pp** |
| 1m | -8.10% | 0.00% | **-8.10 pp** |
| 3m | -15.74% | 0.00% | **-15.74 pp** |
| 6m | -6.56% | 16.23% | **-22.78 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 7.34% | | Gas naturale | -4.85% |
| 2 | Petrolio Brent | 7.06% | | Ethereum | -3.14% |
| 3 | Petrolio WTI | 5.45% | | S&P 500 | -2.48% |
| 4 | Indice dollaro Fed (broad) | 0.48% | | Bitcoin | -2.31% |
| 5 | USD/JPY | 0.33% | | Nasdaq Composite | -1.49% |
| 6 | FTSE MIB | 0.00% | | US 5Y Treasury Yield | -1.42% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.77% | | Petrolio Brent | -20.16% |
| 2 | VIX (volatilita) | 5.92% | | Petrolio WTI | -16.11% |
| 3 | Indice dollaro Fed (broad) | 2.40% | | Solana | -12.48% |
| 4 | US 5Y Treasury Yield | 2.32% | | Ethereum | -11.97% |
| 5 | USD/JPY | 1.54% | | Bitcoin | -10.54% |
| 6 | US 10Y Treasury Yield | 1.42% | | Nasdaq Composite | -2.67% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 13.15% | | Bitcoin | -27.93% |
| 2 | Petrolio Brent | 7.54% | | Ethereum | -22.04% |
| 3 | Petrolio WTI | 3.04% | | Solana | -20.39% |
| 4 | US 5Y Treasury Yield | 2.32% | | VIX (volatilita) | -17.46% |
| 5 | US 10Y Treasury Yield | 1.21% | | Nasdaq Composite | -6.09% |
| 6 | US 30Y Treasury Yield | 0.94% | | S&P 500 | -4.58% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | -0.200 | -4.58% | -27.93% | **23.35 pp** |
| S&P 500 vs VIX (volatilita) | 0.103 | -4.58% | -17.46% | **12.88 pp** |
| S&P 500 vs Oro (spot) | 0.075 | -4.58% | 0.00% | **-4.58 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | 3.04% | 7.54% | **-4.50 pp** |
| EUR/USD vs Indice dollaro DXY | 0.081 | -3.10% | 0.00% | **-3.10 pp** |
| S&P 500 vs Nasdaq Composite | 0.639 | -4.58% | -6.09% | **1.51 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.037 | 1.21% | 0.00% | **1.21 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.48 | 2026-10-01 | 1.18 |
| CPI Core USA (indice) | 339.90 | 2026-10-01 | 1.00 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.79 | 2026-12-04 | -0.07 |
| US 10Y Treasury Rate | 5.01 | 2026-12-04 | -0.07 |
| US 30Y Treasury Rate | 5.37 | 2026-12-04 | -0.05 |
| Spread 10Y-2Y USA | 0.22 | 2026-12-07 | 0.00 |
| Bund Germania 10Y | 3.42 | 2026-10-01 | -0.06 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.77 | 2026-10-01 | 0.47 |

Curva USA: 10Y-2Y **22.0 bp**, 30Y-10Y **36.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 23.2600 | -17.46% | 214.43% | -48.79% |
| Petrolio Brent | 98.2800 | 7.54% | 139.84% | -29.82% |
| Petrolio WTI | 86.7200 | 3.04% | 94.24% | -23.77% |
| Gas naturale | 3.1400 | 13.15% | 93.90% | -19.84% |
| Bitcoin | 46 814.4275 | -27.93% | 76.02% | -49.97% |
| Solana | 59.6701 | -20.39% | 73.98% | -53.65% |
| Ethereum | 1 421.6452 | -22.04% | 72.93% | -51.89% |
| S&P 500 | 7 222.5400 | -4.58% | 32.88% | -11.62% |
| Nasdaq Composite | 23 826.0400 | -6.09% | 30.61% | -14.54% |
| US 5Y Treasury Yield | 4.8500 | 2.32% | 25.88% | -9.82% |
| US 10Y Treasury Yield | 5.0100 | 1.21% | 21.02% | -8.85% |
| Dow Jones | 50 420.6100 | -2.14% | 20.69% | -11.41% |
| US 30Y Treasury Yield | 5.3700 | 0.94% | 15.69% | -7.58% |
| USD/JPY | 159.2800 | -0.23% | 14.58% | -6.19% |
| GBP/USD | 1.3023 | -3.75% | 8.08% | -4.58% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

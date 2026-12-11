# Moneys Monitor - Report di mercato

Generato: `2026-12-11T22:58:45+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-11T22:58:14+00:00` (614 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -1.08% | 0.00% | **-1.08 pp** |
| 1w | -1.31% | 0.00% | **-1.31 pp** |
| 1m | -6.03% | 0.00% | **-6.03 pp** |
| 3m | -15.28% | 0.00% | **-15.28 pp** |
| 6m | -9.47% | 9.38% | **-18.86 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 26.53% | | Dow Jones | -3.13% |
| 2 | Petrolio Brent | 3.13% | | Nasdaq Composite | -3.03% |
| 3 | USD/JPY | 0.80% | | S&P 500 | -2.91% |
| 4 | Indice dollaro Fed (broad) | 0.48% | | Petrolio WTI | -2.89% |
| 5 | US 10Y Treasury Yield | 0.20% | | Solana | -2.76% |
| 6 | FTSE MIB | 0.00% | | Gas naturale | -1.59% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 42.09% | | Petrolio WTI | -15.49% |
| 2 | Gas naturale | 17.49% | | Solana | -6.35% |
| 3 | Bitcoin | 2.45% | | Nasdaq Composite | -5.81% |
| 4 | Indice dollaro Fed (broad) | 2.40% | | Petrolio Brent | -5.30% |
| 5 | USD/JPY | 1.96% | | S&P 500 | -4.79% |
| 6 | Ethereum | 1.39% | | Dow Jones | -3.93% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 34.79% | | Bitcoin | -20.61% |
| 2 | Gas naturale | 11.96% | | Solana | -17.18% |
| 3 | Petrolio Brent | 8.45% | | Ethereum | -10.78% |
| 4 | US 5Y Treasury Yield | 2.36% | | S&P 500 | -6.67% |
| 5 | USD/JPY | 1.50% | | Dow Jones | -5.90% |
| 6 | US 10Y Treasury Yield | 1.02% | | Nasdaq Composite | -5.07% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | 0.040 | -6.67% | 34.79% | **-41.46 pp** |
| S&P 500 vs Bitcoin | -0.171 | -6.67% | -20.61% | **13.94 pp** |
| Petrolio WTI vs Petrolio Brent | 0.772 | -2.67% | 8.45% | **-11.12 pp** |
| S&P 500 vs Oro (spot) | 0.076 | -6.67% | 0.00% | **-6.67 pp** |
| EUR/USD vs Indice dollaro DXY | 0.080 | -2.36% | 0.00% | **-2.36 pp** |
| S&P 500 vs Nasdaq Composite | 0.658 | -6.67% | -5.07% | **-1.60 pp** |
| US 10Y Treasury Yield vs Oro (spot) | -0.034 | 1.02% | 0.00% | **1.02 pp** |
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
| Bitcoin | 46 843.1691 | -20.61% | 80.27% | -49.97% |
| Solana | 57.1977 | -17.18% | 74.18% | -53.65% |
| Ethereum | 1 446.4494 | -10.78% | 69.56% | -51.89% |
| S&P 500 | 7 046.5700 | -6.67% | 29.09% | -11.62% |
| Nasdaq Composite | 23 334.3400 | -5.07% | 23.34% | -15.45% |
| US 5Y Treasury Yield | 4.7800 | 2.36% | 22.50% | -9.82% |
| Dow Jones | 49 148.5900 | -5.90% | 21.72% | -11.41% |
| US 10Y Treasury Yield | 4.9300 | 1.02% | 20.21% | -8.85% |
| US 30Y Treasury Yield | 5.3000 | 0.76% | 15.09% | -7.58% |
| USD/JPY | 160.5500 | 1.50% | 14.70% | -6.19% |
| GBP/USD | 1.3006 | -4.40% | 7.94% | -4.70% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

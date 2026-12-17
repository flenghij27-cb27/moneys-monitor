# Moneys Monitor - Report di mercato

Generato: `2026-12-17T20:21:22+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-17T20:20:48+00:00` (627 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 3.21% | 0.00% | **3.21 pp** |
| 1w | -0.87% | 0.00% | **-0.87 pp** |
| 1m | -6.92% | 0.00% | **-6.92 pp** |
| 3m | -14.70% | 0.00% | **-14.70 pp** |
| 6m | -9.21% | 5.61% | **-14.82 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 13.71% | | Petrolio Brent | -17.79% |
| 2 | Solana | 8.08% | | Petrolio WTI | -7.70% |
| 3 | Bitcoin | 7.69% | | VIX (volatilita) | -6.42% |
| 4 | Gas naturale | 6.47% | | US 5Y Treasury Yield | -0.85% |
| 5 | Nasdaq Composite | 1.48% | | GBP/USD | -0.68% |
| 6 | S&P 500 | 1.17% | | US 10Y Treasury Yield | -0.41% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 14.66% | | Petrolio WTI | -13.27% |
| 2 | Gas naturale | 9.67% | | Petrolio Brent | -9.56% |
| 3 | Indice dollaro Fed (broad) | 2.69% | | Dow Jones | -5.56% |
| 4 | USD/JPY | 1.96% | | Bitcoin | -4.26% |
| 5 | Ethereum | 1.53% | | US 5Y Treasury Yield | -3.92% |
| 6 | Solana | 0.49% | | S&P 500 | -3.90% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.96% | | Bitcoin | -23.94% |
| 2 | VIX (volatilita) | 3.75% | | Solana | -18.02% |
| 3 | USD/JPY | 1.39% | | Ethereum | -11.54% |
| 4 | FTSE MIB | 0.00% | | Petrolio Brent | -11.29% |
| 5 | Euro Stoxx 50 | 0.00% | | Petrolio WTI | -10.33% |
| 6 | Nikkei 225 | 0.00% | | S&P 500 | -8.14% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | -0.030 | -8.14% | -23.94% | **15.80 pp** |
| S&P 500 vs VIX (volatilita) | 0.035 | -8.14% | 3.75% | **-11.89 pp** |
| S&P 500 vs Oro (spot) | 0.017 | -8.14% | 0.00% | **-8.14 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.007 | -6.02% | 0.00% | **-6.02 pp** |
| EUR/USD vs Indice dollaro DXY | -0.079 | -2.34% | 0.00% | **-2.34 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | -10.33% | -11.29% | **0.96 pp** |
| S&P 500 vs Nasdaq Composite | 0.072 | -8.14% | -7.56% | **-0.58 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.67 | 2026-12-15 | -0.05 |
| US 10Y Treasury Rate | 4.84 | 2026-12-15 | -0.02 |
| US 30Y Treasury Rate | 5.24 | 2026-12-15 | 0.00 |
| Spread 10Y-2Y USA | 0.19 | 2026-12-16 | 0.02 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **17.0 bp**, 30Y-10Y **40.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 23.7700 | 3.75% | 209.53% | -48.79% |
| Petrolio Brent | 83.3300 | -11.29% | 154.82% | -36.29% |
| Petrolio WTI | 77.7300 | -10.33% | 98.71% | -27.95% |
| Gas naturale | 3.2900 | 17.96% | 96.50% | -19.84% |
| Ethereum | 1 489.6058 | -11.54% | 87.11% | -52.72% |
| Bitcoin | 45 927.4439 | -23.94% | 86.29% | -50.82% |
| Solana | 57.9318 | -18.02% | 72.60% | -56.10% |
| S&P 500 | 6 974.0800 | -8.14% | 30.06% | -11.84% |
| Nasdaq Composite | 23 448.5000 | -7.56% | 23.94% | -16.28% |
| Dow Jones | 47 916.4200 | -7.15% | 21.59% | -12.21% |
| US 5Y Treasury Yield | 4.6600 | -6.43% | 19.63% | -9.82% |
| US 10Y Treasury Yield | 4.8400 | -6.02% | 17.69% | -8.85% |
| USD/JPY | 161.3300 | 1.39% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.2400 | -4.20% | 13.77% | -7.58% |
| GBP/USD | 1.2918 | -5.22% | 7.99% | -5.35% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

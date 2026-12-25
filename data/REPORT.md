# Moneys Monitor - Report di mercato

Generato: `2026-12-25T01:33:29+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-25T01:32:58+00:00` (649 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 0.62% | 0.00% | **0.62 pp** |
| 1w | 2.16% | 0.00% | **2.16 pp** |
| 1m | 1.29% | 0.00% | **1.29 pp** |
| 3m | -12.31% | 0.00% | **-12.31 pp** |
| 6m | -8.20% | 2.72% | **-10.92 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 11.66% | | Gas naturale | -17.93% |
| 2 | Petrolio WTI | 11.46% | | VIX (volatilita) | -9.63% |
| 3 | Bitcoin | 1.58% | | GBP/USD | -1.01% |
| 4 | Solana | 1.57% | | FTSE MIB | 0.00% |
| 5 | Nasdaq Composite | 1.14% | | Euro Stoxx 50 | 0.00% |
| 6 | Ethereum | 1.10% | | Nikkei 225 | 0.00% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Nasdaq Composite | 6.74% | | VIX (volatilita) | -34.03% |
| 2 | S&P 500 | 5.80% | | Gas naturale | -12.90% |
| 3 | Bitcoin | 5.65% | | Petrolio WTI | -3.23% |
| 4 | US 5Y Treasury Yield | 4.29% | | GBP/USD | -3.22% |
| 5 | US 10Y Treasury Yield | 3.72% | | EUR/USD | -0.15% |
| 6 | US 30Y Treasury Yield | 3.24% | | FTSE MIB | 0.00% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Nasdaq Composite | 4.81% | | VIX (volatilita) | -41.10% |
| 2 | US 5Y Treasury Yield | 3.18% | | GBP/USD | -6.28% |
| 3 | S&P 500 | 2.82% | | Gas naturale | -3.95% |
| 4 | Bitcoin | 2.57% | | EUR/USD | -2.19% |
| 5 | Ethereum | 2.43% | | Petrolio Brent | -1.42% |
| 6 | US 10Y Treasury Yield | 2.03% | | Petrolio WTI | -0.48% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.021 | 2.82% | -41.10% | **43.92 pp** |
| S&P 500 vs Oro (spot) | 0.023 | 2.82% | 0.00% | **2.82 pp** |
| EUR/USD vs Indice dollaro DXY | 0.002 | -2.19% | 0.00% | **-2.19 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.002 | 2.03% | 0.00% | **2.03 pp** |
| S&P 500 vs Nasdaq Composite | 0.159 | 2.82% | 4.81% | **-1.99 pp** |
| Petrolio WTI vs Petrolio Brent | 0.795 | -0.48% | -1.42% | **0.94 pp** |
| S&P 500 vs Bitcoin | 0.122 | 2.82% | 2.57% | **0.25 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.85 | 2026-12-22 | -0.01 |
| US 10Y Treasury Rate | 5.02 | 2026-12-22 | 0.00 |
| US 30Y Treasury Rate | 5.41 | 2026-12-22 | 0.00 |
| Spread 10Y-2Y USA | 0.19 | 2026-12-24 | 0.02 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **17.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 15.6800 | -41.10% | 168.24% | -56.31% |
| Petrolio Brent | 93.0500 | -1.42% | 160.42% | -36.29% |
| Gas naturale | 2.7000 | -3.95% | 117.57% | -19.84% |
| Petrolio WTI | 86.6400 | -0.48% | 107.31% | -27.95% |
| Ethereum | 1 562.2710 | 2.43% | 71.16% | -52.72% |
| Bitcoin | 49 322.9581 | 2.57% | 62.55% | -50.82% |
| Solana | 61.2168 | 0.25% | 57.29% | -56.10% |
| S&P 500 | 7 378.4400 | 2.82% | 28.17% | -11.84% |
| Nasdaq Composite | 25 028.9600 | 4.81% | 27.04% | -16.28% |
| US 5Y Treasury Yield | 4.8600 | 3.18% | 18.59% | -9.82% |
| Dow Jones | 50 539.1500 | 1.04% | 18.12% | -12.21% |
| US 10Y Treasury Yield | 5.0200 | 2.03% | 17.82% | -8.85% |
| USD/JPY | 161.6700 | 1.74% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.4100 | 1.88% | 14.21% | -7.58% |
| GBP/USD | 1.2787 | -6.28% | 8.32% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

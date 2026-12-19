# Moneys Monitor - Report di mercato

Generato: `2026-12-19T00:49:02+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-19T00:48:32+00:00` (631 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | 1.42% | 0.00% | **1.42 pp** |
| 1w | 1.12% | 0.00% | **1.12 pp** |
| 1m | -5.20% | 0.00% | **-5.20 pp** |
| 3m | -13.43% | 0.00% | **-13.43 pp** |
| 6m | -8.29% | 6.10% | **-14.39 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.47% | | Petrolio Brent | -17.79% |
| 2 | Nasdaq Composite | 4.14% | | VIX (volatilita) | -14.26% |
| 3 | S&P 500 | 3.19% | | Petrolio WTI | -7.70% |
| 4 | Ethereum | 2.92% | | GBP/USD | -0.68% |
| 5 | Solana | 2.78% | | EUR/USD | -0.07% |
| 6 | US 5Y Treasury Yield | 1.90% | | FTSE MIB | 0.00% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 9.67% | | VIX (volatilita) | -22.30% |
| 2 | Ethereum | 5.47% | | Petrolio WTI | -13.27% |
| 3 | Nasdaq Composite | 4.65% | | Petrolio Brent | -9.56% |
| 4 | Solana | 3.36% | | GBP/USD | -3.39% |
| 5 | Indice dollaro Fed (broad) | 2.69% | | Bitcoin | -1.47% |
| 6 | USD/JPY | 1.96% | | EUR/USD | -1.07% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.96% | | Bitcoin | -22.18% |
| 2 | USD/JPY | 1.39% | | VIX (volatilita) | -19.95% |
| 3 | FTSE MIB | 0.00% | | Solana | -16.00% |
| 4 | Euro Stoxx 50 | 0.00% | | Petrolio Brent | -11.29% |
| 5 | Nikkei 225 | 0.00% | | Petrolio WTI | -10.33% |
| 6 | Oro (spot) | 0.00% | | Ethereum | -6.15% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | 0.001 | -4.83% | -22.18% | **17.35 pp** |
| S&P 500 vs VIX (volatilita) | 0.001 | -4.83% | -19.95% | **15.12 pp** |
| S&P 500 vs Oro (spot) | 0.004 | -4.83% | 0.00% | **-4.83 pp** |
| EUR/USD vs Indice dollaro DXY | -0.028 | -2.62% | 0.00% | **-2.62 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.003 | -2.16% | 0.00% | **-2.16 pp** |
| S&P 500 vs Nasdaq Composite | 0.139 | -4.83% | -2.85% | **-1.98 pp** |
| Petrolio WTI vs Petrolio Brent | 0.783 | -10.33% | -11.29% | **0.96 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.81 | 2026-12-17 | 0.10 |
| US 10Y Treasury Rate | 4.99 | 2026-12-17 | 0.09 |
| US 30Y Treasury Rate | 5.38 | 2026-12-17 | 0.08 |
| Spread 10Y-2Y USA | 0.17 | 2026-12-18 | -0.01 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **18.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 20.3800 | -19.95% | 215.61% | -48.79% |
| Petrolio Brent | 83.3300 | -11.29% | 154.82% | -36.29% |
| Petrolio WTI | 77.7300 | -10.33% | 98.71% | -27.95% |
| Gas naturale | 3.2900 | 17.96% | 96.50% | -19.84% |
| Ethereum | 1 541.5717 | -6.15% | 87.81% | -52.72% |
| Bitcoin | 46 139.0608 | -22.18% | 86.57% | -50.82% |
| Solana | 59.1120 | -16.00% | 73.54% | -56.10% |
| S&P 500 | 7 196.6000 | -4.83% | 32.01% | -11.84% |
| Nasdaq Composite | 24 420.1800 | -2.85% | 27.36% | -16.28% |
| Dow Jones | 49 574.6300 | -1.24% | 22.14% | -12.21% |
| US 5Y Treasury Yield | 4.8200 | -1.63% | 21.84% | -9.82% |
| US 10Y Treasury Yield | 4.9900 | -2.16% | 19.75% | -8.85% |
| US 30Y Treasury Yield | 5.3800 | -1.47% | 15.39% | -7.58% |
| USD/JPY | 161.3300 | 1.39% | 14.77% | -6.19% |
| GBP/USD | 1.2918 | -5.22% | 7.99% | -5.35% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

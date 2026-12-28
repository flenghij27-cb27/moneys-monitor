# Moneys Monitor - Report di mercato

Generato: `2026-12-28T15:46:38+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-28T15:46:04+00:00` (659 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.88% | 0.00% | **-0.88 pp** |
| 1w | 1.33% | 0.00% | **1.33 pp** |
| 1m | 1.29% | 0.00% | **1.29 pp** |
| 3m | -12.38% | 0.00% | **-12.38 pp** |
| 6m | -11.61% | -0.76% | **-10.85 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Petrolio Brent | 11.66% | | Gas naturale | -17.93% |
| 2 | Petrolio WTI | 11.46% | | VIX (volatilita) | -5.48% |
| 3 | Dow Jones | 0.86% | | Ethereum | -4.09% |
| 4 | S&P 500 | 0.82% | | Solana | -3.17% |
| 5 | Nasdaq Composite | 0.63% | | Bitcoin | -3.00% |
| 6 | Indice dollaro Fed (broad) | 0.58% | | GBP/USD | -1.01% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | S&P 500 | 5.80% | | VIX (volatilita) | -27.28% |
| 2 | US 5Y Treasury Yield | 4.29% | | Gas naturale | -12.90% |
| 3 | US 10Y Treasury Yield | 3.72% | | Petrolio WTI | -3.23% |
| 4 | Bitcoin | 3.39% | | GBP/USD | -3.22% |
| 5 | US 30Y Treasury Yield | 3.24% | | Solana | -0.36% |
| 6 | Dow Jones | 3.20% | | EUR/USD | -0.25% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Nasdaq Composite | 6.12% | | VIX (volatilita) | -43.78% |
| 2 | Ethereum | 4.92% | | GBP/USD | -6.28% |
| 3 | US 5Y Treasury Yield | 3.18% | | Gas naturale | -3.95% |
| 4 | S&P 500 | 2.82% | | EUR/USD | -2.72% |
| 5 | US 10Y Treasury Yield | 2.03% | | Solana | -2.46% |
| 6 | US 30Y Treasury Yield | 1.88% | | Petrolio Brent | -1.42% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.151 | 2.82% | -43.78% | **46.60 pp** |
| S&P 500 vs Nasdaq Composite | -0.053 | 2.82% | 6.12% | **-3.30 pp** |
| S&P 500 vs Oro (spot) | -0.028 | 2.82% | 0.00% | **2.82 pp** |
| EUR/USD vs Indice dollaro DXY | -0.150 | -2.72% | 0.00% | **-2.72 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.052 | 2.03% | 0.00% | **2.03 pp** |
| S&P 500 vs Bitcoin | 0.158 | 2.82% | 1.49% | **1.33 pp** |
| Petrolio WTI vs Petrolio Brent | 0.795 | -0.48% | -1.42% | **0.94 pp** |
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
| VIX (volatilita) | 14.8200 | -43.78% | 168.06% | -58.71% |
| Petrolio Brent | 93.0500 | -1.42% | 160.42% | -36.29% |
| Gas naturale | 2.7000 | -3.95% | 117.57% | -19.84% |
| Petrolio WTI | 86.6400 | -0.48% | 107.31% | -27.95% |
| Ethereum | 1 539.9843 | 4.92% | 67.85% | -52.72% |
| Bitcoin | 48 633.0579 | 1.49% | 58.50% | -50.82% |
| Solana | 58.9722 | -2.46% | 51.06% | -56.10% |
| S&P 500 | 7 378.4400 | 2.82% | 28.17% | -11.84% |
| Nasdaq Composite | 25 187.1500 | 6.12% | 26.85% | -16.28% |
| US 5Y Treasury Yield | 4.8600 | 3.18% | 18.59% | -9.82% |
| Dow Jones | 50 539.1500 | 1.04% | 18.12% | -12.21% |
| US 10Y Treasury Yield | 5.0200 | 2.03% | 17.82% | -8.85% |
| USD/JPY | 161.6700 | 1.74% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.4100 | 1.88% | 14.21% | -7.58% |
| GBP/USD | 1.2787 | -6.28% | 8.32% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

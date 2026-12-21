# Moneys Monitor - Report di mercato

Generato: `2026-12-21T22:52:16+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-21T22:51:39+00:00` (639 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.68% | 0.00% | **-0.68 pp** |
| 1w | 3.66% | 0.00% | **3.66 pp** |
| 1m | -4.93% | 0.00% | **-4.93 pp** |
| 3m | -13.57% | 0.00% | **-13.57 pp** |
| 6m | -8.71% | 5.32% | **-14.03 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.47% | | Petrolio Brent | -17.79% |
| 2 | Nasdaq Composite | 1.92% | | VIX (volatilita) | -14.67% |
| 3 | S&P 500 | 1.46% | | Petrolio WTI | -7.70% |
| 4 | Dow Jones | 1.23% | | Ethereum | -3.57% |
| 5 | Indice dollaro Fed (broad) | 0.58% | | Bitcoin | -3.40% |
| 6 | USD/JPY | 0.21% | | Solana | -3.24% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 13.49% | | VIX (volatilita) | -25.20% |
| 2 | Gas naturale | 9.67% | | Petrolio WTI | -13.27% |
| 3 | Solana | 8.21% | | Petrolio Brent | -9.56% |
| 4 | Bitcoin | 5.74% | | GBP/USD | -3.22% |
| 5 | Nasdaq Composite | 5.51% | | EUR/USD | -0.44% |
| 6 | S&P 500 | 3.62% | | FTSE MIB | 0.00% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.96% | | VIX (volatilita) | -29.19% |
| 2 | USD/JPY | 1.74% | | Bitcoin | -22.66% |
| 3 | Nasdaq Composite | 1.54% | | Solana | -17.72% |
| 4 | FTSE MIB | 0.00% | | Petrolio Brent | -11.29% |
| 5 | Euro Stoxx 50 | 0.00% | | Petrolio WTI | -10.33% |
| 6 | Nikkei 225 | 0.00% | | Ethereum | -8.92% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.014 | -1.55% | -29.19% | **27.64 pp** |
| S&P 500 vs Bitcoin | 0.108 | -1.55% | -22.66% | **21.11 pp** |
| S&P 500 vs Nasdaq Composite | 0.152 | -1.55% | 1.54% | **-3.09 pp** |
| EUR/USD vs Indice dollaro DXY | -0.006 | -2.58% | 0.00% | **-2.58 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.023 | -1.78% | 0.00% | **-1.78 pp** |
| S&P 500 vs Oro (spot) | 0.067 | -1.55% | 0.00% | **-1.55 pp** |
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
| US 2Y Treasury Rate | 4.81 | 2026-12-18 | 0.00 |
| US 10Y Treasury Rate | 4.98 | 2026-12-18 | -0.01 |
| US 30Y Treasury Rate | 5.37 | 2026-12-18 | -0.01 |
| Spread 10Y-2Y USA | 0.16 | 2026-12-21 | -0.01 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **17.0 bp**, 30Y-10Y **39.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 17.3900 | -29.19% | 212.98% | -51.55% |
| Petrolio Brent | 83.3300 | -11.29% | 154.82% | -36.29% |
| Petrolio WTI | 77.7300 | -10.33% | 98.71% | -27.95% |
| Gas naturale | 3.2900 | 17.96% | 96.50% | -19.84% |
| Ethereum | 1 486.8183 | -8.92% | 87.97% | -52.72% |
| Bitcoin | 45 097.4857 | -22.66% | 85.47% | -50.82% |
| Solana | 58.0026 | -17.72% | 73.34% | -56.10% |
| S&P 500 | 7 301.3300 | -1.55% | 32.31% | -11.84% |
| Nasdaq Composite | 24 888.1800 | 1.54% | 28.03% | -16.28% |
| Dow Jones | 49 574.6300 | -1.24% | 22.14% | -12.21% |
| US 5Y Treasury Yield | 4.8200 | -1.43% | 21.74% | -9.82% |
| US 10Y Treasury Yield | 4.9800 | -1.78% | 19.66% | -8.85% |
| US 30Y Treasury Yield | 5.3700 | -0.74% | 15.39% | -7.58% |
| USD/JPY | 161.6700 | 1.74% | 14.77% | -6.19% |
| GBP/USD | 1.2787 | -6.28% | 8.32% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

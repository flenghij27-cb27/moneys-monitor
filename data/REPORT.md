# Moneys Monitor - Report di mercato

Generato: `2027-01-01T22:00:14+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2027-01-01T21:59:29+00:00` (672 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.80% | 0.00% | **-0.80 pp** |
| 1w | -1.16% | 0.00% | **-1.16 pp** |
| 1m | 1.50% | 0.00% | **1.50 pp** |
| 3m | -11.96% | 0.00% | **-11.96 pp** |
| 6m | -12.65% | 0.00% | **-12.65 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 8.17% | | Petrolio WTI | -6.63% |
| 2 | US 30Y Treasury Yield | 0.18% | | Petrolio Brent | -5.33% |
| 3 | GBP/USD | 0.11% | | Bitcoin | -3.28% |
| 4 | USD/JPY | 0.10% | | Gas naturale | -2.96% |
| 5 | FTSE MIB | 0.00% | | Ethereum | -1.74% |
| 6 | Euro Stoxx 50 | 0.00% | | Solana | -1.14% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | USD/JPY | 1.93% | | Gas naturale | -20.61% |
| 2 | Indice dollaro Fed (broad) | 1.44% | | Bitcoin | -4.70% |
| 3 | US 30Y Treasury Yield | 1.11% | | Petrolio Brent | -4.04% |
| 4 | US 10Y Treasury Yield | 0.80% | | VIX (volatilita) | -3.05% |
| 5 | US 5Y Treasury Yield | 0.21% | | Solana | -2.61% |
| 6 | S&P 500 | 0.18% | | GBP/USD | -2.31% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Ethereum | 8.46% | | VIX (volatilita) | -23.41% |
| 2 | Solana | 3.70% | | Petrolio WTI | -7.08% |
| 3 | US 5Y Treasury Yield | 2.74% | | Gas naturale | -6.79% |
| 4 | US 30Y Treasury Yield | 2.63% | | Petrolio Brent | -6.67% |
| 5 | US 10Y Treasury Yield | 2.43% | | GBP/USD | -6.21% |
| 6 | S&P 500 | 2.07% | | EUR/USD | -2.95% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs VIX (volatilita) | -0.028 | 2.07% | -23.41% | **25.48 pp** |
| S&P 500 vs Nasdaq Composite | -0.047 | 2.07% | -1.24% | **3.31 pp** |
| EUR/USD vs Indice dollaro DXY | 0.035 | -2.95% | 0.00% | **-2.95 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.051 | 2.43% | 0.00% | **2.43 pp** |
| S&P 500 vs Oro (spot) | -0.027 | 2.07% | 0.00% | **2.07 pp** |
| Petrolio WTI vs Petrolio Brent | 0.797 | -7.08% | -6.67% | **-0.41 pp** |
| S&P 500 vs Bitcoin | 0.159 | 2.07% | 2.00% | **0.07 pp** |
| Oro (spot) vs Argento (spot) | 0.876 | 0.00% | 0.00% | **0.00 pp** |

## Macro

| Indicatore | Valore | Data | Var. |
|---|--:|---|--:|
| Fed Funds Rate (USA) | 3.88 | 2026-11-01 | 0.00 |
| CPI USA (indice) | 337.20 | 2026-11-01 | -0.28 |
| CPI Core USA (indice) | 340.73 | 2026-11-01 | 0.83 |
| Disoccupazione USA | 4.00 | 2026-11-01 | -0.10 |
| Occupati non agricoli USA (000) | 159 209.00 | 2026-11-01 | -6.00 |
| US 2Y Treasury Rate | 4.83 | 2026-12-30 | -0.02 |
| US 10Y Treasury Rate | 5.06 | 2026-12-30 | -0.01 |
| US 30Y Treasury Rate | 5.47 | 2026-12-30 | 0.01 |
| Spread 10Y-2Y USA | 0.23 | 2026-12-31 | 0.00 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **23.0 bp**, 30Y-10Y **41.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 16.8200 | -23.41% | 162.60% | -58.71% |
| Petrolio Brent | 88.0900 | -6.67% | 161.41% | -36.29% |
| Gas naturale | 2.6200 | -6.79% | 118.06% | -20.61% |
| Petrolio WTI | 80.9000 | -7.08% | 109.71% | -27.95% |
| Ethereum | 1 568.7919 | 8.46% | 65.52% | -52.72% |
| Bitcoin | 47 780.5273 | 2.00% | 50.99% | -50.82% |
| Solana | 59.3152 | 3.70% | 45.69% | -56.10% |
| Nasdaq Composite | 24 493.1700 | -1.24% | 25.62% | -16.28% |
| S&P 500 | 7 331.4400 | 2.07% | 22.53% | -11.84% |
| Dow Jones | 49 520.7800 | -2.78% | 17.90% | -12.21% |
| US 5Y Treasury Yield | 4.8700 | 2.74% | 16.59% | -9.82% |
| US 10Y Treasury Yield | 5.0600 | 2.43% | 16.02% | -8.85% |
| USD/JPY | 161.8300 | 1.82% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.4700 | 2.63% | 12.06% | -7.58% |
| GBP/USD | 1.2801 | -6.21% | 8.44% | -6.31% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

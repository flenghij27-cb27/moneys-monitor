# Moneys Monitor - Report di mercato

Generato: `2026-12-18T12:08:17+00:00`  
Finestra: `2026-06-27T12:45:09.844913+00:00` -> `2026-12-18T12:07:46+00:00` (629 snapshot, 31 asset)

> Le change_pct salvate nello schema v1 sono errate (prev_close congelato). Questo report le ignora e ricalcola tutto dalla serie osservata.


## Appetito al rischio

| Orizzonte | Risk-on medio | Risk-off medio | Spread |
|---|---:|---:|---:|
| 1d | -0.60% | 0.00% | **-0.60 pp** |
| 1w | -1.41% | 0.00% | **-1.41 pp** |
| 1m | -7.42% | 0.00% | **-7.42 pp** |
| 3m | -14.80% | 0.00% | **-14.80 pp** |
| 6m | -9.79% | 4.71% | **-14.50 pp** |

## Outlier 1d

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 6.47% | | Petrolio Brent | -17.79% |
| 2 | Nasdaq Composite | 4.14% | | Petrolio WTI | -7.70% |
| 3 | Dow Jones | 2.21% | | VIX (volatilita) | -6.42% |
| 4 | US 5Y Treasury Yield | 1.50% | | Solana | -4.62% |
| 5 | US 10Y Treasury Yield | 1.24% | | Ethereum | -3.53% |
| 6 | S&P 500 | 1.17% | | Bitcoin | -3.18% |

## Outlier 1w

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | VIX (volatilita) | 14.66% | | Petrolio WTI | -13.27% |
| 2 | Gas naturale | 9.67% | | Petrolio Brent | -9.56% |
| 3 | Nasdaq Composite | 4.65% | | Bitcoin | -7.30% |
| 4 | Indice dollaro Fed (broad) | 2.69% | | Solana | -4.72% |
| 5 | USD/JPY | 1.96% | | S&P 500 | -3.90% |
| 6 | FTSE MIB | 0.00% | | GBP/USD | -3.39% |

## Outlier 1m

| # | Migliori | % | | Peggiori | % |
|--:|---|--:|---|---|--:|
| 1 | Gas naturale | 17.96% | | Bitcoin | -25.85% |
| 2 | VIX (volatilita) | 3.75% | | Solana | -23.35% |
| 3 | USD/JPY | 1.39% | | Ethereum | -13.97% |
| 4 | FTSE MIB | 0.00% | | Petrolio Brent | -11.29% |
| 5 | Euro Stoxx 50 | 0.00% | | Petrolio WTI | -10.33% |
| 6 | Nikkei 225 | 0.00% | | S&P 500 | -8.14% |

## Divergenze principali (1 mese)

| Coppia | Corr. 20g | A | B | Divergenza |
|---|--:|--:|--:|--:|
| S&P 500 vs Bitcoin | -0.018 | -8.14% | -25.85% | **17.71 pp** |
| S&P 500 vs VIX (volatilita) | 0.035 | -8.14% | 3.75% | **-11.89 pp** |
| S&P 500 vs Oro (spot) | 0.008 | -8.14% | 0.00% | **-8.14 pp** |
| S&P 500 vs Nasdaq Composite | -0.091 | -8.14% | -2.85% | **-5.29 pp** |
| US 10Y Treasury Yield vs Oro (spot) | 0.005 | -4.30% | 0.00% | **-4.30 pp** |
| EUR/USD vs Indice dollaro DXY | -0.028 | -2.34% | 0.00% | **-2.34 pp** |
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
| US 2Y Treasury Rate | 4.71 | 2026-12-16 | 0.04 |
| US 10Y Treasury Rate | 4.90 | 2026-12-16 | 0.06 |
| US 30Y Treasury Rate | 5.30 | 2026-12-16 | 0.06 |
| Spread 10Y-2Y USA | 0.18 | 2026-12-17 | -0.01 |
| Bund Germania 10Y | 3.30 | 2026-11-01 | -0.12 |
| BTP Italia 10Y | 4.68 | 2026-10-01 | 0.32 |
| HICP Eurozona (indice) | 104.09 | 2026-11-01 | -0.68 |

Curva USA: 10Y-2Y **19.0 bp**, 30Y-10Y **40.0 bp**, invertita: **no**


## Volatilita' e drawdown (dalla finestra osservata)

| Asset | Ultimo | 1m | Vol 20g ann. | Max DD |
|---|--:|--:|--:|--:|
| VIX (volatilita) | 23.7700 | 3.75% | 209.53% | -48.79% |
| Petrolio Brent | 83.3300 | -11.29% | 154.82% | -36.29% |
| Petrolio WTI | 77.7300 | -10.33% | 98.71% | -27.95% |
| Gas naturale | 3.2900 | 17.96% | 96.50% | -19.84% |
| Ethereum | 1 437.0268 | -13.97% | 87.71% | -52.72% |
| Bitcoin | 44 466.6777 | -25.85% | 86.58% | -50.82% |
| Solana | 55.2548 | -23.35% | 73.60% | -56.10% |
| S&P 500 | 6 974.0800 | -8.14% | 30.06% | -11.84% |
| Nasdaq Composite | 24 420.1800 | -2.85% | 27.36% | -16.28% |
| Dow Jones | 48 973.7900 | -3.52% | 23.06% | -12.21% |
| US 5Y Treasury Yield | 4.7300 | -4.06% | 20.56% | -9.82% |
| US 10Y Treasury Yield | 4.9000 | -4.30% | 18.48% | -8.85% |
| USD/JPY | 161.3300 | 1.39% | 14.77% | -6.19% |
| US 30Y Treasury Yield | 5.3000 | -2.93% | 14.57% | -7.58% |
| GBP/USD | 1.2918 | -5.22% | 7.99% | -5.35% |

---
*Dati pubblici a scopo informativo. Non e' consulenza finanziaria.*

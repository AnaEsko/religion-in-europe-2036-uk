# My Forecast — Great Britain (826), 2036

## 1. Data Scope and Sample
- **Datasets integrated:** EVS (`ZA7503_v3-0-0.sav`) and WVS (`Trends_VS_1981_2022_Spss_v4_1.sav` / `v4_1 2.sav`), read with `encoding="latin1"`.
- **Geographic scope:** Great Britain (`S003 == 826`), excluding Northern Ireland (`909`).
- **Analytical sample:** 11,549 valid respondent records across survey years (`S020`) from 1981 to 2022.
- **Core variables:**
  - **Believing (`F050`):** binary indicator (`0.0` / `1.0`), share holding religious belief (%).
  - **Belonging (`F024`):** binary indicator (`0.0` / `1.0`), share identifying with a religion/denomination (%).
  - **Practising (`F028`):** regular/periodic attendance defined as codes `1`–`3` on the 1–8 scale (`1.0`), versus `4`–`8` (`0.0`).
  - **Cohorts:** constructed from birth year (`X002`, with `S020 - X003` fallback where needed) into `Pre-1946`, `Boomers (1946-64)`, `Gen X (1965-80)`, `Millennials (1981-96)`, and `Gen Z (1997+)`.

## 2. Historical Trend (1981–2022)
- **Believing (`F050`):** 80.5% (1981) -> 79.2% (1990) -> 72.4% (1999) -> 67.6% (2009) -> 50.1% (2018) -> 49.1% (2022).
- **Belonging (`F024`):** 89.8% (1981) -> 56.7% (1990) -> 85.6% (1999) -> 58.1% (2009) -> 40.5% (2018); `NaN` in WVS 2022.
- **Practising (`F028`):** 22.1% (1981) -> 24.5% (1990) -> 18.7% (1999) -> 22.5% (2005) -> 20.1% (2009) -> 17.1% (2018) -> 15.3% (2022).

## 3. Cohort Structure (Generational Replacement)
| Cohort | Believing (%) | Belonging (%) | Practising (%) |
| --- | ---: | ---: | ---: |
| Pre-1946 | 81.1 | 75.2 | 26.7 |
| Boomers (1946-64) | 62.8 | 63.5 | 17.9 |
| Gen X (1965-80) | 53.0 | 50.9 | 15.6 |
| Millennials (1981-96) | 44.5 | 36.0 | 15.3 |
| Gen Z (1997+) | 38.8 | 28.3 | 13.1 |

Generational replacement is the primary structural driver of secularization in Great Britain: younger cohorts enter adulthood with lower belief, belonging, and regular practice than earlier cohorts, and their growing share of the population pulls national averages downward over time.

## 4. 2036 Forecast and Methodological Caveats
| Metric | Latest Observed | Linear 2036 (%) | Cohort Composition 2036 (%) | Baseline / Analytical Reference 2036 |
| --- | ---: | ---: | ---: | --- |
| Believing (`F050`) | 49.1% (2022) | 32.8 | 50.0 | **41.4%** (baseline blend; range 32.8%–50.0%) |
| Belonging (`F024`) | 40.5% (2018) | 0.0 (artifact) | 44.4 | **44.4%** (cohort-composition reference; range 35.0%–44.4%) |
| Practising (`F028`) | 15.3% (2022) | 13.4 | 15.7 | **14.5%** (baseline blend; range 13.4%–15.7%) |

- **Key caveat on `belonging` (`F024`):** Because `F024` is missing (`NaN`) in the 2022 WVS wave for Great Britain, raw linear extrapolation produces a distorted `0.0%` value. For `belonging`, the cohort-composition estimate (`44.4%`) and a cautious analytical range (`35.0%–44.4%`) are more reliable than the unadjusted baseline average.

## 5. Personal Conclusion
For me, the main point is that “believing”, “belonging” and “practicing regularly” are not the same thing: even when formal religious ties and church attendance are low, a certain segment of the population still retains their spirituality. Looking toward 2036, this gap makes perfect sense: there are few active practitioners left, yet the broader numbers remain surprisingly varied.

# Who Bears the Risk? Crash Severity and Vulnerable Road Users in Allegheny County, 2019–2023

An exploratory data analysis and visualization project using five years of PennDOT crash records for Allegheny County, Pennsylvania. The question: **which factors are associated with a crash producing a fatality or serious injury (KSI), and how large are those associations once other factors are held constant?**

**[Read the rendered report →](https://durismu.github.io/allegheny-crash-severity/)**

---

## Data

- **Source:** Allegheny County Crash Data (2004–2024), PennDOT / Western Pennsylvania Regional Data Center — <https://data.wprdc.org/dataset/allegheny-county-crash-data>
- **Codebook:** [PennDOT Crash Data Dictionary (2026)](https://gis.penndot.pa.gov/gishub/crashZip/Crash_Data_Dictionary_2026.pdf)
- **Window:** 2019–2023 (five annual files, 191 identical columns)
- **Raw records:** 55,801
- **Analysis set:** 47,028 crashes after removing one duplicate and 8,772 records with unknown severity
- **Outcome:** KSI = `FATAL_COUNT > 0` or `MAX_SEVERITY_LEVEL == 2` (2,089 crashes, 4.44%)

2024 was excluded because `HOUR_OF_DAY` was 96.2% missing and `ILLUMINATION` was 100% missing, which would have broken the time-of-day analysis.

## Method

1. **Build the analysis frame.** Merge five annual files with an identical schema; drop duplicates and unknown-severity records; derive time-of-day, speed band, urban/rural, and vulnerable-road-user flags.
2. **Describe before modeling.** Means, medians, IQR, and standard deviations; KSI rates by road user, speed band, lighting, and municipality type.
3. **Test bivariate associations.** Chi-square with Cramér's V for categorical factors; ANOVA with Tukey HSD for speed bands; phi correlation matrix for collinearity screening.
4. **Model adjusted associations.** Logistic regression of KSI on pedestrian/cyclist involvement, restraint use, alcohol, speeding, distraction, night, speed band, urban/rural, and year; VIF checks for multicollinearity.
5. **Stress-test the result.** Sensitivity analysis treating unknown-severity records as non-KSI; the direction of every substantive finding holds.

## Key findings

| Finding | Result |
|---|---|
| Pedestrian/cyclist involvement | **27.2% KSI** vs. 3.8% for other crashes (7.2× raw); **adjusted OR 13.90** (95% CI 10.36–18.66) |
| Unbelted occupant | Adjusted OR 3.84 (3.29–4.48) |
| Alcohol-related | Adjusted OR 2.59 (2.35–2.86) |
| Speeding-related | Adjusted OR 2.05 (1.73–2.43) |
| Night (21:00–05:59) | 5.95% KSI vs. 3.98% daytime; adjusted OR 1.16 (1.03–1.31) |
| Speed band | 45–50 mph has the highest KSI rate (5.7%); ≥55 mph is lower after adjustment (OR 0.70) |

**Interpretation.** The largest risk multiplier is not driver behavior but *who is exposed*: a person on foot or a bicycle is roughly 14 times more likely to be killed or seriously injured, conditional on the other factors in the model. That shifts the policy conversation from individual compliance toward separation, speed management, and street design for vulnerable users.

## Repository contents

```text
index.html          rendered report (code, tables, 8 figures, interpretation)
analysis.ipynb      executed notebook (pandas, numpy, scipy, statsmodels, matplotlib, seaborn)
figures/            eight 200-dpi figures
```

The raw and processed CSVs are omitted for repository size; they can be rebuilt from the public WPRDC source using the notebook.

## Reproducing

```bash
pip install pandas numpy matplotlib seaborn scipy statsmodels jupyter
jupyter nbconvert --to notebook --execute --inplace analysis.ipynb
jupyter nbconvert --to html analysis.ipynb --output index.html
```

## Limitations

- Crash records capture reported crashes, not all crashes; minor injury and property-damage-only events are undercounted.
- KSI is a binary summary and does not weight severity within the category.
- The design is observational: odds ratios are associations, not causal effects.
- Unknown-severity records are excluded from the main model; the sensitivity analysis shows the conclusions are not an artifact of that choice.

## AI use disclosure

Per the course's Tier 2 policy, AI assistance (DeepSeek, 2026-11-10) was used for code scaffolding, figure styling, and editing suggestions. All code was executed, checked, and revised by the author; the analysis choices and interpretation are the author's.

---

**Jiaxiao Mu** · M.S. Public Policy and Management (Data Analytics), Carnegie Mellon University · [jiaxiaom@andrew.cmu.edu](mailto:jiaxiaom@andrew.cmu.edu)

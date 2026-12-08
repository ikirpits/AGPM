# AGPM data and code package

Supporting material for "The agility-governance gap in software development methods: A multi-rater comparative assessment" (Journal of Systems and Software).

## Files

| File | Content |
|---|---|
| agpm_method_results.csv | Per-method results at full precision: mean score on each of the ten criteria, X (agility), Y (governance), GABS, rank, bootstrap limits and quadrant for the 20 methods |
| agpm_weight_sensitivity_aggregate.py | Random (10,000 Dirichlet draws, seed 2026) and extreme criterion-weight analysis from the public criterion means. Gives the same results as agpm_weight_sensitivity.py on the restricted workbook |
| agpm_verify_aggregate.py | Recomputes X, Y and GABS from the criterion means and the headline results (mean scores, gap, exact Wilcoxon test, Spearman correlation, quadrant counts, KIBO-exclusion sensitivity, exclusion of G1 and G4) from agpm_method_results.csv, without rater-level data |
| agpm_reproduce.py | Reproduces X, Y, GABS, quadrants, ranks, the Wilcoxon test and the X-Y Spearman correlation from the rater-level workbook (restricted, see Data access) |
| agpm_verify.py | Independent Python bootstrap (5,000 resamples) that cross-checks the GABS, X and Y intervals and rank limits produced by Code.gs, and writes agpm_quadrant_probabilities.csv |
| agpm_reliability.py | Ordinal alpha, ICC(A,1), ICC(A,k), rater-pair agreement, split-half and leave-one-rater-out stability, from the anonymized workbook (reproduces Supplementary Table S1) |
| Code.gs | Google Apps Script used in the rating workbook: bootstrap, split-half agreement, quadrant stability, sensitivity and bias tabs (seed 2026, 5,000 resamples) |
| agpm_weight_sensitivity.py | Random-weight robustness analysis (10,000 Dirichlet draws, seed 2026) read from the anonymized workbook |
| agpm_caps_sensitivity.py | Optional-element cap scenarios (Supplementary Table S5), computed from the ratings and instruments/AGPM_caps_classification.csv; writes agpm_caps_scenarios.csv |
| agpm_robustness.py | Median aggregation, exclusion of G1 and G4, and alternative quadrant thresholds (2.75, 2.5, 3.25, 3.5) with bootstrap stability; writes agpm_robustness_scenarios.csv, agpm_threshold_stability_python.csv and the Python rows of agpm_threshold_stability_by_method.csv |
| agpm_kibo_exclusion.py | Sensitivity analysis excluding KIBO (the authors' own method) from the comparative set, with the exact Wilcoxon test, the X-Y correlation, quadrant counts and ranking agreement; writes agpm_kibo_exclusion.csv |
| agpm_kibo_exclusion.csv | Output of agpm_kibo_exclusion.py |
| AGPM_literature_screening_records.csv | The 276 unique records from the structured literature search, with results as of its closing date of 31 October 2026 (317 refined records, 41 duplicates removed, 36 across databases and 5 within a database), with the outcome for each (excluded at title and abstract, not retrieved, excluded at full text, or included), the criterion code and a short note |
| AGPM_citation_audit.xlsx | Citation audit of the manuscript against the 276 screened records: 74 included studies, all cited in the main text and listed in Supplementary Table S3, and 202 screened-out records absent from the reference list |
| AGPM_deduplication_map.csv | The original records that were merged (41 removed), with database, title, year and DOI, keyed by record_no of the screening file |
| AGPM_search_queries.md | The search expressions used in ACM, Scopus and IEEE Xplore, with initial and refined counts |
| AGPM_prisma_counts.csv | The selection counts of the PRISMA flow in machine-readable form |
| agpm_caps_scenarios.csv | Output of agpm_caps_sensitivity.py |
| agpm_threshold_stability_by_method.csv | Share of 5,000 bootstrap resamples in which each of the 20 methods keeps its quadrant at thresholds 2.5, 2.75, 3.0, 3.25 and 3.5, for two implementations kept separately. Code.gs rows are the exact shares from tab 4 of the rating workbook (seed 2026), which are the values reported in the manuscript. Python rows are unrounded too (agpm_robustness.py, seed 2026) and serve as an independent cross-check. The two random generators differ, so individual shares can differ by up to about 1.5 percentage points, while the counts of methods at 90% or more agree at every threshold |
| agpm_threshold_stability.csv | Summary per threshold from the Code.gs rows (the values reported in the manuscript): methods with at least 90 percent quadrant stability, number of Integrated Leaders and the lowest stability among them |
| agpm_threshold_stability_python.csv | The same summary from the Python cross-check (agpm_robustness.py, seed 2026) |
| AGPM_academic_background_summary.csv | Aggregate frequencies of self-reported academic background by group (Supplementary Table S4). Not in the participant tab, to limit disclosure risk |
| Supplementary_Table_S1_criterion_level.csv | Criterion-level agreement statistics (Supplementary Table S1 of the manuscript) |
| AGPM_Table2_research_design.xlsx | Editable version of Table 2 (research design) |
| AGPM_Fig2_rater_profile.xlsx | Rater profile by questionnaire group (academic background, experience, role) with the native Excel chart behind Fig. 2. Aggregate counts only, as in Supplementary Table S4 |
| AGPM_Fig3_positioning_matrix.xlsx, AGPM_Fig4_GABS.xlsx, AGPM_Fig5_heatmap.xlsx | Native Excel versions of the positioning figure, the GABS ranking figure and the criterion heatmap, with the criterion means and formulas behind them (rater-level ratings removed) |
| instruments/ | Text of the four questionnaire forms (Groups A and B, sessions 1 and 2: consent, instructions, scales, item structure), the 200 evidence cards with sources (AGPM_evidence_cards.csv) and the author classification of the 80 governance cells as prescribed, optional or tailorable (AGPM_caps_classification.csv, with the basis and the card sources). Extracted from the Jotforms. No responses or emails |
| Agility_criteria_cards.pptx, Governance_criteria_cards.pptx | The anchored five-point rating scales of the ten criteria shown to raters. The 200 method-specific evidence cards are in instruments/AGPM_evidence_cards.csv |

License: scripts under MIT (LICENSE), data and documentation under CC BY 4.0 (DATA_LICENSE.md).

## Data access

The questionnaire consent promised that findings would be presented in summary form. For this reason the rater-level ratings (AGPM_dataset_anonymized.xlsx, including participant roles and experience) are not published in this repository. This package contains the code, the instruments and evidence cards, and all aggregate results. Requests for access to the restricted rater-level workbook may be considered subject to the original consent conditions and applicable institutional requirements.

Without the workbook, run `python agpm_verify_aggregate.py` to recompute the headline results, the KIBO exclusion and the exclusions of G1, G4 and both from agpm_method_results.csv, and `python agpm_weight_sensitivity_aggregate.py` for the random and extreme criterion weights. Reliability, bootstrap, split-half, leave-one-rater-out and cap analyses need the rater-level workbook.

## Quick start (public data)

```
pip install -r requirements.txt
python agpm_verify_aggregate.py
python agpm_weight_sensitivity_aggregate.py
```

These two scripts need only the files in this repository. The scripts in the run order below need the restricted rater-level workbook.

## Run order

The seven scripts below need the restricted workbook AGPM_dataset_anonymized.xlsx, which is not in this repository.

```
pip install -r requirements.txt
python agpm_reproduce.py AGPM_dataset_anonymized.xlsx
python agpm_verify.py AGPM_dataset_anonymized.xlsx 2026
python agpm_weight_sensitivity.py AGPM_dataset_anonymized.xlsx
python agpm_reliability.py AGPM_dataset_anonymized.xlsx
python agpm_caps_sensitivity.py AGPM_dataset_anonymized.xlsx
python agpm_robustness.py AGPM_dataset_anonymized.xlsx
python agpm_kibo_exclusion.py AGPM_dataset_anonymized.xlsx
```

All scripts were run in a clean Python 3.13 virtual environment created with `pip install -r requirements.txt`, using the pinned library versions (pandas 3.0.5, numpy 2.5.3, scipy 1.18.1, openpyxl 3.1.5).

Expected primary results: mean X 3.4109, mean Y 2.6649, mean gap -0.7459 (convention: gap = Y - X, governance minus agility), Wilcoxon exact p = 0.00486 (W = 32), normal approximation p = 0.0064, Spearman rho = -0.0556 (p = 0.8158). SAFe ranks first (GABS 3.898), DevOps second, KIBO third. FDD (2.7777) ranks 10 and Kanban (2.7775) ranks 11, using unrounded GABS.

## Notes

- Bootstrap intervals in the Results tab come from Code.gs (JavaScript random generator, seed 2026). agpm_verify.py uses a different generator, so the limits differ slightly. With seed 2026 the largest absolute differences between the two implementations are 0.012 (lower) and 0.012 (upper) for X, 0.013 and 0.012 for Y, and 0.012 and 0.010 for GABS, and the lower percentile rank differs by one position for 2 methods (upper: none). The rank limits are the 2.5th and 97.5th percentiles of the bootstrap ranks.
- Rater identifiers are random. Emails, comments and free text are not included. Roles with fewer than three raters are shown as Other in the restricted workbook.
- The Apps Script reads a private tab (Form responses) that contains emails and is not part of this package. The restricted workbook contains the resulting anonymized ratings.
- Scores are used as given. No missing scores were imputed. Where a rater submitted more than once for the same group and session, the latest submission was used.
- The figure workbooks recalculate X, Y and GABS from the criterion means they contain. Bootstrap limits in them are inputs copied from Code.gs. The last column of the Fig. 3 workbook is the exact share of the 5,000 Code.gs resamples in which a method stays in its quadrant at the 3.0 threshold, as in tab 4 of the rating workbook. agpm_verify.py reproduces these shares with a different random generator, so they can differ by about one percentage point (for example DevOps 99.3% against 99.5%).
- agpm_reliability.py uses seed 2026 for the split-half splits. Its mean split-half rho (0.967) and fifth percentile (0.931) differ by 0.001 from the Code.gs values (0.966 and 0.932) because the generators differ. It also reports that the top three methods are unchanged in all 88 leave-one-rater-out runs.
- The rating scales, consent text and evidence cards shown to raters are in instruments/ and in the two criteria-card pptx files. The stored form responses contain emails and are not part of this package.

## Reproducibility coverage

Literature review: the result counts are in Fig. 1 of the manuscript, and the search expressions and the list of included studies are in the supplementary material (Section S2 and Supplementary Table S3). AGPM_literature_screening_records.csv lists every unique record with its outcome: 276 records screened, 114 excluded at title and abstract, 162 reports sought for full-text retrieval, 66 not retrieved, 96 assessed, 22 excluded at full text (EC1 7, EC2 8, EC3 5, not in English 2) and 74 included. This list belongs to the structured literature search, with results as of its closing date of 31 October 2026. It is separate from the method-specific documentary sources of the evidence cards (instruments/AGPM_evidence_cards.csv).

Reproduced from the restricted workbook with the scripts in this package (the headline results can also be checked from the public aggregate file): X, Y, GABS, ranks, quadrants, Wilcoxon and Spearman tests, panel-level and criterion-level alpha and ICC, pairwise agreement, bootstrap intervals and quadrant probabilities, split-half and leave-one-rater-out stability, random and extreme criterion weights, and the optional-element cap scenarios, median aggregation, the exclusion of G1 and G4, the alternative quadrant thresholds, and the exclusion of KIBO from the comparative set.
Still requiring the original rating workbook (Code.gs reads a private tab with emails): the exploratory governance-expertise comparison, which is not reproducible from the aggregate files because the participant attributes needed to identify the specialist subgroup are withheld to protect confidentiality.
Quadrant stability is classified on unrounded shares and rounded only for presentation. Code.gs stores the exact share of the 5,000 resamples (seed 2026). The counts of methods with at least 90 percent stability are 18, 18, 16, 15 and 16 at 3.0, 2.75, 2.5, 3.25 and 3.5 in both Code.gs and agpm_robustness.py, as reported in the manuscript. At 3.25, PRINCE2 Agile is just below the line (89.98 percent in Code.gs, 89.76 percent in Python).

## Provenance

- Ratings were collected with four online forms (Jotform: Groups A and B, sessions 1 and 2) and exported to a Google Sheet. The authors cleaned the data, applied the sample rules in the manuscript (Section 3.4, Step 6) and removed emails and free text to create the anonymized workbook (restricted).
- The original analysis was run in Google Apps Script (Code.gs). The Python scripts in this package recompute the reported results from the anonymized workbook (restricted), and the authors ran them and compared the output with the manuscript.
- Generative AI tools (Claude) were used to help transfer the exports into the analysis workbook and to prepare scripts, figure files and this documentation, as declared in the manuscript. The authors ran and checked all outputs.

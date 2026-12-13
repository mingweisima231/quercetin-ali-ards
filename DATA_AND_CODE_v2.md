# Revised data and code

[Download the version 2 archive](quercetin-ali-ards-v2.zip) and extract it before running the analysis. This archive replaces version 1 for interpretation of the revised study. Earlier downloads document the original calculations.

SHA-256 of the ZIP is `f429d9cfe5c24f6b23d912a3c9ccb400450fd7351b03adac22a3e87a58ef5535`.

# Quercetin in experimental ALI and ARDS

Version 2 provides aggregate data and code for the revised systematic review (PROSPERO CRD420251181295). Use this version for the revised manuscript. The version 1 archive preserves the earlier calculations.

## Contents

- study_descriptors.csv lists sex, study-wide allocation and first-dose timing in 31 reports. NR indicates insufficient information. Do not add animals across outcomes.
- pairwise/ contains 172 comparisons across 21 outcomes, their analysis in Python and a Stata 17 cross-check. Read pairwise/README.md first.
- dose/ contains 239 active-dose contrasts across 17 outcomes from 30 reports, Stata code, linear and spline results, D1–D8, within-study covariances, route-specific estimates, curve data and verification scripts. See dose/README.md.
- diagnostics/ includes scripts for the revised funnel, omission and species panels. Estimates can be generated without the original artwork.

## Revisions to the analytic data

The recheck addressed lung injury scores, wet-to-dry ratios, arterial blood gases and BALF total protein. Sources use the reference numbers in the manuscript. These study-level data include readings from graphs. Other outcomes have not undergone a complete independent re-extraction.

- For injury score we used Yang (2025, ref. 27, Table 6), numerical results from Tang (2016, ref. 30, section 2.1) and Liu (2019, ref. 21, sections 1.6.5 and 2.1.2), and five animals per arm for Wang (2014, ref. 41, Fig. 2). Liu's histology denominator was inferred from the four animals per group selected for lavage and subsequent fixation.
- For wet-to-dry ratio we used Liu (2019, ref. 21, sections 1.6.5 and 2.3, two rats per group) and Liu (2021, ref. 32, section 2.1, eight per group as allocated). The latter report did not specify a separate outcome denominator. Its omission was checked. For Xiao (2007, ref. 24, Table 1) we retained the original 48-hour time point.
- We could not identify wet-to-dry or lavage protein group summaries in the available report of Chen (2022, ref. 10, Fig. 1). We omitted those two comparisons. Wang (2018, ref. 40, Fig. 1d) measured albumin, which we excluded from total protein. Huang (2015, ref. 43, methods) sampled seven animals per group for lavage. Hai (2021, ref. 22, section 2.2.5) used five animals for lavage and five separate animals for wet-to-dry ratio per arm.
- For blood gases, Li (2024, ref. 33, section 1.2) described external jugular venous sampling. Liu (2019, ref. 21) and Wang (2017, ref. 29) lacked usable time-specific sample sizes. We omitted their gas comparisons. Ji (2004, ref. 36) is counted once. The corresponding report gives kPa, converted to mmHg. Tang (2016) was interpreted using the Fig. 3 legend and text.
- Ding (2025, ref. 45, Figs. 1 and 2) shows SEM for the five reviewed endpoints. We multiplied digitized SEMs by the square root of six. Meng (2016, ref. 42, Figs. 1 and 2) defined low and high doses as 30 and 50 mg/kg. We used the numerical group labels, treated unspecified dispersions as SD and checked omission of the study.
- Jing (2023, ref. 23, section 2.1) reported male C57BL/6 mice. We used the methods for species and dose (100 mg/kg). The abstract gives a different dose. Gao (2025) did not specify the first dose sequence. We assigned Yuan (2024) to post-induction from the methods sequence and omitted that study in an additional timing analysis.

The intervention routes describe administered doses. They do not establish similar systemic exposures. Models with few studies, sparse dose support or nearly singular covariance estimates require cautious interpretation.

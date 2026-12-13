# Download the study data and reproducible analyses

[Download version 1](quercetin-ali-ards-v1.zip) and extract it before running the analysis. The archive contains 47 files, including CSV inputs, Stata do-files, Python scripts, diagnostic outputs and two detailed guides.

SHA-256 of the archive is `17d48a02d5e80edf056548db63814125fa05431ace5d2fe7cc001446a08ea515`.

# Quercetin in experimental acute lung injury and ARDS

Data and analysis code for the preclinical systematic review by Cui and colleagues (PROSPERO CRD420251181295). This is a reproducibility release of aggregate study data. No individual-animal records, source PDFs, correspondence or licensed third-party programs are included.

## Which analysis to run

1. [Pairwise analysis](pairwise/README.md). Run the Python script and the independent Stata 17 cross-check in a working copy. The 179 study–outcome records reproduce 21 original comparisons and support the additional prediction intervals, mean differences, sensitivity analyses and dosing-time comparisons.
2. [Dose models](dose/README.md). Use the **aligned** folder for inference. It contains Stata scripts and numeric outputs for 252 contrasts across 17 outcomes, spline and linear models, sensitivity checks and within-route fits. The **submitted** folder preserves the earlier covariance ordering for replication only. The data in the two fits are identical.
3. [Study descriptors](study_descriptors.csv). Each study is represented once. Sex codes M and M/F denote males and both sexes. Total N denotes allocation across reported arms or cohorts where reconstructable. NR denotes insufficient information. Timing is defined by the first administration relative to injury induction. It does not identify the time that lung injury became established. Neither outcome counts nor the repeated controls in the dose data should be summed across rows.

## Interpretation

The input files preserve the analytic choices and values used in the original synthesis, including outcome-specific grouping and rounding. The datasets are for reproduction and have not been independently validated as a de novo extraction. The two source tables serve distinct analyses. Do not infer that recombining all dose rows will recreate every pairwise row. In particular, the original Liu (2019) blood-gas denominator and Hai (2021) lavage denominator are uncertain. Restricted and alternative-denominator analyses are supplied. The nominal dose variable does not measure systemic exposure.

The accompanying scripts use relative paths. Run each script from its own folder on a copy of the data. See the two analysis guides for software requirements, model assumptions and output fields.

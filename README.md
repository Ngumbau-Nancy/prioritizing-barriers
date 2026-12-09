# Prioritizing Barriers to Hypertension, Diabetes, and Depression Screening Among Men in Homa Bay, Kenya: A Cross-Sectional Study of Stakeholder Perspective

Dataset DOI: [10.5061/dryad.2fqz61363](https://doi.org/10.5061/dryad.2fqz61363)

## Description of the data and file structure

This was a cross-sectional study that sought to prioritize barriers to screening for hypertension, diabetes and depression among men. A list of pre-identified barriers generated from formative work of an ongoing study evaluating the feasibility of integrating screening for hypertension, diabetes and depression into the secondary distribution of HIV self-testing (HIVST) was generated and mapped onto the Socio-ecological Model. A total of 15 barriers to screening for both hypertension and diabetes were identified, and 17 distinct barriers were identified specifically for screening for depression among the men. The identified implementation barriers were then prioritized using the 2023 version of the “Prioritizing Implementation Barriers toolkit for Designing an Implementation Initiative”. Key stakeholder representatives individually ranked each barrier, using a four-point Likert scale administered through a structured online Research Electronic Data Capture (REDCAP) survey. Likert score rankings ranged from 0 (never impacts/not at all addressable) to 3 (always impacts/very addressable) with higher scores indicating more favorable ratings. The collected data were cleaned, coded, and analysed to address the study objectives.
### Files and variables

#### File: Insight_R_code_10102026.Rmd

**Description:** 

#### File: INSIGHTWorkshopSurve_DATA_2025-08-05_0952.csv

**Description:** 

##### Variables

* record_id: REDCap record identifier.
* redcap_survey_identifier: REDCap survey identifier
* dem_age: Participant age
* dem_sex: Participant sex
* dem_ed: Participant level of education
* dem_stakeholder: Stakeholder group or category.
* dem_years: Years of relevant experience 
* dem_guideline: Knowledge of depression screening guidelines
* dem_guideline_sp: Specify the depression screening guideline
* dem_htn: Knowledge of hypertension/diabetes screening guidelines
* dem_htn_sp: Specify the hypertension/diabetes screening guideline
* dem_hivst: Knowledge of HIV self-testing screening guidelines
* dem_hivst_sp: Specify the HIV self-testing screening guideline
* imp_1 - imp_15: Perceived importance ratings for barriers  1–15 of hypertension/diabetes screening.
* freq_1 - freq_15: Perceived frequency ratings for barriers  1–15 of hypertension/diabetes screening
* addr_1 - addr_15: Perceived addresability ratings for barriers 1–15  of hypertension/diabetes screening
* imp_1_1 - imp_17_1: Perceived importance ratings for  1–17 of depression screening
* freq_1_1 - freq_17_1: Perceived frequency ratings for  1–17 of depression screening
* addr_1_1 - addr_1_17: Perceived addressability ratings for  1–17 of depression screening

## Code/software

Data were collected and managed using REDCap. Data preparation and statistical analyses were conducted using R 4.4.1. Data processing included reviewing the dataset for completeness and consistency, preparing variables for analysis, and summarizing stakeholder ratings of implementation barriers. The analyses included descriptive statistics and the comparison of stakeholders’ ratings of barrier importance, frequency, and addressability. Where applicable, correlation analyses and visualizations were used to examine relationships between ratings and support the relative prioritization of implementation barriers. The R script identifies the analytical procedures and packages used to process and analyse the dataset and generate the reported results and figures. Required packages and their functions are documented in the script.
## Access information

Other publicly accessible locations of the data:

* N/A

Data was derived from the following sources:

* N/A



## Human subjects data

The study received ethical approval from Kenyatta National Hospital-University of Nairobi (KNH-UoN) Ethics and Research Committee (P178/03/2024 [S1]). Before beginning of the workshop, participants received a detailed explanation of the study’s purpose, context and expected procedures. Stakeholders were informed that participation in the workshop was completely voluntary and opting not to participate would not have any repercussions. All participants provided written informed consent to participate in the study. Study identification codes were used in place of personal identifiers and no direct personal identifiers were included in the deposited dataset.
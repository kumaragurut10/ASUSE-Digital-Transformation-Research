# Bridging the Digital Divide: Digital Technology Adoption and Access to Institutional Credit Among India's Unincorporated Enterprises

## Overview

This repository contains a Python-based statistical analysis of digital technology adoption and financial inclusion among unincorporated enterprises in India, using microdata from the Annual Survey of Unincorporated Sector Enterprises (ASUSE) 2025.

The study examines the relationship between enterprise digital adoption, access to institutional credit, bank account ownership, and enterprise asset value. The analysis uses statistical methods to investigate how digital capabilities are associated with financial inclusion and enterprise characteristics.

## Research Objectives

1. To assess the extent of digital technology adoption among unincorporated enterprises in India.
2. To examine the association between digital adoption and access to institutional loans.
3. To investigate the relationship between digital adoption and bank account ownership.
4. To analyse differences in digital adoption across rural and urban enterprises.
5. To examine the association between digital adoption and enterprise asset value.
6. To assess the robustness of the statistical models using appropriate diagnostic procedures.

## Dataset

* Dataset: Annual Survey of Unincorporated Sector Enterprises (ASUSE) 2025
* Country: India
* Unit of analysis: Enterprise
* Data type: Secondary survey microdata
* Analysis environment: Python and Jupyter Notebook

The raw dataset is not included in this repository. Users must obtain the data through an authorised source and comply with the applicable access, licensing, confidentiality, and redistribution conditions.

## Digital Adoption Index

The analysis constructs a Digital Adoption Index (DAI) from nine binary indicators representing enterprise digital capabilities:

1. Computer use
2. Internet use
3. Web presence
4. Email use
5. Online sales
6. Online purchases
7. Internet banking
8. Local area network (LAN) availability
9. Online product delivery

Each indicator is coded as a binary variable. The index is calculated by summing the indicators, producing a score from 0 to 9. Higher scores indicate adoption of a greater number of digital capabilities.

The index is a composite measure of digital adoption. Its interpretation depends on the validity of the underlying indicators and the treatment of missing responses.

## Statistical Methods

The Jupyter Notebook contains the data preparation, statistical analysis, model estimation, diagnostic tests, and visualisations.

### 1. Descriptive Analysis

* Digital technology adoption rates
* Distribution of the Digital Adoption Index
* Mean digital adoption across rural and urban enterprises
* Bank account ownership and institutional loan access across digital adoption categories

### 2. Association Tests

* Chi-square tests of association
* Spearman rank correlation analysis

### 3. Regression Analysis

Three regression specifications are considered:

| Model   | Dependent variable                     | Statistical method                                                |
| ------- | -------------------------------------- | ----------------------------------------------------------------- |
| Model A | Outstanding institutional loan         | Binary logistic regression                                        |
| Model B | Bank account ownership                 | Binary logistic regression                                        |
| Model C | Log-transformed enterprise asset value | OLS regression with HC3 heteroskedasticity-robust standard errors |

The regression models examine the association between digital adoption and the respective outcomes, controlling for selected enterprise characteristics.

### 4. Model Diagnostics

* Variance Inflation Factor (VIF) for multicollinearity assessment
* Model fit statistics
* Statistical significance testing
* Confidence intervals and odds ratios for logistic regression

## Repository Structure

ASUSE-Digital-Transformation-Research/
│
├── README.md
└── DAI Workings.ipynb

The Jupyter Notebook contains the analysis code and saved outputs, including statistical tables, regression results, and figures. Separate result files are not required for the basic repository structure.

## Software and Libraries

The analysis uses Python and the following libraries, as applicable:

* pandas
* NumPy
* Matplotlib
* Seaborn
* SciPy
* statsmodels
* scikit-learn
* Jupyter Notebook

## Reproducibility

To reproduce the analysis:

1. Install Python and Jupyter Notebook.
2. Install the required Python libraries.
3. Obtain the ASUSE 2025 dataset through an authorised source.
4. Open DAI Workings.ipynb.
5. Update the dataset path to match the local environment.
6. Execute the notebook cells in the prescribed order.

The notebook should be saved after execution to preserve its displayed outputs on GitHub.

## Research Integrity and Interpretation

The study investigates statistical associations rather than establishing causal relationships. Results should be interpreted in light of the survey design, variable definitions, missing-data treatment, model assumptions, and potential unobserved confounding.

Where applicable, survey weights and the relevant sampling design should be incorporated when producing population-representative estimates and inferential statistics.

## Data Availability Statement

The raw ASUSE microdata are not redistributed through this repository. Access to the dataset is subject to the conditions imposed by the relevant data provider.

The repository provides the analytical workflow and saved computational outputs to support transparency and reproducibility, subject to the availability of the underlying data.

## Citation

If you use this repository in academic work, cite the repository using its final GitHub URL and access date.

A formal citation can be added after the associated research article is published.

## Disclaimer

This repository is intended for academic research and methodological transparency. The findings and interpretations are the responsibility of the researcher. The analyses do not necessarily represent the official views of the organisations responsible for collecting or publishing the underlying data.

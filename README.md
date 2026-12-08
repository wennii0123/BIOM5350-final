# BIOM5350-final
# Association Between Anti-Apoptotic Gene Expression and BCL2 Dependency in B-Cell Malignancies

**Author:** Wenni Cheng  
**Course:** BIOM 5350  
**Date:** December 2026

## Project Overview

This project investigates the association between the expression of three anti-apoptotic genes (BCL2, MCL1, and BCL2L1) and BCL2 genetic dependency in B-cell malignancy cell lines using publicly available DepMap data.

A DLBCL subgroup analysis is also performed to examine whether the associations observed in the overall cohort are consistent within a single disease type.

## Data Source

Cancer Dependency Map (DepMap):
https://depmap.org/portal/data_page/

The following datasets are used:

- CRISPRGeneEffect.csv
- CRISPRInferredCommonEssentials.csv
- Model.csv
- OmicsExpressionTPMLogp1HumanProteinCodingGenes.csv

The raw datasets are stored in the P00_Final_Project_Data folder in CoCalc and are not included in this GitHub repository.

## Analysis Workflow

1. Data loading and inspection
2. Data cleaning
3. Common essential gene check
4. Cohort selection
5. Data integration
6. Spearman correlation analysis
7. Benjamini-Hochberg correction
8. DLBCL subgroup analysis
9. Data visualization

## Repository Contents

- `analysis.ipynb`: Complete Python analysis notebook
- `figures/`: Final visualization
- `README.md`: Project overview and instructions
- `.gitignore`: Files excluded from Git tracking

## Reproducibility

The analysis is performed in CoCalc using Python.

Required Python libraries:

- pandas
- numpy
- scipy
- statsmodels
- matplotlib

To reproduce the results:

1. Make sure all four datasets are available in the P00_Final_Project_Data folder.
2. Open analysis.ipynb in CoCalc.
3. Restart the kernel and run all cells in order.

The final figure will be saved in the figures folder.

## Main Findings

BCL2 expression was negatively correlated with BCL2 gene-effect scores, while MCL1 expression was positively correlated with BCL2 gene-effect scores. Both associations remained statistically significant after multiple testing correction.

No significant correlation was observed for BCL2L1. The DLBCL subgroup showed consistent correlation directions for BCL2 and MCL1.

## Final Figure

![BCL2 dependency scatter plot](figures/BCL2_dependency_scatter.png)

## AI Use

This project was primarily human-led, with AI assistance for coding guidance, troubleshooting, and discussion of analytical approaches.

# Superaging
Title of manuscript "Superagers resist an age-related anteroposterior shift in intrinsic connectivity"

**Overview**

This repository contains the MATLAB code blocks used for the machine learning analysis described in the corresponding manuscript. The analysis aims to assess the potential of ROI-based degree centrality (DC) measures to distinguish superagers from typical older adults and to identify a characteristic topographical pattern of DC differences between groups.

**Methodology**

The machine learning pipeline comprises:

Repeated nested cross-validation: 100 repetitions with stratified 80% training and 20% held-out test sets and inner 5-fold cross-validation.

Hybrid feature selection: Wilcoxon rank-sum screening (p < 0.05), followed by sequential forward selection (SFS) using internal cross-validation.

Classification: Support vector machine (SVM) with a radial basis function (RBF) kernel and feature standardization.

Hyperparameter optimization: Grid search for box constraint (C) and kernel scale.

Performance evaluation: Accuracy, ROC-AUC, sensitivity and specificity.

All feature selection and model optimization steps are restricted to the respective training data to prevent information leakage from the outer test sets.

**Software Requirements**

MATLAB R2020b

Statistics and Machine Learning Toolbox

**Input Data**

The analysis requires a subject-by-ROI matrix containing average DC values, corresponding categorical group labels, ROI names and class definitions.

**Output**

The code records classification performance and selected ROIs across all 100 repetitions and saves the trained model and optimized hyperparameters from the final repetition.

**Reproducibility**

The repository provides the core machine learning code blocks. Neuroimaging preprocessing, DC computation and input data preparation are not included. Results may vary between runs due to randomized data partitioning.

**Citation**

If you use or adapt this code, please cite the corresponding manuscript.

**Full reference and DOI will be added upon publication.**

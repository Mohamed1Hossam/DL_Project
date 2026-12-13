# Diabetes Prediction Using Deep Learning

## Project Overview

This project focuses on predicting Type 2 Diabetes using Deep Learning techniques, specifically Feedforward Artificial Neural Networks (FFANN).

The main objective is to reproduce the model proposed in the research paper *"A Feedforward Artificial Neural Network Model for Classification and Detection of Type 2 Diabetes"* by Frimpong et al. (2021), evaluate its performance, and explore improvements to achieve better prediction results.

## Datasets

We used two datasets:

- **Pima Indians Diabetes Dataset:** Contains 768 patient records with 8 clinical features. This dataset was used in the original research paper.
- **CDC Diabetes Health Indicators (BRFSS 2015):** Contains 69,057 records after duplicate removal, with 21 health-related features.

## Methodology

The project follows these main steps:

1. Data loading and preprocessing.
2. Exploratory data analysis.
3. Splitting the data into training, validation, and testing sets.
4. Building and training a Feedforward Artificial Neural Network.
5. Applying improvements such as Dropout, L2 Regularization, and Early Stopping.
6. Evaluating and comparing model performance.

We also experimented with additional machine learning models and ensemble techniques to compare their performance.

## Technologies Used

- Python
- TensorFlow / Keras
- NumPy
- Pandas
- Matplotlib
- Scikit-learn
- Jupyter Notebook

## Results

The experiments showed that regularization and early stopping improved the model's generalization performance, particularly on the BRFSS dataset.

| Model | Test Accuracy |
|---|---:|
| Original Paper | 96.09% |
| Our Pima Replication | 69.48% |
| Enhanced Pima FFANN | 71.43% |
| BRFSS FFANN | 67.76% |
| Tuned BRFSS FFANN | 75.12% |
| BRFSS Baseline MLP | 75.01% |

## Research Paper

Frimpong, E. A., Oluwasanmi, A., Baagyere, E. Y., & Zhiguang, Q. (2021).

*A Feedforward Artificial Neural Network Model for Classification and Detection of Type 2 Diabetes.*

Journal of Physics: Conference Series, 1734, 012026.

[Read the Research Paper](https://doi.org/10.1088/1742-6596/1734/1/012026)

## Project Goal

The project demonstrates how Deep Learning can be applied to healthcare-related classification problems, while exploring model optimization, performance evaluation, and generalization on different datasets.

**Note:** This project is developed for academic and educational purposes and is not intended to replace professional medical diagnosis.
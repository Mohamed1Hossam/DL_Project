# Diabetes Prediction Using Deep Learning

## Project Overview

This project focuses on predicting Type 2 Diabetes using Deep Learning techniques, specifically Feedforward Artificial Neural Networks (FFANN).

The main objective is to reproduce the model proposed in the research paper *"A Feedforward Artificial Neural Network Model for Classification and Detection of Type 2 Diabetes"* by Frimpong et al. (2021), evaluate its performance, and explore improvements to achieve better prediction results.

Run the experiments with Jupyter Notebook; no separate application server or build step is required.

## Datasets

We used two datasets:

- **Pima Indians Diabetes Dataset:** Contains 768 patient records with 8 clinical features. This dataset was used in the original research paper.
- **CDC Diabetes Health Indicators (BRFSS 2015):** Contains 69,057 records after duplicate removal, with 21 health-related features.

The datasets are stored locally in the `Data` directory:

- `Data/pima-indians-diabetes.csv`
- `Data/diabetes_binary_5050split_health_indicators_BRFSS2015.csv`
  
Paper: https://iopscience.iop.org/article/10.1088/1742-6596/1734/1/012026/pdf

Dataset of paper: https://www.kaggle.com/datasets/kumargh/pimaindiansdiabetescsv

New Dataset: https://www.kaggle.com/datasets/alexteboul/diabetes-health-indicators-dataset

## Project Files

- `deepLearning.ipynb`: Reproduces the original Pima Indians FFANN experiment.
- `deepLearning_enhanced.ipynb`: Adds leak-free preprocessing and enhanced Pima model training.
- `deepLearning_enhanced_MODELS.ipynb`: Compares neural-network and traditional machine-learning models on Pima data.
- `diabetes_health_indicator_42.ipynb` through `diabetes_health_indicator_45.ipynb`: BRFSS dataset experiments.
- `DL_Report.pdf`: Project report.
- `Presentation.pptx`: Presentation slides.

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

## Requirements

- Python 3.9 through 3.11
- Jupyter Notebook or JupyterLab
- Internet access during initial package installation

## Installation

Open PowerShell in the repository directory and create a virtual environment:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name dl-project --display-name "DL Project"
```

If PowerShell prevents activation, allow scripts for the current PowerShell process:

```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.\.venv\Scripts\Activate.ps1
```

For macOS or Linux:

```bash
python3 -m venv .venv
source .venv/bin/activate
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name dl-project --display-name "DL Project"
```

## Running the Project

1. Start Jupyter from the repository root:

   ```powershell
   jupyter notebook
   ```

   Or, in the current repository directory:

   ```powershell
   jupyter lab
   ```

2. Open a notebook and select the **DL Project** kernel.
3. Confirm that the notebook working directory is the repository root. The BRFSS and enhanced Pima notebooks refer to files under `Data/`.
4. Use **Run All** or run the code cells sequentially from top to bottom.

Recommended starting points:

- `deepLearning_enhanced_MODELS.ipynb` for Pima data and model comparison
- `diabetes_health_indicator_45.ipynb` for the BRFSS experiment

Training can take several minutes, especially for the larger BRFSS dataset and cross-validation experiments. TensorFlow uses CPU by default in native Windows environments.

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

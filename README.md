# Login Attack Detection with KNN

A machine learning project that classifies login activity as **Normal** or **Attack** using the K-Nearest Neighbors algorithm.

## Workflow

1. Load and inspect the data
2. Visualize the two classes
3. Split into training (80%) and test (20%) sets, stratified
4. Scale features with `StandardScaler` inside a `Pipeline`
5. Choose K with 5-fold stratified cross-validation
6. Evaluate with accuracy, classification report and confusion matrix
7. Predict new login activity

## Dataset

`knn_cybersecurity.xlsx`: 450 samples, balanced (225 per class), no missing values.

| Column | Description |
| --- | --- |
| `Failed_logins_10min` | Failed login attempts in 10 minutes |
| `Distinct_IPs_10min` | Distinct IP addresses in 10 minutes |
| `Class` | `Normal` or `Attack` |

## Installation

```bash
pip install pandas numpy matplotlib seaborn scikit-learn openpyxl notebook
```

## Usage

Place the dataset next to the notebook, then run all cells:

```bash
jupyter notebook knn_cybersecurity_project.ipynb
```

## Limitations

This is an educational project. It uses only two features and should not be used as a real intrusion detection system.

## Tech Stack

Python, pandas, NumPy, scikit-learn, Matplotlib, Seaborn, Jupyter Notebook

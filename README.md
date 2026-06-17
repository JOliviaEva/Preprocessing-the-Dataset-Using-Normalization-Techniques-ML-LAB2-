# Preprocessing the Dataset Using Normalization Techniques (ML LAB 2)

## Overview

This lab demonstrates how to preprocess a dataset using various **normalization /
feature scaling techniques** commonly applied before training machine learning
models. Features measured on different scales can bias many algorithms, so
bringing them onto a common scale often improves model performance and
convergence.

## Objectives

- Load and inspect a raw dataset.
- Identify features that require scaling.
- Apply and compare different normalization techniques.
- Observe the effect of scaling on the data distribution.

## Normalization Techniques Covered

| Technique | Formula | Resulting Range | Use Case |
|-----------|---------|-----------------|----------|
| Min-Max Scaling | (x − min) / (max − min) | [0, 1] | When you need bounded values |
| Z-Score Standardization | (x − μ) / σ | mean 0, std 1 | When data is roughly Gaussian |
| Robust Scaling | (x − median) / IQR | varies | When data has outliers |
| MaxAbs Scaling | x / max(\|x\|) | [−1, 1] | For sparse data |

## Project Structure

```
.
├── README.md           # This file
├── data/               # Place your dataset here (e.g. data/dataset.csv)
└── notebooks/ or src/  # Your analysis notebook or scripts
```

## Getting Started

### Prerequisites

```bash
pip install pandas numpy scikit-learn matplotlib seaborn
```

### Usage

1. Add your dataset to the `data/` folder.
2. Open the notebook / run the script to apply the normalization techniques.
3. Compare the results across techniques.

## Tools & Libraries

- **pandas** — data loading and manipulation
- **numpy** — numerical operations
- **scikit-learn** — `MinMaxScaler`, `StandardScaler`, `RobustScaler`, `MaxAbsScaler`
- **matplotlib / seaborn** — visualizing distributions before and after scaling

## Author

JOliviaEva

## License

This project is for educational purposes (Machine Learning Lab 2).

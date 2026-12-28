# Laptop Price Predictor

A machine learning-based web application that estimates the price of a laptop from its hardware specifications. The project combines exploratory data analysis, feature engineering, regression model experimentation, and a Streamlit interface for interactive predictions.

## Overview

Laptop prices vary according to factors such as brand, processor, memory, display characteristics, graphics hardware, and operating system. This project uses a supervised regression workflow to learn relationships between these specifications and laptop prices.

The repository includes:
- A Jupyter notebook containing data exploration, preprocessing, feature engineering, and regression experiments.
- A Streamlit application for entering laptop specifications and generating a price estimate.
- A dataset used for model development.
- Serialized preprocessing/model and dataframe artifacts used by the application.

## Features

- Predict a laptop's price from selected specifications.
- Choose the laptop brand and product type.
- Specify RAM, weight, touchscreen support, IPS display, screen size, and resolution.
- Select CPU, HDD, SSD, GPU, and operating system options.
- Derive pixel density (PPI) from screen resolution and screen size.
- Apply the saved machine learning pipeline to the input and display the predicted price.

## Tech Stack

- **Python** — application and model development
- **Pandas, NumPy** — data manipulation and numerical operations
- **Matplotlib, Seaborn** — exploratory data visualization
- **Scikit-learn** — preprocessing, pipelines, regression models, and evaluation
- **XGBoost** — gradient-boosted regression experiments
- **Streamlit** — interactive web interface
- **Jupyter Notebook** — experimentation and analysis
- **uv** — Python dependency and environment management

## Repository Structure

```text
laptop-price-predictor/
├── main.py
├── price_predictor.ipynb
├── laptop_data.csv
├── pipe.pkl
├── df.pkl
├── pyproject.toml
├── uv.lock
├── .python-version
├── README.md
└── src/
    └── laptop_price_predictor/
        └── __init__.py
```

| File | Description |
|---|---|
| `main.py` | Streamlit application that collects laptop specifications and predicts price. |
| `price_predictor.ipynb` | Notebook for EDA, feature engineering, model experimentation, evaluation, and artifact creation. |
| `laptop_data.csv` | Dataset used for analysis and model development. It contains 1,303 rows and 12 columns, including the target `Price` and an index-like `Unnamed: 0` column. |
| `pipe.pkl` | Serialized fitted preprocessing and regression pipeline used for inference. |
| `df.pkl` | Serialized processed dataframe used to populate the application's selection options. |
| `pyproject.toml` | Project metadata and dependency declarations. |
| `uv.lock` | Locked dependency resolution for the uv environment. |

## Dataset and Preprocessing

The supplied CSV contains laptop attributes including:

- Company
- Laptop type
- Screen size and screen resolution
- CPU
- RAM
- Storage configuration
- GPU
- Operating system
- Weight
- Price (prediction target)

The notebook performs the following data preparation and feature engineering:

1. Removes the `Unnamed: 0` index-like column.
2. Removes the `GB` suffix from RAM and converts RAM to an integer.
3. Removes the `kg` suffix from weight and converts weight to a numeric value.
4. Extracts touchscreen and IPS-display indicators from screen-resolution text.
5. Extracts horizontal and vertical resolution and calculates pixel density (PPI).
6. Groups CPU descriptions into categories such as Intel Core i3, i5, i7, other Intel processors, and AMD processors.
7. Parses storage descriptions into HDD, SSD, Hybrid, and Flash Storage capacities. The notebook later removes the Hybrid and Flash Storage features.
8. Extracts GPU brand and excludes records identified as ARM GPU entries.
9. Groups operating systems into Windows, Mac, and Others/No OS/Linux.
10. Uses the logarithm of `Price` as the regression target.

The notebook also explores relationships between laptop specifications and price using bar plots, scatter plots, correlation analysis, and a correlation heatmap.

## Model Development

The notebook compares several regression approaches using a consistent preprocessing pipeline. Categorical variables are one-hot encoded using Scikit-learn's `ColumnTransformer` and `OneHotEncoder`; remaining features pass through the transformer.

The experiments include:

- Linear Regression
- Ridge Regression
- Lasso Regression
- K-Nearest Neighbors Regression
- Decision Tree Regression
- Support Vector Regression (RBF kernel)
- Random Forest Regression
- XGBoost Regression
- Extra Trees Regression
- AdaBoost Regression
- Gradient Boosting Regression
- Voting Regressor
- Stacking Regressor

### Evaluation

The notebook splits the data into training and test sets using `test_size=0.15` and `random_state=2`. It evaluates the regression experiments using:

- **R² Score** — measures the proportion of target variance explained by the model.
- **Mean Absolute Error (MAE)** — measures the average absolute prediction error.

The final pipeline saved by the notebook is a **Stacking Regressor** with Random Forest, Gradient Boosting, and XGBoost base estimators and a Ridge Regression final estimator. The notebook trains this pipeline on the log-transformed target and serializes it as `pipe.pkl`.

No numerical model-performance score is stated here because the repository's notebook does not provide a verified result to quote in this README.

## Installation

### Prerequisites

- Python compatible with the version specified in `.python-version` and `pyproject.toml`
- [uv](https://docs.astral.sh/uv/) installed

The current `pyproject.toml` declares `requires-python = ">=3.15"`.

### 1. Clone the repository

```bash
git clone https://github.com/SoumyaJain1407/laptop-price-predictor.git
cd laptop-price-predictor
```

### 2. Install dependencies

```bash
uv sync
```

This creates or updates the project environment using the dependencies and lockfile.

## Run the Application

Start the Streamlit application from the project root:

```bash
uv run streamlit run main.py
```

Streamlit will print a local URL in the terminal. Open that URL in your browser to use the application.

### Making a Prediction

1. Select the laptop brand and type.
2. Choose RAM and enter the laptop weight.
3. Select touchscreen and IPS-display options.
4. Choose the screen size and resolution.
5. Select the CPU, HDD, SSD, GPU, and operating system.
6. Click **Predict Price**.
7. The application calculates PPI, prepares the input in the saved pipeline's expected feature order, and displays the predicted price.

The application reverses the logarithmic target transformation using the exponential function before displaying the estimate.

## Run the Notebook

To explore the analysis and model-development workflow:

```bash
uv run jupyter notebook price_predictor.ipynb
```

Alternatively, open `price_predictor.ipynb` in an editor that supports Jupyter notebooks.

## Model Artifacts

The application expects these files in the repository root:

- `pipe.pkl`
- `df.pkl`

They are loaded by `main.py` when the application starts. Keep these files alongside `main.py` when running the app.

**Compatibility note:** Pickled Scikit-learn and XGBoost objects can depend on the library versions used when they were created. If loading the artifacts fails after installing dependencies, use compatible package versions or regenerate the artifacts by running the notebook in a compatible environment. Only load pickle files from sources you trust.

## Limitations

- Predictions are estimates based on patterns in the supplied dataset; they are not live market quotations.
- Prediction quality depends on the coverage and quality of the training data.
- The application offers predefined options for several hardware attributes, so its input choices are limited to those options.
- The repository does not document a live pricing API or automatic dataset refresh.

## Future Improvements

- Add model-performance results and visual comparisons to the notebook.
- Improve input validation and handling of unsupported hardware combinations.
- Add a clearer presentation of the prediction and its currency/units.
- Expand and periodically refresh the dataset.
- Add automated tests for preprocessing and prediction.
- Deploy the Streamlit application for public access.

## Author

**Soumya Jain**

- GitHub: [SoumyaJain1407](https://github.com/SoumyaJain1407)
- Repository: [laptop-price-predictor](https://github.com/SoumyaJain1407/laptop-price-predictor)

# Customer Churn Analysis

This repository contains a Jupyter Notebook for customer churn analysis using Apache Spark.

## Repository Contents

- `spark.ipynb` — exploratory analysis and churn modeling notebook.
- `customer_churn.csv` — customer dataset used for the analysis.

## Getting Started

1. Clone the repository:

   ```bash
   git clone https://github.com/patience9kyalo/churn.git
   cd churn
   ```

2. Install Jupyter and an Apache Spark-enabled environment, such as PySpark.

   ```bash
   pip install pyspark jupyter
   ```

3. Start Jupyter and open `spark.ipynb`:

   ```bash
   jupyter notebook
   ```

## Dataset

The `customer_churn.csv` file contains customer information used to explore and predict customer churn. The notebook should be the source of truth for the dataset columns, transformations, visualizations, and model details.

## Requirements

- Python 3
- Apache Spark / PySpark
- Jupyter Notebook

## Usage

Run the cells in `spark.ipynb` sequentially. Make sure the notebook can access `customer_churn.csv` from the repository root or update the input path in the data-loading cell if necessary.

## License

No license has been specified for this repository.

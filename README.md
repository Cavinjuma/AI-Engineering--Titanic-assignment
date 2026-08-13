# Titanic Data Analysis

This project analyzes the Titanic dataset using Python and Pandas. It answers the three required questions:

1. What was the overall survival rate?
2. What was the survival rate by passenger class (`Pclass`)?
3. Which feature had the most missing values?

## Dataset

The dataset is loaded directly from a public URL:

https://raw.githubusercontent.com/datasciencedojo/datasets/master/titanic.csv

## Requirements

* Python 3.10+
* pandas
* jupyter

Install dependencies:

```bash
pip install -r requirements.txt
```

Run the notebook:

```bash
jupyter notebook Titanic_Data_Analysis.ipynb
```

## Results

* Overall survival rate: **38.38%**
* Survival rate by passenger class:

  * First class: **62.96%**
  * Second class: **47.28%**
  * Third class: **24.24%**
* Feature with the most missing values: **Cabin**

# Customer Churn Prediction

## The question
Which customers are likely to churn and what can a model learn from earlier behaviour?

Retaining customers starts with understanding who might leave. The dataset contains aggregated telecom behaviour and later churn labels. This analysis compares a balanced logistic regression with a random forest using a stratified holdout and average precision. The data is historical and feature availability should be checked before use.

## Data
Source: https://archive.ics.uci.edu/dataset/563/iranian+churn+dataset

The original dataset is included in `data/`. Consult the source for the dataset description, terms, attribution and limitations. Historical records may not represent current conditions.

## Run the project
1. Create and activate a Python environment.
2. Install dependencies: `pip install -r requirements.txt`
3. Run `jupyter notebook` from this folder and open `analysis.ipynb`.
4. Run all cells in order.

## Methods and interpretation
The notebook documents preparation, analysis and evaluation. Results should be interpreted as observations or model estimates, not proof of causation. Check assumptions and limitations before using them for a real decision.

## Next steps
Review the outputs, document the findings in your own words, add screenshots, and explain the work and choices in an interview.

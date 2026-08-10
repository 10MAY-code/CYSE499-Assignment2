README.md
# CYSE 499 Assignment 2 - Sentiment Classification

This repository contains my Stage 1 implementation for Assignment 2.

The goal of this assignment is to classify movie reviews as:

- 0 = Negative
- 1 = Positive

## Final Model

The final model uses a combination of word-level and character-level TF-IDF features with a Logistic Regression classifier.

The training dataset contains 240 movie reviews:
- 180 positive reviews
- 60 negative reviews

Because the training data is small and imbalanced, I used class weighting to give additional importance to the negative class. The final Logistic Regression model uses a negative-to-positive class weight of 4:1.

The final model was trained on all 240 examples in `train.csv`. The public test set was used only for evaluation and was not used for training.

## Public Test Results

The final model achieved an accuracy of **67.0%** on the 400 public test reviews.

Confusion matrix:

```text
[[ 82 118]
 [ 14 186]]
```

## Repository Files

- `stage1_notebook.ipynb` - model development, training, and evaluation
- `README.md` - instructions and model information
- `requirements.txt` - required Python packages
- `model_checkpoint/` - saved final model files
- `public_test_predictions.csv` - predictions for the public test set

## Model Checkpoint

The `model_checkpoint/` folder contains:

- `tfidf_features.joblib`
- `logistic_regression.joblib`

These files can be loaded to reproduce predictions without retraining the model.

## Installation

Install the required packages with:

```bash
python -m pip install -r requirements.txt
```

## Running the Notebook

Open `stage1_notebook.ipynb` in VS Code or Jupyter Notebook and run the cells from top to bottom.

The notebook contains the model development process, handling of the imbalanced training data, training techniques, public test evaluation, confusion matrix, and final model checkpoint.

## Prediction File

`public_test_predictions.csv` contains exactly two columns:

```text
id,predicted_label
```

where `predicted_label` is either 0 or 1.
>>>>>>> c012bf3 (Complete Stage 1 sentiment classification model)

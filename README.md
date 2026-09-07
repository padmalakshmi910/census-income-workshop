# census-income-workshop
PyTorch binary classification model for Census Income dataset
# Census Income Classification using PyTorch

## Overview

This project uses the Census Income Dataset to build a binary classification model using PyTorch.

The model predicts whether an individual's annual income is:

* <= $50K
* > $50K

## Dataset

The dataset contains 30,000 records.

Dataset link:

https://drive.google.com/file/d/1ay5vOv2YiOwjKIWnXFT6sptW0gqew0oa/view?usp=sharing

## Model

A PyTorch TabularModel is used with:

* Categorical feature embeddings
* Batch normalization for continuous features
* One hidden layer with 50 neurons
* Dropout with p = 0.4
* CrossEntropyLoss
* Adam optimizer
* Learning rate = 0.001
* 300 training epochs

## Dataset Split

* Training data: 25,000 records
* Testing data: 5,000 records

## Files

```text
notebooks/census_income_workshop.ipynb
requirements.txt
README.md
```

## Requirements

Install the required libraries using:

```bash
pip install -r requirements.txt
```

## Running the Notebook

Open the notebook:

```text
notebooks/census_income_workshop.ipynb
```

Run the cells in order to prepare the data, train the model, and evaluate the results.

## Results

The notebook contains the training process and final test loss and accuracy.

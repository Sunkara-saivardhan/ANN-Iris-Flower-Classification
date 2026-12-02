# ANN Iris Flower Classification

A TensorFlow/Keras notebook that maps four flower measurements to one of three Iris species.

## Problem

Classify Iris flowers as setosa, versicolor, or virginica using sepal and petal length and width.

## Tech stack

Python, Jupyter, TensorFlow/Keras, pandas, NumPy, scikit-learn, Matplotlib, seaborn

## Features

Encode species labels, prepare the features, and train a multiclass neural network.

## Approach

The workflow uses the Iris dataset of 150 samples and four features. See the notebook for training and evaluation.

## Run locally

Clone the repository and create a virtual environment.

```bash
git clone https://github.com/Sunkara-saivardhan/ANN-Iris-Flower-Classification.git
cd ANN-Iris-Flower-Classification
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt jupyterlab
python -m jupyterlab
```

Open `ANN.ipynb`. Supply `iris.csv` separately. The data-loading cell expects `/content/iris.csv` for Colab. For local execution, point the cell in your working copy at your CSV and run the cells in order.

## Project structure

`ANN.ipynb` contains data preparation and training. `requirements.txt` lists the project dependencies.

## Screenshot

<!-- Add a screenshot in docs/ or assets/ and link it here. -->

_Model evaluation or species comparison plot to be added._

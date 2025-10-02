# Keras Neural Networks Exercises

This repository contains Jupyter notebooks for learning Keras to build Neural Networks.

## Environment Setup

First, make sure you have conda installed, then create the environment:

```bash
conda create -n keras_env python=3.9 pandas numpy jupyter tensorflow keras
conda activate keras_env
```

## Notebooks

1. **Notebook_ex01.ipynb** - Sequential API: Learn to call the Sequential object
2. **Notebook_ex02.ipynb** - Dense Layers: Create layers of neurons with specified parameters
3. **Notebook_ex03.ipynb** - Architecture: Combine layers to create a neural network for regression
4. **Notebook_ex04.ipynb** - Optimization: Train the neural network with breast cancer dataset

## Running the Notebooks

To run the notebooks:

```bash
conda activate keras_env
jupyter notebook
```

Then open the notebook of your choice in the browser.

## Exercise Overview

The exercises cover:
- Setting up the Python work environment with required libraries
- Using the Sequential API to create models layer-by-layer
- Creating Dense layers with specific parameters
- Building neural network architecture for regression
- Training neural networks with compilation and fitting steps
- Using real-world datasets and preprocessing techniques
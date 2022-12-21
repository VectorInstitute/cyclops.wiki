# Design document

## Introduction
Welcome to the cyclops design document! In this document, we describe the design of the components and APIs of cyclops. This is a live document, and will be updated as the design and interfaces change.


## Evaluate API

### Overview
As part of the CyclOps framework, the evaluation package will provide data and model analysis tools that will allow users (machine learning engineers and data scientists) to evaluate their machine learning models on different data slices rigorously. The goal of the package is to provide an evaluation tool for health use cases, which has similar functionality as the [TensorFlow model analysis library](https://www.tensorflow.org/tfx/model_analysis/get_started) and has the following features:

* A suite of common evaluation metrics for machine learning models, including drift detection metrics and fairness/bias indicators (and the ability to define custom metrics).
* The functionality for computing (and comparing) metrics on different slices of data (including the capacity for full-pass computation on large datasets and computing confidence intervals).
* Tools for validating one or more candidate models against one or more baseline models.
* Tools for visualizing metrics for a more in-depth analysis of model performance.

### Workflow
The user defines the following:
* Data source (or data loading function).
* [Optional] Data processing function to prepare the data for evaluation (e.g. normalizing numerical features).
* [Optional] (PyTorch or sklearn) trained model configuration.
* Evaluation metrics to compute.
* [Optional] Features or values for slicing the data.
* Configurations for visualizing the results.

The evaluation workflow is as follows:
1. Ingest the data from the data source.
2. [Optional] Apply the data processing function to prepare the data for inference (feature handling/extraction). Keep the raw data.
3. [Optional] Run the data through the model to generate predictions.
4. Compute the evaluation metrics on data slices and cache the results.
5. Generate visualizations of the model performance.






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


### Components
* Evaluate package
* Metrics

This package includes functions and classes for computing metrics given arrays of targets and predictions.

#### Specifications
* The style for this package will mirror the [torchmetrics API](https://torchmetrics.readthedocs.io/en/stable/pages/implement.html#contributing-your-metric-to-torchmetrics) by extending sklearn.metrics functions such that (1) metrics can be computed with predictions in the form of logits and probabilities, including the ability to threshold the scores and select the top k scores (2) metrics can be accumulated over several batches. 
* Following the torchmetrics style, this package will include a ‘functional’ subpackage where sklearn.metrics functions will be wrapped together with logic that supports (1). Each of the functions will be wrapped in a class, inheriting from a base class which provides a template for accumulating metric states over batches.
* The metrics will only accept numerical targets and predictions as input. This means that the data must be transformed to numerical format prior to using the metrics.
* Multidimensional inputs (more than 2 dimensions) are currently not supported.

#### Supported metrics
- Classification
- Precision
- Recall
- Specificity
- Fbeta (and F1) score
- Accuracy
- AUROC
- ROC
- Confusion matrix

#### Issues
* Support for distributed evaluation.
* Data handling
* Currently, data is mainly handled through the process API. Data can be ingested either using the query API or the cyclops.utils.file module, which includes functions for loading and saving CSV, parquet, pickle and npy files.
* The process API provides data containers and functions that can be used to prepare the data for modeling and inference. 
* Non-tabular data (predominantly image data) is currently handled via a torch.utils.data.Dataset object.
* Supporting large datasets
* Standardizing columns for computing metrics
* Handling both continuous and retrospective data.
* Handling non-tabular datasets.

Evaluator
The evaluator package 
Specification
Input: data, model, metrics, slice configuration
Output: metric values






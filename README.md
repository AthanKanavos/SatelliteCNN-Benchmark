# SatelliteCNN-Benchmark

Research repository accompanying the manuscript **Architectural Design and Performance Trade-Offs in CNN-Based Satellite Image Classification**, prepared for submission to *Electronics* (MDPI).

**Authors:** Athanasios Kanavos, Konstantinos Ioannou and Theofanis Aravanis

Cybersecurity, Hardware, AI and Networks Lab (CHAIN Lab), Department of Digital Systems, University of the Peloponnese, Sparta, Greece.

## Overview

The study investigates six custom CNN architectures and three standard deep learning architectures, with an additional MobileNetV2 batch normalization diagnostic. The experimental framework examines classification performance, architectural design, training stability, and computational efficiency across five fixed training seeds, comprising 50 experimental runs.

## Repository Structure

| Directory / File | Description |
| --- | --- |
| [notebooks/](notebooks/) | Complete experimental pipeline and model implementations |
| [results/](results/) | Experimental outputs and aggregated performance metrics |
| [requirements.txt](requirements.txt) | Software dependencies and package versions |

## Evaluated Architectures

### Custom CNN Architectures

- PlainCNN
- GAP-CNN
- ResidualCNN
- ResidualGAP-CNN
- SingleScaleCNN
- MultiScaleCNN

### Comparative Architectures

- MobileNetV2
- ResNet50
- EfficientNetB0

MobileNetV2-BN0.90 is evaluated separately as a batch normalization diagnostic.

## Dataset

The experiments utilize the [Satellite Image Classification dataset](https://www.kaggle.com/datasets/mahmoudreda55/satellite-image-classification), comprising 5,631 images distributed across four categories: Cloudy, Desert, Green Area, and Water.

The dataset was partitioned into training (3,941 images), validation (845 images), and test (845 images) subsets using visual similarity grouping to reduce the risk of duplicate-related data leakage.

## Experimental Evaluation

The evaluation framework incorporates:

- Accuracy, macro-precision, macro-recall, and macro-F1
- Matthews correlation coefficient (MCC)
- Macro-averaged ROC-AUC
- Brier score and expected calibration error (ECE)
- Per-class performance and confusion matrices
- Architectural ablation analysis
- Paired visual-group bootstrap confidence intervals
- Model parameters, MACs, and estimated FLOPs
- Training time, inference latency, and throughput
- Performance–efficiency Pareto analysis

Results are summarized using the mean and sample standard deviation across five training seeds. Bootstrap intervals are conditional on these seeds. FLOPs are estimated as twice the convolutional and dense MAC count, excluding other operations.

## Reproducibility

The provided [Jupyter notebook](notebooks/Satellite_Electronics_Final_Kaggle.ipynb) contains the complete experimental pipeline, including data preprocessing, dataset partitioning, model implementation, training, performance evaluation, and computational efficiency analysis.

The experiments were implemented using Python 3.13.16 and TensorFlow 2.21.0 in a GPU-enabled Kaggle environment with Tesla T4 hardware.

The software dependencies are specified in `requirements.txt`. The notebook uses Kaggle-specific filesystem paths, which should be adapted when executing in alternative environments.

## Experimental Results

The results directory contains:

- [benchmark_summary.csv](results/benchmark_summary.csv): Aggregated classification and computational efficiency metrics.
- [satellite_electronics_results.zip](results/satellite_electronics_results.zip): Detailed experimental outputs, including individual training runs, predictions, learning curves, dataset partitions, statistical analyses, and computational benchmarks.

The evaluation is exploratory because the source dataset was previously inspected. Visual similarity grouping reduces potential duplicate-related leakage but does not establish geographic independence between dataset partitions.

## Data Availability

The dataset is publicly available through Kaggle. The experimental code and numerical results supporting the study are provided in this repository. The dataset and trained model checkpoints are not redistributed here.

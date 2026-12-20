
# SatelliteCNN-Benchmark

A comparative evaluation of convolutional neural network architectures for four-class satellite image classification. The study investigates six custom CNN architectures, three standard deep learning architectures, and an additional batch normalization configuration of MobileNetV2.

The experimental framework examines classification performance, architectural design, training stability, and computational efficiency across five independent training seeds, comprising 50 experimental runs.

## Repository Structure

| Directory / File | Description |
| --- | --- |
| `notebooks/` | Complete experimental pipeline and model implementations |
| `results/` | Experimental outputs and aggregated performance metrics |
| `requirements.txt` | Software dependencies and package versions |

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
- MobileNetV2-BN0.90 (batch normalization diagnostic)

## Dataset

The experiments utilize the [Satellite Image Classification dataset](https://www.kaggle.com/datasets/mahmoudreda55/satellite-image-classification), comprising 5,631 images distributed across four categories:

- Cloudy
- Desert
- Green Area
- Water

The dataset was partitioned into training (3,941 images), validation (845 images), and test (845 images) subsets using visual similarity grouping to reduce the risk of data leakage.

## Experimental Evaluation

The evaluation framework incorporates:

- Accuracy, macro-precision, macro-recall, and macro-F1
- Matthews correlation coefficient (MCC)
- Macro-averaged ROC-AUC
- Brier score and expected calibration error (ECE)
- Per-class performance and confusion matrices
- Architectural ablation analysis
- Paired group-bootstrap confidence intervals
- Model parameters, MACs, and estimated FLOPs
- Training time, inference latency, and throughput
- Performance–efficiency Pareto analysis

Results are reported across five training seeds using means and sample standard deviations.

## Reproducibility

The provided Jupyter notebook contains the complete experimental pipeline, including data preprocessing, dataset partitioning, model implementation, training, performance evaluation, and computational efficiency analysis.

The experiments were implemented using Python 3.13.16 and TensorFlow 2.21.0 in a GPU-enabled Kaggle environment with Tesla T4 hardware.

The software dependencies are specified in `requirements.txt`. The notebook uses Kaggle-specific filesystem paths, which should be adapted when executing in alternative environments.

## Experimental Results

The `results/` directory contains:

- `benchmark_summary.csv`: Aggregated classification and computational efficiency metrics.
- `satellite_electronics_results.zip`: Detailed experimental outputs, including individual training runs, predictions, learning curves, dataset partitions, statistical analyses, and computational benchmarks.

The evaluation is exploratory. Visual similarity grouping reduces potential duplicate-related leakage but does not establish geographic independence between dataset partitions.

## Data Availability

The dataset is publicly available through Kaggle. All experimental code and numerical results supporting the study are provided in this repository.

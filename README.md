# MONAI-Based Brain Tumor Segmentation System

## Project Overview

This repository contains the final implementation of a graduate software engineering capstone project focused on automated brain tumor segmentation from three-dimensional magnetic resonance imaging (MRI) data.

The system uses the Medical Open Network for AI (MONAI) framework and a 3D U-Net architecture to implement an end-to-end medical image segmentation workflow. The project demonstrates the integration of software engineering principles with deep learning techniques for medical image analysis.

The implemented workflow supports MRI data ingestion, validation, preprocessing, augmentation, model training, validation, inference, quantitative evaluation, checkpoint management, segmentation visualization, and output generation.

The project uses data from the Brain Tumor Segmentation (BraTS) dataset and was developed and tested in a CPU-based development environment.

---

## Project Objectives

The primary objectives of the project are to:

- Develop a reproducible brain tumor segmentation workflow using MONAI.
- Load and validate 3D BraTS MRI data.
- Apply preprocessing and data augmentation to medical image volumes.
- Implement a MONAI 3D U-Net segmentation model.
- Train and validate the model within a CPU-constrained environment.
- Generate automated brain tumor segmentation predictions.
- Evaluate segmentation performance using quantitative metrics.
- Save model checkpoints and evaluation outputs.
- Generate visualization outputs for review.
- Apply structured software engineering practices throughout requirements analysis, design, implementation, testing, documentation, and maintenance planning.

---

## System Workflow

The implementation follows the general processing sequence below:

1. Environment setup and dependency initialization
2. Dataset configuration and case selection
3. BraTS MRI data loading and validation
4. Preprocessing and intensity normalization
5. Training data augmentation
6. Training and validation dataset preparation
7. CPU device configuration
8. MONAI 3D U-Net model initialization
9. Model training and validation
10. Model checkpoint management
11. Inference on validation data
12. Dice and Intersection over Union (IoU) evaluation
13. Segmentation visualization
14. Output and evaluation result generation

The notebook is organized into documented execution stages so that the complete workflow can be reviewed and reproduced sequentially.

---

## Technology Stack

The project uses the following primary technologies:

- Python
- Jupyter Notebook
- MONAI
- PyTorch
- NumPy
- NiBabel
- Matplotlib
- Git
- GitHub
- Conda environment management

The implementation was developed and evaluated using a CPU-based environment. GPU acceleration may be used in future development but is not required to review the current implementation.

---

## Repository Contents

### `MONAI_BrainTumorSegmentation_Milestone5_Final.ipynb`

The primary implementation notebook containing the complete MONAI-based segmentation workflow.

The notebook includes:

- environment initialization
- dataset configuration
- MRI data validation
- preprocessing
- augmentation
- training and validation configuration
- MONAI 3D U-Net initialization
- training and validation loops
- model checkpoint management
- inference
- Dice coefficient evaluation
- Intersection over Union evaluation
- segmentation visualization
- output generation

### `README.md`

Provides an overview of the project, repository structure, setup requirements, execution workflow, evaluation approach, limitations, and future development opportunities.

### `requirements.txt`

Documents the primary Python package dependencies required to reproduce the project environment.

### `.gitignore`

Defines local files and directories that should not be committed to version control, including environment-specific files, cache directories, datasets, model checkpoints, and generated outputs where applicable.

---

## Dataset

The project uses MRI data from the Brain Tumor Segmentation (BraTS) dataset.

The dataset is not distributed through this repository. Users must obtain appropriate access to the dataset separately and configure the local dataset path in the notebook before execution.

The implementation uses a selected subset of cases for development and evaluation because of the computational limitations of the CPU-based project environment.

Dataset configuration includes:

- case discovery
- file-path construction
- image and label validation
- training and validation split configuration
- preprocessing pipeline assignment

The project uses de-identified research data and does not store patient-identifying information in generated segmentation masks, evaluation outputs, experiment records, or project documentation.

---

## Environment Setup

A Python environment with the required dependencies must be configured before executing the notebook.

A Conda environment may be created and activated before installing the project dependencies.

Example:

conda create -n monai-env python=3.10
conda activate monai-env

Install the required packages using:

pip install -r requirements.txt

The notebook should then be opened in a compatible Jupyter Notebook environment.

---

## Dataset Configuration

Before running the complete workflow, update the dataset path in the notebook so that it points to the local BraTS dataset directory.

Example:

base_dir = r"path_to_your_BraTS_dataset"

The dataset itself is intentionally excluded from the repository.

Users should verify that the expected MRI volumes and segmentation label files are present before beginning preprocessing or model execution.

---

## Model Architecture

The segmentation model is based on a MONAI 3D U-Net architecture.

The model processes volumetric MRI data and produces segmentation predictions representing tumor regions. The implementation is configured for execution within the available CPU-based development environment.

The architecture follows an encoder-decoder structure with skip connections that preserve spatial information while learning hierarchical imaging features.

The model configuration is documented directly in the implementation notebook.

---

## Training and Validation

The implementation includes a structured training and validation workflow.

Training functionality includes:

- optimizer configuration
- loss calculation
- forward propagation
- backward propagation
- model parameter updates
- epoch-level monitoring
- validation evaluation
- checkpoint saving
- early-stopping logic where configured

Because the project was developed in a CPU-only environment, the number of training cases and training duration were constrained to support practical execution within the available computational resources.

The current model results should therefore be interpreted as evidence of a functioning end-to-end segmentation and evaluation pipeline rather than as evidence of clinical readiness.

---

## Evaluation Metrics

The implementation evaluates segmentation performance using:

### Dice Coefficient

The Dice coefficient measures spatial overlap between the predicted segmentation and the reference segmentation.

Higher Dice values indicate greater overlap between predicted and reference tumor regions.

### Intersection over Union (IoU)

IoU measures the intersection between the predicted and reference segmentation regions relative to their combined area.

The metrics are used to document current model performance and support future comparison following additional training and optimization.

---

## Testing and Validation

The project was evaluated through multiple levels of software testing, including:

- requirements-based testing
- functional testing
- integration testing
- system testing
- input validation
- workflow execution testing
- checkpoint verification
- output verification

Testing demonstrated successful execution of the primary software workflow, including data ingestion, preprocessing, model execution, evaluation, visualization, and output generation.

The project also documents known technical issues, implementation risks, corrective actions, and remaining limitations.

---

## Reproducibility

The project supports reproducibility through:

- documented dependencies
- controlled dataset configuration
- documented training and validation procedures
- standardized preprocessing operations
- version-controlled source code
- model checkpoint management
- documented evaluation metrics
- structured notebook execution stages

Results may vary across hardware environments, package versions, dataset selections, random initialization states, and training configurations.

---

## Current Limitations

The primary limitations of the current implementation include:

- CPU-only model training and inference
- limited computational resources
- restricted development dataset size
- limited training duration
- underfitting observed during model evaluation
- limited segmentation accuracy
- absence of large-scale GPU-based validation
- no clinical deployment or clinical validation

These limitations primarily affect model performance and the scale of experimentation rather than the implementation of the core software workflow.

---

## Future Improvements

Future development may include:

- GPU-enabled model training
- expanded BraTS dataset utilization
- longer training cycles
- hyperparameter optimization
- patch-based training optimization
- expanded augmentation strategies
- improved segmentation accuracy
- automated regression testing
- additional model performance monitoring
- broader scalability evaluation
- enhanced recovery testing
- comparison with alternative segmentation architectures
- investigation of clinical integration requirements

---

## Project Status

The capstone implementation is complete as a software engineering prototype.

The project successfully demonstrates:

- a structured medical image processing pipeline
- MONAI-based 3D U-Net implementation
- model training and validation
- automated segmentation inference
- quantitative performance evaluation
- segmentation visualization
- checkpoint management
- software testing
- requirements traceability
- technical documentation
- risk management
- maintenance and support planning

The repository provides a baseline for continued experimentation, optimization, expanded validation, and future development.

---

## Academic and Research Use

This project was developed as a graduate software engineering capstone and is intended for academic and research purposes.

The system is not a clinically validated medical device and should not be used for patient diagnosis, treatment planning, or clinical decision-making.

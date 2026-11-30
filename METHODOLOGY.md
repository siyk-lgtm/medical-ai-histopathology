# Methodology

## 1. Study Design

This project used an experimental machine-learning approach to develop and evaluate a convolutional neural network (CNN) for binary classification of histopathological image patches.

The PatchCamelyon (PCam) dataset was used to train, validate, and independently test the model.

The task was patch-level classification into:
- Negative: no tumour detected in the labelled central region.
- Positive: tumour tissue present in the labelled central region.

This was an educational and computational research experiment, not a clinical diagnostic study.

## 2. Dataset

### 2.1 Dataset source

The PatchCamelyon dataset was used for model development.

Dataset repository: https://github.com/basveeling/pcam

### 2.2 Dataset characteristics

- Image dimensions: 96 × 96 pixels.
- Colour channels: 3 (RGB).
- Image format: HDF5.
- Classification: binary.
- Total images: 327,680.

### 2.3 Dataset split

| Split | Number of images |
|---|---:|
| Training | 262,144 |
| Validation | 32,768 |
| Test | 32,768 |
| Total | 327,680 |

The training split was used for parameter optimization. The validation split was used for model selection and threshold exploration. The test split was reserved for independent final evaluation.

### 2.4 Label definition

PCam labels are based on tumour presence in the central 32 × 32 pixel region of each 96 × 96 image patch.

A positive label does not imply that every pixel in the patch contains tumour.

## 3. Computing Environment

The experiment was conducted using Google Colab with an NVIDIA Tesla T4 GPU.

| Component | Version or specification |
|---|---|
| Python | 3.13.16 |
| PyTorch | 2.14.1+cu130 |
| NumPy | 2.4.6 |
| Pandas | 2.2.3 |
| Scikit-learn | 1.6.1 |
| h5py | 3.14.0 |
| GPU | NVIDIA Tesla T4 |
| CUDA | 13.0 |

## 4. Data Preparation

### 4.1 Data loading

The dataset was stored in HDF5 files and accessed through a custom PyTorch Dataset implementation.

A lazy-loading approach was used to avoid loading the entire dataset into memory.

The dataset class opened the relevant HDF5 file when required and retrieved image samples as needed.

### 4.2 Image preprocessing

The following preprocessing operations were applied:

1. Read the RGB image from the HDF5 dataset.
2. Convert image values from unsigned 8-bit integers to floating-point values.
3. Normalize pixel intensities by dividing by 255.
4. Rearrange image dimensions from height-width-channel to channel-height-width.
5. Convert labels to integer class indices.

The resulting image tensor had dimensions:

`[3, 96, 96]`

No explicit data augmentation was identified in the audited training pipeline.

### 4.3 Data loading configuration

| Parameter | Configuration |
|---|---|
| Batch size | 128 |
| Number of workers | 2 |
| Pin memory | Enabled |
| Persistent workers | Enabled |
| Training shuffle | Enabled |
| Validation/test shuffle | Disabled |

## 5. Model Architecture

A custom CNN was implemented using PyTorch.

The architecture consisted of three convolutional blocks followed by a classification head.

### 5.1 Convolutional feature extractor

**Block 1**
- Input channels: 3
- Output channels: 32
- Convolution kernel: 3 × 3
- Padding: 1
- Activation: ReLU
- Max pooling: 2 × 2

**Block 2**
- Input channels: 32
- Output channels: 64
- Convolution kernel: 3 × 3
- Padding: 1
- Activation: ReLU
- Max pooling: 2 × 2

**Block 3**
- Input channels: 64
- Output channels: 128
- Convolution kernel: 3 × 3
- Padding: 1
- Activation: ReLU
- Max pooling: 2 × 2

### 5.2 Classification head

The extracted feature maps were processed using:

1. Adaptive average pooling.
2. Flattening.
3. Dropout with probability 0.30.
4. Fully connected layer producing two class logits.

The model contained approximately 93,506 trainable parameters.

## 6. Model Training

### 6.1 Training configuration

| Parameter | Value |
|---|---|
| Optimizer | AdamW |
| Learning rate | 0.001 |
| Weight decay | 0.0001 |
| Loss function | CrossEntropyLoss |
| Batch size | 128 |
| Number of epochs | 5 |
| Learning-rate scheduler | ReduceLROnPlateau |
| Scheduler factor | 0.5 |
| Scheduler patience | 1 |
| Early stopping patience | 2 |
| Mixed precision | FP16 autocast with gradient scaling |
| Random seed | 2026 |

### 6.2 Training procedure

The model was initialized with the training-stage random seed set to 2026.

Training was performed using the complete training split.

For each epoch:

1. The model processed training batches.
2. The cross-entropy loss was calculated.
3. Gradients were computed through backpropagation.
4. The AdamW optimizer updated model parameters.
5. Validation was performed after the training epoch.
6. Validation loss and classification metrics were recorded.
7. The learning-rate scheduler monitored validation loss.

The checkpoint with the lowest validation loss was selected as the best model.

The selected checkpoint corresponded to epoch 5.

## 7. Model Selection and Validation

The validation split contained 32,768 images.

The model was evaluated using:
- Accuracy
- Sensitivity
- Specificity
- Precision
- F1 score
- AUROC
- Confusion matrix

The full-training model achieved the following validation results at threshold 0.50:

| Metric | Validation result |
|---|---:|
| Accuracy | 86.00% |
| Sensitivity | 83.93% |
| Specificity | 88.07% |
| Precision | 87.54% |
| F1 score | 85.69% |
| AUROC | 93.58% |

## 8. Threshold Analysis

Threshold analysis was conducted using validation predictions.

The threshold was varied from 0.05 to 0.95 in increments of 0.005.

A threshold of 0.595 was identified as the highest threshold achieving at least 80% sensitivity on the validation set.

This threshold was retained as a secondary exploratory operating point.

The primary reported threshold remained 0.50.

## 9. Independent Test Evaluation

After model selection, the selected checkpoint was evaluated on the untouched test split containing 32,768 images.

The test set was not used for model training or threshold selection.

### 9.1 Primary threshold: 0.50

| Metric | Test result |
|---|---:|
| Accuracy | 82.43% |
| Sensitivity | 77.19% |
| Specificity | 87.68% |
| Precision | 86.22% |
| F1 score | 81.45% |
| AUROC | 89.64% |

### 9.2 Secondary threshold: 0.595

At the exploratory threshold of 0.595, the independent test performance was:

| Metric | Test result |
|---|---:|
| Accuracy | 82.03% |
| Sensitivity | 73.60% |
| Specificity | 90.45% |
| Precision | 88.50% |
| F1 score | 80.36% |
| AUROC | 89.64% |

The validation sensitivity target did not generalize to the independent test set.

## 10. Statistical Analysis

Stratified bootstrap resampling was used to estimate 95% percentile confidence intervals for the independent test metrics.

- Number of bootstrap iterations: 2,000.
- Random seed: 42.
- Resampling: performed separately within positive and negative classes.
- Confidence interval: 95%.

The analysis quantified patch-level sampling uncertainty.

Patient-level clustering and external-site variation were not modelled.

## 11. Explainability Analysis

Gradient-weighted Class Activation Mapping (Grad-CAM) was used to generate qualitative visual explanations.

The target layer was the final convolutional feature block after its ReLU activation.

The positive-class score was used for gradient calculation.

Four representative validation examples were examined:
- True positive.
- False negative.
- True negative.
- False positive.

The resulting heatmaps were overlaid on the corresponding input images.

Grad-CAM was used only for qualitative inspection. It was not treated as proof of biological localization or model reliability.

## 12. Stored Research Artifacts

The following artifacts were retained in the project backup:

- `best_full_training_cnn.pt`
- `training_history.json`
- `model_comparison_validation.json`
- `model_comparison_validation_predictions.npz`
- `full_model_threshold_analysis.csv`
- `full_model_threshold_decision.json`
- `independent_test_results.json`
- `independent_test_results.csv`
- `independent_test_predictions.npz`
- `test_metrics_bootstrap_95CI.csv`
- `final_model_gradcam_validation.png`
- `final_positive_class_gradcam_validation.png`

## 13. Methodological Limitations

1. Only one public dataset was used.
2. No external institutional validation was performed.
3. No patient-level evaluation was conducted.
4. No explicit data augmentation was identified.
5. Training was limited to five epochs.
6. The architecture was a relatively small custom CNN.
7. Complete deterministic reproducibility was not established.
8. Grad-CAM findings were qualitative.
9. The model was not evaluated in a clinical workflow.

## 14. Research and Clinical Disclaimer

This experiment represents an educational machine-learning research prototype.

The reported performance applies to the evaluated PCam test split and must not be interpreted as clinical diagnostic accuracy.

The model is not intended for patient diagnosis, screening, treatment planning, or clinical decision-making.

## 15. References

1. Veeling BS, et al. Rotation Equivariant CNNs for Digital Pathology. MICCAI. 2018:210–218. doi:10.1007/978-3-030-00934-2_24.
2. Ehteshami Bejnordi B, et al. Diagnostic Assessment of Deep Learning Algorithms for Detection of Lymph Node Metastases in Women With Breast Cancer. JAMA. 2017;318(22):2199–2210. doi:10.1001/jama.2017.14585.
3. Selvaraju RR, et al. Grad-CAM: Visual Explanations from Deep Networks via Gradient-Based Localization. ICCV. 2017:618–626.

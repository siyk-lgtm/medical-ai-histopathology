# Model Card: Histopathology CNN

## 1. Model Overview

| Field | Description |
|---|---|
| Model name | Histopathology CNN |
| Project | Medical AI – Histopathology |
| Model type | Convolutional Neural Network |
| Framework | PyTorch |
| Task | Binary histopathological image-patch classification |
| Dataset | PatchCamelyon (PCam) |
| Input dimensions | 96 × 96 × 3 |
| Output classes | Negative (0), Positive (1) |
| Parameters | 93,506 |
| Selected checkpoint | `best_full_training_cnn.pt` |
| Training epochs | 5 |
| Training hardware | NVIDIA Tesla T4 |
| Model status | Experimental research prototype |

## 2. Intended Use

### Primary intended use

Educational and research experimentation involving binary classification of histopathological image patches.

The model is intended to:
- Demonstrate CNN-based image classification.
- Explore deep learning in digital pathology.
- Evaluate tumour-associated image-patch classification.
- Support student research and machine-learning experimentation.
- Provide a baseline for future model development.

### Out-of-scope uses

The model must not be used for:
- Clinical diagnosis of breast cancer.
- Patient screening or triage.
- Treatment planning.
- Pathology reporting.
- Replacing a qualified pathologist.
- Making decisions about individual patients.

## 3. Training Data

**Dataset:** PatchCamelyon (PCam)

| Property | Details |
|---|---|
| Total images | 327,680 |
| Training images | 262,144 |
| Validation images | 32,768 |
| Test images | 32,768 |
| Image size | 96 × 96 pixels |
| Image channels | RGB |
| Classification type | Binary |

The positive label indicates tumour presence within at least one pixel of the central 32 × 32 region.

The model was trained on the training split, selected using validation performance, and evaluated on the independent test split.

## 4. Model Architecture

The network contains three convolutional blocks followed by a classification head.

| Layer | Configuration |
|---|---|
| Input | RGB image, 96 × 96 |
| Convolution 1 | 3 → 32 channels |
| Activation | ReLU |
| Pooling | MaxPool2D |
| Convolution 2 | 32 → 64 channels |
| Activation | ReLU |
| Pooling | MaxPool2D |
| Convolution 3 | 64 → 128 channels |
| Activation | ReLU |
| Pooling | MaxPool2D |
| Feature aggregation | Adaptive average pooling |
| Dropout | 0.30 |
| Output layer | Linear, 2 classes |

Total trainable parameters: approximately 93,506.

## 5. Training Configuration

| Parameter | Value |
|---|---|
| Optimizer | AdamW |
| Learning rate | 0.001 |
| Weight decay | 0.0001 |
| Loss function | CrossEntropyLoss |
| Batch size | 128 |
| Epochs | 5 |
| Learning-rate scheduler | ReduceLROnPlateau |
| Mixed precision | Enabled |
| Training seed | 2026 |
| GPU | NVIDIA Tesla T4 |

No explicit data augmentation was identified in the audited training pipeline.

## 6. Performance Evaluation

### Independent test set

The primary classification threshold was 0.50.

| Metric | Test performance |
|---|---:|
| Accuracy | 82.43% |
| Sensitivity | 77.19% |
| Specificity | 87.68% |
| Precision | 86.22% |
| F1 score | 81.45% |
| AUROC | 89.64% |

### Confusion matrix

| | Predicted negative | Predicted positive |
|---|---:|---:|
| Actual negative | 14,371 | 2,020 |
| Actual positive | 3,736 | 12,641 |

### 95% Bootstrap Confidence Intervals

Estimated using 2,000 stratified bootstrap resamples.

| Metric | Lower bound | Upper bound |
|---|---:|---:|
| Accuracy | 82.03% | 82.83% |
| Sensitivity | 76.52% | 77.81% |
| Specificity | 87.18% | 88.16% |
| Precision | 85.74% | 86.69% |
| F1 score | 80.99% | 81.90% |
| AUROC | 89.29% | 89.97% |

These confidence intervals quantify sampling uncertainty under the patch-level bootstrap procedure. They do not measure performance across hospitals or patient populations.

## 7. Threshold Considerations

The primary reported threshold is 0.50.

A threshold of 0.595 was explored using validation data to achieve at least 80% sensitivity.

On the independent test set, the sensitivity at 0.595 was 73.60%.

Therefore, the validation sensitivity target did not generalize to the independent test set. The test set was not used to select a replacement threshold.

## 8. Explainability

Grad-CAM was used to visualize image regions contributing to positive-class predictions.

Four representative validation examples were examined:
- True positive
- False negative
- True negative
- False positive

These visualizations are qualitative. They do not establish biological validity, causal reasoning, or reliable tumour localization.

## 9. Limitations and Risks

1. **Dataset limitation:** Evaluation was conducted using one public dataset.
2. **External validity:** No independent hospital or external dataset validation was performed.
3. **Patch-level prediction:** The model does not provide patient-level or whole-slide diagnoses.
4. **Sensitivity:** Test sensitivity was 77.19% at the primary threshold.
5. **Generalization:** Validation performance was higher than independent test performance.
6. **Architecture:** The network is a relatively small custom CNN.
7. **Training duration:** The model was trained for five epochs.
8. **Augmentation:** No explicit augmentation was identified in the audited pipeline.
9. **Interpretability:** Grad-CAM outputs are qualitative and may be misleading.
10. **Clinical validation:** No prospective clinical study or pathologist-led validation was conducted.

## 10. Ethical Considerations

This model is a research prototype and has not been assessed for clinical safety, fairness across demographic groups, or performance across different staining protocols and institutions.

Predictions should not influence patient care.

Any future clinical research would require appropriate institutional review, expert pathology oversight, external validation, and regulatory assessment where applicable.

## 11. Reproducibility

The following artifacts were retained:

- Model checkpoint
- Epoch-wise training history
- Validation model-comparison results
- Threshold analysis
- Independent test predictions
- Independent test metrics
- Bootstrap confidence intervals
- Grad-CAM visualizations

The training-stage PyTorch seed was 2026. Complete deterministic reproducibility has not been established.

## 12. Future Improvements

- Evaluate deeper architectures such as ResNet and DenseNet.
- Introduce and systematically evaluate data augmentation.
- Perform external validation.
- Evaluate calibration and predictive uncertainty.
- Conduct expert pathology review.
- Investigate patient-level and whole-slide evaluation.
- Assess robustness to staining and scanner variation.

## 13. Disclaimer

This model is intended exclusively for educational and experimental research.

It is not a medical device, has not been clinically validated, and must not be used for diagnosis, screening, treatment decisions, or patient management.

**Model status:** Experimental research prototype.

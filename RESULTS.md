# Results

## 1. Overview

A convolutional neural network (CNN) was trained using the PatchCamelyon (PCam) dataset for binary classification of histopathological image patches.

The dataset consisted of:
- 262,144 training images.
- 32,768 validation images.
- 32,768 independent test images.

The final selected model was the epoch 5 checkpoint, which achieved the lowest validation loss during full-data training.

## 2. Training Performance

The model was trained for five epochs using the complete training split.

| Epoch | Training loss | Training accuracy | Validation loss | Validation accuracy |
|---|---:|---:|---:|---:|
| 1 | 0.4414 | 80.02% | 0.4100 | 82.88% |
| 2 | 0.3615 | 84.75% | 0.3911 | 82.85% |
| 3 | 0.3226 | 86.76% | 0.3892 | 84.11% |
| 4 | 0.2934 | 88.10% | 0.3644 | 84.62% |
| 5 | 0.2754 | 89.02% | 0.3392 | 86.00% |

Training loss decreased throughout the five epochs. Validation accuracy increased overall, reaching 86.00% in the final epoch.

The epoch 5 checkpoint was selected based on its lowest validation loss.

## 3. Baseline and Full-Training Model Comparison

The initial baseline model was trained using a smaller subset of the dataset. The full-training model was trained using the complete training split.

Both models were evaluated on the same full validation split at a classification threshold of 0.50.

| Metric | Baseline model | Full-training model |
|---|---:|---:|
| Accuracy | 75.06% | 86.00% |
| Sensitivity | 63.20% | 83.93% |
| Specificity | 86.90% | 88.07% |
| Precision | 82.81% | 87.54% |
| F1 score | 71.69% | 85.69% |
| AUROC | 85.06% | 93.58% |

The full-training model demonstrated improved performance across all reported validation metrics.

## 4. Independent Test Set Performance

The selected epoch 5 model was evaluated on the independent test split containing 32,768 images.

The primary classification threshold was 0.50.

| Metric | Test result |
|---|---:|
| Accuracy | 82.43% |
| Sensitivity | 77.19% |
| Specificity | 87.68% |
| Precision | 86.22% |
| F1 score | 81.45% |
| AUROC | 89.64% |

These results represent the performance of the selected model on the evaluated PCam test split.

## 5. Confusion Matrix

At a classification threshold of 0.50, the test-set confusion matrix was:

| | Predicted negative | Predicted positive |
|---|---:|---:|
| Actual negative | 14,371 | 2,020 |
| Actual positive | 3,736 | 12,641 |

- True negatives: 14,371
- False positives: 2,020
- False negatives: 3,736
- True positives: 12,641

The model correctly classified 14,371 negative patches and 12,641 positive patches.

## 6. Threshold Analysis

Threshold analysis was performed using validation predictions, with candidate thresholds ranging from 0.05 to 0.95 in increments of 0.005.

A threshold of 0.595 was selected as the highest threshold that achieved at least 80% sensitivity on the validation split.

### Independent test performance at threshold 0.595

| Metric | Test result |
|---|---:|
| Accuracy | 82.03% |
| Sensitivity | 73.60% |
| Specificity | 90.45% |
| Precision | 88.50% |
| F1 score | 80.36% |
| AUROC | 89.64% |

The sensitivity observed on the independent test set was lower than the validation target.

This demonstrates that the operating characteristics identified on validation data did not fully generalize to the independent test split.

The primary reported operating threshold therefore remains 0.50.

## 7. Bootstrap Confidence Intervals

Stratified bootstrap resampling was performed using 2,000 iterations to estimate 95% percentile confidence intervals for the test metrics.

| Metric | Point estimate | 95% confidence interval |
|---|---:|---:|
| Accuracy | 82.43% | 82.03–82.83% |
| Sensitivity | 77.19% | 76.52–77.81% |
| Specificity | 87.68% | 87.18–88.16% |
| Precision | 86.22% | 85.74–86.69% |
| F1 score | 81.45% | 80.99–81.90% |
| AUROC | 89.64% | 89.29–89.97% |

These intervals describe patch-level resampling uncertainty. They should not be interpreted as patient-level or external-institution confidence intervals.

## 8. Grad-CAM Explainability Results

Grad-CAM was applied to four representative validation examples using the positive-class score.

The examples represented:
- True positive: correctly classified positive patch.
- False negative: positive patch classified as negative.
- True negative: correctly classified negative patch.
- False positive: negative patch classified as positive.

The visualizations showed different spatial activation patterns across these examples.

The true-positive and false-positive examples displayed strong positive-class activation, while the false-negative and true-negative examples displayed limited activation.

These are qualitative observations from selected examples, not quantitative evidence of reliable tumour localization.

## 9. Main Findings

The experiment produced the following findings:

1. Full-data training improved validation performance compared with the initial subset-trained baseline.
2. The final model achieved 82.43% accuracy and 89.64% AUROC on the independent PCam test split.
3. Test sensitivity was 77.19% at the primary threshold of 0.50.
4. Increasing the threshold to 0.595 increased specificity but reduced sensitivity on the test split.
5. Bootstrap confidence intervals provided estimates of patch-level metric uncertainty.
6. Grad-CAM offered qualitative visual explanations but did not establish biological validity.

## 10. Limitations of the Results

The findings must be interpreted in the context of the experimental design.

- Evaluation used a single public dataset.
- No external hospital dataset was used.
- No patient-level performance was established.
- No clinical validation was performed.
- The model was trained for five epochs.
- No explicit data augmentation was identified in the audited pipeline.
- Bootstrap resampling did not account for possible patient-level clustering.
- Grad-CAM was qualitative and based on selected validation examples.

## 11. Conclusion

The custom CNN demonstrated the ability to classify histopathological image patches from the PatchCamelyon dataset, achieving 82.43% accuracy and 89.64% AUROC on the independent test split.

The results demonstrate the feasibility of a compact CNN-based approach for this educational research task.

However, the observed performance is limited to patch-level evaluation on the PCam dataset. Further work involving external validation, improved architectures, data augmentation, calibration, and expert pathology assessment is necessary before considering any clinical research application.

**Overall status:** Experimental research prototype; not intended for clinical use.

# Can You Trust This AI?

### Confidence and Explainability in Cat Breed Classification

This project started with a simple question:

> **If an AI model is highly confident, does that necessarily mean it is correct?**

I built a five-class cat breed classifier and then looked beyond accuracy to investigate confidence, class-level errors, calibration, and Grad-CAM explainability.

## Dataset

I used five cat breeds from the Oxford-IIIT Pet Dataset:

- Bengal
- Maine Coon
- Persian
- Siamese
- Sphynx

I created a balanced subset of **800 images**, with 160 images per breed.

- Training: 640 images
- Validation: 160 images

## Model

The classifier uses **MobileNetV2** pretrained on ImageNet.

I froze the pretrained feature extractor and trained a small classification head for the five selected breeds. Light data augmentation was used during training.

## Results

**Validation accuracy: 96.25%**

The model correctly classified **154 of 160 validation images**.

Average confidence:

- Correct predictions: **90.81%**
- Wrong predictions: **71.36%**

The most interesting result was a wrong prediction made with **91.83% confidence**.

That became the main lesson of this project:

> **High confidence is not the same thing as certainty.**

## Looking beyond accuracy

I used several ways to examine the model:

- precision, recall and F1-score
- confusion matrix
- confidence analysis
- reliability diagram and Expected Calibration Error
- confidently wrong examples
- Grad-CAM

![Confusion Matrix](confusion_matrix.png)

## Can a confident model still be wrong?

Yes.

The Grad-CAM comparison below shows one highly confident correct prediction beside the most confidently wrong prediction from this run.

![Grad-CAM Comparison](confidence_gradcam_comparison.png)

## Calibration

The reliability diagram compares predicted confidence with observed accuracy.

Because this experiment has only 160 validation images, I treat the calibration result as exploratory rather than definitive.

![Reliability Diagram](reliability_diagram.png)

## What I learned

This experiment showed me that overall accuracy is useful, but it is not enough. Class-level errors, confidence behaviour and explainability can reveal information that a single performance score cannot.

## Next step

I plan to adapt the same workflow to medical imaging:

**prediction → confidence → error analysis → calibration → explainability**

For a medical version, I would also examine sensitivity, specificity, ROC-AUC, class imbalance and false-negative behaviour.

## Tools

Python · TensorFlow/Keras · MobileNetV2 · NumPy · Matplotlib · scikit-learn · Grad-CAM · Google Colab

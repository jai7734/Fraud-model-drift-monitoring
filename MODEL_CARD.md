# Model Card: Credit Card Fraud Detection

## Model
- Algorithm: LightGBM Classifier
- Input features: 31
- Decision threshold: 0.9741792932289002

## Intended Use
Retrospective monitoring and evaluation of an existing credit-card
fraud detection model.

This model card does not authorize autonomous transaction blocking
or production financial decisions.

## Monitoring
- Feature distribution drift: PSI and KS
- Prediction distribution drift: probability distribution and
  predicted fraud rate
- Performance: precision, recall, F1, Average Precision and ROC-AUC

## Known Limitations
- Highly imbalanced dataset.
- Dataset is retrospective.
- Reference predictions are in-sample.
- Performance metrics require actual labels.
- Distribution changes do not automatically indicate performance loss.
- Independent future-period validation is required before production use.

## Decision Threshold
0.9741792932289002

## Model Integrity
The original saved model and preprocessing implementation are reused.
No retraining is performed by this monitoring project.

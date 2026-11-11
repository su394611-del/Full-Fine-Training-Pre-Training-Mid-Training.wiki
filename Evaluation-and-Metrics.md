# Evaluation and metrics

`compute_metrics` converts model logits to class IDs with `numpy.argmax` and reports:

- **Accuracy:** fraction of correct predictions.
- **Weighted F1:** per-class F1 averaged with weights based on class support; `zero_division=0` prevents undefined-value failures.

Following full training, the script also computes a classification report and a confusion matrix with rows representing true classes and columns representing predicted classes. These are printed rather than saved as standalone chart images.

**Key limitation:** With only six validation examples, a single changed prediction can substantially change the measured accuracy. Do not claim commercial or production readiness from the metrics in this demo.

See [validation scope](Testing-and-Validation).

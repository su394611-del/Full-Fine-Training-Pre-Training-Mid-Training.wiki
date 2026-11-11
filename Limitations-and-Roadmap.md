# Limitations and roadmap

## Current limitations

- Dataset has 30 hand-written messages, with only six validation rows.
- No separate held-out test set, k-fold evaluation, confidence calibration, or repeated-seed analysis.
- No model-serving endpoint, database, monitoring/telemetry pipeline, or production security controls.
- The notebook and Python script run on their own; neither is packaged as a deployable service.
- Despite the archive name, **no pre-training or mid-training implementation** is included.

## Optional future work (not implemented)

1. Move the samples to an externally versioned data file, validate labels, and implement a real held-out test split.
2. Compare multiple seeds, track training history, and evaluate error patterns by label.
3. Add batch prediction and a tested inference service with authentication and observability.
4. Add unit tests for tokenization, label mapping and checkpoint reload.
5. If exploring *language-model pre-training/mid-training*, build a separate model objective and pipeline rather than labeling DistilBERT classification as such.

See [project overview](Overview).

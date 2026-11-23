# Source code map

## Main Python script

| Area | Actual code |
|---|---|
| Environment | Imports, `SEED`, CUDA/BF16/FP16 detection |
| Dataset | `RAW_DATA`, `LABEL_NAMES`, label mappings and stratified split |
| Preprocessing | `tokenize_function`, `DatasetDict.map`, `DataCollatorWithPadding` |
| Training helpers | `compute_metrics`, `create_training_arguments`, `create_trainer` |
| Full experiment | `AutoModelForSequenceClassification`, `Trainer.train`, evaluation and save |
| Inference | `classify_query` plus five example support tickets |
| Frozen experiment | Second pretrained model, `requires_grad=False` on encoder, separate Trainer |

The classifier is available as `Full_Fine_Tuning_Using_DistilBERT.py` and `Full_Fine_Tuning_Using_DistilBERT.ipynb` in the code repository.

## Mermaid diagrams

The architecture and topic pages contain the Mermaid source blocks.

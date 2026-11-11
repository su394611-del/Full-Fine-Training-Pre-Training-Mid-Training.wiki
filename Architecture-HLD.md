# High-Level Design (HLD)

## Main architecture

```mermaid
flowchart TD
    A["30 labeled support tickets"] --> B["Stratified split: 24 train / 6 validation"]
    B --> C["Hugging Face DatasetDict"]
    C --> D["DistilBERT tokenizer: max 128 tokens"]
    D --> E["Dynamic padding: DataCollatorWithPadding"]
    E --> F{"Experiment"}
    F --> G["Full fine-tune: encoder + head"]
    F --> H["Frozen encoder: train head only"]
    G --> I["Trainer: 4 epochs / 2e-5"]
    H --> J["Trainer: 6 epochs / 1e-3"]
    I --> K["Accuracy + weighted F1"]
    J --> L["Accuracy + weighted F1"]
    I --> M["Best checkpoint and tokenizer"]
    M --> N["classify_query(): label + scores"]
    K --> O["Educational comparison"]
    L --> O
```

## Architectural decisions

- **Single-process training:** Hugging Face `Trainer` orchestrates each experiment; no DDP/FSDP is configured.
- **Two independent models:** The frozen experiment starts from a separately loaded pretrained checkpoint, not from the fully fine-tuned model.
- **Dynamic batch padding:** The tokenizer does not pad at dataset-map time; `DataCollatorWithPadding` pads batches during training.
- **Local artifacts:** The full fine-tune saves selected model/tokenizer assets. The frozen experiment prints evaluation results but does not explicitly save a model.
- **No inference service:** `classify_query` is a local function invoked on five demonstration texts.

## Inputs and outputs

| Stage | Input | Output |
|---|---|---|
| Dataset | 30 `(message, label)` tuples | 24 training + 6 validation rows |
| Tokenization | Text samples | `input_ids`, `attention_mask` |
| Training | Tokenized batches + labels | Optimized classifier parameters |
| Evaluation | Validation batches | Accuracy, weighted F1; additional full-model report |
| Prediction | New text query | Predicted label, confidence, four class scores |

See [LLD](Architecture-LLD) and [training comparison](Full-vs-Frozen).

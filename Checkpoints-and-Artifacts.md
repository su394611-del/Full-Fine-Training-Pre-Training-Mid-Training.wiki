# Checkpoints and output artifacts

```mermaid
flowchart TD
    A["Hugging Face pretrained checkpoint"] --> B["Model + tokenizer initialization"]
    B --> C["Full fine-tuning"]
    C --> D["support_classifier/checkpoint-* up to 2 retained"]
    D --> E["Best checkpoint selected by weighted F1"]
    E --> F["support_classifier/best_model"]
    F --> G["Saved model and tokenizer"]
    B --> H["Separate frozen-backbone experiment"]
    H --> I["support_classifier_frozen outputs / logs"]
    I -.-> J["No frozen model save explicitly requested"]
```

## Directory contracts

| Path | Purpose |
|---|---|
| `support_classifier/checkpoint-*` | Periodic full fine-tune checkpoints (up to two retained by Trainer) |
| `support_classifier/best_model` | Explicit saved full-model weights and tokenizer |
| `support_classifier_frozen` | Frozen experiment outputs/logs; no explicit model save |

Model weights, optimizer state and checkpoints can be large. The packaged `.gitignore` excludes these directories to avoid accidentally committing binary model artifacts.

To reuse the saved classifier, load the model and tokenizer from `support_classifier/best_model` using compatible library versions and confirm the `id2label`/`label2id` mapping.

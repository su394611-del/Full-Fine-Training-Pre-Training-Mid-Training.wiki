# System context

The run is initiated locally (script or notebook). It pulls a public tokenizer and pretrained model on first use, trains on bundled sample text, and writes artifacts to disk; no web service is deployed.

```mermaid
flowchart LR
    Developer["Developer / Student"] -->|run script or notebook| Runtime["Python / Jupyter / Colab"]
    Runtime -->|download weights and tokenizer, first run| Hub["Hugging Face Model Hub"]
    Runtime -->|read bundled sample data| Data["30 hand-written support messages"]
    Runtime -->|train / evaluate| Compute["PyTorch CPU or CUDA GPU"]
    Compute -->|save trained full model| Disk["Local model and checkpoint directory"]
    Developer -->|enter sample queries| Runtime
```

The Hugging Face model download requires network access unless cached; later training itself uses the local sample dataset.

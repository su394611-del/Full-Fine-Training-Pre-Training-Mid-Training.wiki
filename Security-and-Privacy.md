# Security and privacy

This repository's sample data is hand-written and bundled. There are no configured web endpoints, cloud databases or brokers. The script fetches a model/tokenizer from Hugging Face and saves training artifacts locally.

```mermaid
flowchart TD
    subgraph Local["Local execution / trusted development environment"]
      A["Bundled synthetic support texts"] --> B["Dataset preprocessing"]
      B --> C["PyTorch training & evaluation"]
      C --> D["Local checkpoint directory"]
    end
    subgraph External["External model source"]
      E["Hugging Face model distribution"]
    end
    E -->|"Model/tokenizer download - verify source"| C
    X["Potential future real customer data"] -.->|"PII minimization required"| B
    D -.->|"Do not publish customer text or secrets"| P["Public GitHub repository"]
```

If adapting this example to real support tickets, minimize or pseudonymize PII, apply appropriate data retention controls, restrict access to checkpoints/logs, and do not commit real customer data to GitHub. Audit source model provenance and dependency versions, and do not commit tokens or `.env` files.

`requirements.txt` includes third-party packages not required by the classifier. Prefer the focused requirements file to reduce avoidable dependencies.

# Troubleshooting

| Symptom | Check / remedy |
|---|---|
| `ModuleNotFoundError` | Install `requirements.txt` into the active interpreter or notebook kernel |
| `torch.cuda.is_available()` is false | Check whether installed PyTorch is CUDA-enabled; GPU hardware alone is insufficient |
| CUDA out-of-memory | Reduce batch size in both training argument blocks; release unused processes |
| Model download failed | Verify network access to Hugging Face or use previously cached model files |
| Notebook `NameError` | Restart the kernel; execute all cells from top to bottom |
| Notebook file not found | Actual filename is `Full_Fine_Tuning_Using_DistilBERT.ipynb` |
| PowerShell blocked activation | Run `\.venv\Scripts\python.exe` directly instead |
| Wiki clone fails | Enable **Wikis** and create the initial Home page; check Git authentication |

If a future Transformers release changes the `Trainer` API, inspect the pinned environment and the compatibility helpers in the source rather than assuming every version is supported.

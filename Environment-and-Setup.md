# Environment and installation

## Supported execution styles

- Windows 11 PowerShell / VS Code terminal
- Linux or macOS terminal
- JupyterLab / Google Colab

Python **3.11 or 3.12** is a sensible starting point. A GPU is optional. The initial model/tokenizer download requires internet access unless already cached.

## Recommended focused installation

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m pip check
```

On Linux/macOS, activate with `source .venv/bin/activate` instead.

The checked-in `requirements.txt` is shared with the alignment example. The classifier uses PyTorch, Transformers, Datasets, Accelerate, scikit-learn and pandas.

For a CUDA-enabled PyTorch wheel, use the official selector at https://pytorch.org/get-started/locally/ rather than assuming a generic `pip install torch` will provide GPU support.

```powershell
python -c "import torch; print(torch.__version__, torch.version.cuda, torch.cuda.is_available())"
```

Version compatibility with all future Transformers releases is not guaranteed; the source includes compatibility checks for several Trainer argument names.

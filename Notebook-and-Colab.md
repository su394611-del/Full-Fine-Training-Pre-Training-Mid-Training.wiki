# Jupyter notebook and Google Colab

Use [`Full_Fine_Tuning_Using_DistilBERT.ipynb`](https://github.com/su394611-del/Full-Fine-Training-Pre-Training-Mid-Training/blob/main/Full_Fine_Tuning_Using_DistilBERT.ipynb).

## Start locally

```powershell
python -m pip install -r requirements.txt
jupyter lab
```

Open `Full_Fine_Tuning_Using_DistilBERT.ipynb`, select the right kernel, and run cells **sequentially**. Later code relies on earlier variables.

## Colab

Upload the notebook, select a CPU/GPU runtime as needed, and install packages in a notebook cell:

```python
%pip install "transformers>=4.46,<6" "datasets>=3,<6" "accelerate>=1,<2" "scikit-learn>=1.4,<2" "pandas>=2.2,<4"
```

After changing packages, restart the runtime if required. A GPU is helpful but not required. No completed Colab training run was verified in creating this Wiki.

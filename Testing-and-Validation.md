# Testing and validation

## Verified checks

- Original Python script compiles and parses successfully.
- Notebook JSON conforms to nbformat 4 and every code cell parses as Python.
- Wiki Markdown page references resolve to existing Wiki pages.
- Both Python training paths, checkpoint saving, and evaluation completed on CPU using a small local DistilBERT checkpoint.

## Not tested

- Download and training with the full `distilbert-base-uncased` checkpoint.
- CUDA mixed precision and GPU memory consumption.
- Execution against every pinned or future version of Transformers.

The local checkpoint run verifies code paths. Its metrics do not establish production accuracy or speed.

## Suggested reproducible test plan

Run in a clean environment, record `python --version`, library versions, PyTorch CUDA availability, and training outputs. Repeat at several seeds; add a substantially larger independently labelled test set before evaluating real support-routing utility.

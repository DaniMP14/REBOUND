# REBOUND repository

## Python environment

Create the project environment from the repository root:

```powershell
conda env create --prefix .conda-env --file environment.yml
conda activate .\.conda-env
```

Run Python scripts from the activated terminal with `python path\to\script.py`.
Run notebooks selecting the kernel with the new environment for their own copy of `.conda-env`.
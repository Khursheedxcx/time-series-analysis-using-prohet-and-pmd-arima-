Time Series Analysis Starter

Files:
- `train.csv`: your dataset (expected to contain a date/time column and a target column).
- `time_series_analysis.ipynb`: Jupyter notebook with setup, Prophet example, ARIMA example, and evaluation.

Quick start (recommended inside the notebook kernel):

1. Open `time_series_analysis.ipynb` in Jupyter.
2. Run the first cell to install packages (it uses `%pip install` so it installs into the kernel environment).
3. Run cells in order: imports -> load `train.csv` -> preprocess -> train Prophet -> evaluate.

Notes:
- The notebook assumes `train.csv` is in the same folder as the notebook.
- If you prefer to install globally, run in PowerShell:

```powershell
python -m pip install -r "C:\time series\requirements.txt"
```

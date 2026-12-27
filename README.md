# Markov models for weather and human activity

How does the next weather observation depend on the current one? Can a model infer a physical activity from a sequence of smartphone measurements? These two independent notebooks explore the difference between observed and hidden states.

| Notebook | Inputs | Analysis |
| --- | --- | --- |
| [Weather transitions](project%201.ipynb) | Included [weather CSV](Weather%20Dataset.csv) | Groups weather descriptions into states, plots transition heatmaps, estimates a stationary distribution and simulates a sequence. |
| [Human activity recognition](Projectb2.ipynb) | [UCI HAR smartphone data](https://archive.ics.uci.edu/dataset/240/human+activity+recognition+using+smartphones) | Fits a six-state Gaussian HMM, maps hidden states to activities by majority vote on training windows and evaluates predictions with a confusion matrix. |

## Run locally

From the repository root, in a fresh Python 3.11 environment, run

```bash
python -m pip install jupyterlab numpy pandas matplotlib seaborn scipy scikit-learn hmmlearn joblib
python -m jupyterlab
```

Open either notebook and run its cells in order after checking the following settings.

- **Weather** — In the first cell, replace the machine-specific CSV path with `data = pd.read_csv("Weather Dataset.csv")`. Keep the CSV next to the notebook. Each transition follows the row order, so preserve the observation sequence.
- **Activity** — Allow internet access for the first download. If the legacy UCI link fails, extract the archive manually so that `UCI_HAR_Dataset/UCI HAR Dataset/` contains the train and test folders. The notebook saves a fitted model and scaler with Joblib.

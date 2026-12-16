# Python Notebooks

## US Energy & Utilities Queue Analysis

Open [`US_Energy_Utilities_Queue_Analysis.ipynb`](US_Energy_Utilities_Queue_Analysis.ipynb) in Jupyter or Google Colab. It profiles the **30-row public preview**: schema, missingness, technology mix and geography where fields are available.

### Run locally

```bash
python -m pip install -r ../requirements.txt
jupyter lab
```

Place the preview CSV at `../preview/US_Energy_Utilities_30_Row_Preview.csv`. The notebook intentionally does not include the full commercial dataset or make full-dataset inferences from the sample.

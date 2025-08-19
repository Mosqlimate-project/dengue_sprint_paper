# Leveraging Probabilistic Forecasts for Dengue Preparedness and Control: 
## The 2024 Dengue Forecasting Sprint in Brazil

This repository contains the code and data accompanying the paper: Leveraging Probabilistic Forecasts for Dengue Preparedness and Control: The 2024 Dengue Forecasting Sprint in Brazil.  

---

## Repository Structure

### Folders

- **`predictions/`**  
  - **Notebook:**  
    - `search_load_predictions.ipynb`: Fetches predictions submitted to the challenge via the Mosqlimate platform.  
      The retrieved predictions are stored in `preds_models.csv.gz`.  
  - **Files:**  
    - `ensemble_2023_2024_E1.csv`: Ensemble predictions using methodology **E1** for epidemiological years 2023 and 2024.  
    - `ensemble_2025_E1.csv`: Ensemble predictions using methodology **E1** for epidemiological year 2025.  
    - `weights_E2.csv`: Weights computed using methodology **E2** for 2023 and 2024 predictions.  
    - `ensemble_2023_2024_E2.csv`: Ensemble predictions using methodology **E2** for 2023 and 2024.  
    - `ensemble_2025_E2.csv`: Ensemble predictions using methodology **E2** for 2025, based on weights from 2023–2024.  

- **`data/`**  
  - `dengue_agg.csv.gz`: Time series of dengue probable cases aggregated by state.  
  - `clima.csv.gz`: Climate variables aggregated by state.  

---

### Scripts

- **`bayes_ensemble.py`**:Implements the ensemble methodology and computes forecast scores.  
- **`utils.py`**: Provides helper functions to load predictions, generate ensembles, and produce figures.  

---

### Notebooks

- **`apply_the_ensemble_E1.ipynb`**: Generates ensemble predictions using methodology **E1**.  
- **`apply_the_ensemble_E2.ipynb`**: Generates ensemble predictions using methodology **E2**.  
- **`make_figures_final.ipynb`**: Produces the figures included in the article.  

---


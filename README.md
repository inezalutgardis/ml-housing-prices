# Philadelphia Housing Prices (ML Project)

Philadelphia Housing Prices is a **machine learning project** that predicts residential property market values using the **Philadelphia Office of Property Assessment (OPA) dataset**.

This project demonstrates **data cleaning, exploratory analysis, regression modeling, and feature importance visualization** using real-world government data.

---

## Dataset

This project uses the [Philadelphia OPA Property Assessments dataset](https://opendataphilly.org/datasets/opa-property-assessments/) from **Open Data Philly**.  
To keep the repository lightweight, the dataset itself is not included. You can download it directly from the source and place it in the `data/` folder as `opa_properties_public.csv`.  


## Features

* Clean and preprocess large-scale property assessment data
* Train/test split for model evaluation
* Implement **Linear Regression** (baseline)
* Implement **Random Forest Regressor** (nonlinear, ensemble method)
* Evaluate models using **MSE** and **R² Score**
* Visualize **Predictions vs. Actual Values**
* Visualize **Feature Importance** to understand key property drivers

---

## Project Structure

```
ml-housing-prices/
│── data/
│   └── opa_properties_public.csv   # Philadelphia OPA dataset (optional - or link to source)
│── housing_prices.ipynb            # Jupyter Notebook with analysis
│── requirements.txt                # Python dependencies
│── README.md                       # Project documentation
│
├── images/                         # Generated plots
│   ├── scatter.png                 # Predicted vs. Actual values
│   └── feature_importance.png      # Feature importance chart
```

---

## Installation & Setup

1. **Clone the repository**

   ```bash
   git clone https://github.com/inezalutgardis/ml-housing-prices.git
   cd ml-housing-prices
   ```

2. **Create a virtual environment**

   ```bash
   python3 -m venv venv
   source venv/bin/activate   # Mac/Linux
   venv\Scripts\activate      # Windows
   ```

3. **Install dependencies**
   You have two options:

   * **Recommended (short curated list):**
     Installs only the core packages used in this project.

     ```bash
     pip install -r requirements.txt
     ```

   * **Full environment (exact versions):**
     For complete reproducibility, you can install every package from the original environment.

     ```bash
     pip install -r requirements-full.txt
     ```

   > NOTE: The `requirements.txt` uses **pinned versions (`==`)** for the 6 core libraries:
   > `pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`, `jupyter`.
   > The `requirements-full.txt` contains the entire environment generated with `pip freeze`.

4. **Run the Jupyter Notebook**

   ```bash
   jupyter notebook housing_prices.ipynb
   ```

---

## Sample Output

### Feature Importance

![Feature Importance](images/feature_importance.png)

### Predictions vs. Actual Values

![Scatter Plot](images/scatter.png)


---

## Technologies Used

* Data Analysis: **Pandas, NumPy**
* Visualization: **Matplotlib, Seaborn**
* Machine Learning: **Scikit-Learn (Linear Regression, Random Forest)**
* Tools: **Jupyter Notebook, Git, VS Code**

---

## Key Insights

* **Random Forest outperformed Linear Regression**, capturing nonlinear relationships.
* **Total livable area** is the most important predictor of housing value.
* **Year built** had a secondary role, while bedrooms/bathrooms contributed less.
* The model performs well for mid-range homes but struggles with very high-value properties.
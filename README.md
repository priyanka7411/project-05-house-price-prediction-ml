# 🏠 House Price Prediction - Machine Learning Project

## 🎯 Project Overview
End-to-end machine learning project predicting California house prices using regression algorithms. Achieved 80.67% accuracy with Random Forest model.

## 📊 Dataset
- **Source:** California Housing Dataset (scikit-learn)
- **Size:** 20,640 districts
- **Features:** 8 original + 3 engineered = 11 features
- **Target:** Median house value
- **Time Period:** 1990 California census data

## 🛠️ Technologies Used
- **Python 3.11+**
- **scikit-learn** - Machine learning algorithms
- **Pandas & NumPy** - Data manipulation
- **Matplotlib & Seaborn** - Visualizations
- **Jupyter Notebook** - Analysis
- **Pickle** - Model serialization

## 📈 Project Workflow

### 1. Data Exploration
- Loaded 20,640 housing records
- Identified 207 missing values (1%)
- Analyzed geographic and statistical distributions
- Created correlation heatmap

### 2. Data Preprocessing
- Handled missing values (median imputation)
- Feature engineering (rooms_per_household, bedrooms_per_room, population_per_household)
- One-hot encoding for categorical variable (ocean_proximity)
- Train-test split (80-20)
- Standardization using StandardScaler

### 3. Model Training
Trained and compared 4 regression algorithms:

| Model | R² Score | RMSE | MAE | Training Time |
|-------|----------|------|-----|---------------|
| **Random Forest** | **0.8067** | **$50,331** | **$32,329** | 17.12s |
| Lasso Regression | 0.5972 | $72,653 | $50,883 | 0.11s |
| Ridge Regression | 0.5970 | $72,666 | $50,888 | 0.04s |
| Linear Regression | 0.5970 | $72,669 | $50,889 | 0.03s |

### 4. Model Evaluation
- **Best Model:** Random Forest Regressor
- **R² Score:** 0.8067 (80.67% variance explained)
- **Average Error:** $32,329
- **Performance:** 35% better than linear models

## 🔍 Key Findings

### Feature Importance
1. **Median Income (48.2%)** - Strongest predictor by far
2. **Ocean Proximity INLAND (13.8%)** - Location matters
3. **Population per Household (12.2%)** - Density factor
4. **Longitude & Latitude (11.4%)** - Geographic location
5. **Other features (14.4%)** - Combined impact

### Insights
- Median income is the dominant factor (48% importance)
- Coastal properties command premium prices
- Population density significantly impacts value
- Engineered features improved model performance
- Random Forest captures non-linear relationships better

## 📁 Project Structure
```
project-05-house-price-prediction-ml/
│
├── data/
│   └── housing.csv
│
├── notebooks/
│   └── house_price_ml.ipynb
│
├── models/
│   ├── rf_house_price_model.pkl
│   ├── scaler.pkl
│   └── feature_names.pkl
│
├── images/
│   ├── 01_target_distribution.png
│   ├── 02_geographic_distribution.png
│   ├── 03_correlation_heatmap.png
│   ├── 04_features_vs_target.png
│   ├── 05_model_comparison.png
│   ├── 06_predictions_vs_actual.png
│   ├── 07_residual_analysis.png
│   └── 08_feature_importance.png
│
├── venv/
├── requirements.txt
└── README.md
```

## 🚀 How to Run

### 1. Clone Repository
```bash
git clone https://github.com/priyanka7411/project-05-house-price-prediction-ml.git
cd project-05-house-price-prediction-ml
```

### 2. Create Virtual Environment
```bash
python3 -m venv venv
source venv/bin/activate  # On Mac/Linux
```

### 3. Install Dependencies
```bash
pip install -r requirements.txt
```

### 4. Run Jupyter Notebook
```bash
jupyter notebook notebooks/house_price_ml.ipynb
```

## 📊 Visualizations

### Geographic Distribution
![Geographic Distribution](images/02_geographic_distribution.png)
*House prices color-coded by location - coastal areas show higher prices*

### Model Comparison
![Model Comparison](images/05_model_comparison.png)
*Random Forest significantly outperforms linear models*

### Feature Importance
![Feature Importance](images/08_feature_importance.png)
*Median income dominates as the most important feature*

## 🎓 Skills Demonstrated

### Machine Learning
✅ Regression modeling (Linear, Ridge, Lasso, Random Forest)  
✅ Model evaluation metrics (R², RMSE, MAE)  
✅ Feature engineering  
✅ Hyperparameter selection  
✅ Model comparison and selection  

### Data Science
✅ Exploratory Data Analysis (EDA)  
✅ Data preprocessing and cleaning  
✅ Feature scaling and normalization  
✅ Handling missing values  
✅ One-hot encoding  

### Technical
✅ Python programming  
✅ scikit-learn library  
✅ Model serialization (pickle)  
✅ Virtual environment management  
✅ Professional documentation  

## 💡 Future Improvements
- Implement XGBoost for potentially better performance
- Add cross-validation for robust evaluation
- Hyperparameter tuning using GridSearchCV
- Feature selection techniques
- Deploy as REST API using Flask/FastAPI
- Create interactive web dashboard

## 📝 Model Details

**Algorithm:** Random Forest Regressor
- **n_estimators:** 100 trees
- **Training samples:** 16,512
- **Test samples:** 4,128
- **Features:** 15 (after encoding)

**Performance Metrics:**
- R² Score: 0.8067
- RMSE: $50,330.95
- MAE: $32,329.32
- Can predict house prices within $32k on average

## 👤 Author

**Priyanka Malavade**
- 🎓 BCA Graduate (2024)
- 📚 Master of Data Science - GUVI (2024)
- 💼 LinkedIn: [linkedin.com/in/priyanka-malavade-b34677298](https://www.linkedin.com/in/priyanka-malavade-b34677298/)
- 💻 GitHub: [github.com/priyanka7411](https://github.com/priyanka7411)

## 📧 Contact
Open to opportunities in Data Science and Machine Learning!

---

⭐ **Star this repo if you found it helpful!**

*Project 5 of 10 - Data Science Portfolio*
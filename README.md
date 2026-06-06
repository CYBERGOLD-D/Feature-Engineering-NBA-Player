# NBA Player Longevity Prediction - Feature Engineering

## 📌 Project Overview
This project focuses on **feature engineering** for predicting NBA player longevity.  
The dataset contains player performance statistics and a target variable `target_5yrs`, which indicates whether a player lasted at least 5 years in the league.

The goal is to transform raw sports statistics into **model-ready inputs** by:
- Defining the target variable
- Removing non-predictive or redundant features
- Performing correlation analysis
- Engineering composite metrics
- Handling missing values
- Documenting all decisions for transparency

---

## 📂 Repository Structure
- `nba_feature_engineering.ipynb` → Jupyter Notebook with code + explanations
- `nba-players.csv` → Raw dataset
- `README.md` → Project description and workflow
- *(Optional)* `requirements.txt` → Dependencies (`pandas`, `numpy`, `matplotlib`, `seaborn`, `scikit-learn`)

---

## 🛠 Steps in the Notebook
1. **Load Data** → Import dataset and preview structure  
2. **Define Target** → Isolate `target_5yrs` as dependent variable  
3. **Drop Non-Predictive Columns** → Remove identifiers like `name`  
4. **Handle Duplicates** → Drop or aggregate duplicate player records  
5. **Correlation Analysis** → Identify and remove redundant features  
6. **Feature Engineering** → Create composite metrics:
   - Points per Minute
   - Efficiency Rating
   - Shooting Efficiency  
7. **Handle Missing Values** → Fill with 0 or median values  
8. **Document Decisions** → Markdown explanations for each choice  
9. *(Optional Bonus)* **Train/Test Split** → Prepare data for modeling  
10. *(Optional Bonus)* **Baseline Model** → Logistic Regression for quick evaluation  
11. *(Optional Bonus)* **Feature Importance** → Interpret predictive power of features  

---

## 📊 Results
- Clean dataset with engineered features
- Reduced redundancy and multicollinearity
- At least one new composite metric
- Baseline model accuracy and feature importance (optional)

---

## 🔮 Next Steps
- Experiment with advanced models (Random Forest, XGBoost, Neural Networks)
- Perform hyperparameter tuning
- Explore cross-validation for robust evaluation
- Extend template to other sports or domains

---

## 📚 Resources
- Dataset: `nba-players.csv`
- Libraries: pandas, numpy, matplotlib, seaborn, scikit-learn

---

## 👩‍💻 Author
**Olorunosebi Dhikrat Motunrayo**

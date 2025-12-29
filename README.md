# 🚢 Titanic: Machine Learning from Disaster
**Author:** Socrates Roberto Gomes

Predicting Titanic survival using Random Forest. This project highlights a deep Exploratory Data Analysis (EDA) and sophisticated feature engineering, proving that socioeconomic titles and individual wealth were the strongest survival signals.

## 📈 1. Deep Exploratory Data Analysis (EDA)
Before building the model, a thorough investigation was conducted to understand the factors that influenced survival rates.

* **🚻 Survival by Gender**: As expected by the "women and children first" protocol, there is a massive survival disparity. Women had a **74.2%** survival rate compared to **18.9%** for men.
* **💰 Socioeconomic Signal (Class)**: The analysis confirms a clear hierarchy: 1st Class passengers were prioritized, while the 3rd Class suffered the highest casualty volume.
* **👶 Life Stage Signal (Age)**: The distribution shows a significant survival spike for children (**ages 0-10**), validating the priority given to younger life stages during the evacuation.

## 🛠️ 2. Sophisticated Feature Engineering
To enhance the model's predictive power, I moved beyond raw data and engineered features that capture social nuances:

* **Title Extraction**: Extracted and simplified social titles (**Mr, Mrs, Miss, Master**) from names to handle missing age values and identify social status.
* **Individual Wealth Proxy (`Fare_Per_Person`)**: Raw fares often represent a group or family. By dividing the total fare by family size, I created a more precise measure of individual wealth.

## 🤖 3. Predictive Modeling & Insights
I implemented a **Random Forest Classifier** (100 trees, max depth 5) to validate these features.

### Feature Importance
The model's decision-making process confirms our analytical findings:
* **`Title_Mr`** and **`Sex`** were the most powerful predictors.
* **`Fare_Per_Person`** ranked in the **Top 4**, outperforming raw passenger class and fare metrics.

## 📂 Repository Structure
* **data/**: Contains `train.csv` and `test.csv`.
* **images/**: Saved plots for the analysis.
* **notebook/**: The Jupyter Notebook with the full Python code and documentation.
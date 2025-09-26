# GridSearchCV

📌 Project Description

This notebook demonstrates the use of GridSearchCV for hyperparameter tuning on the Digits dataset (handwritten digit recognition).
It compares multiple models (SVM, Random Forest, Logistic Regression, Naive Bayes, Decision Tree) to find the best parameters and performance using cross-validation.

# 🔍 Hyperparameter Tuning with GridSearchCV (Digits Dataset)

This project applies **GridSearchCV** from scikit-learn to optimize different machine learning models on the **Digits dataset**.  
The dataset contains 1,797 images of handwritten digits (0–9), each represented as an 8×8 grayscale image (64 features).

---

## 📊 Project Workflow
1. Load the Digits dataset from scikit-learn  
2. Convert data into a pandas DataFrame for exploration  
3. Train/test split (80/20)  
4. Apply cross-validation with different parameters:  
   - **SVM**: Kernels (`rbf`, `linear`), C values (`1, 10, 20`)  
   - **Random Forest**: Different numbers of trees (`1, 5, 10`)  
   - **Logistic Regression**: Regularization parameter C (`1, 5, 10`)  
   - **Naive Bayes**: GaussianNB, MultinomialNB  
   - **Decision Tree**: Splitting criteria (`gini`, `entropy`)  
5. Use **GridSearchCV** to evaluate best hyperparameters  
6. Compare models and their cross-validation scores  

---

## ⚙️ Features
- Systematic hyperparameter tuning with GridSearchCV  
- Comparison across multiple algorithms  
- Cross-validation for robust performance estimates  
- Final summary DataFrame showing best scores and parameters  

---

## 🚀 Tech Stack
- **Python 3**  
- **pandas** → Data handling  
- **NumPy** → Numerical computations  
- **scikit-learn** → Models and GridSearchCV  


---

## 🔧 Installation & Usage
1. Clone the repository:
   ```bash
   git clone https://github.com/DevikaYanamala/gridsearchcv-digits.git
   cd gridsearchcv-digits
   pip install -r requirements.txt
   jupyter notebook GridSearchCV_exercise.ipynb


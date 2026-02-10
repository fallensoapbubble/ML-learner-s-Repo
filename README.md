

# 📘 PracticeBasicML

A structured collection of Jupyter notebooks and datasets designed to practice and master **basic to intermediate machine learning concepts**. This repository walks through data handling, visualization, and core ML algorithms with hands-on exercises and projects.

---

## 📂 Repository Structure

### 1. **Data Handling & Preprocessing**
- `01numpy.ipynb` → Basics of NumPy arrays and operations  
- `02pandas.ipynb` → Pandas for data manipulation  
- `03usefulmethods.ipynb` → Handy methods for data exploration  
- `04missingData.ipynb` → Handling missing values  
- `05Groupby.ipynb` → Grouping and aggregation  
- `06combineDataframes.ipynb` → Merging and concatenating data  
- `07IO.ipynb` → Input/Output operations with files  

### 2. **Visualization**
- `08Matplotlib.ipynb` → Plotting with Matplotlib  
- `09seaborn.ipynb` → Statistical visualization with Seaborn  
- `12-Matplotlib Exercises.ipynb` → Practice problems  
- `13-Seaborn-Exercise.ipynb` → Visualization exercises  

### 3. **Machine Learning Projects**
- **Regression**
  - `14-Linear-Regression-Project-Exercise.ipynb`  
  - `15-Logistic-Regression-Project-Exercise.ipynb`  
  - `ML02-linearRegr.ipynb`, `ML03-PolyReg.ipynb`, `ML04-Regularization.ipynb`  
- **Classification**
  - `16-KNN-Exercise.ipynb`  
  - `17-SVM-Project-Exercise.ipynb`  
  - `ML07-LogisticRegression.ipynb`, `ML08-LogisticRegMulticlass.ipynb`  
  - `ML09-NaiveBayesNLP.ipynb`, `ML10-KNN.ipynb`, `ML11-SVM.ipynb`  
- **Clustering**
  - `18-Kmeans-Clustering-Project-Exercise.ipynb`  
  - `19-DBSCAN-Project-Exercise.ipynb`  
  - `ML14-KMeans.ipynb`, `ML15-HierarchialClus.ipynb`, `ML16-DBSCAN.ipynb`  
- **Ensemble & Advanced**
  - `ML12-DecisionTree.ipynb`, `ML13-Randomforests.ipynb`  
  - `ML17-Boosting.ipynb`  
  - `ML19-PCA.ipynb` (Dimensionality reduction)  

### 4. **Datasets**
- `Advertising.csv` → Used for regression exercises  
- `AMES_Final_DF.csv` → Housing dataset for regression models  
- `application_record.csv` → Credit scoring dataset  
- `hotel_booking_data.csv` → Booking cancellation prediction  
- `heart.csv`, `hearing_test.csv` → Medical datasets for classification  
- `wine_fraud.csv`, `sonar.all-data.csv`, `mouse_viral_study.csv` → Specialized ML datasets  
- `CIA_Country_Facts.csv`, `country_iso_codes.csv` → Country-level data for clustering  

### 5. **Utilities**
- `savefile.joblib`, `saveobj.joblib` → Model persistence examples  
- `svm_margin_plot.py` → Custom visualization for SVM margins  
- `actual_vs_predicted.png`, `residuals_histogram.png` → Regression diagnostics  

---

## 🚀 How to Use
1. Clone the repository:
   ```bash
   git clone <repo-url>
   cd PracticeBasicML
   ```
2. Install dependencies:
   ```bash
   pip install -r requirements.txt
   ```
   *(Add a `requirements.txt` with numpy, pandas, matplotlib, seaborn, scikit-learn, etc.)*
3. Open notebooks:
   ```bash
   jupyter notebook
   ```
4. Explore datasets and run exercises in order for a progressive learning path.

---

## 🎯 Learning Path
1. **Data Foundations** → NumPy, Pandas, cleaning, grouping  
2. **Visualization** → Matplotlib, Seaborn, practice exercises  
3. **Regression & Classification** → Linear, Logistic, KNN, SVM  
4. **Clustering & Dimensionality Reduction** → KMeans, DBSCAN, PCA  
5. **Ensemble & Advanced ML** → Decision Trees, Random Forests, Boosting  


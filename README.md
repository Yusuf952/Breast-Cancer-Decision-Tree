# Breast-Cancer-Decision-Tree# Breast Cancer Diagnosis via Decision Trees

![MATLAB](https://img.shields.io/badge/MATLAB-Data%20Science-blue?logo=mathworks)
![Machine Learning](https://img.shields.io/badge/Machine%20Learning-Decision%20Trees-orange)
![Accuracy](https://img.shields.io/badge/Accuracy-~92%25-brightgreen)

## About the Project
This project was developed for the **Intelligent Systems** course. It implements a Machine Learning model to classify breast cancer tumors as either Malignant (M) or Benign (B) based on digitized image features of fine needle aspirates (FNA) of breast masses.

The core objective of this project is to demonstrate a clear understanding of the data science pipeline: from automated data ingestion and preprocessing to model training, evaluation, and visualization.

## Dataset
The project utilizes a medical dataset (similar to the UCI Wisconsin Diagnostic Breast Cancer dataset). 
* **Preprocessing:** Non-predictive features, such as Patient IDs, are automatically stripped during the data loading phase to prevent arbitrary correlations.
* **Feature Set:** Includes various computed metrics of cell nuclei.
* **Target Variable:** `Diagnosis` column.

## Methodology & Algorithm
* **Algorithm:** Decision Tree Classifier (`fitctree`).
* **Splitting Criterion:** The model relies on the **Gini Impurity** index to evaluate the quality of splits at each node.
* **Overfitting Prevention:** Tree pruning (`'Prune', 'on'`) is strictly enforced during training to remove statistically insignificant branches, ensuring the model generalizes well to unseen data.
* **Validation:** A `HoldOut` validation method (`cvpartition`) is used, splitting the dataset into **70% Training** and **30% Testing**.

## Results & Evaluation
The model achieves an average **accuracy of ~92%** on the unseen test set. 
To go beyond simple accuracy, a **Confusion Matrix** is generated at runtime to properly evaluate *False Positives* and *False Negatives*, which is a critical metric in medical diagnostic algorithms.

## How to Run
1. Clone this repository to your local machine.
2. Ensure you have **MATLAB** installed (with the Statistics and Machine Learning Toolbox).
3. Place the dataset (`kanser_verisi.csv` or `.data`) in the same directory as the script. The script features dynamic file detection and will automatically locate it.
4. Run the main `.m` script.
5. The console will output the accuracy, and two figures will be generated: the Decision Tree graph and the Confusion Matrix.

## Future Improvements (To-Do)
- [ ] Implement **K-Fold Cross Validation** to ensure metric stability across different data subsets.
- [ ] Test ensemble methods like **Random Forest** or **Gradient Boosting** to push the accuracy beyond 95%.
- [ ] Extract feature importance scores to determine which cell characteristics are the most vital indicators of malignancy.

---
*Developed by a Computer Engineering student with a strong focus on data-driven solutions and intelligent algorithms.*

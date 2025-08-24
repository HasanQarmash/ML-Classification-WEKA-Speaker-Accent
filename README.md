# Machine Learning for Classification using WEKA  

![Status](https://img.shields.io/badge/Project-Completed-brightgreen)  
![Tool](https://img.shields.io/badge/Tool-WEKA-blue)  
![Algorithms](https://img.shields.io/badge/Algorithms-DecisionTree%2C%20NaiveBayes%2C%20MLP-orange)  
![Dataset](https://img.shields.io/badge/Dataset-SpeakerAccentRecognition-lightgrey)  
![License](https://img.shields.io/badge/License-Academic-yellow)  

---

## 📌 Project Overview
This project demonstrates the application of **Machine Learning algorithms** for classification tasks using the **Speaker Accent Recognition Dataset**. The implementation and experiments were conducted in **WEKA**, focusing on comparing performance metrics of different algorithms under various hyperparameter configurations.  

---

## 📂 Dataset
- **Dataset used:** Speaker Accent Recognition Dataset  
- **Instances:** 329  
- **Attributes:** 13  
- **Task:** Predicting speaker accent from given features.  

Dataset preprocessing steps:
1. Discretization with different bin values (10, 15).  
2. Applied **5-fold cross-validation** for evaluation.  

---

## ⚙️ Methods & Experiments
1. **Decision Tree (J48)**  
   - Tested before and after discretization.  
   - Adjusted hyperparameters such as **batchSize** and **confidence factor**.  
   - Accuracy improved to **52.8%**.  

2. **Naïve Bayes**  
   - Used after data discretization.  
   - Parameters modified: `numDecimalPlaces`, `useKernelEstimator`.  
   - Accuracy remained unchanged at **59.2%**.  

3. **Multi-Layer Perceptron (MLP)**  
   - Applied with **5-fold cross-validation**.  
   - Adjusted learning rate and other hyperparameters.  
   - Achieved the **highest accuracy: 65.6%**.  

---

## 📊 Results Summary
| Algorithm       | Accuracy | Notes |
|-----------------|----------|-------|
| Decision Tree   | 52.8%    | Improved after tuning hyperparameters |
| Naïve Bayes     | 59.2%    | No significant improvement observed |
| MLP             | 65.6%    | Best performing model |

---

## 🏆 Conclusion
- The project provided hands-on experience with **WEKA** and understanding the effect of **hyperparameter tuning**.  
- **MLP** outperformed the other algorithms, achieving the highest classification accuracy.  
- Decision Trees showed improvements after tuning, while Naïve Bayes remained consistent.  

---

## 📖 Authors
- **Ahmad Hussin** (1210326)  
- **Hasan Qarmash** (1210611)  
- Instructor: *Yazan Abu Farha*  

---

## 🚀 How to Run
1. Install **WEKA**: [Download here](https://www.cs.waikato.ac.nz/ml/weka/downloading.html)  
2. Import the dataset (`dataset0.arff`).  
3. Apply the algorithms:
   - J48 Decision Tree  
   - Naïve Bayes  
   - MLP  
4. Modify hyperparameters and run experiments.  
5. Compare results using **Evaluation → Classifier output** in WEKA.  

---

## 📌 Keywords
`Machine Learning` `Classification` `WEKA` `Decision Tree` `Naïve Bayes` `MLP` `Speaker Accent Recognition`

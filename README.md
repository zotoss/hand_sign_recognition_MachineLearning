# Hand Sign Recognition Challenge (Sign Language MNIST)

A Machine Learning classification project for recognizing static American Sign Language (ASL) letters from grayscale hand-gesture images, developed as part of the Machine Learning course at the Department of Computer Science & Engineering, University of Ioannina.

---

## 📌 Project Overview
The objective of this project is twofold:
1. **Multi-class Image Classification:** Classify 24 static letters of the English alphabet (`A–Y`, excluding `J` and `Z` which require motion) using the **Sign Language MNIST** dataset.
2. **Hidden Phrase Challenge:** Decode an unseen sequence of hand-sign images into the corresponding hidden phrase using the best-performing trained model.

---

## 📊 Dataset & Preprocessing
* **Dataset:** [Sign Language MNIST](https://www.kaggle.com/datasets/datamunge/sign-language-mnist) (27,455 training images and 7,172 test images).
* **Input Representation:** Each sample is a `28 × 28` grayscale image flattened into a `784`-dimensional feature vector.
* **Preprocessing:**
  * Pixel intensity normalization from `[0, 255]` to `[0.0, 1.0]`.
  * Stratified `80% / 20%` train-validation split to preserve class distribution across all 24 letters.

---

## 🧠 Methodology & Models Evaluated
Several supervised classification algorithms and hyperparameter configurations were trained and compared using **Accuracy** and **Macro F1-Score**:
* **Support Vector Machines (SVM):** Linear, Cosine, and RBF kernels.
* **Tree-based & Ensemble Methods:** Decision Trees, Random Forest, Gradient Boosting / Bagging classifiers.
* *(Προαιρετικά πρόσθεσε όποιο άλλο μοντέλο δοκίμασες, π.χ. k-NN, Logistic Regression, MLP)*

---

## 🏆 Results
| Model | Validation Accuracy | Test Accuracy | Macro F1-Score |
| :--- | :---: | :---: | :---: |
| Decision Tree | `[XX.XX%]` | `[XX.XX%]` | `[0.XXXX]` |
| Random Forest | `[XX.XX%]` | `[XX.XX%]` | `[0.XXXX]` |
| **SVM (Best Model)** | **`[XX.XX%]`** | **`[XX.XX%]`** | **`[0.XXXX]`** |

> The best-performing model is serialized and saved in this repository as `best_model.pkl`.

---

## 📂 Repository Structure
```text
├── hand_sign_recognition_MachineLearning.ipynb   # Main Jupyter Notebook (EDA, training, evaluation)
├── best_model.pkl                                # Serialized best-performing classifier
├── american_sign_language.PNG                    # ASL alphabet reference chart
├── amer_sign2.png                                # Sample dataset visualization
├── amer_sign3.png                                # Sample dataset visualization
└── README.md                                     # Project documentation

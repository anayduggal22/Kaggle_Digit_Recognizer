# 🔢 Digit Recognizer — Kaggle Competition

![Python](https://img.shields.io/badge/Python-3.10-blue?style=flat-square&logo=python)
![Kaggle](https://img.shields.io/badge/Kaggle-Digit%20Recognizer-20BEFF?style=flat-square&logo=kaggle)
![scikit-learn](https://img.shields.io/badge/scikit--learn-RandomForest-F7931E?style=flat-square&logo=scikit-learn)
![Status](https://img.shields.io/badge/Status-Completed-brightgreen?style=flat-square)

> Classifying handwritten digits (0–9) from the MNIST dataset using Random Forest.  
> Part of my Phase 6 Data Science Roadmap.

---

## 📌 Problem Statement

Given 28×28 grayscale images of handwritten digits, predict the correct digit (0–9).  
Multi-class classification evaluated on accuracy.

---

## 📁 Project Structure

```
kaggle-digit-recognizer/
├── train.csv                    # Kaggle training data (42,000 images)
├── test.csv                     # Kaggle test data (28,000 images)
├── digit_recognizer.ipynb       # Main notebook
├── submission.csv               # Final Kaggle submission
├── sample_digits.png            # Sample digit visualizations
├── confusion_matrix.png         # Confusion matrix heatmap
├── wrong_predictions.png        # Misclassified digit examples
└── README.md
```

---

## 🔧 Approach

1. **Data exploration** — checked class distribution, confirmed balanced dataset
2. **Visualization** — plotted sample digits to understand the raw pixel data
3. **Normalization** — scaled pixel values from 0–255 to 0–1
4. **Model** — Random Forest with 200 estimators, all CPU cores (`n_jobs=-1`)
5. **Error analysis** — visualized misclassified digits to understand failure modes

---

## 📊 Sample Digits

![Sample Digits](sample_digits.png)

---

## 📉 Confusion Matrix

![Confusion Matrix](confusion_matrix.png)

---

## ❌ Misclassified Examples

![Wrong Predictions](wrong_predictions.png)

---

## 🤖 Model

- **Algorithm:** Random Forest Classifier (`n_estimators=200`)
- **Input:** 784 pixel features (28×28 flattened, normalized to 0–1)
- **Validation Accuracy:** ~0.9700
- **CV Accuracy (3-fold):** ~0.9650
- **Kaggle Score:** 0.96460

> **Note:** Random Forest on raw pixels is a strong baseline. CNNs (Phase 7) will push this above 0.99 by learning spatial patterns in the image — something RF can't do.

---

## 🚀 How to Run

```bash
git clone https://github.com/anayduggal22/kaggle-digit-recognizer
cd kaggle-digit-recognizer
python -m venv venv
venv\Scripts\activate
pip install pandas numpy matplotlib seaborn scikit-learn jupyter
jupyter notebook digit_recognizer.ipynb
```

---

## 📦 Dependencies

```
pandas
numpy
matplotlib
seaborn
scikit-learn
jupyter
```

---

*Part of my self-taught Data Science roadmap — Phase 6: Kaggle EDA + Portfolio*

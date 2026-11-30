# Artificial Audio Classifier

### Distinguishing Human and Artificial Speech Using Audio Features and Machine Learning

## About the Project

This project explores how machine learning can be used to classify audio recordings as Human or Artificial. We extract acoustic features from each recording and use them to train and compare different classification models.

The main features used are Mel-Frequency Cepstral Coefficients (MFCCs) and amplitude kurtosis.

## Dataset

- **Source:** [Human and Non-Human Voices – Kaggle](https://www.kaggle.com/datasets/aabdurazzoq/human-and-nonhuman-voices)
- **Total recordings:** 2,000
- **Human:** 1,000
- **Artificial:** 1,000

*Note: The dataset describes the Artificial recordings as student-recorded audio. It does not confirm that they are AI-generated.*

## Models Used

- Logistic Regression
- XGBoost
- Random Forest
- Support Vector Machine (SVM)

## Tools and Libraries

Python, Jupyter Notebook, Librosa, NumPy, Pandas, SciPy, Matplotlib, Seaborn and Scikit-learn.

## Results

| Model | Accuracy |
|---|---:|
| Logistic Regression | 87.78% |
| XGBoost | 91.02% |
| Random Forest | 89.53% |
| **SVM** | **93.77%** |

SVM achieved the highest accuracy in our comparison.

## Repository Contents

- `notebooks/` – Jupyter Notebook containing the project implementation and analysis.
- `report/` – Final project report.
- `results/` – Graphs and model evaluation results.

## How to Run

1. Download the dataset from the Kaggle link above.
2. Open the notebook in Google Colab or Jupyter Notebook.
3. Install the required libraries.
4. Update the dataset path in the notebook.
5. Run the notebook cells in order.

## Demonstration

[Watch the Project Demonstration Video](https://drive.google.com/file/d/1o_9Qn5pfaohtE8JDKiqVuMAQq8570ohL/view?usp=drive_link)

## Team Members

- Kashif Rahiman Shaik - SE24UCSE064
- Pujita Tirumani - SE24UCSE063
- Namratha Hannah - SE24UCSE104
- Satya Harini - SE24UCSE065

**Course:** CS5113 – Essentials of Data Science

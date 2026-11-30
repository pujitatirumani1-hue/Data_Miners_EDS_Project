# Dataset Description

## Dataset Source

The project uses the publicly available **Human and Non-Human Voices** dataset from Kaggle.

- **Dataset:** Human and Non-Human Voices
- **Author:** aabdurazzoq
- **Source:** [Kaggle Dataset](https://www.kaggle.com/datasets/aabdurazzoq/human-and-nonhuman-voices)

## Dataset Overview

The downloaded dataset contains multiple folders. For this project, we selected two categories:

| Category | Number of Audio Files |
|---|---:|
| Human | 1,000 |
| Artificial | 1,000 |
| **Total** | **2,000** |

An additional unlabeled folder present in the downloaded dataset was excluded from the analysis.

## Data Preparation

The following preprocessing steps were performed:

1. Selected the Human and Artificial audio folders.
2. Loaded the audio recordings using Librosa.
3. Resampled the audio to 16,000 Hz.
4. Extracted amplitude kurtosis and 13 MFCC coefficients from each recording.
5. Calculated the mean and standard deviation of each MFCC coefficient.

This resulted in 27 numerical features for each audio recording: one amplitude kurtosis feature and 26 MFCC-based features.

## Dataset Usage

The extracted features were used for exploratory data analysis, statistical testing, model training and evaluation.

The dataset was divided into training and testing sets using a stratified 80:20 split.

## Important Note

The dataset documentation describes the Artificial recordings as student-recorded audio associated with attempts to cheat in an oral English test. It does not establish that these recordings are AI-generated.

Therefore, the project uses the original Human and Artificial labels without interpreting them as verified human and AI-generated speech.

## Accessing the Dataset

The original audio files are not included in this repository. They can be downloaded directly from the Kaggle source linked above.

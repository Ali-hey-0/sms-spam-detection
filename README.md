# SMS Spam Detection

A machine learning project designed to identify and classify SMS (Short Message Service) messages as either "spam" or "ham" (legitimate). This repository provides end-to-end workflows including data preprocessing, feature engineering, model training, evaluation, and deployment for spam detection using Python and popular ML libraries.

---

## Table of Contents

- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Installation](#installation)
- [Usage](#usage)
- [Project Structure](#project-structure)
- [Model Performance](#model-performance)
- [Contributing](#contributing)
- [License](#license)
- [Acknowledgments](#acknowledgments)

---

## Overview

The proliferation of spam messages is a significant issue for users and service providers. This project implements a supervised machine learning approach to automatically flag spam messages, increasing user security and reducing unwanted notifications. The solution leverages NLP and classification algorithms to achieve high accuracy.

---

## Features

- **Data Preprocessing:** Cleans and tokenizes SMS text data, removes stop words and applies stemming.
- **Feature Extraction:** Uses TF-IDF vectorization for converting text to numeric features.
- **Model Training:** Trains several classifiers, including Logistic Regression, Naive Bayes, and SVM.
- **Evaluation:** Reports metrics such as accuracy, precision, recall, F1-score, and confusion matrix.
- **Prediction:** Provides functions for predicting new SMS messages.
- **Visualization:** Includes data exploration and result visualization scripts.
- **Deployment Ready:** Modular design for easy integration into web or mobile backends.

---

## Tech Stack

- **Programming Language:** Python 3.x
- **Libraries:**
  - `pandas` for data manipulation
  - `numpy` for numerical operations
  - `scikit-learn` for model building and evaluation
  - `nltk` for text preprocessing and NLP
  - `matplotlib`/`seaborn` for data visualization
  - `joblib` or `pickle` for model serialization

---

## Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/Ali-hey-0/sms-spam-detection.git
   cd sms-spam-detection
   ```

2. **Create a virtual environment (optional but recommended)**
   ```bash
   python -m venv venv
   source venv/bin/activate  # On Windows: venv\Scripts\activate
   ```

3. **Install dependencies**
   ```bash
   pip install -r requirements.txt
   ```

---

## Usage

### 1. Data Preparation

- Place your SMS dataset (CSV format with columns: `label`, `message`) in the project directory.

### 2. Training the Model

```bash
python train.py --data data/spam.csv
```

- The script will preprocess the data, train the model, and save the trained model as `model.joblib`.

### 3. Predicting New Messages

```python
from predict import predict_message

result = predict_message("Congratulations! You've won a free ticket.")
print(result)  # Output: 'spam' or 'ham'
```

### 4. Evaluation & Visualization

```bash
python evaluate.py
```

- View accuracy, confusion matrix, and other evaluation metrics.

---

## Project Structure

```
sms-spam-detection/
│
├── data/
│   └── spam.csv
├── models/
│   └── model.joblib
├── src/
│   ├── preprocess.py
│   ├── train.py
│   ├── predict.py
│   └── evaluate.py
├── requirements.txt
├── README.md
└── LICENSE
```

---

## Model Performance

| Model                | Accuracy | Precision | Recall | F1-Score |
|----------------------|----------|-----------|--------|----------|
| Logistic Regression  | 0.98     | 0.98      | 0.97   | 0.97     |
| Naive Bayes          | 0.97     | 0.97      | 0.96   | 0.96     |
| SVM                  | 0.98     | 0.98      | 0.97   | 0.97     |

*Note: Metrics may vary depending on data splits and preprocessing.*

---

## Contributing

Contributions, issues, and feature requests are welcome!

1. Fork the repo and create your branch: `git checkout -b feature/your-feature`
2. Commit your changes: `git commit -am 'Add new feature'`
3. Push to the branch: `git push origin feature/your-feature`
4. Open a pull request

Please follow established naming conventions and code patterns.

---

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for more information.

---

## Acknowledgments

- [UCI SMS Spam Collection Dataset](https://archive.ics.uci.edu/ml/datasets/sms+spam+collection)
- scikit-learn, NLTK, and contributors

---

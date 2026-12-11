# Machine Learning & Deep Learning Projects

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.x-blue?logo=python&logoColor=white" alt="Python">
  <img src="https://img.shields.io/badge/Machine%20Learning-Projects-orange" alt="Machine Learning">
  <img src="https://img.shields.io/badge/Deep%20Learning-Exploration-purple" alt="Deep Learning">
  <img src="https://img.shields.io/badge/Jupyter-Notebooks-F37626?logo=jupyter&logoColor=white" alt="Jupyter">
  <img src="https://img.shields.io/badge/Status-Continuously%20Expanding-success" alt="Status">
</p>

<p align="center">
  <b>A hands-on collection of Machine Learning and Deep Learning projects built while exploring algorithms, data, neural networks, and real-world applications.</b>
</p>

---

## About This Repository

This repository is a collection of practical implementations covering the fundamentals and progressively more advanced concepts of Machine Learning and Deep Learning.

It started as a way to understand how machine learning algorithms work beyond theory — experimenting with datasets, preprocessing techniques, model training, evaluation, and prediction.

Over time, it expanded into projects involving Natural Language Processing, Computer Vision, Unsupervised Learning, Neural Networks, and Sequence Models.

Each project explores a different problem, dataset, or modelling approach, with an emphasis on learning by implementation.

**The goal is simple: understand the concepts, build them, experiment with them, and keep improving.**

## Areas of Exploration

| Domain | Concepts |
|---|---|
| Supervised Learning | Classification, Regression, Model Evaluation |
| Unsupervised Learning | Clustering, K-Means, Customer Segmentation |
| Natural Language Processing | Text Classification, Sentiment Analysis, TF-IDF |
| Deep Learning | Neural Networks, Backpropagation, Regularization |
| Computer Vision | CNNs, Image Classification, Handwritten Digit Recognition |
| Sequence Modelling | LSTM, Time-Series Forecasting |
| Recommendation Systems | Content-Based Recommendation |
| OCR | Handwritten Text and Character Recognition |

---

## Project Collection

### 01. Fundamentals & Classical Machine Learning

| # | Project | Key Concepts |
|---|---|---|
| 01 | [Iris Flower Classification](./01_Iris_Classification/) | Decision Trees, Multi-class Classification |
| 02 | [Titanic Survival Prediction](./02_Titanic_Survival/) | Logistic Regression, Feature Engineering |
| 03 | [House Price Prediction](./03_House_Price_Prediction/) | Linear Regression, Regression Metrics |
| 04 | [Wine Quality Prediction](./04_Wine_Quality/) | Random Forest, Feature Importance |
| 05 | [Spam Detection](./05_Spam_Detection/) | NLP, Text Classification |
| 06 | [Fake News Detection](./06_Fake_News_Detection/) | TF-IDF, Passive Aggressive Classifier |
| 07 | [Twitter Sentiment Analysis](./07_Twitter_Sentiment/) | Text Processing, Sentiment Analysis |
| 08 | [Waiter's Tip Prediction](./08_Waiters_Tip_Prediction/) | Linear Regression, Statistical Analysis |
| 09 | [Customer Segmentation](./10_Customer_Segmentation/) | K-Means, Unsupervised Learning |
| 10 | [Loan Approval Prediction](./11_Loan_Approval_Prediction/) | Random Forest, Classification |
| 11 | [Heart Disease Prediction](./12_Heart_Disease_Prediction/) | KNN, Logistic Regression, ROC-AUC |

### 02. Neural Networks & Deep Learning

| # | Project | Key Concepts |
|---|---|---|
| 12 | [Handwritten Digit Recognition](./15_Recognizing_Handwritten_Digits/) | K-Nearest Neighbors |
| 13 | [Handwritten Digit Identification](./16_Identifying_Handwritten_Digits/) | Neural Networks, TensorFlow, Keras |
| 14 | [Handwritten Digit Classification](./17_Classifying_Handwritten_Digits/) | CNNs, Image Classification |
| 15 | [Sequential Neural Network](./18_Sequential_Model/) | Dense Layers, Dropout, Early Stopping |
| 16 | [Image Classification](./20_Image_Classification_CNN/) | CNNs, CIFAR-10 |

### 03. Advanced Applications

| # | Project | Key Concepts |
|---|---|---|
| 17 | [Movie Recommendation System](./19_Movie_Recommendation_System/) | Content-Based Filtering, Text Vectorization |
| 18 | [Stock Price Prediction](./21_Stock_Price_Prediction_LSTM/) | LSTM, Time-Series Forecasting |
| 19 | [Deep Learning OCR – Handwritten Digits](./23_Deep_Learning_OCR_Handwritten_Digits/) | Deep Learning, OCR |
| 20 | [Deep OCR System](./24_Deep_OCR_System/) | PyTorch, Computer Vision, OCR |

---

## Technology Stack

### Programming & Development
- Python
- Jupyter Notebook

### Data Science & Numerical Computing
- NumPy
- Pandas
- SciPy

### Data Visualization
- Matplotlib
- Seaborn

### Machine Learning
- Scikit-learn

### Deep Learning
- TensorFlow
- Keras
- PyTorch

### Natural Language Processing
- NLTK
- TF-IDF
- Text Vectorization

### Computer Vision
- Convolutional Neural Networks
- Image Processing
- OCR

---

## Machine Learning Workflow

Most projects follow a structured experimentation process:

1. **Data Collection** — Load the dataset and understand its structure.
2. **Exploratory Data Analysis** — Identify patterns, distributions, relationships, and anomalies.
3. **Data Preprocessing** — Handle missing values, encode categorical variables, and prepare features.
4. **Feature Engineering** — Transform and select relevant features.
5. **Model Development** — Choose an appropriate algorithm and train the model.
6. **Evaluation** — Analyse model performance using suitable metrics.
7. **Visualization** — Interpret results through plots, graphs, and evaluation matrices.
8. **Prediction** — Test the trained model on unseen or new inputs.

The exact workflow varies depending on the problem and algorithm.

---

## Evaluation Techniques

The projects explore different evaluation methods depending on the learning task.

**Classification**
- Accuracy
- Precision
- Recall
- F1-score
- Confusion Matrix
- ROC Curve and AUC

**Regression**
- Mean Absolute Error (MAE)
- Mean Squared Error (MSE)
- Root Mean Squared Error (RMSE)
- R² Score

**Clustering**
- Elbow Method
- Silhouette Score

**Statistical Analysis**
- Correlation Analysis
- Pearson Correlation
- Chi-Square Test
- Independent T-Test

---

## Getting Started

### 1. Clone the repository

```bash
git clone https://github.com/dk0204-tech/Beginner_ML.git
```

### 2. Navigate into the project

```bash
cd Beginner_ML
```

### 3. Create a virtual environment (recommended)

```bash
python -m venv .venv
```

Activate it:

**Windows**
```bash
.venv\Scripts\activate
```

**Linux / macOS**
```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Launch Jupyter Notebook

```bash
jupyter notebook
```

Open the project folder you want to explore and run its notebook.

---

## Repository Structure

```text
Beginner_ML/
│
├── 01_Iris_Classification/
├── 02_Titanic_Survival/
├── 03_House_Price_Prediction/
├── 04_Wine_Quality/
├── 05_Spam_Detection/
├── 06_Fake_News_Detection/
├── 07_Twitter_Sentiment/
├── 08_Waiters_Tip_Prediction/
│
├── 10_Customer_Segmentation/
├── 11_Loan_Approval_Prediction/
├── 12_Heart_Disease_Prediction/
│
├── 15_Recognizing_Handwritten_Digits/
├── 16_Identifying_Handwritten_Digits/
├── 17_Classifying_Handwritten_Digits/
├── 18_Sequential_Model/
├── 19_Movie_Recommendation_System/
├── 20_Image_Classification_CNN/
├── 21_Stock_Price_Prediction_LSTM/
│
├── 23_Deep_Learning_OCR_Handwritten_Digits/
├── 24_Deep_OCR_System/
│
├── datasets/
├── requirements.txt
├── .gitignore
└── README.md
```

---

## Learning Philosophy

This repository is not intended to be a collection of finished, production-ready ML systems.

It is a record of practical learning and experimentation — from understanding basic algorithms to exploring neural architectures and more complex applications.

Some projects focus on understanding individual concepts, while others combine multiple techniques to solve a problem.

There is always something new to experiment with, optimize, or understand better.

**Learn. Implement. Experiment. Repeat.**

---

## Author

**Puneeth Ram**

Computer Science Undergraduate | Machine Learning & AI Enthusiast

- GitHub: [@dk0204-tech](https://github.com/dk0204-tech)

---

<p align="center">
  <i>Built through curiosity, experimentation, and a continuous interest in understanding how intelligent systems work.</i>
</p>

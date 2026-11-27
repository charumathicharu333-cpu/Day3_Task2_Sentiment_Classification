# 💬 Sentiment Analysis Using Machine Learning

## 📌 Project Overview

This project implements a beginner-friendly **Sentiment Analysis model** using Python and Machine Learning.

The model analyzes text reviews and classifies them into two sentiment categories:

- 😊 Positive
- 😞 Negative

The project uses **TF-IDF Vectorization** to convert text into numerical features and a **Support Vector Machine (SVM)** classifier to predict sentiment.

## 🎯 Objectives

- Understand text classification using Machine Learning.
- Convert text data into numerical features using TF-IDF.
- Train an SVM classification model.
- Evaluate model performance using accuracy and classification metrics.
- Predict sentiments for new text reviews.

## 🛠️ Technologies Used

| Technology | Purpose |
|---|---|
| Python | Programming language |
| Pandas | Data manipulation |
| Scikit-learn | Machine Learning |
| TF-IDF | Text feature extraction |
| Linear SVM | Sentiment classification |
| Jupyter Notebook | Development environment |

## 📂 Project Structure

```text
Sentiment-Analysis/
│
├── Day3_Task2_Sentiment_Classification.ipynb
├── README.md
└── requirements.txt
```

## ⚙️ Workflow

1. Created a sample dataset containing positive and negative reviews.
2. Separated text features and sentiment labels.
3. Split the dataset into training and testing sets.
4. Converted text into numerical features using TF-IDF.
5. Trained a Linear Support Vector Machine (SVM) model.
6. Evaluated the model using accuracy and classification report.
7. Predicted sentiments for new text reviews.

## 🧠 Machine Learning Algorithm

**Support Vector Machine (SVM)**

SVM is a supervised machine learning algorithm used for classification.

In this project, the SVM model learns patterns from labeled text reviews and predicts whether a new review expresses positive or negative sentiment.

## 📊 Sample Predictions

| Text Review | Predicted Sentiment |
|---|---|
| This product is excellent | Positive |
| I hate this service | Negative |
| Very nice and wonderful | Positive |
| The quality is terrible | Negative |

*These are example predictions; actual model results may vary.*

## 🚀 How to Run the Project

### 1. Install the required libraries

```bash
pip install pandas scikit-learn jupyter
```

### 2. Open Jupyter Notebook

```bash
jupyter notebook
```

### 3. Open the notebook

Open `Day3_Task2_Sentiment_Classification.ipynb`.

### 4. Run the cells

Execute each notebook cell from top to bottom.

## 📈 Learning Outcomes

- Gained practical experience in text classification.
- Learned TF-IDF text vectorization.
- Implemented an SVM classification model.
- Practiced training and testing machine learning models.
- Learned basic model evaluation techniques.

## 🔮 Future Improvements

- Use a larger real-world review dataset.
- Include neutral sentiment classification.
- Compare SVM with Decision Tree and Naive Bayes.
- Build a simple web application using Streamlit.
- Improve model performance with preprocessing and tuning.

## 👩‍💻 Author

**Charumathi S**

B.E. Computer Science and Engineering

## 🏷️ Tags

`Python` `MachineLearning` `SentimentAnalysis` `SVM` `TFIDF` `ScikitLearn` `NLP` `BeginnerProject`

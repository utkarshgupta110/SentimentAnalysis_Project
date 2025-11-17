# 📝🔍 Amazon Product Reviews — Sentiment Analysis (Final Year Project)

This project performs Sentiment Analysis on Amazon product reviews using reservoir sampling, TF-IDF vectorization, Logistic Regression, a modern HTML-based prediction card, and an interactive mini UI inside Jupyter Notebook. This project is suitable for final-year college submissions and integrates with a Product Recommendation System.

---

## 📘 Project Overview

This system classifies Amazon reviews as:
- Positive 😊
- Negative 😡

The dataset (train.ft.txt.bz2, ~512MB, millions of reviews) is extremely large, so the system uses:
- Streaming from compressed .bz2
- Reservoir sampling for random selection
- Efficient TF-IDF vectorization
- Logistic Regression classifier (fast + high accuracy)

The notebook includes a mini UI and HTML output for clean visualization.

---

## ⭐ Features

- Handles very large datasets
- Memory-safe reservoir sampling
- Offline text cleaning (no external downloads)
- TF-IDF with unigrams and bigrams
- Logistic Regression with 90–93% accuracy
- HTML prediction card (input, cleaned text, confidence bar)
- Mini interactive UI inside Jupyter (textarea + buttons)
- Saves model + vectorizer for reuse

---

## 📂 Project Structure

SentimentAnalysis_Project  
│  
├── data  
│   ├── train.ft.txt.bz2  
│   └── test.ft.txt.bz2  
│  
├── notebooks  
│   └── sentiment_analysis.ipynb  
│  
├── models  
│   ├── sentiment_model.joblib  
│   └── tfidf_vectorizer.joblib  
│  
├── requirements.txt  
├── README.md  
└── .gitignore  

---

## ⚙️ Installation Guide

Step 1 — Clone the repository  
git clone https://github.com/YOUR-USERNAME/SentimentAnalysis_Project.git  
cd SentimentAnalysis_Project  

Step 2 — Create virtual environment  
python -m venv venv  

Activate (Windows):  
venv\Scripts\activate  

Activate (Mac/Linux):  
source venv/bin/activate  

Step 3 — Install dependencies  
pip install -r requirements.txt  

---

## 🧾 requirements.txt

pandas  
numpy  
scikit-learn  
joblib  
tqdm  
ipywidgets  
IPython  
rich  

---

## 📥 Dataset

Download from Kaggle: Amazon Reviews Polarity Dataset (bittlingmayer/amazonreviews)

Files required:
- train.ft.txt.bz2
- test.ft.txt.bz2

Place them inside:  
data/

Format per line:
__label__1 worst product ever  
__label__2 amazing quality and price  

Label meaning:
- __label__1 → Negative  
- __label__2 → Positive  

---

## 🚀 How to Run the Project

1. Open Jupyter Notebook  
2. Open notebooks/sentiment_analysis.ipynb  
3. Run all cells in order  
4. Model will train and save  
5. Use prediction function and interactive UI  

---

## 🧠 Model Details

Text Preprocessing:
- Lowercase
- Remove URLs
- Remove punctuation
- Remove stopwords
- Remove extra spaces
- Regex-based cleaning

TF-IDF Vectorizer:
- max_features = 10000
- ngram_range = (1, 2)

Classifier:
- Logistic Regression
- Expected accuracy: 90–93%

---

## 🎨 HTML Prediction Card

The notebook includes a function that shows:
- Input text
- Cleaned text
- Predicted sentiment
- Confidence percentage
- Color-coded confidence bar
- Timestamp

Example output:
Positive 😊 (97% confidence)

---

## 🖥️ Interactive Mini UI

The notebook includes a built-in UI with:
- HTML card output

This UI is perfect for viva, demos, and presentations.

---

## 📊 Model Evaluation

Metrics included:
- Accuracy
- Precision
- Recall
- F1-score
- Confusion matrix

Expected accuracy:
90–93%

---

## 🧩 Troubleshooting

If UI doesn’t work:  
→ Run model training/loading cells first  

If memory error:  
→ Reduce SAMPLE_SIZE from 300k to 100k  

If UnicodeDecodeError:  
→ Ensure dataset uses UTF-8  

---

## 📜 .gitignore

data/  
models/  
.venv/  
__pycache__/  
*.joblib  
*.bz2  
*.pyc  
.ipynb_checkpoints/  
.DS_Store  

---

## 🧑‍💻 Author

Utkarsh Gupta  
B.Tech CSE (Data Science & AI)  
Shri Ramswaroop Memorial University  
Lucknow, India  

---

## 🪪 License

Educational and academic use. Reuse allowed with credit.

---

## ⭐ Future Enhancements

- Upgrade to BERT or DistilBERT
- Streamlit web UI
- Flask/FastAPI backend deployment
- Sentiment score instead of binary prediction
- Multi-emotion classification
- Integration with recommendation system

---

## 🔗 Example GitHub Link

https://github.com/utkarshgupta110/SentimentAnalysis_Project

# ✈️ Sentiment Analysis on US Airline Reviews using LSTM

A Deep Learning project that classifies airline tweets into **Positive** and **Negative** sentiments using a Long Short-Term Memory (LSTM) neural network built with **TensorFlow/Keras**.

---

## 📖 Overview

This project performs binary sentiment classification on customer tweets related to US airlines. It demonstrates the complete Natural Language Processing (NLP) pipeline, including text preprocessing, tokenization, sequence padding, model training, and prediction using an LSTM network.

---

## 🚀 Features

* Binary sentiment classification (Positive / Negative)
* Text preprocessing and tokenization
* Sequence padding
* LSTM-based deep learning model
* Accuracy and Loss visualization
* Predict sentiment for custom user input

---

## 🛠️ Technologies Used

* Python
* TensorFlow / Keras
* Pandas
* Matplotlib

---

## 📁 Project Structure

```
Sentiment-Analysis/
│
├── images/
│   ├── accuracy_plot.png
│   └── loss_plot.png
│
├── notebook/
│   └── Sentiment Analysis.ipynb
│
├── src/
│   └── sentiment_analysis.py
│
├── README.md
├── requirements.txt
└── .gitignore
```

---

## 📊 Dataset

This project uses the **Twitter US Airline Sentiment Dataset**.

Download the dataset from Kaggle:

https://www.kaggle.com/datasets/crowdflower/twitter-airline-sentiment

After downloading, extract **Tweets.csv** and place it in the project root directory.

Example:

```
Sentiment-Analysis/
│
├── Tweets.csv
├── src/
├── notebook/
├── README.md
```

---

## ⚙️ Installation

### 1. Clone the repository

```bash
git clone https://github.com/EliteX05/Sentiment-Analysis.git
```

### 2. Navigate to the project

```bash
cd Sentiment-Analysis
```

### 3. Create a virtual environment (Recommended)

**Windows**

```bash
python -m venv venv
venv\Scripts\activate
```

**Linux / macOS**

```bash
python3 -m venv venv
source venv/bin/activate
```

### 4. Install the required packages

```bash
pip install -r requirements.txt
```

---

## ▶️ Running the Project

Once the dataset has been downloaded and placed inside the project folder, run:

```bash
python src/sentiment_analysis.py
```

---

## 🧠 Model Architecture

The model consists of:

* Embedding Layer
* SpatialDropout1D
* LSTM Layer
* Dropout Layer
* Dense Output Layer (Sigmoid Activation)

**Loss Function**

* Binary Crossentropy

**Optimizer**

* Adam

---

## 📈 Results

The model generates the following visualizations during training:

* Training Accuracy
* Validation Accuracy
* Training Loss
* Validation Loss

### Accuracy Plot

![Accuracy Plot](images/accuracy_plot.png)

### Loss Plot

![Loss Plot](images/loss_plot.png)

---

## 💬 Example Predictions

### Example 1

**Input**

```
I enjoyed my journey on this flight.
```

**Prediction**

```
Positive
```

---

### Example 2

**Input**

```
This is the worst flight experience of my life!
```

**Prediction**

```
Negative
```

---

## 🔮 Future Improvements

* Perform advanced text preprocessing
* Add Train/Test Split
* Save the trained model
* Add Precision, Recall and F1-Score evaluation
* Build a Flask or Streamlit web interface
* Deploy the model online

---

## 👨‍💻 Author

**Manish Haldar**

GitHub: https://github.com/EliteX05

LinkedIn: https://www.linkedin.com/in/manish-haldar/

---

## 📜 License

This project is intended for educational and learning purposes.

# 📧 Email Spam Detection using NLP & Machine Learning

> **Goal:** Classify emails/messages as **Spam** or **Ham** using Natural Language Processing (NLP) and Machine Learning, aiming to reduce manual filtering effort, improve productivity, and mitigate phishing risks.

---

## 📌 Problem Statement

Unwanted spam emails clutter inboxes, waste time, and increase security risks.  
The objective of this project is to develop an **automated spam detection system** that can accurately identify spam messages while minimizing false positives.

---

## 🧠 Hypothesis → Analysis → Insights → Actions (Mu Sigma Framework)

### **1. Hypothesis**
If we clean, preprocess, and transform email text into meaningful numerical features, a machine learning model can learn to **differentiate spam from ham** with high accuracy.

---

### **2. Analysis**

#### **Dataset**
- **Source:** [SMSSpamCollection Dataset](https://archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection)
- **Size:** 5,572 messages labeled as `spam` or `ham`.
- **Format:** Tab-separated values (`label`, `messages`).

#### **Exploratory Data Analysis**
- No missing values.
- Imbalanced dataset (more ham messages than spam).
- Spam often contains promotional or urgent words.

#### **Preprocessing**
- Lowercasing text.
- Removing punctuation, numbers, and stopwords.
- Applying **stemming** to normalize words.
- Converting text to numerical features using **TF-IDF Vectorization**.

#### **Modeling**
- Tested models:  
  - Naïve Bayes (MultinomialNB) ✅ *(Best performer)*
  - Logistic Regression
  - Random Forest
- **Evaluation Metrics:** Accuracy, Precision, Recall, F1-score.
- Selected **Naïve Bayes** for its speed and strong performance on text classification.

---

### **3. Insights**
- Spam emails often contain high-impact words like:
  - `"win"`, `"free"`, `"urgent"`, `"claim"`, `"congratulations"`.
- Spam messages are shorter but have higher **keyword density**.
- Naïve Bayes achieved:
  - **Accuracy:** ~98%
  - **Precision:** High → very few genuine mails flagged as spam.

---

### **4. Actions**
- Integrate into email server to auto-flag spam.
- Reduce spam load by **90%+**, improving productivity and reducing phishing exposure.
- Retrain periodically with fresh data to adapt to evolving spam tactics.

---

## 📊 Visual Highlights

| Metric      | Value |
|-------------|-------|
| Accuracy    | ~98%  |
| Precision   | High  |
| Recall      | High  |
| F1-score    | High  |

---

## 🚀 Installation & Usage

```bash
# Clone repository
git clone https://github.com/yourusername/email-spam-detection.git
cd email-spam-detection

# Install dependencies
pip install -r requirements.txt

# Run the notebook
jupyter notebook Email_Spam_Detection.ipynb
```

---

## 📂 Project Structure

```
📁 Email-Spam-Detection
│-- 📄 README.md
│-- 📄 requirements.txt
│-- 📄 Email_Spam_Detection.ipynb
│-- 📄 SMSSpamCollection
```

---

## 🛠 Tech Stack
- **Language:** Python
- **Libraries:** Pandas, NumPy, Scikit-learn, Matplotlib, Seaborn, NLTK
- **ML Algorithms:** Naïve Bayes, Logistic Regression, Random Forest
- **NLP Techniques:** Tokenization, Stopword Removal, Stemming, TF-IDF

---

## 🔮 Future Improvements
- Use **LSTM/Transformer models** for better contextual understanding.
- Add **URL/domain reputation checks**.
- Build a **web app** for live email spam detection.

---

## 📌 References
- [UCI Machine Learning Repository - SMS Spam Collection](https://archive.ics.uci.edu/ml/datasets/SMS+Spam+Collection)
- [Scikit-learn Documentation](https://scikit-learn.org/stable/)
- [NLTK Documentation](https://www.nltk.org/)

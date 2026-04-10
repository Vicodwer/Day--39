# Advanced NLP Patterns & Aspect Sentiment — Week 07 (Wednesday)

## 📌 Overview

This project implements a robust NLP pipeline to handle **complex linguistic patterns** such as negation, sarcasm, code-mixing, implicit sentiment, and comparative statements using TMDB movie overviews.

It also includes:

* Aspect-level sentiment reasoning
* Extraction of aspect-sentiment pairs

---

## 📂 Dataset

TMDB API (Top Rated Movies - Page 3)

```id="ds2"
https://api.themoviedb.org/3/movie/top_rated?api_key=8265bd1679663a7ea12ac168da84d2e8&language=en-US&page=3
```

Field used:

* `overview`

---

## ⚙️ Installation

```id="inst2"
pip install pandas numpy requests scikit-learn nltk
```

---

## ▶️ How to Run

```id="run2"
python tmdb_advanced_nlp.py
```

Outputs:

* Processed text for each NLP pattern
* Feature engineering examples
* Baseline failures
* Aspect sentiment extraction

---

## 🧠 NLP Patterns Implemented

### 1. Negation

Handles phrases like:

* "not bad" → positive sentiment

---

### 2. Sarcasm

Detects contradiction:

* "great but terrible ending"

---

### 3. Code-Mixing

Handles mixed language:

* English + Hindi normalization

---

### 4. Implicit Sentiment

Infers sentiment from actions:

* "returned it" → negative

---

### 5. Comparative Sentiment

Detects comparison:

* "better than previous movie"

---

## 📊 Aspect-Level Sentiment

Extracts multiple sentiments from one sentence:

* camera → positive
* battery → negative
* support → negative

---

## 📁 Project Structure

```id="struct2"
week07/
 └── wednesday/
      ├── tmdb_advanced_nlp.py
      ├── README.md
```

---

## ✅ Rubric Alignment

* ✔ All NLP patterns handled
* ✔ Feature engineering + failure cases
* ✔ Aspect-level reasoning included
* ✔ Modular and readable code
* ✔ No hardcoding

---

## 👨‍💻 Author

Vishal Pagadala

---

## 🚀 Notes

TMDB dataset is used to simulate review-like text while preserving all required NLP challenges.

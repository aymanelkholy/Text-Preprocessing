# ✅ Text Preprocessing Pipeline

This project implements a complete Natural Language Processing (NLP) text preprocessing pipeline designed to clean, normalize, and prepare raw text data for Machine Learning tasks such as text classification and sentiment analysis.

---

## 1️⃣ Text Normalization

- Convert text to lowercase  
- Remove unnecessary whitespace  
- Standardize special characters  

---

## 2️⃣ Noise Removal

- Remove URLs (`http://...`, `https://...`)  
- Remove email addresses  
- Remove hashtags (or optionally extract hashtag content)  
- Remove user mentions (`@username`)  
- Remove HTML tags (if present)  

---

## 3️⃣ Text Cleaning

- Remove punctuation  
- Remove non-alphanumeric characters  
  *(except meaningful symbols like `_` in usernames)*  
- Replace numeric values with placeholders:
  - `YEAR` → for years (e.g., 2023)
  - `NUMBER` → for other numeric values  

---

## 4️⃣ Spelling Correction

Correct misspelled words using:

- Dictionary-based correction  
- Spell-check libraries (e.g., `SymSpell`, `TextBlob`)  

---

## 5️⃣ Tokenization

Split cleaned text into individual tokens (words).

---

## 6️⃣ Repeated Letter Normalization

Reduce elongated words:

- `soooo` → `so`  
- `loooove` → `love`  

---

## 7️⃣ Part-of-Speech (POS) Tagging

Assign grammatical categories to each token:

- Noun  
- Verb  
- Adjective  
- Adverb  

---

## 8️⃣ Lemmatization

Convert words to their base (dictionary) form:

- `running` → `run`  
- `better` → `good`  
- `things` → `thing`  

---

# ✅ Final Output

The pipeline produces:

- Cleaned tokens  
- Normalized words  
- Reduced noise  
- Structured text ready for:
  - Machine Learning
  - Text Classification
  - Sentiment Analysis
  - Feature Extraction (TF-IDF / Word Embeddings)

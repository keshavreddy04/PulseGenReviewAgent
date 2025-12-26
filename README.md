# PulseGenReviewAgent
# 📌 Pulsegen Play Store Review Intelligence Agent

### 🚀 Problem Statement  
Pulsegen wants an **AI-powered agent** that:
- Collects **daily Google Play Store reviews**
- Treats each day as a **batch**
- Automatically discovers meaningful **user topics**
- Merges similar topics intelligently (high recall)
- Maintains **stable topic taxonomy**
- Detects **new/emerging topics**
- Builds a **T-30 → T trend report** showing topic frequency over time

This project implements that end-to-end.

---

## ✅ What This System Does
✔️ Fetches reviews from Google Play Store  
✔️ Cleans & preprocesses text  
✔️ Uses **Gemini AI** to extract user topics  
✔️ Uses **Sentence Transformers + Clustering** to merge similar topics  
✔️ Produces **stable, human-readable topic categories**  
✔️ Builds a **Trend Table (T-30 Days → T)**  
✔️ Outputs CSV ready for business consumption  

---

## 🧠 Architecture Overview

### 1️⃣ Data Ingestion
- Uses `google-play-scraper`
- Pulls latest reviews
- Saves to `output/reviews_raw.csv`

### 2️⃣ Cleaning
- Lowercasing  
- Remove noise & punctuation  

### 3️⃣ Topic Extraction (Agentic AI)
Uses **Google Gemini** to extract meaningful themes such as:
- Delivery delays
- Customer support
- Refunds
- App bugs
- Pricing
- Food quality
- Rider behaviour
- Payment issues

Unlike simple NLP/LDA, this gives **interpretable topics**.

### 4️⃣ Semantic Topic Merging
Uses:
- `sentence-transformers` embeddings  
- Agglomerative clustering  

Ensures:
- Similar topics merge  
- Different topics stay separate  
- High recall  
- Stable topic taxonomy  

### 5️⃣ Trend Table Generation
Builds daily topic frequency table for last 30 days and generates:

### Topic | Day-30 … Day-1 | Day-T

Saved at:
output/trend_report.csv

---

## 📂 Project Structure
pulsegenReviewAgent
│
├── src
│ ├── ingestion.py
│ ├── cleaning.py
│ ├── gemini_client.py
│ ├── topic_agent.py
│ ├── topic_merger.py
│ ├── trend_builder.py
│ └── main.py
│
├── output
│ ├── reviews_raw.csv
│ └── trend_report.csv
│
└── README.md

---

## ⚙️ Tech Stack
- Python  
- Google Gemini  
- Sentence Transformers  
- Scikit-Learn  
- Pandas  
- Google Play Scraper  


---

## 🎯 Why This Solution is Strong
✔️ True **Agentic AI**, not static NLP  
✔️ Dynamic topic evolution  
✔️ Semantic merging for high recall  
✔️ Stable, meaningful categories  
✔️ Business-ready reporting  

---

## 🎥 Demo Script (Submission Video Guide)
1️⃣ Explain objective  
2️⃣ Run: `python src/main.py`  
3️⃣ Show:
- Raw topics
- Merged final topics
- Trend CSV generated  
4️⃣ Open `trend_report.csv`
5️⃣ Conclude with:

> “This system uses agentic AI + semantic clustering to generate stable, actionable topics with high recall while dynamically adapting to new trends.”

---

## 👤 Author
**Keshav Reddy**

---


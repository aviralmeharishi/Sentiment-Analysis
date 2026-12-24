<div align="center">

# 🏛️ Indian Union Budget 2023-24 Analysis

### NLP · Sentiment Analysis · LLMs

**What does the Budget Speech talk about, and in what tone?**

![Python](https://img.shields.io/badge/Python-3.10+-3776AB?logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-NLTK%20%7C%20TextBlob-F7931E)
![LLM](https://img.shields.io/badge/LLM-Ollama%20%7C%20Gemini-189AB4)
![Tone](https://img.shields.io/badge/Overall%20tone-Neutral%20(0.032)-blue)
![Status](https://img.shields.io/badge/Status-Complete-success)

</div>

---

## 📑 Table of Contents

1. [Problem Statement](#-problem-statement)
2. [Dataset](#-dataset)
3. [Project Workflow](#-project-workflow)
4. [Text Analysis](#-text-analysis)
5. [Sentiment Analysis](#-sentiment-analysis)
6. [LLM Analysis](#-llm-analysis)
7. [Key Takeaways](#-key-takeaways)
8. [Notes & Next Steps](#-notes--next-steps)
9. [How to Run](#-how-to-run)
10. [Author](#-author)

---

## 🎯 Problem Statement

Use NLP and LLMs on the Budget Speech (delivered by Smt. Nirmala Sitharaman, 1 February 2023) to find:

- the most frequent words and word pairs,
- how often each sector is mentioned,
- the tone of the speech, and whether it differs between the two halves,
- sector, revenue and expenditure summaries.

---

## 📦 Dataset

| Item | Detail |
| :--- | :--- |
| Source | [Budget Speech PDF, indiabudget.gov.in](https://www.indiabudget.gov.in/budget2023-24/doc/Budget_Speech.pdf) |
| Extraction | `pypdf`, split by line, lines longer than 25 characters kept |
| Text units | 1,307 lines extracted (1,246 scored for sentiment) |

---

## 🔁 Project Workflow

```mermaid
flowchart LR
    A[Download PDF] --> B[Extract text]
    B --> C[Cleaning<br/>stopwords, digits, punctuation]
    C --> D[Word cloud, top words, bigrams]
    D --> E[Sector mentions]
    E --> F[Sentiment<br/>TextBlob]
    F --> G[T-test<br/>first vs second half]
    G --> H[LLM summaries<br/>Ollama, Gemini]
```

---

## 🔍 Text Analysis

### Word cloud

<p align="center"><img src="images/wordcloud.png" width="85%" alt="Word cloud"></p>

### Top 10 words

| Word | Count | Word | Count |
| :--- | ---: | :--- | ---: |
| tax | 76 | india | 28 |
| income | 53 | customs | 27 |
| development | 36 | capital | 24 |
| duty | 30 | shall | 23 |
| infrastructure | 28 | sector | 21 |

### Top word pairs

<p align="center"><img src="images/top_bigrams.png" width="85%" alt="Top bigrams"></p>

**customs duty** (15) leads, followed by *basic customs* and *income tax* (10 each).

### Sector mentions

<p align="center"><img src="images/sector_focus.png" width="85%" alt="Sector mentions"></p>

> ⚠️ Keywords are counted as substrings, so `ai`, `port`, `tech` or `rail` also match inside other words. Treat these counts, especially **Technology & AI** and **Infrastructure**, as inflated.

---

## 💬 Sentiment Analysis

<p align="center"><img src="images/sentiment_trend.png" width="85%" alt="Sentiment trend"></p>

| Metric | Value |
| :--- | ---: |
| Mean polarity | 0.032 (Neutral) |
| Std deviation | 0.154 |
| Median | 0.000 |
| Range | -0.8 to 0.8 |
| First half mean | 0.049 |
| Second half mean | 0.014 |
| T statistic | 4.017 |
| P value | 0.0001 |

📌 The difference between the two halves is statistically significant, though small in size.

---

## 🤖 LLM Analysis

| Model | Run through | Observation on saved output |
| :--- | :--- | :--- |
| `phi3` | Ollama (local) | Broad overview of tax and customs changes |
| `llama3.1` | Ollama (local) | Covers mainly tax and customs proposals |
| `qwen2` | Ollama (local) | Covers mainly tax and customs proposals |
| `gemini-flash-lite-latest` | Google GenAI API | Returned the requested tables |

### Highlights from the Gemini output (2023-24 BE)

| Item | Value |
| :--- | ---: |
| Agriculture credit target | ₹20 lakh crore |
| Railways capital outlay | ₹2.40 lakh crore |
| Capital expenditure | ₹10 lakh crore |
| MSME credit guarantee corpus | ₹9,000 crore |

> These figures are model generated. Verify them against the official PDF before quoting.

---

## 💡 Key Takeaways

- Tax and income are the most frequent words.
- The overall tone is neutral.
- The first half is more positive than the second.
- Gemini followed the requested structure; the local models did not.

---

## 🧭 Notes & Next Steps

- Count sector keywords with word boundaries (`\bai\b`).
- Join lines into real paragraphs before sentiment scoring.
- Add `would` and `shall` to the stopwords.
- Chunk the speech for local models. A limited context window is the likely cause of their partial answers.

---

## ⚙️ How to Run

```bash
pip install numpy pandas requests pypdf seaborn matplotlib nltk textblob wordcloud scipy python-docx python-dotenv google-genai groq ollama jupyter

# for local models
ollama pull phi3
ollama pull llama3.1
ollama pull qwen2

jupyter notebook Budget_Analysis_2023-24.ipynb
```

Add your own Gemini API key before running that cell.

### Repository structure

```
.
├── Budget_Analysis_2023-24.ipynb
├── images/
└── README.md
```

---

## 👤 Author

**Aviral Meharishi**
GitHub: [@aviralmeharishi](https://github.com/aviralmeharishi)

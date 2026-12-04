<div align="center">

# 📊 Union Budget 2023-24: NLP & LLM Analysis

**Speech delivered by Finance Minister Nirmala Sitharaman on 1 February 2023: the first budget of "Amrit Kaal".**

</div>

---

## 🧾 The source

[`Budget_Speech_2023-24.pdf`](Budget_Speech_2023-24.pdf), the official speech from [indiabudget.gov.in](https://www.indiabudget.gov.in/). It is about 13,147 words after cleaning. The notebook downloads it, so you don't have to.

## ✨ What the analysis found

**Most frequent words:** tax, income, development, duty, infrastructure, india.

**Sector focus** (mentions per 10,000 words, whole-word matches): **Startups & MSME** (38), **Technology & AI** (35), **Agriculture/Farmers** (30) lead, while Railways & Transport (2), Defence & Security (1) get the least attention. For the comparison across all seven years, see the [main README](../README.md).

**Tone:**

| Measure | Value |
|---|---|
| Average polarity (−1 to +1) | **+0.032** (mildly positive) |
| First half vs second half | +0.049 vs +0.014 |
| t-test | t = 4.0165, p = 0.0001 |

The second half is **significantly flatter** (p < 0.05). Part A sells the vision, and Part B reads out tax clauses.

📄 **LLM summary of sector announcements, revenue and spending:** [Summary.md](Summary.md)

## 🛠️ What the notebook does

1. Extracts the text (`pypdf` / `python-docx`) and cleans it: lowercase, no punctuation or digits, NLTK stopwords plus budget filler words.
2. Builds a word cloud and finds the top words and word pairs.
3. Counts mentions of 10 sectors.
4. Gives each paragraph a TextBlob polarity score, plots the trend, and runs a t-test comparing the first half with the second.
5. Asks Phi-3, Llama 3.1 and Qwen2 (locally through Ollama) and Gemini for a structured summary.

## 🚀 Run it

```bash
pip install pandas numpy matplotlib seaborn nltk textblob wordcloud scipy pypdf python-docx requests ollama google-genai python-dotenv
ollama pull phi3 llama3.1 qwen2
```

Put `GEMINI_API_KEY=...` in a `.env` file (it's git-ignored), then run [`BudgetAnalysis - 2023-24.ipynb`](BudgetAnalysis%20-%202023-24.ipynb).

See [Disclaimer.md](Disclaimer.md).

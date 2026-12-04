<div align="center">

# 📊 Union Budget 2026-27: NLP & LLM Analysis

**Speech delivered by Finance Minister Nirmala Sitharaman on 1 February 2026: the latest budget in this series.**

</div>

---

## 🧾 The source

[`Budget_Speech_2026-27.docx`](Budget_Speech_2026-27.docx), the official speech from [indiabudget.gov.in](https://www.indiabudget.gov.in/). It is about 12,469 words after cleaning. The notebook downloads it, so you don't have to.

## ✨ What the analysis found

**Most frequent words:** proposed, tax, propose, income, india, provide.

**Sector focus** (mentions per 10,000 words, whole-word matches): **Technology & AI** (37), **Youth & Employment** (23), **Startups & MSME** (22) lead, while Defence & Security (4), Railways & Transport (3) get the least attention. For the comparison across all seven years, see the [main README](../README.md).

**Tone:**

| Measure | Value |
|---|---|
| Average polarity (−1 to +1) | **+0.057** (mildly positive) |
| First half vs second half | +0.070 vs +0.045 |
| t-test | t = 1.7271, p = 0.0849 |

There's **no significant difference** between the two halves (p > 0.05). The tone stays steady through the speech.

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

Put `GEMINI_API_KEY=...` in a `.env` file (it's git-ignored), then run [`BudgetAnalysis.ipynb`](BudgetAnalysis.ipynb).

See [Disclaimer.md](Disclaimer.md).

<div align="center">

# 📊 Interim Budget 2024-25: NLP & LLM Analysis

**Speech delivered by Finance Minister Nirmala Sitharaman on 1 February 2024: the interim budget before the 2024 general election.**

</div>

---

## 🧾 The source

[`Budget_2024_25_Interim.pdf`](Budget_2024_25_Interim.pdf), the official speech from [indiabudget.gov.in](https://www.indiabudget.gov.in/). It is about 5,176 words after cleaning. The notebook downloads it, so you don't have to.

## ✨ What the analysis found

**Most frequent words:** development, tax, people, growth, new, india.

**Sector focus** (mentions per 10,000 words, whole-word matches): **Agriculture/Farmers** (42), **Youth & Employment** (39), **Infrastructure** (27) lead, while Health & Wellness (14), Defence & Security (2) get the least attention. For the comparison across all eight budgets, see the [main README](../README.md).

**Tone:**

| Measure | Value |
|---|---|
| Average polarity (−1 to +1) | **+0.055** (mildly positive) |
| First half vs second half | +0.050 vs +0.060 |
| t-test | t = -0.7430, p = 0.4578 |

There's **no significant difference** between the two halves (p > 0.05). The tone stays steady through the speech.

📄 **LLM summary of sector announcements, revenue and spending:** [Summary.md](Summary.md)


## 📊 Charts

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/sector_focus_dark.png"><img src="images/sector_focus.png" width="92%" alt="Union Budget 2024-25 Interim sector focus vs 8-budget average"></picture></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/tone_split_dark.png"><img src="images/tone_split.png" width="82%" alt="Union Budget 2024-25 Interim first half vs second half tone"></picture></p>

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

Put `GEMINI_API_KEY=...` in a `.env` file (it's git-ignored), then run [`BudgetAnalysis - 2024-25(Interim).ipynb`](BudgetAnalysis%20-%202024-25%28Interim%29.ipynb).

See [Disclaimer.md](Disclaimer.md).

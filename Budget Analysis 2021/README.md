<div align="center">

# 📊 Union Budget 2021-22: NLP & LLM Analysis

**Speech delivered by Finance Minister Nirmala Sitharaman on 1 February 2021: the first budget after the COVID-19 pandemic.**

</div>

---

## 🧾 The source

[`Budget_Speech_2021-22.pdf`](Budget_Speech_2021-22.pdf), the official speech from [indiabudget.gov.in](https://www.indiabudget.gov.in/). It is about 16,109 words after cleaning. The notebook downloads it, so you don't have to.

## ✨ What the analysis found

**Most frequent words:** tax, infrastructure, duty, income, customs.

**Sector focus** (mentions per 10,000 words, whole-word matches): **Infrastructure** (48), **Education & Skills** (30), **Agriculture/Farmers** (29) lead, while Women / Nari Shakti (4), Defence & Security (2) get the least attention. For the comparison across all eight budgets, see the [main README](../README.md).

**Tone** (computed from `Budget_Speech_2021-22.pdf` using the notebook's exact stopwords & TextBlob pipeline):

| Measure | Value |
|---|---|
| Entries scored | **1,585** |
| Average polarity (−1 to +1) | **+0.019** (mildly positive — lowest of all 8 budgets) |
| First half vs second half | **+0.026** vs **+0.012** |
| t-test | t = 2.0600, p = 0.0396 |

The second half is **significantly cooler** than the first (p < 0.05). The notebook itself is saved without executed outputs; re-run it to regenerate the inline charts.

📄 **Summary of sector announcements, revenue and spending:** [Summary.md](Summary.md). This one is written straight from the speech text, so every number can be checked against the PDF.


## 📊 Charts

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/sector_focus_dark.png"><img src="images/sector_focus.png" width="92%" alt="Union Budget 2021-22 sector focus vs 8-budget average"></picture></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/tone_split_dark.png"><img src="images/tone_split.png" width="82%" alt="Union Budget 2021-22 first half vs second half tone"></picture></p>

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

Put `GEMINI_API_KEY=...` in a `.env` file (it's git-ignored), then run [`Budget Analysis 2021-22.ipynb`](Budget%20Analysis%202021-22.ipynb).

See [Disclaimer.md](Disclaimer.md).

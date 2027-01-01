<div align="center">

# 📊 Union Budget 2020-21: NLP & LLM Analysis

**Speech delivered by Finance Minister Nirmala Sitharaman on 1 February 2020: at 2 hours 42 minutes, the longest Budget speech in India's parliamentary history.**

</div>

---

## 🧾 The source

[`Budget_Speech_2020-21.pdf`](Budget_Speech_2020-21.pdf), the official speech from [indiabudget.gov.in](https://www.indiabudget.gov.in/). Extraction yields **2,009** lines (longer than 25 characters), with **1,906** cleaned entries scored for sentiment. The notebook downloads it, so you don't have to.

## ✨ What the analysis found

**Most frequent words:** `tax` (139), `would` (85), `india` (72), `shall` (62), `order` (56), `income` (51), `duty` (50), `development` (46), `department` (42), `scheme` (41).

**Top word pairs:** `income tax` (30), `prime minister` (15), `customs duty` (15), `affordable housing` (10), `aspirational india` (8).

**Sector focus** (recomputed on the PDF with whole-word regex matching per 10,000 words — **19,597** words — to match the other seven budgets): **Health & Wellness** (29 — highest of all eight budgets), **Education & Skills** (28), **Agriculture/Farmers** (24) and **Infrastructure** (24) lead, followed by **Startups & MSME** (23), **Technology & AI** (17), **Youth & Employment** (16), **Women / Nari Shakti** (10), **Railways & Transport** (10) and **Defence & Security** (2). See the 8-budget heatmap in the [main README](../README.md).

> ⚠️ **Method note:** The cell inside `Budget Analysis 2020-21.ipynb` itself still uses **substring matching** (`str.count`), where short keywords like `ai`, `tech`, `rail`, or `port` can match inside longer words. The cross-year heatmap in the main README uses whole-word matching across all eight budgets.

**Tone:**

| Measure | Value |
|---|---|
| Entries scored | **1,906** |
| Average polarity (−1 to +1) | **+0.034** (mildly positive / neutral) |
| Std dev (min / median / max) | 0.159 (−0.8 / 0.0 / 1.0) |
| First half vs second half | **+0.050** vs **+0.017** |
| t-test | t = 4.5410, p < 0.0001 |

The second half is **significantly cooler** than the first (p < 0.05). Like most other full budgets, Part A covers the vision and new schemes, while Part B moves into tax rules and customs clauses that read as neutral text.

📄 **Summary of sector announcements, revenue and spending:** [Summary.md](Summary.md) (generated with `gemini-2.5-flash` from the official speech text — verify any figure against the PDF before quoting).


## 📊 Charts

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/sector_focus_dark.png"><img src="images/sector_focus.png" width="92%" alt="Union Budget 2020-21 sector focus vs 8-budget average"></picture></p>

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="images/tone_split_dark.png"><img src="images/tone_split.png" width="82%" alt="Union Budget 2020-21 first half vs second half tone"></picture></p>

## 🛠️ What the notebook does

1. Extracts the text (`pypdf`) and cleans it: lowercase, no punctuation or digits, NLTK stopwords plus budget filler words.
2. Builds a word cloud and finds the top words and word pairs (bigrams).
3. Counts mentions of 10 sectors.
4. Gives each line a TextBlob polarity score, plots the trend, and runs a two-sample t-test comparing the first half with the second.
5. Asks Phi-3, Llama 3.1 and Qwen2 (locally through Ollama) and Gemini for a structured summary.

## 🚀 Run it

```bash
pip install -r ../requirements.txt
ollama pull phi3 llama3.1 qwen2
```

Put `GEMINI_API_KEY=...` in a `.env` file (it's git-ignored), then run [`Budget Analysis 2020-21.ipynb`](Budget%20Analysis%202020-21.ipynb).

See [Disclaimer.md](Disclaimer.md).

<div align="center">

# 📊 Union Budget 2022-23: NLP & LLM Analysis

**Speech delivered by Finance Minister Nirmala Sitharaman on 1 February 2022: the "Amrit Kaal" budget introducing the Digital Rupee, Digital University and a major capital expenditure push.**

</div>

---

## 🧾 The source

[`Budget_Speech_2022-23.pdf`](Budget_Speech_2022-23.pdf), the official speech from [indiabudget.gov.in](https://www.indiabudget.gov.in/). Extraction yields **917** lines (longer than 25 characters), with **926** entries scored for sentiment in the notebook. The notebook downloads it, so you don't have to.

## ✨ What the analysis found

**Most frequent words:** `capital` (33), `digital` (30), `development` (26), `investment` (25), `tax` (25), `infrastructure` (24), `customs` (22), `india` (22), `income` (21), `energy` (20).

**Top word pairs:** `virtual digital` (8), `capital goods` (8), `actuals actuals` (8), `capital investment` (7), `climate action` (6), `amrit kaal` (6), `public investment` (6), `customs duty` (6), `productivity enhancement` (5), `energy transition` (5).

**Sector focus** (mentions per 10,000 words, whole-word matches): **Technology & AI** (56 — highest of all eight budgets), **Startups & MSME** (40 — highest of all eight budgets), **Agriculture/Farmers** (34) and **Infrastructure** (34) lead, while Defence & Security (8) gets the least mentions. For the comparison across all eight budgets, see the [main README](../README.md).

**Tone:**

| Measure | Value |
|---|---|
| Entries scored | **926** |
| Average polarity (−1 to +1) | **+0.033** (mildly positive / neutral) |
| Std dev (min / median / max) | 0.146 (−0.8 / 0.0 / 1.0) |
| First half vs second half | **+0.037** vs **+0.029** |
| t-test | t = 0.8102, p = 0.4180 |

There is **no statistically significant drop** between the two halves (p = 0.42).

📄 **Summary of sector announcements, revenue and spending:** [Summary.md](Summary.md)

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

Put `GEMINI_API_KEY=...` in a `.env` file (it's git-ignored), then run [`Budget Analysis 2022-23.ipynb`](Budget%20Analysis%202022-23.ipynb).

See [Disclaimer.md](Disclaimer.md).

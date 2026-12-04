<div align="center">

# 🇮🇳 Union Budget Speeches 2021–2027: NLP & LLM Analysis

**Seven Indian Union Budget speeches, read by code: word patterns, sector focus, tone through each speech, and summaries from 4 different LLMs.**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NLTK](https://img.shields.io/badge/NLTK-154F5B)
![TextBlob](https://img.shields.io/badge/TextBlob-sentiment-orange)
![Ollama](https://img.shields.io/badge/Ollama-Phi--3%20·%20Llama%203.1%20·%20Qwen2-black)
![Gemini](https://img.shields.io/badge/Gemini-8E75B2?logo=googlegemini&logoColor=white)
![Speeches](https://img.shields.io/badge/speeches-7-success)

</div>

---

## 🔭 Seven years at a glance

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sector_heatmap_dark.png"><img src="assets/sector_heatmap.png" alt="Sector mentions per 10,000 words in each budget speech" width="900"></picture></p>

Each budget leans on different sectors, and the pattern follows the story of those years:

- 🏗️ **2021-22, the first budget after COVID:** infrastructure (48) and health (26) get their highest scores in all seven years.
- 💻 **2022-23:** technology and digital peak (**56**) and startups/MSMEs jump to 40, in the year of 5G, the digital rupee and the Digital University.
- 🗳️ **2024-25 Interim, the pre-election budget:** women (**25**) and youth (**39**) peak, together with farmers (42).
- 👷 **2024-25 Full:** youth & employment stays high (36), as jobs and skilling became the headline.
- 🌾 **2025-26:** agriculture is back near the top (**41**).
- 🏥 **Health keeps fading:** from 26 in 2021-22 to single digits in 2024-25 and 2025-26.

*Counts use whole-word matches, normalised per 10,000 words so short and long speeches can be compared.*

## 🎭 Tone

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tone_by_year_dark.png"><img src="assets/tone_by_year.png" alt="Average TextBlob polarity per budget speech" width="750"></picture></p>

Every speech is **mildly positive** (polarity between +0.03 and +0.06 on a −1 to +1 scale), which is what you'd expect from a policy speech. In three years the **second half is significantly flatter** than the first (t-test, p < 0.05). Part A of the speech sells the vision, and Part B reads out tax clauses.

## 📂 Years

| Budget | Folder | What's inside |
|---|---|---|
| 2021-22 | [Budget Analysis 2021](Budget%20Analysis%202021) | notebook + speech PDF |
| 2022-23 | [Budget Analysis 2022](Budget%20Analysis%202022) | notebook, LLM summary, README |
| 2023-24 | [Budget Analysis 2023](Budget%20Analysis%202023) | notebook, LLM summary, README |
| 2024-25 Interim | [Budget Analysis 2024 (Interim)](Budget%20Analysis%202024%20%28Interim%29) | notebook, LLM summary, README |
| 2024-25 Full | [Budget Analysis 2024](Budget%20Analysis%202024) | notebook, LLM summary, README |
| 2025-26 | [Budget Analysis 2025](Budget%20Analysis%202025) | notebook, LLM summary, README |
| 2026-27 | [Budget Analysis 2026](Budget%20Analysis%202026) | notebook, LLM summary, README |

## 🛠️ What every notebook does

```mermaid
flowchart LR
    A[Official speech<br/>indiabudget.gov.in] --> B[Extract text<br/>pypdf / python-docx]
    B --> C[Clean<br/>stopwords + budget filler]
    C --> D[Words<br/>word cloud, top words, word pairs]
    C --> E[Sectors<br/>10 sectors, whole-word counts]
    C --> F[Tone<br/>TextBlob per paragraph + t-test]
    B --> G[LLMs<br/>Phi-3 · Llama 3.1 · Qwen2 · Gemini]
    G --> H[Summary.md<br/>sector announcements, revenue, spending]
```

The same pipeline runs on every year, so the results can be compared directly.

## 🚀 Run it

```bash
git clone https://github.com/aviralmeharishi/Sentiment-Analysis.git
pip install pandas numpy matplotlib seaborn nltk textblob wordcloud scipy pypdf python-docx requests ollama google-genai python-dotenv
```

- **Local LLMs:** install [Ollama](https://ollama.com) and run `ollama pull phi3 llama3.1 qwen2`.
- **Gemini:** put `GEMINI_API_KEY=...` in a `.env` file. It's already git-ignored.
- The NLP parts (words, sectors, tone) work without any LLM.

> [!NOTE]
> The speeches come from the official India Budget portal. The summaries are what the LLMs made of the text, not financial advice. See each year's `Disclaimer.md`.

---

<div align="center">

Made by <a href="https://github.com/aviralmeharishi">Aviral Meharishi</a> · More: <a href="https://github.com/aviralmeharishi/eda">EDA</a> · <a href="https://github.com/aviralmeharishi/machine-learning">ML projects</a>

</div>

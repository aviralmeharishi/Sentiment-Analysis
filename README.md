<div align="center">

# 📜 India's Union Budget, Read by Code

**Eight Union Budget speeches (2020 to 2026) put through NLP and LLMs.**
**What did the Finance Minister talk about most? How did the mood of the speech move? What do AI models think the big announcements were?**

![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![NLP](https://img.shields.io/badge/NLP-TextBlob%20%C2%B7%20NLTK-ff7b54)
![LLMs](https://img.shields.io/badge/LLMs-Gemini%20%C2%B7%20Ollama-4285F4)
![Budgets](https://img.shields.io/badge/Budgets-8-2ea043)

</div>

---

## ⚡ The short version

- 😐 **Every budget speech is mildly positive** (average tone between +0.019 and +0.057), written to sound confident but stay formal. The first post-COVID budget (**2021-22**) has the coolest tone (+0.019).
- 📉 **In 5 of the 8 speeches, the second half is clearly cooler than the first** (p < 0.05), and the cause looks like Part B: tax rules read as neutral text.
- 🗳️ **The election-year Interim budget of 2024 is the one that does not cool down**, because it leaves the big tax changes for the full budget.
- 🤖 **Four AI models summarised each speech**, so you can see where they agree and where the smaller ones drift.

## First, what is the Union Budget?

Every year on **1 February**, India's Finance Minister stands up in Parliament and presents the government's plan for the next financial year (April to March): how much money it expects to earn, mostly from taxes, and where it plans to spend it, on roads, farmers, health, defence and so on.

The speech that goes with it is long, often more than 12,000 words, and has two parts:

- **Part A:** the big picture: new schemes, plans and sectors the government wants to push.
- **Part B:** tax changes: income tax slabs, customs duties, rule changes.

Few people read the whole thing. This project lets code read all eight and pulls out what stands out.

## What the project answers

1. **What did each budget talk about most?** Farmers, startups, health, defence...
2. **Was the tone hopeful, neutral or negative, and did it change during the speech?**
3. **What do different AI models say are the key announcements?**

---

## Eight budgets at a glance (2020–2026)

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/sector_heatmap_dark.png"><img src="assets/sector_heatmap.png" alt="Sector mentions per 10,000 words in each budget speech" width="900"></picture></p>

**How to read it:** each cell counts how often a sector's words appear per 10,000 words of that speech. Darker means the speech talked about it more. Dividing by speech length makes a short speech and a long one comparable.

What stands out, with the context of each year:

- **2020-21 (longest speech, 2h 42m):** health & wellness hits its **8-budget peak (29)**, with education close behind (28).
- **2021-22, the first budget after COVID:** infrastructure reaches its **8-budget peak (48)** and health stays high (26).
- **2022-23:** technology and digital peaks (56) and startups/MSMEs rise to 40. This was the budget that announced the digital rupee and a Digital University.
- **2024-25 Interim, the budget before the general election:** women (25) and youth (39) reach their highest scores, along with farmers (42).
- **2024-25 Full:** youth and employment stays high (36).
- **2025-26:** agriculture is back near the top (41).
- **Health** falls from 29 (2020-21) and 26 (2021-22) to single digits in 2024-25 and 2025-26.

These are word counts, not money. A sector mentioned often is not necessarily the one that got the most funds.

## Tone

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/tone_by_year_dark.png"><img src="assets/tone_by_year.png" alt="Average TextBlob polarity per budget speech" width="800"></picture></p>

**How to read it:** every line of the speech gets a tone score from −1 (very negative) to +1 (very positive), and each bar is that speech's average. Orange bars are the years where the second half is significantly cooler than the first.

<p align="center"><picture><source media="(prefers-color-scheme: dark)" srcset="assets/half_vs_half_dark.png"><img src="assets/half_vs_half.png" alt="First half versus second half tone per budget speech" width="800"></picture></p>

The second chart splits each speech in two. A long orange line means a big drop.

| Budget | Lines scored | Average tone | First half | Second half | Second half cooler? |
|---|---|---|---|---|---|
| 2020-21 | 1,906 | +0.034 | 0.050 | 0.017 | Yes (p < 0.001) |
| 2021-22 | 1,585 | +0.019 | 0.026 | 0.012 | Yes (p = 0.040) |
| 2022-23 | 926 | +0.033 | 0.037 | 0.029 | No (p = 0.42) |
| 2023-24 | 1,246 | +0.032 | 0.049 | 0.014 | Yes (p < 0.001) |
| 2024-25 Interim | 567 | +0.055 | 0.050 | 0.060 | No (p = 0.46) |
| 2024-25 Full | 1,371 | +0.030 | 0.046 | 0.015 | Yes (p < 0.001) |
| 2025-26 | 1,301 | +0.039 | 0.051 | 0.028 | Yes (p = 0.004) |
| 2026-27 | 424 | +0.057 | 0.070 | 0.045 | No (p = 0.08) |

- **2021-22** values were computed directly from `Budget_Speech_2021-22.pdf` using the notebook's exact stopwords and TextBlob pipeline (its notebook is saved without executed outputs).
- **The drop is probably about content, not mood.** The second half is mostly Part B, and tax rules read as neutral text.
- **The Interim budget does not drop**, which fits the same explanation, since interim budgets leave big tax changes for the full budget.
- **Lines scored are not comparable across years.** The 2026-27 speech comes as a Word file, so it is split into real paragraphs, while the PDFs are split into lines.

TextBlob is a simple, word-based tone scorer. It catches the overall mood well but can miss sarcasm or context, so treat the numbers as a rough guide.

## AI summaries

For each speech, three local models (**Phi-3, Llama 3.1, Qwen2** through Ollama) and **Gemini** write a summary of the main announcements, revenue and spending. Each year's `Summary.md` keeps the result. Comparing them shows where the models agree, and where a smaller model drifts or misses points.

---

## Under the hood

```mermaid
flowchart LR
    A[Official speech<br/>indiabudget.gov.in] --> B[Extract text<br/>pypdf / python-docx]
    B --> C[Clean<br/>stopwords + budget filler words]
    C --> D[Words<br/>word cloud, top words, word pairs]
    C --> E[Sectors<br/>10 sectors, whole-word counts]
    C --> F[Tone<br/>TextBlob per paragraph + t-test]
    B --> G[LLMs<br/>Phi-3 · Llama 3.1 · Qwen2 · Gemini]
    G --> H[Summary.md]
```

| Step | How |
|---|---|
| Text | `pypdf` for PDFs, `python-docx` for Word files |
| Cleaning | NLTK stopwords plus budget filler words ("crore", "lakh", "government", "per cent") |
| Words | Frequency counts, bigrams, word clouds |
| Sectors | 10 keyword lists, whole-word regex matches, normalised per 10,000 words |
| Tone | TextBlob polarity per paragraph; first half vs second half compared with a two-sample t-test |
| LLMs | Ollama (local) and the Gemini API, same prompt for every model |

The same notebook runs on every year, so the results can be compared directly.

## Years

| Budget | Folder |
|---|---|
| 2020-21 | [Budget Analysis 2020](Budget%20Analysis%202020) |
| 2021-22 | [Budget Analysis 2021](Budget%20Analysis%202021) |
| 2022-23 | [Budget Analysis 2022](Budget%20Analysis%202022) |
| 2023-24 | [Budget Analysis 2023](Budget%20Analysis%202023) |
| 2024-25 Interim | [Budget Analysis 2024 (Interim)](Budget%20Analysis%202024%20%28Interim%29) |
| 2024-25 Full | [Budget Analysis 2024](Budget%20Analysis%202024) |
| 2025-26 | [Budget Analysis 2025](Budget%20Analysis%202025) |
| 2026-27 | [Budget Analysis 2026](Budget%20Analysis%202026) |

Each folder has the notebook, the speech and its own README with that year's findings. All three comparison charts above now cover **all eight budgets (2020-21 to 2026-27)**.

## Run it

```bash
git clone https://github.com/aviralmeharishi/Sentiment-Analysis.git
cd Sentiment-Analysis
pip install -r requirements.txt
```

- **Local models:** install [Ollama](https://ollama.com), then `ollama pull phi3 llama3.1 qwen2`.
- **Gemini:** needs an API key in a `.env` file, which is git-ignored.
- The word, sector and tone parts run without any AI model.

## Honest limits

- **Word counts are not money.** A sector mentioned often is not necessarily the one that got the most funds.
- **Tone and the t-test run on lines of text, not true paragraphs,** and the t-test treats every line as independent, which is a simplification.
- **The 2020-21 notebook's own sector chart counts substrings,** so short keywords like `ai` can match inside longer words. The **cross-year heatmap above** uses whole-word regex matching consistently across all eight budgets.
- **AI summaries can be wrong.** Check any figure against the speech before using it.

> [!NOTE]
> The speeches come from the official India Budget portal. The summaries are what the models made of the text, not financial advice.

---

<div align="center">

Made by <a href="https://github.com/aviralmeharishi">Aviral Meharishi</a> · More: <a href="https://github.com/aviralmeharishi/Data-Explorations">Data Explorations</a> · <a href="https://github.com/aviralmeharishi/machine-learning">ML projects</a>

</div>

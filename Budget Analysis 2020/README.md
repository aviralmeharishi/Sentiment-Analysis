<div align="center">

# 📊 Union Budget 2020-21: NLP & LLM Analysis
</div>

- **Speech delivered by Finance Minister Nirmala Sitharaman on 1 February 2020**
- **A full Budget presented under Article 112**
- **This speech is the longest Budget Speech in Indian History Till now**
- **This was the last budget before COVID-19 Pandemic.**



---

## 🧾 The source

[`Budget_Speech_2020-21.pdf`](Budget_Speech_2020-21.pdf), the official speech from [indiabudget.gov.in](https://www.indiabudget.gov.in/). The notebook downloads it, so you don't have to.

## ✨ What the analysis found

**Most frequent words:** tax, income, duty, development, scheme.

**Most frequent word pairs:** income tax (30), prime minister (15), customs duty (15), affordable housing (10).

**Tone:** the speech reads as mildly positive. The average TextBlob score over 1,906 lines is **0.034**. The first half averages 0.050 and the second half 0.017, and a t-test (t = 4.54, p < 0.001) says that gap is real. This is the same pattern seen in later years, where the second half is mostly tax changes.

📄 **Summary of sector announcements, revenue and spending:** [Summary.md](Summary.md). Written by Gemini from the speech text, so check any number against the PDF.

## ⚠️ Limits of this year's run

- The tone scores and the t-test are computed on **lines of the PDF text** (25+ characters), not on real paragraphs. A line can be half a sentence.
- The t-test treats every line as independent, which is a simplification because neighbouring lines share context.
- The sector chart counts plain substrings, so short keywords such as `ai` also match inside longer words. The later years use whole-word matching, so these sector numbers are not comparable with the main README heatmap.

## 🛠️ What the notebook does

1. Extracts the text (`pypdf`) and cleans it: lowercase, no punctuation or digits, NLTK stopwords plus budget filler words.
2. Builds a word cloud and finds the top words and word pairs.
3. Counts mentions of 10 sectors.
4. Gives each line a TextBlob polarity score, plots the trend, and runs a t-test comparing the first half with the second.
5. Asks Phi-3, Llama 3.1 and Qwen2 (locally through Ollama) and Gemini for a structured summary.

## 🚀 Run it

```bash
pip install -r ../requirements.txt
ollama pull phi3 llama3.1 qwen2
```

Put `GEMINI_API_KEY=...` in a `.env` file (it's git-ignored), then run [`Budget Analysis 2020-21.ipynb`](Budget%20Analysis%202020-21.ipynb).

See [Disclaimer.md](Disclaimer.md).

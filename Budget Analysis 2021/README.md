<div align="center">

# 📊 Union Budget 2021-22: NLP Analysis

**The first budget after COVID-19, read with NLP: top words, sector focus, tone across the speech, and summaries from 4 LLMs.**

</div>

---

## 🧾 The source

The official speech PDF, `Budget_Speech_2021-22.pdf` (65 pages), delivered by Finance Minister Nirmala Sitharaman on 1 February 2021. The notebook downloads it from [indiabudget.gov.in](https://www.indiabudget.gov.in/).

## 🛠️ What the notebook does

1. **Extracts** the text from the PDF with `pypdf`.
2. **Cleans** it: lowercase, no punctuation or digits, NLTK stopwords plus budget filler words (crore, lakh, per cent and so on).
3. **Word cloud, top words and top word pairs.**
4. **Sector focus:** counts mentions of 10 sectors (agriculture, health, infrastructure, technology and others), matching whole words only.
5. **Tone:** gives each paragraph a TextBlob polarity score, plots the trend through the speech, and runs a t-test comparing the first half with the second.
6. **LLM summaries:** asks Phi-3, Llama 3.1 and Qwen2 (running locally through Ollama) and Gemini to summarise the sector announcements, revenue and spending.

## ✨ A first look

The most frequent words after cleaning are **tax, infrastructure, duty, income and customs**. That fits a speech that paired a big push on capital spending with a long list of customs-duty changes.

> [!NOTE]
> Run the notebook to produce the charts, sentiment scores and LLM summaries. You'll need [Ollama](https://ollama.com) with `phi3`, `llama3.1` and `qwen2` pulled, and a `GEMINI_API_KEY` in a `.env` file for the Gemini part.

```bash
pip install pandas numpy matplotlib seaborn nltk textblob wordcloud scipy pypdf requests ollama google-genai python-dotenv
```

See [Disclaimer.md](Disclaimer.md).


# 🧪 Vocabulary Placement Test

An interactive web-based placement test to estimate your English vocabulary size and CEFR level, based on BNC/COCA word frequency bands.

## 🎯 How It Works

1. You answer **20, 30, or 40** multiple-choice questions
2. Each question asks for the Vietnamese meaning of an English word
3. Words are sampled from COCA frequency bands 1,000 → 15,000
4. The test estimates your vocabulary size and maps it to CEFR (A1 → C2)

## 📊 Test Design

| Feature | Detail |
|---|---|
| Question count | 20 / 30 / 40 (recommended: 30) |
| Word source | BNC/COCA corpus frequency list |
| Frequency range | 1,000 – 15,000 |
| Answer options | 4 meanings + "I don't know" |
| Output | Estimated vocabulary size + CEFR level |

### Why the "I don't know" option matters

Classical 4-option multiple choice tests suffer from **guessing inflation** — test-takers who don't know an answer still have a 25% chance of guessing correctly. This artificially inflates scores, especially at higher difficulty bands (COCA 10k+).

By adding a 5th "I don't know" option:
- The guessing parameter drops from 0.25 → 0
- Scores reflect **actual knowledge**, not luck
- CEFR mapping becomes more accurate

We strongly recommend using this option honestly — it helps you find the right Anki deck to start with.

## 🔬 Methodology

The test uses a simplified **Item Response Theory (IRT)** approach:
- Each word's COCA rank serves as a proxy for item difficulty
- Correct responses across frequency bands are aggregated
- The result is mapped to CEFR via empirically-derived thresholds

For a deeper dive, see [`../../docs/placement-test-methodology.md`](../../docs/placement-test-methodology.md).

## 🚀 Usage

### Online (recommended)
Visit the live demo: **[WannJJ.github.io/english-vocabulary-anki-decks/tools/placement-test/](https://WannJJ.github.io/english-vocabulary-anki-decks/tools/placement-test/)**

### Offline
1. Clone the repo
2. Open `index.html` in a browser
3. Note: some features require a local server due to CORS restrictions:
   ```bash
   python -m http.server 8000
   # then visit http://localhost:8000
   ```

## 📁 File Structure

```
placement-test/
├── index.html          # Main application
├── README.md           # This file
└── data/
    └── word-bank.json  # Question bank (editable)
```

## 🤝 Contributing

Found a word with incorrect Vietnamese translation? Want to add more items to the bank? PRs welcome!

Please follow the schema in `data/word-bank.json` when adding new items.

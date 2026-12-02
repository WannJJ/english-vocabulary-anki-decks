# 🇬🇧→🇻🇳 English Vocabulary Anki Decks

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
![Deck Count](https://img.shields.io/badge/Decks-15-blue)
![Notes](https://img.shields.io/badge/Notes-15%2C000%2B-orange)
![CEFR](https://img.shields.io/badge/CEFR-B1→C2-green)
![COCA](https://img.shields.io/badge/Freq-1k→15k-lightgrey)

> A meticulously crafted Anki flashcard collection for Vietnamese learners mastering English vocabulary — from intermediate (B1, ~1k word frequency) to proficient (C2, ~15k frequency) over 18 months of consistent study.

## ✨ Highlights

- **15,000+ curated notes** across vocabulary, phrasal verbs, idioms, and common phrases
- **CEFR-graded progression**: B1 → B2 → C1 → C2, mapped to BNC/COCA word frequency bands
- **Beautifully designed cards** with custom HTML/CSS/JS templates (multiple layouts to reduce fatigue)
- **Rich content per card**: Vietnamese translation, IPA pronunciation, example sentences, synonyms, antonyms, word families, usage notes, and illustrations
- **Pronunciation audio** powered by custom JavaScript TTS integration
- **Time-tested**: each deck represents 1–2 months of active study with proven retention

## 📊 Deck Index

| Deck | Level | COCA Range | Notes | Period |
|------|-------|------------|-------|--------|
| [EN_Vocab_May_2025](./decks/vocabulary/01_intermediate_B1_1k-5k/EN_Vocab_May_2025.apkg) | B1 | 1k–2k | 1,200 | May 2025 |
| [EN_Vocab_Jun_2025](./decks/vocabulary/01_intermediate_B1_1k-5k/EN_Vocab_Jun_2025.apkg) | B1 | 2k–3k | 1,150 | Jun 2025 |
| ... | ... | ... | ... | ... |
| [EN_Vocab_Apr_2026](./decks/vocabulary/04_proficient_C2_12k-15k/EN_Vocab_Apr_2026.apkg) | C2 | 12k–15k | 1,050 | Apr 2026 |
| [Idioms_Volume_I](./decks/idioms/Idioms_Volume_I.apkg) | B2–C1 | Mixed | 800 | 2025 |
| [Idioms_Volume_II](./decks/idioms/Idioms_Volume_II.apkg) | C1 | Mixed | 850 | 2025 |
| [Idioms_Volume_III](./decks/idioms/Idioms_Volume_III.apkg) | C2 | Mixed | 900 | 2026 |
| [Phrasal_Verbs_Complete](./decks/phrasal-verbs/Phrasal_Verbs_Complete.apkg) | B2–C2 | Mixed | 1,500 | 2025–2026 |

> 💡 Full index with word counts and breakdown: [`metadata/deck-index.csv`](./metadata/deck-index.csv)

## 🎨 Card Design Showcase

<div align="center">

**Vocabulary Card — Dark Mode**
<img src="./assets/previews/vocabulary-card-dark.png" alt="Vocabulary card dark mode" width="400"/>

**Vocabulary Card — Light Mode**
<img src="./assets/previews/vocabulary-card-light.png" alt="Vocabulary card light mode" width="400"/>

**Idiom Card**
<img src="./assets/previews/idiom-card.png" alt="Idiom card" width="400"/>

**Phrasal Verb Card**
<img src="./assets/previews/phrasal-verb-card.png" alt="Phrasal verb card" width="400"/>

</div>

Each card features:
- **Front**: English word/phrase with IPA, click-to-play audio
- **Back**: Vietnamese translation, definitions, 2–3 example sentences, synonyms/antonyms, word family, usage notes, mnemonic images

Templates use vanilla JavaScript for audio playback and responsive CSS for dark/light theme switching.

## 🚀 Getting Started

### Prerequisites
- [Anki](https://apps.ankiweb.net/) (desktop version recommended, v2.1.50+)
- ~2 GB of free disk space (for media assets across all decks)

### Installation

1. **Download** the desired `.apkg` file(s) from the [`decks/`](./decks/) directory
2. **Double-click** the `.apkg` file, or in Anki: `File → Import...`
3. Select the deck(s) and click **Import**
4. Start reviewing! Recommended new card limit: 20–30 cards/day for vocabulary decks

> 📖 Detailed import guide: [`docs/import-guide.md`](./docs/import-guide.md)

## 📂 Repository Structure

```
├── decks/                    # All .apkg files organized by CEFR level
│   ├── vocabulary/           # Main vocabulary decks by difficulty
│   ├── idioms/               # Idiom collections (3 volumes)
│   ├── phrasal-verbs/        # Phrasal verb collection
│   └── quarterly-compilations/ # Quarterly compilations (Releases only)
├── templates/                # HTML/CSS/JS source for card designs
├── metadata/                 # Deck index and field documentation
├── assets/                   # Screenshots and preview images
└── docs/                     # Guides for users and contributors
```

## 🎯 Who Is This For?

- **Vietnamese speakers** learning English at intermediate+ level
- **Self-learners** who prefer curated vocabulary progression over random word lists
- **Anki power users** who appreciate well-designed card templates
- **Linguists/educators** interested in frequency-graded vocabulary acquisition

> ⚠️ **Note on language**: Cards provide Vietnamese translations and explanations as this collection was built by and for Vietnamese learners. English-only learners may still find the structure, examples, and templates useful.

## 📈 Learning Progression Chart

![Progression chart](./assets/structure/deck-progression-chart.png)

The decks follow a deliberate 18-month trajectory:
- **Months 1–4**: Core B1 vocabulary (1k–5k frequency) — everyday communication
- **Months 5–9**: B2 expansion (5k–8k) — academic and professional contexts
- **Months 10–14**: C1 depth (8k–12k) — nuanced expression, literary vocabulary
- **Months 15–18**: C2 mastery (12k–15k) — rare words, register-specific usage

## 🔧 Technical Details

### Card Template Architecture
- **HTML**: Semantic markup with accessibility attributes
- **CSS**: CSS Grid for layout, CSS variables for theming, supports dark/light modes
- **JavaScript**: Lightweight TTS integration using Web Speech API + fallback to bundled audio
- **Responsive**: Works on Anki Desktop, AnkiMobile, and AnkiDroid

Source templates are in [`templates/`](./templates/) — feel free to fork and adapt.

### Vocabulary Source
Word frequencies follow the [BNC/COCA corpus](https://www.english-corpora.org/coca/) rankings. Each deck's README notes specify the exact frequency band covered.

## 🤝 Contributing

Contributions welcome! See [`docs/contribution.md`](./docs/contribution.md) for guidelines.

Potential areas:
- Fix typos in Vietnamese translations
- Add example sentences
- Improve card templates
- Port to other L1 languages (Spanish, Chinese, etc.)

## 📄 License

This collection is released under the [MIT License](./LICENSE). Card content derived from public domain sources (Wiktionary, Wikipedia) retains its original licenses.

## ☕ Support

If this collection helped your English learning journey, consider [buying me a coffee](https://www.buymeacoffee.com/yourusername).

---

*Built with ❤️ over 18 months of consistent Anki reviews. Total reviews: ~350,000+*
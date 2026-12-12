# 🇬🇧→🇻🇳 English Vocabulary Anki Decks

[![License: CC BY-NC-SA 4.0](https://img.shields.io/badge/License-CC%20BY--NC--SA%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by-nc-sa/4.0/)
![Deck Count](https://img.shields.io/badge/Decks-15-blue)
![Notes](https://img.shields.io/badge/Notes-15%2C000%2B-orange)
![CEFR](https://img.shields.io/badge/CEFR-B1→C2-green)
![COCA](https://img.shields.io/badge/Freq-1k→15k-lightgrey)

> A meticulously crafted Anki flashcard collection for Vietnamese learners mastering English vocabulary — from intermediate (B1, ~1k word frequency) to proficient (C2, ~15k frequency) over 18 months of consistent study.

## ✨ Highlights

- **12,000+ curated notes** across vocabulary, phrasal verbs, idioms, and common phrases
- **CEFR-graded progression**: B1 → B2 → C1 → C2, mapped to BNC/COCA word frequency bands
- **Beautifully designed cards** with custom HTML/CSS/JS templates (multiple layouts to reduce fatigue)
- **Rich content per card**: Vietnamese translation, IPA pronunciation, example sentences, synonyms, antonyms, word families, usage notes, and illustrations
- **Pronunciation audio** powered by custom JavaScript TTS integration
- **Time-tested**: each deck represents 1–2 months of active study with proven retention
- **Bidirectional learning**: forward (EN→VI) and reverse (VI→EN) cards prevent passive recognition
- **4 mixed card templates** per deck to reduce fatigue and strengthen memory encoding

## 🧪 Vocabulary Placement Test

> **Don't know where to start?** Take our interactive placement test to estimate your vocabulary size and CEFR level.

<div align="center">

### [👉 Try the Placement Test](https://WannJJ.github.io/english-vocabulary-anki-decks/tools/placement-test/)

[![Placement Test](./tools/placement-test/assets/screenshot.png)](https://WannJJ.github.io/english-vocabulary-anki-decks/tools/placement-test/)

</div>

### How it helps you

| Your estimated level | Recommended starting deck |
|---|---|
| A2 (1k–2k words) | [`01_intermediate_B1_1k-5k`](./decks/vocabulary/01_intermediate_B1_1k-5k/) |
| B1 (2k–5k words) | [`02_upper-intermediate_B2_5k-8k`](./decks/vocabulary/02_upper-intermediate_B2_5k-8k/) |
| B2 (5k–8k words) | [`03_advanced_C1_8k-12k`](./decks/vocabulary/03_advanced_C1_8k-12k/) |
| C1+ (8k+ words) | [`04_proficient_C2_12k-15k`](./decks/vocabulary/04_proficient_C2_12k-15k/) |

The test uses **30 questions** sampled across COCA frequency bands 1k–15k, with a deliberate "I don't know" option to eliminate guessing bias. See [methodology](./tools/placement-test/README.md#-methodology) for details.

Source code: [`tools/placement-test/`](./tools/placement-test/)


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

Each deck uses **4 distinct card templates** intentionally mixed together to 
prevent visual fatigue and strengthen memory through varied presentation formats.
This section showcases 2 representative templates.

### Understanding Card Directions

Every note generates **two card directions** to prevent passive recognition 
and build active recall:

| Direction | Front (Question) | Back (Answer) | Learning Goal |
|-----------|------------------|---------------|---------------|
| **Forward** (EN→VI) | English word + IPA + audio | Vietnamese meaning + examples + usage notes | Recognition & comprehension |
| **Reverse** (VI→EN) | Vietnamese meaning + image | English word + IPA + examples | Active production & recall |

This bidirectional approach forces both **receptive** and **productive** 
vocabulary knowledge — a critical distinction for moving from B2 to C1+ levels.

---

### Template A: Classic Vocabulary Layout

<div align="center">

#### Forward Card (English → Vietnamese)

**Front — What do you see?**
<img src="./assets/previews/template-A/forward-front.png" alt="Template A forward front" width="380"/>
<br><em>English word, IPA, click-to-play audio button</em>

**Back — The answer revealed**
<img src="./assets/previews/template-A/forward-back.png" alt="Template A forward back" width="380"/>
<br><em>Vietnamese meaning, 2-3 example sentences, synonyms, antonyms, word family</em>

<br>

#### Reverse Card (Vietnamese → English)

**Front — Vietnamese meaning as the prompt**
<img src="./assets/previews/template-A/reverse-front.png" alt="Template A reverse front" width="380"/>
<br><em>Vietnamese translation + illustrative image</em>

**Back — English word revealed**
<img src="./assets/previews/template-A/reverse-back.png" alt="Template A reverse back" width="380"/>
<br><em>English word with IPA, audio, example sentences, usage notes</em>

</div>

---

### Template B: Context-Rich Layout

*This template emphasizes example sentences and real-world usage, ideal for 
advanced vocabulary (C1-C2) where context matters more than direct translation.*

<div align="center">

#### Forward Card (English → Vietnamese)

**Front**
<img src="./assets/previews/template-B/forward-front.png" alt="Template B forward front" width="380"/>

**Back**
<img src="./assets/previews/template-B/forward-back.png" alt="Template B forward back" width="380"/>

<br>

#### Reverse Card (Vietnamese → English)

**Front**
<img src="./assets/previews/template-B/reverse-front.png" alt="Template B reverse front" width="380"/>

**Back**
<img src="./assets/previews/template-B/reverse-back.png" alt="Template B reverse back" width="380"/>

</div>

---

### Why 4 Templates Mixed in Every Deck?

| Template | Strength | Best For |
|----------|----------|----------|
| A — Classic | Quick scanning, clean hierarchy | High-frequency vocabulary |
| B — Context-Rich | Deep processing, nuance capture | Advanced/literary words |
| C — Minimalist | Fast review sessions | Revision of known words |
| D — Visual | Strong image association | Concrete nouns, idioms |

By mixing all 4 templates within a single deck, learners encounter the same 
word through different cognitive frames — significantly improving long-term 
retention compared to uniform card designs.

> 💡 **Note**: The same underlying note (e.g., `ubiquitous`) can appear in any 
> of the 4 templates depending on which note type it was assigned. This is 
> intentional — it trains your brain to access the word from multiple angles.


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
├── note-types/               # Raw Anki template code (with {{field}} placeholders)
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

> ⚠️ **Note on media**: This collection contains third-party images used under fair use for educational purposes. Copyright owners may request removal via the [Disclaimer](./DISCLAIMER.md).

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

Raw template code (with Anki `{{field}}` placeholders) is available in [`note-types/`](./note-types/) for advanced users who want to fork or adapt 
the card designs. Note that the recommended way to use these templates is to simply import a `.apkg` deck — the templates come embedded and ready to use.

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

**Original content** (deck structure, card templates, curation methodology, 
Vietnamese translations) is licensed under the 
[Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International License](https://creativecommons.org/licenses/by-nc-sa/4.0/).

**Third-party content** (images, audio, vocabulary data) is used under fair 
use for educational purposes. See the full [Disclaimer](./DISCLAIMER.md) for details.

This collection is distributed **for free, non-commercial educational use**. 
Commercial redistribution, bundling, or resale is prohibited by the CC-BY-NC-SA license.

## ☕ Support

If this collection helped your English learning journey, consider [buying me a coffee](https://www.buymeacoffee.com/yourusername).

---

*Built with ❤️ over 18 months of consistent Anki reviews. Total reviews: ~350,000+*
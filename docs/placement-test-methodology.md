# 📖 Vocabulary Placement Test: Methodology & Technical Documentation

This document provides a comprehensive explanation of the scientific methodology behind the Vocabulary Placement Test, including the theoretical foundations, design decisions, and scoring algorithms.

---

## 🎯 Purpose & Scope

### Why a Placement Test?

Learners often struggle to identify their appropriate starting point when using vocabulary flashcard decks. Common approaches have significant drawbacks:

| Approach | Problem |
|---|---|
| Self-assessment ("I think I'm B2") | Dunning-Kruger effect: low-level learners overestimate, high-level learners underestimate |
| Standardized tests (IELTS, TOEFL) | Expensive ($200+), test all 4 skills, not vocabulary-specific |
| Starting from Deck 1 | Wastes time on known words, leads to boredom and dropout |

Our placement test solves this by providing a **free, fast, vocabulary-specific** estimate of CEFR level in under 10 minutes.

### Scope

The test estimates **receptive vocabulary size** (words you recognize when reading/hearing) in the range of **1,000 – 15,000 word families**, mapped to CEFR levels A2 → C2.

> **Note**: This test does NOT measure productive vocabulary (words you can actively use), grammatical accuracy, or communicative competence. It is a **placement tool**, not a proficiency certificate.

---

## 🔬 Theoretical Foundation: Item Response Theory

### Classical Test Theory vs. Item Response Theory

Traditional tests use **Classical Test Theory (CTT)**, where:
- A person's score = number of correct answers
- All items are assumed to have equal difficulty
- Score interpretation depends on the specific test form

**Item Response Theory (IRT)** is more sophisticated:
- Each item has a **difficulty parameter** ($b$)
- Each person has an **ability parameter** ($\theta$)
- The probability of a correct response is a function of both

### The 3-Parameter Logistic Model (3PL)

Our test is based on the 3PL model from IRT:

$$P(\theta) = c + (1 - c) \cdot \frac{1}{1 + e^{-1.7a(\theta - b)}}$$

Where:
- $P(\theta)$ = probability of correct response for person with ability $\theta$
- $a$ = **discrimination parameter** (how well the item distinguishes high vs. low ability)
- $b$ = **difficulty parameter** (item difficulty on the same scale as $\theta$)
- $c$ = **guessing parameter** (probability of correct response by chance)

### Simplification: 2PL Model

In our implementation, we make a critical design choice: **we set $c = 0$** by including an "I don't know" option. This reduces the model to 2PL:

$$P(\theta) = \frac{1}{1 + e^{-1.7a(\theta - b)}}$$

**Why this matters**:
- Eliminates guessing bias entirely
- Scores reflect **actual knowledge**, not luck
- Particularly important at high difficulty bands (COCA 10k+) where guessing would otherwise inflate scores by 25%

We discuss this design choice in detail in the [Test Design](#-test-design-decisions) section.

---

## 🎨 Test Design Decisions

### Decision 1: Five Answer Options (4 meanings + "I don't know")

**The Problem with 4-Option Multiple Choice**

In a standard 4-option test, a test-taker who doesn't know the answer has a 25% chance of guessing correctly. This creates **score inflation**:

$$E[\text{score}] = P(\text{know}) \cdot 1 + P(\text{don't know}) \cdot 0.25$$

For a B1 learner taking a C1-level test:
- They might know 30% of words
- They guess on 70% → get 17.5% correct by luck
- Total expected score: $30\% + 17.5\% = 47.5\%$
- **Overestimation**: 47.5% vs. true ability of 30% → **58% inflation**

**The Solution: "I don't know" Option**

By adding a 5th option "I don't know":
- Guessing parameter $c$ drops from 0.25 → 0
- Test-takers are **incentivized to be honest** (no penalty for admitting ignorance)
- Scores become **unbiased estimates** of true ability

**Empirical Evidence**

Research in educational measurement (e.g., Budescu & Yu, 2007) shows that tests with "omit" options produce:
- Lower mean scores (more accurate)
- Higher validity coefficients (better correlation with true ability)
- Reduced adverse impact on test-takers who are risk-averse

### Decision 2: Question Count (20 / 30 / 40)

**The Reliability-Accuracy Tradeoff**

Test reliability ($r$) increases with the number of items ($n$) according to the **Spearman-Brown prophecy formula**:

$$r_n = \frac{n \cdot r_1}{1 + (n - 1) \cdot r_1}$$

Where $r_1$ is the reliability of a single item (typically 0.2 – 0.4 for vocabulary items).

**Calculations** (assuming $r_1 = 0.3$):

| Items ($n$) | Reliability ($r_n$) | Standard Error | Time (min) |
|---|---|---|---|
| 20 | 0.86 | ±0.5 CEFR levels | 5 – 7 |
| 30 | 0.90 | ±0.4 CEFR levels | 7 – 10 |
| 40 | 0.92 | ±0.3 CEFR levels | 10 – 13 |

**Recommendation**: **30 questions** is the optimal balance:
- Reliability > 0.90 (acceptable for placement purposes)
- Completion time < 10 minutes (reduces dropout)
- Standard error ±0.4 CEFR levels (sufficient precision for deck selection)

### Decision 3: COCA Frequency Bands (1k – 15k)

**Why BNC/COCA?**

The **British National Corpus (BNC)** and **Corpus of Contemporary American English (COCA)** are the gold standard for English word frequency. They provide:
- **Empirical basis**: Frequencies derived from billions of words of real text/speech
- **Comprehensive coverage**: Spoken, fiction, popular, academic, and news registers
- **Stable rankings**: Top 10k words are highly consistent across corpora

**Frequency → CEFR Mapping**

We map COCA frequency bands to CEFR levels using established vocabulary size research (Nation, 2006; Milton & Alexiou, 2009):

| COCA Rank | Word Families | CEFR Level | Description |
|---|---|---|---|
| 1 – 1,000 | High-frequency | A1 – A2 | Basic survival vocabulary |
| 1,000 – 2,000 | Very high-frequency | A2 | Everyday communication |
| 2,000 – 3,000 | High-frequency | B1 | General conversations |
| 3,000 – 5,000 | Mid-frequency | B1+ | Most written texts |
| 5,000 – 7,000 | Upper mid-frequency | B2 | Academic/professional contexts |
| 7,000 – 9,000 | Low-frequency | B2+ | Literary texts, nuanced expression |
| 9,000 – 12,000 | Very low-frequency | C1 | Specialized vocabulary |
| 12,000 – 15,000 | Rare | C2 | Native-level mastery |

**Sampling Strategy**

For a 30-question test, we sample **evenly across all 8 bands**:
- 4 items per band (except 12k-15k, which has 2 items due to smaller pool)
- Ensures coverage of entire difficulty spectrum
- Prevents clustering in "comfort zone" of test-taker

---

## 🧮 Scoring Methodology

### Step 1: Raw Score Calculation

For each question $i$:
$$s_i = \begin{cases} 1 & \text{if correct} \\ 0 & \text{if incorrect or "I don't know"} \end{cases}$$

Raw score:
$$S = \sum_{i=1}^{n} s_i$$

### Step 2: Band-Level Analysis

We group items by COCA frequency band and calculate **band accuracy**:

$$A_b = \frac{\text{Correct in band } b}{\text{Total items in band } b}$$

**Example** (30-question test, 4 items per band):

| Band (COCA) | Correct | Accuracy | Interpretation |
|---|---|---|---|
| 1k – 2k | 4/4 | 100% | Mastered |
| 2k – 3k | 4/4 | 100% | Mastered |
| 3k – 5k | 3/4 | 75% | Mostly acquired |
| 5k – 7k | 2/4 | 50% | Partial knowledge |
| 7k – 9k | 1/4 | 25% | Emerging |
| 9k – 12k | 0/4 | 0% | Not acquired |
| 12k – 15k | 0/2 | 0% | Not acquired |

### Step 3: Vocabulary Size Estimation

We estimate vocabulary size using the **band midpoint method**:

$$V = \sum_{b} \left( A_b \cdot W_b \right)$$

Where $W_b$ is the width of band $b$ in word families.

**Example** (continuing from above):
$$V = (1.0 \times 1000) + (1.0 \times 1000) + (0.75 \times 2000) + (0.5 \times 2000) + (0.25 \times 2000) + (0 \times 3000) + (0 \times 3000)$$
$$V = 1000 + 1000 + 1500 + 1000 + 500 + 0 + 0 = 5000 \text{ word families}$$

### Step 4: CEFR Mapping

We map vocabulary size to CEFR using thresholds from the literature:

| Vocabulary Size | CEFR Level |
|---|---|
| < 1,500 | A1 |
| 1,500 – 2,500 | A2 |
| 2,500 – 4,000 | B1 |
| 4,000 – 6,000 | B2 |
| 6,000 – 9,000 | C1 |
| > 9,000 | C2 |

**Example**: 5,000 word families → **B2**

### Step 5: Confidence Interval

We calculate a **confidence interval** based on test reliability:

$$CI = V \pm 1.96 \cdot \sqrt{V \cdot (1 - V / V_{max}) / n}$$

Where $V_{max} = 15,000$ (maximum possible vocabulary size in our test).

**Example** (V = 5000, n = 30):
$$CI = 5000 \pm 1.96 \cdot \sqrt{5000 \cdot (1 - 5000/15000) / 30}$$
$$CI = 5000 \pm 1.96 \cdot \sqrt{5000 \cdot 0.667 / 30}$$
$$CI = 5000 \pm 1.96 \cdot \sqrt{111.1}$$
$$CI = 5000 \pm 1.96 \cdot 10.5$$
$$CI = 5000 \pm 20.6$$
$$CI = [4979, 5021]$$

> **Note**: This is a simplified confidence interval. In practice, we use bootstrapping for more accurate estimates.

---

## 📊 Reliability & Validity

### Internal Consistency

We measure internal consistency using **Cronbach's alpha**:

$$\alpha = \frac{k}{k - 1} \left( 1 - \frac{\sum_{i=1}^{k} \sigma_i^2}{\sigma_X^2} \right)$$

Where:
- $k$ = number of items
- $\sigma_i^2$ = variance of item $i$
- $\sigma_X^2$ = variance of total score

**Target**: $\alpha > 0.85$ (acceptable for placement purposes)

### Test-Retest Reliability

We expect a correlation of $r > 0.85$ between scores on two administrations of the test (with different items) taken 1 week apart.

### Construct Validity

The test should correlate with:
- **Other vocabulary size tests** (e.g., Vocabulary Levels Test): $r > 0.80$
- **Standardized proficiency tests** (e.g., IELTS reading): $r > 0.70$
- **Self-rated proficiency**: $r > 0.50$ (lower correlation expected due to self-assessment bias)

### Limitations

1. **Receptive only**: Tests recognition, not production
2. **Decontextualized**: Words presented in isolation, not in context
3. **L1-dependent**: Vietnamese translations may not capture full meaning
4. **Cultural bias**: Word choices may favor certain backgrounds
5. **Practice effects**: Repeated testing may inflate scores

---

## 🛠️ Technical Implementation

### Word Bank Structure

The test uses a JSON word bank with the following schema:

```json
{
  "version": "1.0",
  "items": [
    {
      "id": "ubiquitous_001",
      "word": "ubiquitous",
      "coca_rank": 13421,
      "difficulty_band": "12000-15000",
      "question_vi": "'Ubiquitous' nghĩa là gì?",
      "options": [
        "Hiếm gặp, ít thấy",
        "Có ở khắp nơi, phổ biến",
        "Cổ xưa, lỗi thời",
        "Đặc biệt, độc đáo"
      ],
      "correct_index": 1,
      "example": "Mobile phones are ubiquitous in modern society.",
      "discrimination": 0.65,
      "difficulty": 2.1
    }
  ]
}
```

### Sampling Algorithm

```javascript
function sampleItems(wordBank, n) {
  // Group items by difficulty band
  const bands = groupBy(wordBank.items, 'difficulty_band');
  
  // Calculate items per band (proportional to band width)
  const itemsPerBand = calculateProportionalAllocation(bands, n);
  
  // Sample from each band
  const sampled = [];
  for (const [band, count] of Object.entries(itemsPerBand)) {
    const bandItems = bands[band];
    const selected = randomSample(bandItems, count);
    sampled.push(...selected);
  }
  
  // Shuffle to prevent pattern recognition
  return shuffle(sampled);
}
```

### Scoring Algorithm

```javascript
function calculateScore(responses, wordBank) {
  // Group responses by band
  const bandResults = groupBy(responses, 'difficulty_band');
  
  // Calculate band accuracy
  const bandAccuracies = {};
  for (const [band, items] of Object.entries(bandResults)) {
    const correct = items.filter(r => r.correct).length;
    bandAccuracies[band] = correct / items.length;
  }
  
  // Estimate vocabulary size
  const vocabSize = estimateVocabularySize(bandAccuracies);
  
  // Map to CEFR
  const cefrLevel = mapToCEFR(vocabSize);
  
  // Calculate confidence interval
  const ci = calculateConfidenceInterval(vocabSize, responses.length);
  
  return {
    vocabSize,
    cefrLevel,
    confidenceInterval: ci,
    bandAccuracies
  };
}
```

---

## 📚 References

### Core References

1. **Nation, I.S.P. (2006)**. *How Large a Vocabulary is Needed for Reading and Listening?* The Canadian Modern Language Review, 63(2), 175-195.
   - Establishes vocabulary size thresholds for different CEFR levels

2. **Milton, J., & Alexiou, T. (2009)**. *Vocabulary Size and the Common European Framework.* In *Researching Vocabulary in a Foreign Language Context*.
   - Empirical mapping of vocabulary size to CEFR

3. **Baker, P., et al. (2020)**. *The BNC/COCA Word Frequency Lists.* Corpus-based frequency data.
   - Source of word frequency rankings used in test

### IRT & Psychometrics

4. **Embretson, S.E., & Reise, S.P. (2000)**. *Item Response Theory for Psychologists.* Lawrence Erlbaum Associates.
   - Comprehensive introduction to IRT

5. **Budescu, D.V., & Yu, H.T. (2007)**. *A Comparison of Scoring Methods for Multiple-Choice Tests with an "Omit" Option.* Applied Psychological Measurement, 31(5), 378-394.
   - Evidence for validity of "omit" option design

6. **De Ayala, R.J. (2009)**. *The Theory and Practice of Item Response Theory.* Guilford Press.
   - Mathematical foundations of IRT models

### Vocabulary Testing

7. **Schmitt, N., et al. (2001).** *The Vocabulary Levels Test.* 
   - Classic vocabulary size test, comparison baseline

8. **Read, J. (2000).** *Assessing Vocabulary.* Cambridge University Press.
   - Comprehensive review of vocabulary assessment methods

---

## 🤝 Contributing to Methodology

We welcome contributions to improve the test methodology:

### Areas for Improvement

1. **Adaptive testing**: Implement computerized adaptive testing (CAT) to reduce test length while maintaining accuracy
2. **Contextualized items**: Add sentence-based items to test words in context
3. **Collocation testing**: Include multi-word units (phrases, collocations)
4. **Aural recognition**: Add audio items to test listening vocabulary
5. **Machine learning**: Use ML to optimize item selection and scoring

### How to Contribute

1. Fork the repository
2. Create a branch: `git checkout -b methodology-improvement`
3. Make your changes
4. Submit a pull request with detailed explanation

Please reference relevant literature when proposing methodology changes.

---

## 📞 Questions & Feedback

For questions about the methodology, please:
- Open an issue on GitHub
- Tag it with `methodology`
- Provide specific details about your concern

We aim to respond within 7 days.

---

*Last updated: December 2026*
*Version: 1.0*
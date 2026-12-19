# Placement Test Methodology  
## LexiMeter Adaptive — Receptive Vocabulary Size Estimation

| Field | Value |
|---|---|
| Document | `placement-test-methodology.md` |
| Test engine | LexiMeter Adaptive v2 |
| Construct measured | Receptive English vocabulary size |
| Frequency framework | BNC/COCA word-family frequency bands |
| Measurement range | 0–15,000 word families |
| Primary output | Estimated vocabulary size, CEFR band, confidence interval |
| Test format | Adaptive multiple-choice form–meaning recognition |
| Interface language | Vietnamese |
| Target language | English |
| Last updated | 2026-12-13 |

---

## 1. Purpose

LexiMeter Adaptive estimates how many English word families a learner is likely to recognize receptively.

The test is designed for learners who want a practical answer to questions such as:

- “Approximately how many English words do I know?”
- “Am I closer to A2, B1, B2, C1, or C2 in receptive vocabulary?”
- “Which frequency range should I study next?”
- “Is my vocabulary improving over repeated tests?”

The test is **not** intended to certify overall English proficiency. It measures one important component of proficiency: the ability to recognize the meaning of an English word form.

The adaptive design was introduced to avoid a major weakness of fixed vocabulary tests: asking low- and mid-level learners many items from frequency bands far above their likely knowledge level. Instead of forcing every user through the full 1k–15k range, LexiMeter first locates the learner’s approximate vocabulary frontier, then asks most questions around that frontier.

---

## 2. Scope

### 2.1 Construct measured

The test measures **receptive form–meaning recognition**:

> Given an English word form, can the learner identify its meaning?

The learner sees an English word and chooses the correct Vietnamese meaning from four options, or selects “I don’t know.”

The test does **not** directly measure:

- productive vocabulary use;
- spelling;
- grammar;
- listening comprehension;
- speaking ability;
- writing ability;
- depth of vocabulary knowledge;
- collocational knowledge;
- pragmatic competence;
- fluency;
- academic or domain-specific language proficiency.

Optional pronunciation playback is provided for learning and accessibility, but listening ability is not scored.

### 2.2 Unit of measurement

The reported unit is the **word family**.

A word family includes a base word and closely related inflected or derived forms. For example:

```text
happy
unhappy
happiness
happily
```

A learner who knows the core meaning of `happy` may often recognize several related forms. Word-family counting is therefore more appropriate for vocabulary-size estimation than counting every surface word form separately.

The app reports results as:

```text
≈ 4,800 word families
```

rather than:

```text
4,800 individual word forms
```

### 2.3 Frequency range

The test model covers the first 15 BNC/COCA-style frequency bands:

| Band | Approximate frequency range |
|---|---:|
| 1k | 1–1,000 |
| 2k | 1,001–2,000 |
| 3k | 2,001–3,000 |
| … | … |
| 15k | 14,001–15,000 |

The model can extrapolate beyond the tested range, but the reported measurement ceiling is 15,000 word families. Results near the ceiling are displayed as `15,000+`.

### 2.4 Intended users

The test is intended for:

- Vietnamese-speaking learners of English;
- self-assessment;
- informal placement;
- learning guidance;
- progress tracking;
- low-stakes classroom diagnostics.

It is not intended for:

- official CEFR certification;
- admissions decisions;
- employment decisions;
- high-stakes placement;
- clinical or diagnostic assessment.

---

## 3. Theoretical Foundation

### 3.1 Frequency–rank structure of vocabulary

Natural language vocabulary follows a strongly skewed frequency distribution. A small number of words occur extremely often, while most words are rare.

This is commonly discussed in relation to Zipfian frequency distributions:

```text
frequency ≈ C / rank^α
```

where `rank` is the frequency rank of a word and `α` is often close to 1 in broad corpus distributions.

For vocabulary assessment, the important implication is:

> The probability that a learner knows a word generally decreases as the word’s frequency rank increases.

Most learners know many words from the first 1k–2k bands. Fewer know words from the 5k–8k bands. Very advanced learners may know words from the 10k–15k bands.

This monotonic relationship makes frequency rank a useful difficulty scale.

### 3.2 BNC/COCA word-family bands

The test is conceptually aligned with the BNC/COCA word-family lists associated with Paul Nation’s vocabulary research.

The app does not require the full official list to be embedded. Instead, the developer supplies a curated item bank organized into 15 frequency bands.

Each band represents approximately 1,000 word families.

The quality of the test depends strongly on the quality of the bank:

- frequency placement should be approximately correct;
- glosses should be clear;
- distractors should be plausible but not synonymous;
- each band should contain enough items to support fresh sampling.

The app treats band placement as an editorial approximation. A tolerance of roughly ±1 band is assumed unless the developer performs stricter calibration.

### 3.3 Knowledge curve model

The probability of knowing a word is modeled as a decreasing logistic function of frequency rank:

```text
p(x) = 1 / (1 + exp((x − m) / s))
```

where:

| Symbol | Meaning |
|---|---|
| `x` | frequency rank |
| `p(x)` | estimated probability of knowing a word at rank `x` |
| `m` | rank at which knowledge probability is 50% |
| `s` | slope / transition-width parameter |

The parameter `m` is interpreted as the learner’s **vocabulary frontier**.

When `m` lies well inside the measurement range, total vocabulary size is approximately equal to `m`.

The estimated vocabulary size is the area under the knowledge curve:

```text
V = ∫₀^15000 p(x) dx
```

This model is psychologically plausible:

- high-frequency words are almost certainly known;
- low-frequency words are rarely known;
- there is a transition zone where knowledge is partial.

### 3.4 Adaptive testing and item information

A fixed test that asks every learner items from 1k through 15k is inefficient.

For a learner whose frontier is around 3k:

- a 1k item is usually too easy;
- a 12k item is usually too hard;
- a 3k–5k item is informative.

In item response theory, the information provided by a binary item is highest when the probability of success is near 50%.

For a simple logistic item model:

```text
I(θ) ∝ p(1 − p)
```

At `p = 0.50`:

```text
p(1 − p) = 0.25
```

At `p = 0.01`:

```text
p(1 − p) = 0.0099
```

The ratio is:

```text
0.25 / 0.0099 ≈ 25
```

So an item near the learner’s frontier can be roughly 25 times more informative than an item that is almost certainly unknown.

This is the central reason for the adaptive design.

### 3.5 Guessing and the “I don’t know” option

Each item has four meaning options plus an explicit “I don’t know” option.

The four-option format creates a 25% guessing floor. To reduce score inflation, the scoring model applies a correction for random guessing.

Let:

| Symbol | Meaning |
|---|---|
| `N` | number of items in a band |
| `k` | number of items truly known |
| `C` | number correct |
| `W` | number wrong |

Assume:

- known items are answered correctly;
- unknown items are guessed uniformly among four options.

Then:

```text
E[C] = k + (N − k) / 4
E[W] = 3(N − k) / 4
```

The corrected estimate is:

```text
C − W/3
```

Its expectation is:

```text
E[C − W/3]
= k + (N − k)/4 − [3(N − k)/4]/3
= k
```

Therefore:

```text
p̂ = (C − W/3) / N
```

is an unbiased estimate of the known proportion under the random-guessing assumption.

The “I don’t know” option is scored as zero, not as a wrong answer. This encourages honesty and reduces random guessing.

### 3.6 Online ability tracking

During the test, the app maintains a running estimate of the learner’s frontier `m`.

The test uses two complementary ideas:

1. **Staircase / bracketing search**  
   Used early to locate the approximate frontier quickly.

2. **Elo-style stochastic update**  
   Used after the frontier is located to refine the estimate.

The online update is:

```text
m_next = m + K · (y − p)
```

where:

| Symbol | Meaning |
|---|---|
| `y` | observed outcome: 1 for correct, 0 otherwise |
| `p` | predicted probability of success |
| `K` | step size |

For a correct answer:

```text
Δm = K · (1 − p)
```

For an incorrect or unknown answer:

```text
Δm = −K · p
```

This update has useful adaptive behavior:

- success on an easy item changes the estimate only slightly;
- success on a hard item changes the estimate strongly;
- failure on an easy item changes the estimate strongly;
- failure on a very hard item changes the estimate only slightly.

The step size decreases during the test to support convergence.

---

## 4. Test Design Decisions

### 4.1 Three-phase architecture

Each test has three phases.

| Phase | Name | Purpose | Typical item count |
|---|---|---|---:|
| 1 | Locate | Find the approximate vocabulary frontier | ≤8 |
| 2 | Refine | Ask informative items around the frontier | Most remaining items |
| 3 | Challenge | Expose the learner to rare words and test upper-tail knowledge | Final 3 |

The phases are visible in the interface:

```text
1. Locate frontier
2. Refine estimate
3. Challenge words
```

A frequency radar shows the current estimated frontier.

### 4.2 Phase 1 — Locate

The test starts at band 3.

Rationale:

- many learners fall roughly in the A2–B2 range;
- band 3 is a reasonable starting point for the target population;
- beginners can be detected by descending;
- advanced learners can be detected by ascending.

Rules:

| Outcome | Action |
|---|---|
| Correct while ascending | Jump upward by 2 bands |
| Wrong while ascending | Mark upper bound; descend or stop if lower bound exists |
| Correct while descending | Mark lower bound; stop |
| Wrong while descending | Continue downward |
| More than 8 locate items | Stop locate phase and use current bracket |

The phase attempts to bracket the frontier between:

```text
highest band passed
lowest band failed
```

The initial frontier estimate is the midpoint of that bracket.

Example:

```text
Highest passed band: 4
Lowest failed band: 6

Initial frontier ≈ 5,000
```

The locate phase is intentionally coarse. Its job is not precision; its job is to avoid wasting many items far above or below the learner’s level.

### 4.3 Phase 2 — Refine

After the frontier is located, the test asks most items near the current estimate.

The refine phase includes:

1. **Anchor items**  
   Up to two items from bands 1 and 2.

2. **Frontier items**  
   Items sampled around the current estimate, with jitter.

#### 4.3.1 Anchor items

Anchor items help verify the lower tail of the curve.

They are useful because adaptive tests can otherwise spend too little time on very frequent words. If a learner unexpectedly fails high-frequency items, the model needs evidence of that.

Default anchors:

```text
Band 1
Band 2
```

If a band is empty, the engine substitutes the nearest available band.

#### 4.3.2 Frontier sampling

The target rank is:

```text
target = m + U(−1000, +1000)
```

The target is converted to a band:

```text
band = floor(target / 1000) + 1
```

The engine then selects an available item from that band or the nearest suitable band.

Constraints:

- no item is repeated within a session;
- per-band caps prevent over-sampling one band;
- the engine avoids asking three consecutive items from the same band when possible;
- empty bands are skipped;
- exhausted bands are skipped.

Per-band caps:

| Mode | Cap |
|---|---:|
| Quick | 5 |
| Standard | 5 |
| Deep | 7 |

#### 4.3.3 Online update during refinement

For each non-locate item:

```text
x = band midpoint = band × 1000 − 500
p = 1 / (1 + exp((x − m) / 1500))
K = 950 − 450 × progress
```

where `progress` is the fraction of the test completed.

Then:

```text
if correct:
    m = m + K × (1 − p)
else:
    m = m − K × p
```

For routing purposes, “I don’t know” is treated as not correct.

For final scoring, “I don’t know” receives zero credit and is not penalized as a wrong answer.

This distinction is intentional:

- routing should move downward when the learner cannot answer;
- scoring should not punish honest uncertainty.

### 4.4 Phase 3 — Challenge

The final three items are challenge items.

They are sampled above the current frontier:

```text
m + 2,500
m + 4,500
m + 6,500
```

These ranks are converted to bands and deduplicated.

Purpose:

1. **Motivation**  
   Learners get to see what harder words look like.

2. **Exposure**  
   The test becomes a learning experience, not only an assessment.

3. **Upper-tail evidence**  
   If the learner knows a rare word, that is strong evidence that the frontier may be higher.

4. **Low penalty for failure**  
   If the learner does not know a rare word, the estimate barely moves downward.

Example:

```text
m = 3,000
challenge rank = 9,500
distance = 6,500
s = 1,500

p = 1 / (1 + exp(6500 / 1500))
  ≈ 0.013
```

If correct:

```text
Δm ≈ +0.987K
```

If wrong:

```text
Δm ≈ −0.013K
```

So a correct challenge answer can meaningfully raise the estimate, while a wrong challenge answer has almost no negative effect.

Challenge items are explicitly labeled in the interface to reduce frustration.

### 4.5 Item format

Each item contains:

- English headword;
- part-of-speech label;
- four Vietnamese meaning options;
- one “I don’t know” option;
- optional pronunciation button.

Example:

```text
Word: conceal
POS: verb

A. che giấu
B. mua lại
C. làm rõ
D. sụp đổ
E. Tôi không biết từ này
```

#### Why Vietnamese glosses?

The target users are Vietnamese-speaking learners.

Using Vietnamese meanings reduces construct-irrelevant reading difficulty. If the definitions were written in English, the test would partly become a reading-comprehension test.

The intended construct is:

```text
English form → meaning recognition
```

not:

```text
English form → English definition parsing → meaning recognition
```

#### Why four options?

Four options balance:

- guessing probability;
- cognitive load;
- distractor quality;
- interface simplicity.

The explicit “I don’t know” option reduces the incentive to guess.

### 4.6 Distractor generation

Distractors are generated automatically from the item bank.

Selection priorities:

1. same or adjacent frequency band;
2. same part of speech;
3. different gloss;
4. low semantic overlap with the correct gloss;
5. no duplicate gloss among options.

The engine uses a Vietnamese stopword list and token-overlap filtering to reduce synonym collisions.

Example problem:

```text
Correct gloss: mua
Candidate distractor: mua sắm
```

These share a meaningful token and should not appear together.

The filter is heuristic. It does not guarantee perfect semantic distinctness. Bank authors should still review glosses manually.

### 4.7 Feedback

After the learner answers:

- the selected option is locked;
- the correct option is highlighted;
- the correct meaning is shown;
- the frequency band may be revealed;
- the learner continues manually.

Feedback is shown only after the response is committed, so it does not contaminate the current item score.

Immediate feedback was chosen because the app is also a learning tool.

### 4.8 Test modes

| Mode | Items | Approx. time | Design target |
|---|---:|---:|---|
| Quick | 20 | ~3 min | Fast estimate |
| Standard | 30 | ~5 min | Recommended balance |
| Deep | 40 | ~7 min | Higher precision |

The advertised error ranges are design targets, not guarantees:

```text
Quick:     ±~1,300 word families
Standard:  ±~1,000 word families
Deep:      ±~800 word families
```

Actual uncertainty depends on:

- item bank quality;
- response pattern;
- frontier location;
- number of bands sampled;
- guessing behavior;
- model fit.

The app reports a bootstrap confidence interval for each result.

### 4.9 Retesting and recency avoidance

The test is designed to reduce memorization across repeated administrations.

Mechanisms:

1. **Within-session without-replacement sampling**  
   An item cannot appear twice in the same test.

2. **Persistent recency list**  
   The app stores recently seen words locally.

3. **Fresh-item preference**  
   The intended behavior is to prefer items not recently seen when the “Avoid recently seen” option is enabled.

The recency list is capped at 240 words.

See Section 12 for implementation conformance notes.

### 4.10 Accessibility and performance

The app is intentionally lightweight:

- single HTML file;
- vanilla JavaScript;
- SVG charts;
- no heavy framework;
- no server dependency;
- keyboard shortcuts;
- optional speech synthesis;
- master sound toggle;
- reduced-motion support.

This makes it usable on older laptops and low-spec devices.

---

## 5. Scoring Methodology

### 5.1 Response coding

Each response is coded as:

| Response | Code |
|---|---|
| Correct | `correct` |
| Incorrect | `wrong` |
| I don’t know | `dk` |

For scoring, responses are converted to credits.

When guessing correction is enabled:

```text
correct → +1
wrong   → −1/3
dk      →  0
```

When guessing correction is disabled:

```text
correct → +1
wrong   →  0
dk      →  0
```

### 5.2 Band aggregation

For each sampled band `b`:

```text
N_b = number of items asked in band b
C_b = number correct
W_b = number wrong
D_b = number unknown
```

The corrected known proportion is:

```text
p̂_b = clamp(mean(credits_b), 0, 1)
```

With guessing correction enabled:

```text
p̂_b = clamp((C_b − W_b / 3) / N_b, 0, 1)
```

The band midpoint is:

```text
x_b = b × 1000 − 500
```

Only bands that were actually sampled contribute observed data points.

Unsampled bands are estimated by the fitted model.

### 5.3 Online frontier tracking

The online frontier estimate is used for item selection.

It is not the final reported estimate.

The final estimate is computed after the test using the full response pattern.

Online tracking:

```text
locate phase:
    staircase / bracketing

refine + challenge phases:
    m_next = m + K × (y − p)
```

where:

```text
p = logistic((x − m) / 1500)
K = 950 − 450 × progress
```

The online estimate is clamped to:

```text
400 ≤ m ≤ 16,800
```

The full sequence of frontier estimates is stored as a trail and displayed in the results screen.

### 5.4 Final model fitting

After the test, the app fits a logistic knowledge curve to the observed band proportions.

Model:

```text
p(x) = 1 / (1 + exp((x − m) / s))
```

Objective function:

```text
Loss(m, s)
= Σ_b N_b × (p(x_b; m, s) − p̂_b)²
  + λ × [ln(s / s₀) / σ]²
```

Default regularization:

```text
λ  = 0.35
s₀ = 1500
σ  = 0.65
```

The slope prior is necessary because adaptive data are concentrated near the frontier. Without regularization, the slope parameter can be weakly identified.

Search procedure:

1. coarse grid search over `m` and `s`;
2. local refinement around the best candidate.

Default slope grid:

```text
500, 700, 950, 1250, 1600, 2050, 2600, 3300, 4200
```

Default `m` search range:

```text
−2,000 to 18,000
```

The fitted parameters are:

```text
m = estimated 50% frontier
s = estimated transition width
```

### 5.5 Vocabulary-size estimate

The reported vocabulary size is:

```text
V = ∫₀^15000 1 / (1 + exp((x − m) / s)) dx
```

Closed form:

```text
V = L − s × [softplus((L − m) / s) − softplus(−m / s)]
```

where:

```text
L = 15000
softplus(t) = ln(1 + exp(t))
```

For numerical stability:

```text
softplus(t) =
    t + ln(1 + exp(−t))    if t > 0
    ln(1 + exp(t))         otherwise
```

The result is clamped:

```text
0 ≤ V ≤ 15000
```

When `m` is well inside the range:

```text
V ≈ m
```

More precisely:

```text
V = m + s × [softplus(−m/s) − softplus((m − L)/s)]
```

The two softplus terms are boundary corrections.

### 5.6 Raw stratified sum

The app also computes a raw diagnostic sum:

```text
V_raw = Σ_sampled p̂_b × 1000
```

This is **not** the headline estimate.

In an adaptive test, many bands are intentionally not sampled. Therefore the raw sum usually undercounts total vocabulary. It is useful only as a diagnostic for the sampled portion.

The model-based integral is the primary estimate.

### 5.7 Confidence interval

The app uses a bootstrap procedure to estimate uncertainty.

Default:

```text
B = 180 bootstrap resamples
confidence level = 90%
```

For each bootstrap iteration:

1. For each sampled band, resample its observed credits with replacement.
2. Recompute the band proportion.
3. Refit the logistic curve using the coarse search.
4. Recompute `V`.

The bootstrap distribution of `V` is sorted.

The 90% interval uses approximately the 5th and 95th percentiles:

```text
CI_low  = percentile(V_boot, 0.05)
CI_high = percentile(V_boot, 0.95)
```

The bootstrap standard deviation is reported as:

```text
SE ≈ sd(V_boot)
```

#### Minimum-width guard

Very small or extreme response patterns can produce an unrealistically narrow bootstrap interval.

If:

```text
CI_high − CI_low < 250
```

the interval is widened conservatively:

```text
CI_low  = min(CI_low,  V − 450)
CI_high = max(CI_high, V + 650)
```

The interval is then clamped to:

```text
0 ≤ CI ≤ 16,500
```

This guard is a reporting safeguard, not a formal coverage guarantee.

#### What the interval covers

The bootstrap interval reflects uncertainty from:

- limited item sampling;
- response variability within sampled bands;
- model refitting.

It does not fully capture:

- incorrect frequency-band placement;
- ambiguous glosses;
- systematic guessing behavior;
- model misspecification;
- learner fatigue;
- domain mismatch between corpus frequency and learner experience.

### 5.8 CEFR mapping

The app maps vocabulary size to an indicative CEFR band.

| CEFR | Word-family range | Label |
|---|---:|---|
| A1 | 0–999 | Beginner |
| A2 | 1,000–1,999 | Elementary |
| B1 | 2,000–3,199 | Intermediate |
| B2 | 3,200–5,199 | Upper-intermediate |
| C1 | 5,200–8,499 | Advanced |
| C2 | 8,500+ | Mastery |

This mapping is a pragmatic synthesis for receptive vocabulary.

It should be interpreted cautiously because:

- CEFR is a multi-skill framework;
- vocabulary size alone does not determine CEFR level;
- published vocabulary-size thresholds vary across studies;
- receptive and productive vocabulary differ;
- learner domain affects which words are known.

The app therefore labels the CEFR result as an estimate, not a certification.

### 5.9 Reporting rules

#### Rounding

The point estimate is rounded to the nearest 100 word families.

Example:

```text
V = 4,837 → displayed as ≈ 4,800
```

#### Ceiling

If:

```text
V ≥ 14,700
```

or the sampled 15k band shows strong knowledge, the result is displayed as:

```text
15,000+
```

#### Floor

If:

```text
V < 300
```

the result is displayed as:

```text
<300
```

#### Frontier zone

The app identifies sampled bands where:

```text
0.20 ≤ p̂_b ≤ 0.80
```

These bands are reported as the learner’s vocabulary frontier zone.

This is the most useful study region: the learner already knows some words there, but not most.

#### On-target efficiency

The app computes the proportion of non-challenge items within ±1,500 ranks of the final fitted frontier.

This is shown as an adaptive-efficiency indicator.

### 5.10 Worked example

Suppose a learner completes the Standard test.

The fitted model is:

```text
m = 2,900
s = 1,250
```

The vocabulary estimate is approximately:

```text
V ≈ 3,000 word families
```

The CEFR mapping gives:

```text
B1 — Intermediate
```

A possible bootstrap interval:

```text
90% CI ≈ 2,150–3,900
```

Interpretation:

- the learner’s receptive vocabulary is probably around 3k word families;
- the frontier is near the upper B1 region;
- the next major target is B2, beginning around 3,200 word families;
- study should focus on the 3k–5k frequency range.

The app would show:

```text
Estimated vocabulary: ≈ 3,000 word families
Indicative level: B1
90% CI: 2,150–3,900
Frontier zone: approximately 2k–5k
Recommended focus: 3k–5k
```

---

## 6. Item Bank Contract

### 6.1 Data structure

The developer supplies the bank through the `RAW` object.

Each band maps to an array of triples:

```js
const RAW = {
  1: [
    ["water", "n", "nước"],
    ["remember", "v", "nhớ"]
  ],
  2: [
    ["borrow", "v", "mượn"]
  ],
  ...
  15: [
    ["nadir", "n", "điểm thấp nhất"]
  ]
};
```

Each item:

```text
[headword, part_of_speech, Vietnamese_gloss]
```

### 6.2 Part-of-speech tags

Supported tags:

| Tag | Meaning |
|---|---|
| `n` | noun |
| `v` | verb |
| `adj` | adjective |
| `adv` | adverb |

Other tags are accepted with a warning, but distractor quality may degrade.

### 6.3 Validation rules

The loader checks:

- each entry is an array;
- each entry has at least three fields;
- headword is a non-empty string;
- gloss is a non-empty string;
- duplicate headwords are rejected;
- unsupported POS tags produce warnings;
- malformed entries are skipped.

The app reports the number of valid items and the first few validation errors.

### 6.4 Minimum usability

The test is enabled only if:

```text
valid items ≥ 12
non-empty bands ≥ 3
```

This is a technical minimum, not a quality recommendation.

### 6.5 Recommended bank size

For meaningful measurement:

```text
≥ 20 items per band
```

For frequent retesting:

```text
≥ 30 items per band
```

Larger banks reduce repetition and improve sampling stability.

### 6.6 Frequency placement guidelines

Bank authors should:

- use BNC/COCA family rank where possible;
- distinguish word families from lemmas;
- avoid placing very common words in high bands;
- avoid placing extremely rare technical words in low bands;
- document any domain-specific adjustments;
- audit high-impact bands near the expected learner population.

The most important bands for typical learners are:

```text
2k, 3k, 4k, 5k, 6k, 7k
```

Errors in these bands have larger practical impact than errors in very high bands.

### 6.7 Gloss guidelines

Good glosses should be:

- short;
- natural Vietnamese;
- sense-dominant;
- POS-consistent;
- distinct from neighboring glosses;
- free of mixed-language artifacts;
- unambiguous enough for a four-option item.

Avoid:

- glosses that are near-synonyms of other options;
- glosses containing the English headword;
- overly broad glosses such as “thing” or “stuff”;
- multiple unrelated senses unless the intended sense is clear.

### 6.8 Empty-band handling

If a band has no available items, the engine selects the nearest available band.

This allows the app to function with partial banks, but results should be interpreted more cautiously when many bands are empty.

### 6.9 Demo fallback

If `RAW` is empty, the app may use a small illustrative demo bank.

The demo bank is for:

- smoke testing;
- UI demonstration;
- algorithm illustration.

It is not suitable for real measurement.

The interface warns when the demo bank is active.

---

## 7. Adaptive Selection and Edge Cases

### 7.1 Selection pseudocode

```text
function next_item(test):
    if completed_items >= budget:
        return null

    if locate_phase_not_finished and locate_count < 8:
        band = nearest_available_band(locate_current_band)
        phase = "locate"

    else:
        mark locate_phase_finished()
        initialize frontier m from bracket

        if remaining_items <= 3:
            phase = "challenge"
            band = next_challenge_band(m + 2500, m + 4500, m + 6500)

        else if anchor_queue_not_empty:
            phase = "refine"
            band = next_anchor_band(1, 2)

        else:
            phase = "refine"
            target = m + random_uniform(-1000, +1000)
            band = nearest_available_band(target, per_band_cap)

    if no available band:
        mark early_stop
        return null

    word = random_unused_word_from_band(band)
    distractors = generate_distractors(word)
    options = shuffle([correct_gloss] + distractors)

    return item
```

### 7.2 Response update pseudocode

```text
function commit(item):
    append item to responses

    if item.phase == "locate":
        update_staircase(item.band, item.correct)
        if bracket_found:
            m = midpoint_of_bracket
    else:
        x = item.band * 1000 - 500
        p = logistic((x - m) / 1500)
        K = 950 - 450 * progress

        if item.correct:
            m = m + K * (1 - p)
        else:
            m = m - K * p

    clamp m
    record frontier_trail
```

### 7.3 Early stopping

The test may stop early if:

- the bank has no unused items in reachable bands;
- all reachable bands are exhausted;
- validation leaves too few usable items.

The result is flagged as early-stopped.

### 7.4 Sparse-bank behavior

With sparse banks:

- nearest-band substitution becomes more frequent;
- per-band caps may be relaxed;
- confidence intervals widen;
- extrapolation carries more weight;
- results become less stable.

The app should be used only as a rough diagnostic under these conditions.

---

## 8. Outputs and Data Handling

### 8.1 Result outputs

The results screen reports:

- estimated vocabulary size;
- 90% confidence interval;
- indicative CEFR band;
- CEFR description;
- next-level gap;
- frontier zone;
- sampled vs. extrapolated bands;
- fitted knowledge curve;
- adaptive frontier trail;
- item review list;
- challenge-item outcomes;
- test duration;
- accuracy counts;
- adaptive-efficiency indicator.

### 8.2 JSON export

The exported JSON includes:

```json
{
  "app": "LexiMeter Adaptive",
  "date": "...",
  "mode": "standard",
  "questions": 30,
  "estimatedVocabulary": 4800,
  "ci90": {
    "low": 3900,
    "high": 5700
  },
  "cefr": "B2",
  "logistic": {
    "m": 4700,
    "s": 1400
  },
  "sampledBands": [1, 2, 3, 4, 5, 6, 8],
  "extrapolatedBands": [7, 9, 10, 11, 12, 13, 14, 15],
  "items": [],
  "frontierTrail": []
}
```

The export is intended for:

- personal records;
- research auditing;
- debugging;
- external analysis;
- longitudinal tracking.

### 8.3 Local storage

The app stores data locally in the browser:

- settings;
- selected mode;
- recent test history;
- recently seen words.

No learner responses are sent to a server by the app.

### 8.4 Privacy

The app is local-first.

External dependencies may include Google Fonts. If offline use is required, fonts should be self-hosted or removed.

---

## 9. Reliability, Validity, and Fairness

### 9.1 Reliability argument

The test improves efficiency by concentrating items near the frontier.

However, reliability still depends on:

- number of items;
- bank size;
- band coverage;
- gloss quality;
- guessing behavior;
- stability of the learner’s knowledge.

The bootstrap interval should always be shown with the point estimate.

### 9.2 Validity argument

The construct is narrow but meaningful:

```text
recognition of English form → Vietnamese meaning
```

This is a legitimate component of receptive vocabulary knowledge.

The test has plausible content validity if the bank is frequency-organized and glosses are accurate.

It does not establish full language proficiency.

### 9.3 Fairness considerations

Potential fairness issues:

- translation ambiguity;
- dialect differences;
- domain-specific vocabulary exposure;
- uneven bank quality across bands;
- guessing策略 differences;
- test anxiety;
- familiarity with multiple-choice tests.

Mitigations:

- explicit “I don’t know” option;
- guessing correction;
- POS labels;
- distractor overlap filtering;
- immediate feedback;
- transparent methodology;
- confidence intervals;
- repeated testing with fresh samples.

### 9.4 Recommended validation program

Before using the test for institutional placement, conduct local validation.

#### Simulation study

Generate synthetic learners across:

```text
m ∈ [500, 15000]
s ∈ [800, 2500]
```

Measure:

- bias;
- RMSE;
- CI coverage;
- item efficiency;
- early-stop rate.

Suggested targets for Standard mode:

```text
|bias| < 300 word families
RMSE < 900 word families
90% CI empirical coverage: 85–93%
```

#### Concurrent validity

Compare with an established vocabulary test, such as:

- Vocabulary Size Test;
- Vocabulary Levels Test;
- updated VLT;
- yes/no vocabulary test with pseudowords.

Suggested target:

```text
r ≥ 0.80
```

#### Test–retest reliability

Administer twice with fresh samples, separated by several days.

Suggested targets:

```text
r ≥ 0.85
mean absolute difference < 600 word families
```

#### Item analysis

Review:

- facility by band;
- discrimination;
- distractor selection frequency;
- gloss collisions;
- unexpected high-frequency failures;
- unexpected low-frequency successes.

#### Bank audit

Spot-check frequency placement against BNC/COCA or another justified frequency source.

---

## 10. Limitations and Responsible Use

### 10.1 Main limitations

1. **Receptive only**  
   The test does not measure productive vocabulary.

2. **Model-dependent extrapolation**  
   Unsampled bands are estimated from the fitted curve.

3. **Bank quality dependence**  
   Incorrect frequency placement directly biases results.

4. **Translation ambiguity**  
   L1 glosses can introduce noise.

5. **Small sample per band**  
   Adaptive tests ask fewer items per band than fixed stratified tests.

6. **CEFR is indirect**  
   Vocabulary size alone cannot determine a full CEFR level.

7. **No proctoring**  
   Self-assessment assumes honest responding.

8. **No time pressure**  
   The test is a power test, not a speed test.

### 10.2 Responsible use guidelines

Do:

- report the confidence interval;
- treat the result as an estimate;
- use trends across multiple tests;
- use the frontier zone for study planning;
- audit the bank regularly;
- label CEFR output as indicative.

Do not:

- use the result as an official CEFR certificate;
- use a single score for high-stakes decisions;
- ignore the confidence interval;
- treat unsampled-band estimates as direct observations;
- assume the demo bank is measurement-grade.

---

## 11. Parameter Reference

| Parameter | Value |
|---|---:|
| Number of bands | 15 |
| Band width | 1,000 |
| Measurement ceiling | 15,000 |
| Band midpoint | `b × 1000 − 500` |
| Quick items | 20 |
| Standard items | 30 |
| Deep items | 40 |
| Locate start band | 3 |
| Locate max items | 8 |
| Locate upward jump | +2 bands |
| Anchor bands | 1, 2 |
| Refine jitter | ±1,000 |
| Quick/Standard band cap | 5 |
| Deep band cap | 7 |
| Challenge offsets | +2,500, +4,500, +6,500 |
| Online slope | 1,500 |
| Initial K | 950 |
| Final K | 500 |
| Online m clamp | 400–16,800 |
| Fit m range | −2,000–18,000 |
| Slope grid | 500–4,200 |
| Slope prior center | 1,500 |
| Slope prior λ | 0.35 |
| Slope prior σ | 0.65 |
| Bootstrap resamples | 180 |
| Confidence level | 90% |
| CI percentiles | 5%, 95% |
| Minimum CI width guard | 250 |
| Reporting rounding | nearest 100 |
| Ceiling display threshold | 14,700 |
| Floor display threshold | 300 |
| Recency list cap | 240 |
| Minimum usable items | 12 |
| Minimum non-empty bands | 3 |
| Recommended items/band | ≥20 |

---

## 12. Implementation Conformance Notes

The methodology above describes the intended adaptive engine.

When auditing the reference implementation, verify the following details:

1. **Timer initialization**  
   Real test sessions should initialize `startedAt` when the test begins. Otherwise duration reporting may be invalid.

2. **Cross-session recency preference**  
   The app maintains a persistent seen-word list. Confirm that item selection actually prefers unseen words when the “Avoid recently seen” setting is enabled.

3. **Demo-bank labeling**  
   Ensure results based on the fallback demo bank are clearly labeled as non-measurement-grade.

4. **Bank validation visibility**  
   Validation warnings should remain visible to the developer or administrator.

These notes are implementation-quality checks, not changes to the scoring theory.

---

## 13. References

Beglar, D. (2010). A Rasch-based validation of the Vocabulary Size Test. *Language Testing, 27*(1), 101–118.

Council of Europe. (2020). *Common European Framework of Reference for Languages: Learning, teaching, assessment — Companion volume*. Council of Europe Publishing.

Efron, B., & Tibshirani, R. J. (1993). *An Introduction to the Bootstrap*. Chapman & Hall.

Elo, A. E. (1978). *The Rating of Chessplayers, Past and Present*. Arco.

Hu, M., & Nation, P. (2000). Unknown vocabulary density and reading comprehension. *Reading in a Foreign Language, 13*(1), 403–430.

Kaernbach, C. (1991). Simple adaptive testing with the weighted up-down method. *Perception & Psychophysics, 49*, 227–229.

Laufer, B., & Ravenhorst-Kalovski, G. C. (2010). Lexical threshold revisited: Lexical text coverage, learners’ vocabulary size and reading comprehension. *Reading in a Foreign Language, 22*(1), 15–30.

Lord, F. M. (1980). *Applications of Item Response Theory to Practical Testing Problems*. Lawrence Erlbaum.

Meara, P., & Buxton, B. (1987). An alternative to multiple choice vocabulary tests. *Language Testing, 4*(2), 142–154.

Milton, J. (2009). *Measuring Second Language Vocabulary Acquisition*. Multilingual Matters.

Nation, I. S. P. (2012). *The BNC/COCA word family lists*. Victoria University of Wellington.

Nation, I. S. P. (2013). *Learning Vocabulary in Another Language* (2nd ed.). Cambridge University Press.

Nation, I. S. P., & Beglar, D. (2007). A vocabulary size test. *The Language Teacher, 31*(7), 9–13.

Robbins, H., & Monro, S. (1951). A stochastic approximation method. *The Annals of Mathematical Statistics, 22*(3), 400–407.

Schmitt, N., Schmitt, D., & Clapham, C. (2001). Developing and exploring the behaviour of two new versions of the Vocabulary Levels Test. *Language Testing, 18*(1), 55–88.

van der Linden, W. J., & Glas, C. A. W. (Eds.). (2010). *Elements of Adaptive Testing*. Springer.

Wainer, H. (Ed.). (2000). *Computerized Adaptive Testing: A Primer* (2nd ed.). Lawrence Erlbaum.

Webb, S., & Nation, P. (2017). *How Vocabulary Is Learned*. Oxford University Press.

Zipf, G. K. (1949). *Human Behavior and the Principle of Least Effort*. Addison-Wesley.

---

## 14. Version Notes

### v2 — Adaptive engine

Changes from the original fixed stratified design:

- replaced full-range fixed sampling with adaptive frontier localization;
- added three-phase test architecture;
- added challenge tail;
- added online Elo-style frontier tracking;
- added weighted logistic fitting with slope regularization;
- added bootstrap confidence intervals;
- added sampled-vs-extrapolated band visualization;
- added adaptive trail visualization;
- added bank validation and empty-band substitution;
- left the production word bank empty for developer-supplied data.

### Original v1 — Fixed stratified engine

The original version sampled every band from 1k to 15k.

That design was statistically transparent but inefficient for typical learners, because many items were far above their likely vocabulary frontier.

The adaptive version preserves the frequency-band framework while improving item relevance and learner experience.
# System Design: Takemeter

## Overview

The community is centered on structured analysis of soccer naratives where it matches reports, posts and commentary as well
1. `Analysis`
2. `Hot_take`
3. `Reaction`
4. `Celebration`
These labels distinguish between factual reporting, evidence-based interference, subjective opinion, and emotional or symbolic expression. This seperation matters because it allows readers to quickly identify, what is erifiable versus what is in terpretive or emotional, improving clarity, reducing misinformation making large volume of sports content easier to compare and analyze at scale.
Labels used for classification:
## Analysis: 
primarly describes statistical data, verifiable facts, match events,rules or structured casual experiments withut adding subjective judgement.
Example: “He scored in the 10th minute against Saudi Arabia.”
## Hot_take:
Subjective interpretation, predictions or evalutive claims that go beyond what is strictly human supported statements.
Example: His presence changes the feel of the Spain team.”
## Reaction:
Emtional symobiolic or any human expression for current narrative-driven description tied to the events, gestures or human responses rather than analytic claims.
Example: “There was a cheer back in Rocafonda after the goal.”
## Celebration:
Explicit goal-related or achievement-related moments expressed through gestures, rituals, or immediate post-event symbolism.
Example: “Yamal made a ‘304’ gesture referencing his hometown zip code.”

### Hard edge case(Boundary ambiguity)

Edge case: `Emotional framed factual information`
Example: “Messi’s hat trick inspired Argentina to cruise into the knockout stage.”

This sits between Analysis (it references factual outcomes like a hat trick and qualification) and Hot_take/Reaction (it attributes “inspiration” and “cruising,” which are interpretive).
## Handling rule:

If the sentence contains a testable factual core + evaluative framing, split classification by dominant intent:
If the emphasis is on what happened → classify as Analysis
If the emphasis is on impact, mood, or interpretation → classify as Hot_take
In borderline cases where emotional framing changes the causal meaning (e.g., “because of him, they won easily”), default to Hot_take, since causality attribution is interpretive rather than factual.

---

### Documented difficult labeling decisions

These are real examples from the dataset that required deliberate decisions rather than obvious classification.

---

**Edge case 1 — Analysis vs Hot_take**

> *”The key detail isn’t just the 18 goals, but the pattern: penalties, cutbacks, and late decisive actions under extreme pressure.”*

**Why it was hard:** The sentence references a verifiable number (18 goals) and specific factual categories (penalties, cutbacks), which read as Analysis. But the framing — “the key detail isn’t just X, but the pattern” — is a journalist structuring an argument and directing the reader toward an interpretation. The phrase “late decisive actions under extreme pressure” is evaluative, not measurable.

**Decision: Analysis**
The dominant intent is to describe what the statistical record shows. The evaluative framing (“key detail,” “pattern”) is organizational rather than opinion-forming — it’s organizing facts, not claiming something beyond them. If the sentence had said “this pattern proves Messi is the greatest clutch performer ever,” it would flip to Hot_take.

**Rule extracted:** A sentence that uses evaluative framing to structure factual observations stays Analysis if every claim in it is independently verifiable. It becomes Hot_take only when the framing introduces a causal or normative claim that can’t be verified.

---

**Edge case 2 — Reaction vs Celebration**

> *”He performed sujood (Islamic bowing) after scoring.”*

**Why it was hard:** Sujood is a religious ritual performed immediately after scoring — it is directly tied to the goal event, which points toward Celebration. But it is also a solemn spiritual gesture rather than an exuberant achievement gesture, and the sentence describes what he did (a human/symbolic act) rather than expressing the achievement itself.

**Decision: Reaction**
The Celebration label is reserved for gestures that express the achievement — pointing to the sky, badge-kissing, running to the corner. Sujood is an act of gratitude and faith; its meaning points inward (spiritual response) rather than outward (celebrating the goal with the crowd). The fact that it followed a goal is context, not the defining content.

**Rule extracted:** Post-goal gestures that are primarily religious, private, or inward-facing → Reaction. Post-goal gestures that are primarily exuberant, crowd-directed, or achievement-symbolic → Celebration.

---

**Edge case 3 — Analysis vs Reaction**

> *”Cristiano Ronaldo’s limp display in the 1-1 draw with Congo DR has reignited debate about whether he should start at 41.”*

**Why it was hard:** The sentence contains a verifiable fact (1-1 scoreline, Congo DR opponent) and a factual observation (debate has reignited). But “limp display” is a subjective characterization of his performance, not a statistic. “Has reignited debate” is a narrative claim about public discourse rather than a measurable event.

**Decision: Analysis**
Despite “limp display” being evaluative language, the sentence’s dominant purpose is to report a factual situation — a poor result and the consequence (renewed debate about selection). The evaluative word is journalistic shorthand for a broadly observable performance, not a personal opinion claim. The sentence makes no normative judgment of its own — it reports that others are debating.

**Rule extracted:** When evaluative language is used to characterize a performance that is broadly observable (and the sentence does not itself assert the evaluation as the author’s claim), treat it as Analysis. When the author is clearly asserting the evaluation as their own position, it becomes Hot_take.

---

**Edge case 4 — Hot_take vs Reaction**

> *”The uncertainty around a previously injured knee suggests this is less an isolated incident and more a load-management failure under tournament intensity, forcing Argentina into rapid defensive recalibration ahead of knockouts.”*

**Why it was hard:** This reads like structured analytical reasoning — it uses the word “suggests,” references a specific injury, and draws a causal conclusion about team tactics. That framing resembles Analysis. But every claim is interpretive: “load-management failure,” “forcing recalibration,” and the causal chain from knee uncertainty to tactical consequence are all inferences, not facts.

**Decision: Hot_take**
The sentence does not report what happened — it argues a causal mechanism that cannot be verified. “Suggests” signals the author is offering an interpretation, not stating a fact. The tactical consequence (“forcing rapid defensive recalibration”) is also an evaluative claim about Argentina’s internal situation, not a reported fact. Dominant intent is interpretation, not description.

**Rule extracted:** Sentences that use clinical-sounding language (“suggests,” “indicates,” “points to”) to construct a causal argument are Hot_take if the causal chain itself is not independently verifiable — the formal register does not make an inference into a fact.

### Data collection plan:

**Where will you collect examples?**

Sources used and planned:
- ESPN match reports and live blogs (primary source — structured, multi-label content per article)
- ESPN World Cup Daily summaries (good for hot_takes and reactions from journalists)
- Twitter/X post text from verified football journalists and fan accounts (reaction and celebration heavy)
- Reddit r/soccer match threads (dense reaction and hot_take content)
- BBC Sport and The Athletic match summaries (analysis heavy, good for balance checks)

**How many per label?**

Final distribution (309 examples):

| Label | Count | % |
|-------|-------|---|
| analysis | 79 | 25.6% |
| hot_take | 78 | 25.2% |
| reaction | 77 | 24.9% |
| celebration | 75 | 24.3% |
| **Total** | **309** | |

Source breakdown:

| Source | Count |
|--------|-------|
| human | 120 |
| ai_assisted | 55 |
| unlabeled | 134 |

**What will you do if a label is underrepresented after 200 examples?**

1. **Targeted scraping**: Focus next collection round exclusively on underrepresented classes. For Reaction and Celebration, mine post-goal Twitter threads, player interviews, and fan reaction segments from match reports.
2. **Do not oversample randomly**: Duplicate rows inflate confidence without adding signal — instead collect genuinely new examples.
3. **Synthetic augmentation (last resort)**: Paraphrase existing Reaction/Celebration examples using an LLM to generate surface variation while preserving label intent. Mark these as synthetic in the dataset and hold out all synthetic rows from the test set.
4. **Adjust class weights during training**: If imbalance persists, use weighted loss so the model penalizes misclassifying minority classes more heavily — prevents the model from defaulting to Analysis for ambiguous inputs.

---

### Evaluation metrics

**Why accuracy alone is not enough:**
The dataset is class-imbalanced (54% Analysis). A model that predicts Analysis for everything achieves 54% accuracy while being completely useless. Accuracy hides per-class failure.

**Metrics to use:**

| Metric | Why it matters here |
|--------|-------------------|
| **Macro F1** | Averages F1 equally across all 4 classes regardless of size — forces the model to perform well on Reaction and Celebration, not just Analysis |
| **Per-class F1 (all 4 classes)** | Lets us verify each class independently hits its threshold — a high macro F1 can still hide one collapsed class |
| **Per-class Precision & Recall** | Precision catches false positives (e.g. mislabeling Hot_takes as Analysis); Recall catches false negatives (e.g. missing Celebrations entirely) |
| **Confusion matrix** | Shows which label pairs are being confused — quantifies the Analysis↔Hot_take and Reaction↔Celebration error rates as exact percentages |
| **Cohen's Kappa** | Measures inter-annotator agreement above chance on the 40-example human benchmark set |

**Primary metric: Macro F1** — because it treats all four classes equally and directly reflects whether the classifier is useful across the full label space, not just the dominant one.

---

### Test set protocol

To make results objectively verifiable, the evaluation setup must be fixed before training begins:

**Split strategy:** 70% train / 15% validation / 15% test — stratified by label so each split preserves class proportions.

**Minimum test set size per class:** At least 20 examples per class in the test set. This means the full dataset must reach ~300 examples before evaluation results are statistically meaningful for Reaction and Celebration. At 200 examples with current distribution, the test set would have only ~3 Celebration examples — F1 on 3 examples is not interpretable.

**Human benchmark set:** A fixed held-out set of 40 examples (10 per class), labeled independently by 2 annotators who did not label the training data. Cohen's Kappa computed on this set. Model is then evaluated on the same 40 examples. This produces a single comparable number: model F1 vs human F1 on identical inputs.

**Lock the test set:** Test examples are never used for training, tuning, or threshold adjustment. Validation set is used for all tuning decisions.

---

### Definition of success

**Minimum viable (good enough for deployment):**

| Check | Threshold | How to verify |
|-------|-----------|---------------|
| Macro F1 on test set | ≥ 0.70 | `sklearn.metrics.f1_score(average='macro')` on held-out test set |
| Per-class F1: Analysis | ≥ 0.75 | Per-class F1 report |
| Per-class F1: Hot_take | ≥ 0.65 | Per-class F1 report |
| Per-class F1: Reaction | ≥ 0.55 | Per-class F1 report |
| Per-class F1: Celebration | ≥ 0.55 | Per-class F1 report |
| Analysis misclassification rate | ≤ 25% of Hot_takes predicted as Analysis | Read directly from confusion matrix row for Hot_take |
| No invisible class | Each class must appear in ≥ 10% of model predictions | Count predicted label distribution on test set |

**Genuinely useful (target for v1 community tool):**

| Check | Threshold | How to verify |
|-------|-----------|---------------|
| Macro F1 on test set | ≥ 0.80 | `sklearn.metrics.f1_score(average='macro')` |
| Per-class F1: Analysis | ≥ 0.82 | Per-class F1 report |
| Per-class F1: Hot_take | ≥ 0.78 | Per-class F1 report — this boundary is the core product value |
| Per-class F1: Reaction | ≥ 0.70 | Per-class F1 report |
| Per-class F1: Celebration | ≥ 0.70 | Per-class F1 report |
| Human agreement gap | Model Macro F1 within 8 points of human Macro F1 on the 40-example benchmark set | Compute both scores on the identical 40 examples, subtract |
| Cohen's Kappa (human-human) | ≥ 0.65 on the benchmark set | Confirms the task itself is learnable — if humans can't agree, the thresholds above are invalid |

**Why these thresholds are objectively verifiable:**
Every threshold above produces a single number from a fixed computation on a locked dataset. There is no room for interpretation — either the number meets the threshold or it does not. The human benchmark protocol specifies exactly who labels what and how agreement is computed, so it can be reproduced by anyone with access to the 40-example set.

---

### AI Tool Plan

#### 1. Label stress-testing

**Purpose:** Catch weak label boundaries before annotating 200+ examples. If the AI generates posts that can't be cleanly classified, the definitions need tightening — fixing this now is far cheaper than relabeling a full dataset later.

**Tool:** Claude (claude-sonnet-4-6)

**Prompt template to use:**
> "Here are four label definitions for a sports post classifier: [paste definitions + edge case rule]. Generate 10 short posts (1–2 sentences each) that sit at the boundary between [Label A] and [Label B]. Make them as ambiguous as possible — I want to stress-test where my definitions break down."

**Boundary pairs to test (in order of priority):**

| Pair | Why it's the hardest boundary |
|------|-------------------------------|
| Analysis ↔ Hot_take | Factual framing with causal or evaluative language — the most common confusion in the dataset |
| Reaction ↔ Celebration | Both are emotional/expressive; difference is whether it's tied to a specific goal gesture vs general crowd/player emotion |
| Hot_take ↔ Reaction | Subjective interpretation vs emotional response — easily conflated when a journalist describes mood |
| Analysis ↔ Celebration | Milestone facts (e.g. "Messi scored his 18th goal") that could read as either record-reporting or achievement-symbolism |

**What to do with the output:**
- Try to label each generated post using current definitions
- If any post takes more than 10 seconds to classify, the definition has a gap
- Document every post that required a rule change in the edge case section of this file
- Do not add AI-generated stress-test posts to the training dataset — they are definition probes, not real examples

**Status:** To be completed before annotation exceeds 200 examples. ✗ Not yet done.

---

#### 2. Annotation assistance

**Decision:** Yes — use an LLM to pre-label batches before manual review.

**Tool:** Claude (claude-sonnet-4-6) via Claude.ai chat

**Workflow:**
1. Collect a raw batch of 20–30 posts from a new article
2. Send to Claude with the full label definitions and edge case rule, asking for a label + one-line reason per post
3. Review every prediction manually — accept, reject, or correct each one
4. Never accept a label without reading the post yourself

**Tracking pre-labeled examples:**
- Add a `source` column to the CSV with values: `human` or `ai_assisted`
- All pre-labeled rows corrected by a human are marked `ai_assisted` (not `human`) — the AI touched them regardless of whether the final label changed
- The test set must contain only `human`-sourced rows or `ai_assisted` rows where the human explicitly confirmed the label after independent consideration
- Disclose the `ai_assisted` count in the AI usage section of the final writeup

**What to watch for during review:**
- Claude tends to default to Analysis for any sentence containing a statistic, even when framing is evaluative — override these
- Claude struggles with Reaction vs Celebration — check every post involving gestures, crowd scenes, or post-goal behavior manually

---

#### 3. Failure analysis

**When to run:** After model evaluation, before writing up results. Take the full list of wrong predictions from the test set and run the analysis below.

**Tool:** Claude (claude-sonnet-4-6)

**Prompt template to use:**
> "Here is a list of posts my classifier got wrong, along with the true label and the predicted label: [paste wrong predictions]. Identify any patterns — are there specific linguistic features, sentence structures, or topic types that consistently confuse the model? Group the errors by confusion pair (e.g. Analysis predicted as Hot_take) and describe what they have in common."

**What to look for:**

| Pattern type | What it would mean |
|---|---|
| All Reaction misclassified as Hot_take | Model doesn't distinguish emotional framing from evaluative opinion — definitions or training examples for Reaction need more variety |
| Celebration collapsed into Analysis | Model sees milestone facts but misses the gestural/symbolic element — add more explicit gesture language to Celebration examples |
| Hot_take predicted as Analysis whenever a statistic appears | Weighted loss isn't solving the surface-feature shortcut — may need to add more hard negative examples (stat-containing Hot_takes) to training |
| Errors cluster on one player (e.g. Messi) | Model may be learning player name → Analysis as a spurious shortcut rather than sentence structure |

**How to verify the patterns yourself:**
- Read every misclassified example in each pattern group — confirm the pattern is real, not a hallucinated generalization
- Count the examples in each group: a pattern claimed from 2 examples is not a pattern
- For each confirmed pattern, either add a definition clarification or add targeted training examples before retraining — document which fix was applied

---

## Final Results

### Dataset used
- Total: 309 examples, 70/15/15 stratified split
- Train: 216 | Val: 46 | Test: 47
- Distribution: analysis=79, hot_take=78, reaction=77, celebration=75 (nearly perfectly balanced)

### Split used for evaluation
| Split | Examples |
|-------|----------|
| Train | 216 |
| Val | 46 |
| Test | 47 |

### Baseline vs Fine-tuned comparison

| Metric | Baseline (Claude zero-shot) | Fine-tuned (DistilBERT) | Improvement |
|--------|----------------------------|------------------------|-------------|
| Accuracy | 0.596 | 0.787 | +19 points |
| Macro F1 | 0.58 | 0.78 | +20 points |

### Per-class results

| Class | Baseline F1 | Fine-tuned F1 | Change |
|-------|-------------|---------------|--------|
| Analysis | 0.83 | 0.81 | -2 points |
| Hot_take | 0.67 | 0.67 | No change |
| Reaction | 0.43 | 0.80 | +37 points |
| Celebration | 0.40 | 0.86 | +46 points |

### Success criteria check

| Check | Threshold | Result | Status |
|-------|-----------|--------|--------|
| Macro F1 minimum viable | ≥ 0.70 | 0.78 | ✅ Passed |
| Macro F1 genuinely useful | ≥ 0.80 | 0.78 | ❌ Just short |
| Per-class F1: Analysis | ≥ 0.75 | 0.81 | ✅ Passed |
| Per-class F1: Hot_take | ≥ 0.65 | 0.67 | ✅ Passed |
| Per-class F1: Reaction | ≥ 0.55 | 0.80 | ✅ Passed |
| Per-class F1: Celebration | ≥ 0.55 | 0.86 | ✅ Passed |

### Key finding

Fine-tuning added almost no value on Analysis and Hot_take — the zero-shot baseline was already strong on those. The entire gain came from Reaction (+37 points) and Celebration (+46 points). These two classes require understanding subtle distinctions that a prompt description alone cannot capture — seeing labeled examples was essential.

The Celebration baseline recall was 0.25 (caught only 3 of 12 real examples). Fine-tuning raised it to 0.75. This confirms the hypothesis that minority classes with subtle gesture-based distinctions cannot be zero-shot classified reliably.

---

## Baseline Struggle Hypothesis

**Split used:** 70/15/15 stratified  
**Train: 178 | Val: 38 | Test: 39**

| Split | analysis | hot_take | reaction | celebration |
|-------|----------|----------|----------|-------------|
| Train | 83 | 48 | 27 | 20 |
| Test  | 18 | 10 | 6  | 5  |

---

### Hypothesis 1 — Analysis ↔ Hot_take (highest risk confusion)

Analysis is 46% of the test set (18/39). When the model is uncertain, it gravitates toward the majority class — predicting Analysis is the path of least resistance because it is right nearly half the time by default.

Hot_takes that contain player names, statistics, or match facts look like Analysis on the surface. The only discriminating signal is whether the author is asserting an interpretation rather than reporting a fact — that requires reading intent, not just recognizing vocabulary. The model is expected to frequently predict Analysis for Hot_take inputs.

**Expected pattern in confusion matrix:** `true_hot_take → pred_analysis` will be the largest off-diagonal number.

**To verify after fine-tuning:** Check whether the Hot_take recall improves. If it stays low, add more hard-negative training examples — Hot_takes that contain statistics (stat-containing opinions are the hardest boundary).

---

### Hypothesis 2 — Reaction ↔ Celebration (second highest risk)

Both labels are expressive and emotional. Both appear in post-goal contexts. Both can reference gestures or crowd behavior. The discriminating rule — inward/religious gesture → Reaction, crowd-directed achievement gesture → Celebration — requires the model to read symbolic intent, not surface vocabulary.

With only 6 Reaction and 5 Celebration test examples, the model needs to be nearly perfect on both. Missing 2 Celebration examples already produces ~40% miss rate for that class, driving F1 below the 0.55 minimum viable threshold even if everything else is correct.

**Expected pattern:** Celebration predicted as Reaction or vice versa, especially on post-goal religious gestures (sujood edge case) and milestone-fact sentences framed as achievements.

**To verify after fine-tuning:** Check Reaction and Celebration recall independently. If Celebration recall is near zero, the model may be collapsing it entirely into Analysis (milestone facts) or Reaction (expressive framing).

---

### Hypothesis 3 — Minority class statistical fragility

This is not a model failure — it is a mathematical consequence of small test set sizes:

| Class | Test examples | Miss 2 → error rate | Approx F1 impact |
|-------|--------------|---------------------|-----------------|
| Celebration | 5 | 40% miss rate | F1 ≈ 0.50 |
| Reaction | 6 | 33% miss rate | F1 ≈ 0.57 |

Even a well-calibrated model can fall below the minimum viable threshold (0.55) on these classes due to test set size alone, not classification quality.

**What this means for fine-tuning:** Do not over-optimize for Celebration/Reaction F1 on this specific test split — the numbers have high variance. Use the confusion matrix pattern (which direction the errors go) as the signal, not the absolute F1 value.

---

### Summary: What to check first after fine-tuning

| Check | Threshold | Hypothesis it tests |
|-------|-----------|-------------------|
| Hot_take recall | ≥ 0.65 | Hypothesis 1 — majority class bias |
| `true_hot_take → pred_analysis` confusion cell | ≤ 3 out of 10 | Hypothesis 1 — direction of confusion |
| Celebration F1 | ≥ 0.55 | Hypothesis 2 + 3 combined |
| Predicted Analysis share of all predictions | ≤ 55% | Model not using Analysis as a fallback |
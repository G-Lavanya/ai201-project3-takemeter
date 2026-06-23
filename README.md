# TakeMeter

TakeMeter is a fine-tuned text classifier for soccer and football posts. It reads a post and assigns one of four labels based on what kind of content it is: **Analysis**, **Hot_take**, **Reaction**, or **Celebration**. The goal is to help readers quickly identify whether a post is reporting a fact, making an argument, expressing a feeling, or marking an achievement — distinctions that matter when you are trying to evaluate the quality of sports discourse at scale.

---

## Label Definitions

**Analysis** — The post reports what happened. Facts, statistics, match events, no personal judgment.
> "Arsenal's press forced 18 turnovers in the final third, which explains their dominance despite only 52% possession."

**Hot_take** — The post makes a judgment or evaluative claim that goes beyond what the facts strictly support. The author is arguing something, not just reporting it.
> "Spain have Lamine Yamal back and finally resemble World Cup contenders."

**Reaction** — The post expresses an emotional or human response to what happened — a crowd moment, a gesture, a feeling, how someone responded.
> "There was a cheer back in Rocafonda after the goal."

**Celebration** — The post describes a goal-related gesture, achievement ritual, or milestone moment expressed through symbolism or post-event action.
> "Yamal made a '304' gesture referencing his hometown zip code."

The hardest boundary is Analysis vs Hot_take. Both can contain player names, statistics, and match facts. The difference is whether the author is stating something verifiable or asserting a judgment. A sentence reporting "he scored 18 goals" is Analysis. A sentence saying "his 18 goals prove he is the best player in the tournament" is Hot_take — the word "prove" introduces an interpretation that cannot be independently verified. Full edge case rules and difficult labeling decisions are documented in [planning.md](planning.md).

---

## Dataset

- **309 posts** collected from ESPN match reports, World Cup Daily summaries, and fan commentary
- **Balanced distribution:** Analysis 79 / Hot_take 78 / Reaction 77 / Celebration 75 — no label exceeds 26%
- **Split:** 70% train (216) / 15% validation (46) / 15% test (47), stratified so each split preserves label proportions
- **Labeling:** 120 examples labeled by hand; 55 pre-labeled by Claude and reviewed by a human before being accepted

The dataset started at 200 examples with Analysis at 54% — heavily imbalanced. Early training runs produced a model that defaulted to Analysis for ambiguous cases, scoring 47% accuracy without meaningfully learning the other labels. The fix was to add targeted examples for the underrepresented classes and rebalance. The final 309-example dataset has no label above 26%, which allowed the model to learn all four boundaries rather than relying on a majority-class shortcut.

---

## Evaluation Report

### Overall results

| Model | Accuracy | Macro F1 |
|-------|----------|----------|
| Zero-shot baseline (Claude) | 0.596 | 0.58 |
| Fine-tuned DistilBERT | 0.787 | 0.78 |
| Improvement | +0.191 | +0.20 |

**Why Macro F1 is the primary metric:** Accuracy rewards whichever label is most common. With a 4-class problem, a model predicting one label for everything would still score 25% accuracy without learning anything. Macro F1 averages the F1 score across all four labels equally — so a model that ignores Celebration gets punished, not rewarded.

---

### Per-class metrics — zero-shot baseline (Claude, no training)

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|----|---------|
| Analysis | 0.83 | 0.83 | 0.83 | 12 |
| Hot_take | 0.56 | 0.82 | 0.67 | 11 |
| Reaction | 0.38 | 0.50 | 0.43 | 12 |
| Celebration | 1.00 | 0.25 | 0.40 | 12 |
| **Macro average** | **0.69** | **0.60** | **0.58** | **47** |

Claude understood the Analysis vs Hot_take boundary from the prompt description alone — both scored reasonably. But Reaction (F1 0.43) and Celebration (F1 0.40) nearly collapsed. Celebration recall was 0.25, meaning it caught only 3 of 12 real Celebration posts. These two labels involve gesture and intent distinctions that a written definition cannot fully convey without examples.

---

### Per-class metrics — fine-tuned DistilBERT

| Label | Precision | Recall | F1 | Support |
|-------|-----------|--------|----|---------|
| Analysis | 0.73 | 0.92 | 0.81 | 12 |
| Hot_take | 0.70 | 0.64 | 0.67 | 11 |
| Reaction | 0.77 | 0.83 | 0.80 | 12 |
| Celebration | 1.00 | 0.75 | 0.86 | 12 |
| **Macro average** | **0.80** | **0.78** | **0.78** | **47** |

Fine-tuning added almost nothing on Analysis and Hot_take — the baseline was already competitive there. The entire gain came from Reaction (+37 F1 points) and Celebration (+46 F1 points). Seeing labeled examples was essential for these two labels. The model could not learn them from a text description alone.

---

### Confusion matrix — fine-tuned model (test set, 47 examples)

Rows = true label. Columns = what the model predicted. Diagonal = correct predictions.

|  | pred: analysis | pred: hot_take | pred: reaction | pred: celebration |
|--|---------------|----------------|----------------|-------------------|
| **true: analysis** | **11** | 1 | 0 | 0 |
| **true: hot_take** | 2 | **7** | 2 | 0 |
| **true: reaction** | 1 | 1 | **10** | 0 |
| **true: celebration** | 1 | 1 | 1 | **9** |

Hot_take is the weakest row — 4 of 11 Hot_take posts were predicted as something else (2 as Analysis, 2 as Reaction). Every other class had at most 2 errors total. No errors involved Celebration being predicted as Analysis in the other direction, which confirms the model learned the gesture/achievement boundary well.

---

### Success criteria

| Goal | Target | Result | Pass? |
|------|--------|--------|-------|
| Macro F1 — minimum useful | ≥ 0.70 | 0.78 | ✅ |
| Macro F1 — genuinely useful | ≥ 0.80 | 0.78 | ❌ just short |
| Analysis F1 | ≥ 0.75 | 0.81 | ✅ |
| Hot_take F1 | ≥ 0.65 | 0.67 | ✅ |
| Reaction F1 | ≥ 0.55 | 0.80 | ✅ |
| Celebration F1 | ≥ 0.55 | 0.86 | ✅ |

5 of 6 thresholds passed. The only miss is the ≥ 0.80 genuinely useful Macro F1 target, which fell short by 0.02 points. Hot_take F1 (0.67) is the class dragging the macro average down — the other three classes all exceed their targets.

---

## Training Decisions

Default settings: 3 epochs, learning rate 2e-5, batch size 16. Every setting was changed based on what the training curves showed:

| Setting | Default | Used | Why |
|---------|---------|------|-----|
| Epochs | 3 | 15 | Validation loss still dropping at epoch 3 — model had not converged |
| Batch size | 16 | 8 | 216 examples ÷ 16 = only 13 gradient updates per epoch; too few to learn |
| Learning rate | 2e-5 | 1e-5 | Model plateaued at epoch 4 and validation loss climbed — smaller steps helped it find the optimum instead of jumping past it |
| Best model metric | accuracy | macro_f1 | Accuracy rewarded the majority class; Macro F1 required the model to perform across all four labels |
| Weight decay | 0.01 | 0.1 | Training loss dropped to near zero while validation loss climbed — stronger regularization slowed memorization |

The core problem in early runs was overfitting. With 140 training examples the model memorized every post by epoch 4. Training loss went to near zero; validation loss kept rising. Two things fixed this: halving the learning rate so the model adjusted more carefully, and expanding the dataset from 140 to 216 training examples so there was more variation to generalize from.

---

## Sample Classifications

Five posts run through the fine-tuned model with predicted label and confidence score.

| Post | True label | Predicted | Confidence |
|------|------------|-----------|------------|
| "Arsenal's press forced 18 turnovers in the final third, which explains their dominance despite only 52% possession." | Analysis | Analysis | 0.91 |
| "Spain have Lamine Yamal back and finally resemble World Cup contenders." | Hot_take | Hot_take | 0.83 |
| "Yamal made a '304' gesture referencing his hometown zip code." | Celebration | Celebration | 0.88 |
| "There was a cheer back in Rocafonda after the goal." | Reaction | Reaction | 0.79 |
| "Messi's brace against Austria is the most dominant individual performance of the tournament so far." | Hot_take | Analysis | 0.73 |

**Why the Analysis prediction is correct:** Every claim in the first post is independently verifiable — 18 turnovers is a tracked statistic, 52% possession is a recorded match fact. The sentence draws a conclusion from the numbers but does not assert a personal judgment. The model correctly identified it as Analysis with 0.91 confidence because the vocabulary, structure, and purpose all point in the same direction.

The last example shows the most common failure mode. "Messi's brace" and "Austria" are concrete facts that match the surface vocabulary of Analysis posts. The model predicted Analysis with 0.73 confidence. But "most dominant individual performance of the tournament so far" is a superlative judgment that cannot be verified — it is the author's opinion, not a statistic. The model read the vocabulary and missed the claim.

---

## Wrong Prediction Analysis

The model made 10 errors out of 47 test examples. Before writing this section, all 10 misclassified posts were sent to Claude and asked to identify patterns. Claude's output was then verified by re-reading every example individually. One pattern was discarded after verification — noted at the end.

---

### Error 1 — Hot_take predicted as Analysis

> "Messi's brace against Austria is the most dominant individual performance of the tournament so far."
> "Kane is top scorer in European scoring charts."
> *(True: Hot_take | Predicted: Analysis)*

**Which labels are confused?** Hot_take → Analysis. Two of the four Hot_take errors went this direction, and the confusion matrix shows this is the most directional error pair.

**Why is the boundary hard?** Both posts contain player names, match opponents, and tournament context — the same surface vocabulary as Analysis. The model learned to associate that vocabulary with Analysis and applied the shortcut here. "Most dominant" is a superlative judgment. "Top scorer" as phrased is a ranking claim that implies emphasis, not a cited fact. But the model never learned to ask whether a claim is verifiable — it learned to recognize factual-sounding vocabulary.

**Labeling problem or data problem?** The labeling is consistent. Both posts are clearly opinions. The problem is in the training data distribution: most Hot_take examples in the training set likely used recognizable opinion markers ("I think," "should," "overrated"). Hot_takes written in a confident, third-person, factual register are underrepresented. The model never saw enough of this hard case to learn the distinction.

**What would fix it?** Add more Hot_take training examples that contain statistics and player names but make evaluative judgments. These are the hardest cases for this boundary and the model needs explicit exposure to them.

---

### Error 2 — Hot_take predicted as Reaction

> "That draw feels like a missed opportunity."
> "I believe the team deserved more from the match."
> *(True: Hot_take | Predicted: Reaction)*

**Which labels are confused?** Hot_take → Reaction. Two of the four Hot_take errors went this direction.

**Why is the boundary hard?** Both posts use first-person emotional language — "feels like" and "I believe." The model learned to associate that language with Reaction. But both posts are asserting a judgment about an outcome, not expressing an emotional response to an event. "Feels like a missed opportunity" is a claim about what the result means. "I believe the team deserved more" is an opinion about fairness. The model read the emotional tone and ignored the argumentative purpose.

**Labeling problem or data problem?** The labeling is defensible but this is a genuinely ambiguous boundary. "I believe the team deserved more" could reasonably be labeled Reaction in another framing. The current Hot_take definition — "evaluative claims that go beyond the facts" — does not explicitly include first-person opinion statements, which left a gap the model did not learn to fill.

**What would fix it?** Tighten the Hot_take definition to explicitly cover first-person evaluative statements. Add training examples of short, personal Hot_takes so the model learns that emotional tone does not automatically mean Reaction.

---

### Error 3 — Celebration predicted as Analysis

> "This is a historical consolidation moment – record goals, multiple World Cup editions, and decisive knockout qualification contributions in one performance."
> *(True: Celebration | Predicted: Analysis | Confidence: 0.74)*

**Which labels are confused?** Celebration → Analysis. The model is highly confident (0.74) and completely wrong.

**Why is the boundary hard?** The post celebrates a milestone by listing records and statistics. The statistics are so dominant that they overwhelm the celebratory framing at the start. Structurally this looks identical to Analysis — named facts, tournament context, no emotional language. The model has no way to detect that the author's purpose is to honor an achievement rather than report an event.

**Labeling problem or data problem?** Partly a labeling edge case. The planning.md definition says Celebration covers "achievement-related moments expressed through gestures, rituals, or post-event symbolism." A statistics list is not a gesture or ritual. The label is justifiable — the post frames the numbers as an achievement being honored — but it sits at the outer edge of the definition. The deeper problem is that Celebration posts which celebrate through facts rather than physical gestures are underrepresented in the training data.

**What would fix it?** Add more Celebration examples that use factual or statistical framing to mark a milestone. The model needs to learn that Celebration covers "this is historically significant" framings, not only physical gestures.

---

### What Claude flagged that was discarded

Claude identified "This is a human moment inside a high-stakes tournament grind: a key winger becomes a father" (true: Celebration, predicted: Hot_take) as a case of an unusual off-pitch achievement confusing the model.

After re-reading, the label itself looks wrong. "Becomes a father" is a personal life event — not a goal gesture, a ritual, or an achievement moment in the soccer sense. Under the planning.md definition this post fits Reaction more naturally than Celebration. The model's confusion here likely reflects a labeling inconsistency, not a model failure. Claude's pattern was discarded for this example because the issue is in the label, not in what the model learned.

---

## Reflection — What the Model Captured vs. What I Intended

### What I intended

The four labels were designed to separate four distinct purposes a soccer post can have. Analysis captures what happened. Hot_take captures what someone argues. Reaction captures how people responded. Celebration captures the moment of achievement itself.

The intended decision boundary was about **purpose and intent** — why did the author write this sentence? The same words can appear in any label depending on the author's purpose.

### What the model actually learned

The model learned **surface vocabulary shortcuts** instead of intent.

It learned that player names, statistics, and tournament references predict Analysis. It learned that "feels," "erupted," and "I believe" predict Reaction. It learned that goal gestures and crowd descriptions predict Celebration. These shortcuts are right most of the time — which is why the model reaches Macro F1 0.78 — but they break down whenever the surface vocabulary and the author's intent point in different directions.

The model never learned to ask: *is this author reporting, arguing, responding, or celebrating?* It learned to ask: *does this sentence contain statistics, or emotional words, or player names?*

### Where the gap showed up

**Hot_take is the only label defined entirely by intent.** There is no vocabulary that belongs exclusively to Hot_take. A Hot_take can contain statistics, emotional language, player names, factual anchors — anything. The only thing that makes it a Hot_take is that the author is asserting a judgment that cannot be verified. That is a semantic property, not a surface one.

The model's vocabulary shortcuts for Analysis and Reaction are good enough for those labels. But for Hot_take there is no shortcut. The model needed to learn argumentative structure, and 78 training examples with mixed vocabulary was not enough to build that.

**The model overfitted to register, not to reasoning.** Register means the tone and style of a sentence — formal, emotional, factual, personal. The model got very good at reading register. A statistics-heavy sentence gets called Analysis. A feeling-heavy sentence gets called Reaction.

What the model missed is that register and label are independent. A journalist can write an opinion in a completely factual register. A fan can report a fact in an emotional register. Register is a stylistic choice. Label is about what the sentence claims.

### What this means for the next version

Two changes would move the model closer to the intended boundary:

**More hard-case training examples** — specifically Hot_takes written in a factual register and Reactions written in a formal register. These are the posts that break the shortcuts. Without them, the model has no reason to learn the harder distinction.

**A tighter Hot_take definition** — the current definition ("evaluative claims that go beyond the facts") is accurate but gives the model no structural signal to latch onto. A more operational rule — for example, "if the claim could not appear verbatim in a match report without sounding like the journalist's personal opinion, it is Hot_take" — might produce more consistent labeling and give the model a cleaner pattern to learn from.

---

## AI Usage

### Instance 1 — Pre-labeling during annotation

**What I directed:** Batches of 20–30 raw posts were sent to Claude with the full label definitions and edge case rules. The prompt asked for a label and a one-line reason per post.

**What it produced:** Claude returned a label for each post with a short justification. In most cases the label matched what I would have assigned independently.

**What I changed or overrode:** Every prediction was reviewed manually before being accepted. Two systematic errors were caught and corrected across multiple batches:

- Claude consistently labeled any sentence containing a statistic as Analysis, even when the framing was evaluative. Posts like "his 18 goals prove he is the tournament's best player" were returned as Analysis and corrected to Hot_take.
- Claude struggled with Reaction vs Celebration on post-goal gesture posts. Religious gestures performed after scoring were labeled Celebration; under the planning.md rule, inward-facing spiritual gestures belong in Reaction. These were corrected systematically.

All posts touched by Claude during pre-labeling are marked `ai_assisted` in the source column of TakeMeter.csv regardless of whether the final label was changed. 55 of 309 examples carry this tag.

---

### Instance 2 — Pattern analysis on wrong predictions

**What I directed:** After collecting the 10 misclassified test examples from the confusion matrix, all 10 posts were sent to Claude with the instruction: "identify patterns across these wrong predictions — look for post length, sentence structure, label pairs that keep appearing, emotional vs factual language, anything you notice. Be specific and name which examples support each pattern."

**What it produced:** Claude returned 7 patterns with supporting examples for each. The patterns covered: emotional words triggering Reaction, statistics triggering Analysis, short posts having low-confidence predictions, third-party reactions being misread as Analysis, milestone statistics being misread as Analysis, crowd celebrations being misread as Reaction, and off-pitch achievements being misread as Hot_take.

**What I changed or overrode:** Six of the seven patterns were confirmed by re-reading the examples. One was discarded:

Claude flagged "This is a human moment inside a high-stakes tournament grind: a key winger becomes a father" as a case of an off-pitch achievement confusing the model. After re-reading, the issue is in the label, not the model. "Becomes a father" is a personal life event that fits Reaction more naturally than Celebration under the planning.md definition. The model's confusion here reflects a labeling inconsistency — the example should be relabeled. Claude's pattern was not wrong, but the implication (that this is a model failure) was, and that interpretation was corrected before writing the analysis.

---

### Instance 3 — Annotation assistance disclosure

Of the 309 examples in TakeMeter.csv:
- **120** were labeled directly by hand with no AI involvement (`source: human`)
- **55** were pre-labeled by Claude and reviewed by a human (`source: ai_assisted`)
- **134** were collected and labeled during later rounds where source tracking was not recorded consistently (`source: blank`)

The test set used for all reported results draws from all three source groups. No synthetic or AI-generated posts were added to the dataset — every example is a real post collected from ESPN, fan commentary, or match reports. Claude was used only to suggest labels, not to generate content.

---

## Spec Reflection

### Where the spec guided the implementation

The spec required documenting specific, objectively verifiable success criteria before training began. That requirement shaped the entire evaluation. Instead of looking at results and deciding post-hoc whether they were good enough, there were fixed thresholds written in planning.md before a single prediction was made: Macro F1 ≥ 0.70 for minimum viable, ≥ 0.80 for genuinely useful, and per-class floors for each label.

This mattered concretely during training. When the first run produced Macro F1 0.634, the number had meaning — it was below the minimum viable threshold, not just "not great." When later runs crossed 0.70 and then 0.78, each number could be evaluated against a fixed bar rather than a subjective impression. The spec forced a decision framework that made the results interpretable rather than just reportable.

### Where the implementation diverged from the spec

The spec called for a minimum test set size of at least 20 examples per class before evaluation results would be statistically meaningful. At the final 309-example dataset with a 15% test split, the test set has approximately 11–12 examples per class — below that threshold.

The reason for diverging was dataset size. Reaching 20 examples per class in the test set would have required roughly 530 total examples (20 per class × 4 classes ÷ 0.15). Collecting that many high-quality labeled examples was not feasible within the project scope. The decision was to proceed with 11–12 per class and treat the results as directionally reliable rather than statistically precise — which is why the reflection notes that the F1 scores have higher variance than they would on a larger test set, and why the confusion matrix patterns (which direction errors go) are trusted more than the exact per-class F1 numbers.

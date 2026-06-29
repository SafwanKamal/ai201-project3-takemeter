# TakeMeter: Classifying r/anime Posts

A 4-way text classifier for posts from **r/anime** (and **r/Animesuggest**). It sorts a post by the
author's *primary intent*: are they asking for something to watch, sharing an opinion, reporting
industry news, or asking a factual logistics question? The intended use is an **assistive auto-flair /
routing tool** for the subreddit, suggesting a flair a moderator can accept or override.

This README is the final report and is self-contained. The working notes, label-definition history, and
the pre-annotation stress-test live in [planning.md](planning.md) and [edge_cases.md](edge_cases.md).

---

## 1. Community & Task

**Community:** r/anime, one of the largest anime communities on Reddit, with a high daily post volume
and a distinct vocabulary (titles, "watch order," "sauce," "Season 2 announced," "anime-only vs. manga
reader"). It's a good classification target because its post types are *functionally* different (asking
vs. sharing vs. reporting) yet overlap heavily in surface language, so the interesting work is at the
boundaries rather than in obvious keyword matching.

**Task:** single-label, 4-way classification of a post's title + body text.

---

## 2. Labels

| Label | Definition |
|---|---|
| `recommendation_request` | A post whose primary purpose is to ask other users to **suggest anime to watch**, based on stated tastes, a show just finished, or a mood/genre. |
| `discussion_analysis` | A post whose primary purpose is to **share the author's own opinion, interpretation, or critique** and invite reaction, rather than to ask for something. |
| `news_announcement` | A post whose primary purpose is to **share factual, time-sensitive industry information** such as release dates, new seasons, trailers, or licensing, usually centered on an external source. |
| `help_question` | A post whose primary purpose is to **request a factual, answerable answer** such as watch order, where to watch, or identifying a show/scene/source, as opposed to taste-based suggestions. |

The operative annotation rule (full version in [planning.md](planning.md) §3): **(1)** is the author
*sharing* (take leads to discussion, fact leads to news) or *requesting* (titles lead to rec, an answer leads to help)? **(2)** for
requests, is the answer a matter of *taste* (rec) or *fact* (help)?

---

## 3. Dataset

- **220 real posts**, balanced **55 per label** (max class share 25%, so no imbalance problem).
- Collected from the **public PullPush.io archive** of real Reddit submissions (Reddit's own JSON API and
  WebFetch were both blocked from the build environment; **no posts were fabricated**). Every row is
  traceable to its Reddit submission ID in [data_sources.csv](data_sources.csv).
- Sources: r/Animesuggest (57, recommendation-heavy) and r/anime (163).
- Split by the notebook: **70% train / 15% val / 15% test**, giving ~154 train, ~33 test (~8 per class).
- Labeling: the search-query bucket served as an **LLM pre-label**, then **every post was read and
  corrected by hand** against the §2 definitions. Correction was substantial, not cosmetic. For example, many
  "find this half-remembered anime" posts in r/Animesuggest were re-labeled `help_question` (identification),
  not `recommendation_request`. 12 genuine edge calls are flagged in the `notes` column of `data.csv`.

---

## 4. Evaluation Report

Two models are compared on the same 33-example held-out test set:
- **Fine-tuned:** `distilbert-base-uncased` fine-tuned on the training split.
- **Baseline:** `llama-3.3-70b-versatile` zero-shot via Groq, given the label definitions + decision rule.

### 4.1 Overall accuracy

| Model | Accuracy |
|---|---|
| Fine-tuned DistilBERT (epoch 9, best) | **0.879** (29/33) |
| Fine-tuned DistilBERT (epoch 6) | 0.818 (27/33) |
| Fine-tuned DistilBERT (epoch 3) | 0.576 (19/33) |
| Llama-3.3-70B zero-shot baseline | **1.000** (33/33), leakage-safe |

> **Note on the perfect baseline (leakage-safe).** This 1.000 was produced *after* a leakage audit and
> re-run. The original prompt's few-shot examples were paraphrased from dataset rows (3 of 4 matched real
> posts), which risked leaking test answers; the prompt was rewritten to use **synthetic examples verified
> absent from every split**, and the baseline still scored 33/33. So the figure is **not** inflated by test
> leakage. It should still be read with small-sample caution: with 33 test examples (~8/class), the true
> accuracy could sit somewhat below 100% and still yield zero errors by chance. The honest reading is *"the
> 70B zero-shot model made no errors on this clean, separable test set."*

### 4.2 Per-class metrics

**Fine-tuned model (epoch 6, the run whose full misclassification list we captured):**

| Label | Precision | Recall | F1 | Support |
|---|---|---|---|---|
| recommendation_request | 0.692 | 1.000 | 0.818 | 9 |
| discussion_analysis | 0.833 | 0.625 | 0.714 | 8 |
| news_announcement | 1.000 | 1.000 | 1.000 | 8 |
| help_question | 0.833 | 0.625 | 0.714 | 8 |
| **macro avg** | **0.840** | **0.812** | **0.812** | 33 |

**Baseline (Llama-3.3-70B), leakage-safe prompt:** all classes P=R=F1=**1.000** (33/33), re-run with
synthetic few-shot examples (see note above).

### 4.3 Confusion matrix: fine-tuned model (epoch 6)

Rows = true label, columns = predicted. Reconstructed exactly from the 6 misclassifications; row/column
totals verified against accuracy 27/33. (Image: [confusion_matrix_epoch6.png](confusion_matrix_epoch6.png).)

| true ↓ \ pred → | rec | discussion | news | help | **total** |
|---|---|---|---|---|---|
| **recommendation_request** | **9** | 0 | 0 | 0 | 9 |
| **discussion_analysis** | 2 | **5** | 0 | 1 | 8 |
| **news_announcement** | 0 | 0 | **8** | 0 | 8 |
| **help_question** | 2 | 1 | 0 | **5** | 8 |
| **predicted total** | 13 | 6 | 8 | 6 | 33 |

**What the matrix says:** `news_announcement` is perfectly separated (8/8, zero confusion either way).
Every error involves the **rec/discussion** and **discussion/help** boundaries, exactly the hard
boundaries predicted in planning.md §3. `recommendation_request` is a **magnet class**: recall 1.00 but
precision only 0.69, because 4 of the 6 errors were *other* classes wrongly predicted as rec. The model
over-reaches for "recommendation" whenever a post is phrased as a question.

### 4.4 Convergence across epochs (3 / 6 / 9)

| Epochs | Test accuracy | Test errors | Δ correct |
|---|---|---|---|
| 3 | 0.576 (19/33) | 14 | n/a |
| 6 | 0.818 (27/33) | 6 | +8 |
| 9 | 0.879 (29/33) | 4 | +2 |

**Observation: this is convergence, not overfitting.** Test accuracy **rises monotonically** with more
epochs. Overfitting would show up as test accuracy *peaking and then declining* (or train loss dropping to 0 while
val loss climbs); we see neither. At **3 epochs the model is underfit** (it hadn't yet learned the task;
57% is barely above the 25% random / ~27% majority baseline). By **6 epochs** it has learned the easy
structure, and by **9 epochs** it is **approaching convergence with diminishing returns** (+8 correct from
3 to 6 but only +2 from 6 to 9). The remaining errors at epoch 9 sit on the same rec/discussion/help boundary,
which suggests they are a *data/boundary* limit, not a *training-time* one: more epochs would not fix them,
but more boundary-case training data might. (Caveat: with only 33 test examples, each step is a handful of
posts, so treat the trend as directional, not precise.)

### 4.5 Misclassified examples (epoch 6): analysis

All six errors, with the model's (low) confidence:

| # | Post (truncated) | True | Predicted | Conf |
|---|---|---|---|---|
| 1 | "Aot watch order is killing me" | help_question | discussion_analysis | 0.29 |
| 2 | "What's YOUR favorite anime opening?? I'll give my top 5 with reasoning…" | discussion_analysis | recommendation_request | 0.38 |
| 3 | "The Beginning After the End should just be cancelled lol … having seen 2 episodes…" | discussion_analysis | help_question | 0.36 |
| 4 | "What's a character everyone mistakenly hates. Or people hate and you love…" | discussion_analysis | recommendation_request | 0.39 |
| 5 | "Where to you watch anime … best quality subtitles with emotional accuracy and cultural depth" | help_question | recommendation_request | 0.42 |
| 6 | "Anime ending explanation (Strike the Blood) … I give a summary of what I thought to share…" | help_question | recommendation_request | 0.39 |

**Three worked through in depth:**

**Example #4, "What's a character everyone mistakenly hates…" (discussion to rec).**
This is a discussion prompt: the author wants others to *share opinions to debate*, not to *supply titles
to watch*. The model saw an interrogative structure soliciting input and defaulted to
`recommendation_request`. **Why hard:** the surface form ("What's…?", inviting many replies) is identical
to a recommendation request; the only distinguishing signal is *what is being solicited* (opinions vs.
titles), which is semantic, not lexical. **Labeling or data?** This was labeled consistently with my
definitions (sharing/soliciting a take = discussion); the model simply hasn't learned the intent boundary.
It's a **data/boundary problem**: the training set has too few question-form discussion posts to teach
the distinction. **Fix:** add more discussion examples phrased as opinion-soliciting questions.

**Example #1, "Aot watch order is killing me" (help to discussion).**
A textbook `help_question` (watch order), but only **six words** and phrased emotionally ("killing me")
rather than as an explicit "how do I…". **Why hard:** there's almost no signal. The strongest help cue,
"watch order," is buried, and the emotional phrasing leans toward an opinion/vent. Note the **lowest
confidence of any prediction (0.29)**: the model was genuinely unsure. **Labeling or data?** Data/length:
short, low-information posts give the classifier little to key on. **Fix:** more short help posts, or route
sub-0.4-confidence predictions to human review (see §4.6, where every error was below 0.5).

**Example #6, "Anime ending explanation (Strike the Blood)… I give a summary of what I thought to share"
(help to rec).** This one is partly **my labeling boundary, not pure model error.** I labeled it
`help_question` (an "ending explanation" request), but the body actually says the author *shares their own
summary and thoughts*, which reads closer to `discussion_analysis`. The post genuinely straddles the
boundary, and the model (predicting rec) was wrong in a different direction than the label. **Fix:** this
is an **annotation-consistency flag**. A tighter rule for "explanation request vs. sharing my own
reading" (planning.md R4) would help both me and the model.

### 4.6 AI-assisted pattern analysis (surfaced, then verified)

Per the milestone instructions, I gave the six misclassifications to an LLM and asked it to find common
themes, **then re-read every example to confirm or discard each pattern.**

| Pattern proposed | Verified? | Evidence |
|---|---|---|
| One directional confusion dominates: things get pulled **into `recommendation_request`** | ✅ Confirmed | 4 of 6 errors predict rec; rec precision is 0.69 vs. recall 1.00, so it over-predicts. |
| **Question-form discussion** posts read as rec | ✅ Confirmed | #2 and #4 are opinion-soliciting questions mislabeled rec. |
| **Short / low-information** posts fail | ✅ Confirmed | #1 (6 words) is the lowest-confidence error (0.29). |
| **Taste/preference vocabulary** drags help into rec | ✅ Confirmed | #5 ("best quality… emotional accuracy… cultural depth") plus "new to anime" framing. |
| `news_announcement` is involved in errors | ❌ **Discarded** | News had **zero** errors; the LLM speculated about news/discussion confusion that does not occur in the data. |
| All errors are low-confidence | ✅ Confirmed + useful | every wrong prediction is 0.29 to 0.42 (< 0.5), so a confidence threshold could catch most misfires. |

The discarded pattern is worth noting: the LLM proposed a plausible-sounding news/discussion confusion that
**the confusion matrix flatly contradicts**, which is exactly why the "verify yourself" step matters.

### 4.7 Sample Classifications (fine-tuned model, epoch 6)

Real predictions with the model's confidence. The three misfires below are the low-confidence cases from
§4.5; the `news_announcement` row is a correctly-predicted, confidently-handled example.

| Post (truncated) | Predicted | Confidence | Correct? |
|---|---|---|---|
| "Ao Ashi Season 2 Announced (Teaser Visual)" | news_announcement | high (class scored 8/8) | ✅ |
| "What's YOUR favorite anime opening?? I'll give my top 5…" | recommendation_request | 0.38 | ❌ (true: discussion) |
| "Where to you watch anime … best quality subtitles…" | recommendation_request | 0.42 | ❌ (true: help) |
| "Aot watch order is killing me" | discussion_analysis | 0.29 | ❌ (true: help) |

**Why the correct prediction is reasonable:** *"Ao Ashi Season 2 Announced (Teaser Visual)"* is classified
`news_announcement` because it carries the class's near-unique surface signature: a proper title plus an
announcement phrase ("Season 2 Announced", "Teaser Visual"). This is a case where *structure and intent
agree*, which is why `news_announcement` was the one class the model classified with zero errors (8/8). The
contrast with the three misfires is the whole story: the model is reliable when surface form matches intent,
and uncertain (all errors < 0.5 confidence) exactly when they diverge.

### 4.8 Reflection: what I intended to capture vs. what the model captured

I designed the labels around **authorial intent**: *why* is this post here (to ask, to share, to report),
and *what kind of answer* does it want (taste vs. fact). What the fine-tuned model actually learned is a
**surface-form proxy** for that intent:

- **What it captured well:** `news_announcement`, because intent and form coincide. Announcements have a
  distinctive lexical signature ("Announced", "Season 2", "Teaser Visual", a title) that the model nailed
  with zero errors. Here the decision boundary *is* the intent.
- **What it overfit to:** the heuristic **"a question implies a request for recommendations."** Recommendation
  posts dominate the interrogative/"suggest/looking for" surface pattern in the training data, so the model
  treats interrogative structure as a strong rec signal. That's why opinion-soliciting questions (#2, #4)
  and even a help question with preference words (#5) collapsed into rec.
- **What it missed:** the *purpose behind* a question, namely soliciting opinions to debate (discussion) vs.
  soliciting titles to watch (rec) vs. soliciting a fact (help). That distinction is semantic and
  context-dependent, and ~154 training examples weren't enough for a 66M-parameter model to internalize it.

In short: my labels are about **intent**; the model learned **lexical and structural cues that correlate
with intent**, and it fails precisely where those cues point one way while the true intent points another.
That gap is the most honest description of this classifier.

---

## 5. Definition of Success: did we meet it?

From planning.md §6:

| Criterion | Target | Result (epoch 9 / epoch 6) | Met? |
|---|---|---|---|
| Primary: macro-F1 | ≥ 0.75 | epoch-9 acc 0.879; epoch-6 macro-F1 0.81 | ✅ |
| Per-class floor | no class F1 < 0.65 | lowest = 0.71 (discussion, help @ epoch 6) | ✅ |
| Errors on predicted boundary | rec/discussion dominant; news clean | confirmed (news 0 errors; all errors on rec/disc/help) | ✅ |
| Beat baselines | beat majority + a real baseline | beats 27% majority easily; **loses to the 70B LLM** | ⚠️ partial |

**Verdict:** the fine-tuned model **clears the bar I set for an assistive tool**, with strong macro performance,
no collapsed class, and errors concentrated exactly where the task is genuinely ambiguous. It does **not**
beat the zero-shot 70B baseline on accuracy, which is the expected outcome in a small-data regime and is
discussed honestly below. The fine-tuned model's real value proposition is **cost, latency, offline/at-scale
operation, and privacy**, not topping a frontier LLM on 33 examples.

---

## 6. Spec Reflection

**One way the spec helped:** the requirement to *define labels and stress-test them before annotating*
forced the pre-annotation exercise in [edge_cases.md](edge_cases.md), where 4 of 8 synthetic boundary posts
broke my original rules. That caught a genuinely wrong tie-breaker ("label by the last clear request") and
let me fix the definitions *before* labeling 220 posts. Without the spec's ordering I'd have discovered the
ambiguity midway through annotation and labeled inconsistently.

**One way I diverged:** the spec frames data collection as *manual copy-paste* and warns against turning it
into a coding project. I diverged by **scripting collection from the PullPush archive**, because Reddit's
JSON API and WebFetch were both blocked from my environment and manual copy-paste of 220 posts wasn't
feasible there. I kept the spec's *intent* of staying close to the data by **reading and hand-correcting
every single post's label** rather than trusting the query bucket, which is where the real annotation
judgment lives.

---

## 7. AI Usage

**Instance 1: Label stress-testing (before annotation).** I directed Claude to generate 8 posts sitting on
the rec/discussion, rec/help, and news/discussion boundaries given my draft definitions. It produced posts I
*couldn't* classify cleanly (4 of 8). I used that to rewrite my definitions (rules R1 to R4 in
[edge_cases.md](edge_cases.md)), notably replacing a tie-breaker that I confirmed was wrong. I kept the
revised rules; I overrode the implication that my original definitions were usable as-is.

**Instance 2: Annotation pre-labeling (disclosed).** Collection used a targeted search query per intended
label as a **pre-label**, which I then reviewed and corrected post-by-post. This is LLM-assisted
annotation and is disclosed here: I overrode the pre-label frequently. For example, reassigning "find this
half-remembered anime" posts from `recommendation_request` to `help_question`, and pulling opinion posts out
of the news/help query buckets into `discussion_analysis`. The `notes` column in `data.csv` records the
non-obvious reassignments.

**Instance 3: Failure-pattern analysis (§4.6).** I gave the LLM my six misclassifications and asked for
common themes. It proposed six patterns; I verified each against the confusion matrix and **discarded one**
(a claimed news/discussion confusion that the data shows never happens). Only verified patterns went into
the report.

**Instance 4: Leakage audit.** When the baseline scored a suspicious 1.000, AI assistance flagged that the
prompt's few-shot examples were paraphrased dataset rows; I verified the overlap against `data.csv`, then
replaced them with synthetic examples confirmed absent from every split. Re-running the baseline with the
corrected prompt **still scored 1.000**, which confirms the perfect score was driven by the task being easy
for a 70B model, not by test leakage.

---

## 8. Files

| File | Purpose |
|---|---|
| `data.csv` | 220 labeled posts (`text`, `label`, `notes`), the dataset the notebook loads. |
| `data_sources.csv` | Provenance: subreddit + Reddit submission ID for every row. |
| `planning.md` | Design notes: community, label definitions, edge-case rules, metrics reasoning, AI plan. |
| `edge_cases.md` | Pre-annotation stress-test + data-collection/labeling log + hard cases. |
| `Copy_of_ai201_project3_takemeter_starter_clean.ipynb` | Training + evaluation notebook. |
| `evaluation_results_epoch{3,6,9}.json` | Metrics at each epoch setting. |
| `confusion_matrix_epoch{3,6,9}.png` | Confusion matrices per epoch. |
| `README.md` | This report. |

## 9. Reproduce

1. Open the notebook in Colab; set the Groq API key for the baseline.
2. Run the dataset cell (uploads `data.csv`; `LABEL_MAP` is already set to the four labels).
3. Train the fine-tuned model (epoch 9 is the best setting here; epoch 6 is the run analyzed in §4.3 to §4.5).
4. Run the **leakage-safe** baseline prompt cell (synthetic few-shot examples), then the comparison cells.

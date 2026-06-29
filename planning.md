# Project 3 — Text Classification Planning

**Community:** r/anime
**Author:** safwankamal
**Date:** 2026-06-28

---

## 1. Community Selection

### What community and why

I chose **r/anime**, the largest general-purpose anime subreddit (~3M+ subscribers). It is a high-volume community with a steady stream of new posts every day, which makes data collection practical, and it has a culturally distinct vocabulary (titles, character names, seasonal release jargon, "sauce," "anime-only vs. manga reader," etc.) that makes the classification task non-trivial and interesting.

### Why it's a good fit for classification

A good classification target needs discourse that is **varied but structured** — distinct enough that categories are real, but overlapping enough that the boundaries are genuinely hard. r/anime fits because:

- **The post types are functionally different.** A person asking "what should I watch next" is doing something measurably different from a person posting a 600-word essay arguing that a show's pacing collapsed in its final act. Different intent, different structure, different vocabulary.
- **There is real ambiguity at the edges.** A "discussion" post and a "recommendation request" post can use nearly identical opening language ("Just finished X and loved it..."). This forces the model — and me as the annotator — to look at *intent and the actual ask*, not just surface keywords.
- **The discourse spans registers.** Short low-effort questions, long analytical essays, news links, hype reactions. That range is exactly what stresses a classifier and prevents the task from being solved by trivial keyword lookup.

---

## 2. Labels

I am using **4 labels**. Each post gets exactly one label (single-label, multi-class).

### Label 1 — `recommendation_request`
> A post whose primary purpose is to ask other users to suggest anime for the original poster to watch, typically based on stated tastes, a show they just finished, or a mood/genre they are looking for.

**Examples:**
1. "Just finished Vinland Saga and I'm obsessed with the revenge-then-redemption arc. What else has that kind of slow character growth?"
2. "Looking for a short (under 13 episodes) feel-good romance I can finish this weekend. Already seen Toradora and Horimiya."

### Label 2 — `discussion_analysis`
> A post whose primary purpose is to share the author's own opinion, interpretation, critique, or analysis of an anime (or the medium broadly) and invite others to respond to that take, rather than to ask for something.

**Examples:**
1. "I think Attack on Titan's final season gets unfairly criticized — the pacing was deliberate and mirrored the manga's themes of cyclical violence. Here's why..."
2. "Hot take: the 'power of friendship' trope works in shounen precisely because it's predictable. Predictability is a feature, not a bug."

### Label 3 — `news_announcement`
> A post whose primary purpose is to share factual, external, time-sensitive information about the anime industry — release dates, new season confirmations, trailers, staff/studio announcements, or licensing news — usually centered on a link or a quoted source.

**Examples:**
1. "Frieren Season 2 confirmed for January 2026, new key visual released."
2. "Crunchyroll announces it has licensed the upcoming Dandadan film for theatrical release in North America."

### Label 4 — `help_question`
> A post whose primary purpose is to request factual, answerable assistance about logistics or identification — where to watch something, the correct watch order, identifying a source (image/clip/song), or resolving a technical/access problem — as opposed to opinion-based suggestions.

**Examples:**
1. "What's the correct watch order for the Monogatari series? The chronological vs. release order thing is confusing me."
2. "Sauce on this clip? Girl with white hair fighting on a rooftop, looks like a 2020s show."

---

## 3. Hard Edge Cases

The genuinely ambiguous boundary is **`recommendation_request` vs. `discussion_analysis`**.

Both frequently open the same way: "Just finished [show] and loved it." The divergence is in the *ask*:
- If the post ends with "what should I watch next?" → `recommendation_request`.
- If the post ends with "does anyone else feel the ending was rushed?" → `discussion_analysis`.

The trap is the **hybrid post**: a long, opinionated review of a show that *also* slips in "...and now I need something similar." It carries the weight of an analysis post but contains a recommendation ask.

A second hard boundary is **`help_question` vs. `recommendation_request`**: "what should I watch" (opinion-based, → recommendation) vs. "where can I legally watch X" / "what order do I watch X in" (factual, → help_question). Both are questions; only one is asking for subjective suggestions.

### How I'll handle edge cases during annotation

These rules were **tightened by the pre-annotation stress-test** (see [edge_cases.md](edge_cases.md) Part A — 4 of 8 boundary posts failed my original rules). The operative test for every post is two steps:

1. **Share vs. request:** Is the author *sharing* something — a take (→ `discussion_analysis`) or a fact (→ `news_announcement`) — or *requesting* something — titles (→ `recommendation_request`) or an answer/logistics (→ `help_question`)?
2. **For requests, taste vs. fact:** if the answer is a matter of opinion → `recommendation_request`; if the answer is knowable/factual (a link, a watch order, a source ID, a plot explanation) → `help_question`.

Specific tie-breakers from the stress-test:
- **Hybrid analysis-with-a-rec-tail (R1):** if deleting the rec sentence still leaves a complete analysis post → `discussion_analysis`; if deleting the analysis still leaves a complete rec request → `recommendation_request`; only if both halves are independently substantial, fall back to the *last clear request*.
- **"Where do I start with [franchise]" (R2):** entry-point/order within one franchise → `help_question`; taste-based picking across unrelated titles → `recommendation_request`.
- **News must be shared, not requested, and be the CTA (R3):** real news whose CTA is "thoughts?" → `discussion_analysis`; *asking whether* news exists → `help_question`.
- **Factual explanation requests (R4):** "explain what happened in X" → `help_question`; advancing your own reading and inviting debate → `discussion_analysis`.

I'll keep extending **[edge_cases.md](edge_cases.md)** with every real post I think about for more than ~15 seconds, recording the candidate labels and my reasoning, to keep labeling consistent across all 200.

---

## 4. Data Collection Plan

### Where
- **Source:** r/anime via the Reddit JSON endpoints (e.g. `/new`, `/hot`, `/top?t=month`) and subreddit search for specific terms. Using a mix of `new` and `top` avoids over-sampling only viral posts.
- I'll capture **title + body text** (and the link, if any, for news posts). Comments are out of scope — classification is on the post itself.

### How many
- **Target: ~200 labeled examples total**, aiming for a roughly balanced **~50 per label**.
- I expect the natural distribution on r/anime to be skewed (recommendation and discussion posts are far more common than news on the main sub), so I will **deliberately oversample the rarer labels** by targeted searching rather than relying on a single chronological scrape.

### Handling underrepresented labels after 200
If a label is underrepresented after the initial pass, I will, in order of preference:
1. **Targeted search** for that label's vocabulary (e.g. for `news_announcement`: search "confirmed", "announced", "release date", "trailer", "Season 2"; for `help_question`: "watch order", "where to watch", "sauce", "source").
2. **Pull from related/overflow sources** if r/anime alone is too thin for a label — e.g. r/Animesuggest is dense with `recommendation_request` and r/Anime's daily megathreads, while news may be supplemented from r/anime's flaired news posts. (I'll note any cross-sub sourcing in my writeup.)
3. **Set and document a floor.** If a label genuinely can't reach ~30 examples even after targeted collection, I'll treat that as a finding about the community (the category is rare in practice) and either (a) merge it into the closest label with a documented rationale, or (b) report per-class metrics with an explicit caveat about its small support — rather than silently letting it stay imbalanced and reporting only aggregate accuracy.

---

## 5. Evaluation Metrics

**Accuracy alone is insufficient** because my classes are likely imbalanced in the wild (news is rare), and accuracy would let a model look good by simply ignoring the minority class. I need to know per-class performance and where confusions happen.

| Metric | Why it's the right one here |
|---|---|
| **Per-class precision, recall, and F1** | This is the core. I care specifically about whether the model can find the *rare* and *hard* classes, not just the easy majority. Recall on `news_announcement` and precision on `recommendation_request` (where false positives are most likely from analysis posts) matter individually. |
| **Macro-averaged F1** | Treats all four labels equally regardless of support, so a strong score *cannot* be bought by acing the majority class while failing the minority. This is my **primary headline metric** given the expected imbalance. |
| **Confusion matrix** | The task's whole difficulty lives in two specific boundaries (rec↔discussion, rec↔help). The confusion matrix tells me *which* pairs the model conflates, directly validating whether the edge-case problem I identified in §3 is the real failure mode. |
| **Weighted F1 / accuracy** | Reported as a secondary sanity number reflecting real-world distribution, but explicitly not the metric I optimize for. |

I will hold out a **stratified test split** (so every label appears in the test set) and report all of the above on it.

---

## 6. Definition of Success

### What would make this genuinely useful
The realistic deployment use case is an **auto-flair / auto-routing tool** for r/anime — it tags incoming posts so moderators or filters can route them (e.g. push recommendation requests toward the megathread, surface news). For that to *help* rather than annoy, it has to be right clearly more often than a lazy keyword bot and it has to not mangle the rare classes.

### Concrete, objective success criteria
- **Primary bar:** **Macro-F1 ≥ 0.75** on the held-out test set.
- **Per-class floor:** **no single label below 0.65 F1** — this prevents "good on average, useless on news."
- **Confusion constraint:** the rec↔discussion confusion (my predicted hardest boundary) should account for the *majority* of remaining errors, confirming the model fails where the task is genuinely hard rather than failing randomly. If errors are scattered evenly, that signals the model hasn't learned the task.
- **Baseline beat:** must clearly outperform a majority-class baseline and a simple keyword/TF-IDF + logistic-regression baseline; "useful" means it earned its complexity.

### "Good enough" for deployment
A **macro-F1 in the ~0.75–0.80 range with no class under 0.65** is good enough to ship as an *assistive* tool (suggested flair a human can override), but not for fully autonomous moderation. Fully autonomous action would need ~0.90+ and a low false-positive rate on the action-triggering class.

### Self-review of the criteria
These are objectively checkable: each is a specific number on a specific metric on a specific held-out split. At the end of the project I can state "macro-F1 was X, lowest class F1 was Y on label Z, the dominant confusion was A↔B" and read off pass/fail directly. No criterion relies on a subjective "seems good." ✅

---

## 7. AI Tool Plan

This project has no code to generate, so AI tooling is used at three specific leverage points in the *data and analysis* workflow.

### 7.1 Label stress-testing — ✅ DONE (2026-06-28)
- **What:** Gave Claude my four label definitions (§2) and edge-case description (§3) and generated **8 boundary posts** across rec↔discussion, rec↔help, news↔discussion, and discussion↔help.
- **Result:** **4 of 8 could not be classified cleanly** under the original rules. This drove four definition revisions (R1–R4), now applied to §2/§3 above. Full transcript, my classification attempts, and the revisions are in [edge_cases.md](edge_cases.md) Part A.
- **Key finding:** my original "tie-break on the last clear request" rule actually mislabeled true hybrid posts (a long analysis ending in a one-line rec ask). Replaced with the R1 dominance test. Catching this *before* annotating 200 examples is exactly the point of the exercise.

### 7.2 Annotation assistance (pre-labeling)
- **Decision: yes, with human review of 100%.** I'll use an LLM to **pre-label batches**, then review and correct every label myself. Pre-labeling speeds throughput and surfaces my own inconsistencies (where I disagree with the model is often where my definition is fuzzy); it must never be the final label.
- **Tool:** Claude (Opus/Sonnet) via a fixed prompt that includes the §2 definitions.
- **Tracking for disclosure:** every example row carries a `prelabeled_by` column (`llm` / `none`), an `llm_suggested_label` column, and a `final_label` column (my decision). The delta between `llm_suggested_label` and `final_label` gives an honest "how much did I override the model" number for the AI usage section. No example ships with only a machine label.

### 7.3 Failure analysis
- **What:** After evaluation, export the list of **misclassified test examples** (text, true label, predicted label) and give them to an LLM, asking it to cluster the errors and propose patterns ("model treats long opinionated rec requests as discussion," "short news posts without a link get read as help questions," etc.).
- **What I'll look for:** whether errors concentrate on the boundaries I predicted in §3, any systematic keyword traps, and length/format biases.
- **Verification (required):** I will **not take the AI's patterns at face value.** For each proposed pattern I'll pull the actual misclassified examples it's based on, confirm the pattern holds in the data, and check it against the confusion matrix from §5. Only verified patterns go into the writeup; AI-proposed-but-unconfirmed patterns are discarded or flagged as hypotheses.

### AI usage disclosure (running)
All three uses above will be summarized in the final report's AI-usage section, including the override rate from §7.2 and which failure-analysis patterns were AI-proposed vs. independently verified.

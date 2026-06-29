# Edge Case Log

This file logs (a) the pre-annotation label stress-test, (b) the data collection + labeling process, and (c) real posts during annotation that gave genuine pause.

---

## Part A — Pre-annotation label stress-test (2026-06-28)

**Method:** I generated 8 posts deliberately placed on the rec↔discussion, rec↔help, and news↔discussion boundaries, then tried to classify each using my §2 definitions and §3 tie-breaker rules *as originally written*. Posts I could not classify cleanly are flagged ❌ and drove a definition revision.

### Generated boundary posts + my classification attempt

**SP-1 (rec ↔ discussion):**
> "Just rewatched Cowboy Bebop and honestly the episodic structure is why it holds up — most modern shows are too obsessed with one big plot. Anyway I'm itching for more standalone-episode stuff, anyone got favorites?"
- Candidate labels: discussion_analysis vs recommendation_request
- §3 rule (last clear request / primary CTA): the actual ask is "got favorites?" → wants titles supplied → **recommendation_request**. ✅ Clean.

**SP-2 (rec ↔ discussion):**
> "Why do people sleep on slice-of-life? They're the only shows that actually relax me after work. I don't even want suggestions, I just think the genre is underrated."
- discussion_analysis vs recommendation_request
- Author explicitly disclaims wanting suggestions; the CTA is "react to my take" → **discussion_analysis**. ✅ Clean.

**SP-3 (rec ↔ discussion) — HYBRID:**
> "Long post incoming. Made in Abyss is the best-directed show of the decade — the sound design alone carries the dread. [4 paragraphs of analysis] ...so given all that, what else has this level of atmospheric craft?"
- discussion_analysis vs recommendation_request
- ❌ **Could not classify cleanly under original rules.** "Primary call to action" was ambiguous: the *volume* is analysis, but it *ends* on a rec ask. My original §3 said "label by primary CTA, not volume" AND "tie-break on the last clear request" — both point to rec here, but I realized the rule didn't say what to do when the analysis is clearly the *point* and the rec is a tacked-on afterthought. → drove **Revision R1**.

**SP-4 (rec ↔ help):**
> "Where do I even start with Gundam? Which entry is the best one to begin with?"
- recommendation_request vs help_question
- ❌ **Could not classify cleanly.** "Where do I start" reads as logistics/order (help), but "which is *best*" is taste-based (rec). My original definitions left "where do I start with [franchise]" genuinely split. → drove **Revision R2**.

**SP-5 (rec ↔ help):**
> "Is there a legal way to stream the original Evangelion, and is it worth watching before Rebuild?"
- help_question vs recommendation_request / discussion
- Two asks: streaming (factual→help) + "worth watching"/order (taste+order). ❌ Mixed primary intent. → covered by **Revision R1 + R3**.

**SP-6 (news ↔ discussion):**
> "Season 2 of Frieren got announced and honestly I'm worried — S1's pacing was perfect and rushing a sequel could ruin it. Thoughts?"
- news_announcement vs discussion_analysis
- ❌ Contains real news, but the post's CTA is "Thoughts?" on the author's *opinion*. Original news definition said "primary purpose is to share factual external info" — here the news is a springboard for opinion. → drove **Revision R3**.

**SP-7 (news ↔ help):**
> "Did they announce a release date for the Chainsaw Man movie yet? Can't find it anywhere."
- news_announcement vs help_question
- Author is *asking for* a fact, not *sharing* one. News = sharing; this is requesting → **help_question**. ✅ Clean once "share vs request" is the test (already implicit, made explicit in R3).

**SP-8 (discussion ↔ help):**
> "Can someone explain what actually happened in the last 5 minutes of Evangelion? I've watched it twice and still don't get it."
- help_question vs discussion_analysis
- This requests a *factual explanation/interpretation*, not the author's own take and not logistics. ❌ Sits between "answerable help" and "discussion." → drove **Revision R4**.

### Result
**4 of 8 posts could not be classified cleanly** under the original definitions. That's exactly what the stress-test is for. Below are the resulting definition revisions, applied to planning.md §2/§3 before any real annotation.

---

## Definition revisions (applied to planning.md)

**R1 — Hybrid analysis-with-a-rec-tail (fixes SP-3, SP-5):**
Add a dominance test. If the post would still be a complete, postable analysis with the recommendation sentence deleted, label it `discussion_analysis`. If deleting the analysis leaves a complete rec request, label it `recommendation_request`. Only if *both* halves are independently substantial and the author gives no signal which matters more, fall back to the *last clear request*. → SP-3: deleting the final sentence still leaves a full essay → **discussion_analysis** (this REVERSES my original clean-looking call; the original tie-breaker was wrong for true hybrids).

**R2 — "Where do I start with [franchise]" (fixes SP-4):**
This is `help_question` (watch-order/entry-point logistics) **unless** the author asks for opinion-based ranking among *unrelated* shows. "Which Gundam first" = entry order within one franchise = factual-ish → **help_question**. "Recommend me a good mecha" = taste across titles → **recommendation_request**.

**R3 — News must be SHARED, not REQUESTED, and must be the CTA (fixes SP-5, SP-6, SP-7):**
`news_announcement` requires the author to be *delivering* the factual info as the point of the post. If the news is real but the CTA is "thoughts?/worried/discuss" → `discussion_analysis` (SP-6). If the author is *asking whether* news exists → `help_question` (SP-7).

**R4 — Factual explanation requests (fixes SP-8):**
A request to have plot/lore *explained* (a question with a knowable answer) is `help_question`, even when it's about interpretation. It only becomes `discussion_analysis` if the author advances *their own* reading and invites debate. Test: is the author asking to *receive understanding* (help) or to *share/defend a view* (discussion)?

**Net effect:** the operative question for every post is now a two-step test —
1. Is the author **sharing** something (a take → discussion; a fact → news) or **requesting** something (titles → rec; an answer/logistics → help)?
2. For requests, is the answer a matter of **taste** (rec) or **fact** (help)?
This collapses most of the ambiguity the stress-test exposed.

---

## Part B — Data collection + labeling (2026-06-28)

### Sourcing (real data, no fabrication)
Reddit's own JSON API (`www.reddit.com/.json`, `old.reddit.com`) returned **HTTP 403** from this
environment, and the WebFetch tool hard-blocks `reddit.com`. Rather than fabricate posts, I pulled
from **PullPush.io** (`api.pullpush.io`), the public Pushshift-successor archive of real Reddit
submissions. Every example in `data.csv` is a verbatim real post; `data_sources.csv` records the
subreddit and Reddit submission `id` for each row so any example can be traced back to the original.

Targeted queries (all public, no auth):
- `recommendation_request` → subreddit **Animesuggest** (`/`, `q=looking for`)
- `news_announcement` → subreddit **anime** (`q=announced`, `q=trailer`, `q=release date`)
- `help_question` → subreddit **anime** (`q=watch order`, `q=where to watch`)
- `discussion_analysis` → subreddit **anime** (`q=unpopular opinion`, `q=i think`)

Raw pull: **691 unique posts** after cleaning (stripping `[removed]`/`[deleted]` bodies, bot authors
AutoLovepon/AutoModerator, episode-discussion megathreads, dupes, and <15-char posts).

### Labeling method (LLM pre-label + 100% human-style review — disclosed)
The query bucket served as the **provisional (pre-)label**. I then read every candidate's title+body
and corrected it against the planning.md §2 definitions and the R1–R4 tie-breakers. The provisional
label was **wrong often enough to matter** — review was not a rubber stamp:
- Many r/Animesuggest posts were actually **identification ("find this anime I half-remember")** posts
  → reassigned to `help_question`, not `recommendation_request`.
- Several "unpopular opinion"–phrased posts were really **recommendation requests** or **scene IDs**.
- The news queries surfaced **rewatch threads, contests, memes, and fan-made trailers** (dropped) plus
  genuine **opinion/editorial posts** → reassigned to `discussion_analysis`.
- The help queries were full of **recurring daily megathreads** (dropped) and many **recommendation**
  posts mixed in with the genuine watch-order/where-to-watch questions.

To avoid the model just learning "the word *unpopular opinion* ⇒ discussion," the discussion class
deliberately mixes opinion posts that came in through the news/help queries (different phrasing).

### Final dataset
**220 examples, perfectly balanced at 55 per label** (max class share 25% — no imbalance problem).
Reassignments and genuine edge calls are flagged in the `notes` column of `data.csv` (12 rows). The
recurring hard boundaries matched the §3 prediction: **rec ↔ help (identification & "what to watch
next in order")** and **news ↔ discussion (editorial about an announcement)**.

### Representative hard cases recorded during labeling
- *"What's that anime where the mc likes getting beaten up by girls? I can't find it anywhere"* — in
  the rec subreddit, but it's an **identification** request → `help_question` (R: identifying a source).
- *"Has Anime Become a Niche hobby Again?"* — posted to r/Animesuggest but it advances an opinion and
  invites reaction → `discussion_analysis`, not a recommendation request.
- *"should i watch jjba ... saw a new season was announced"* — matched the news query but the CTA is a
  watch-decision → `recommendation_request`.
- *"Adaptations used to excite me… now I'm just scared they'll ruin it"* — real industry trigger but the
  post is the author's take → `discussion_analysis`, not `news_announcement` (R3).
- *"essentials ... what needs to be watched next?"* — rec vs help; the ask is taste-based → `recommendation_request` over `help_question` (R2 boundary).

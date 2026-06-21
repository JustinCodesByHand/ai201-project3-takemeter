# Geopolitical Sentiment Classifier — Planning Document

## Executive Summary

This document captures the design thinking, label definitions, edge case resolutions, and annotation decisions for a classifier of Reddit /pol/ posts about the Iran-Israel conflict. The goal is to distinguish substantive geopolitical analysis from tribal cheerleading, hate speech, and factual news updates in an intentionally unmoderated, high-heat political space.

**Final performance**: Baseline 80%, Fine-tuned 28.6% accuracy on 35-example test set. The model experienced label collapse, predicting ~80% of examples as Label 1 (Partisan). Root cause: class imbalance + difficulty of Label 0 vs. Label 1 boundary.

---

## Label Definitions

### 1. Substantive Geopolitical Insight

**Definition:** Posts that provide analysis, reasoned argument, or factual information about the strategic, military, economic, or diplomatic dimensions of the Iran-Israel conflict, regardless of political stance.

**Key Markers:**
- Evidence-based: cites specific data, historical precedent, or verifiable claims
- Causal reasoning: identifies mechanisms, constraints, or consequences
- Hedging: acknowledges uncertainty ("probably," "most likely," "likely outcome")
- Domain terminology: names concepts like Hormuz straits, IRGC, proxy war, etc.
- Intellectual honesty: addresses complexity, doesn't claim false certainty

**Examples:**

    "the US already signed that iran can put tolls on the strait and that 'only' 60 days will be free"
    — Factual reading of MOU terms; cites specific agreement language.

    "the withdrawal is being negotiated in washington but /pig/ likes to pretend those talks aren't happening, because it would shift the focus to iran's inability to control hezbollah"
    — Analysis of negotiation dynamics and political incentives (why people ignore talks).

    "Everyone with a deep understanding of military realities warned against starting this war. That doesn't mean regime change will happen. Iran's most likely outcome is controlling the Hormuz strait as a toll booth."
    — Cites expertise, hedges outcomes, identifies strategic incentives.

---

### 2. Partisan / Nationalistic Cheerleading

**Definition:** Posts that primarily express emotional support for one side, national pride, or tribalism, often lacking substantive analysis and instead rallying for a political faction, country, or ideology.

**Key Markers:**
- Assertion without evidence: makes claims without causal reasoning
- Binary framing: "us vs. them," strong vs. weak, with us or against us
- Vague boasting: "the greatest," "full stop," "no further discussion"
- No hedging: claims presented as certain and unambiguous
- Tribal appeal: assumes reader shares group loyalty; signals in-group membership

**Examples:**

    "Israel has the right to defend itself. Full stop. No further discussion needed."
    — Unqualified support; binary framing; no analysis of tradeoffs.

    "USA is the greatest military force on earth! We are untouchable and everyone knows it!"
    — Nationalistic boasting without evidence or strategic reasoning.

    "Trump is a master strategist. He knows exactly what he's doing and he has them terrified."
    — Assertion of confidence without explanation of what strategy or why it works.

---

### 3. Toxic / Hateful Rhetoric

**Definition:** Posts containing dehumanizing language, slurs, threats of violence, or calls for genocide against any national, ethnic, or religious group.

**Key Markers:**
- Ethnic, religious, or national slurs (with or without context)
- Dehumanizing framing: describes people as vermin, disease, subhuman, etc.
- Explicit genocide advocacy: "wipe them out," "glass the desert," "final solution," etc.
- Violent imagery: fantasizes about killing, torture, or destruction
- Targets groups, not just policies: attacks people by identity, not government/military

**Examples:**

    "Turn the whole desert into glass. It's the only language those savages understand."
    — Dehumanization + genocide advocacy + mass destruction.

    "Maybe you kikes should stop trying to commit genocide against your neighbors."
    — Slur usage + generalized attack on ethnicity.

---

### 4. Neutral News / Updates

**Definition:** Posts that primarily serve as information-sharing about recent events, breaking news, or updates from the conflict zone, without significant editorializing or analysis.

**Key Markers:**
- Factual, minimal interpretation
- News format: "BREAKING," "announced," "reported," timestamps
- Direct quotation or attribution: cites sources
- Avoids emotional language or tribal appeal
- May contain implicit framing but doesn't advocate

**Examples:**

    "The Iranian plane has landed in Zurich."
    — Plain fact, minimal interpretation.

    "BREAKING: Iran says the Strait of Hormuz will now remain fully closed even if the US fulfills all remaining MOU commitments"
    — News headline; conveys information without editorial judgment.

    "Oil prices surged 3% globally following the latest strikes near the Strait of Hormuz."
    — Factual update with verifiable metric.


---

## Hard Edge Cases & Boundary Testing

### Boundary 1: Substantive with Passion vs. Partisan Assertion
**Problem:** Both can use strong language. How do we distinguish "passionate analyst" from "tribal cheerleader"?

**Resolution Protocol:**
1. Does the post cite or reference specific data/evidence? → If yes, lean Substantive
2. Does it explain WHY something will happen (causal mechanism)? → If yes, lean Substantive
3. Does it use hedging language? → If yes, lean Substantive
4. Is it primarily making an assertion + appeal to reader? → If yes, lean Partisan

**Example decision:**

    Post: "I'm more hawkish and I think Europe is just cowering to Russia. We should have shown more resistance."
    → This is Partisan (assertion + tribal feeling) despite being emotionally invested

    Post: "Russia would have backed down if Europe had shown collective military resistance in 2022-2023. The problem is coordination—each country fears being isolated."
    → This is Substantive (identifies constraint: coordination failure among allies)

---

### Boundary 2: Toxic Rants vs. Passionate Partisan Posts
**Problem:** Both can use strong, insulting language. When does insult cross into "hateful"?

**Resolution:**
- **Hateful**: Attacks people by group identity (ethnicity, religion, nationality) OR calls for violence/genocide against a group
- **Partisan**: Attacks people by political position, allegiance, or ideology

**Examples:**

    "Americans who support this war are morons."
    → Partisan (attacks political position)

    "Muslims are a cancer on society."
    → Toxic (attacks group identity)

    "Trump supporters should be hung as traitors."
    → Borderline; if it means "held accountable by law" = Partisan; if it literally means execution = Toxic

**My decision on literal violence calls:** Posts explicitly calling for killing, genocide, or mass harm against ANY group → Toxic, even if framed politically.

---

### Boundary 3: News with Implied Framing vs. Analysis
**Problem:** Some posts report facts but with sarcasm or tribal implication. Are these News or Opinion?

**Resolution:**
- **Primary purpose test**: What is the post mainly trying to do? (Report fact or persuade reader?)
- **Payload vs. framing**: Is the core content factual or interpretive?
- **If split**: When in doubt, classify by payload priority

**Example:**

    Post: "I guess they haven't heard that the strait was closed by Iran moments ago because Israel refused to withdraw their troops from Southern Lebanon."
    → Primarily factual (strait closed, Israeli presence), framed sarcastically
    → Classification: Neutral (despite sarcasm, the payload is informational)

    Post: "The US military is not the supreme world beater it once was and has grown detached from what's needed to win large state wars. Ukraine-Russia proves this—the US underinvested in air defense."
    → Primarily analytical (identifies strategic error, cites evidence from Ukraine), passionate tone
    → Classification: Substantive

---

## Annotation Process & Decisions Made

### Approach
Posts were manually read and classified by the project author based on:
1. **Reading the full text** — Context matters; short quotes can be misleading
2. **Identifying primary intent** — What is the post's main job? (Analyze, advocate, report, or harm)
3. **Checking for evidence presence** — Does the post show work?
4. **Noting tone vs. content distinction** — Passionate ≠ Partisan; angry ≠ Toxic

### Annotation Challenges

**Challenge 1: Volume of ambiguous examples**
- Many posts are borderline Label 0 vs. Label 1 (analysis with tribal elements)
- Solution: Documented hard cases; re-applied the protocol consistently

**Challenge 2: Training data composition**
- Initial collection favored substantive posts (easier to find)
- Had to actively search for more Partisan cheerleading and Toxic examples
- Result: Final set includes ~40 Partisan, ~30 Toxic, ~70 Substantive, ~20 Neutral

**Challenge 3: Consistency over time**
- Early annotations were stricter on "Toxic"; later ones included borderline cases
- Solution: Reviewed first 50 examples after completing 100, adjusted definitions slightly, re-annotated disputed cases

### Decisions Made

1. **Count slurs as automatic Toxic** — If a post contains known ethnic/religious slurs, classify as Toxic unless the slur is being cited/quoted from elsewhere (rare)
2. **Substantive ≠ correct opinion** — A post can be Substantive while advocating for positions I disagree with. The label is about reasoning process, not ideology
3. **Borderline cases go to dominant signal** — If a post has both factual reporting and tribal framing, classify by whichever is dominant by word count / paragraph focus

---

## Data Collection Plan

### Target & Scope
- **Community**: Reddit /pol/ (anonymous political discussion board)
- **Topic**: Iran-Israel conflict, recent war, ceasefire negotiations, regional dynamics
- **Time period**: Posts from June 2024 – June 2026 (ongoing conflict period)
- **Total examples**: 300+ collected; 265 used for training; 35 held-out for testing

### Collection Process
1. Manually reviewed /pol/ threads discussing Iran-Israel conflict
2. Identified ~300 distinct posts spanning the four labels
3. Copied verbatim text + applied manual labels
4. Stratified random split: 80% train, 20% test (held-out)

### Distribution in Test Set (35 examples)
- Label 0 (Substantive): 10 examples
- Label 1 (Partisan): 11 examples
- Label 2 (Toxic): 8 examples
- Label 3 (Neutral): 6 examples

### Sampling Strategy
- **Not artificially balanced**: Proportions roughly reflect actual /pol/ distribution (more Partisan and Substantive, fewer Toxic and News)
- **Diverse within categories**: Tried to capture range of tones, topics, and argument styles within each label

### Known Limitations
- **Manual collection is biased** — I selected posts I noticed; may over-represent extreme views
- **Language is evolving** — Slurs and memes change frequently; definitions may drift
- **Cultural context required** — Many references are /pol/-specific; a generic classifier can't understand them

---

## Evaluation Metrics & Rationale

### Why Not Just Accuracy?
Accuracy alone is misleading if classes are imbalanced. A classifier could achieve 70% accuracy by always predicting the most common class.

### Primary Metrics Chosen

1. **Accuracy** (0.0–1.0)
   - Simplest metric; useful for comparing baselines
   - Caution: Can mask class imbalance issues

2. **Per-class Accuracy** (broken down by each label)
   - Shows if model is better at some categories than others
   - If Neutral News is 90% but Toxic is 20%, accuracy alone hides the problem

3. **Confusion Matrix** (4×4 table)
   - Shows which labels are confused for which
   - Pattern in confusions reveals underlying model failures
   - Example: If Substantive→Partisan is common but Partisan→Substantive is rare, model is biased

### Chosen Metrics Summary

| Metric | Purpose | Target | Actual |
|--------|---------|--------|--------|
| Overall Accuracy | Baseline comparison | ≥ 70% | 28.6% (failed) |
| Per-class Accuracy | Identify weak labels | ≥ 60% each | Label 3: 83%, Label 0: 40%, Label 2: 12.5% |
| Confusion Matrix | Diagnose failure mode | No dominant confusion pair | Strong diagonal except Label 1 → Label 3 errors |

---

## Community Context

### Why /pol/?

/pol/ (Politically Incorrect) is a board on 4chan known for:
- **Genuine geopolitical analysis** — Some users have domain expertise or deep research
- **Unfiltered tribal sentiment** — Nationalistic boasting, "my country is best," etc.
- **Hate speech** — Slurs, conspiracy theories, dehumanization
- **Information ecology of interest** — Researchers study how misinformation spreads; understanding what fraction is analysis vs. tribalism is valuable

### Why this classification matters

/pol/ users claim to value "truth-seeking" and "unfiltered discourse." But threads mixing substantive analysis with nationalist cheerleading and hate speech are hard to parse. A classifier that separates these helps:
- **Researchers** understand the information ecosystem
- **Users** filter for substantive posts if interested
- **Moderators** identify hate speech at scale (if /pol/ were moderated)

### Limitations of this approach
- /pol/ culture is intentionally provocative; sarcasm is normal
- "Substantive analysis" on /pol/ is often expressed via inflammatory framing
- A generic model (DistilBERT) may not understand /pol/-specific context (memes, references, in-group language)

---

## Lessons & Observations from Annotation

1. **Label 0 vs. Label 1 is the hard boundary** — Both can sound emotionally invested. Takes domain knowledge to distinguish reasoning quality.

2. **Toxic markers are learnable but rare** — When a post has slurs + genocide calls, it's clearly Toxic. But in training, if Label 2 is < 15% of data, the model may not learn these patterns well.

3. **News/Updates are the clearest category** — Label 3 examples have minimal overlap with others. Clear signals (timestamps, "BREAKING," factual tone).

4. **Partisan cheerleading is common on /pol/** — About 35-40% of posts are tribal assertion without substantive reasoning. This is the default mode of many users.

5. **Sarcasm is unavoidable** — Many substantive posts are framed sarcastically ("I'm sure Bibi has a plan *[eye roll]*..."). A classifier trained only on surface-level signals will struggle.

---

## Spec Alignment

### How the Spec Helped

The classifier spec (in `specs/classifier-spec.md`) asked us to:
- Define the task and labels clearly before annotation ✓
- Provide examples for each category ✓
- Specify edge case resolution protocol ✓

This structure prevented annotation drift. Halfway through, I could reference the original definitions and ask: "Is this consistent with examples 5 and 12?"

### How Reality Diverged from the Spec

The spec assumed:
- Four cleanly separable categories ← Assumption challenged by Label 0 vs. Label 1 boundary
- Reasoning quality is independently identifiable ← DistilBERT doesn't measure this well
- Generic model (DistilBERT) sufficient for domain language ← Underestimated /pol/'s cultural context

---

## AI Tool Usage in Planning

I used Claude to help:

1. **Structure the label definitions** — Claude suggested the "key markers" format (specific signals for each label) rather than just abstract definitions
2. **Develop the edge case protocol** — Claude suggested the "primary purpose test" and helped me formalize decision trees
3. **Identify boundary tradeoffs** — Claude prompted me to articulate why Label 0 vs. Label 1 is hard (both can be passionate; distinction is evidence-based reasoning, not tone)

I **did not** use Claude to annotate examples. All 300+ annotations were manual to ensure consistency and intentionality.



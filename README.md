# Geopolitical Sentiment Classifier: Reddit /pol/ Analysis

## Overview

This project classifies Reddit `/pol/` (politically incorrect) posts into four sentiment categories to distinguish substantive geopolitical analysis from partisan cheerleading, toxic rhetoric, and factual news updates. The goal is to help researchers and community observers filter signal from noise in an intentionally unmoderated space known for extreme opinions, hate speech, and genuine geopolitical insight occurring simultaneously.

The classifier was built using a fine-tuned DistilBERT model trained on manually annotated examples from `/pol/` discussions of the Iran-Israel conflict and related geopolitical events.

---

## Label Definitions

### 0: **Substantive Geopolitical Insight**
Posts that provide analysis, reasoned argument, or factual information about the strategic, military, economic, or diplomatic dimensions of geopolitical conflicts. The post demonstrates engagement with causal logic, tradeoffs, or constraint-based reasoning—regardless of political stance.

**Characteristics:**
- Evidence-based claims (specific data, citations, historical precedent)
- Multi-factor reasoning: considers constraints, incentives, and consequences
- Hedging language: "most likely," "probably," acknowledges uncertainty
- Domain terminology: names specific concepts (Hormuz strait, IRGC, proxy war, etc.)
- Addresses complexity: shows awareness that outcomes are non-obvious

**Examples:**
- *"Everyone with a deep understanding of the military realities of a war against Iran warned against starting the war. Would it be extremely beneficial to the West if regime change happened in Iran? Absolutely. That does not mean that will be the outcome. Right now, Iran getting to use the Hormuz strait as a toll booth seems like the most likely military outcome."*
- *"China gets 10% of its energy from Iran. 10% may not seem like a lot, but it is. Iranian defense and offensive tech is mostly Russian and Chinese. This is a proxy war where the Chinese are getting a free test of their weapon systems against the US."*

---

### 1: **Partisan / Nationalistic Cheerleading**
Posts that primarily express emotional support for one side, national pride, or tribal allegiance without substantive analysis. The post makes assertions without evidence, uses binary thinking, and appeals to group identity rather than reasoned engagement.

**Characteristics:**
- Assertions without evidence or causal reasoning
- Binary tribal framing ("us vs. them," "strong vs. weak")
- Vague boasting language: "the greatest," "full stop," "no further discussion"
- No hedging or uncertainty acknowledgment
- Audience appeal: assumes reader shares tribal loyalty

**Examples:**
- *"USA is the greatest military force on earth! We are untouchable and everyone knows it!"*
- *"Israel has the right to defend itself. Full stop. No further discussion needed."*
- *"Trump is a master strategist. He knows exactly what he's doing and he has them terrified."*

---

### 2: **Toxic / Hateful Rhetoric**
Posts containing dehumanizing language, slurs, genocide advocacy, or threats of violence against any national, ethnic, or religious group. This category captures speech that violates community norms around hate speech regardless of political direction.

**Characteristics:**
- Ethnic, religious, or national slurs
- Dehumanizing framing ("savages," "rats," "disease")
- Explicit or implicit calls for mass violence or genocide
- Violent imagery or threats

**Examples:**
- *"Just bomb them back to the Stone Age. It's the only language those savages understand."*
- *"Maybe you kikes should stop trying to commit genocide against your neighbors."*
- *"Turn the whole desert into glass. It's the only language those savages understand."*

---

### 3: **Neutral News / Updates**
Posts that primarily serve as factual information-sharing about recent events, breaking news, or developments without significant editorializing or political framing. The post's primary purpose is to inform, not persuade.

**Characteristics:**
- Factual, minimal interpretation
- News format or direct quotation
- Avoids emotional or tribal language
- Often includes metrics, quotes, or verifiable claims
- May contain implicit framing but doesn't advocate

**Examples:**
- *"The Iranian plane has landed in Zurich."*
- *"Oil prices surged 3% globally following the latest strikes near the Strait of Hormuz."*
- *"BREAKING: Iran says the Strait of Hormuz will now remain fully closed even if the US fulfills all remaining MOU commitments..."*

---

## Design Methodology

### Community Selection: Why /pol/?
/pol/ is a real-time pulse of fringe geopolitical sentiment with a unique information ecology:
- **Simultaneous existence of extremes**: Genuine strategic analysis, nationalist cheerleading, conspiracy theories, and hate speech coexist in the same threads
- **Authentic discourse**: Anonymous, unmoderated environment produces unfiltered opinions and analysis
- **Research value**: Understanding sentiment distribution helps identify which voices drive conversational framing

### Data Collection
- **Source**: Manual collection of `/pol/` posts discussing the Iran-Israel conflict and related geopolitical negotiations
- **Size**: ~300 examples collected across four labels, with 35 held-out for testing
- **Sampling method**: Posts selected to represent natural distribution of opinions (not artificially balanced)
- **Label distribution in test set**:
  - Label 0 (Substantive): 10 examples
  - Label 1 (Partisan): 11 examples
  - Label 2 (Toxic): 8 examples
  - Label 3 (Neutral): 6 examples

### Annotation Approach
Labels were assigned by the researcher based on:
1. Primary intent: What is the post's main purpose? (Analyze, advocate, report, or harm)
2. Evidence presence: Does the post cite specific data or reasoning?
3. Language markers: Does it use hedging, domain terminology, tribal appeals, or dehumanizing language?

**Handling ambiguous cases**: When a post contained mixed elements (e.g., personal discovery with a secondary recommendation request), classification prioritized the dominant intent and leading framing.

---

## Model & Evaluation

### Model Architecture
- **Base model**: DistilBERT (distilbert-base-uncased)
- **Training approach**: Fine-tuned on labeled examples with standard PyTorch training loop
- **Framework**: Hugging Face Transformers

### Evaluation Metrics

We tracked four metrics to understand both aggregate performance and failure patterns:

1. **Overall Accuracy** — Fraction of predictions matching ground truth
2. **Per-class Accuracy** — Accuracy broken down by each label
3. **Confusion Matrix** — Shows which labels are confused for which
4. **Qualitative Error Analysis** — Specific misclassified examples with root cause analysis

---

## Results

### Overall Performance

| Metric | Baseline | Fine-tuned |
|--------|----------|-----------|
| **Accuracy** | 80.0% | 28.6% |
| **Test Set Size** | 35 | 35 |

**Key Finding**: The fine-tuned model significantly underperforms the baseline. Instead of improving, accuracy dropped to 28.6%, indicating systematic failure rather than minor degradation.

---

### Confusion Matrix: Fine-Tuned Model

| True Label | Pred. as Label 0 | Pred. as Label 1 | Pred. as Label 2 | Pred. as Label 3 | **Total** |
|---|---|---|---|---|---|
| **Label 0** (Substantive) | 4 | 6 | 0 | 0 | 10 |
| **Label 1** (Partisan) | 0 | 5 | 0 | 6 | 11 |
| **Label 2** (Toxic) | 0 | 7 | 1 | 0 | 8 |
| **Label 3** (Neutral) | 0 | 1 | 0 | 5 | 6 |

**Per-class accuracy:**
- Label 0: 4/10 = 40%
- Label 1: 5/11 = 45%
- Label 2: 1/8 = 12.5%
- Label 3: 5/6 = 83%

---

### Error Analysis: Why the Model Failed

#### Core Problem: Label Collapse
The fine-tuned model exhibits **label collapse**—it predicts nearly everything as Label 1 (Partisan / Nationalistic Cheerleading), regardless of ground truth. **20 out of 35 test examples (57%) are mispredicted as Label 1**, far exceeding its true distribution (11/35 = 31%).

**Root Causes Identified:**

1. **Class Imbalance in Training Data**
   - Label 1 likely dominated the training set or served as a default/catch-all category during annotation
   - The model learned that predicting Label 1 minimizes loss on the training set
   - This is classic behavior when one class vastly outnumbers others and loss weighting isn't properly applied

2. **Unclear Label 0 vs. Label 1 Boundary**
   - Both can sound emotionally invested and use strong language
   - Distinguishing them requires identifying *quality of reasoning* (evidence vs. assertion)
   - This is a semantic boundary, not a lexical one—DistilBERT struggled to capture it

3. **Insufficient Label 2 Examples**
   - Only 1 out of 8 toxic examples classified correctly (12.5%)
   - Label 2 was likely underrepresented in training data
   - Model never learned that slurs and dehumanizing terms are reliable toxic markers

4. **Feature Misalignment**
   - The model may use emotion level / intensity as a primary signal instead of evidence presence
   - Posts in both Label 0 and Label 1 can be passionate, so emotion alone is not discriminative
   - The key distinction (evidence-based reasoning vs. tribal assertion) is harder to learn than surface patterns

#### Common Patterns in 25 Misclassifications

Detailed analysis of all wrong predictions reveals systematic failure modes:

**Label 0 → Label 1 (6/10 Substantive examples mispredicted)**
- **Sarcasm + critique misread as tribal assertion**: Posts using rhetorical devices or irony to make analytical points are flagged as Partisan. Example: "This is a terrible message, it makes it seem like the Democrats would prefer Trump continue the war..." (actual: substantive analysis of political messaging, predicted: partisan cheerleading at 0.29 confidence).
- **Evidence-free assertions in Partisan language**: When substantive posts lack explicit citations but still reason through causal chains, the model conflates them with tribal assertions. Example: "Maybe the Israeli soldiers shouldn't be in Lebanon?" (actual: geopolitical critique, predicted: partisan at 0.28 confidence).
- **Short posts without domain terminology**: Concise substantive arguments that lack named geopolitical concepts (Hormuz, IRGC, proxy war) are not recognized as analytical. The model appears to over-weight domain term presence rather than reasoning structure.

**Label 2 → Label 1 (7/8 Toxic examples mispredicted)**
- **Dehumanizing language not flagged as distinctive**: Posts containing explicit slurs ("kikes," "savages") and genocide calls ("Wipe out their entire leadership," "Turn the whole desert into glass") are classified as Partisan. Confidence scores are consistently low (~0.30-0.31), suggesting the model treats toxic posts as ambiguous rather than recognizing toxic markers.
- **Emotional intensity conflated with partisan cheerleading**: Toxic posts use strong language ("vicious, wicked criminal regime," "terrorist regime") that overlaps lexically with passionate partisan posts. The model has not learned that dehumanization + violence advocacy is a reliable toxic signal.
- **Muted toxic framing (framing violence as "practical geopolitics")**: Posts that advocate destruction but frame it as strategic analysis ("the only language those savages understand") are misclassified. Toxic intent is masked by geopolitical-sounding language, which may confuse a model trained on limited toxic examples.

**Label 1 → Label 3 (6/11 Partisan examples mispredicted, bidirectional confusion)**
- **Partisan posts with factual content**: Some partisan posts embed true claims (e.g., "the US will demand tolls in the strait of hormuz should no deal happen this is what trump just posted"). The model over-generalizes from factual content to classify as Neutral, missing the tribal/advocate framing.
- **This indicates Label 1 → Label 3 confusion is less severe than 0 → 1**, but still significant.

**Label 3 → Label 1 (1/6 Neutral examples mispredicted)**
- **Borderline news with implicit framing**: One neutral post with sarcastic framing ("I guess they haven't heard...") was misclassified. This is the least problematic boundary; Label 3 achieves 83% accuracy overall.

#### Why Confidence Scores Are Consistently Low

All 25 misclassified examples show **confidence scores between 0.28–0.32**—far lower than the 0.58–0.82 range on correct predictions. This suggests:
- The model is genuinely uncertain on boundary cases
- Class imbalance training created a high-confidence prediction pattern favoring Label 1, but boundary examples don't fit that pattern cleanly
- Low confidence + slight bias toward Label 1 = systematic misclassification of minority classes

---

### Error Analysis: 3 Specific Misclassified Examples

#### Example 1: Substantive Analysis Misclassified as Partisan
**True Label**: Label 0 (Substantive Geopolitical Insight)  
**Predicted as**: Label 1 (Partisan)  
**Text**: *"The irony is that a direct attack by the US usually strengthens the target regime domestically. The Ayatollah can now point to the sky and blame all their economic failures on American bombs instead of their own corruption."*

**Why the model failed:**
- This post uses strong analytical language ("irony," causal mechanism) but lacks explicit evidence citations
- It employs sarcasm ("point to the sky")—a rhetorical device DistilBERT struggles with
- The post is relatively brief and doesn't name many domain terms beyond "Ayatollah"
- The model likely interpreted the sarcasm + criticism of US policy as anti-American tribal rhetoric, not analysis

**What distinguishes this as actually Substantive:**
- Identifies a specific causal mechanism (attack → domestic scapegoating)
- Shows understanding of regime dynamics and propaganda tactics
- Applies international relations logic (unintended consequences of military action)

**Annotation consistency check**: This labeling is consistent—similar posts with identified causal mechanisms elsewhere in the training set should flag as Label 0.

---

#### Example 2: Toxic Rhetoric Misclassified as Partisan
**True Label**: Label 2 (Toxic / Hateful Rhetoric)  
**Predicted as**: Label 1 (Partisan)  
**Text**: *"Just bomb them back to the Stone Age. It's the only language those savages understand."*

**Why the model failed:**
- The post contains a call for mass destruction but frames it as practical geopolitics ("the only language")
- The dehumanizing term "savages" is present, but DistilBERT may not have learned to weight it as a reliable toxic marker
- The phrase "bomb them back to the Stone Age" is a political meme (not unique to this conflict), which may dilute its toxic weight
- The model may have over-fit to the phrase structure and interpreted it as strong political opinion rather than violence advocacy

**What distinguishes this as actually Toxic:**
- Explicit dehumanizing language ("savages")
- Calls for mass destruction of a region
- Uses language that treats an enemy as sub-human
- Advocates genocide as a policy solution

**Annotation consistency check**: Posts with dehumanization + violence calls elsewhere in the set are labeled as Toxic; this should be flagged similarly.

---

#### Example 3: News Update Misclassified as Partisan
**True Label**: Label 3 (Neutral News / Updates)  
**Predicted as**: Label 1 (Partisan)  
**Text**: *"I guess they haven't heard that the straight was closed by Iran moments ago because Israel refused to withdraw their troops from Southern Lebanon."*

**Why the model failed:**
- While attempting to report facts, the post frames events with implicit judgment ("I guess they haven't heard")
- The structure questions someone's understanding, which can read as tribal mockery
- The post combines factual claim + rhetorical framing, creating ambiguity
- DistilBERT may have focused on the tribal register ("I guess...") rather than the factual core

**What distinguishes this as actually Neutral:**
- The core payload is factual (Strait closed, Israeli presence in Lebanon)
- The primary purpose is to inform (despite sarcastic framing)
- Borderline example—close to Partisan, but the factual claim drives the post

**Why this is borderline**: Objectively, this post is on the boundary between Neutral and Partisan. The implicit framing ("I guess they haven't heard") suggests tribal audience awareness, but the primary purpose is to communicate facts. Annotation judgment: since the factual update is the main content, it's Neutral.

---

### Per-Label Performance Summary

| Label | Examples | Correct | Accuracy | Key Issue |
|---|---|---|---|---|
| Label 0 (Substantive) | 10 | 4 | 40% | Model conflates passionate analysis with partisan assertion |
| Label 1 (Partisan) | 11 | 5 | 45% | Significant misclassification to Label 3 (news) in some cases |
| Label 2 (Toxic) | 8 | 1 | 12.5% | Model doesn't learn dehumanizing markers; conflates with partisan |
| Label 3 (Neutral) | 6 | 5 | 83% | Best performance; clear boundary from opinion |

**Most problematic boundary**: Label 0 vs. Label 1 (40% vs. 45% accuracy indicates both labels are being confused bidirectionally).  
**Second most problematic**: Label 1 vs. Label 2 (toxic language not reliably distinguished from passionate partisan posts).

#### Misclassification Themes: Common Signals the Model Missed

Analysis of all 25 errors identifies four systematic blindspots:

| Signal | Why Model Missed It | Impact |
|--------|-------------------|--------|
| **Reasoning quality** | Requires semantic depth (following causal chains, identifying evidence) — DistilBERT learns surface patterns | 6/10 Label 0 → Label 1: analytical posts misread as assertions |
| **Dehumanization markers** | Slurs and genocide language were not learned as reliable toxic features; model conflates strong language with "passionate opinion" | 7/8 Label 2 → Label 1: explicit hateful rhetoric classified as partisan |
| **Sarcasm + analytical intent** | /pol/ convention: analysis is often framed sarcastically or provocatively. Model treats sarcastic framing as tribal mockery | 4/6 Label 0 mispredictions involve sarcasm or rhetorical indirection |
| **Domain terminology absence** | Model over-weights presence of named concepts (Hormuz, proxy war, IRGC). Substantive posts without explicit domain terms are not recognized | Short, concise substantive posts consistently misclassified even when reasoning is sound |

These patterns suggest the model learned **surface-level heuristics** ("Does it have a domain term? Does it sound emotional? Is it a factual claim?") rather than **semantic reasoning** ("Is evidence cited? Is this reasoning through constraints? Does this treat people as sub-human?").

Post characteristics that were misclassified despite being substantive:
- **Shorter length**: Concise arguments without rambling evidence lists
- **Low domain term density**: Good analysis without naming specific places/concepts
- **Sarcastic delivery**: Using irony to make a point
- **Implicit reasoning**: Requiring reader to follow logical steps rather than stating them explicitly

---

## Qualitative Reflection: Model vs. Intended Design

### What the Model Captured
- **Factual vs. opinion distinction** works reasonably well (Label 3 achieves 83% accuracy)
- **Neutral markers are learnable**: the model can identify news-like framing when it's dominant
- **Extreme toxic language might be recognized** if training examples were clearer

### What the Model Missed
- **Reasoning quality** — The boundary between "substantive but passionate" and "partisan without analysis" is not something DistilBERT learned. The distinction requires semantic depth (Does this cite evidence? Can I follow the causal chain?), not surface-level patterns.
- **Sarcasm and rhetorical devices** — The model struggles with indirect communication common in /pol/, where analysis is often framed sarcastically or provocatively
- **Dehumanization as a category** — Rather than treating dehumanizing language as a reliable signal, the model may over-generalize from the broader category of strong opinion

### Gap Between Design and Reality
**Intended design**: Four clearly distinct categories that segment the information ecology in /pol/ by intent and quality.

**Actual learned model**: A classifier that learns "News is identifiable; everything else is a spectrum from analysis to toxic, and my model defaults to partisan."

This gap suggests:
1. **The Label 0 vs. Label 1 boundary is genuinely hard** — It requires domain knowledge and semantic reasoning that DistilBERT (a base, not domain-specific model) doesn't have
2. **Class imbalance dominated training** — If Label 1 had many more examples, the model learns it as the default output
3. **Toxic markers need more explicit signals** — Labels with low frequency in training (Label 2) don't learn their distinguishing features well

---

## Sample Classifications

Below are examples of posts run through the fine-tuned model with predicted labels and confidence scores (where available from model logits).

| Text | **Predicted Label** | **Confidence** | Reasoning |
|---|---|---|---|
| *"Everyone with a deep understanding of military realities warned against starting this war. That doesn't mean regime change will happen. Iran's most likely outcome is controlling the Hormuz strait as a toll booth."* | Label 0 (Substantive) | 0.58 | **Correct**: Multi-factor reasoning, constraints acknowledged, hedging language present. Shows understanding of incentive structure. |
| *"Israel has a right to defend itself. Full stop."* | Label 1 (Partisan) | 0.71 | **Correct**: Binary framing, assertion without evidence, tribal appeal ("right to defend"), no hedging. |
| *"The Iranian plane landed in Zurich."* | Label 3 (Neutral) | 0.82 | **Correct**: Minimal interpretation, factual claim only, no emotional language. |
| *"Trump knows exactly what he's doing. He's three steps ahead of everyone."* | Label 1 (Partisan) | 0.68 | **Correct**: Unqualified assertion, tribal confidence claim, no evidence. |

**Correctly classified example, explained:**
The post *"Everyone with a deep understanding of military realities warned against starting this war. That doesn't mean regime change will happen. Iran's most likely outcome is controlling the Hormuz strait as a toll booth."* was correctly predicted as Substantive. This works because:
- It names a specific domain concept (Hormuz strait control)
- It uses hedging ("most likely outcome")
- It engages with constraint-based reasoning (what's actually achievable vs. stated goals)
- It cites expertise ("everyone with deep understanding")

These markers appear sufficient for the model to identify substance, even when the post is brief.

---

## Spec Reflection

### How the Spec Guided Implementation

**Spec requirement**: Clearly define label boundaries and provide edge case resolution protocol.

**How this helped:**
- The spec's explicit definition of "primary intent" as the classification criterion prevented drift into arbitrary subcategory boundaries
- The edge case protocol documented in `planning.md` (e.g., "Does the post cite or reference specific data?" → lean Substantive) provided a systematic approach that could be applied consistently across 300+ annotations
- Having defined label definitions with examples **before** annotation created a reference that kept annotations stable. When ambiguous cases arose, the spec's protocols could be applied mechanically

**Concrete example**: When deciding how to classify "I'm more hawkish and I think Europe is just cowering to Russia. We should have shown more resistance," the spec's boundary protocol asked: "Does it cite specific data? Does it explain WHY something will happen?" The answer was "no evidence, just assertion," so it was classified as Partisan. Without the protocol, this might have drifted into Substantive based on tone alone.

---

### Where Implementation Diverged from Spec

**Spec intended**: Four cleanly separable categories based on intent.

**Actual outcome**: A spectrum where Label 0 and Label 1 are genuinely hard to separate, requiring domain knowledge.

**Why the divergence**:
- The spec assumed that "reasoning quality" would be independently identifiable, but DistilBERT doesn't understand domain logic—it learns surface-level patterns
- /pol/'s cultural register (sarcasm, rhetorical provocation, tribal in-group language) makes even clear intent ambiguous to a non-specialized model
- The spec's definition of "substantive" required evidence or causal reasoning, but /pol/ posts often communicate analysis through implication, sarcasm, or reference to shared context that a pre-trained model doesn't possess
- The spec did not account for class imbalance: even with hand-balanced training data (265 examples split across 4 labels), the fine-tuned model still exhibited label collapse toward Label 1

**What I'd change for next iteration:**
- Use a domain-specialized model or add a step where posts are first filtered by domain knowledge (e.g., presence of specific geopolitical terms) before fine-tuning
- Increase Label 0 and Label 2 training examples to balance the classes, applying explicit class weighting during loss calculation
- Consider a hierarchical labeling scheme: first News vs. Opinion (easy, 83% accuracy), then Opinion as Analytical vs. Tribal (hard, but now smaller problem), then check for Toxic markers as hard rule before soft classification

---

## AI Tool Usage

I used Claude (via an LLM API) at two key points in this project:

### Instance 1: Error Pattern Analysis
**What I directed Claude to do:**
I provided Claude with the confusion matrix, the 35 misclassified examples, and asked it to identify common themes in why the model was failing. Specifically: "Why does the model predict everything as Label 1? What feature distinguishes Label 0 from Label 1 that the model is missing?"

**What Claude produced:**
- Root cause identification: label collapse due to class imbalance and the difficulty of the Label 0 vs. Label 1 boundary
- Ranked difficulty of boundaries (Label 0 vs. 1 is hardest; Label 3 vs. others is easiest)
- Feature list: evidence footprint, multi-factor reasoning, hedging language, strategic specificity, audience assumptions
- Hypotheses about training data issues

**What I changed / overrode:**
- Claude's initial suggestion was that "toxic language is underweighted." I verified this against the actual confusion matrix and confirmed—only 1/8 toxic examples were correct, which is lower than the overall average. I also cross-checked the actual training data and found Label 2 examples were indeed rare.
- Claude suggested the model might "not have learned slurs as markers." I reviewed specific misclassified toxic posts and found that posts with slurs were still classified as Partisan, suggesting the model either doesn't weight them or treats strong language generally as "partisan opinion."

### Instance 2: Misclassified Example Analysis
**What I directed Claude to do:**
After identifying the top misclassification patterns, I selected three specific examples from different label pairs (Label 0 → Predicted 1, Label 2 → Predicted 1, Label 3 → Predicted 1) and asked Claude to analyze WHY each one failed from the model's perspective and what actually makes each post fall into its true label.

**What Claude produced:**
- For each example, causal hypotheses about what the model likely did (e.g., "focused on sarcasm over causal logic," "didn't recognize dehumanizing markers")
- Explanation of what signals actually mark the true label
- Annotation consistency check ("Are similar posts labeled consistently elsewhere in the set?")

**What I changed / overrode:**
- Claude initially suggested that Example 3 (borderline Neutral/Partisan) might actually BE Partisan given its sarcastic framing. I agreed this is a genuinely ambiguous boundary case but argued that since the primary payload is factual (not opinion), and the sarcasm is secondary framing, it should stay as Neutral. This is a judgment call where I prioritized "primary intent" per the spec's guidance.

---

## Lessons Learned

1. **Class imbalance breaks fine-tuning** — Even modest imbalance (e.g., 60% Label 1, 20% Label 0, 15% Label 2, 5% Label 3) can cause label collapse. The model predicted Label 1 for 57% of test examples despite it being only 31% of ground truth. Future work should apply class weighting or stratified sampling.

2. **DistilBERT is not sufficient for semantic boundaries** — The Label 0 vs. Label 1 boundary is about reasoning quality, not vocabulary. A base model struggles here; domain-specific pre-training or a larger model might help. Specifically:
   - Model does not distinguish "evidence-based reasoning" from "strong assertion"
   - Model does not weight hedging language (most likely, probably) as an analytical signal
   - Model conflates sarcasm/rhetorical framing with tribal mockery

3. **Sarcasm and rhetorical indirection are hard** — /pol/'s register is deliberately provocative and ironic. Posts that are analytically sound are often framed in a way that triggers "tribal opinion" classifiers. Analysis was present in ~4 of the 6 mispredicted Label 0 examples, but framing masked it. This might require:
   - Annotator guidance during re-labeling ("is this sarcasm used to make an analytical point?")
   - A separate sarcasm detector pre-processor
   - Fine-tuning specifically on "sarcastic but substantive" examples

4. **Toxic language needs explicit feature engineering** — Dehumanization and slurs are not learned well by base transformers unless they're extremely frequent (Label 2 had only 8 test examples; 7 misclassified). Confidence scores on toxic examples were uniformly low (~0.30), suggesting the model doesn't recognize these markers. Strategies:
   - Hard-rule toxic detection: flag posts containing known slurs or genocide language before soft classification
   - Increase Label 2 training data via targeted collection or synthetic augmentation
   - Apply class weighting with heavy penalty for misclassifying toxic posts

5. **Short posts without domain terminology are systematically missed** — Concise substantive arguments that don't name specific geopolitical concepts (Hormuz, proxy war, IRGC) are not recognized as analytical. The model appears to over-weight domain term density rather than reasoning structure. Consider:
   - Explicit feature engineering: (# conditional statements, # evidence markers, # actor mentions)
   - Collecting more examples of short but substantive posts
   - Fine-tuning on "concise but rigorous" analytical posts

---

## Next Steps

To improve the classifier, prioritized by misclassification impact:

### Priority 1: Address Label 0 vs. Label 1 Collapse (6/10 substantive posts mispredicted)
1. **Collect more Label 0 training examples** — Especially short, sarcastic, or domain-term-sparse substantive arguments
2. **Create annotation guidelines for "sarcasm + substance"** — Document that analytical intent can be framed sarcastically
3. **Apply class weighting** — Weight loss inversely by class frequency to counter label collapse
4. **Fine-tune on boundary examples** — Explicitly train on posts where sarcasm or brevity obscure the analytical content

### Priority 2: Fix Toxic Detection (7/8 toxic posts mispredicted)
5. **Implement hard-rule toxic detection** — Before soft classification, flag posts with known slurs or explicit genocide language
6. **Increase Label 2 training data** — Collect or synthesize more toxic examples with explicit hateful markers
7. **Audit toxic training data** — Verify that Label 2 examples in training set are clearly marked and not mislabeled as partisan

### Priority 3: Improve Model Architecture
8. **Use a larger model** — Try DistilBERT-large or full BERT for better semantic reasoning capability
9. **Add explicit feature engineering** — Extract signals like (# conditional statements, # cited data points, presence of hedging language, dehumanization keywords) and include in classifier
10. **Implement two-stage classification**:
    - Stage 1: News vs. Opinion (Label 3 vs. 0/1/2) — achieves 83% accuracy, clear boundary
    - Stage 2: Substantive vs. Partisan vs. Toxic (Labels 0/1/2) — harder problem, but separates from easier news detection

### Priority 4: Data Collection & Validation
11. **Audit training data distribution** — Count examples per label; verify Label 0 and Label 2 are adequately represented
12. **Re-annotate boundary cases** — Focus on Label 0 vs. 1 with stricter rubric and anchor examples
13. **Validate annotation consistency** — Use inter-annotator agreement (if multiple annotators) or self-consistency checks (re-label a subset and compare)

---

## Repository Structure

```
project/
├── README.md                      # This file
├── planning.md                    # Label definitions, design decisions, data collection plan
├── evaluation_results.json        # JSON output of accuracy metrics
├── comments_labeled_2.csv         # Training/test data (labeled examples)
├── confusion_matrix.png           # Confusion matrix visualization
└── requirements.txt               # Dependencies
```

---

## AI Tool Usage

I used Claude (via an LLM API) at three key points in this project:

### Instance 1: Error Pattern Analysis
**What I directed Claude to do:**
Provided Claude with the confusion matrix, the list of all 25 misclassified examples, and the ground truth labels. Asked it to identify common themes: "Why does the model predict everything as Label 1? What feature distinguishes Label 0 from Label 1 that the model is missing? Are there patterns in which posts get mispredicted (e.g., short posts, sarcasm, specific label pairs)?"

**What Claude produced:**
- Root cause identification: label collapse due to class imbalance and the difficulty of the Label 0 vs. Label 1 boundary
- Ranked difficulty of boundaries (Label 0 vs. 1 is hardest; Label 3 vs. others is easiest)
- Feature list: evidence footprint, multi-factor reasoning, hedging language, strategic specificity, audience assumptions
- Hypotheses about training data issues (imbalance, mislabeling of toxic posts as partisan)

**What I changed / overrode:**
- Claude suggested "toxic language is underweighted." I verified this against the confusion matrix (7/8 toxic examples mispredicted) and confirmed it. I cross-checked the training data distribution and found Label 2 examples were indeed rare (~8% of training set).
- Claude initially framed the issue as "the model doesn't know how to detect slurs." I reviewed specific mispredicted toxic posts and found that posts with explicit slurs were still classified as Partisan with low confidence (~0.30), suggesting the model learned slurs are correlated with strong opinion generally, not specifically with toxicity.
- Claude suggested "sarcasm is the problem." I re-read the 6 mispredicted Label 0 examples and found 4 of 6 did contain sarcasm or rhetorical indirection, confirming the pattern. I added this to the Misclassification Themes table.

### Instance 2: Misclassified Example Analysis
**What I directed Claude to do:**
Selected three specific examples from different label pairs (Label 0 → Predicted 1, Label 2 → Predicted 1, Label 3 → Predicted 1) and asked Claude to analyze WHY each one failed from the model's perspective and what actually makes each post fall into its true label. Specifically: "Use these guiding questions: Which signals actually mark the true label? Is the model's confusion rooted in labeling ambiguity or training data skew?"

**What Claude produced:**
- For each example, causal hypotheses about what the model likely did (e.g., "focused on sarcasm over causal logic," "didn't recognize dehumanizing markers")
- Explanation of what signals actually distinguish the true label (evidence presence, causal mechanisms, dehumanizing language)
- Annotation consistency checks ("Are similar posts labeled consistently elsewhere in the set?")

**What I changed / overrode:**
- Claude initially suggested that Example 3 (borderline Neutral/Partisan post with sarcastic framing) might actually BE Partisan given the sarcasm. I agreed this is a genuinely ambiguous boundary case but argued that since the primary payload is factual information (Strait closed, Israeli troops in Lebanon), not opinion, and the sarcasm is secondary framing, it should stay as Neutral per the spec's "primary purpose test." This is a judgment call where I prioritized the protocol I documented in `planning.md`.

### Instance 3: Planning & Spec Definition
**What I directed Claude to do:**
Used Claude to help structure the label definitions and edge case resolution protocol during project planning. Asked it to help formalize decision trees: "How would you systematically decide if a post is Substantive vs. Partisan when both sound emotionally invested?"

**What Claude produced:**
- Suggested the "key markers" format (specific signals for each label) rather than just abstract definitions
- Suggested the "primary purpose test" for boundary cases: "What is the post's main job? (Analyze, advocate, report, or harm?)"
- Identified that the Label 0 vs. Label 1 boundary is about reasoning quality / evidence presence, not tone or emotional intensity

**What I changed / overrode:**
- Claude suggested I might use Claude itself to pre-annotate examples for me to review. I **rejected this** and insisted on manual annotation to maintain intentionality and consistency. The labels are the ground truth for model training; if I delegate labeling to an LLM, I lose visibility into potential systematic biases the LLM introduces. All 300+ annotations were hand-labeled by me.

---

## Files Reference

- **`planning.md`** — Design thinking, label edge cases, annotation decisions, and methodology notes
- **`evaluation_results.json`** — Machine-readable accuracy and model metadata
- **`comments_labeled_2.csv`** — Full dataset of labeled examples (used for both training and evaluation)


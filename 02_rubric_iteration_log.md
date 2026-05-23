# ShopNova QA Scoring Rubric — Final Version + Iteration Log

---

## PART A: Final QA Rubric (v3)

**Scale:** 1 (Below Standard) → 2 (Meets Standard) → 3 (Exceeds Standard)  
**Total possible score (raw):** 21 points (7 criteria × 3 points max)  
**Pass/Fail is determined by weighted total — see Weighted Scoring below.**

| # | Criterion | Weight | Description |
|---|-----------|--------|-------------|
| 1 | Greeting & Professionalism | 1x | Opening, tone, and professional conduct throughout |
| 2 | Active Listening & Acknowledgment | 1x | Demonstrates understanding of the customer's issue before jumping to solutions |
| 3 | Accuracy of Information | 1.5x | Correctness of policy, product, and process information provided |
| 4 | Problem Resolution | 1.5x | Was the issue resolved? Were clear next steps and options provided? |
| 5 | Empathy & Rapport | 1x | Emotional attunement — validates feelings, avoids robotic or dismissive language |
| 6 | Efficiency & Communication Clarity | 1x | Concise, clear explanations without unnecessary back-and-forth or jargon |
| 7 | Proactive Value-Add | 1x | Goes beyond the minimum — anticipates needs, offers extras, prevents future issues |

### Weighted Scoring

Criteria 3 (Accuracy) and 4 (Resolution) carry **1.5x weight** because incorrect information and unresolved issues directly harm customer trust and generate repeat contacts.

**Weighted total possible: 24 points**  
**Weighted pass threshold: 17/24 (71%)**

---

### Detailed Scoring Definitions

#### 1. Greeting & Professionalism

| Score | Definition |
|-------|------------|
| 1 — Below Standard | No greeting or generic one-word greeting. Agent is curt, uses slang, or sounds disengaged. No closing or abrupt sign-off. |
| 2 — Meets Standard | Uses customer's name, introduces themselves, and maintains a polite tone throughout. Proper closing with offer to help further. |
| 3 — Exceeds Standard | Warm, personalized greeting. Consistently professional and positive tone. Closing is genuine and includes a personal touch (e.g., well-wishes, follow-up reference number). |

#### 2. Active Listening & Acknowledgment

| Score | Definition |
|-------|------------|
| 1 — Below Standard | Ignores or glosses over customer's stated issue. Jumps straight to scripted responses without confirming understanding. Asks questions already answered by the customer. |
| 2 — Meets Standard | Acknowledges the customer's issue before responding. Confirms key details. Does not ask the customer to repeat information. |
| 3 — Exceeds Standard | Paraphrases the customer's concern to confirm understanding. Picks up on unstated frustration or urgency. Addresses both explicit and implicit needs. |

#### 3. Accuracy of Information (1.5x weight)

| Score | Definition |
|-------|------------|
| 1 — Below Standard | Provides incorrect policy, product, or process information. Makes claims that contradict official documentation or company policy. |
| 2 — Meets Standard | All information provided is factually correct. Policies and timelines quoted accurately. No misleading statements. |
| 3 — Exceeds Standard | Information is correct and contextualized — explains *why* a policy exists or what the customer can expect at each step. Proactively clarifies potential points of confusion. |

#### 4. Problem Resolution (1.5x weight)

| Score | Definition |
|-------|------------|
| 1 — Below Standard | Issue is left unresolved. No clear next steps provided. Customer is deflected to another channel without a warm handoff or case reference. |
| 2 — Meets Standard | Issue is resolved or a clear resolution path is established with concrete timelines. Customer knows exactly what happens next. |
| 3 — Exceeds Standard | Issue resolved swiftly with multiple options offered. Agent takes ownership and follows through (e.g., places the order themselves rather than giving instructions). Sets expectations and provides a fallback plan. |

#### 5. Empathy & Rapport

| Score | Definition |
|-------|------------|
| 1 — Below Standard | Cold, robotic, or dismissive. Uses phrases like "sorry you feel that way" without genuine acknowledgment. Blames or argues with the customer. |
| 2 — Meets Standard | Acknowledges frustration or inconvenience sincerely. Language is warm without being excessive. Does not invalidate customer's experience. |
| 3 — Exceeds Standard | Creates a genuine human connection. Validates emotions specifically (not generically). Tone is natural, not scripted. Customer feels heard and valued. |

#### 6. Efficiency & Communication Clarity

| Score | Definition |
|-------|------------|
| 1 — Below Standard | Responses are vague, confusing, or overly long. Customer has to ask "what does that mean?" or repeat themselves. Unnecessary transfers or holds. |
| 2 — Meets Standard | Explanations are clear and concise. Logical flow from problem identification to solution. No unnecessary delays. |
| 3 — Exceeds Standard | Communicates complex information (e.g., refund timelines, technical steps) in plain language. Structures responses with numbered steps or options for easy comprehension. Uses formatting effectively. |

#### 7. Proactive Value-Add

| Score | Definition |
|-------|------------|
| 1 — Below Standard | Does the bare minimum or less. No effort to anticipate needs or prevent repeat contacts. |
| 2 — Meets Standard | Addresses the immediate issue fully and asks if there's anything else. Provides relevant reference numbers and confirmation. |
| 3 — Exceeds Standard | Goes beyond — offers store credit, suggests preventive tips, adds items to wishlist, flags issues to other teams, or provides proactive follow-up. Turns a negative experience into a positive one. |

---

## PART B: Iteration Log — 3 Rounds of Rubric Refinement

### Round 1 — Initial Draft

**Prompt used:**
```
Act as a QA lead at a BPO contact center supporting an e-commerce brand called
ShopNova. I need to build a QA scoring rubric for evaluating customer service chat
interactions. 

Create a rubric with at least 6 criteria that covers the key dimensions of a good
customer service interaction. For each criterion, define what a score of 1 (poor),
2 (acceptable), and 3 (excellent) looks like. Keep it practical — this will be used
by real QA analysts to score real chats.
```

**Claude's response (excerpt):**
> Here's a 6-criterion QA rubric for ShopNova chat interactions:
> 
> | # | Criterion | What it measures |
> |---|-----------|------------------|
> | 1 | Greeting | Opening tone and acknowledgment |
> | 2 | Empathy | Warmth and understanding |
> | 3 | Accuracy | Correctness of information |
> | 4 | Resolution | Whether issue was solved |
> | 5 | Communication | Clarity of responses |
> | 6 | Closing | Sign-off and follow-up offer |
> 
> **Score 1 (Poor):** Lacks empathy. Customer feels unheard.
> **Score 2 (Acceptable):** Adequate empathy. No major issues.
> **Score 3 (Excellent):** High empathy. Customer feels valued.
> *(similar structure for other criteria)*

**What I identified as gaps:**
- "Closing" felt redundant with "Greeting" — both are about professionalism bookends
- No criterion for proactive behavior (going beyond the minimum)
- No criterion for active listening — agents can be polite but still ignore what the customer said
- Equal weighting doesn't reflect reality: getting the answer *wrong* is far worse than a mediocre greeting
- Definitions were too vague — e.g., score of 1 for Empathy was just "lacks empathy" (circular)

---

### Round 2 — Structural Overhaul

**Prompt used:**
```
Good start, but I need several changes:

1. Merge "Greeting" and "Closing" into a single "Greeting & Professionalism" 
   criterion that covers the full interaction, not just the opening.
2. Add "Active Listening & Acknowledgment" as a new criterion — agents who 
   skip past the customer's actual words and jump to scripts are a major pain 
   point.
3. Add "Proactive Value-Add" to capture when agents go above and beyond 
   (e.g., offering a discount, flagging an issue to engineering, adding 
   something to a wishlist).
4. Introduce weighted scoring: Accuracy and Resolution should carry 1.5x 
   weight because errors and unresolved issues cause repeat contacts and 
   customer churn. The rest stay at 1x.
5. Make the score definitions behavioral and observable — tell me what the 
   agent DID or SAID, not just abstract adjectives like "good" or "poor."
   Give me a concrete example behavior for each score level.
6. Set a pass/fail threshold. What score should a "passing" interaction 
   require?
```

**Claude's response (excerpt):**
> Here's the revised 7-criterion rubric with weighted scoring:
> 
> **3. Accuracy of Information (Weight: 1.5x)**
> - Score 1: Provides incorrect policy details. Example: tells customer the return window is 14 days when it's actually 30. Says "I can't override the system" when overrides are available.
> - Score 2: All facts correct. Example: quotes refund timeline accurately ("5–7 business days"), references correct policy.
> - Score 3: Correct AND contextualized. Example: explains *why* a hold takes 3–5 days, proactively clarifies that the customer won't be charged twice.
> 
> **Pass threshold:** Total weighted score ≥ 16 / 24 (≈ 70%). Below this triggers a coaching review.

**What I identified as remaining issues:**
- Example phrases in definitions risked becoming a checklist — agents might game it by using the exact phrases without the intent behind them
- Some definitions still overlapped: "Empathy" score 3 mentioned "proactive" behavior which belongs in criterion 7
- The pass threshold of 70% felt arbitrary — needed a concrete number tied to the weighted scale
- Weighted math was slightly off (Claude calculated 24 possible but said pass is 16, which is 67%, not 70%)

---

### Round 3 — Final Polish

**Prompt used:**
```
Almost there. Final refinements:

1. Remove specific example phrases from the scoring definitions. I want 
   descriptions of observable BEHAVIORS, not scripts to parrot. QA analysts 
   should evaluate intent and impact, not keyword-match.
2. Clean up overlap between criteria — "Empathy" score 3 should NOT mention 
   proactive actions like offering discounts. That belongs under "Proactive 
   Value-Add." Each criterion must be independently assessable.
3. Fix the pass threshold math: 71% of 24 weighted points = 17 points. Use 
   that as the threshold.
4. Add a one-line "Description" for each criterion in the summary table so a 
   new QA analyst can quickly understand scope without reading all the 
   detailed definitions.
5. Keep the rubric tight. Don't add more criteria — 7 is the right number. 
   Quality over quantity.
```

**Claude's response (excerpt):**
> Final rubric (v3). Behavioral definitions only, no example scripts. Each criterion is now independently assessable:
> 
> **5. Empathy & Rapport (Weight: 1x)**
> - Score 1: Cold, robotic, or dismissive. Uses phrases like "sorry you feel that way" without genuine acknowledgment. Blames or argues with the customer.
> - Score 2: Acknowledges frustration or inconvenience sincerely. Language is warm without being excessive. Does not invalidate customer's experience.
> - Score 3: Creates a genuine human connection. Validates emotions specifically (not generically). Tone is natural, not scripted. Customer feels heard and valued.
> 
> Note: I removed the offering-discount example from Score 3 — that behavior now belongs exclusively under criterion 7 (Proactive Value-Add).
> 
> **Pass threshold:** 17 / 24 weighted points (= 70.83%, rounded to 71%).

**Why I stopped iterating:**
The rubric is now tight, weighted, behaviorally defined, and independently scorable. Each criterion maps to a distinct failure mode observable in real chats. Adding more criteria would dilute focus, and the definitions are specific enough to reduce inter-rater disagreement without being so rigid they encourage gaming.

---

*End of rubric document — Final version (v3) with full iteration log.*

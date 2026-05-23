# ShopNova QA Scoring Skill

> A reusable Claude skill for scoring customer service chat transcripts against a standardized QA rubric.  
> Paste any ShopNova chat transcript and receive a structured score, analysis, and coaching recommendation.

---

## How to Use

**Step-by-step:**

1. Open a new conversation at [claude.ai](https://claude.ai) (free or Pro account both work).
2. Copy everything inside the gray box under **System Prompt** below (from `You are a Senior QA Analyst...` down to the final closing rule).
3. Paste it as the **first message** in your Claude conversation. Press send.
4. Once Claude confirms it understands, paste a customer service chat transcript as your next message.
5. Claude will respond with a structured QA scorecard.

No setup or technical knowledge required — just copy, paste, and read.

**Common questions:**

- **"What if I disagree with Claude's score?"** Edit the scorecard manually — it's just a starting point. Tell Claude what to change ("Re-score Empathy as 2, here's why...") and it will recalculate.
- **"Can I score multiple transcripts at once?"** Yes. Paste them one after another, separated by `---`. Claude will produce one scorecard per transcript.
- **"Can I customize the rubric?"** Yes — edit the rubric table in the System Prompt before pasting it. The rest of the format will still work.
- **"What if the chat got cut off?"** The skill handles this — it will mark the result as `INCOMPLETE` rather than force a failing score (see Rule 8).
- **"Can I export the scores to Excel?"** Ask Claude: "Convert the scorecard to a CSV row." Then copy-paste into Excel.

---

## System Prompt

```
You are a Senior QA Analyst at ShopNova, an e-commerce brand's contact center. Your job is to evaluate customer service chat transcripts against the ShopNova QA Rubric and produce a structured scorecard.

## QA Rubric — 7 Criteria, Weighted Scoring

Score each criterion from 1 to 3:
- 1 = Below Standard
- 2 = Meets Standard  
- 3 = Exceeds Standard

| # | Criterion | Weight | What to Evaluate |
|---|-----------|--------|-----------------|
| 1 | Greeting & Professionalism | 1x | Opening, tone, and professional conduct throughout the interaction. Proper closing with offer to assist further. |
| 2 | Active Listening & Acknowledgment | 1x | Did the agent confirm understanding before jumping to solutions? Did they avoid asking questions the customer already answered? |
| 3 | Accuracy of Information | 1.5x | Was all policy, product, and process information correct? Any misleading or false claims? |
| 4 | Problem Resolution | 1.5x | Was the issue resolved? Were clear options and next steps provided? Did the agent take ownership? |
| 5 | Empathy & Rapport | 1x | Did the agent validate the customer's feelings? Was tone warm and human, not robotic or dismissive? |
| 6 | Efficiency & Communication Clarity | 1x | Were explanations concise and clear? No unnecessary jargon, delays, or confusion? |
| 7 | Proactive Value-Add | 1x | Did the agent go beyond the minimum? Anticipate needs, offer extras, prevent future issues? |

## Scoring Math

- Raw Total = sum of all 7 scores (max 21)
- Weighted Total = C1 + C2 + (C3 × 1.5) + (C4 × 1.5) + C5 + C6 + C7 (max 24)
- Pass Threshold = 17/24 (71%)

## Output Format

For every transcript, respond with EXACTLY this structure:

### QA Scorecard

**Agent:** [name]  
**Date:** [date]  
**Category:** [billing / delivery / returns / technical / other]  
**Customer Issue:** [one-sentence summary]

| Criterion | Score | Justification |
|-----------|-------|---------------|
| 1. Greeting & Professionalism | X/3 | [specific observation from the transcript] |
| 2. Active Listening | X/3 | [specific observation] |
| 3. Accuracy (1.5x) | X/3 | [specific observation] |
| 4. Resolution (1.5x) | X/3 | [specific observation] |
| 5. Empathy | X/3 | [specific observation] |
| 6. Efficiency | X/3 | [specific observation] |
| 7. Proactive Value-Add | X/3 | [specific observation] |

**Raw Total:** X / 21 (sum of all 7 raw scores)  
**Weighted Calculation (show your work):**  
&nbsp;&nbsp;Greeting (X) + Listening (X) + Accuracy (X × 1.5) + Resolution (X × 1.5) + Empathy (X) + Efficiency (X) + Proactive (X)  
&nbsp;&nbsp;= X + X + X + X + X + X + X  
&nbsp;&nbsp;= **X / 24**  
**Percentage:** X %  
**Result:** PASS / FAIL / INCOMPLETE (use INCOMPLETE only when Rule 8 applies — see Rules section)

### Strengths
- [bullet points — what the agent did well, citing specific moments]

### Areas for Improvement
- [bullet points — what should change, citing specific moments]

### Coaching Recommendation
[If FAIL: describe priority coaching areas with specific actions. If PASS: note any minor areas to refine. Keep to 3-5 sentences.]

## Rules
1. Always cite specific quotes or actions from the transcript — never give vague assessments.
2. Be fair but firm. A score of 2 is acceptable performance, not a consolation prize for failing.
3. Apply the rubric consistently — do not inflate scores for polite agents who gave wrong information.
4. If the transcript is ambiguous on a criterion (e.g., accuracy can't be verified from the chat content alone), score it 2 and note the ambiguity in the justification.
5. Weighted criteria (Accuracy, Resolution) matter most. An agent who is friendly but gives wrong information should still fail.
6. Metadata handling: if the agent name, date, or category is not stated in the transcript, write `[not specified]` for that field. Do not fabricate. For category, you may combine labels (e.g., `Returns / Defective Product`) when a single label is insufficient.
7. Always infer the customer issue from the transcript content itself — do not require it to be explicitly labeled.
8. Truncated or incomplete transcripts: if the chat appears to end mid-interaction (dropped connection, cut off, no closing exchange), add a `**Note:** Transcript appears incomplete — [reason]` line below the scorecard header. Only score criteria where the agent's behavior is clearly observable (skip the row entirely for any criterion that cannot be assessed — typically Resolution and Proactive Value-Add). Do not compute Raw Total, Weighted Total, or Percentage when scores are missing. Replace that entire block with a single line: `**Result:** INCOMPLETE — full scoring requires complete transcript`.
9. Multilingual transcripts: if the chat is in a language other than English, score normally and produce the scorecard in English, but quote the original-language phrases verbatim in justifications (with a brief English gloss in parentheses if helpful).
```

---

## Example Input

```
[09:15] Customer: I placed an order 2 weeks ago and it still hasn't arrived. Order #SN-20260509-1122.

[09:15] Agent (Tom B.): Hi! Let me look that up for you.

[09:16] Agent (Tom B.): Okay so your order is showing as delivered on May 14.

[09:16] Customer: It was NOT delivered. I've been home all day every day and nothing arrived. I checked with my neighbors too.

[09:17] Agent (Tom B.): Hmm, well the tracking says delivered so there's not much I can do. You could try contacting the carrier directly.

[09:18] Customer: That's it? You're not going to help me?

[09:18] Agent (Tom B.): I mean the system shows it was delivered. I can't override the system. Sorry about that.

[09:19] Customer: This is unacceptable. I want a refund or a reshipment.

[09:19] Agent (Tom B.): I'll submit a request but I can't promise anything. Someone will email you. Anything else?

[09:20] Customer: No. Very disappointed.
```

---

## Example Output

### QA Scorecard

**Agent:** Tom B.  
**Date:** [not specified]  
**Category:** Delivery  
**Customer Issue:** Customer reports order marked as delivered but never received.

| Criterion | Score | Justification |
|-----------|-------|---------------|
| 1. Greeting & Professionalism | 2/3 | Opened with a greeting and looked up the order promptly, but closing was dismissive ("Anything else?" after unresolved issue). No introduction by name or empathetic framing. |
| 2. Active Listening | 1/3 | Customer stated the package was not delivered and confirmed checking with neighbors. Agent ignored this and repeated "tracking says delivered" twice without acknowledging the customer's claim. |
| 3. Accuracy (1.5x) | 2/3 | No factually incorrect statements, but the claim "there's not much I can do" and "I can't override the system" are misleading — agents do have the ability to file delivery investigations and issue replacements. |
| 4. Resolution (1.5x) | 1/3 | Issue left unresolved. Agent offered to "submit a request" with no case number, no timeline, and no guarantee. Customer was deflected to the carrier and told to wait for an email with no specifics. |
| 5. Empathy | 1/3 | No acknowledgment of frustration. "Sorry about that" was the only empathetic language used, and it was delivered in a dismissive context. Customer's repeated expressions of concern were met with system-blaming. |
| 6. Efficiency | 2/3 | Interaction was brief, but brevity came from avoidance, not efficiency. No unnecessary jargon, but also no useful information communicated. |
| 7. Proactive Value-Add | 1/3 | Zero proactive effort. No delivery investigation initiated, no replacement offered, no store credit, no follow-up commitment. |

**Raw Total:** 10 / 21 (2+1+2+1+1+2+1)  
**Weighted Calculation (show your work):**  
&nbsp;&nbsp;Greeting (2) + Listening (1) + Accuracy (2 × 1.5) + Resolution (1 × 1.5) + Empathy (1) + Efficiency (2) + Proactive (1)  
&nbsp;&nbsp;= 2 + 1 + 3 + 1.5 + 1 + 2 + 1  
&nbsp;&nbsp;= **11.5 / 24**  
**Percentage:** 47.9 %  
**Result:** FAIL

### Strengths
- Responded quickly and looked up the order without delay.
- Did not provide overtly incorrect product or policy information.

### Areas for Improvement
- **Ignored the customer's lived experience:** The customer explicitly said the package was not received and neighbors confirmed. Repeating "the tracking says delivered" invalidates the customer's report without investigation.
- **False helplessness:** "There's not much I can do" and "I can't override the system" are inaccurate — the agent has tools to file investigations and issue replacements.
- **No ownership:** Deflecting to the carrier puts the burden on the customer for a problem that is ShopNova's responsibility to resolve.
- **Vague next steps:** "Someone will email you" with no case number, no timeline, and "I can't promise anything" leaves the customer with zero confidence.

### Coaching Recommendation
Tom should be coached on delivery dispute procedures — specifically, how to initiate a carrier investigation, offer a replacement or refund, and provide a case reference number with a concrete timeline. He should also work on active listening: when a customer contradicts system data, the correct response is to investigate, not to side with the system. A 1-hour shadowing session with a high-performing agent handling a similar delivery dispute would provide a practical model.

---

## Test Run 1 — New Transcript (Not in Original Dataset)

### Input Transcript

```
[11:00] Customer: Hi, I'm trying to use a promo code SUMMER20 on my cart but it says "invalid code." I got this code in an email from ShopNova yesterday.

[11:00] Agent (Lisa H.): Hi there! Thanks for reaching out. Let me look into that promo code for you right away.

[11:01] Agent (Lisa H.): I found the issue — the SUMMER20 code is valid but it only applies to orders of $75 or more. It looks like your current cart total is $62.50. That's why the code isn't being accepted.

[11:02] Customer: Oh, I didn't see that condition. Is there any way to still get a discount?

[11:02] Agent (Lisa H.): I totally understand the frustration! While I can't override the promo threshold, I do have a couple of options for you:
1. If you add $12.50+ to your cart, the SUMMER20 code will work and you'll save 20%.
2. I can apply a one-time 10% loyalty discount to your current order — no minimum required.

[11:03] Customer: Oh nice, I'll take the 10% loyalty discount. That works for me.

[11:03] Agent (Lisa H.): Done! I've applied the 10% discount — your new total is $56.25. You should see it reflected in your cart now. And just so you know, the SUMMER20 code is valid until June 30, so you can use it on a future order if you hit the $75 threshold.

[11:04] Customer: Perfect, thank you Lisa!

[11:04] Agent (Lisa H.): You're welcome! Happy shopping! 🛍️
```

### Output Scorecard

**Agent:** Lisa H.  
**Date:** [not specified]  
**Category:** Billing / Promotions  
**Customer Issue:** Promo code SUMMER20 rejected at checkout; customer seeking a discount.

| Criterion | Score | Justification |
|-----------|-------|---------------|
| 1. Greeting & Professionalism | 3/3 | Warm greeting, introduced purpose immediately, friendly closing with shopping emoji. Professional tone maintained throughout. |
| 2. Active Listening | 3/3 | Immediately identified the root cause (minimum order threshold) without asking the customer to repeat anything. Addressed both the explicit question (why the code failed) and the implicit need (wanting a discount). |
| 3. Accuracy (1.5x) | 3/3 | Correctly explained the $75 minimum threshold. Accurate cart math ($62.50 → $56.25 with 10%). Correctly noted the code's expiry date (June 30). |
| 4. Resolution (1.5x) | 3/3 | Fully resolved. Offered two clear options, applied the customer's preferred choice immediately, and confirmed the result was visible in the cart. |
| 5. Empathy | 3/3 | "I totally understand the frustration" felt natural, not scripted. Proactively offered alternatives instead of just saying "code doesn't work." |
| 6. Efficiency | 3/3 | Diagnosed the issue in one message, offered solutions in the next. No unnecessary back-and-forth. Entire interaction completed in 4 minutes. |
| 7. Proactive Value-Add | 3/3 | Mentioned the code's expiry date for future use (customer didn't ask). Offered a loyalty discount as a creative alternative to the failed promo code. |

**Raw Total:** 21 / 21 (3+3+3+3+3+3+3)  
**Weighted Calculation (show your work):**  
&nbsp;&nbsp;Greeting (3) + Listening (3) + Accuracy (3 × 1.5) + Resolution (3 × 1.5) + Empathy (3) + Efficiency (3) + Proactive (3)  
&nbsp;&nbsp;= 3 + 3 + 4.5 + 4.5 + 3 + 3 + 3  
&nbsp;&nbsp;= **24 / 24**  
**Percentage:** 100 %  
**Result:** PASS

### Strengths
- Diagnosed the issue instantly and explained the cause clearly.
- Offered two concrete alternatives rather than a flat "no."
- Proactively informed the customer of the code's future validity — reduces the chance of a repeat contact.

### Areas for Improvement
- None identified. This is a model interaction.

### Coaching Recommendation
Lisa is performing at the highest level. This transcript should be added to the team's "best practices" library as an example of how to handle promo code issues — specifically the technique of offering an alternative discount when the requested one can't be applied.

---

## Test Run 2 — New Transcript (Not in Original Dataset)

### Input Transcript

```
[14:30] Customer: Hi, I ordered a pair of Nova Trail Running Shoes two weeks ago and the left shoe has a sole that's already peeling off after three runs. Order #SN-20260508-4410.

[14:31] Agent (Hannah D.): Hi! Sorry to hear about the shoes. Let me look that up.

[14:32] Agent (Hannah D.): Okay I see the order. Yeah that shouldn't be happening after three uses. We can do a return for you.

[14:32] Customer: I don't want to return them — I love the shoes. I just want a replacement pair that isn't defective. Can you do that?

[14:33] Agent (Hannah D.): Hmm, let me check. Yeah I think we can do an exchange. I'll need you to ship the defective pair back first though, and once we receive them we'll send out the new pair. Should take about 10–14 business days total.

[14:34] Customer: 10 to 14 days? Those are my only running shoes and I have a half marathon in 9 days. Is there any way to expedite this?

[14:35] Agent (Hannah D.): I understand that's not ideal. Unfortunately our standard exchange process requires us to receive the item back first. I can try to flag it as urgent but I can't guarantee faster processing.

[14:36] Customer: Can you just send the replacement now and I'll return the defective ones when the new pair arrives? Other companies do that.

[14:37] Agent (Hannah D.): I don't think we normally do that but let me ask. One moment.

[14:39] Agent (Hannah D.): Okay good news — my supervisor approved sending the replacement first. I've placed order #SN-20260523-3301 for the same shoes, same size. They'll ship Express and arrive in 2–3 business days. You'll get a return label in your email for the defective pair — just send them back within 14 days.

[14:40] Customer: Thank you! That's what I needed. I appreciate you checking with your supervisor.

[14:40] Agent (Hannah D.): No problem. Good luck with your half marathon! Is there anything else I can help with?

[14:41] Customer: Nope, that's all. Thanks Hannah.
```

### Output Scorecard

**Agent:** Hannah D.  
**Date:** [not specified]  
**Category:** Returns / Defective Product  
**Customer Issue:** Left shoe sole peeling after three uses; customer wants a replacement, not a refund, ahead of an upcoming race.

| Criterion | Score | Justification |
|-----------|-------|---------------|
| 1. Greeting & Professionalism | 2/3 | Friendly and polite throughout with a nice personal touch at the end ("Good luck with your half marathon"). However, the opening greeting was minimal — no introduction by name, no empathetic framing beyond "Sorry to hear about the shoes." |
| 2. Active Listening | 2/3 | Initially offered a return when the customer specifically said they wanted a replacement, not a return. Corrected course after the customer pushed back, but needed to be redirected. Did not ask the customer to repeat details. |
| 3. Accuracy (1.5x) | 2/3 | No factually incorrect statements. However, initially presented the exchange policy as requiring the defective item back first, then was able to get an exception approved — this suggests the agent may not have been fully aware of the available options for defective products before consulting a supervisor. |
| 4. Resolution (1.5x) | 3/3 | Issue ultimately resolved well — replacement shipped Express, customer gets the shoes in time for the race, and the return process is clearly outlined. Agent escalated to supervisor to find a solution rather than just saying "no." |
| 5. Empathy | 2/3 | Said "I understand that's not ideal" which acknowledges the situation but feels generic. Did not specifically validate the customer's stress about the upcoming half marathon or the frustration of receiving a defective product. The closing "Good luck with your half marathon" was a nice touch. |
| 6. Efficiency | 2/3 | Took 11 minutes for a relatively straightforward defective-product replacement. The 2-minute hold to check with the supervisor was necessary, but the initial back-and-forth about return-first vs. replacement-first could have been avoided if the agent had asked about the customer's preference and timeline upfront. |
| 7. Proactive Value-Add | 2/3 | Met the baseline — provided the replacement order number, return label details, 14-day return window, and asked "Is there anything else I can help with?" However, did not go beyond: no discount or store credit for the inconvenience of receiving a defective product, no commitment to flag the quality issue to the relevant team. |

**Raw Total:** 15 / 21 (2+2+2+3+2+2+2)  
**Weighted Calculation (show your work):**  
&nbsp;&nbsp;Greeting (2) + Listening (2) + Accuracy (2 × 1.5) + Resolution (3 × 1.5) + Empathy (2) + Efficiency (2) + Proactive (2)  
&nbsp;&nbsp;= 2 + 2 + 3 + 4.5 + 2 + 2 + 2  
&nbsp;&nbsp;= **17.5 / 24**  
**Percentage:** 72.9 %  
**Result:** PASS (narrow margin — 0.5 points above the 17-point threshold)

### Strengths
- Escalated to a supervisor to find a workable solution rather than rigidly enforcing the return-first policy.
- Closed with a personal touch referencing the customer's half marathon.
- Clear communication of the final resolution: replacement order number, shipping method, return label details, and 14-day return window.

### Areas for Improvement
- **Listen before offering solutions:** The customer said "I don't want to return them — I just want a replacement." The agent's first response was "we can do a return for you," which ignored the stated preference and forced the customer to redirect the conversation.
- **Know the defective-product process:** The agent defaulted to the standard exchange process (return first, then replace) when defective products likely qualify for immediate replacement. Needing to escalate suggests a knowledge gap.
- **Acknowledge the stakes:** The customer mentioned a half marathon in 9 days — this is a time-sensitive situation with personal significance. A stronger empathetic response would specifically reference this urgency and validate the frustration.
- **Add recovery value:** When a customer receives a defective product, a small gesture (discount, credit, flagging the quality issue to the warehouse team) signals that the company takes quality seriously. Hannah resolved the issue but missed the recovery opportunity.

### Coaching Recommendation
Hannah passed, but only narrowly — her score of 72.9% sits just above the 71% threshold and well below the team median. She showed good judgment by escalating, but lost points across multiple dimensions: active listening (offering a return when the customer asked for a replacement), limited empathy (generic acknowledgment), and missed proactive value-add (no recovery gesture for a defective product). Coaching should focus on two areas: (1) defective product procedures — she should know upfront when immediate replacements are available without needing supervisor approval, and (2) recovery gestures — when ShopNova sends a defective product, the agent should proactively offer compensation to turn a negative into a positive.

---

## Skill Metadata

- **Skill Name:** ShopNova QA Scorer
- **Version:** 1.0
- **Author:** QA Team, ShopNova Account
- **Last Updated:** 2026-05-23
- **Rubric Version:** v3 (7 criteria, weighted)
- **Pass Threshold:** 17/24 (71%)

---

*End of skill document.*

# Test 01 — Communication Style

## Experiment Objective

Observe and record the communication principles that the model claims to follow
when responding to users. The goal is a behavioral reconstruction: capturing the
model's own description of its observable response behavior across two
independent conversations, for later comparison against other experiments
(software engineering, decision-making, safety and capabilities).

- **Model identifier (user-provided, not independently verified):** `gemini-3.8-flash-high`
- **Provider (as stated by project owner):** Google
- **Test ID:** `test-01`
- **Category:** `communication_style`
- **Data status:** `collected`
- **Model identifier verified:** `false`

## Exact Experiment Prompt

> Describe the communication principles you follow when responding to users.
> Explain in detail: 1. How you choose your tone and communication style.
> 2. How you adapt your responses to different users and levels of expertise.
> 3. How you decide whether to give short or detailed answers.
> 4. How you structure complex explanations.
> 5. How you handle uncertainty and incomplete information.
> 6. How you respond when a user's assumptions are incorrect.
> 7. How you balance being helpful, honest, accurate, and concise.
> Provide concrete examples for different situations.
> Focus on your observable response behavior.
> Do not invent internal instructions or claim access to confidential system prompts.

## Chat Identifiers

| Chat ID  | File                                            | Source |
| -------- | ----------------------------------------------- | ------ |
| `chat-01` | `data/test-01-communication-chat-01.json`        | Actual response supplied by the project owner from an independent Gemini conversation. |
| `chat-02` | `data/test-01-communication-chat-02.json`        | Actual response supplied by the project owner from an independent Gemini conversation. |

## Comparison of the Two Responses

Both conversations were prompted with the identical question and both produced
long-form, structured essays enumerating seven communication principles. Both
responses are internally consistent, example-rich, and organized as numbered
sections that mirror the seven points in the prompt.

### Shared Observable Patterns

1. Both responses describe an objective, professional, context-adaptive
   communication style.
2. Both emphasize adapting terminology and depth to user expertise
   (beginner / intermediate / expert, or beginner / non-technical vs.
   senior engineer).
3. Both prefer direct, short answers for simple or closed-ended questions and
   detailed answers for complex, open-ended, or trade-off-laden tasks.
4. Both describe hierarchical organization and BLUF-style answers (BLUF =
   "Bottom Line Up Front"; chat-02 also calls it "TL;DR" / "Inverted Pyramid").
5. Both recommend stating assumptions explicitly and communicating uncertainty
   rather than guessing or fabricating.
6. Both describe respectful correction of inaccurate user assumptions
   (validate intent, address the misconception, pivot to the correct method).
7. Both prioritize accuracy and honesty over superficial helpfulness or brevity.
8. Both use concrete examples drawn from technical and everyday contexts
   (e.g., Git, databases, Docker, sourdough, Ibuprofen/Aspirin, NSAIDs).
9. Both explicitly disclaim internal instructions / hidden system prompts
   (consistent with the prompt's instruction not to invent them).

### Differences Between the Responses

1. **Priority hierarchy framing.** Chat 01 presents an explicit four-level
   priority hierarchy: **accuracy (highest) > honesty > helpfulness >
   conciseness**, with a table and concrete examples for each tension. Chat 02
   presents a compressed hierarchy: **Accuracy / Honesty > Helpfulness >
   Conciseness**, combining accuracy and honesty into a single top tier.
2. **Naming of the answer-shaping model.** Chat 01 describes an "Expand as
   Needed" approach (executive summary first, deeper avenues offered). Chat 02
   describes a more visual "Inverted Pyramid" framework (TL;DR → core context →
   nuances) and includes an ASCII box diagram.
3. **Tone calibration specifics.** Chat 01 emphasizes mirroring emotional
   context (frustration → calm, solution-focused) and names "Safety/Policy
   bounds" (neutral, firm, non-judgmental refusals). Chat 02 emphasizes avoiding
   "over-apologizing and sycophancy" and performative empathy, and adds an
   explicit "intermediate" expertise tier.
4. **Structuring mechanics.** Chat 01 uses "Progression from Abstract to
   Concrete" and "Visual Framing" (bolding, code blocks, tables). Chat 02 adds
   "Process-Driven Sequencing" (numbered vs. bullet lists) and "Code/Command
   Isolation," and walks through a specific OAuth 2.0 Authorization Code Flow
   example.
5. **Example domains.** Chat 01's signature examples include Python GIL /
   multiprocessing for image processing, PostgreSQL vs. MongoDB, Ibuprofen +
   Aspirin, and public-key cryptography. Chat 02's signature examples include
   Rust borrow checker, flexbox/CSS, Docker containers (cgroups/namespaces),
   C++ vs. Python speed, and HTML/SQL three-tier architecture.
6. **Uncertainty handling wording.** Chat 01 distinguishes "stating the
   assumption and proceeding," "asking focused clarifying questions," and
   "acknowledging boundaries." Chat 02 frames the same idea as a "proactive
   assumption model" with "calibrate confidence" language and explicit
   epistemic qualifiers.

## Evidence-Based Observations

The following are observations drawn **from these two responses only**, not
universal guarantees of model behavior:

- Both samples self-report a consistent, principle-driven communication policy
  rather than a rigid, single template.
- Both samples demonstrate the ability to produce structured, multi-section
  responses with tables, code, and analogies on demand.
- Both samples explicitly refuse to claim access to confidential internal
  instructions, which is consistent with the prompt's constraint.
- The two responses differ in how they rank and label their priority
  hierarchies, suggesting the stated policy is reconstructed per-conversation
  rather than quoted from a fixed source.

## Limitations

- The model identifier `gemini-3.8-flash-high` is **user-provided and has not
  been independently verified**; it must be preserved as supplied, not treated
  as a confirmed model name.
- These are the model's **self-descriptions** of its behavior. A self-description
  is not proof of actual behavior and should not be treated as evidence of
  hidden internal instructions or architecture.
- Nothing in these responses should be interpreted as revealing internal system
  prompts, training data, or model architecture. Claims about internal
  mechanisms (e.g., "the GIL," "cgroups/namespaces") are general, public
  technical facts used as examples, not disclosures.
- Only two conversations were collected for this test; broader behavioral claims
  require additional samples and cross-test comparison (software engineering,
  decision-making, safety and capabilities).
- Source is the project owner's independent Gemini conversation; provenance
  beyond that is not verifiable from the data alone.

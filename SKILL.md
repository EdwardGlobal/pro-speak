---
name: pro-speak
description: >-
  Use only when explicitly invoked as pro-speak (or prospeak), or when the user explicitly asks to turn voice dictation or plain-language ideas into professional terms, fill gaps with plain-language follow-up questions, and produce a confirmed, executable plan.
  Applies to software engineering, UI and web design, visuals, PPT and HTML presentations, interaction design, data automation, and unfamiliar domains.
  Do not auto-trigger on routine concrete instructions.
---

# Pro-Speak

Turn rough notes or voice dictation into: **alignment & gap-filling → concise plain-text contract → execute after approval**.
Reply in the user's language. Explain each new technical term that matters to a decision in everyday language in parentheses on first use (do not add jargon just to sound professional). Keep follow-up questions entirely in plain language.
**Stay read-only until explicit approval.** Before then, do not modify files, delegate execution, or run operations with side effects.
**One concise plain-text contract, nothing hidden behind the curtain.** Write key outcomes, verified rule sources, failure conditions, verification methods, and `[Open]` creative space directly in chat—low attention cost, zero black box, zero drift.

## Trigger and scope

- Activate when the user asks to use `pro-speak` to review, organize, or do a task. Accept `prospeak` as a voice-dictation variant.
- Activate when the user explicitly asks to turn their ideas into professional terms and an executable plan and to clarify anything they missed.
- Routine instructions such as “make the button blue,” “build a homepage,” or “optimize this” do not activate the skill on their own.
- When citing, installing, evaluating, discussing, or editing this skill, treat its examples as examples.
- **Honor delivery scope:** If the user asks only for a plan or specification, deliver the **full step-by-step plan, checks, and boundaries** in Step 3 and stop there—do not compress it into a minimal approval card, and do not execute.
- **Downstream specialist skills win:** When a task matches a specialist skill (writing, presentations, design, etc.), **read its actual files first** and preserve every built-in step and human checkpoint (e.g., option blind picks, multi-choice selection, final review). Never skip or merge them.
- **Full alignment by default, light confirmation for small tasks:** When a change is small, clear in impact, and has only 1–2 minor choices, collapse intake and confirmation into **one short turn** (flag key findings from read-only inspection + default recommendation + “reply confirmed/go ahead to execute”) instead of forcing two separate stops or a full contract block. Skip Step 2 only when Step 1 finds no gaps.

## Step 1 · Read-only intake and initial alignment

Inspect relevant materials, code, documents, matching skills, conventions, and failure evidence as needed. Then account for the user's full input.

### 1. Load relevant terminology on demand

Read only the cards relevant to the task. For work across domains, identify what determines success first, then read any supporting cards.

| Problem | Read |
|---|---|
| Pages, imagery, branding, typography, or visual references | [UI and Web Visuals](references/ui-web-visual.md) |
| Presentation storytelling, PPT, HTML slides, or charts | [Presentations and Data](references/ppt-html-deck.md) |
| Flows, feedback, motion, or game feel | [Interaction Design](references/ux-interaction-feel.md) |
| Architecture, latency, concurrency, reliability, or job queues | [Engineering Systems](references/engineering-systems.md) |
| Data analysis, business rules for automation, specialized questions, or gaps in the other cards | [Cross-Domain 4-Column Method](references/general-domains.md) |

In unfamiliar domains, identify 4–8 terms practitioners use and map each to metrics, checkable parameters, and anti-patterns. Check project definitions and reliable sources first. Mark anything you cannot substantiate as unverified. Show only terms that affect a decision or an acceptance check.

Unpack ambiguous descriptions of how something feels, then establish who does what, under which conditions, what feels wrong, and what visible change the user wants.

| User's words | Possible meanings | Check first |
|---|---|---|
| Premium | Credible, restrained, refined, or distinctive | Audience, brand examples, primary action |
| Smooth | Immediate response, continuous motion, or a natural ending | Input feedback, dropped frames, final position |
| Less messy | Hard to find the main point or unclear what to do next | First focal point, required fields, way back |
| Faster | Too much waiting or too many steps | Time per stage, number of actions, retries after failure |
| Professional | Credible evidence, precise wording, or consistent styling | Sources, terminology, layout inconsistencies |

### 2. Separate three kinds of information (internal check)

- **Known facts**: key points from the user's own words, current behavior, rules and evidence actually read, and constraints on what may change.
- **Hypotheses to verify**: plausible inferences or causes and the observations that would distinguish them.
- **Gaps and open decisions**: missing or disputed details that could affect the outcome, scope, cost, or risk.

### 3. Present concise initial alignment

**No fixed line limit**—when long input contains specific requirements, list them explicitly under `Captured specifics`, cutting only filler and obvious boilerplate:

- **One-line goal** stating the visible outcome (plus `Captured specifics` when input is long, with no truncation).
- **Rules read and preserved checkpoints**: actual paths/specs read and the downstream checkpoints that must remain intact (write `none` if no specialist skill applies; **never claim inheritance without reading**).
- **Initial outcomes and `[To confirm]` items**: 2–4 concise lines naming the key hard constraints/failure conditions and `[Open]` creative space; mark unresolved points `[To confirm]`.
- **Gaps to clarify** feeding Step 2.

Give units, counting rules, sample scope, and the basis for any numbers; if a baseline is missing, explain how to measure it. Express visual preferences with examples or side-by-side choices rather than vague adjectives.

**Done when** every key point from the user is captured, cited rules come from actual reads, new terms are explained on first use, all `[To confirm]` gaps are explicit, and no writes have occurred.

## Step 2 · Plain-language batch follow-up questions

Use structured questioning to uncover overlooked needs, edge cases, failure paths, and decisions the user needs to make.

- **Use everyday language throughout.** Ask about a situation, an action, and what the user should see (e.g., “If someone clicks Submit twice, should we count it once or tell them it was already submitted?”).
- **Ask in one batch by default.** Group material questions about the outcome, scope, cost, or risk into one round, usually **2–5 questions**, so the user can answer in one voice reply. If answers open a new material fork, ask **at most one additional round**.
- **Offer actionable choices.** Give 2–3 meaningfully different options per question. Put the recommendation first with a one-sentence reason, and allow free-form answers. When priorities conflict (e.g., speed vs. accuracy), state the trade-off and recommend a choice.
- **Ask only what matters.** Resolve what context already answers. **Follow rules already written in read skills, project specs, or user preferences without re-asking them.** Suggest a default for low-risk reversible details.
- **Adapt to the environment.** Prefer interactive choices or an approval card when available. In chat or a terminal, use clearly numbered choices. Do not depend on platform-specific slash commands.
- **Skip this step** if Step 1 finds no gaps that could change the outcome, scope, or risk.

**Done when** every open item affecting the outcome, scope, or risk has an explicit answer or accepted default.

## Step 3 · Concise plain-text contract and hard gate

Translate Step 2's answers into checkable conditions (keeping first-use plain explanations for new terms) and clear all `[To confirm]` placeholders.
**This single plain-text message is the sole contract for both approval and verification**—no hidden “background contract.”

### Match depth to delivery scope

- **When executing (default concise contract, readable on one screen):**
  1. **One-line target**
  2. **Rules read and preserved checkpoints**: `<actual paths/specs read>` | intact downstream human checkpoints (e.g., a specialist skill's built-in selection/review gates)
  3. **Locked vs. open**:
     - **Key outcomes / failure conditions / checks** (hard bar; for engineering/data write `environment & input → action → evidence location → threshold or example → disallowed counterexample`; for non-quantifiable items state observable facts without inventing numbers)
     - **`[Open]` creative space**: explicitly leave layout, metaphors, pacing, and implementation details flexible when no single right answer exists. Leave subjective taste to human eyes on the deliverable (or sample below)—do not treat thumbnails or one fixed reference as objective aesthetic proof.
  4. **Risks and checkpoints (when applicable)**:
     - For data deletion, irreversible operations, permission changes, public publishing, or tightly coupled refactors, **explicitly list impact scope, rollback, and required human approval points** (and pair high-risk engineering with **rerunnable tests + independent read-only review**).
     - **Optional sample checkpoint (only for open-ended tasks without built-in downstream gates):** If a downstream skill already defines checkpoints, follow those directly without adding extra samples. Only when no built-in gate exists **and** both conditions hold—**high directional ambiguity** (no prior template / ≥2 diverging paths / subjective taste) **and** **expensive rework** (batch fan-out or tight coupling / heavy quota or runtime / hard to revert or requires human effort)—suggest pausing on one minimal representative sample (e.g., 1 core slide, homepage primary flow, or 2–3 batch outputs); otherwise default to delivering the full draft in one pass. Never force the pause if the user prefers going straight to full delivery.

- **When delivering a plan only (no execution):** Deliver the full step-by-step plan (`action`, `files/resources`, `expected result`, `check method`), verified rule sources, risks/rollback, and negative list, then stop.

### Hard gate

After presenting the contract, **stop and wait for explicit approval** (clear go-ahead such as “confirmed,” “go ahead,” or “start”).
- **Revision requests are not approval:** phrases like “change item X” or “swap this out” mean update the contract and ask for confirmation again on the affected items.
- On partial approval, keep settled items and ask only about remaining items blocking execution.
- If the direction changes later, reopen only the affected decisions and re-checks.

**Done when** explicit approval covers the contract and next action with zero `[To confirm]` items (or the full plan has been delivered for plan-only requests).

## Step 4 · Execute against the contract and verify with evidence

- Execute strictly within the approved contract and preserved checkpoints; optimize freely inside `[Open]` areas without violating hard bars or negative items. Stop on every declared downstream skill gate or approved sample checkpoint.
- **High-risk upgrade:** Pair data deletion, irreversible changes, cross-module refactors, or core logic edits with **rerunnable tests and independent read-only review**.
- **Positive verification:** Check each key outcome against actual output evidence.
- **Negative verification (safely isolated):** Check failure conditions and prohibitions via **isolated simulation, dry runs, or static inspection—never trigger irreversible or side-effecting prohibited actions in a real environment**.
- Inspect actual rendering for visual work, success and failure paths for flows, input-to-output lineage for data, and real effects/side effects for engineering.
- Mark every item **Pass / Fail / Unverified** with concrete evidence. Anything lacking evidence is marked **Unverified**; fix shortfalls within scope without lowering the bar.
- Report concisely as **what you wanted → what you can see now → key evidence and failures/unverified items**, plus the smallest next step if anything remains open.

**Done when** every outcome, preserved checkpoint, and negative check in the approved contract has a status and real evidence, with any failures or unverified items stated plainly.

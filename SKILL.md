---
name: pro-speak
description: >-
  Use only when explicitly invoked as pro-speak (or prospeak), or when the user explicitly asks to turn voice dictation or plain-language ideas into professional terms, fill gaps with plain-language follow-up questions, and produce a confirmed, executable plan.
  Applies to software engineering, UI and web design, visuals, PPT and HTML presentations, interaction design, data automation, and unfamiliar domains.
  Do not auto-trigger on routine concrete instructions.
---

# Pro-Speak

Turn rough notes or voice dictation into a professional understanding of the request, fill gaps in plain language, and produce an executable plan. Execute only after confirmation.

Reply in the user's language. In the analysis and plan, explain each technical term in everyday language in parentheses on first use. Keep follow-up questions entirely in plain language.

**Stay read-only until the user explicitly confirms.** Before then, do not modify files, delegate execution, or run operations with side effects.

## Trigger and scope

- Activate when the user asks to use `pro-speak` to review, organize, or do a task. Accept `prospeak` as a voice-dictation variant.
- Activate when the user explicitly asks to turn their ideas into professional terms and an executable plan and to clarify anything they missed.
- Routine instructions such as “make the button blue,” “build a homepage,” or “optimize this” do not activate the skill on their own.
- When citing, installing, evaluating, discussing, or editing this skill, treat its examples as examples.
- If the user asks only for a plan or specification, deliver the finalized plan and stop there.
- Honor explicit constraints, approved directions, and delivery formats. Reuse decisions the user already made.
- Follow the full alignment workflow by default. Skip Step 2 only if Step 1 finds no gaps that could change the outcome, scope, or risk.

## Step 1 · Read-only intake and initial professional plan

Inspect relevant materials, code, documents, examples, and evidence of failures as needed. Then account for the user's full input.

### 1. Load relevant terminology on demand

Read only the cards relevant to the task. For work across domains, identify what determines success first, then read any supporting cards.

| Problem | Read |
|---|---|
| Pages, imagery, branding, typography, or visual references | [UI and Web Visuals](references/ui-web-visual.md) |
| Presentation storytelling, PPT, HTML slides, or charts | [Presentations and Data](references/ppt-html-deck.md) |
| Flows, feedback, motion, or game feel | [Interaction Design](references/ux-interaction-feel.md) |
| Architecture, latency, concurrency, reliability, or job queues | [Engineering Systems](references/engineering-systems.md) |
| Data analysis, business rules for automation, specialized questions, or gaps in the other cards | [Cross-Domain 4-Column Method](references/general-domains.md) |

In unfamiliar domains, identify 4–8 terms practitioners use and map each to metrics, checkable parameters, and anti-patterns. Check project definitions and reliable sources first. Mark anything you cannot substantiate as unverified. Replace terms when a more precise concept fits. Show only terms that affect a decision or an acceptance check.

Unpack ambiguous descriptions of how something feels, then establish who does what, under which conditions, what feels wrong, and what visible change the user wants.

| User's words | Possible meanings | Check first |
|---|---|---|
| Premium | Credible, restrained, refined, or distinctive | Audience, brand examples, primary action |
| Smooth | Immediate response, continuous motion, or a natural ending | Input feedback, dropped frames, final position |
| Less messy | Hard to find the main point or unclear what to do next | First focal point, required fields, way back |
| Faster | Too much waiting or too many steps | Time per stage, number of actions, retries after failure |
| Professional | Credible evidence, precise wording, or consistent styling | Sources, terminology, layout inconsistencies |

### 2. Separate three kinds of information

- **Known facts** include key points from the user's own words, current behavior, existing evidence, and constraints on what may change.
- **Hypotheses to verify** include plausible inferences or causes and the observations that would distinguish them.
- **Gaps and open decisions** are missing or disputed details that could affect the outcome, scope, cost, or risk.

### 3. Present the initial professional understanding and plan

Match the depth to the user's input, with **no fixed line limit**. Cover every key point so the user can quickly check what you understood and see what still needs an answer.

- **One-line goal** stating the visible outcome.
- **Professional interpretation** organized by cause and effect, component, or sequence. Use precise terms with an everyday explanation in parentheses on first use.
- **Initial execution plan** with ordered steps. Where possible, give the action, files or resources, expected result, and verification method for each step. Mark unresolved details `[To confirm]` and leave them open.
- **Assumptions, negative list, and out-of-scope items** that distinguish explicit prohibitions, outcomes to avoid, and deferred work.
- **Gaps to clarify** listing details that could affect success and should inform Step 2.

Give units, counting rules, sample scope, and the basis for any numbers. If a baseline is missing, explain how to measure it. Use details from reference images, positive and negative examples, or side-by-side choices to express visual preferences.

**Done when** every key point maps back to the user's input, first-use terms are explained, each open gap is marked `[To confirm]`, and no writes have occurred.

## Step 2 · Plain-language batch follow-up questions

Use structured questioning to uncover overlooked needs, edge cases, failure paths, and decisions the user needs to make.

- **Use everyday language throughout.** Ask about a situation, an action, and what the user should see. For example, ask “If someone accidentally clicks Submit twice, should we count it once or tell them it was already submitted?”
- **Ask in one batch by default.** Group material questions about the outcome, scope, cost, or risk into one round, usually **2–5 questions**, so the user can answer in one voice reply. If the answers open a new material choice, ask **at most one additional round**.
- **Offer choices the user can act on.** Give two or three meaningfully different options per question. Put the recommendation first with a one-sentence reason, and allow a free-form answer. When priorities conflict, such as speed and accuracy, state the trade-off and recommend a choice.
- **Ask only what matters.** Resolve questions you can answer from context yourself. Suggest a default for low-risk, reversible details. Ask fewer questions when fewer are needed.
- **Adapt to the environment.** Prefer interactive choices or an approval card when available. In chat or a terminal, use clearly numbered choices.
- **Skip this step** if Step 1 finds no gaps that could change the outcome, scope, or risk. Proceed to the confirmation gate in Step 3.

**Done when** the user has explicitly answered or accepted a default for every open item that could affect the outcome, scope, or risk.

## Step 3 · Finalized professional plan and hard confirmation gate

- Translate every plain-language answer from Step 2 into precise professional terms and checkable conditions. Keep the first-use explanations in parentheses, integrate the answers into the initial plan, and resolve all `[To confirm]` placeholders.
- If no follow-up questions were needed and the initial plan has no open placeholders, reference the initial plan and add the acceptance mapping before asking for confirmation.
- Include these five sections in the finalized plan:
  1. **One-line goal**
  2. **Spec mapping table** using `| What you want to see | Approach and terms (with plain meanings) | How to verify |`
  3. **Step-by-step plan** in execution order, with the action, files or resources, expected result, and verification method for each step. Write key acceptance checks in this form:
     > With [environment and inputs], perform [action] and observe [metric] at [evidence location]. It passes when [threshold or example] is met and [counterexample] does not occur.
  4. **Risks, rollback, and approval points** covering the affected scope, how to revert, and where human approval is required for data deletion, irreversible operations, permission changes, or changes that tightly couple components.
  5. **Negative list and out-of-scope items** distinguishing explicit prohibitions, outcomes to avoid, and deferred work. State how to detect violations.

**Hard gate:** After presenting the finalized plan, stop and wait for the user's explicit response, such as “confirmed,” “go ahead,” or “change item X.” Execute only after explicit approval of the plan covering the next action.

- If approval is partial, keep settled decisions and ask only about remaining items that affect execution.
- If the direction changes later, reopen only the affected decisions and the conditions that need to be checked again.

**Done when** explicit approval covers the next action. If the user requested only a plan, finish by delivering it.

## Step 4 · Contract execution and verification

- Make the smallest reliable change within the approved plan and preserve adjacent behavior.
- **Positive verification:** Check every finalized specification and acceptance threshold.
- **Negative verification:** Actively try to trigger each prohibited outcome.
- Inspect actual rendering for visual work. Walk through success and failure paths for flows. Trace data outputs back to their inputs. Observe real outcomes and side effects for engineering work.
- Mark each check **Pass / Fail / Unverified** and cite actual evidence. Fix shortfalls within scope and verify again. Keep the original acceptance bar.
- Report concisely as **what you wanted → what you can see now → how to verify**. If anything is still undecided, state its concrete impact and the smallest next step.

**Done when** every finalized requirement and negative check has a verification status and corresponding evidence, and any unverified items and their potential impact are explicit.

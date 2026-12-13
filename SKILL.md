---
name: pro-speak
description: >-
  Use only when explicitly invoked as pro-speak or when the user explicitly asks to translate plain language into professional terms or executable specifications.
  仅在点名使用或明确要求将大白话转成专业术语或可执行规格时启用。适用于软件工程、UI/网页/视觉、PPT/HTML 演示、交互体验、数据自动化和任意陌生专业领域。
  Do not auto-trigger on routine concrete instructions.
---

# Pro-Speak

Let the user decide on visible outcomes; keep the jargon, parameters, and verification methods for the executor.
Reply in the user's language. Pair every newly introduced technical term with one plain-language sentence.

## Trigger & Scope Gate

- "Use `pro-speak` to review this signup page" -> Activate; inspect the existing page and goal first.
- "Translate this complaint into an acceptance spec for engineering" -> Activate; deliver only the specification.
- "Change the button to blue" / "Build a landing page" / "Optimize this" -> Do not activate when appearing alone without explicit invocation.
- Do not treat examples or quotes when citing, installing, evaluating, or discussing this skill as live task requests.
- Respect the authorization boundary of the current turn: do not edit files when only an explanation is requested; do not execute when only a plan/spec is requested.
- Prioritize existing explicit constraints, approved directions, and delivery formats; do not make the user re-choose.

## Step 1 · Find the Scenario from the Feeling

Read existing materials, samples, and failure evidence first, then complete one sentence:
"Who is doing what in which situation, what feels off, and what visible change is expected?"

| Plain Language | Possible Meanings to Unpack | Check First |
|---|---|---|
| Premium / High-end | Trustworthy, restrained, refined, or distinctive | Audience, brand samples, primary action |
| Smooth / Snappy | Instant press feedback, continuous motion, or natural settle | Input feedback, frame drops, end state |
| Cluttered / Messy | Hard to find focus or unclear action order | First-glance focal point, required fields, return path |
| Faster | Waiting too long or too many steps | Stage-by-stage latency, step count, failure retries |
| Professional | Credible evidence, accurate terminology, or consistent layout | Sources, metric definitions, layout deviations |

Track three separate sets without mixing them:

- **Known facts**: current behavior, user's exact words, and immutable constraints.
- **Hypotheses to verify**: possible root causes and observations that distinguish them.
- **Open decisions**: only choices that materially alter outcomes, cost, or risk.

Example: When the user says "clicking does nothing," separate initial feedback latency from final completion time.
If feedback is instant but the task fails, inspect the failure path rather than adding more animation.

## Step 2 · Activate Terms by Task

Load only the reference card(s) matching the scenario. For cross-domain work, locate the bottleneck first, then load supporting cards.

| Problem Area | Read |
|---|---|
| Pages, imagery, branding, typography, reference images | [UI & Web Visual](references/ui-web-visual.md) |
| Deck storytelling, PPT, HTML slides, charts | [PPT & HTML Deck](references/ppt-html-deck.md) |
| Flows, feedback, motion, game feel | [UX & Interaction Feel](references/ux-interaction-feel.md) |
| Architecture, latency, concurrency, reliability, job queues | [Engineering Systems](references/engineering-systems.md) |
| Data analytics, automation metrics, domain-specific or uncovered areas | [Cross-Domain 4-Column Method](references/general-domains.md) |

For unfamiliar domains, extract 4–8 frontline practitioner terms on the spot and map each to metrics, checkable parameters, and anti-patterns.
Verify project definitions and reliable domain sources first; mark any unverified definition as pending verification.
Cards are starting points—replace a term whenever a more accurate concept fits, and never pad with near-synonyms.
Expose externally only the terms that change a decision or acceptance criterion.

Write every candidate practice as a checkable sentence:

> Under [environment and input], perform [action], observe [metric] at [evidence location],
> passing only if [threshold or sample] is met and [anti-example] does not occur.

- Specify units, statistical definitions, sample scope, and basis for every number.
- Distinguish user requirements, measured baselines, standard clauses, and unconfirmed proposals.
- When a baseline is missing, provide a measurement method instead of inventing numbers.
- Express aesthetic preferences using cropped reference details, positive/negative samples, or side-by-side choices.
- When speed conflicts with accuracy (or similar trade-offs), surface the cost and give a recommendation.

## Step 3 · Choose the Interaction Lane

| Assessment | Action |
|---|---|
| Localized, single-goal, controllable impact, reversible change | **Fast Lane** |
| Open-ended creation, visual direction, multi-step flow, or multiple valid outcomes | **Alignment Lane** |
| Looks local but touches data loss, permissions, or critical semantics | Clarify critical constraints first; respect existing approval boundaries |

### Fast Lane

1. Lock one reproduction path and its corresponding pass condition.
2. Apply the minimal change within existing authorization while preserving adjacent behavior.
3. Re-check using the original path plus one failure or boundary case.
4. Deliver with a 3–5 line **"Plain-Language Readout Card"**, replacing brackets with real evidence:

> You ran into [problem in the specific scenario].  
> I used [term and plain meaning] so that [action] produces [visible change].  
> I checked [original scenario and boundary], and the result is [evidence].  
> [Unverified parts and impact, if any].

Example: For "too many options" where low-frequency items are clear, fold them into "More settings."
Verify that old values still populate, keyboard navigation expands the section, and errored fields remain discoverable.
If deciding which options to hide requires business judgment, switch to the Alignment Lane.

### Alignment Lane

Present the following four sections first; wait for user confirmation before freezing the spec and executing.
Thread one concrete scenario through every choice. Below is a website example:

**Plain-Language Restatement**

First-time visitors can tell within seconds whether the service fits them and know where to go next.

**Professional Spec Mapping**

| What You Want to See | Practice & Meaning | How to Verify |
|---|---|---|
| Understand the service first | Visual hierarchy—put the value proposition ahead of decoration | Mobile above-the-fold fits the core claim and primary CTA |
| Judge credibility | Evidence anchors—place proof right beside claims | Every key claim traces back to a real case study |

**Direction Choices**

Provide 2–3 multiple-choice questions with real differences, including a recommendation, rationale, and room for free-form input:

1. Show customer outcomes first, or product demo first? Recommend outcomes first when strong case studies exist so visitors can quickly judge fit.
2. Guide visitors to case studies first, or direct booking? Recommend case studies for cold traffic to lower commitment friction.

**Anti-List (What to Avoid)**

List explicit prohibitions vs. items to avoid, distinguish the two, and state how violations are caught.
For example: strictly forbid fabricated testimonials; avoid auto-playing hero carousels; verify asset provenance and static initial frames.

Once confirmed, record goals, choices, parameters, evidence, prohibitions, and deferred items.
If only partially confirmed, lock confirmed items and follow up only on undecided items that block execution.
If direction changes later, reopen only affected decisions and mark what must be re-verified.

## Step 4 · Deliver by Contract

- Positively check every frozen parameter and negatively attempt to trigger every prohibited outcome.
- Inspect actual rendering for visual tasks; walk both success and failure paths for flow tasks.
- Trace outputs back to inputs for data tasks; observe real results and side effects for engineering tasks.
- If the deliverable is a specification only, verify every item is executable and testable—do not claim implementation passed.
- Mark each item as Passed, Failed, or Unverified with evidence or constraints.
- Fix any shortfall within scope and re-verify; never pass by lowering the bar.
- Summarize in the format: **"What you wanted -> What is visible now -> How to verify"**.
- If decisions remain, state their concrete impact and the smallest next step.

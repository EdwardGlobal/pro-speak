**English** | [简体中文](README.zh-CN.md)

# Pro-Speak

> **Turn voice dictation and rough ideas into professional specifications and a plan you can approve before work starts.**

An Agent Skill for vibe coders, founders, designers, and builders who can describe the outcome they want in everyday language.

---

## Why Pro-Speak?

A long voice note can mix goals, examples, and things you want to avoid. Phrases like “make it feel more premium” or “the button feels slow” can also mean several different things. Pro-Speak gives you a chance to check what the agent heard and fill in decisions before it acts.

- **Professional understanding and an initial plan**: The agent covers the details you gave it without a fixed line limit. It loads domain reference cards as needed, explains technical terms in everyday language on first use, and flags open decisions.
- **Plain-language follow-up**: The agent groups the questions that affect the result so you can answer in one reply, including by voice.
- **A plan you confirm before execution**: The agent turns your answers into specifications and concrete acceptance checks. It stays read-only until you approve the plan.

Pro-Speak activates only when you name `pro-speak` (or `prospeak`) or explicitly ask for this workflow.

---

## How It Works

1. **Review the request and draft a plan.** Read the relevant material, separate facts from hypotheses and open decisions, and show the initial plan in enough detail to cover the request.
2. **Fill gaps in plain language.** If consequential decisions are open, expect a batch of usually 2–5 questions with the recommended option first and a short reason. A new material choice can prompt one additional round. This step is skipped when the plan has no gaps that affect the outcome, scope, or risk.
3. **Confirm the finalized plan.** Review the goal, what will count as success, the steps, risks and rollback, and what to avoid or leave out. The agent waits for explicit approval before making changes. If you request a plan only, delivery ends here.
4. **Execute and verify.** The agent checks that the approved outcomes occur and actively tests for prohibited outcomes. It reports pass, fail, or unverified with evidence for each check.

---

## Use Cases & Example Prompts

### 1. Website / UI / PPT Visual Direction

- **What you might normally say**: *“Build me a clean, high-end product homepage that feels credible.”*
- **With `pro-speak`**:
  > *“Use `pro-speak` to plan this homepage. First-time visitors should immediately understand what we do. I want the page to feel restrained and credible.”*
- **What you get**: An initial plan covering **visual hierarchy** (what visitors notice first) and **evidence anchors** (proof placed next to a claim). The agent asks about any open choices and waits for you to approve the final plan before editing.

### 2. Fixing Sluggish Interactions

- **What you might normally say**: *“The like and save buttons feel laggy every time I click them.”*
- **With `pro-speak`**:
  > *“Use `pro-speak` to check why this save button feels slow and plan a fix.”*
- **What you get**: A read-only look at how soon the button responds and when the save finishes. The plan can specify what you see during a save and after a failed attempt. After approval, the agent checks both paths and gives you the evidence.

### 3. Entering an Unfamiliar Industry (Cross-Domain 4-Column Method)

- **With `pro-speak`**:
  > *“Use `pro-speak` to design a quoting and sampling dashboard for an export factory. The boss wants to spot delayed orders and low-margin jobs early.”*
- **What you get**: Practitioner terms such as **sample lead time** (how long a sample takes from request to completion), mapped to checkable definitions and common errors. The agent asks which definitions or thresholds you need to decide.

### 4. Spec-Only Handoff for Engineering or Another Agent

- **With `pro-speak`**:
  > *“Use `pro-speak` to turn these requirements into an engineering acceptance spec. I only need the plan.”*
- **What you get**: A plan with testable conditions covering the environment, inputs, observation points, thresholds, and counterexamples.

---

## Installation

### Option 1: Copy & Paste to Your AI Agent (Recommended)

Copy one of the prompts below and send it directly to your AI Agent (Antigravity, Codex, Claude Code, Cursor, etc.):

**Install English Version (Default):**

```text
Please install the pro-speak skill from https://github.com/EdwardGlobal/pro-speak (using the root SKILL.md and references/ folder) into my agent skills directory and enable it.
```

**Install Simplified Chinese Version (`zh-CN/`):**

```text
Please install the Chinese version of the pro-speak skill from https://github.com/EdwardGlobal/pro-speak (using the zh-CN/SKILL.md and zh-CN/references/ folder) into my agent skills directory and enable it.
```

### Option 2: CLI Installation

**English Version (Default Root):**

```bash
npx skills add EdwardGlobal/pro-speak
```

Or install into your personal skills directory:

```bash
python install-personal-skill.py --repo EdwardGlobal/pro-speak
```

**Simplified Chinese Version (`zh-CN/`):**

```bash
npx skills add EdwardGlobal/pro-speak --path zh-CN
```

Or with `install-personal-skill.py`:

```bash
python install-personal-skill.py --repo EdwardGlobal/pro-speak --path zh-CN
```

---

## Repository Structure

```text
pro-speak/
├── SKILL.md                      # English Skill (default)
├── references/                   # English domain reference cards
│   ├── ui-web-visual.md
│   ├── ppt-html-deck.md
│   ├── ux-interaction-feel.md
│   ├── engineering-systems.md
│   └── general-domains.md
├── zh-CN/                        # Simplified Chinese Skill
│   ├── SKILL.md
│   └── references/
│       └── ...
├── README.md                     # English documentation
├── README.zh-CN.md               # Chinese documentation
└── LICENSE                       # MIT License
```

---

## Companion Skill

Pair **`pro-speak`** (upstream alignment & specification) with **[`vibe-proof`](https://github.com/EdwardGlobal/vibe-proof)** (plain-language statecharts, feature maps, anti-false-green empirical verification, and 10x–100x evidence-based optimization).

---

## License

[MIT](LICENSE)

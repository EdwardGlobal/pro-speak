**English** | [简体中文](README.zh-CN.md)

# Pro-Speak

> **Translate plain-language feelings into professional terminology and executable specifications—for any domain.**

An Agent Skill designed for vibe coders, founders, designers, and builders who know *what* feels off or *what* outcome they want, without knowing the industry jargon to steer AI accurately.

---

## Why Pro-Speak?

When you tell an AI *"make this page look more premium and less messy"* or *"the button feels laggy,"* plain adjectives hide unspoken defaults. Without shared terminology, AI fills in the blanks with generic templates, neon gradients, or surface-level tweaks.

Unlike static glossaries limited to UI or game feel, **Pro-Speak**:
- **Covers any domain** via on-demand reference cards (UI/Web, PPT/HTML Decks, UX/Interaction, Engineering Systems) plus a **Cross-Domain 4-Column Method** that extracts 4–8 practitioner terms on the spot for unfamiliar industries (e.g., manufacturing, finance, healthcare, operations).
- **Translates both ways**: turns your plain words into verifiable engineering/design specs, and explains every technical term back to you in one everyday sentence.
- **Zero-noise explicit trigger**: only activates when you explicitly invoke `pro-speak` or ask to translate plain language into professional specs—never interrupts routine tasks.

---

## How It Works

1. **Find the Scenario**: Unpacks subjective words (*"premium"*, *"snappy"*, *"cluttered"*) into known facts, hypotheses, and open decisions.
2. **Activate Domain Terms**: Loads only the matching reference card (or extracts 4–8 frontline terms for unfamiliar domains) and writes checkable acceptance criteria.
3. **Choose the Interaction Lane**:
   - **Fast Lane** *(local, reversible fixes)*: Fixes the issue within scope, verifies the boundary case, and delivers a 3–5 line **Plain-Language Readout Card**.
   - **Alignment Lane** *(open-ended creation, visual direction, multi-step flows)*: Presents a Plain-Language Restatement, Spec Mapping Table, 2–3 Direction Choices, and an Anti-List for your approval **before** writing code.
4. **Deliver by Contract**: Verifies every frozen parameter and actively tests against the Anti-List.

---

## Use Cases & Example Prompts

### 1. Website / UI / PPT Visual Direction *(Alignment Lane)*
- **What you might normally say**: *"Build me a clean, high-end product homepage—don't make it look like a cheap AI template."*
- **With `pro-speak`**:
  > *"Use `pro-speak` to plan this homepage: first-time visitors should immediately understand what we do, and the vibe should feel restrained and credible rather than like a generic AI template."*
- **What you get**: Instead of blindly generating dark-mode neon cards, the agent unpacks *"clean & credible"* into **Visual Hierarchy**, **Whitespace Ratio**, **Type Scale**, **Evidence Anchors**, and an **Anti-Slop Checklist**, then gives you 2–3 plain-language choices and an Anti-List to approve before coding.

### 2. Fixing Sluggish Interactions *(Fast Lane)*
- **What you might normally say**: *"The like and save buttons feel laggy every time I click them."*
- **With `pro-speak`**:
  > *"Use `pro-speak` to check why this save button feels slow and fix it."*
- **What you get**: The agent distinguishes initial feedback from API completion, applies **Optimistic UI** and **Pending State** safeguards, tests both normal and offline-rollback paths, and returns a 4-line Plain-Language Readout Card explaining what changed and how it was verified.

### 3. Entering an Unfamiliar Industry *(Cross-Domain 4-Column Method)*
- **What you might normally say**: *"I need a dashboard for a factory's quoting and sampling process, but I don't know the standard metrics."*
- **With `pro-speak`**:
  > *"Use `pro-speak` to design a quoting and sampling dashboard for an export factory. I only know the boss wants to spot delayed orders and low-margin jobs early."*
- **What you get**: On-the-spot extraction of practitioner terms (e.g., *On-Time Delivery (OTD)*, *Sample Lead Time*, *Gross Margin Threshold*, *Exception Attribution*), each mapped to checkable parameters and anti-patterns.

### 4. Spec-Only Handoff for Engineering or Another Agent
- **What you might normally say**: *"Write down what I want so a developer can build and test it without guessing."*
- **With `pro-speak`**:
  > *"Don't edit code yet—use `pro-speak` to translate my requirements into an engineering acceptance spec: ..."*
- **What you get**: Testable, falsifiable acceptance criteria with environment, inputs, observation points, thresholds, and negative examples.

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

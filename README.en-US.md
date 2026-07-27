<div align="center">

# Liangxi-skills

> Organizing publicly visible tweets, trade reviews, and expression habits into a directly callable trading Skill.

[![Claude Code Skill](https://img.shields.io/badge/Claude%20Code-Skill-blueviolet)](https://claude.ai/code)
[![Codex](https://img.shields.io/badge/Codex-Compatible-green)](https://github.com/openai)
[![Language](https://img.shields.io/badge/Language-CN-red)](#)

<br>

This is a Skill repository organized around the style of trader **Liangxi**.<br>
The goal is not "tone mimicry," but to take the consistently extractable elements from public materials—**trading frameworks, structural preferences, risk habits, and expression styles**—and turn them into a reusable Skill.

[Installation](#installation) · [Usage](#usage) · [Contents](#contents) · [Source Description](#source-description)

</div>

---

## Project Description

The current repository contains one trading Skill:

- `liangxi-trader`

It is suitable for the following scenarios:

- Analyzing BTC / ETH / Gold / Silver structures in "Liangxi" style.
- Rewriting ordinary market views into more direct, professional trader-like Chinese expressions.
- Outputting trading plans based on his logic, rather than just providing directional judgments.
- Extracting "when to trade, when to wait, and when to admit a wrong call" from public posts.

The focus of this Skill is not persona roleplay, but rather these four layers:

1. Trading Profile
2. Structural Playbook
3. Risk Model
4. Communication Style

---

## Installation

### Codex

Clone the repository to `~/.codex/skills/`:

```bash
git clone https://github.com/1sh1ro/liangxi-skills.git ~/.codex/skills/liangxi-skills
```

Or copy only the Skill directory:

```bash
mkdir -p ~/.codex/skills
cp -R liangxi-trader ~/.codex/skills/
```

### Claude Code

If using in Claude Code, place it in the project root or global skills directory:

```bash
mkdir -p .claude/skills
git clone https://github.com/1sh1ro/liangxi-skills.git .claude/skills/liangxi-skills
```

---

## Usage

Call it directly as a trading style Skill. For example:

```text
Analyze this BTC structure in Liangxi's style.
```

```text
Rewrite my long view into the kind of tweet Liangxi would post.
```

```text
Give me a Gold trading plan using Liangxi's method.
```

```text
If Liangxi were trading this ETH section, what confirmation would he wait for, and where would he avoid chasing?
```

Suggested output scenarios:

- Market analysis
- Trading plans
- Risk warnings
- Tweet rewriting
- View compression

---

## Contents

The `liangxi-trader` Skill currently consists of the following files:

### 1. Skill Entry Point

- `liangxi-trader/SKILL.md`

Defines trigger scenarios, core rules, output formats, and usage methods.

### 2. Trading Profile

- `liangxi-trader/references/trading-profile.md`

Summarizes elements that consistently appear in public materials:

- Market focus areas
- Structural preferences
- Indicator usage
- Execution style
- Typical judgment logic

### 3. Structural Playbook

- `liangxi-trader/references/setup-playbook.md`

Includes:

- Fakeout reversals
- True breakout continuations
- Range accumulation / distribution
- Double inside bars / Compression breakouts
- Riding the first leg before considering a reversal
- Macro events + Chart resonance
- Whale / News speed-gap following

### 4. Risk Model

- `liangxi-trader/references/risk-model.md`

Includes:

- Position sizing differences between Major and Altcoins
- Leverage habits
- No-trade conditions
- Definition of "Confirmation"
- Definition of "Invalidation"

### 5. Public Trade History Extraction

- `liangxi-trader/references/public-trade-history.md`

Retains only publicly visible, self-reported traceable trade/review materials; unverifiable content is not treated as fact.

### 6. Style Guide

- `liangxi-trader/references/style-guide.md`

Used to constrain the output tone, avoiding "research report style" or "AI platitudes."

### 7. Source Summary

- `liangxi-trader/references/source-posts.md`

Records the public indexed materials this Skill is primarily based on.

---

## Source Description

This Skill is organized based on publicly accessible web index content and does not include private chat logs or trading backend data.

The primary public sources used include:

- `r.jina.ai` mirror scrapes of public X pages
- Public index pages from `x-sou.com`
- A small number of third-party public retellings (used only as low-confidence supplements)

Important Notes:

- This repository uses `@WallStreet0Name` as the "best effort" public source for the Liangxi persona.
- This is an induction based on public materials, not an identity verification.
- Some trading records are based on public self-reports or reviews and are not equivalent to exchange account statements.

Therefore, this Skill is best suited for:

- Studying trading frameworks
- Reusing expression styles
- Extracting structural playbooks

It is NOT suitable for:

- Identity verification
- Proof of earnings
- Proof of actual holdings

---

## Design Principles

The goal of this repository is not to make a "talking toy" that sounds like him, but to create a practical trading Skill.

The content is retained based on three principles:

1. Must be stably reusable.
2. Must support trading decision expression.
3. Must be explainable by public sources.

Content that has been removed is equally clear:

- Original scraping scripts
- Temporary cache data
- Procedural files that do not aid final usage

---

## Future Expansion Directions

If further expanded, this repository could add:

- Fixed analysis templates for BTC / ETH / Gold.
- Finer layering of tweet corpora.
- "Liangxi-style expression templates" for different market states.
- More cross-verification from public sources.

---

## Directory Structure

```text
liangxi-skills/
└── liangxi-trader/
    ├── SKILL.md
    └── references/
        ├── trading-profile.md
        ├── setup-playbook.md
        ├── risk-model.md
        ├── public-trade-history.md
        ├── source-posts.md
        └── style-guide.md
```

---

## Disclaimer

This repository is intended solely for:

- Organization of public information
- Extraction of styles and trading methods
- AI Skill construction

It does NOT constitute:

- Investment advice
- Identity verification
- Guarantee of returns

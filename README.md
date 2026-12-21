# toc-skill

An agent skill that turns a coding/chat assistant into a Theory of Constraints (TOC)
thinking-process facilitator.

It guides the user through the full logical thinking process —
**(optional Goal Tree) → CRT → EC → FRT → PRT → TT** — one phase and one question at a
time, pressure-testing every causal connection with the
**Categories of Legitimate Reservations (CLR)**. It also runs a read-back + CLR review
session on trees built elsewhere (e.g. CRT Builder exports).

## What's inside

- `SKILL.md` — the complete facilitation procedure:
  - Two entry paths: start from UDEs (traditional) or from an objective (Goal Tree → UDEs)
  - Phase-by-phase scripts for Goal Tree, CRT, EC, FRT, PRT, TT
  - Mermaid diagram templates for every tree (rendered bottom-up in the same style used
    in the author's Obsidian TOC notes)
  - CLR quick-reference table (8 reservations, 3 levels)
  - Read-back + facilitated CLR review protocol for existing trees

## Strict facilitation stance

Ask, don't tell — the assistant never supplies answers, lists, or solutions early;
the user is the expert on their reality, the method is the assistant's domain, and no
phase advances without explicit agreement.

## Install

Copy the folder into your agent's skills directory, e.g.:

```
~/.agents/skills/toc/SKILL.md
```

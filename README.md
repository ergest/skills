# skills

Ergest's personal agent skills — one repository, one folder per skill. Each folder
contains a `SKILL.md` (frontmatter `name` + `description`, then the procedure the
agent follows).

Install by copying a skill's folder into your agent's skills directory, e.g.:

```
~/.agents/skills/<skill>/SKILL.md
```

## Skills

| Skill | What it does |
|-------|--------------|
| [`toc/`](toc/) | Theory of Constraints thinking-process facilitator: (Goal Tree) → CRT → EC → FRT → PRT → TT, one question at a time, with Categories of Legitimate Reservations and mermaid templates for every tree. Also reviews tree exports (read-back + CLR review). |

## Conventions

- One folder per skill; the folder name matches the frontmatter `name`.
- Diagrams are mermaid, in the same style used in the author's Obsidian notes
  (necessity trees bottom-up `flowchart BT`, clouds `flowchart RL`).
- Keep skills lean: procedure, probes, and templates only — no background essays.

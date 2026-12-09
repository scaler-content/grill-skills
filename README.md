# Grill skills

Four skills that make a coding agent ask questions about a plan before it builds anything. You answer each question and decide. Used with Codex in the course's Class 6.

| Skill | What it does |
|---|---|
| `grilling` | Asks about a plan, decision or idea, a round of questions at a time, until every choice has an answer |
| `grill-me` | Asks about a plan or design until it is clear, when you call it by name |
| `grill-with-docs` | The same, and it writes the decisions and the project's terms into docs as it goes |
| `domain-modeling` | Keeps the project's terms and decision records (`CONTEXT.md` and ADRs) |

## Install

Run this in a terminal (on Windows, in Windows PowerShell).

```bash
npx skills@1.10.1 add scaler-content/grill-skills
```

Choose all four skills, **Global** scope, and Codex in the list of agents. Then quit the ChatGPT app completely and open it again, because Codex looks for skills only when it starts. In Codex, type `$grill` to see them.

These skills are instructions the agent follows with your permissions. Read a skill before you install it.

## Licence

MIT. See [LICENSE](./LICENSE).

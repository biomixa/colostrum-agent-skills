# colostrum-agent-skills

Two small [Agent Skills](https://agentskills.io) (SKILL.md format) for Claude Code, Codex and other assistants that load skill folders:

| Skill | What it does |
|---|---|
| [`colostrum-label-check`](colostrum-label-check/SKILL.md) | Reads a colostrum supplement label and returns a checklist: grams, IgG per serving, cost per gram of IgG, which claims to verify, questions for the seller |
| [`colostrum-serving-math`](colostrum-serving-math/SKILL.md) | Scoops/teaspoons to grams, days per jar, cost per serving and per day |

Both skills stay factual: no treatment claims, no brand rankings, sources are real PubMed records.

## Install

Copy a skill folder into your agent's skills directory, for example:

```bash
git clone https://github.com/biomixa/colostrum-agent-skills
cp -r colostrum-agent-skills/colostrum-label-check ~/.claude/skills/
```

## About

Maintained by BIOMIXA, a small grass-fed bovine colostrum brand from Irvine, California ([biomixa.com](https://biomixa.com/)).
Issues and pull requests are welcome.

These statements have not been evaluated by the Food and Drug Administration. This content is not intended to diagnose,
treat, cure, or prevent any disease. Not medical advice.

License: MIT

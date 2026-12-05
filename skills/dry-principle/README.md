# DRY, WET, and AHA Skill

A coding skill that applies DRY to shared knowledge--not repeated syntax--while avoiding premature abstractions and inappropriate reuse across domain boundaries.

It encourages:

- DRY for stable, shared knowledge
- WET when reuse is uncertain
- AHA to avoid hasty abstractions
- Explicit consideration of domain boundaries and coupling
- Careful extraction into separately owned components

## Activation

Ask Copilot to use the skill explicitly:

```text
Use the dry-principle skill to review this change.
```

For automatic repository use, copy `SKILL.md` into:

```text
.github/skills/dry-principle/SKILL.md
```

You can also add this to `.github/copilot-instructions.md`:

```md
Apply `.github/skills/dry-principle/SKILL.md` when reviewing duplication or proposing abstractions. Do not extract cross-domain abstractions merely to reduce repeated code.
```
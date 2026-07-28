# Generate IDHub MR — Claude Skill

A Claude Code skill for generating and editing **IDHub MR Language** (Mapping Rule DSL) files for the IDHub Provisioning Pipeline (PVP).

## Installation

1. Download [`generate-mr.skill`](./generate-mr.skill)
2. Place it in your Claude Code skills directory (typically `~/.claude/skills/`)
3. The skill activates automatically when you ask Claude to generate or edit MR code

## What It Does

Triggers when you:
- Ask Claude to "generate MR", "write MR", "create MR", or "write a mapping rule"
- Describe a mapping scenario (e.g. "map OneRoster fields to IDHub attributes", "assign AD OU based on employee type")
- Ask for a username policy, correlation rule, ingestion rule, policy rule, or publication rule
- Show existing MR code and want it modified, reviewed, or explained

## Contents

```
generate-mr/
├── SKILL.md                     # Core skill — MR syntax, built-ins, patterns, templates
└── references/
    ├── builtins.md              # Full reference for MR built-in functions
    ├── patterns.md              # Common MR patterns by use case
    └── debugging-pvp-logs.md    # Triaging pvp.log (PVP run logs) for failure root causes
```

## Quick Reference

| Need | Location |
|------|----------|
| MR file structure and `let` syntax | `SKILL.md` § File Structure |
| Single-valued vs multi-valued built-ins | `SKILL.md` § Built-ins |
| `when` vs `if` expressions | `SKILL.md` § Control Flow |
| Policy pseudo-attributes (`@ou`, `@activationOffset`, etc.) | `SKILL.md` § Policy Attributes |
| Full built-in function reference | `references/builtins.md` |
| Common patterns by use case | `references/patterns.md` |

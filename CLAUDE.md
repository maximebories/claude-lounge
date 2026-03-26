# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

`claude-lounge` is a Claude Code plugin packaged as a local marketplace. It provides a `brainstorming` skill that guides Claude through early-stage project ideation, from scattered ideas to a structured PRD.

## Project Structure

```
claude-lounge/
├── .claude-plugin/
│   └── marketplace.json        # Marketplace manifest (declares this repo as a plugin source)
├── plugin/
│   ├── .claude-plugin/
│   │   └── plugin.json         # Plugin manifest (name, version, author)
│   └── skills/
│       └── brainstorming/
│           └── SKILL.md        # The brainstorming skill prompt
└── docs/
    ├── capabilities.md         # Reference: Claude Code capabilities for brainstorming/PRD work
    └── brainstorming-guide.md  # Narrative version of the skill (human-readable)
```

**Marketplace layer** (`.claude-plugin/marketplace.json`): Declares `claude-lounge` as a marketplace containing one plugin. The `source` field points to `./plugin`.

**Plugin layer** (`plugin/.claude-plugin/plugin.json`): The actual plugin that gets installed. Skills inside `plugin/skills/` are auto-discovered by Claude Code.

**Skill** (`plugin/skills/brainstorming/SKILL.md`): YAML frontmatter (`name`, `description`, `version`) + markdown body. The `description` field contains trigger phrases that determine when Claude Code activates the skill. The body uses imperative form, not second person.

## Installation

```
/plugin marketplace add /Users/maxime/Developer/claude-lounge
/plugin install claude-lounge@claude-lounge
```

For development/testing without permanent install:
```bash
claude --plugin-dir /Users/maxime/Developer/claude-lounge/plugin
```

## Editing the Skill

The skill lives in `plugin/skills/brainstorming/SKILL.md`. Key constraints:

- **Frontmatter `description`** must use third person and include trigger phrases ("This skill should be used when the user asks to...")
- **Body** must use imperative/infinitive form ("Detect the stage", not "You should detect the stage")
- **Target length**: 1,500-2,000 words (currently ~1,700). Move detailed content to `references/` subdirectory if it grows beyond 5,000 words
- Changes require reinstalling the plugin or restarting Claude Code with `--plugin-dir` to take effect

## Docs

`docs/capabilities.md` and `docs/brainstorming-guide.md` are reference documents, not part of the plugin. They exist for human consumption and as source material for the skill. Edits to these files do not affect plugin behavior.

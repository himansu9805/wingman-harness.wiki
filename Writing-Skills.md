# Writing Skills

A skill is a set of written instructions for one kind of task, such as writing a haiku or drafting a commit message. Skills keep the system prompt small: the agent sees only a one-line description of each skill, and loads the full instructions when a task needs them.

Skills are instructions, not abilities. To give the agent a new ability, add a tool or an [MCP server](MCP-Servers).

## Where skills live

Each skill is a folder under `skills/` (in `WINGMAN_HOME`, the repository root by default) containing a `SKILL.md`:

```text
skills/
├── commit-message/
│   └── SKILL.md
└── haiku-writer/
    └── SKILL.md
```

Skills are discovered at startup. Restart after adding or changing one.

## Format

`SKILL.md` starts with YAML frontmatter, followed by the instructions in Markdown:

```markdown
---
name: haiku-writer
description: Write a haiku about a given topic, following strict 5-7-5 syllable form and traditional imagery conventions. Use when the user asks for a haiku or short-form nature poem.
---

# Haiku Writer

Write a haiku about the given topic following these rules:

1. Three lines, 5-7-5 syllable structure. Count syllables carefully.
2. Prefer concrete, sensory imagery over abstract statements.
...
```

| Field | Required | Purpose |
| --- | --- | --- |
| `name` | Yes | The id the agent passes to `load_skill`. Use lowercase with hyphens. |
| `description` | Yes | What the agent sees up front. Decides whether the skill gets used. |

Files missing either field are skipped with a warning.

## How it works

1. The system prompt lists every skill's `name` and `description`.
2. When a request matches, the agent calls `load_skill` with the name.
3. The tool returns the Markdown body, and the agent follows it.

The CLI shows 📘 and the API sends a `skill` event when a skill is loaded.

## Writing a good skill

- **Make the description specific.** Say what the skill does and when to use it: "Use when the user asks for…". A vague description means the skill is never loaded, or loaded for the wrong tasks.
- **Write for small models.** Short numbered rules, one idea per line, and explicit do/don't pairs work best.
- **Show the output.** A worked example of good output is often clearer than rules.
- **Keep it focused.** One skill per kind of task. Split a skill that covers several.

## Testing a skill

Start the CLI and make a request that should match. Check that 📘 appears with your skill's name before the reply. If it doesn't, make the description more specific.

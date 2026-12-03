# Docs Updater

With Docs Updater, a coding agent updates project documentation as part of a code change. The agent writes English documentation in ASD-STE100 Simplified Technical English. For other languages, it applies the same principles in the language of the document.

## Install the skill

The installer requires Node.js and npm. Run the command from the project where you want to use the skill.

```sh
npx skills add alexandreteles/docs_updater --skill docs-updater --agent codex claude-code
```

To install from a local copy, replace `/path/to/docs_updater` with the path to that copy.

```sh
npx skills add "/path/to/docs_updater" --skill docs-updater --agent codex claude-code
```

To use the skill across projects, add `--global` to either command. For more options, see the [Skills CLI guide](https://github.com/vercel-labs/skills/blob/main/docs/commands.md).

### Manual installation

Copy the complete `skills/docs-updater` folder to the destination for your agent. Both paths start at the root of the project where you want to use the skill.

| Agent | Destination |
| --- | --- |
| Codex | `.agents/skills/docs-updater/` |
| Claude Code | `.claude/skills/docs-updater/` |

## Use the skill

The agent can select this skill automatically. For example, ask it to change the default timeout to 30 seconds. The agent updates any command help, guide, or example that gives the old default.

To select the skill yourself, start your request with `$docs-updater` in Codex or `/docs-updater` in Claude Code. See the [skill instructions](skills/docs-updater/SKILL.md).

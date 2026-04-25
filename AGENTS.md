# agent-skills

A collection of custom agent skills. Each skill is a top-level folder containing a `SKILL.md` and supporting files.

## Installation

### For OpenCode

Clone this repo and run `opencode` from within it. Skills in `.opencode/skills/` are discovered automatically — you'll need to symlink or copy individual skills there:

```sh
mkdir -p .opencode/skills
ln -s "$(pwd)/cite-sources" .opencode/skills/cite-sources
```

Or copy: `cp -r cite-sources .opencode/skills/`

### For Claude Code

Copy skills into `~/.claude/skills/`:

```sh
cp -r cite-sources ~/.claude/skills/
```

### For any other agent

Copy or symlink the skill folder into your agent's skills directory.

## Skills

- **cite-sources** — Annotates responses with Perplexity-style inline citations and a verifiable source list. Auto-triggers on research and fact-checking requests.

## Creating new skills

1. Create a folder at the repo root: `<skill-name>/`
2. Add a `SKILL.md` with YAML frontmatter (`name`, `description` required)
3. Write the skill instructions in markdown
4. Optionally include a `README.md` for human-readable docs

Skills are agent-agnostic. The `SKILL.md` frontmatter uses only `name`, `description`, and `license` (all cross-compatible). Check your agent's docs for supported paths and frontmatter fields:

- [OpenCode Agent Skills](https://opencode.ai/docs/skills/)
- [Claude Code Skills](https://docs.anthropic.com/en/docs/claude-code/skills)

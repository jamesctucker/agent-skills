# agent-skills

A collection of custom agent skills that work across OpenCode, Claude Code, Codex, and other agents supporting `SKILL.md` skills.

## Skills

### cite-sources

Annotates responses with Perplexity-style inline citations and a verifiable source list. Every factual claim gets a numbered citation like [1], [2], with sources listed at the end.

[Full docs →](cite-sources/README.md)

## Quick install

```sh
# Clone
git clone https://github.com/your-org/agent-skills.git
cd agent-skills

# Link a skill for OpenCode
mkdir -p .opencode/skills
ln -s "$(pwd)/cite-sources" .opencode/skills/cite-sources

# Or copy for Claude Code
cp -r cite-sources ~/.claude/skills/
```

## License

MIT — see [LICENSE](LICENSE)

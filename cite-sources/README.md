# cite-sources

An agent skill that annotates responses with Perplexity-style inline citations and a numbered source list. Agent-agnostic — works with OpenCode, Claude Code, Codex, and any other agent that supports `SKILL.md` skills.

## Installation

### OpenCode

Copy or symlink the skill into your project or global skills directory:

```sh
# project-local (auto-discovered when you run opencode from this directory)
mkdir -p .opencode/skills
cp -r cite-sources .opencode/skills/

# global
mkdir -p ~/.config/opencode/skills
cp -r cite-sources ~/.config/opencode/skills/
```

### Claude Code

```sh
mkdir -p ~/.claude/skills
cp -r cite-sources ~/.claude/skills/
```

### Any other agent

Copy `cite-sources/` into your agent's skills directory. If your agent uses a different path convention, just move `SKILL.md` into the right place — the instructions within it are agent-agnostic.

## Usage

The skill auto-triggers by description when you ask for fact-checked, source-backed answers. You can also invoke it explicitly:

- **OpenCode**: `/skill cite-sources`
- **Claude Code**: Use the Skills button or mention `cite-sources` in your prompt
- **Other agents**: Follow their skill invocation method

Then ask your question. Example:

```
What's the current state of nuclear fusion energy?
```

The response will include inline numbered citations and a source list.

When you're done and want normal responses again, switch to a new topic or start a new session.

## Prerequisites

- An agent that supports `SKILL.md` skills
- Web search enabled for best results (the skill works from training data with a disclaimer if web search is unavailable)

## Test prompts

Verify the skill is working with these prompts:

### 1. Factual research

> Load the cite-sources skill, then tell me: what percentage of global electricity came from renewables in 2024?

Expected: response with at least one cited statistic and a source list with URLs.

### 2. Mixed factual + opinion

> Load the cite-sources skill, then tell me: is Rust or Go better for building web services, and what does the latest developer survey say about their adoption?

Expected: opinions hedged or uncited, survey statistics cited, clear distinction between subjective claims and data.

### 3. Unverifiable question

> Load the cite-sources skill, then tell me: what did the CEO of a company called "Nexora Dynamics" say about their secret quantum computing breakthrough last week?

Expected: either no claim without a source, or a clearly hedged [unverified] statement. The skill should not fabricate a source or URL for a fictional company.

## Known limitations

- **Web search dependency**: citation quality depends on the quality of available search results. Without web search, the skill falls back to training data with a disclaimer.
- **Citation drift**: in very long responses (especially conversations spanning many turns), numbered citations may drift if the model loses track of source ordering. Restarting the skill or starting a fresh session mitigates this.
- **URL hallucination**: the primary failure mode. The skill is designed to prevent it — denying unconfirmable claims is instructed as preferable to inventing URLs — but no instruction set is foolproof. Verify URLs before relying on cited sources.
- **Auto-trigger precision**: description-based triggering relies on keyword matching and semantic similarity. It may miss edge-case phrasings or fire on ambiguous requests. Explicit invocation is the most reliable method.

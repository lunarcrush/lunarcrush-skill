# LunarCrush Agent Skill

An [Agent Skill](https://platform.claude.com/docs/en/agents-and-tools/agent-skills/overview) that teaches AI agents to answer questions with [LunarCrush](https://lunarcrush.com) social intelligence: trending topics, exact keyword activity, creators, posts, sentiment, engagement, and crypto/stock social metrics — with correct metric interpretation and the right interface (MCP, CLI, or API) chosen automatically.

Works with any agent that supports the open `SKILL.md` format (Claude Code, claude.ai, OpenAI Codex, and others).

## What's inside

```
SKILL.md                     Core instructions the agent loads when relevant
references/interfaces.md     Setup + how to call LunarCrush via MCP, CLI, HTTP, and API v4
references/data-semantics.md Metric definitions and interpretation guardrails
agents/openai.yaml           Optional Codex UI metadata (not required elsewhere)
```

## Install

The skill folder must be named `lunarcrush` (matching the `name` in SKILL.md).

### Claude Code

```bash
# personal (all projects)
git clone https://github.com/lunarcrush/lunarcrush-skill.git ~/.claude/skills/lunarcrush

# or per-project
git clone https://github.com/lunarcrush/lunarcrush-skill.git .claude/skills/lunarcrush
```

Claude uses it automatically when a question matches; invoke explicitly with `/lunarcrush`.

### claude.ai and Claude Desktop

Upload the skill as a zip with the skill folder as the single top-level entry:

```bash
git clone https://github.com/lunarcrush/lunarcrush-skill.git lunarcrush
zip -r lunarcrush.zip lunarcrush -x "lunarcrush/.git/*"
```

Then **Settings → Capabilities → Skills → Upload skill** and select the zip. Pair it with the LunarCrush connector (MCP) at `https://lunarcrush.ai/mcp` so the agent has data access.

### OpenAI Codex

```bash
# personal (all projects)
git clone https://github.com/lunarcrush/lunarcrush-skill.git ~/.codex/skills/lunarcrush

# or per-project
git clone https://github.com/lunarcrush/lunarcrush-skill.git .codex/skills/lunarcrush
```

`agents/openai.yaml` provides the Codex UI metadata and declares the LunarCrush MCP dependency.

### Claude API / Agent SDK

Upload the skill via the [Skills API](https://platform.claude.com/docs/en/build-with-claude/skills-guide) and reference it from the code execution container, or point the Agent SDK at a local skills directory containing this folder.

### Other agents

Any runtime that reads `SKILL.md` frontmatter (name + description) can use this skill — copy the folder into that runtime's skills directory.

## Data access

The skill instructs the agent to use whichever LunarCrush interface is available and helps users set one up if none is connected:

- **MCP**: `https://lunarcrush.ai/mcp` (Streamable HTTP)
- **CLI**: `curl -fsSL https://lunarcrush.ai/install.sh | bash`, then `lunarcrush login`
- **HTTP / API**: `https://lunarcrush.ai` with an API key from a [LunarCrush subscription](https://lunarcrush.com)

See [references/interfaces.md](references/interfaces.md) for details.

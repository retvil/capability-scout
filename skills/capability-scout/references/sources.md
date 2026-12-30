# Sources

Search channels per tool class. Use the cheapest channel first; spend budget only on gaps (Step 3 matched capabilities never reach here).

## Skill class

### skills.sh registry (primary)

```bash
npx skills find "<capability phrase>"
```

- No node available -> fall back to GitHub search (below).
- Record the install command it returns (`npx skills add <owner>/<repo> --skill <name>`) in the vet summary.

### GitHub search

Repo search qualifiers that work well:

| Query | Finds |
|---|---|
| `path:SKILL.md <domain>` | repos with skill files on a topic |
| `topic:claude-skill <domain>` | Claude Code skills |
| `topic:agent-skills <domain>` | generic agent skills |
| `topic:opencode-skill <domain>` | OpenCode skills |
| `awesome-<domain>` (repo-name pattern) | curated lists for the domain |

### Curated catalogs

- Awesome meta-index: https://github.com/sindresorhus/awesome
- Agent skills collections: search `awesome-claude-skills`, `awesome-agent-skills`
- Anthropic skills repo: https://github.com/anthropics/skills
- Community skill packs: search topic `agent-skills`, sort by updated

## MCP server class

| Registry | URL |
|---|---|
| MCP registry (official) | https://registry.modelcontextprotocol.io |
| mcp.so | https://mcp.so |
| Smithery | https://smithery.ai |
| Awesome MCP servers | https://github.com/punkpeye/awesome-mcp-servers |

GitHub qualifier: `topic:mcp-server <domain>`.

Vet an MCP server like a skill (license, activity) PLUS:

- Transport: stdio (local) vs HTTP/SSE (remote). Remote = data leaves the machine; note it.
- Env/secrets surface: which tokens does it need? Are they documented?
- Tool count: a server exposing 60 tools where 3 suffice is context bloat.

## Plugin class

| Harness | Where to look |
|---|---|
| OpenCode | plugin docs + `opencode.jsonc` plugin entries; GitHub topic `opencode-plugin` |
| Claude Code | plugin marketplaces (`/plugin` listings), GitHub topic `claude-code-plugin` |
| Codex / others | harness docs; GitHub topic search `<harness> plugin` |

Plugins change harness behavior (hooks, UI, commands). They are the right class when the gap is "the agent should always/never do X", not "the agent should know how to do X".

## Budget rules

- `max_searches_per_capability` counts ALL channels combined for one gap.
- One channel returning 3+ viable candidates: stop searching, vet the top 3.
- Zero results after full budget: verdict `write-custom` or `nothing-fit`, not a fourth query.
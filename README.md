# Lua Partners

Internal GitHub org for Lua AI's implementation partners — the teams building and deploying agents on behalf of Lua's customers.

## What Lives Here

- **Demos** — Reference agents and vertical demos for sales and partner enablement
- **Client Builds** — Customer implementation repos (one repo per client or project)
- **Partner Resources** — Onboarding guides, process docs, templates, and reference material
- **Shared Skills** — Reusable tools, integrations, and vertical starter kits extracted from client builds

---

## Getting Started

### Prerequisites

- **Node.js** 18+ ([download](https://nodejs.org))
- **npm** 7+
- A Lua AI account — contact your Lua implementation lead if you don't have one

### Install the CLI

```bash
npm install -g lua-cli
lua --version
```

### Authenticate

```bash
lua auth configure
```

Choose **Email**, enter your email, then the 6-digit OTP from your inbox. Your API key is generated and saved to your system keychain automatically.

Already have an API key:

```bash
lua auth configure --api-key <your-key>
```

---

## IDE Setup

### Cursor (Recommended)

Lua publishes an MCP server that gives Cursor direct access to the full Lua CLI documentation — real API references, not stale training data.

Create `.cursor/mcp.json` in your project root:

```json
{
  "mcpServers": {
    "lua-docs": {
      "url": "https://docs.heylua.ai/mcp"
    }
  }
}
```

Reload Cursor (`Cmd/Ctrl + Shift + P` → "Reload Window"). Lua tools will appear in your MCP settings.

For global access across all projects, add the same config to `~/.cursor/mcp.json`.

### Windsurf

Add to `~/.codeium/windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "lua-docs": {
      "serverUrl": "https://docs.heylua.ai/mcp"
    }
  }
}
```

Restart Windsurf.

### Claude Desktop

Add to your Claude Desktop config (`~/Library/Application Support/Claude/claude_desktop_config.json` on macOS):

```json
{
  "mcpServers": {
    "lua-docs": {
      "type": "http",
      "url": "https://docs.heylua.ai/mcp"
    }
  }
}
```

Restart Claude Desktop.

### Other IDEs (stdio fallback)

```json
{
  "mcpServers": {
    "lua-docs": {
      "command": "npx",
      "args": ["-y", "mcp-remote", "https://docs.heylua.ai/mcp"]
    }
  }
}
```

---

## Quick Start — New Agent

```bash
mkdir my-agent && cd my-agent

# New agent in your org
lua init --agent-name "My Agent" --org-id <your-org-id>

# Include 30+ example tools for reference
lua init --agent-name "My Agent" --org-id <your-org-id> --with-examples

# Chat with your agent
lua chat

# Test individual tools
lua test
```

### Project Structure

```
your-project/
├── src/
│   └── index.ts           # Agent config (LuaAgent)
├── lua.skill.yaml         # Managed by CLI — don't edit manually
├── package.json
├── tsconfig.json
└── .env.example
```

### Core Concepts

**Agent** → configured in `src/index.ts` via `LuaAgent` (persona, skills, model)

**Skill** → a collection of related tools (`LuaSkill`)

**Tool** → a single function the AI can call (`LuaTool` with Zod schema)

```typescript
import { LuaTool } from "lua-cli";
import { z } from "zod";

export default class MyTool implements LuaTool {
  name = "my_tool";
  description = "Does the thing";

  inputSchema = z.object({
    input: z.string().describe("What to process"),
  });

  async execute(input: z.infer<typeof this.inputSchema>) {
    return { result: `Processed: ${input.input}` };
  }
}
```

### Deploy

```bash
lua push        # Upload to server
lua deploy      # Deploy to production
```

---

## CLI Quick Reference

| Command | What it does |
|---|---|
| `lua init` | Initialize new project |
| `lua chat` | Interactive chat with your agent |
| `lua test` | Test individual tools |
| `lua push` | Upload to server |
| `lua deploy` | Deploy to production |
| `lua env` | Manage environment variables |
| `lua persona` | Configure agent persona |
| `lua mcp` | Manage MCP servers |
| `lua integrations` | Connect third-party accounts |
| `lua logs` | View execution logs |
| `lua sync` | Detect drift between local and server |
| `lua docs` | Open docs in browser |

---

## Resources

- **Docs**: [docs.heylua.ai](https://docs.heylua.ai)
- **AI IDE Guide**: [docs.heylua.ai/ai-guide](https://docs.heylua.ai/ai-guide) — complete reference for building with Cursor, Windsurf, and Copilot
- **MCP Setup**: [docs.heylua.ai/mcp-for-builders](https://docs.heylua.ai/mcp-for-builders)
- **Demo Agents**: [docs.heylua.ai/demos/overview](https://docs.heylua.ai/demos/overview)
- **Support**: [heylua.ai/support](https://heylua.ai/support)

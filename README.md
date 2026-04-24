# PM Workshop Agents

A customer-obsessed multiagent system for product management. Stress-test whether your product docs actually solve customer problems, run convergence tests on developer frameworks, generate artifacts grounded in evidence, and synthesize customer feedback — all from your terminal.

## Agents

| Agent | Role |
|-------|------|
| **Orchestrator** | Routes tasks, spins up subagent pipelines, manages the vault |
| **Context Gatherer** | Pulls context from chat, docs, code repos into the vault |
| **Scribe** | Processes meeting transcripts — speaker ID, topic shifts, decisions |
| **Impactful Jerk** | Stress-tests product docs — probes vague strategy, missing evidence, untested assumptions |
| **Artifact Factory** | Generates PR/FAQs, PRDs, pitches, one-pagers with quality gates |
| **Researcher** | Validates claims with code, competitor analysis, contrary evidence |
| **Convergence Orchestrator** | Runs 4-parallel-agent DX tests against your framework docs |
| **Demo Builder** | Builds narrative-driven interactive HTML demos from product docs |

## Pipelines

- **Meeting:** Scribe → Impactful Jerk → Researcher
- **Artifact generation:** Artifact Factory → Impactful Jerk → Researcher
- **Project creation:** Context Gatherer → Impactful Jerk
- **Research:** Researcher (standalone)
- **Post-review learning:** Scribe → Impactful Jerk → Researcher (extracts learnings from review comments)
- **Convergence testing:** Researcher → 4× Builder → Synthesizer

## Setup

1. Create a vault (a git repo of markdown files):
```
vault/
├── project-a/          # Your first product
│   ├── product/
│   ├── research/
│   ├── decisions/
│   └── demos/
├── project-b/          # Your second product
├── shared/             # Cross-cutting docs
├── _agents/            # Copy these agent configs here
└── _templates/
```

2. Update the vault path in each agent's `systemPrompt` (search for `./vault/`)

3. Configure your MCP servers in the Context Gatherer, Orchestrator, and Researcher (replace `your-chat-mcp`, `your-docs-mcp`, `your-code-mcp` with your actual MCP server names)

4. Run with any AI CLI tool that supports agent configs (e.g., the `subagent` tool pattern described in the Orchestrator)

## How It Works

The Orchestrator is the entry point. It reads your request, decides which pipeline to run, and dispatches subagents. Each agent reads from and writes to the shared vault, so context accumulates over time.

The Impactful Jerk and Artifact Factory include learned checklists from real product review rounds — quality gates, blind spot detection, and recurring patterns that catch gaps before reviewers do.

The Convergence Orchestrator runs your framework through escalating complexity tiers with 4 independent AI agents. Consensus issues (3/4+ agents hit the same problem) are framework problems. Agent-specific issues are noise.

## Adapting to Your Tool

The agent configs are just JSON files with system prompts. They work with any tool that can:
1. Read a system prompt from a file
2. Give the agent access to filesystem read/write and shell execution
3. (Optional) Dispatch subagents for pipelines

### Claude Code / Cursor
Copy the `systemPrompt` from each JSON into your custom agent or rules file. The pipelines described in the Orchestrator become manual — you run each agent sequentially instead of dispatching them.

### Any MCP-compatible client
The agents reference MCP servers (`your-chat-mcp`, `your-docs-mcp`, `your-code-mcp`). Replace these with your actual MCP server names. If you don't have MCP servers, the agents still work — they just can't pull context from external sources automatically.

### Custom orchestration
The Orchestrator describes pipelines as DAGs (e.g., Scribe → Impactful Jerk → Researcher). If your tool supports spawning subagents, use the pipeline patterns directly. If not, run each stage manually and pass the output of one as input to the next.

### Minimal setup (no orchestration)
You don't need the full system. The most useful standalone agents:
- **Impactful Jerk** — paste any product doc and get it stress-tested
- **Artifact Factory** — describe a product and get a PR/FAQ draft with quality gates
- **Convergence Orchestrator** — point it at your framework docs and run DX tests

Each works independently with just a system prompt and filesystem access.

## License

MIT

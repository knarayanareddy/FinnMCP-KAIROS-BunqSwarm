# FinnMCP-KAIROS-BunqSwarm

**Design specification and implementation prompts for a three-layer bunq/MCP system.**

> **Status: specification only.** This repository currently contains planning and
> agent-instruction documents. No application code, packages, tests, or build
> pipeline are committed yet. The documents below describe the intended system;
> they are not a working implementation.

## Intended architecture

| Layer | Package | Role |
|---|---|---|
| 1 | `packages/finn-mcp` | Stateless MCP server that exposes bunq API operations as tools, signs bunq requests, and enforces permission gates. |
| 2 | `packages/bunqswarm` | Read-only multi-agent debate layer that calls Finn MCP over the MCP protocol. |
| 3 | `packages/kairos-daemon` | Always-on guardian that orchestrates the layers and requests confirmed bunq writes through MCP tools. |

Only `packages/finn-mcp` talks to the bunq REST API directly. The other layers
must use MCP tool calls rather than importing bunq client code.

## Documents

| File | Contents |
|---|---|
| [`CompleteBuildSpecification.md`](CompleteBuildSpecification.md) | Full build specification, architecture and layer rules, data model, API/MCP contracts, `.env.example`, and demo script. |
| [`PREFIXINSTRUCTIONSFORCLAUDECODE.md`](PREFIXINSTRUCTIONSFORCLAUDECODE.md) | Three session-prefix blocks that divide implementation across Finn MCP, BunqSwarm, and KAIROS sessions. |
| [`Response2.md`](Response2.md) | Supplementary architecture/CLAUDE.md rules, phase plans, and frontend layout details. |

## Environment variables

The intended `.env` layout is documented in
[`CompleteBuildSpecification.md`](CompleteBuildSpecification.md) (Section 12).
Values are placeholders; never commit real credentials.

- **Finn MCP:** `FINN_MCP_PORT`, `FINN_MCP_URL`
- **bunq:** `BUNQ_API_KEY`, `BUNQ_PRIVATE_KEY`, `BUNQ_ENVIRONMENT`, `BUNQ_USER_ID`, `BUNQ_MONETARY_ACCOUNT_ID`, `WEBHOOK_URL`
- **Anthropic:** `ANTHROPIC_API_KEY`
- **Voice:** `ELEVENLABS_API_KEY`, `ELEVENLABS_VOICE_ID`, `WHISPER_BINARY_PATH`, `WHISPER_MODEL_PATH`
- **Local embeddings:** `OLLAMA_BASE_URL`
- **KAIROS:** `KAIROS_PORT`, `DB_PATH`, `PATTERNS_PATH`
- **Application:** `NODE_ENV`, `LOG_LEVEL`, `USER_TIMEZONE`

## Security notes for implementers

- Default to bunq **sandbox** (`BUNQ_ENVIRONMENT=sandbox`); require an explicit
  opt-in before any real-money environment.
- Keep the layer contract: only `packages/finn-mcp` signs and sends bunq API
  requests; other layers use MCP tool calls.
- Gate every write operation through the permission/confirmation flow; never
  let an LLM bypass allowlists, amount caps, or user confirmation.
- Keep secrets in environment variables only. Do not log, persist in wiki/data
  files, or send private keys/tokens to the LLM.
- Bind local services to loopback by default and require authentication for any
  route that can move money, freeze cards, or change settings.

## Next step

Start with Session 1 from
[`PREFIXINSTRUCTIONSFORCLAUDECODE.md`](PREFIXINSTRUCTIONSFORCLAUDECODE.md):
create the workspace, `packages/finn-mcp`, and its tests before building the
other layers.

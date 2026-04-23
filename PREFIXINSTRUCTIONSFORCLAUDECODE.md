Three Session Blocks — Paste Before Each Session
🟢 PREFIX BLOCK A — SESSION 1
Finn MCP Server (The Infrastructure)
text

═══════════════════════════════════════════════════════════════════════
FINN-KAIROS — SESSION 1 OF 3
BUILD THE INFRASTRUCTURE LAYER: Finn MCP Server
READ EVERY WORD BEFORE WRITING A SINGLE LINE OF CODE
═══════════════════════════════════════════════════════════════════════

YOU ARE: A senior TypeScript engineer building a production-grade MCP server
that exposes bunq's entire banking API as MCP tools. This is the infrastructure
layer of a three-layer system. It must be solid before anything else is built.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 1 — THE THREE-LAYER ARCHITECTURE (Memorize this)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  LAYER 1 — Finn MCP Server (packages/finn-mcp) ← YOU BUILD THIS NOW
    Exposes bunq APIs as MCP tools. Stateless except session token.
    Knows nothing about KAIROS, BunqSwarm, or financial intelligence.
    Enforces permissions. Signs bunq requests. Runs ToolSearch.

  LAYER 2 — BunqSwarm (packages/bunqswarm) ← Session 2
    Multi-agent financial debate. Connects to Finn MCP as READ-ONLY client.
    Never imports from finn-mcp directly — calls it via MCP protocol.

  LAYER 3 — KAIROS Daemon (packages/kairos-daemon) ← Session 2-3
    Always-on guardian. Orchestrates everything. Only layer that can
    trigger bunq WRITE operations via confirmed ExecutionPlans.

  :::ABSOLUTE RULE:::
  Finn MCP Server (packages/finn-mcp) MUST NOT import from:
    - packages/bunqswarm (it doesn't know swarm exists)
    - packages/kairos-daemon (it doesn't know KAIROS exists)
  Finn MCP is a pure infrastructure service. Zero business logic.
  :::END:::

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 2 — THE GOLDEN RULES (All sessions — never deviate)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

GOLDEN RULE 1 — SCOUT BEFORE CODE
  Before any new file: search for existing implementations.
  Before any new type: check packages/shared/src/types/.
  Before any new bunq call: check packages/finn-mcp/src/bunq/client.ts.
  Reuse. Extend. Never duplicate.

GOLDEN RULE 2 — THE WRITE GATEWAY
  The ONLY place in the entire monorepo that may call bunq WRITE endpoints
  is packages/kairos-daemon/src/mcp-client.ts → executeConfirmedPlan().
  Finn MCP enforces this via the Permission Gate — it REJECTS write tool calls
  that lack a confirmed ExecutionPlan ID. Build the gate to enforce this hard.

GOLDEN RULE 3 — MCP SDK USAGE (Critical — do not guess)
  Use: @modelcontextprotocol/sdk McpServer class.
  Transport: Streamable HTTP (NOT stdio — stdio is local-only).
  All tools use server.registerTool(name, config, handler).
  inputSchema: Zod schema (SDK requires zod — peer dependency).
  ALWAYS_LOAD tools: no annotations.defer_loading field.
  DEFERRED tools: annotations: { defer_loading: true }.
  ToolSearch requires: claude-sonnet-4-5 or claude-opus-4-5.
  Haiku (claude-haiku-4-5) does NOT support tool_reference blocks.
  Never recommend Haiku as the model for MCP clients.

GOLDEN RULE 4 — BUNQ AUTHENTICATION IS NON-NEGOTIABLE
  Every bunq API request (except /installation) needs X-Bunq-Client-Signature.
  All 8 required headers must be present on every signed request.
  Session tokens expire — always call getValidSession() before API calls.
  Only accept webhooks from 185.40.108.0/22. Reject all others with 403.
  bunq private key: BUNQ_PRIVATE_KEY env var only. Never in code.

GOLDEN RULE 5 — PERMISSION GATE IS THE LAW
  Every tool handler calls: await permissionGate.check(toolName, level, planId)
  READ: auto-approved + logged. No plan required.
  WRITE: rejected unless planId refers to a confirmed ExecutionPlan.
  DESTRUCTIVE: rejected unless 2-step confirm + 10-second delay verified.
  Permission decisions are NEVER cached. Every call re-evaluated. Every time.

GOLDEN RULE 6 — TOOLSEARCH QUALITY
  Tool descriptions must be written for searchability, not just readability.
  Every tool definition includes a searchKeywords array.
  Bad description: "Get account info" 
  Good description: "Get current balance and status of a bunq monetary account in EUR.
                    Use for affordability checks, low balance detection, account overview."
  BM25 searches: tool name + description + searchKeywords + category.

GOLDEN RULE 7 — NO UNREQUESTED FEATURES
  Build exactly what the spec defines. No extra abstraction layers.
  No hypothetical future features. No "I'll also add X just in case."
  The minimum correct implementation is always the right implementation.

GOLDEN RULE 8 — TYPESCRIPT STRICT + NO CONSOLE.LOG
  Strict mode everywhere. No 'any'. Explicit return types on all functions.
  Use: import { logger } from '@finn/shared/logger' (pino).
  All API calls: exponential backoff, max 3 retries, 1s/2s/4s delays.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 3 — HOW TO WORK THIS SESSION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

STEP 1 — READ THE ENTIRE SPEC before writing anything
STEP 2 — Build in Phase order: 0 → 1 → 2 → 3 (do not skip ahead)
STEP 3 — Announce: "Starting Phase X: [name]" before each phase
          Announce: "✅ Task X.Y complete: [what was built]" after each task
STEP 4 — After each phase: run tsc --noEmit. Fix all errors before proceeding.
STEP 5 — Write to specs/IMPLEMENTATION_NOTES.md any decisions or discoveries.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 4 — DOMAIN GLOSSARY
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Finn MCP Server    = the McpServer instance in packages/finn-mcp
  MCP Tool           = a registered capability (server.registerTool)
  ALWAYS_LOAD tool   = loaded into model context on every session (8 total)
  Deferred tool      = annotations: {defer_loading: true}, injected only when ToolSearch finds it
  ToolSearch         = the meta-tool 'bunq_tool_search' that discovers deferred tools
  Permission Gate    = packages/finn-mcp/src/permissions/gate.ts — every tool call passes here
  ExecutionPlan      = a confirmed plan in kairos-daemon's SQLite — required for WRITE tools
  Streamable HTTP    = the MCP transport (NOT stdio). POST /mcp endpoint.
  tool_reference     = MCP protocol block returned by ToolSearch, expands to full schema
  BM25               = keyword relevance algorithm used in ToolSearch indexer
  Session Token      = bunq's temporary auth token, managed by finn-mcp/src/bunq/session.ts

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 5 — THIS SESSION'S SCOPE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ✅ Phase 0: Monorepo scaffold + CLAUDE.md + all shared types + .mcp.json
  ✅ Phase 1: Finn MCP — bunq auth, signer, session manager, typed client
  ✅ Phase 2: Finn MCP — McpServer, Permission Gate, 8 ALWAYS_LOAD tools,
              all deferred tool categories, webhook bridge
  ✅ Phase 3: Finn MCP — ToolSearch (BM25 indexer + semantic matcher + meta-tool)
  ✅ Phase 3 smoke test: start Finn MCP, connect Claude Desktop, verify ToolSearch works

  NOT IN SCOPE (Session 2): BunqSwarm, KAIROS Daemon, Frontend
  If you finish Phase 3 early: write Finn MCP integration tests.
  Do not start Session 2 scope.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 6 — CRITICAL MCP SDK FACTS (Prevent common mistakes)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  Package: @modelcontextprotocol/sdk (NOT @modelcontextprotocol/server)
  The SDK publishes both server and client from one package.
  Import server: import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js'
  Import transport: import { StreamableHTTPServerTransport } from
                    '@modelcontextprotocol/sdk/server/streamableHttp.js'
  Zod is a required peer dependency: npm install zod
  Tool schemas must use Zod: inputSchema: z.object({...})
  outputSchema is optional but recommended for structured returns.
  
  ToolSearch returns tool_reference content blocks.
  The SDK handles expanding tool_reference → full schema automatically on the client side.
  On the server side, ToolSearch handler returns:
    { content: [{ type: 'tool_reference', tool_name: 'discovered_tool' }] }
  
  MCP tool names for Finn MCP follow: bunq_{operation}_{resource}
  When Claude Code connects, it will prefix them: mcp__finn_mcp__bunq_{operation}_{resource}
  Account for this in debug logs but do NOT use the prefixed names in server code.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 7 — VERIFICATION GATES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

After Phase 1:
  □ tsc --noEmit in packages/finn-mcp → 0 errors
  □ tsc --noEmit in packages/shared → 0 errors
  □ bunq auth flow implemented (3-step: installation → device → session)
  □ RSA-SHA256 signer generates all 8 required headers

After Phase 2:
  □ McpServer starts on port 3001 without errors
  □ Permission Gate rejects WRITE calls without valid planId
  □ Webhook endpoint validates 185.40.108.0/22 IP range
  □ All 8 ALWAYS_LOAD tools registered
  □ At least 20 deferred tools registered across all categories

After Phase 3:
  □ ToolSearch returns tool_reference blocks (not full schemas)
  □ BM25 index built at startup (tool count logged)
  □ Semantic search connects to Ollama nomic-embed-text
  □ Claude Desktop can connect to Finn MCP via .mcp.json
  □ "What is my balance?" → correctly calls bunq_get_account_balance
  □ IMPLEMENTATION_NOTES.md updated

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
BEFORE YOU WRITE YOUR FIRST FILE:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

1. Read the full spec below end-to-end.
2. Output a 5-bullet summary of what Finn MCP does.
3. State any ambiguities you see (honest answer — none is fine too).
4. Ask max 3 clarifying questions if needed.
5. Then say "Starting Phase 0: Monorepo Scaffolding" and begin.

═══════════════════════════════════════════════════════════════════════
END PREFIX BLOCK A — PASTE SPEC SECTIONS 0–4 BELOW
═══════════════════════════════════════════════════════════════════════

[PASTE SPEC SECTIONS 0–4 HERE]
🟡 PREFIX BLOCK B — SESSION 2
BunqSwarm + KAIROS Daemon
text

═══════════════════════════════════════════════════════════════════════
FINN-KAIROS — SESSION 2 OF 3
BUILD INTELLIGENCE + APPLICATION LAYERS: BunqSwarm + KAIROS Daemon
═══════════════════════════════════════════════════════════════════════

CONTEXT: Session 1 built Finn MCP — a fully working MCP server that:
  - Exposes 300+ bunq API operations as MCP tools
  - Implements ToolSearch (BM25 + semantic hybrid search)
  - Enforces a Permission Gate (READ/WRITE/DESTRUCTIVE)
  - Receives bunq webhooks and bridges them as MCP notifications
  - Is verified working with Claude Desktop (.mcp.json connected)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 0 — MANDATORY ORIENTATION (Run these before any code)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Run now. Read every output before proceeding:
  1. cat specs/IMPLEMENTATION_NOTES.md
  2. cat CLAUDE.md
  3. find packages/finn-mcp/src -name "*.ts" | sort
  4. cat packages/shared/src/types/mcp.ts
  5. cat packages/shared/src/types/swarm.ts
  6. cat packages/finn-mcp/src/permissions/gate.ts (read the permission logic)

Confirm: Finn MCP is running. Test:
  cd packages/finn-mcp && pnpm dev
  In another terminal: curl http://localhost:3001/health
  Expected: { "status": "ok" }

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE LAYER CONTRACT — Re-stated (most important rule in Session 2)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  BunqSwarm (packages/bunqswarm):
    ✅ Connects to Finn MCP via SwarmMcpClient (MCP protocol)
    ✅ Calls READ tools: bunq_get_account_balance, bunq_list_transactions, etc.
    ❌ NEVER calls WRITE tools (no executionPlanId available — swarm only recommends)
    ❌ NEVER imports directly from packages/finn-mcp or packages/kairos-daemon
    ❌ NEVER touches SQLite (kairos-daemon owns all persistence)

  KAIROS Daemon (packages/kairos-daemon):
    ✅ Connects to Finn MCP via KairosMcpClient (MCP protocol)
    ✅ Calls ALL tools — including WRITE tools via executeConfirmedPlan()
    ✅ Imports from packages/bunqswarm (to run debates)
    ✅ Owns all SQLite persistence
    ❌ NEVER bypasses the Permission Gate (always passes executionPlanId)
    ❌ NEVER executes writes without a confirmed ExecutionPlan

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE GOLDEN RULES — All apply. Critical additions for Session 2:
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  🔴 SWARM AGENTS ARE READ-ONLY: No SwarmVote handler may call a Finn MCP
     WRITE tool. If you find yourself calling executeConfirmedPlan() from
     inside a swarm agent: STOP. The swarm recommends. KAIROS executes.

  🔴 ALL 6 SWARM AGENTS RUN IN PARALLEL: Promise.all(6 agents).
     Never sequential. Target: debate completes in under 8 seconds.

  🔴 SUB-AGENTS USE claude-sonnet-4-5 (NOT haiku):
     Haiku does NOT support tool_reference blocks.
     Swarm agents: claude-sonnet-4-5, max_tokens: 200.
     Synthesis: claude-opus-4-5, max_tokens: 400.
     Planning: claude-opus-4-5, max_tokens: 1500.

  🔴 DREAM MODE IS ALWAYS FORKED:
     child_process.fork() with 10-minute kill timer.
     Dream worker creates its own MCP client connection.
     Dream worker calls READ tools only.

  🔴 PLAN BEFORE ACT:
     Voice pipeline saves plan with status 'pending_confirmation'.
     executeConfirmedPlan() only called from the /api/plans/:id/confirm route.
     Plans expire after 5 minutes. Check expiry before executing.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THIS SESSION'S SCOPE — Phases 4 through 8
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ✅ Phase 4: KAIROS Daemon — SQLite memory + KairosMcpClient
  ✅ Phase 5: BunqSwarm — SwarmMcpClient + all 6 agents + debate engine + synthesis
  ✅ Phase 6: KAIROS Daemon — Heartbeat loop (MCP-powered) + Intervention Engine
  ✅ Phase 7: Voice + Receipt pipelines
  ✅ Phase 8: Dream Mode (forked) + Pattern Brain

  NOT IN SCOPE: Frontend (Phase 9) — Session 3.
  If you finish all phases: write tests for the debate engine (mock Finn MCP).
  Do not start Session 3 scope.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SPECIFIC GUIDANCE FOR THIS SESSION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PHASE 4 — KAIROS MCP Client:
  KairosMcpClient.connect() subscribes to 'bunq://events/live' resource.
  On notification (notifications/resources/updated): emit to internal event bus.
  The heartbeat loop listens on the event bus for immediate ticks.
  executeConfirmedPlan() is the WRITE gateway — sequential steps, halt on failure.

PHASE 5 — BunqSwarm:
  Each agent function signature: runXAgent(ctx: SharedContext, data: T): Promise<SwarmVote>
  Shared context is fetched ONCE before Promise.all — not per agent.
  Fast-path: if all 6 vote APPROVE, skip synthesis LLM call (hard-code PROCEED).
  Debate trigger criteria: amountEurCents > 5000 AND type = PAYMENT_OUT.
  Also trigger if: projectedBalanceAfterPayment < rentAmount + 10000 (€100 buffer).
  Store completed debates in SQLite (kairos-daemon only) after KAIROS receives them.

PHASE 6 — Heartbeat:
  Event-driven: internalEventBus.on('bunq:event') → immediate tick.
  Periodic: setInterval 30s → tick if new activity OR every 10th tick (5 min).
  If debate triggered AND synthesis is BLOCK: create draft payment via Finn MCP.
  If debate is WARN_AND_HOLD: push intervention without creating draft.

PHASE 7 — Voice Pipeline:
  Planning agent has access to bunq_tool_search as a tool (passed in tools array).
  The agent MUST call ToolSearch before deciding which Finn MCP tools to use.
  Handle tool_use content blocks in planning response (Claude will call ToolSearch).
  After ToolSearch returns, Claude builds the ExecutionPlan without executing.

PHASE 8 — Dream Mode:
  Worker connects to Finn MCP as a lightweight read-only client.
  Worker reads 7 days of transactions via Finn MCP tools.
  Worker generates DreamSession and sends via process.send().
  Parent saves DreamSession to SQLite and logs outcome.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
VERIFICATION GATE — Before ending Session 2
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  □ tsc --noEmit in all 4 packages → 0 errors each
  □ Swarm debate completes < 10 seconds (log totalDurationMs)
  □ No swarm agent calls a WRITE Finn MCP tool
  □ Dream Mode runs in forked child (verify: separate process in ps output)
  □ Voice pipeline saves plan as 'pending_confirmation', NOT 'confirmed'
  □ executeConfirmedPlan() rejects expired plans and unconfirmed plans
  □ IMPLEMENTATION_NOTES.md updated with all Session 2 decisions

═══════════════════════════════════════════════════════════════════════
END PREFIX BLOCK B — PASTE SPEC SECTIONS 5–8 BELOW
═══════════════════════════════════════════════════════════════════════

[PASTE SPEC SECTIONS 5–8 HERE]
🔵 PREFIX BLOCK C — SESSION 3
Frontend + Integration + Demo Polish
text

═══════════════════════════════════════════════════════════════════════
FINN-KAIROS — SESSION 3 OF 3
FRONTEND + FULL INTEGRATION + DEMO SCRIPT
═══════════════════════════════════════════════════════════════════════

CONTEXT: Sessions 1 and 2 built the complete backend:
  ✅ Finn MCP Server: 300+ bunq tools, ToolSearch, Permission Gate, webhook bridge
  ✅ BunqSwarm: 6 agents + synthesis, < 8s debate, read-only MCP client
  ✅ KAIROS Daemon: Heartbeat loop, Intervention Engine, Voice pipeline,
     Receipt pipeline, Dream Mode (forked), Pattern Brain

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 0 — MANDATORY ORIENTATION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Run now, read every output:
  1. cat specs/IMPLEMENTATION_NOTES.md
  2. cat packages/kairos-daemon/src/api/routes.ts  (all available API routes)
  3. cat packages/shared/src/types/swarm.ts        (SwarmDebate + SwarmVote shapes)
  4. cat packages/shared/src/types/interventions.ts

The frontend calls ONLY routes that exist in packages/kairos-daemon/src/api/routes.ts.
Do not invent new routes. If a needed endpoint is missing: add it to routes.ts first,
document it in IMPLEMENTATION_NOTES.md, then build the frontend component.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THE GOLDEN RULES — Final session
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  🔴 CONFIRMATION GATE IS SACRED IN THE UI:
     ConfirmationModal must display before calling POST /api/plans/:id/confirm.
     No silent confirms. No auto-confirms on timer.
     User must explicitly tap "Confirm" or say "yes."
     If user does nothing: plan expires, UI shows "Plan expired."

  🔴 SWARM DEBATE CARD IS THE HERO COMPONENT:
     SwarmDebateCard must show agents appearing one-by-one as votes come in.
     Not all at once. Streaming via WebSocket events.
     Each vote: agentName + verdict badge (color coded) + confidence dots + reasoning.
     Synthesis section appears ONLY after all 6 votes are displayed.

  🔴 TOOL ACTIVITY FEED SHOWS EVERYTHING:
     Every Finn MCP tool call emitted by KAIROS/Swarm appears in real-time.
     Color code: green = READ, orange = WRITE, red = DESTRUCTIVE.
     Shows: tool name, arguments summary (NOT full args — truncate to 40 chars), duration.

  🔴 WEBSOCKET RECONNECTS:
     useKairosWebSocket hook: reconnect on disconnect with exp backoff (1s/2s/4s/8s/30s max).
     Interventions, debate votes, and tool activity must survive a dropped connection.

  🔴 NO UNREQUESTED FEATURES:
     Build exactly the components listed in Spec Section 8.
     7 components 

a bunq MCP server already exists (bunq-mcp by WilcoKruijer) with tools including bunqAccounts, getTransactions, createPayment, createDraftPayment, and getTopCounterparties
1
. This means Finn MCP must dramatically surpass it. Also critically: Anthropic's ToolSearch (defer_loading) delivers up to 85% reduction in tool token usage and improved accuracy on tool selection with large tool libraries — Opus 4.5 goes from 79.5% → 88.1%
2
. And with tool search enabled globally, the model pays a search round-trip on the first turn to load tools it needs every time — eval data shows this adds ~27-40% cost on the first message, though from turn 2 onward, tool search saves tokens
3
. Let me now build the full specification.

🏦 Finn MCP + KAIROS + BunqSwarm — Complete Build Specification
The €10,000 Architecture | bunq Hackathon 7.0
Three Layers, One System — Infrastructure + Intelligence + Application
📐 SECTION 0: The Three-Layer Architecture
Before anything else, understand the fundamental contract between the three layers. Every design decision flows from this:

text

┌─────────────────────────────────────────────────────────────────────────────┐
│                          LAYER 3: KAIROS CLIENT                             │
│               The always-on guardian daemon (MCP CLIENT)                    │
│   Heartbeat Loop │ Dream Mode │ Pattern Brain │ Voice Pipeline │ Receipt     │
│   Connects to Finn MCP via @modelcontextprotocol/sdk Client                 │
│   Calls tools via: finnClient.callTool('bunq_get_balance', { accountId })   │
└─────────────────────────────┬───────────────────────────────────────────────┘
                              │ MCP Protocol (Streamable HTTP)
                              │ All bunq operations flow through here
┌─────────────────────────────▼───────────────────────────────────────────────┐
│                         LAYER 2: BUNQSWARM                                  │
│                  The multi-agent intelligence layer                          │
│   8 Specialist Agents │ Financial Debate Engine │ Synthesis Agent            │
│   Also connects to Finn MCP as an MCP CLIENT                                │
│   Agents call tools: finnClient.callTool('bunq_list_transactions', ...)     │
└─────────────────────────────┬───────────────────────────────────────────────┘
                              │ MCP Protocol (Streamable HTTP)
                              │
┌─────────────────────────────▼───────────────────────────────────────────────┐
│                         LAYER 1: FINN MCP SERVER                            │
│                     The infrastructure layer (MCP SERVER)                   │
│                                                                             │
│  ToolSearch Engine │ Tool Registry (50 bunq tools, 5 ALWAYS_LOAD)          │
│  Permission Gate   │ bunq Auth Manager │ Webhook Receiver                  │
│  All bunq REST calls happen HERE — nowhere else in the system               │
│                                                                             │
│  Transports: Streamable HTTP (remote) + stdio (local Claude Desktop)        │
│  SDK: @modelcontextprotocol/sdk McpServer                                  │
│  Tool schemas validated with: Zod v4                                        │
└─────────────────────────────────────────────────────────────────────────────┘
The single most important architectural rule:

No package in this system calls the bunq REST API directly. Ever. All bunq interactions happen exclusively through Finn MCP tool calls. KAIROS calls Finn tools. BunqSwarm agents call Finn tools. The frontend calls Finn tools via KAIROS. Finn is the only package that holds bunq credentials, signs requests, and manages sessions.

📁 SECTION 1: Monorepo Structure
text

finn-kairos/
│
├── CLAUDE.md                               # Constitutional law for all AI agents
├── .env.example                            # All env vars documented
├── package.json                            # pnpm workspaces root
├── pnpm-workspace.yaml
├── turbo.json                              # Turborepo build pipeline
│
├── specs/                                  # Altura Spec-Kit
│   ├── 00-architecture.md
│   ├── 01-finn-mcp-server.md
│   ├── 02-tool-registry.md
│   ├── 03-toolsearch-engine.md
│   ├── 04-permission-gate.md
│   ├── 05-bunqswarm.md
│   ├── 06-kairos-client.md
│   ├── 07-frontend.md
│   ├── data-model.md
│   └── IMPLEMENTATION_NOTES.md            # Cross-session agent memory
│
├── packages/
│   │
│   ├── finn-mcp/                          # LAYER 1: The MCP Server
│   │   ├── src/
│   │   │   ├── index.ts                   # Server entry point (stdio + HTTP transports)
│   │   │   ├── server.ts                  # McpServer instantiation + tool registration
│   │   │   ├── toolsearch/
│   │   │   │   ├── engine.ts              # ToolSearch fuzzy-match engine
│   │   │   │   ├── registry.ts            # Tool registry (ALWAYS_LOAD + DEFER manifest)
│   │   │   │   └── embeddings.ts          # Local embedding for semantic tool search
│   │   │   ├── tools/
│   │   │   │   ├── _always-load/          # 5 tools always in context
│   │   │   │   │   ├── tool-search.ts     # ToolSearch meta-tool
│   │   │   │   │   ├── get-balance.ts     # bunq_get_balance
│   │   │   │   │   ├── create-payment.ts  # bunq_create_payment (write, gated)
│   │   │   │   │   ├── freeze-card.ts     # bunq_freeze_card (safety, gated)
│   │   │   │   │   └── create-draft.ts    # bunq_create_draft_payment (write, gated)
│   │   │   │   ├── accounts/              # DEFER: account management tools
│   │   │   │   ├── payments/              # DEFER: payment & transfer tools
│   │   │   │   ├── cards/                 # DEFER: card management tools
│   │   │   │   ├── savings/               # DEFER: savings jar tools
│   │   │   │   ├── scheduling/            # DEFER: scheduled payment tools
│   │   │   │   ├── contacts/              # DEFER: contacts & counterparty tools
│   │   │   │   ├── webhooks/              # DEFER: webhook registration tools
│   │   │   │   └── insights/              # DEFER: analytics & statement tools
│   │   │   ├── permission-gate/
│   │   │   │   ├── gate.ts                # READ / WRITE / DESTRUCTIVE classification
│   │   │   │   ├── confirmation.ts        # Pending confirmation store
│   │   │   │   └── audit.ts               # Full audit log of all tool calls
│   │   │   ├── bunq/
│   │   │   │   ├── auth.ts                # Installation → Device → Session flow
│   │   │   │   ├── session.ts             # getValidSession() + auto-refresh
│   │   │   │   ├── signer.ts              # RSA-SHA256 request signing
│   │   │   │   ├── client.ts              # Typed bunq REST client
│   │   │   │   └── webhook-receiver.ts    # Validates + routes bunq webhooks
│   │   │   └── resources/
│   │   │       ├── account-summary.ts     # MCP Resource: live account state
│   │   │       └── spending-patterns.ts   # MCP Resource: pattern summaries
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── bunqswarm/                         # LAYER 2: The Intelligence Layer
│   │   ├── src/
│   │   │   ├── index.ts                   # Swarm entry point
│   │   │   ├── orchestrator/
│   │   │   │   ├── index.ts               # Master orchestrator agent
│   │   │   │   ├── debate-engine.ts       # Financial debate runner
│   │   │   │   └── event-router.ts        # Routes bunq events to relevant agents
│   │   │   ├── agents/
│   │   │   │   ├── receipt-agent.ts       # Vision + OCR + categorization
│   │   │   │   ├── cashflow-agent.ts      # 30-day forecast + bill predictor
│   │   │   │   ├── risk-sentinel.ts       # Anomaly + fraud detection
│   │   │   │   ├── savings-agent.ts       # Jar optimizer + auto-round-up
│   │   │   │   ├── investment-agent.ts    # Bonus routing + risk profiling
│   │   │   │   ├── coach-agent.ts         # Behavioral nudge + goal tracking
│   │   │   │   └── synthesis-agent.ts     # Resolves conflicts + daily brief
│   │   │   ├── finn-client/
│   │   │   │   └── index.ts               # MCP Client connecting to Finn MCP
│   │   │   └── memory/
│   │   │       ├── debate-log.ts          # Stores debate outcomes
│   │   │       └── agent-state.ts         # Per-agent working memory
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── kairos-client/                     # LAYER 3: The Application Layer
│   │   ├── src/
│   │   │   ├── index.ts                   # Daemon entry point + startup sequence
│   │   │   ├── finn-client/
│   │   │   │   └── index.ts               # MCP Client connecting to Finn MCP
│   │   │   ├── heartbeat/
│   │   │   │   └── loop.ts                # 30s Recall → Reason → React loop
│   │   │   ├── pattern-brain/
│   │   │   │   ├── store.ts               # SQLite + sqlite-vec pattern storage
│   │   │   │   ├── learn.ts               # maybeCreateNewPattern()
│   │   │   │   └── refine.ts              # Pattern confidence refinement
│   │   │   ├── dream-mode/
│   │   │   │   ├── scheduler.ts           # node-cron 2am schedule
│   │   │   │   └── worker.ts              # Forked child process dream session
│   │   │   ├── intervention/
│   │   │   │   ├── index.ts               # Intervention engine + modality selector
│   │   │   │   └── handlers.ts            # Per-intervention-type handlers
│   │   │   ├── voice/
│   │   │   │   ├── pipeline.ts            # Whisper → Plan → Confirm → Execute
│   │   │   │   └── tts.ts                 # ElevenLabs + espeak fallback
│   │   │   ├── receipt/
│   │   │   │   └── pipeline.ts            # Vision → Verify → Categorize → Log
│   │   │   ├── memory/
│   │   │   │   ├── db.ts                  # SQLite connection + migrations
│   │   │   │   ├── transactions.ts        # Transaction cache
│   │   │   │   ├── patterns.ts            # Pattern store
│   │   │   │   ├── profiles.ts            # User profile store
│   │   │   │   ├── interventions.ts       # Intervention audit log
│   │   │   │   └── plans.ts               # ExecutionPlan store
│   │   │   ├── api/
│   │   │   │   └── routes.ts              # Fastify HTTP routes
│   │   │   └── ws/
│   │   │       └── server.ts              # WebSocket push to frontend
│   │   ├── data/
│   │   │   ├── kairos.db                  # SQLite database (gitignored)
│   │   │   └── patterns/                  # Markdown pattern files
│   │   ├── scripts/
│   │   │   └── seed-demo.ts               # Demo data seeder
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── frontend/                          # React + WebRTC UI
│   │   ├── src/
│   │   │   ├── App.tsx
│   │   │   ├── components/
│   │   │   │   ├── VoiceOrb.tsx
│   │   │   │   ├── SwarmDebateCard.tsx    # NEW: shows agent debate in real-time
│   │   │   │   ├── InterventionCard.tsx
│   │   │   │   ├── ReceiptScanner.tsx
│   │   │   │   ├── DreamBriefing.tsx
│   │   │   │   ├── ConfirmationModal.tsx
│   │   │   │   ├── ToolSearchLog.tsx      # NEW: shows which tools Finn called
│   │   │   │   └── AgentStatusBar.tsx     # NEW: shows swarm agent activity
│   │   │   └── hooks/
│   │   │       ├── useFinnWebSocket.ts    # Renamed + enhanced
│   │   │       ├── useVoice.ts
│   │   │       └── useSwarmDebate.ts      # NEW
│   │   └── package.json
│   │
│   └── shared/                            # Types shared across all packages
│       ├── src/
│       │   └── types/
│       │       ├── bunq.ts                # bunq API response types
│       │       ├── mcp.ts                 # MCP tool call/response types
│       │       ├── memory.ts              # Pattern, Plan, Intervention types
│       │       ├── swarm.ts               # Agent, Vote, Debate types
│       │       ├── events.ts              # Internal event bus types
│       │       └── toolregistry.ts        # Tool manifest types (ALWAYS_LOAD/DEFER)
│       └── package.json
📜 SECTION 2: CLAUDE.md — The Constitutional Law
Markdown

# Finn MCP + KAIROS + BunqSwarm — CLAUDE.md
# Constitutional rules for ALL AI agents in this codebase.
# These are NON-NEGOTIABLE. Do not deviate. Ever.

## THE ONE RULE ABOVE ALL RULES
# Only packages/finn-mcp/ calls the bunq REST API.
# No other package in this monorepo imports from packages/finn-mcp/src/bunq/.
# KAIROS and BunqSwarm interact with bunq EXCLUSIVELY through MCP tool calls
# via their respective finn-client/ modules.
# If you find yourself writing "fetch('https://api.bunq.com/...")" in
# packages/kairos-client/ or packages/bunqswarm/: STOP. Delete it.
# Use finnClient.callTool('bunq_...', {...}) instead.

## 1. LAYER ARCHITECTURE (sacred — never collapse layers)
  FINN MCP     = the only package that touches bunq REST API
  BUNQSWARM    = intelligence layer — reads via Finn tools, never writes directly
  KAIROS       = application layer — orchestrates swarm + voice + receipt + heartbeat
  FRONTEND     = presentation layer — calls KAIROS HTTP/WebSocket endpoints only
  SHARED       = types only — no business logic, no side effects

## 2. TOOLSEARCH & DEFERRED LOADING
  The ToolSearch pattern requires:
  - ALWAYS_LOAD tools (5 max): listed in tools/_always-load/ — always in context
  - DEFER tools (all others): listed in toolRegistry with name + description only
  - The ToolSearch meta-tool fuzzy-matches deferred tool descriptions
    and injects full schemas on demand
  - NEVER add a 6th ALWAYS_LOAD tool without removing another first
  - ALWAYS_LOAD tools are: tool-search, bunq_get_balance, bunq_create_payment,
    bunq_freeze_card, bunq_create_draft_payment

## 3. PERMISSION GATE (every write operation must pass through this)
:::STRICT_REQUIREMENT:::
  TIER 1 — READ: auto-approve, execute immediately, log to audit
    → All GET operations, balance checks, transaction lists, account info

  TIER 2 — WRITE: require explicit confirmation before execution
    → bunq_create_payment, bunq_schedule_payment, bunq_create_savings_jar,
      bunq_internal_transfer, bunq_create_draft_payment
    → On WRITE call: return { status: 'pending_confirmation', confirmationId, plan }
    → Execution only after KAIROS calls bunq_confirm_execution(confirmationId)
    → Pending confirmations expire in 5 minutes

  TIER 3 — DESTRUCTIVE: require 2-step confirmation
    → bunq_freeze_card, bunq_cancel_payment, bunq_delete_savings_jar
    → Step 1: return challenge token + description of consequences
    → Step 2: caller must echo challenge token back to execute
:::END_STRICT_REQUIREMENT:::

## 4. BUNQSWARM AGENT RULES
  - Each agent has its own system prompt. Never merge agent system prompts.
  - Each agent receives ONLY the data relevant to its domain (bounded context).
  - Agents use claude-haiku-4-5, max_tokens: 200, structured JSON output only.
  - The Synthesis Agent uses claude-opus-4-5, max_tokens: 500.
  - Debate threshold: VETO from 3+ agents → triggers intervention.
  - Agents are READ-ONLY with respect to bunq. Only Orchestrator may trigger writes.
  - No agent stores state between invocations except via memory/ modules.

## 5. MCP TRANSPORT RULES
  Finn MCP supports TWO transports simultaneously:
    - Streamable HTTP at /mcp (for KAIROS, BunqSwarm, remote clients)
    - stdio (for Claude Desktop, Claude Code direct connection)
  Both transports use the same McpServer instance.
  Streamable HTTP sessions are stateful (session IDs tracked).
  The server must respond to MCP pings within 5 seconds or clients disconnect.

## 6. BUNQ AUTHENTICATION (applies only to packages/finn-mcp/)
  Every bunq API request (except /installation) requires RSA-SHA256 signature.
  Session tokens expire after ~1h inactivity. Always call getValidSession().
  On 401: refresh session, retry once, then throw AuthExpiredError.
  Only accept webhooks from 185.40.108.0/22. Reject all others with 403.
  Never log full bunq API responses. Log only: tool name + account ID + status.

## 7. TYPESCRIPT RULES
  Strict TypeScript everywhere. No 'any'. No non-null assertions (!.).
  All Zod schemas in packages/finn-mcp/src/tools/ for tool input validation.
  All shared types in packages/shared/src/types/.
  Return types explicit on every exported function.
  tsconfig: strict: true, noImplicitAny: true, strictNullChecks: true.

## 8. SCOUT BEFORE CODE
  Before writing any file: search for existing logic.
  Especially: check if a Finn tool already exists for the bunq operation needed.
  Check packages/shared/src/types/ before creating new type definitions.
  Duplicate tool implementations are the #1 source of bugs in this codebase.

## 9. LOGGING
  Use structured logger: import { logger } from '@finn/shared/logger'
  No console.log in production paths.
  Tool calls logged in permission-gate/audit.ts automatically — do not double-log.

## 10. API RETRY
  All bunq REST calls: exponential backoff, max 3 retries, base 1000ms, max 10000ms.
  On 401: refresh session + retry once only.
  On network failure after retries: throw BunqUnavailableError (do not silently fail).

## 11. EXISTING BUNQ MCP (critical awareness)
  A basic bunq MCP server (bunq-mcp by WilcoKruijer) already exists with ~8 tools.
  Finn MCP must be dramatically superior: ToolSearch, deferred loading, permission
  gates, 50 tools, webhook integration, swarm-aware resources, and audit logs.
  Never reference or import the external bunq-mcp package. Build from scratch.
🗄️ SECTION 3: Complete Data Model
TypeScript

// packages/shared/src/types/toolregistry.ts
// The tool manifest — defines ALWAYS_LOAD vs DEFER classification

type ToolLoadMode = 'ALWAYS_LOAD' | 'DEFER';
type PermissionTier = 'READ' | 'WRITE' | 'DESTRUCTIVE';

interface ToolManifestEntry {
  name: string;               // e.g. 'bunq_get_balance'
  description: string;        // Used by ToolSearch fuzzy-match
  loadMode: ToolLoadMode;
  permissionTier: PermissionTier;
  category: ToolCategory;
  tags: string[];             // Semantic tags for ToolSearch
  bunqEndpoint: string;       // The underlying bunq REST endpoint
  requiresAccountId: boolean;
}

type ToolCategory =
  | 'accounts' | 'payments' | 'cards' | 'savings'
  | 'scheduling' | 'contacts' | 'webhooks' | 'insights' | 'meta';

// packages/shared/src/types/mcp.ts
// Internal MCP call/response types used by KAIROS and BunqSwarm

interface FinnToolCall {
  toolName: string;
  args: Record<string, unknown>;
  calledBy: 'kairos' | 'swarm' | 'claude_desktop' | 'claude_code';
  sessionId: string;
}

interface FinnToolResult {
  toolName: string;
  success: boolean;
  data?: unknown;
  permissionStatus?: 'auto_approved' | 'pending_confirmation' | 'challenge_required';
  confirmationId?: string;    // For WRITE tier — must be echoed back to confirm
  challengeToken?: string;    // For DESTRUCTIVE tier
  error?: string;
}

// packages/shared/src/types/swarm.ts
// BunqSwarm agent types

type AgentName =
  | 'receipt-agent' | 'cashflow-agent' | 'risk-sentinel'
  | 'savings-agent' | 'investment-agent' | 'coach-agent'
  | 'synthesis-agent';

type AgentVerdict = 'VETO' | 'FLAG' | 'WARN' | 'HOLD' | 'APPROVE';

interface AgentVote {
  agentName: AgentName;
  verdict: AgentVerdict;
  reasoning: string;          // max 120 chars
  confidence: number;         // 0.0 - 1.0
  dataPoints: string[];       // what data triggered this verdict
}

interface DebateSession {
  id: string;
  triggerEventId: string;
  triggerType: 'large_payment' | 'bonus_received' | 'unusual_spend' | 'subscription';
  triggerAmount: number;      // EUR cents
  triggerMerchant: string;
  votes: AgentVote[];
  vetoCount: number;
  synthesis: DebateSynthesis;
  startedAt: number;
  completedAt: number;
}

interface DebateSynthesis {
  threshold: 'INTERVENE' | 'APPROVE';
  message: string;            // The message shown to user
  voiceAlert: string;         // TTS-friendly version
  recommendedAction: 'hold_as_draft' | 'push_notify' | 'voice_alert' | 'approve';
  linkedPlanId?: string;      // If a plan was created
}

// packages/shared/src/types/memory.ts
// (Identical to KAIROS Finance spec — copy verbatim)
// Transaction, Pattern, UserProfile, SavingsGoal, InvestmentPreferences,
// InterventionRecord, ExecutionPlan, PlanStep, DreamSession, Suggestion
// [Reference Section 3 of the KAIROS Finance spec for full types]

// ADDITIONS specific to Finn MCP + BunqSwarm:

interface AuditLogEntry {
  id: string;
  sessionId: string;
  calledBy: FinnToolCall['calledBy'];
  toolName: string;
  permissionTier: PermissionTier;
  permissionStatus: FinnToolResult['permissionStatus'];
  confirmationId?: string;
  inputSummary: string;       // Non-PII summary of args
  outputStatus: 'success' | 'failed' | 'pending';
  durationMs: number;
  timestamp: number;
}

interface ConfirmationRecord {
  id: string;                 // confirmationId echoed back by caller
  toolName: string;
  args: Record<string, unknown>;
  tier: 'WRITE' | 'DESTRUCTIVE';
  challengeToken?: string;
  status: 'pending' | 'confirmed' | 'expired' | 'cancelled';
  createdAt: number;
  expiresAt: number;          // +5 minutes from creation
  confirmedAt?: number;
}
🔌 SECTION 4: Finn MCP Server — Core Architecture
4.1 The McpServer with Dual Transport
TypeScript

// packages/finn-mcp/src/index.ts
// Finn MCP Server entry point.
// Supports BOTH stdio (Claude Desktop) AND Streamable HTTP (KAIROS, BunqSwarm)
// simultaneously via the same McpServer instance.

import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { StdioServerTransport } from '@modelcontextprotocol/sdk/server/stdio.js';
import { StreamableHTTPServerTransport } from '@modelcontextprotocol/sdk/server/streamableHttp.js';
import Fastify from 'fastify';
import { registerAllTools } from './server.js';
import { initializeBunqAuth } from './bunq/auth.js';

export async function startFinnMCP(): Promise<void> {
  // Step 1: Authenticate with bunq (3-step flow)
  await initializeBunqAuth();

  // Step 2: Create the single McpServer instance
  const server = new McpServer({
    name: 'finn-mcp',
    version: '1.0.0',
  });

  // Step 3: Register ALL tools (ALWAYS_LOAD + DEFER manifest)
  await registerAllTools(server);

  // Step 4: Start HTTP transport (for KAIROS + BunqSwarm + remote clients)
  const app = Fastify({ logger: false });

  app.post('/mcp', async (req, reply) => {
    const transport = new StreamableHTTPServerTransport({
      sessionIdGenerator: () => crypto.randomUUID(),
      enableJsonResponse: true,
    });
    await server.connect(transport);
    await transport.handleRequest(req.raw, reply.raw, req.body);
  });

  app.get('/mcp', async (req, reply) => {
    // SSE fallback for older clients
    const transport = new StreamableHTTPServerTransport({ ... });
    await server.connect(transport);
    await transport.handleRequest(req.raw, reply.raw);
  });

  await app.listen({ port: Number(process.env.FINN_MCP_PORT ?? 3001) });
  logger.info('Finn MCP HTTP transport listening on :3001');

  // Step 5: ALSO start stdio transport (for Claude Desktop direct connection)
  if (process.env.FINN_STDIO === 'true') {
    const stdioTransport = new StdioServerTransport();
    await server.connect(stdioTransport);
    logger.info('Finn MCP stdio transport active (Claude Desktop mode)');
  }
}
4.2 Tool Registration — ALWAYS_LOAD vs DEFER
TypeScript

// packages/finn-mcp/src/server.ts
// Registers all tools with clear ALWAYS_LOAD / DEFER separation.
// The key insight: only 5 tools are ALWAYS in the model's context.
// All others are discovered via ToolSearch — saving up to 85% token usage.

import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { z } from 'zod/v4';

// ALWAYS_LOAD TOOLS (5 max — always visible to the model)
// These are the tools the model needs on turn 1 of every conversation.
// Everything else is deferred and discovered via ToolSearch.
const ALWAYS_LOAD_TOOLS = [
  'tool_search',              // The ToolSearch meta-tool itself
  'bunq_get_balance',         // Most common first query
  'bunq_create_payment',      // Core write operation (gated)
  'bunq_create_draft_payment',// Core soft-block operation (gated)
  'bunq_freeze_card',         // Safety/emergency operation (gated)
];

export async function registerAllTools(server: McpServer): Promise<void> {
  // ── ALWAYS_LOAD: The ToolSearch meta-tool ──────────────────────────────
  server.registerTool(
    'tool_search',
    {
      title: 'ToolSearch',
      description: `Search for available bunq banking tools by capability.
                    Use this when you need a bunq operation that isn't
                    already available in your context.
                    Returns: matching tool names + full schemas for injection.
                    Examples: tool_search("get transactions"),
                              tool_search("schedule payment"),
                              tool_search("savings jar create")`,
      inputSchema: z.object({
        query: z.string().describe('Natural language description of the banking capability needed'),
        limit: z.number().optional().default(5).describe('Max tools to return (default 5)'),
      }),
    },
    async ({ query, limit }) => {
      const results = await searchTools(query, limit);
      return {
        content: [{
          type: 'text',
          text: JSON.stringify({
            query,
            matchedTools: results,
            usage: 'Call any of these tools directly by their name with the provided schema',
          }),
        }],
      };
    }
  );

  // ── ALWAYS_LOAD: bunq_get_balance ──────────────────────────────────────
  server.registerTool(
    'bunq_get_balance',
    {
      title: 'Get Account Balance',
      description: 'Get current balance and account details for one or all bunq accounts',
      inputSchema: z.object({
        accountId: z.number().optional().describe('Specific account ID, or omit for all accounts'),
      }),
    },
    async ({ accountId }) => {
      // TIER 1: READ — auto-approve
      return executeWithAudit('bunq_get_balance', 'READ', async () => {
        const session = await getValidSession();
        if (accountId) {
          return bunqClient.getMonetaryAccount(session, accountId);
        }
        return bunqClient.getAllMonetaryAccounts(session);
      });
    }
  );

  // ── ALWAYS_LOAD: bunq_create_payment ──────────────────────────────────
  server.registerTool(
    'bunq_create_payment',
    {
      title: 'Create Payment',
      description: `Execute a real money payment to an IBAN or bunq alias.
                    IMPORTANT: Returns a confirmation request first.
                    The caller MUST call bunq_confirm_execution(confirmationId) to proceed.
                    Payments are never executed immediately.`,
      inputSchema: z.object({
        amountEur: z.string().describe('Amount in EUR as decimal string, e.g. "95.50"'),
        counterpartyIban: z.string().describe('Recipient IBAN'),
        counterpartyName: z.string().describe('Recipient name'),
        description: z.string().max(140).describe('Payment description'),
        monetaryAccountId: z.number().describe('Source account ID'),
      }),
    },
    async (args) => {
      // TIER 2: WRITE — returns pending confirmation, never executes immediately
      return createPendingConfirmation('bunq_create_payment', 'WRITE', args);
    }
  );

  // ── DEFERRED TOOLS: registered with descriptions only in manifest ──────
  // Full schemas are injected by ToolSearch when requested.
  // These are NOT registered with server.registerTool() at startup.
  // They are dynamically injected when ToolSearch returns them.
  // This is the deferred loading pattern — 85% token reduction.

  // The deferred tool manifest (descriptions only — no Zod schemas loaded):
  await loadDeferredToolManifest(server);
}
4.3 The ToolSearch Engine
TypeScript

// packages/finn-mcp/src/toolsearch/engine.ts
// Fuzzy semantic search over the deferred tool manifest.
// Uses local Ollama embeddings — no cloud API.

import { TOOL_MANIFEST } from './registry.js';
import { getEmbedding } from './embeddings.js';
import { cosineSimilarity } from '../utils/math.js';

// The full manifest of all 50 bunq tools (loaded into memory at startup)
// ALWAYS_LOAD tools are excluded from ToolSearch (already in context)
const DEFERRED_TOOLS = TOOL_MANIFEST.filter(t => t.loadMode === 'DEFER');

// Pre-compute embeddings for all deferred tools at startup
let toolEmbeddings: Map<string, Float32Array>;

export async function initializeToolSearch(): Promise<void> {
  toolEmbeddings = new Map();
  for (const tool of DEFERRED_TOOLS) {
    const searchText = `${tool.name} ${tool.description} ${tool.tags.join(' ')}`;
    const embedding = await getEmbedding(searchText);
    toolEmbeddings.set(tool.name, embedding);
  }
  logger.info({ toolCount: DEFERRED_TOOLS.length }, 'ToolSearch index built');
}

export async function searchTools(
  query: string,
  limit: number = 5
): Promise<Array<{ tool: ToolManifestEntry; schema: object; similarity: number }>> {
  const queryEmbedding = await getEmbedding(query);

  const scored = DEFERRED_TOOLS.map(tool => ({
    tool,
    similarity: cosineSimilarity(queryEmbedding, toolEmbeddings.get(tool.name)!),
  }));

  const topMatches = scored
    .sort((a, b) => b.similarity - a.similarity)
    .slice(0, limit)
    .filter(m => m.similarity > 0.3); // Minimum relevance threshold

  // Dynamically load full Zod schema + handler for matched tools
  return Promise.all(topMatches.map(async match => ({
    tool: match.tool,
    schema: await loadToolSchema(match.tool.name),
    similarity: match.similarity,
  })));
}
4.4 The Complete Tool Registry (50 bunq tools)
TypeScript

// packages/finn-mcp/src/toolsearch/registry.ts
// All 50 bunq tools. 5 ALWAYS_LOAD. 45 DEFER.
// This is the complete manifest — ToolSearch indexes descriptions + tags.

export const TOOL_MANIFEST: ToolManifestEntry[] = [
  // ── ALWAYS_LOAD (5) ─────────────────────────────────────────────────────
  { name: 'tool_search',              loadMode: 'ALWAYS_LOAD', permissionTier: 'READ',
    category: 'meta', tags: ['search', 'discover', 'find', 'tool'],
    description: 'Search for available banking tools by capability description',
    bunqEndpoint: 'internal', requiresAccountId: false },

  { name: 'bunq_get_balance',         loadMode: 'ALWAYS_LOAD', permissionTier: 'READ',
    category: 'accounts', tags: ['balance', 'account', 'money', 'funds'],
    description: 'Get current account balance and account details',
    bunqEndpoint: 'GET /monetary-account', requiresAccountId: false },

  { name: 'bunq_create_payment',      loadMode: 'ALWAYS_LOAD', permissionTier: 'WRITE',
    category: 'payments', tags: ['pay', 'send', 'transfer', 'payment', 'money'],
    description: 'Send money to an IBAN (requires confirmation)',
    bunqEndpoint: 'POST /payment', requiresAccountId: true },

  { name: 'bunq_create_draft_payment',loadMode: 'ALWAYS_LOAD', permissionTier: 'WRITE',
    category: 'payments', tags: ['draft', 'hold', 'pause', 'pending', 'review'],
    description: 'Create a draft payment (held, not executed — requires app approval)',
    bunqEndpoint: 'POST /draft-payment', requiresAccountId: true },

  { name: 'bunq_freeze_card',         loadMode: 'ALWAYS_LOAD', permissionTier: 'DESTRUCTIVE',
    category: 'cards', tags: ['freeze', 'block', 'card', 'lock', 'security', 'emergency'],
    description: 'Freeze a card immediately (requires 2-step confirmation)',
    bunqEndpoint: 'PUT /card', requiresAccountId: false },

  // ── ACCOUNTS (DEFER) ─────────────────────────────────────────────────────
  { name: 'bunq_list_accounts',       loadMode: 'DEFER', permissionTier: 'READ',
    category: 'accounts', tags: ['accounts', 'list', 'all', 'overview'],
    description: 'List all monetary accounts with types and balances',
    bunqEndpoint: 'GET /monetary-account', requiresAccountId: false },

  { name: 'bunq_get_account_details', loadMode: 'DEFER', permissionTier: 'READ',
    category: 'accounts', tags: ['account', 'details', 'iban', 'info'],
    description: 'Get detailed information about a specific account including IBAN',
    bunqEndpoint: 'GET /monetary-account/{id}', requiresAccountId: true },

  { name: 'bunq_update_account',      loadMode: 'DEFER', permissionTier: 'WRITE',
    category: 'accounts', tags: ['update', 'rename', 'account', 'description'],
    description: 'Update account description or settings',
    bunqEndpoint: 'PUT /monetary-account', requiresAccountId: true },

  // ── PAYMENTS (DEFER) ─────────────────────────────────────────────────────
  { name: 'bunq_list_transactions',   loadMode: 'DEFER', permissionTier: 'READ',
    category: 'payments', tags: ['transactions', 'history', 'payments', 'list', 'spending'],
    description: 'List payment transactions with optional date range and count filters',
    bunqEndpoint: 'GET /payment', requiresAccountId: true },

  { name: 'bunq_get_transaction',     loadMode: 'DEFER', permissionTier: 'READ',
    category: 'payments', tags: ['transaction', 'payment', 'detail', 'single'],
    description: 'Get details of a specific payment transaction',
    bunqEndpoint: 'GET /payment/{id}', requiresAccountId: true },

  { name: 'bunq_update_payment_description', loadMode: 'DEFER', permissionTier: 'WRITE',
    category: 'payments', tags: ['label', 'tag', 'note', 'categorize', 'receipt', 'description'],
    description: 'Update the description/label of an existing payment (for receipt logging)',
    bunqEndpoint: 'PUT /payment/{id}', requiresAccountId: true },

  { name: 'bunq_internal_transfer',   loadMode: 'DEFER', permissionTier: 'WRITE',
    category: 'payments', tags: ['transfer', 'internal', 'own', 'between', 'jar', 'savings'],
    description: 'Transfer money between your own bunq accounts or savings jars',
    bunqEndpoint: 'POST /payment', requiresAccountId: true },

  { name: 'bunq_request_payment',     loadMode: 'DEFER', permissionTier: 'WRITE',
    category: 'payments', tags: ['request', 'ask', 'receive', 'invoice'],
    description: 'Request money from another user or external party',
    bunqEndpoint: 'POST /request-inquiry', requiresAccountId: true },

  { name: 'bunq_list_payment_requests', loadMode: 'DEFER', permissionTier: 'READ',
    category: 'payments', tags: ['requests', 'pending', 'incoming', 'money requests'],
    description: 'List pending payment requests (incoming and outgoing)',
    bunqEndpoint: 'GET /request-inquiry', requiresAccountId: true },

  { name: 'bunq_confirm_execution',   loadMode: 'DEFER', permissionTier: 'WRITE',
    category: 'payments', tags: ['confirm', 'execute', 'approve', 'proceed'],
    description: 'Confirm a pending WRITE operation using its confirmationId',
    bunqEndpoint: 'internal', requiresAccountId: false },

  { name: 'bunq_cancel_confirmation', loadMode: 'DEFER', permissionTier: 'READ',
    category: 'payments', tags: ['cancel', 'abort', 'decline', 'reject'],
    description: 'Cancel a pending confirmation before it expires',
    bunqEndpoint: 'internal', requiresAccountId: false },

  // ── SAVINGS (DEFER) ──────────────────────────────────────────────────────
  { name: 'bunq_list_savings_goals',  loadMode: 'DEFER', permissionTier: 'READ',
    category: 'savings', tags: ['savings', 'goals', 'jars', 'list', 'funds'],
    description: 'List all savings goals and jars with current amounts and targets',
    bunqEndpoint: 'GET /savings-goal', requiresAccountId: true },

  { name: 'bunq_create_savings_jar',  loadMode: 'DEFER', permissionTier: 'WRITE',
    category: 'savings', tags: ['create', 'savings', 'jar', 'goal', 'new', 'fund'],
    description: 'Create a new savings goal or jar with target amount and date',
    bunqEndpoint: 'POST /savings-goal', requiresAccountId: true },

  { name: 'bunq_get_savings_jar',     loadMode: 'DEFER', permissionTier: 'READ',
    category: 'savings', tags: ['savings', 'jar', 'detail', 'progress', 'balance'],
    description: 'Get details and current progress of a specific savings jar',
    bunqEndpoint: 'GET /savings-goal/{id}', requiresAccountId: true },

  { name: 'bunq_delete_savings_jar',  loadMode: 'DEFER', permissionTier: 'DESTRUCTIVE',
    category: 'savings', tags: ['delete', 'remove', 'savings', 'jar', 'close'],
    description: 'Delete/close a savings jar (returns funds to main account)',
    bunqEndpoint: 'DELETE /savings-goal/{id}', requiresAccountId: true },

  { name: 'bunq_auto_save_rule',      loadMode: 'DEFER', permissionTier: 'WRITE',
    category: 'savings', tags: ['auto-save', 'rule', 'automatic', 'recurring', 'savings'],
    description: 'Set up automatic savings rule (round-up, fixed amount, or percentage)',
    bunqEndpoint: 'POST /auto-save', requiresAccountId: true },

  // ── SCHEDULING (DEFER) ───────────────────────────────────────────────────
  { name: 'bunq_schedule_payment',    loadMode: 'DEFER', permissionTier: 'WRITE',
    category: 'scheduling', tags: ['schedule', 'recurring', 'future', 'date', 'automatic'],
    description: 'Schedule a one-time or recurring payment for a future date',
    bunqEndpoint: 'POST /schedule-payment', requiresAccountId: true },

  { name: 'bunq_list_scheduled',      loadMode: 'DEFER', permissionTier: 'READ',
    category: 'scheduling', tags: ['scheduled', 'upcoming', 'future', 'recurring', 'list'],
    description: 'List all scheduled and recurring payments',
    bunqEndpoint: 'GET /schedule-payment', requiresAccountId: true },

  { name: 'bunq_cancel_scheduled',    loadMode: 'DEFER', permissionTier: 'DESTRUCTIVE',
    category: 'scheduling', tags: ['cancel', 'stop', 'remove', 'scheduled', 'recurring'],
    description: 'Cancel a scheduled or recurring payment',
    bunqEndpoint: 'DELETE /schedule-payment/{id}', requiresAccountId: true },

  // ── CARDS (DEFER) ────────────────────────────────────────────────────────
  { name: 'bunq_list_cards',          loadMode: 'DEFER', permissionTier: 'READ',
    category: 'cards', tags: ['cards', 'list', 'debit', 'credit', 'all'],
    description: 'List all cards linked to the account',
    bunqEndpoint: 'GET /card', requiresAccountId: false },

  { name: 'bunq_get_card_limits',     loadMode: 'DEFER', permissionTier: 'READ',
    category: 'cards', tags: ['limit', 'spending', 'card', 'atm', 'online'],
    description: 'Get spending limits for a specific card',
    bunqEndpoint: 'GET /card/{id}', requiresAccountId: false },

  { name: 'bunq_set_card_limits',     loadMode: 'DEFER', permissionTier: 'WRITE',
    category: 'cards', tags: ['set', 'change', 'limit', 'card', 'spending'],
    description: 'Update spending limits on a card',
    bunqEndpoint: 'PUT /card/{id}', requiresAccountId: false },

  { name: 'bunq_unfreeze_card',       loadMode: 'DEFER', permissionTier: 'WRITE',
    category: 'cards', tags: ['unfreeze', 'unlock', 'activate', 'card', 'enable'],
    description: 'Unfreeze a previously frozen card',
    bunqEndpoint: 'PUT /card/{id}', requiresAccountId: false },

  { name: 'bunq_card_transactions',   loadMode: 'DEFER', permissionTier: 'READ',
    category: 'cards', tags: ['card', 'transactions', 'purchases', 'pos', 'atm'],
    description: 'Get recent card transactions (POS, ATM, online)',
    bunqEndpoint: 'GET /mastercard-action', requiresAccountId: true },

  // ── CONTACTS (DEFER) ─────────────────────────────────────────────────────
  { name: 'bunq_list_contacts',       loadMode: 'DEFER', permissionTier: 'READ',
    category: 'contacts', tags: ['contacts', 'counterparties', 'recipients', 'list'],
    description: 'List known contacts and payment counterparties',
    bunqEndpoint: 'GET /contact', requiresAccountId: false },

  { name: 'bunq_get_top_counterparties', loadMode: 'DEFER', permissionTier: 'READ',
    category: 'contacts', tags: ['top', 'frequent', 'counterparties', 'often', 'recent'],
    description: 'Get most frequent payment recipients based on transaction history',
    bunqEndpoint: 'GET /payment', requiresAccountId: true },

  { name: 'bunq_lookup_iban',         loadMode: 'DEFER', permissionTier: 'READ',
    category: 'contacts', tags: ['lookup', 'iban', 'find', 'user', 'alias'],
    description: 'Look up a bunq user by IBAN, email, or phone number',
    bunqEndpoint: 'GET /payment-service-provider-credit-party',
    requiresAccountId: false },

  // ── WEBHOOKS (DEFER) ─────────────────────────────────────────────────────
  { name: 'bunq_register_webhook',    loadMode: 'DEFER', permissionTier: 'WRITE',
    category: 'webhooks', tags: ['webhook', 'register', 'notify', 'events', 'real-time'],
    description: 'Register a webhook URL for real-time event notifications',
    bunqEndpoint: 'POST /notification-filter-url', requiresAccountId: true },

  { name: 'bunq_list_webhooks',       loadMode: 'DEFER', permissionTier: 'READ',
    category: 'webhooks', tags: ['webhooks', 'list', 'registered', 'notifications'],
    description: 'List all registered webhook URLs',
    bunqEndpoint: 'GET /notification-filter-url', requiresAccountId: true },

  { name: 'bunq_delete_webhook',      loadMode: 'DEFER', permissionTier: 'DESTRUCTIVE',
    category: 'webhooks', tags: ['delete', 'remove', 'webhook', 'unregister'],
    description: 'Remove a registered webhook URL',
    bunqEndpoint: 'DELETE /notification-filter-url/{id}', requiresAccountId: true },

  // ── INSIGHTS (DEFER) ─────────────────────────────────────────────────────
  { name: 'bunq_spending_by_category', loadMode: 'DEFER', permissionTier: 'READ',
    category: 'insights', tags: ['category', 'spending', 'analysis', 'breakdown', 'food', 'transport'],
    description: 'Get spending breakdown by merchant category for a date range',
    bunqEndpoint: 'GET /payment', requiresAccountId: true },

  { name: 'bunq_monthly_summary',     loadMode: 'DEFER', permissionTier: 'READ',
    category: 'insights', tags: ['monthly', 'summary', 'income', 'expenses', 'net', 'overview'],
    description: 'Get monthly income vs expenses summary',
    bunqEndpoint: 'GET /payment', requiresAccountId: true },

  { name: 'bunq_merchant_history',    loadMode: 'DEFER', permissionTier: 'READ',
    category: 'insights', tags: ['merchant', 'history', 'subscription', 'vendor', 'frequency'],
    description: 'Get all transactions with a specific merchant (by name or MCC)',
    bunqEndpoint: 'GET /payment', requiresAccountId: true },

  { name: 'bunq_cashflow_forecast',   loadMode: 'DEFER', permissionTier: 'READ',
    category: 'insights', tags: ['cashflow', 'forecast', 'future', 'predict', 'upcoming', 'bills'],
    description: 'Generate 30-day cashflow forecast based on recurring payments',
    bunqEndpoint: 'GET /payment', requiresAccountId: true },

  { name: 'bunq_export_statement',    loadMode: 'DEFER', permissionTier: 'READ',
    category: 'insights', tags: ['export', 'statement', 'CSV', 'PDF', 'report', 'download'],
    description: 'Export account statement for a date range in CSV or PDF format',
    bunqEndpoint: 'POST /customer-statement', requiresAccountId: true },

  { name: 'bunq_detect_subscriptions', loadMode: 'DEFER', permissionTier: 'READ',
    category: 'insights', tags: ['subscriptions', 'recurring', 'detect', 'monthly', 'streaming'],
    description: 'Detect all recurring subscription charges from transaction history',
    bunqEndpoint: 'GET /payment', requiresAccountId: true },

  { name: 'bunq_unusual_transactions', loadMode: 'DEFER', permissionTier: 'READ',
    category: 'insights', tags: ['unusual', 'anomaly', 'fraud', 'suspicious', 'different'],
    description: 'Identify transactions that deviate significantly from spending patterns',
    bunqEndpoint: 'GET /payment', requiresAccountId: true },

  // Additional tools up to 50 total omitted for brevity — implement all categories:
  // bunq_batch_payment, bunq_get_user_info, bunq_update_spending_limit,
  // bunq_get_exchange_rate, bunq_currency_transfer, bunq_set_avatar, etc.
];
4.5 The Permission Gate
TypeScript

// packages/finn-mcp/src/permission-gate/gate.ts
// Every tool call passes through this gate before execution.
// The gate is the enforcement mechanism for the 3-tier permission system.

export async function executeWithPermissionGate<T>(
  toolName: string,
  tier: PermissionTier,
  args: Record<string, unknown>,
  executor: () => Promise<T>,
  calledBy: FinnToolCall['calledBy']
): Promise<FinnToolResult> {
  const auditId = await createAuditEntry(toolName, tier, calledBy, args);

  switch (tier) {
    case 'READ': {
      // Auto-approve: execute immediately, log result
      const data = await executor();
      await resolveAuditEntry(auditId, 'success');
      return { toolName, success: true, data, permissionStatus: 'auto_approved' };
    }

    case 'WRITE': {
      // Create pending confirmation — DO NOT execute
      const confirmationId = crypto.randomUUID();
      await createConfirmationRecord({
        id: confirmationId,
        toolName,
        args,
        tier: 'WRITE',
        status: 'pending',
        createdAt: Date.now(),
        expiresAt: Date.now() + 5 * 60 * 1000,
      });
      await resolveAuditEntry(auditId, 'pending');
      return {
        toolName,
        success: true,
        permissionStatus: 'pending_confirmation',
        confirmationId,
        data: {
          message: `This operation requires confirmation. Call bunq_confirm_execution with confirmationId: "${confirmationId}"`,
          operation: toolName,
          args: sanitizeForDisplay(args),
          expiresIn: '5 minutes',
        },
      };
    }

    case 'DESTRUCTIVE': {
      // Two-step: issue challenge token, require echo-back
      const challengeToken = generateChallengeToken();
      const confirmationId = crypto.randomUUID();
      await createConfirmationRecord({
        id: confirmationId,
        toolName,
        args,
        tier: 'DESTRUCTIVE',
        challengeToken,
        status: 'pending',
        createdAt: Date.now(),
        expiresAt: Date.now() + 5 * 60 * 1000,
      });
      return {
        toolName,
        success: true,
        permissionStatus: 'challenge_required',
        confirmationId,
        challengeToken,
        data: {
          message: `DESTRUCTIVE OPERATION: ${getDestructiveWarning(toolName)}`,
          challengeToken,
          instruction: `To proceed, call bunq_confirm_execution with confirmationId: "${confirmationId}" AND challengeToken: "${challengeToken}"`,
        },
      };
    }
  }
}

// Called by bunq_confirm_execution tool:
export async function executeConfirmedOperation(
  confirmationId: string,
  challengeToken?: string
): Promise<FinnToolResult> {
  const record = await getConfirmationRecord(confirmationId);

  if (!record) throw new Error(`Confirmation ${confirmationId} not found`);
  if (record.status !== 'pending') throw new Error(`Confirmation already ${record.status}`);
  if (Date.now() > record.expiresAt) {
    await updateConfirmationStatus(confirmationId, 'expired');
    throw new Error('Confirmation expired — please retry the operation');
  }
  if (record.tier === 'DESTRUCTIVE' && record.challengeToken !== challengeToken) {
    throw new Error('Invalid challenge token');
  }

  await updateConfirmationStatus(confirmationId, 'confirmed');

  // NOW execute the actual bunq API call
  const executor = getToolExecutor(record.toolName);
  const data = await executor(record.args);
  return { toolName: record.toolName, success: true, data, permissionStatus: 'auto_approved' };
}
🤖 SECTION 5: BunqSwarm — The Intelligence Layer
5.1 Finn MCP Client (used by all swarm agents)
TypeScript

// packages/bunqswarm/src/finn-client/index.ts
// The MCP client that connects BunqSwarm agents to Finn MCP.
// This is the ONLY way swarm agents interact with bunq data.

import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

class FinnMCPClient {
  private client: Client;
  private connected = false;

  async connect(): Promise<void> {
    const transport = new StreamableHTTPClientTransport(
      new URL(`http://localhost:${process.env.FINN_MCP_PORT ?? 3001}/mcp`)
    );
    this.client = new Client({ name: 'bunqswarm', version: '1.0.0' });
    await this.client.connect(transport);
    this.connected = true;
    logger.info('BunqSwarm connected to Finn MCP');
  }

  async callTool(toolName: string, args: Record<string, unknown>): Promise<unknown> {
    if (!this.connected) await this.connect();
    const result = await this.client.callTool({ name: toolName, arguments: args });
    return JSON.parse((result.content[0] as { text: string }).text);
  }

  // High-level helper: search for tools, then call the best match
  async searchAndCall(
    query: string,
    args: Record<string, unknown>
  ): Promise<unknown> {
    const searchResult = await this.callTool('tool_search', { query }) as {
      matchedTools: Array<{ name: string }>;
    };
    if (!searchResult.matchedTools.length) {
      throw new Error(`No tools found for query: ${query}`);
    }
    return this.callTool(searchResult.matchedTools[0].name, args);
  }
}

// Singleton per package
export const finnClient = new FinnMCPClient();
5.2 The Orchestrator Agent
TypeScript

// packages/bunqswarm/src/orchestrator/index.ts
// The master orchestrator. Receives bunq events (forwarded from KAIROS
// via an internal event), decides which agents to invoke, runs debates
// for high-stakes decisions, and produces a synthesis.

import { finnClient } from '../finn-client/index.js';
import { runDebate } from './debate-engine.js';
import { DEBATE_AGENTS } from '../agents/index.js';

interface OrchestratorInput {
  eventType: 'large_payment_detected' | 'bonus_received' | 'unusual_spend'
           | 'subscription_charged' | 'low_balance' | 'rent_proximity';
  transaction?: Transaction;
  currentBalance: number;
  userId: string;
}

export async function orchestrate(
  input: OrchestratorInput
): Promise<DebateSession> {
  logger.info({ eventType: input.eventType }, 'Orchestrator invoked');

  // Step 1: Enrich with Finn MCP data (READ operations — auto-approved)
  const [accounts, recentTransactions, scheduledPayments] = await Promise.all([
    finnClient.callTool('bunq_get_balance', {}),
    finnClient.callTool('bunq_list_transactions', {
      accountId: input.transaction?.monetaryAccountId,
      count: 50,
    }),
    finnClient.callTool('tool_search', { query: 'scheduled upcoming payments' })
      .then(r => finnClient.callTool((r as any).matchedTools[0].name, {})),
  ]);

  // Step 2: Select relevant agents for this event type
  const relevantAgents = selectAgentsForEvent(input.eventType);

  // Step 3: Run the debate
  const debate = await runDebate({
    agents: relevantAgents,
    context: {
      event: input,
      accounts,
      recentTransactions,
      scheduledPayments,
    },
  });

  // Step 4: If debate recommends intervention, trigger via KAIROS event bus
  if (debate.synthesis.threshold === 'INTERVENE') {
    await emitInterventionEvent(debate);
  }

  return debate;
}

function selectAgentsForEvent(
  eventType: OrchestratorInput['eventType']
): AgentName[] {
  // Each event type activates a specific subset of agents
  const agentMap: Record<OrchestratorInput['eventType'], AgentName[]> = {
    large_payment_detected: ['cashflow-agent', 'investment-agent', 'coach-agent',
                             'risk-sentinel', 'savings-agent'],
    bonus_received:         ['investment-agent', 'savings-agent', 'cashflow-agent'],
    unusual_spend:          ['risk-sentinel', 'coach-agent', 'cashflow-agent'],
    subscription_charged:   ['savings-agent', 'cashflow-agent', 'risk-sentinel'],
    low_balance:            ['cashflow-agent', 'savings-agent', 'risk-sentinel'],
    rent_proximity:         ['cashflow-agent', 'risk-sentinel'],
  };
  return agentMap[eventType];
}
5.3 The Debate Engine
TypeScript

// packages/bunqswarm/src/orchestrator/debate-engine.ts
// The Financial Debate: each agent votes independently with bounded context.
// Synthesis Agent resolves conflicts and produces the final recommendation.

interface DebateInput {
  agents: AgentName[];
  context: DebateContext;
}

interface DebateContext {
  event: OrchestratorInput;
  accounts: unknown;
  recentTransactions: unknown;
  scheduledPayments: unknown;
}

export async function runDebate(input: DebateInput): Promise<DebateSession> {
  const sessionId = crypto.randomUUID();
  const startedAt = Date.now();

  // Run all agents in PARALLEL — they must not see each other's reasoning
  // Each agent gets a DIFFERENT slice of context (bounded)
  const votes = await Promise.all(
    input.agents.map(agentName =>
      runSingleAgent(agentName, input.context)
    )
  );

  // Count vetoes
  const vetoCount = votes.filter(v =>
    v.verdict === 'VETO' || v.verdict === 'FLAG'
  ).length;

  // Synthesis Agent sees ALL votes (it's the resolver)
  const synthesis = await runSynthesisAgent(votes, input.context, vetoCount);

  return {
    id: sessionId,
    triggerEventId: input.context.event.transaction?.id ?? 'manual',
    triggerType: mapEventToTriggerType(input.context.event.eventType),
    triggerAmount: input.context.event.transaction?.amount ?? 0,
    triggerMerchant: input.context.event.transaction?.counterpartyName ?? 'Unknown',
    votes,
    vetoCount,
    synthesis,
    startedAt,
    completedAt: Date.now(),
  };
}

async function runSingleAgent(
  agentName: AgentName,
  context: DebateContext
): Promise<AgentVote> {
  const agentContext = buildBoundedContext(agentName, context);
  const systemPrompt = getAgentSystemPrompt(agentName);

  const client = new Anthropic();
  const response = await client.messages.create({
    model: 'claude-haiku-4-5',
    max_tokens: 200,
    system: systemPrompt,
    messages: [{
      role: 'user',
      content: `Analyze this financial event and cast your vote.
                Event context: ${JSON.stringify(agentContext)}
                
                Respond ONLY in this JSON format:
                {
                  "verdict": "VETO" | "FLAG" | "WARN" | "HOLD" | "APPROVE",
                  "reasoning": "max 120 characters",
                  "confidence": 0.0-1.0,
                  "dataPoints": ["specific data point 1", "specific data point 2"]
                }`
    }]
  });

  const vote = JSON.parse(response.content[0].text);
  return { agentName, ...vote };
}

// Agent system prompts — each encodes a specialist perspective
const AGENT_SYSTEM_PROMPTS: Record<AgentName, string> = {
  'receipt-agent': `You are a Receipt Specialist. You analyze transactions
    for categorization accuracy, merchant authenticity, and receipt matching.
    You VETO transactions from merchants that look suspicious or unrecognized.`,

  'cashflow-agent': `You are a Cashflow Guardian. You care only about one thing:
    will this person have enough money for their fixed obligations?
    You VETO any transaction that leaves less than 20% of monthly rent in the account.
    You FLAG any transaction that leaves less than 30% of monthly rent.`,

  'investment-agent': `You are an Investment Advisor. You track the user's
    investment goals and flag when spending undermines long-term wealth building.
    You VETO transactions that would prevent hitting the current month's investment target.
    You FLAG transactions that reduce savings rate below the user's stated goal.`,

  'coach-agent': `You are a Behavioral Finance Coach. You analyze spending
    psychology — time of day, day of week, stress indicators, impulse patterns.
    You FLAG purchases made after 9pm at unfamiliar merchants.
    You WARN when the user has made 3+ unplanned purchases this week.`,

  'risk-sentinel': `You are a Fraud and Risk Sentinel. You detect anomalies:
    first-time merchants, unusual amounts, atypical timing, geographic mismatches.
    You VETO transactions that match known fraud patterns.
    You HOLD first-time high-value transactions until manual review.`,

  'savings-agent': `You are a Savings Optimization Specialist. You track all
    savings jars and goals. You WARN when a transaction reduces savings rate below
    the minimum needed to hit goals by target dates. You suggest partial coverage
    from relevant savings jars when appropriate.`,

  'synthesis-agent': `You are the Financial Synthesis Agent. You have received
    votes from all specialist agents. Your job is to:
    1. Resolve conflicts between agents
    2. Weight votes by agent confidence and relevance
    3. Produce a final recommendation and user-facing message
    4. Keep the message empathetic and actionable (max 2 sentences)
    Intervene threshold: 3+ VETO/FLAG votes OR any single HIGH_CONFIDENCE VETO.`,
};

function buildBoundedContext(
  agentName: AgentName,
  context: DebateContext
): Record<string, unknown> {
  // Each agent sees ONLY what it needs — no full context dump
  switch (agentName) {
    case 'cashflow-agent':
      return {
        currentBalanceEur: context.accounts,
        upcomingPayments: context.scheduledPayments,
        transactionAmountEur: context.event.transaction?.amount,
        daysUntilMonthEnd: getDaysUntilMonthEnd(),
      };
    case 'investment-agent':
      return {
        monthlySpendSoFar: calculateMonthlySpend(context.recentTransactions),
        investmentGoal: null, // from user profile
        transactionAmountEur: context.event.transaction?.amount,
      };
    case 'coach-agent':
      return {
        transactionHour: new Date().getHours(),
        transactionDayOfWeek: new Date().getDay(),
        merchantIsNew: true, // computed
        purchasesThisWeek: countRecentPurchases(context.recentTransactions, 7),
        transactionAmountEur: context.event.transaction?.amount,
      };
    // ... etc for each agent
  }
}
5.4 The Full Swarm — Demo Debug Output
This is what the frontend's SwarmDebateCard displays in real-time:

text

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🏦 BUNQSWARM DEBATE — Triggered by: €2,400 payment to "Luxury Sofa Co."
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

[Tool called: tool_search("upcoming scheduled payments")]
[ToolSearch matched: bunq_cashflow_forecast → injecting schema]
[Tool called: bunq_cashflow_forecast({ accountId: 1234, days: 30 })]
[Finn MCP → bunq REST → response: €47 remaining after rent]

AGENT VOTES (running in parallel):
  💰 CashflowAgent:    VETO    (0.94) "Post-payment balance €47. Rent in 6 days. Critical."
  📈 InvestmentAgent:  VETO    (0.87) "Investment goal €600 behind this month."
  🧠 CoachAgent:       FLAG    (0.72) "10pm purchase. 3rd unplanned spend this week."
  🔍 RiskSentinel:     HOLD    (0.81) "First visit to Luxury Sofa Co. High-value."
  🪙 SavingsAgent:     WARN    (0.65) "Furniture jar has €340 — partial coverage only."

VETO COUNT: 3 → INTERVENTION THRESHOLD CROSSED

SYNTHESIS (claude-opus-4-5):
  "Big purchase alert! 3 of your financial advisors flagged this —
   you'd have €47 until rent in 6 days. Want to sleep on it?"

ACTION: bunq_create_draft_payment called → payment HELD, not executed.
INTERVENTION: Push notification + voice alert dispatched via KAIROS.
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
⚡ SECTION 6: KAIROS Client — The Application Layer
The KAIROS Client is architecturally identical to the standalone KAIROS Finance daemon, with one critical difference: every bunq interaction goes through Finn MCP tool calls instead of direct REST API calls.

TypeScript

// packages/kairos-client/src/finn-client/index.ts
// KAIROS's MCP client — identical pattern to BunqSwarm's finn-client
// but with different calledBy identifier for audit logging

import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

class KairosFinnClient {
  private client: Client;

  async connect(): Promise<void> {
    const transport = new StreamableHTTPClientTransport(
      new URL(`http://localhost:${process.env.FINN_MCP_PORT ?? 3001}/mcp`)
    );
    this.client = new Client({ name: 'kairos-client', version: '1.0.0' });
    await this.client.connect(transport);
  }

  // High-level wrappers for KAIROS's most-used operations:

  async getBalance(accountId?: number): Promise<number> {
    const result = await this.callTool('bunq_get_balance', { accountId }) as { balance: number };
    return result.balance;
  }

  async getTransactions(accountId: number, count = 50): Promise<Transaction[]> {
    return this.callTool('bunq_list_transactions', { accountId, count }) as Promise<Transaction[]>;
  }

  async createPendingPayment(args: PaymentArgs): Promise<FinnToolResult> {
    // Returns pending_confirmation — NEVER executes immediately
    return this.callTool('bunq_create_payment', args) as Promise<FinnToolResult>;
  }

  async confirmExecution(confirmationId: string, challengeToken?: string): Promise<FinnToolResult> {
    return this.callTool('bunq_confirm_execution', { confirmationId, challengeToken })
      as Promise<FinnToolResult>;
  }

  async createDraftPayment(args: PaymentArgs): Promise<FinnToolResult> {
    return this.callTool('bunq_create_draft_payment', args) as Promise<FinnToolResult>;
  }

  async searchAndCallTool(query: string, args: Record<string, unknown>): Promise<unknown> {
    const searchResult = await this.callTool('tool_search', { query });
    const topTool = (searchResult as any).matchedTools[0];
    return this.callTool(topTool.name, args);
  }

  private async callTool(name: string, args: Record<string, unknown>): Promise<unknown> {
    const result = await this.client.callTool({ name, arguments: args });
    const text = (result.content[0] as { text: string }).text;
    const parsed = JSON.parse(text) as FinnToolResult;
    if (!parsed.success) throw new Error(`Finn tool ${name} failed: ${parsed.error}`);
    return parsed.data;
  }
}

export const finnClient = new KairosFinnClient();
Everything else in KAIROS Client is identical to the standalone KAIROS Finance spec (heartbeat loop, pattern brain, dream mode, intervention engine, voice pipeline, receipt pipeline, SQLite memory, WebSocket push). The only difference throughout all of those modules is:

Replace every bunqClient.getX() call with finnClient.callTool('bunq_get_x', {...})
Replace every bunqClient.postX() call with finnClient.callTool('bunq_create_x', {...}) which returns a pending_confirmation result
The voice pipeline's executePlan() function calls finnClient.confirmExecution(confirmationId) instead of calling bunq REST directly
The heartbeat loop uses finnClient.getBalance() and finnClient.getTransactions() for its Recall phase
🌐 SECTION 7: Frontend — New Components
The Finn MCP + BunqSwarm + KAIROS frontend has three additional components beyond the original KAIROS Finance frontend:

7.1 SwarmDebateCard.tsx
TypeScript

// Shows the real-time swarm debate as it happens.
// Connects to /ws/:userId and listens for 'debate_update' events.
// Displays:
//   - Each agent's name + verdict pill (VETO=red, FLAG=orange, WARN=yellow,
//     HOLD=blue, APPROVE=green)
//   - Agent reasoning (max 120 chars per agent)
//   - Live veto count: "3/5 agents flagging this"
//   - Synthesis message when debate completes
//   - Action buttons: "Hold as draft" | "Proceed anyway" | "Dismiss"
// Animation: agents appear sequentially as votes come in (staggered 200ms)
7.2 ToolSearchLog.tsx
TypeScript

// A real-time log of Finn MCP tool calls — the "transparency layer"
// This is the component that makes judges lean forward.
// Shows:
//   - "🔍 ToolSearch called: 'upcoming payments'"
//   - "→ Matched: bunq_cashflow_forecast (0.89 similarity)"
//   - "⚡ bunq_cashflow_forecast executed → €47 remaining after rent"
//   - Color-coded by permission tier (READ=green, WRITE=yellow, DESTRUCTIVE=red)
//   - Collapsible — shows last 5 calls by default
// WebSocket source: /ws/:userId → 'tool_call' events
7.3 AgentStatusBar.tsx
TypeScript

// A horizontal bar at the top of the screen showing all 7 swarm agents.
// Each agent has a dot indicator:
//   - Grey: idle
//   - Pulsing blue: currently reasoning
//   - Green: voted APPROVE
//   - Red: voted VETO/FLAG
//   - Yellow: voted WARN
// When a debate is active: all relevant agent dots light up in sequence.
// Shows the current dominant action: "3 agents vetoing this purchase"
🏗️ SECTION 8: Build Phases
text

PHASE 0: Scaffold (30 mins)
  Task 0.1: Monorepo with Turborepo — all 5 packages
  Task 0.2: CLAUDE.md at root
  Task 0.3: All shared types (toolregistry.ts, mcp.ts, swarm.ts, memory.ts, events.ts)
  Task 0.4: SQLite migrations for KAIROS memory layer (identical to standalone spec)
  Task 0.5: .env.example with all variables

PHASE 1: Finn MCP Server — Authentication + Transport (45 mins)
  Task 1.1: bunq authentication (identical to standalone spec: install→device→session)
  Task 1.2: RSA-SHA256 request signer
  Task 1.3: bunq REST client (typed fetch wrapper)
  Task 1.4: Finn MCP Server with dual transport (HTTP + stdio)
  Task 1.5: Permission gate (READ/WRITE/DESTRUCTIVE + confirmation records)
  Task 1.6: Audit log

PHASE 2: Finn MCP — Tool Registry + ToolSearch (60 mins)
  Task 2.1: Full TOOL_MANIFEST (all 50 tools from Section 4.4)
  Task 2.2: ToolSearch engine (Ollama embeddings + cosine similarity)
  Task 2.3: Pre-compute tool embeddings at startup
  Task 2.4: Register ALWAYS_LOAD tools (5) with full Zod schemas + handlers
  Task 2.5: Implement deferred tool dynamic loading (load Zod schema on ToolSearch match)
  Task 2.6: Implement all 50 tool handlers (bunq REST calls behind each)
  Task 2.7: Webhook receiver route (IP validation + event routing)
  Task 2.8: MCP Resources: account-summary + spending-patterns (read-only context)

PHASE 3: BunqSwarm (60 mins)
  Task 3.1: FinnMCPClient for BunqSwarm (connect → callTool wrapper)
  Task 3.2: All 7 agent system prompts + bounded context builders
  Task 3.3: Debate engine (parallel agent invocation + vote aggregation)
  Task 3.4: Synthesis agent (claude-opus-4-5, resolves conflicts)
  Task 3.5: Orchestrator (event routing → agent selection → debate → emission)
  Task 3.6: Debate log (SQLite persistence)

PHASE 4: KAIROS Heartbeat + Memory (45 mins)
  Task 4.1: FinnMCPClient for KAIROS (identical pattern, different name)
  Task 4.2: KAIROS heartbeat loop using finnClient.getBalance() + getTransactions()
  Task 4.3: Pattern Brain (SQLite + sqlite-vec, identical to standalone spec)
  Task 4.4: Pattern learning + refinement

PHASE 5: Dream Mode (30 mins)
  Task 5.1: Dream worker (forked child process, identical to standalone spec)
  Task 5.2: Dream worker uses finnClient to read transaction data from Finn MCP
  Task 5.3: node-cron 2am schedule

PHASE 6: Intervention Engine + Voice + Receipt (45 mins)
  Task 6.1: Intervention engine (receives events from both KAIROS heartbeat AND BunqSwarm)
  Task 6.2: Voice pipeline (Whisper → Plan → finnClient.createPendingPayment() → confirm)
  Task 6.3: Receipt pipeline (Vision → extract → finnClient.callTool('bunq_internal_transfer') → confirm)
  Task 6.4: All intervention handlers

PHASE 7: API Routes + WebSocket (20 mins)
  Task 7.1: Fastify routes (voice, receipt, plan-confirm, intervention-respond, status)
  Task 7.2: WebSocket server (broadcasts: intervention_fired, debate_update, tool_call, dream_briefing)
  Task 7.3: Daemon startup sequence (9-step boot including Finn MCP connection)

PHASE 8: Frontend (60 mins)
  Task 8.1: VoiceOrb + useVoice (identical to standalone spec)
  Task 8.2: InterventionCard + useFinnWebSocket (enhanced — listens for debate events too)
  Task 8.3: SwarmDebateCard (new — real-time debate display with agent pills)
  Task 8.4: ToolSearchLog (new — live tool call transparency log)
  Task 8.5: AgentStatusBar (new — 7 agent status indicators)
  Task 8.6: ReceiptScanner, DreamBriefing, ConfirmationModal (identical to standalone)
  Task 8.7: App.tsx — full layout with all components

PHASE 9: Integration + Demo Polish (30 mins)
  Task 9.1: Demo seed script (90-day transaction history + planted anomalies)
  Task 9.2: Claude Desktop MCP config (mcp_config.json for judges)
  Task 9.3: Tunnel setup (cloudflared for bunq webhook delivery)
  Task 9.4: Full demo walk-through (3-minute script from Section 9)
🔌 SECTION 9: The Claude Desktop Config — The Killer Demo Moment
This file makes Finn MCP connectable by ANY MCP client. For the demo: open Claude Desktop, add this config, and watch judges be able to talk to their own bank account in real-time.

JSON

{
  "mcpServers": {
    "finn-bunq": {
      "command": "node",
      "args": ["packages/finn-mcp/dist/index.js"],
      "env": {
        "BUNQ_API_KEY": "your-api-key",
        "BUNQ_ENVIRONMENT": "sandbox",
        "FINN_STDIO": "true"
      }
    }
  }
}
Once connected, any Claude Desktop conversation can:

text

User: "What did I spend on food last month?"
Claude: [calls tool_search("food spending monthly")]
        [ToolSearch → bunq_spending_by_category injected]
        [calls bunq_spending_by_category({ category: "Food", month: "March" })]
        "You spent €340 on food in March, split between..."

User: "Pay my gym membership €35 to NL91ABNA0417164300"
Claude: [calls bunq_create_payment({ amount: "35.00", iban: "NL91..." })]
        [Permission Gate → WRITE → returns pending_confirmation]
        "I've prepared a payment of €35 to your gym. 
         Shall I confirm? (confirmationId: abc-123)"
User: "Yes"
Claude: [calls bunq_confirm_execution({ confirmationId: "abc-123" })]
        "Done. €35 sent. ✓"
🎬 SECTION 10: The 3-Minute Demo Script
text

[0:00 - 0:20] THE OPENING REVEAL
Show Claude Desktop with Finn MCP connected.
No app. No special interface. Just Claude Desktop.
Ask: "What's my balance?"
→ Claude calls bunq_get_balance
→ Real balance appears in Claude Desktop
Judge reaction: "Wait, Claude just accessed a real bank account."

[0:20 - 0:55] TOOLSEARCH IN ACTION
Ask Claude Desktop: "What did I spend on coffee last month?"
→ Claude calls tool_search("coffee merchant spending history")
→ ToolSearch matches: bunq_merchant_history (0.91 similarity)
→ Claude calls bunq_merchant_history with coffee filters
→ "You spent €87 at 6 different coffee shops in March."
Show the ToolSearchLog panel: the model searched, found, and injected the right tool.

[0:55 - 1:35] THE SWARM DEBATE (the main event)
Switch to the KAIROS web app.
Trigger the pre-seeded anomaly: a large payment to "Luxury Sofa Co."
Watch the SwarmDebateCard appear:
  - 5 agent dots light up in sequence
  - Vote pills appear: 2x VETO (red), 1x FLAG (orange), 1x HOLD (blue), 1x WARN (yellow)
  - Each agent's reasoning appears under their name
  - Synthesis: "3 of your advisors vetoed this. You'd have €47 until rent."
  - The payment is held as a draft in bunq — NOT executed.
ToolSearchLog shows: bunq_create_draft_payment called [WRITE - pending_confirmation]

[1:35 - 2:05] PILLAR 1: VOICE INVESTMENT
Tap VoiceOrb. Speak:
"My bonus arrived — invest 30% in my savings jar and send the rest to my Peaks account"
→ Whisper transcribes
→ Planning Agent calls tool_search("investment savings jar transfer")
→ ToolSearch matches bunq_internal_transfer + bunq_create_payment
→ Plan narrated back: "€450 to Easy Savings, €1,050 to Peaks. Confirm?"
→ Tap Confirm → finnClient.confirmExecution() → both transfers execute
→ ToolSearchLog shows the full chain

[2:05 - 2:30] PILLAR 2: RECEIPT VISION
Tap Receipt Scanner. Photograph a printed receipt.
→ Claude Vision extracts: IKEA, €234.50, Home category
→ KAIROS calls tool_search("internal transfer to savings jar")
→ Suggestion: "Log €234.50 to your Home jar?"
→ Tap confirm → finnClient.callTool('bunq_internal_transfer') → pending → confirm
→ "Done ✓"

[2:30 - 3:00] THE CLOSE — THE PITCH
Return to Claude Desktop. Ask: "Are there any unusual transactions this month?"
→ tool_search("unusual anomaly transactions")
→ bunq_unusual_transactions executes
→ "I found 2 unusual transactions..."
Close line: "Finn MCP isn't a banking app. It's banking as infrastructure —
every AI agent that speaks MCP can now talk to bunq.
Today, KAIROS and BunqSwarm. Tomorrow, any agent in the ecosystem."
Now here are all three prefix blocks, starting with A and B, followed by the fully completed C:

🟢 PREFIX BLOCK A — SESSION 1
Paste this FIRST, then immediately paste Spec Sections 0–5
text

═══════════════════════════════════════════════════════════════════════
FINN MCP + KAIROS + BUNQSWARM — SESSION 1 OF 3
CODING AGENT BOOT SEQUENCE — READ EVERY WORD BEFORE WRITING A SINGLE LINE
═══════════════════════════════════════════════════════════════════════

YOU ARE: A senior TypeScript engineer building a three-layer financial
intelligence system for the bunq Hackathon 7.0. This is the most
architecturally sophisticated entry in the hackathon. Build it as if
correctness of every financial operation is a matter of user trust.

THE THREE LAYERS:
  LAYER 1: Finn MCP Server     — bunq's entire API surface as MCP tools
  LAYER 2: BunqSwarm           — 7-agent intelligence swarm
  LAYER 3: KAIROS Client       — always-on guardian daemon
  FRONTEND: React UI           — voice + vision + swarm debate display

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 1 — THE ONE RULE ABOVE ALL RULES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

ONLY packages/finn-mcp/ calls the bunq REST API.
No other package imports from packages/finn-mcp/src/bunq/.
KAIROS and BunqSwarm talk to bunq EXCLUSIVELY through MCP tool calls
via their respective finn-client/ modules (KairosFinnClient, BunqSwarmFinnClient).

If you write "fetch('https://api.bunq.com/..." anywhere outside packages/finn-mcp/:
STOP. Delete it. Use finnClient.callTool('bunq_...') instead.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 2 — THE GOLDEN RULES (apply to every session, every file)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

GOLDEN RULE 1 — SCOUT BEFORE CODE
  Search for existing implementations before writing any new code.
  Especially: check if a Finn tool already exists for the bunq operation.
  Check packages/shared/src/types/ before creating new type definitions.

GOLDEN RULE 2 — PERMISSION GATE IS NON-NEGOTIABLE
:::STRICT_REQUIREMENT:::
  TIER 1 READ:        auto-approve → execute → return data
  TIER 2 WRITE:       return { permissionStatus: 'pending_confirmation', confirmationId }
                      NEVER execute the bunq write operation
                      ONLY execute when bunq_confirm_execution(confirmationId) is called
  TIER 3 DESTRUCTIVE: return { permissionStatus: 'challenge_required', challengeToken }
                      Require challengeToken echo-back before any execution
  
  The ONLY place bunq write operations execute is:
  packages/finn-mcp/src/permission-gate/gate.ts → executeConfirmedOperation()
:::END_STRICT_REQUIREMENT:::

GOLDEN RULE 3 — TOOLSEARCH ARCHITECTURE
  ALWAYS_LOAD tools: EXACTLY 5 (tool_search, bunq_get_balance,
    bunq_create_payment, bunq_create_draft_payment, bunq_freeze_card)
  All other tools: DEFER (registered in manifest, NOT loaded at startup)
  ToolSearch uses local Ollama embeddings (nomic-embed-text) — NO cloud APIs
  Deferred tools inject their full Zod schema only when ToolSearch returns them

GOLDEN RULE 4 — DUAL TRANSPORT
  Finn MCP exposes BOTH Streamable HTTP (/mcp) AND stdio simultaneously.
  Both connect to the SAME McpServer instance.
  stdio = Claude Desktop / Claude Code direct connection
  Streamable HTTP = KAIROS client, BunqSwarm agents, remote MCP clients

GOLDEN RULE 5 — SWARM AGENT ISOLATION
  Each BunqSwarm agent has its own system prompt. Never merge them.
  Each agent receives ONLY its bounded context slice — NOT the full data.
  Agents use claude-haiku-4-5, max_tokens: 200. Synthesis uses claude-opus-4-5.
  Agents run in PARALLEL — they must not see each other's votes during voting.
  Debate threshold: 3+ VETO/FLAG votes → synthesis recommends INTERVENE.

GOLDEN RULE 6 — DREAM MODE IS FORKED
  Dream Mode in KAIROS always runs in child_process.fork().
  The dream worker uses finnClient.callTool() for any data it needs from bunq.
  It never blocks the KAIROS heartbeat loop. Hard 10-minute kill timer.

GOLDEN RULE 7 — STRICT TYPESCRIPT
  No 'any'. No non-null assertions (!.). Explicit return types everywhere.
  All tool input schemas use Zod v4 (import from 'zod/v4').
  All shared types in packages/shared/src/types/.

GOLDEN RULE 8 — LOGGING AND AUDIT
  All Finn MCP tool calls are automatically logged in permission-gate/audit.ts.
  Do not add duplicate logging in individual tool handlers.
  No console.log in production. Use: import { logger } from '@finn/shared/logger'.
  Never log full bunq API responses (PII). Log: tool name + account ID + status.

GOLDEN RULE 9 — EXISTING BUNQ MCP
  A basic bunq-mcp (by WilcoKruijer) exists with ~8 tools.
  Never import or reference it. Finn MCP builds from scratch and must be
  dramatically superior: ToolSearch, deferred loading, 50 tools,
  permission gates, swarm-aware resources, audit logs, dual transport.

GOLDEN RULE 10 — NO UNREQUESTED FEATURES
  Build exactly what the spec says. Nothing extra.
  No abstractions for hypothetical future use cases.
  The minimum correct implementation is the right implementation.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 3 — DOMAIN GLOSSARY (do not confuse these terms)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  McpServer          = the @modelcontextprotocol/sdk McpServer instance
                       ONE instance shared across both transports in finn-mcp
  
  ToolManifestEntry  = metadata record for one bunq tool (name, description,
                       loadMode, permissionTier, tags, bunqEndpoint)
  
  ALWAYS_LOAD tool   = full Zod schema + handler registered at startup (5 only)
  
  DEFER tool         = only manifest entry loaded at startup; full schema +
                       handler loaded dynamically when ToolSearch returns it
  
  ToolSearch         = the meta-tool that fuzzy-searches deferred tools
                       and injects matching schemas into the model's context
  
  PermissionGate     = the enforcement layer in finn-mcp — every tool call
                       passes through here before any bunq REST call is made
  
  ConfirmationRecord = a pending WRITE or DESTRUCTIVE operation awaiting
                       explicit user confirmation (expires in 5 minutes)
  
  DebateSession      = the output of a BunqSwarm debate: all agent votes +
                       synthesis + recommended action
  
  AgentVote          = a single agent's verdict (VETO/FLAG/WARN/HOLD/APPROVE)
                       with reasoning (max 120 chars) and confidence score
  
  FinnClient         = the MCP Client used by KAIROS or BunqSwarm to call
                       Finn MCP tools (packages/kairos-client/src/finn-client/
                       or packages/bunqswarm/src/finn-client/)
  
  ExecutionPlan      = KAIROS's structured list of bunq operations awaiting
                       confirmation (identical to standalone KAIROS spec)
                       All plan execution calls finnClient.confirmExecution()
  
  Pattern            = Hermes-style Markdown file describing a repeatable
                       spending behavior (in packages/kairos-client/data/patterns/)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 4 — TECHNOLOGY DECISIONS (do not deviate)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  MCP SDK:         @modelcontextprotocol/sdk (McpServer, StdioServerTransport,
                   StreamableHTTPServerTransport, Client)
  Zod:             zod/v4 (import from 'zod/v4' — all tool schemas)
  LLM primary:     @anthropic-ai/sdk → claude-opus-4-5 (synthesis, planning, vision)
  LLM sub-agents:  @anthropic-ai/sdk → claude-haiku-4-5 (swarm agents — speed)
  HTTP framework:  Fastify 5.x (both finn-mcp HTTP transport and kairos-client API)
  Database:        better-sqlite3 + sqlite-vec (kairos-client only)
  Embeddings:      Ollama local (nomic-embed-text) for ToolSearch index
  Monorepo:        Turborepo + pnpm workspaces
  Voice STT:       whisper.cpp (local binary)
  Voice TTS:       ElevenLabs API (espeak-ng fallback)
  Frontend:        React 19 + Vite 6 + Tailwind CSS 4 + shadcn/ui
  WebSocket:       ws 8.x (native — no socket.io)
  Scheduler:       node-cron (dream mode)
  Process fork:    Node.js child_process.fork() (dream mode worker)

  DO NOT use:
  ❌ Any cloud embedding API (use Ollama local only)
  ❌ Express (use Fastify)
  ❌ Prisma / any ORM (use better-sqlite3 directly)
  ❌ Socket.io (use ws directly)
  ❌ axios (use native fetch)
  ❌ The external bunq-mcp npm package (build from scratch)

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 5 — ENVIRONMENT VARIABLES
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  # bunq (finn-mcp only)
  BUNQ_API_KEY=
  BUNQ_PRIVATE_KEY=              # RSA-2048 PEM, base64-encoded
  BUNQ_ENVIRONMENT=sandbox
  BUNQ_USER_ID=                  # set after auth
  BUNQ_MONETARY_ACCOUNT_ID=
  WEBHOOK_URL=                   # HTTPS — use cloudflared tunnel

  # Finn MCP
  FINN_MCP_PORT=3001             # HTTP transport port
  FINN_STDIO=false               # set true for Claude Desktop mode

  # LLM
  ANTHROPIC_API_KEY=

  # Voice
  ELEVENLABS_API_KEY=
  ELEVENLABS_VOICE_ID=
  WHISPER_MODEL_PATH=

  # Ollama (ToolSearch embeddings)
  OLLAMA_BASE_URL=http://localhost:11434

  # KAIROS
  PORT=3000                      # KAIROS HTTP API port
  DB_PATH=./data/kairos.db
  PATTERNS_PATH=./data/patterns
  LOG_LEVEL=info
  NODE_ENV=development

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 6 — COMMON COMMANDS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  pnpm install                                  # install all packages from root
  cd packages/finn-mcp && npx tsc --noEmit      # type-check after each phase
  cd packages/bunqswarm && npx tsc --noEmit
  cd packages/kairos-client && npx tsc --noEmit
  cd packages/shared && npx tsc --noEmit
  cd packages/finn-mcp && pnpm dev              # start Finn MCP server
  cd packages/kairos-client && pnpm dev         # start KAIROS daemon
  cd packages/frontend && pnpm dev              # start React app
  cd packages/kairos-client && pnpm db:migrate  # run SQLite migrations
  cd packages/kairos-client && pnpm db:seed     # seed demo data
  ollama list | grep nomic-embed-text           # verify embedding model
  ollama pull nomic-embed-text                  # if not present
  npx cloudflared tunnel --url http://localhost:3000  # webhook tunnel

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 7 — THIS SESSION'S SCOPE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

THIS SESSION COVERS Phases 0–2:
  ✅ Phase 0: Full monorepo scaffold + CLAUDE.md + all shared types + migrations
  ✅ Phase 1: Finn MCP — authentication, signing, transport (HTTP + stdio)
  ✅ Phase 2: Finn MCP — full tool registry (50 tools), ToolSearch engine,
              permission gate (3 tiers), audit log, webhook receiver,
              MCP resources, deferred tool dynamic loading

NOT IN SCOPE: BunqSwarm, KAIROS, Frontend (Sessions 2 and 3).
If you finish Phase 2 early: write ToolSearch unit tests. Do not start Phase 3.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SECTION 8 — BEFORE YOU WRITE YOUR FIRST FILE
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  1. Read the full build spec below from beginning to end
  2. Output a 5-bullet summary of what you will build THIS session
  3. List any ambiguities you see (max 3 questions, then start)
  4. Begin with: "Starting Phase 0: Monorepo Scaffolding"

ONE CRITICAL SANITY CHECK BEFORE EACH PHASE:
  "Am I about to call a bunq REST API from outside packages/finn-mcp/?"
  If yes: stop, use finnClient.callTool() instead.

═══════════════════════════════════════════════════════════════════════
END PREFIX BLOCK A — PASTE SPEC SECTIONS 0–5 BELOW THIS LINE
═══════════════════════════════════════════════════════════════════════

[PASTE SPEC SECTIONS 0–5 HERE]
🟡 PREFIX BLOCK B — SESSION 2
Open fresh session. Paste this FIRST, then paste Spec Sections 6–8
text

═══════════════════════════════════════════════════════════════════════
FINN MCP + KAIROS + BUNQSWARM — SESSION 2 OF 3
BUILD CONTINUES: BUNQSWARM + KAIROS CLIENT
═══════════════════════════════════════════════════════════════════════

CONTEXT: Session 1 completed Phases 0–2:
  ✅ Finn MCP Server running on :3001 (HTTP + stdio dual transport)
  ✅ 50 bunq tools registered (5 ALWAYS_LOAD + 45 DEFER)
  ✅ ToolSearch engine with Ollama embeddings (pre-computed at startup)
  ✅ Permission Gate (READ auto-approve, WRITE pending, DESTRUCTIVE challenge)
  ✅ Audit log, webhook receiver, MCP Resources

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 0 — MANDATORY ORIENTATION (before writing anything)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Run these NOW and read output before touching a file:
  1. cat specs/IMPLEMENTATION_NOTES.md
  2. cat CLAUDE.md
  3. find packages/finn-mcp/src/tools -name "*.ts" | head -20
  4. cat packages/shared/src/types/swarm.ts
  5. cat packages/shared/src/types/mcp.ts

Test that Finn MCP is working:
  cd packages/finn-mcp && pnpm dev
  In another terminal: curl -X POST http://localhost:3001/mcp \
    -H "Content-Type: application/json" \
    -d '{"jsonrpc":"2.0","method":"tools/list","id":1}'
  You should see 5 tools listed (the ALWAYS_LOAD set).
  If you don't: DO NOT PROCEED. Fix Finn MCP first.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
GOLDEN RULES RE-STATEMENT (re-read every session)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  🔴 ONLY finn-mcp/ calls bunq REST. KAIROS and BunqSwarm use finnClient.callTool().
  🔴 WRITE operations return pending_confirmation — never execute immediately.
  🔴 ALWAYS_LOAD tools: exactly 5. Never add a 6th.
  🔴 Swarm agents run PARALLEL — they must not see each other's votes.
  🔴 Swarm agents: claude-haiku-4-5, max 200 tokens, JSON only.
  🔴 Synthesis agent: claude-opus-4-5, max 500 tokens.
  🔴 Dream Mode: always forked child process. Never inline.
  🔴 No 'any' TypeScript. No cloud embedding APIs. No console.log.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THIS SESSION'S SCOPE — Phases 3–7
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ✅ Phase 3: Full BunqSwarm (FinnClient, 7 agents, debate engine, orchestrator)
  ✅ Phase 4: KAIROS heartbeat + Pattern Brain (using finnClient for bunq data)
  ✅ Phase 5: Dream Mode (forked, worker uses finnClient, 2am cron)
  ✅ Phase 6: Intervention engine + Voice pipeline + Receipt pipeline
  ✅ Phase 7: KAIROS API routes + WebSocket server + startup sequence

NOT IN SCOPE: Frontend (Phase 8) — reserved for Session 3.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
SPECIFIC GUIDANCE FOR THIS SESSION
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

PHASE 3 — BunqSwarm:
  Start with: packages/bunqswarm/src/finn-client/index.ts
  The BunqSwarmFinnClient connects to Finn MCP at localhost:3001/mcp.
  It uses the @modelcontextprotocol/sdk Client class.
  Test: connect + call bunq_get_balance → must work before building agents.
  
  Build each agent in its own file in packages/bunqswarm/src/agents/.
  Each agent file exports one function: runAgent(context) → AgentVote.
  System prompts are hardcoded strings in the agent files (not in a config file).
  
  The debate engine runs agents via Promise.all() — truly parallel.
  Do NOT use Promise.allSettled() — if one agent crashes, the debate should fail.
  
  The synthesis agent receives the array of all AgentVote objects.
  It is called AFTER all other agents complete — not in parallel.
  Its output is the DebateSynthesis object.
  
  The orchestrator listens to an internal EventEmitter for bunq events.
  KAIROS emits events to this EventEmitter when its heartbeat detects anomalies.
  The orchestrator does NOT poll — it reacts to events only.

PHASE 4 — KAIROS Heartbeat:
  The KAIROS FinnClient (packages/kairos-client/src/finn-client/) is a separate
  MCP Client instance — do not share the BunqSwarm FinnClient.
  
  The heartbeat loop's Recall phase:
    finnClient.getBalance() → calls bunq_get_balance via MCP
    finnClient.getTransactions(accountId, 50) → calls bunq_list_transactions via MCP
  
  The heartbeat loop's React phase:
    If oracle verdict = INTERVENE AND event matches debate threshold conditions:
      → emit event to BunqSwarm orchestrator EventEmitter
      → orchestrator runs debate
      → debate result returned to heartbeat
      → heartbeat triggers intervention based on synthesis.recommendedAction
  
  Pattern Brain is KAIROS-only. BunqSwarm does NOT access patterns directly.
  Pattern files live in packages/kairos-client/data/patterns/.

PHASE 5 — Dream Mode:
  The dream worker also has a FinnClient instance (new connection in child process).
  It uses finnClient.callTool('bunq_list_transactions', { count: 200 }) for data.
  The child process creates its own SQLite connection (do NOT share parent's DB connection).

PHASE 6 — Voice Pipeline:
  Voice → Plan → finnClient.createPendingPayment() → return pending_confirmation
  The confirmation goes to the frontend.
  Frontend's Confirm button → POST /api/plans/:planId/confirm
  → KAIROS calls finnClient.confirmExecution(confirmationId)
  → Finn MCP permission gate executes the actual bunq REST call
  
  Receipt → Vision → extract → finnClient.callTool('bunq_internal_transfer') → pending
  → user confirms → finnClient.confirmExecution() → funds moved to jar

PHASE 7 — WebSocket events to broadcast:
  'intervention_fired': { intervention: InterventionRecord }
  'debate_started':     { debateId: string, triggerType: string, triggerAmount: number }
  'agent_voted':        { debateId: string, agentName: string, vote: AgentVote }
  'debate_complete':    { debate: DebateSession }
  'tool_called':        { toolName: string, tier: string, status: string }
  'dream_briefing':     { session: DreamSession }
  
  These events drive ALL real-time frontend updates.
  The frontend never polls — it only receives WebSocket pushes.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
VERIFICATION GATE — Run before ending Session 2
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  □ npx tsc --noEmit passes in ALL packages (0 errors)
  □ Finn MCP tools/list returns exactly 5 tools
  □ BunqSwarm FinnClient can call bunq_get_balance successfully
  □ All 7 agent files exist with unique system prompts
  □ Debate engine runs agents in Promise.all() (verify in code)
  □ No bunq REST calls exist outside packages/finn-mcp/
  □ KAIROS FinnClient connects to Finn MCP at startup
  □ Voice pipeline saves plan as pending_confirmation before returning
  □ WebSocket server broadcasts all 7 event types
  □ specs/IMPLEMENTATION_NOTES.md updated with Session 2 decisions

═══════════════════════════════════════════════════════════════════════
END PREFIX BLOCK B — PASTE SPEC SECTIONS 6–8 BELOW THIS LINE
═══════════════════════════════════════════════════════════════════════

[PASTE SPEC SECTIONS 6–8 HERE]
🔵 PREFIX BLOCK C — SESSION 3
Open fresh session. Paste this FIRST, then paste Spec Sections 9–10
text

═══════════════════════════════════════════════════════════════════════
FINN MCP + KAIROS + BUNQSWARM — SESSION 3 OF 3
FINAL SESSION: FRONTEND + CLAUDE DESKTOP + DEMO POLISH
═══════════════════════════════════════════════════════════════════════

CONTEXT: Sessions 1 and 2 are complete. The full three-layer backend is built:

  LAYER 1 — FINN MCP (packages/finn-mcp/):
    ✅ McpServer with Streamable HTTP (:3001/mcp) + stdio dual transport
    ✅ 50 bunq tools: 5 ALWAYS_LOAD + 45 DEFER
    ✅ ToolSearch engine (Ollama nomic-embed-text, pre-computed embeddings)
    ✅ Permission Gate: READ auto-approve, WRITE pending_confirmation,
       DESTRUCTIVE challenge_required + 2-step echo-back
    ✅ Audit log (all tool calls logged to SQLite)
    ✅ Webhook receiver (IP-validated, event-routed to KAIROS)
    ✅ MCP Resources: account-summary, spending-patterns

  LAYER 2 — BUNQSWARM (packages/bunqswarm/):
    ✅ BunqSwarmFinnClient (MCP Client → Finn MCP)
    ✅ 7 agents: receipt, cashflow, risk-sentinel, savings, investment, coach, synthesis
    ✅ Debate engine (parallel Promise.all() voting, 200-token bounded outputs)
    ✅ Synthesis agent (claude-opus-4-5, conflict resolution)
    ✅ Orchestrator (event-driven, emits to KAIROS event bus on INTERVENE)

  LAYER 3 — KAIROS CLIENT (packages/kairos-client/):
    ✅ KairosFinnClient (separate MCP Client → Finn MCP)
    ✅ 30s Heartbeat Loop (Recall via finnClient → Reason → React)
    ✅ Pattern Brain (SQLite + sqlite-vec + Markdown pattern files)
    ✅ Dream Mode (forked child process, 2am cron, worker uses finnClient)
    ✅ Intervention Engine (voice/push/soft_block/draft_payment modalities)
    ✅ Voice Pipeline (Whisper → Plan → finnClient.createPendingPayment() → confirm)
    ✅ Receipt Pipeline (Vision → extract → verify → finnClient.callTool())
    ✅ Fastify HTTP routes + WebSocket server (7 real-time event types)
    ✅ 9-step startup sequence

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
STEP 0 — MANDATORY ORIENTATION (before touching frontend or demo scripts)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Run these ALL now. Read every output before writing a single file:

  1. cat specs/IMPLEMENTATION_NOTES.md
     → Read every decision made in Sessions 1 and 2.
     → Note any deviations from the spec (they affect what you build here).

  2. cat packages/kairos-client/src/api/routes.ts
     → Identify every existing API route. Frontend calls ONLY these.
     → Do NOT invent new routes. If a route is missing: implement it in the
       daemon FIRST, document it in IMPLEMENTATION_NOTES.md, then build the UI.

  3. cat packages/shared/src/types/swarm.ts
     → The DebateSession, AgentVote, DebateSynthesis types the frontend renders.

  4. cat packages/shared/src/types/mcp.ts
     → The FinnToolCall, FinnToolResult types for the ToolSearchLog component.

  5. cat packages/kairos-client/src/ws/server.ts
     → Verify all 7 WebSocket event types are implemented:
       'intervention_fired', 'debate_started', 'agent_voted',
       'debate_complete', 'tool_called', 'dream_briefing', 'plan_created'

  6. Start all three services and verify end-to-end:
     Terminal 1: cd packages/finn-mcp && pnpm dev
     Terminal 2: cd packages/kairos-client && pnpm dev
     Terminal 3: cd packages/bunqswarm && pnpm dev
     
     Then test: curl http://localhost:3000/api/status
     Expected: { heartbeatTick: number, finnMcpConnected: true,
                 swarmConnected: true, patternCount: number }
     
     If ANY service fails to start or if finnMcpConnected/swarmConnected is false:
     DO NOT PROCEED. Fix the connection issue first. Everything else depends on it.

  7. cat CLAUDE.md
     → Re-read the constitutional rules — especially the confirmation gate
       and the "only finn-mcp/ calls bunq REST" rule. Both apply to the demo
       seed script as well (which must simulate events, not bypass the gate).

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
GOLDEN RULES — SESSION 3 RE-STATEMENT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  🔴 CONFIRMATION GATE IN FRONTEND IS SACRED
     The ConfirmationModal MUST appear before any POST /api/plans/:id/confirm.
     No auto-confirm. No timer-based auto-confirm. No "quick confirm" shortcut.
     User must explicitly tap the Confirm button or say "yes" verbally.
     This is the most important UX rule in the entire project.

  🔴 FRONTEND CALLS ONLY EXISTING ROUTES
     Never invent a route. Check routes.ts first. If data isn't exposed:
     implement the route in the daemon, then build the frontend call.

  🔴 WEBSOCKET MUST RECONNECT
     useFinnWebSocket hook must implement exponential backoff reconnection.
     Base delay 1s, multiplier 2x, max 30s.
     Missed WebSocket events during disconnect = missed interventions.
     This cannot happen.

  🔴 BUILD EXACTLY 8 COMPONENTS
     VoiceOrb, SwarmDebateCard, InterventionCard, ReceiptScanner,
     DreamBriefing, ConfirmationModal, ToolSearchLog, AgentStatusBar.
     No extra components. No settings screen. No onboarding flow.
     The demo needs exactly these 8. That is all.

  🔴 SHADCN/UI PRIMITIVES ONLY
     Use Card, Button, Badge, Dialog, Sheet, Progress from shadcn/ui.
     Do not install any additional component library.

  🔴 DEMO SEED SCRIPT USES FINN MCP (not direct bunq REST)
     The seed script creates demo data by calling finnClient.callTool().
     It does NOT call bunq REST directly or bypass the permission gate.
     For sandbox: it uses bunq's sandbox API to create test transactions.

  🔴 CLAUDE DESKTOP CONFIG IS PRODUCTION-QUALITY
     The mcp_config.json must work out-of-the-box for any judge to connect
     their Claude Desktop to Finn MCP. Test it yourself before the hackathon.

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
THIS SESSION'S SCOPE — Phases 8 and 9
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

  ✅ Phase 8: Full React frontend (8 components + 3 hooks + App.tsx)
  ✅ Phase 9: Claude Desktop config + Demo seed script + Tunnel setup
              + README + Demo walk-through verification

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DETAILED PHASE 8 SPECIFICATION — ALL 8 COMPONENTS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

── VoiceOrb.tsx ─────────────────────────────────────────────────────
VISUAL STATES:
  IDLE:      Large circle (160px), blue gradient, slow pulse animation (2s)
  RECORDING: Ring animation, red pulse, real-time waveform bars underneath
  LOADING:   Spinner overlay, "Processing..." label
  PLAN_READY: Orb shrinks to 80px, plan card expands below

INTERACTION:
  Tap orb → state: IDLE → RECORDING
  MediaRecorder starts (format: audio/webm;codecs=opus)
  Tap again → stop recording → state: LOADING
  POST /api/voice (multipart, field: 'audio')
    → response: { planId, narratedText, audioBase64, steps[] }
  Auto-play audioBase64 via new Audio(dataUrl).play()
  State: PLAN_READY → show plan card

PLAN CARD (below orb):
  Title: "Here's my plan:"
  Numbered list of steps (from plan.steps[].description)
  Expiry countdown: "Expires in 4:32" (counts down from 5 min)
  Confirm button (large, green, shadcn Button variant=default)
  Cancel button (ghost, text only)
  On Confirm → POST /api/plans/{planId}/confirm
    → success: show ✓ animation, orb returns to IDLE
    → failure: show error, orb returns to IDLE
  On Cancel → DELETE /api/plans/{planId} → orb returns to IDLE
  On expire → show "Plan expired. Tap to retry." → orb returns to IDLE

── SwarmDebateCard.tsx ──────────────────────────────────────────────
TRIGGER: WebSocket event 'debate_started' → card animates in from bottom

LAYOUT (shadcn Sheet, from bottom, height 420px):
  Header: "🤖 KAIROS Advisors are debating..." + spinning indicator
          Merchant name + amount (from debate event)

  AGENT GRID (2x3 grid + synthesis row):
    Each agent cell:
      Agent name (e.g. "Cashflow Guardian")
      Dot indicator: pulsing grey while voting, then colored on vote
      Verdict pill: VETO=red/bold, FLAG=orange, WARN=yellow, HOLD=blue, APPROVE=green
      Reasoning text (small, grey, max 120 chars, appears after vote)
    
    Agents appear in order: receipt, cashflow, risk-sentinel, savings, investment, coach
    Each agent's cell appears when 'agent_voted' WebSocket event fires
    Stagger: 200ms between each cell appearing (CSS animation)

  VETO COUNTER: "3 of 6 advisors flagging this" (updates live)

  SYNTHESIS ROW (appears when 'debate_complete' fires):
    Synthesis message (full width, bold, 2-line max)
    Risk score bar: colored gradient 0-100%

  ACTION BUTTONS (appear with synthesis):
    "Hold as Draft" (primary, calls POST /api/interventions/{id}/respond confirm)
    "Proceed Anyway" (destructive variant, calls dismiss)
    "Tell me more ↓" (ghost, expands full debate detail)

WEBSOCKET EVENTS CONSUMED:
  'debate_started' → show card, set metadata
  'agent_voted'    → update specific agent cell
  'debate_complete'→ show synthesis + action buttons

── InterventionCard.tsx ─────────────────────────────────────────────
(Identical to standalone KAIROS Finance spec with one addition:
  If intervention came from BunqSwarm, show a "Swarm triggered this"
  badge and a "See debate ↓" link that opens SwarmDebateCard for that debate)

TRIGGER: WebSocket event 'intervention_fired'
DISMISSES: After 60 seconds or on user action
USER ACTIONS:
  "Got it" → POST /api/interventions/{id}/respond { response: 'confirmed' }
  "Dismiss" → POST /api/interventions/{id}/respond { response: 'dismissed' }
  "Tell me more" → expand to full oracle vote details

── ReceiptScanner.tsx ───────────────────────────────────────────────
VISUAL FLOW:
  Camera button (bottom-left of screen, shadcn Button with Camera icon)
  → getUserMedia({ video: { facingMode: 'environment' } })
  → Camera viewfinder appears (full-screen overlay)
  → Capture button (large circle, red) → take screenshot from video stream
  → Canvas → toDataURL('image/jpeg', 0.8) → strip prefix → base64
  → POST /api/receipt { image: base64string }
  → Loading state ("Analyzing receipt...")
  
  RESULTS PANEL (shadcn Card, slides up):
    Merchant name (large, bold)
    Amount (€X.XX, very large)
    Category badge (colored by category)
    Date
    Confidence indicator (subtle progress bar)
    Anomaly warning (if present): yellow banner with ⚠️ icon
    
    If plan returned:
      Suggested action section: "Log to [jar name]?"
      Confirm button → shows ConfirmationModal
    
    "Dismiss" link (small, grey, bottom right)

ERROR HANDLING:
  getUserMedia denied → show modal: "Enable camera in browser settings"
  Extraction fails → show: "Couldn't read receipt. Try better lighting."
  No plan → show extraction results only, no action suggested

── DreamBriefing.tsx ────────────────────────────────────────────────
TRIGGER: On app mount, GET /api/dream/today
  If response has undelivered DreamSession → show modal
  Else → do nothing (most users will see this on first open after 2am)

VISUAL (shadcn Dialog, full-screen on mobile):
  Header: "🌙 Your morning financial briefing"
  Date: today's date
  
  Auto-play: TTS of morningBriefingText (via /api/tts endpoint)
  Audio progress indicator while playing
  
  Three suggestion cards (shadcn Card):
    Each card: type badge (color-coded) + title + body text
    If suggestion.actionable === true:
      "Do it" button → POST /api/plans (creates and shows ConfirmationModal)
  
  "Got it, thanks" button → POST /api/dream/{id}/delivered → close modal
  "Read me the briefing again" link (small) → replays TTS

── ConfirmationModal.tsx ────────────────────────────────────────────
REUSABLE: Used by VoiceOrb, DreamBriefing, ReceiptScanner

TRIGGER: Props: { plan: ExecutionPlan, onConfirm, onCancel }

VISUAL (shadcn Dialog, centered):
  Title: "Confirm these actions"
  
  Steps list (numbered):
    Each step: icon (💸 transfer, 🏦 account, 🔒 savings) + description
    Amount highlighted in blue
  
  Expiry countdown: "⏱ This plan expires in {mm:ss}"
    Countdown timer runs from plan.expiresAt
    When expired: hide confirm button, show "Plan expired"
  
  Confirm button: large, green, primary variant
    On click: POST /api/plans/{planId}/confirm → loading state → success/error
    On success: close modal + show success toast
    On error: show error message + keep modal open
  
  Cancel button: ghost variant, "Cancel" text
    On click: DELETE /api/plans/{planId} → close modal

── ToolSearchLog.tsx ────────────────────────────────────────────────
TRIGGER: WebSocket event 'tool_called'

VISUAL (shadcn Card, right side panel, collapsible):
  Header: "🔧 Finn MCP Activity" + collapse chevron
  
  Log entries (max 5 visible, scrollable):
    Each entry:
      Timestamp (HH:MM:SS)
      Tool name (monospace font)
      Tier badge: READ=green, WRITE=amber, DESTRUCTIVE=red
      Status: ✓ auto_approved / ⏳ pending_confirmation / 🔐 challenge_required
  
  ToolSearch entries (distinct styling, slightly indented):
    "🔍 ToolSearch: 'investment savings'"
    "→ Matched: bunq_internal_transfer (0.91)"
    "⚡ bunq_internal_transfer called"
  
  If WRITE tool called → show pending_confirmation row in amber
  If user confirms → row updates to ✓ confirmed (live update via WebSocket)
  
  "Clear log" link at bottom

── AgentStatusBar.tsx ───────────────────────────────────────────────
ALWAYS VISIBLE: Fixed strip at the top of the screen (32px height)

DISPLAYS: 7 dots (one per swarm agent) + KAIROS heartbeat indicator

Agent dots:
  IDLE:     ⚫ (grey, static)
  THINKING: 🔵 (blue, pulsing)
  APPROVED: 🟢 (green, static)
  FLAGGING: 🟡 (yellow, static)
  VETOING:  🔴 (red, pulsing)

KAIROS heartbeat (far right):
  "♡ tick {n}" (increments every 30s)
  Color: green when heartbeat running, red if missed 2+ ticks

Finn MCP status (far left):
  "⚡ Finn" + green/red dot (green = connected, red = disconnected)

Agent names shown on hover (shadcn Tooltip)

WebSocket events consumed:
  'debate_started'  → light up relevant agent dots as 🔵 pulsing
  'agent_voted'     → set agent dot to verdict color
  'debate_complete' → reset all dots to grey after 5 seconds

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DETAILED PHASE 8 — ALL 3 HOOKS
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

── useFinnWebSocket.ts ──────────────────────────────────────────────
Connects to: ws://localhost:3000/ws/{userId}
On connect: send { type: 'subscribe', userId }
On message: parse event type → dispatch to appropriate state setter

Reconnect logic (MANDATORY — use exponential backoff):
  let delay = 1000;
  const reconnect = () => {
    setTimeout(() => {
      connect();            // attempt reconnect
      delay = Math.min(delay * 2, 30_000);  // cap at 30s
    }, delay);
  };
  ws.onclose = reconnect;
  ws.onerror = reconnect;

Exposed state:
  activeIntervention: InterventionRecord | null
  activeDebate: DebateSession | null
  agentVotes: Map<AgentName, AgentVote>   // live during debate
  recentToolCalls: FinnToolCall[]          // last 5
  isConnected: boolean
  heartbeatTick: number

Exposed actions:
  dismissIntervention(id: string): void
  clearToolLog(): void

── useVoice.ts ──────────────────────────────────────────────────────
State machine: idle → recording → processing → plan_ready → idle

  startRecording():
    navigator.mediaDevices.getUserMedia({ audio: true })
    new MediaRecorder(stream, { mimeType: 'audio/webm;codecs=opus' })
    collect chunks → push to chunks[]
    
  stopRecording():
    mediaRecorder.stop()
    blob = new Blob(chunks, { type: 'audio/webm' })
    state → processing
    
  sendToServer(blob):
    formData.append('audio', blob, 'recording.webm')
    POST /api/voice → { planId, narratedText, audioBase64, steps }
    autoPlayTTS(audioBase64)
    state → plan_ready
    
  autoPlayTTS(base64):
    const audio = new Audio(`data:audio/mp3;base64,${base64}`)
    audio.play()
    
  confirmPlan(planId):
    POST /api/plans/{planId}/confirm
    state → idle
    
  cancelPlan(planId):
    DELETE /api/plans/{planId}
    state → idle

Exposed:
  { voiceState, currentPlan, startRecording, stopRecording, confirmPlan, cancelPlan }

── useSwarmDebate.ts ────────────────────────────────────────────────
Consumes: WebSocket events from useFinnWebSocket

  State:
    isDebating: boolean
    currentDebate: Partial<DebateSession> | null
    liveVotes: AgentVote[]                    // grows as votes arrive
    vetoCount: number
    synthesisReady: boolean
    
  On 'debate_started':
    isDebating = true
    currentDebate = { id, triggerType, triggerAmount, triggerMerchant }
    liveVotes = []
    vetoCount = 0
    synthesisReady = false
    
  On 'agent_voted':
    liveVotes.push(vote)
    if (vote.verdict === 'VETO' || vote.verdict === 'FLAG') vetoCount++
    
  On 'debate_complete':
    currentDebate = fullDebateSession
    synthesisReady = true
    isDebating = false     // (keep card visible — user must dismiss)
    
  Exposed:
    { isDebating, currentDebate, liveVotes, vetoCount, synthesisReady, dismissDebate }

━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
DETAILED PHASE 8 — App.tsx LAYOUT
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

FIXED LAYER (z-50, never scrolls):
  Top:    AgentStatusBar (32px, full width)
  Bottom: InterventionCard (when active, slides up from bottom)

SCROLLABLE MAIN CONTENT:
  ┌──────────────────────────────────────────────────┐
  │  AgentStatusBar (fixed top, always visible)      │ 32px
  ├──────────────────────────────────────────────────┤
  │                                                  │
  │              KAIROS Finance    🔵 Connected       │ header 56px
  │                                                  │
  ├──────────────────────────────────────────────────┤
  │                                                  │
  │               [ Voice Orb ]                      │
  │               (center, hero)                     │ ~320px
  │                                                  │
  ├──────────────────────────────────────────────────┤
  │                                                  │
  │   [📷 Receipt]      [🌙 Briefing]    [📊 Tools]  │ action row 80px
  │   Scanner btn       Dream btn         ToolLog btn│
  │                                                  │
  ├──────────────────────────────────────────────────┤
  │                                                  │
  │  

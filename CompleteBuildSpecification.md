🏦 Finn MCP + KAIROS + BunqSwarm — Complete Build Specification
The €10,000 Answer | bunq Hackathon 7.0
MCP Infrastructure · Swarm Intelligence · Always-On Guardian · AI-Agent Ready
📐 SECTION 0: Architecture Philosophy — Why This Is The Boldest Play
Before a single line of code, understand the three-layer mental model that makes this project fundamentally different from everything else at the hackathon.

text

┌─────────────────────────────────────────────────────────────────────────────┐
│                           THE THREE-LAYER STACK                             │
│                                                                             │
│  LAYER 3 — APPLICATION (KAIROS Daemon)                                      │
│  The always-on guardian. Runs the heartbeat loop, pattern brain,            │
│  dream mode, and intervention engine. Consumes Finn MCP as its             │
│  banking API. Orchestrates BunqSwarm for complex decisions.                 │
│  ─────────────────────────────────────────────────────────────────────────  │
│  LAYER 2 — INTELLIGENCE (BunqSwarm)                                         │
│  The multi-agent debate system. 7 specialist agents + 1 synthesis           │
│  agent. Each agent calls Finn MCP tools with read-only access.             │
│  Produces structured verdicts. Cannot execute — only recommend.            │
│  ─────────────────────────────────────────────────────────────────────────  │
│  LAYER 1 — INFRASTRUCTURE (Finn MCP Server)                                 │
│  bunq's entire 300+ API surface exposed as MCP tools.                      │
│  ToolSearch pattern: defer_loading on all tools. 8 ALWAYS_LOAD tools.      │
│  Permission gates: READ auto-approve, WRITE require confirm, DESTRUCTIVE   │
│  require 2-step confirm. Any MCP client can connect.                        │
│  Claude Desktop | Claude Code | Hermes | OpenCode | Cursor | KAIROS        │
└─────────────────────────────────────────────────────────────────────────────┘
When you connect MCP servers, you might have 200+ tools available. Sending all those schemas on every API call wastes thousands of tokens. Claude Code's solution: mark tools with defer_loading: true — the model doesn't see them.
1
 Finn MCP is built on this exact pattern.

Tool search is enabled by default in Claude Code. MCP tools are deferred rather than loaded into context upfront, and Claude uses a search tool to discover relevant ones when a task needs them. Only the tools Claude actually uses enter context.
2

The critical insight about why this merges perfectly: Finn MCP is the tool surface. KAIROS is the always-on client that uses those tools persistently. BunqSwarm is the deliberative intelligence layer spawned by KAIROS when a decision is too complex for a single agent. They are not three separate projects — they are three tiers of the same system, each requiring the other two to function.

📁 SECTION 1: Monorepo Structure
text

finn-kairos/
│
├── CLAUDE.md                            # Constitutional law for all AI agents
├── .env.example                         # All env vars, fully documented
├── .mcp.json                            # MCP server config for Claude Code/Desktop
├── package.json                         # Turborepo root
├── turbo.json
│
├── specs/
│   ├── 00-architecture.md
│   ├── 01-finn-mcp-server.md
│   ├── 02-tool-registry.md
│   ├── 03-toolsearch.md
│   ├── 04-permission-gates.md
│   ├── 05-bunq-auth.md
│   ├── 06-webhook-bridge.md
│   ├── 07-bunqswarm-agents.md
│   ├── 08-swarm-debate.md
│   ├── 09-kairos-daemon.md
│   ├── 10-pattern-brain.md
│   ├── 11-dream-mode.md
│   ├── 12-intervention-engine.md
│   ├── 13-voice-pipeline.md
│   ├── 14-receipt-pipeline.md
│   ├── 15-frontend.md
│   ├── data-model.md
│   └── IMPLEMENTATION_NOTES.md          # Cross-session agent memory
│
├── packages/
│   ├── finn-mcp/                        # THE MCP SERVER — Layer 1
│   │   ├── src/
│   │   │   ├── index.ts                 # McpServer entry point
│   │   │   ├── server.ts                # Server bootstrap + transport
│   │   │   ├── registry/
│   │   │   │   ├── index.ts             # Tool Registry (all 300+ tools)
│   │   │   │   ├── tool-definitions.ts  # All tool schemas + defer_loading flags
│   │   │   │   ├── always-load.ts       # 8 ALWAYS_LOAD tools
│   │   │   │   └── categories/
│   │   │   │       ├── accounts.ts      # Account read tools
│   │   │   │       ├── payments.ts      # Payment write tools
│   │   │   │       ├── cards.ts         # Card management tools
│   │   │   │       ├── savings.ts       # Savings jar tools
│   │   │   │       ├── scheduling.ts    # Scheduled payment tools
│   │   │   │       ├── contacts.ts      # Contact/payee tools
│   │   │   │       └── webhooks.ts      # Webhook management tools
│   │   │   ├── toolsearch/
│   │   │   │   ├── index.ts             # ToolSearch meta-tool implementation
│   │   │   │   ├── indexer.ts           # BM25 + embedding index builder
│   │   │   │   └── matcher.ts           # Fuzzy match + semantic search
│   │   │   ├── permissions/
│   │   │   │   ├── gate.ts              # Permission Gate Layer
│   │   │   │   ├── classifier.ts        # READ/WRITE/DESTRUCTIVE classifier
│   │   │   │   └── audit-log.ts         # Permission decisions audit trail
│   │   │   ├── bunq/
│   │   │   │   ├── auth.ts              # 3-step bunq auth
│   │   │   │   ├── signer.ts            # RSA-SHA256 request signing
│   │   │   │   ├── session.ts           # Session lifecycle + refresh
│   │   │   │   ├── client.ts            # Typed bunq REST client
│   │   │   │   └── webhook-receiver.ts  # bunq → MCP event bridge
│   │   │   └── notifications/
│   │   │       └── bridge.ts            # MCP server-initiated notifications
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── bunqswarm/                       # THE SWARM — Layer 2
│   │   ├── src/
│   │   │   ├── index.ts                 # Swarm orchestrator export
│   │   │   ├── orchestrator.ts          # Supervisor agent + debate trigger
│   │   │   ├── debate.ts                # Multi-agent debate engine
│   │   │   ├── synthesis.ts             # Synthesis agent + verdict
│   │   │   ├── agents/
│   │   │   │   ├── receipt.ts           # Receipt Agent (Vision + OCR)
│   │   │   │   ├── cashflow.ts          # CashFlow Agent (30-day forecast)
│   │   │   │   ├── risk-sentinel.ts     # Risk Sentinel (anomaly detection)
│   │   │   │   ├── savings.ts           # Savings Agent (jar optimizer)
│   │   │   │   ├── investment.ts        # Investment Agent (bonus routing)
│   │   │   │   └── coach.ts             # Coach Agent (behavioral nudge)
│   │   │   └── mcp-client.ts            # BunqSwarm's MCP client (connects to Finn)
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── kairos-daemon/                   # THE GUARDIAN — Layer 3
│   │   ├── src/
│   │   │   ├── index.ts                 # Daemon entry + startup sequence
│   │   │   ├── mcp-client.ts            # KAIROS's MCP client (connects to Finn)
│   │   │   ├── heartbeat/
│   │   │   │   └── loop.ts              # 30s KAIROS loop: Recall→Reason→React
│   │   │   ├── pattern-brain/
│   │   │   │   ├── store.ts             # SQLite pattern storage
│   │   │   │   ├── learn.ts             # Self-improving pattern creation
│   │   │   │   └── embed.ts             # Ollama embedding integration
│   │   │   ├── dream-mode/
│   │   │   │   ├── scheduler.ts         # node-cron 2am scheduler
│   │   │   │   └── worker.ts            # Forked child process worker
│   │   │   ├── intervention/
│   │   │   │   ├── index.ts             # Intervention Engine
│   │   │   │   └── modalities.ts        # Voice/push/soft-block/draft-payment
│   │   │   ├── voice/
│   │   │   │   └── pipeline.ts          # Whisper→ToolSearch→Plan→TTS
│   │   │   ├── receipt/
│   │   │   │   └── pipeline.ts          # Vision→Verify→MCP categorize
│   │   │   ├── memory/
│   │   │   │   ├── db.ts                # SQLite connection + migrations
│   │   │   │   ├── transactions.ts      # Transaction store
│   │   │   │   ├── patterns.ts          # Pattern store
│   │   │   │   ├── profiles.ts          # User profile store
│   │   │   │   ├── plans.ts             # ExecutionPlan store
│   │   │   │   └── interventions.ts     # Intervention audit log
│   │   │   └── api/
│   │   │       ├── routes.ts            # Fastify HTTP routes
│   │   │       └── websocket.ts         # Real-time push to frontend
│   │   ├── package.json
│   │   └── tsconfig.json
│   │
│   ├── frontend/                        # React + WebRTC UI
│   │   ├── src/
│   │   │   ├── App.tsx
│   │   │   ├── components/
│   │   │   │   ├── VoiceOrb.tsx
│   │   │   │   ├── SwarmDebateCard.tsx   # NEW — live debate visualization
│   │   │   │   ├── AgentStatusPanel.tsx  # NEW — which agents are active
│   │   │   │   ├── ReceiptScanner.tsx
│   │   │   │   ├── DreamBriefing.tsx
│   │   │   │   ├── ConfirmationModal.tsx
│   │   │   │   └── ToolActivityFeed.tsx  # NEW — live MCP tool calls
│   │   │   └── hooks/
│   │   │       ├── useKairosWebSocket.ts
│   │   │       └── useVoice.ts
│   │   └── package.json
│   │
│   └── shared/                          # Shared types (all packages import from here)
│       ├── src/
│       │   ├── types/
│       │   │   ├── bunq.ts
│       │   │   ├── mcp.ts               # MCP tool definition types
│       │   │   ├── swarm.ts             # Swarm debate types
│       │   │   ├── memory.ts            # Pattern Brain + ExecutionPlan types
│       │   │   ├── interventions.ts
│       │   │   └── events.ts            # Internal event bus types
│       │   └── logger.ts               # Shared pino logger
│       └── package.json
📜 SECTION 2: CLAUDE.md — The Constitutional Law
Markdown

# FINN-KAIROS — CLAUDE.md
# Constitutional rules for ALL AI agents working in this codebase.
# These rules are NON-NEGOTIABLE. Never deviate.
# NOTE: This file is advisory. The session prefix prompt contains the binding constraints.

## 1. THE LAYER CONTRACT — THE MOST IMPORTANT ARCHITECTURAL RULE
:::STRICT_REQUIREMENT:::
This codebase has THREE layers. Each layer has a strict contract:

LAYER 1 — Finn MCP Server (packages/finn-mcp)
  PURPOSE: Expose bunq APIs as MCP tools. Nothing more.
  CAN: Register tools, validate schemas, enforce permissions, sign bunq requests.
  CANNOT: Import from bunqswarm or kairos-daemon. Ever.
  CANNOT: Contain business logic, agent reasoning, or financial decisions.

LAYER 2 — BunqSwarm (packages/bunqswarm)
  PURPOSE: Multi-agent debate and financial intelligence. Nothing more.
  CAN: Import from shared. Connect to Finn MCP as a CLIENT (never directly import).
  CAN: Call Finn MCP READ tools only (accounts, transactions, balance).
  CANNOT: Call Finn MCP WRITE tools. Swarm agents can only RECOMMEND, never execute.
  CANNOT: Import from kairos-daemon. Swarm has no knowledge of KAIROS internals.

LAYER 3 — KAIROS Daemon (packages/kairos-daemon)
  PURPOSE: Orchestrate everything. Always-on guardian.
  CAN: Import from shared. Connect to Finn MCP as a CLIENT.
  CAN: Spawn BunqSwarm debates (import from bunqswarm).
  CAN: Call Finn MCP WRITE tools — but ONLY through confirmed ExecutionPlans.
  IS: The only package that may trigger bunq state changes.
:::END_STRICT_REQUIREMENT:::

## 2. THE GOLDEN WRITE RULE
:::STRICT_REQUIREMENT:::
A Finn MCP WRITE tool may only be called from kairos-daemon/src/mcp-client.ts
→ executeConfirmedPlan(). This function requires a confirmed ExecutionPlan.
No other code path in the entire monorepo may trigger a bunq write operation.
BunqSwarm agents call READ tools only. They output SwarmVerdict objects. They stop there.
:::END_STRICT_REQUIREMENT:::

## 3. TOOLSEARCH ARCHITECTURE RULES
- The ToolSearch meta-tool is the ONLY way new tool schemas enter conversation context.
- All 300+ bunq tools are registered with defer_loading: true EXCEPT the 8 ALWAYS_LOAD tools.
- ALWAYS_LOAD tools: toolSearch, bunq_freeze_card, bunq_create_draft_payment,
  bunq_get_account_balance, bunq_list_accounts, bunq_health_check,
  bunq_get_session_status, bunq_emergency_lock_all_cards.
- ToolSearch implements BM25 + semantic (Ollama) hybrid search. Returns top 3-5 tools.
- Tool descriptions must be written for searchability, not just readability.
  Bad: "Get info" — Good: "Get current account balance in EUR for monetary account"

## 4. PERMISSION GATE RULES
- Every tool call passes through packages/finn-mcp/src/permissions/gate.ts.
- READ operations: auto-approved, logged to audit trail.
- WRITE operations: require ExecutionPlan status = 'confirmed'. Reject otherwise.
- DESTRUCTIVE operations (freeze card, bulk delete): require 2-step confirmation.
  Step 1: user confirms intent. Step 2: user confirms after 10-second delay.
- Permission decisions are NEVER cached. Every call is re-evaluated.
- If classification is uncertain: default to WRITE (more restrictive).

## 5. BUNQ AUTHENTICATION
- Every bunq request (except /installation) requires X-Bunq-Client-Signature header.
- Session tokens managed exclusively by packages/finn-mcp/src/bunq/session.ts.
- Only accept webhook events from 185.40.108.0/22. Reject all others with 403.
- bunq private key: BUNQ_PRIVATE_KEY env var (base64-encoded PEM). Never in code.

## 6. MCP PROTOCOL RULES (Critical — do not guess these)
- Use @modelcontextprotocol/sdk McpServer class for server implementation.
- Transport: Streamable HTTP (NOT stdio) — required for remote/hackathon deployment.
- Tool inputSchema must use Zod schemas validated via the SDK's registerTool().
- Server instructions field must explain when to search for bunq tools.
- Tool names follow convention: bunq_{operation}_{resource}
  Examples: bunq_get_balance, bunq_create_payment, bunq_list_transactions.
- MCP tool names prefixed mcp__finn_mcp__ by Claude Code. Account for this in debug.
- ToolSearch requires: claude-sonnet-4-5 or claude-opus-4-5. Haiku does NOT support
  tool_reference blocks. Never use Haiku as the primary MCP-consuming model.

## 7. SWARM AGENT RULES
- Each swarm agent is a separate async function with its own Claude API call.
- All 7 swarm agents run in parallel (Promise.all) — never sequentially.
- Each agent gets a BOUNDED context slice — not full transaction history.
- Each agent outputs a typed SwarmVote object. Nothing else.
- Synthesis Agent runs AFTER all votes are in. It cannot call any APIs.
- Debate threshold: trigger debate if event.amountEurCents > 5000 (€50) AND
  event is a PAYMENT_OUT. Do not debate incoming payments.

## 8. MEMORY AND STORAGE
- SQLite lives in kairos-daemon only (packages/kairos-daemon/data/kairos.db).
- Finn MCP is stateless except for the bunq session token (in-memory only).
- BunqSwarm is stateless — it receives context per-invocation from KAIROS.
- Pattern files: packages/kairos-daemon/data/patterns/*.md

## 9. CODE QUALITY
- No 'any' types. Strict TypeScript everywhere. Explicit return types on all functions.
- Use pino structured logger. Import: import { logger } from '@finn/shared/logger'.
- All async functions handle errors explicitly. No unhandled promise rejections.
- All bunq API calls: exponential backoff, max 3 retries, 1s/2s/4s delays.
- No console.log outside scripts/ directory.
- Scout before coding: search for existing implementations before writing new ones.
🗄️ SECTION 3: Complete Data Model
TypeScript

// packages/shared/src/types/mcp.ts
// MCP tool definition types for Finn MCP's Tool Registry

type ToolLoadStrategy = 'ALWAYS_LOAD' | 'DEFER';
type PermissionLevel = 'READ' | 'WRITE' | 'DESTRUCTIVE';

interface FinnToolDefinition {
  name: string;                    // e.g. 'bunq_get_balance'
  description: string;             // Written for ToolSearch discoverability
  category: BunqToolCategory;
  loadStrategy: ToolLoadStrategy;
  permissionLevel: PermissionLevel;
  bunqEndpoint: string;            // e.g. '/v1/user/{userId}/monetary-account/{id}'
  bunqMethod: 'GET' | 'POST' | 'PUT' | 'DELETE';
  inputSchema: ZodSchema;          // Validated by MCP SDK
  outputSchema: ZodSchema;
  searchKeywords: string[];        // Additional keywords for BM25 index
  requiresAccountId: boolean;
  requiresConfirmedPlan: boolean;  // True for all WRITE + DESTRUCTIVE
}

type BunqToolCategory =
  | 'accounts'      // Balance, account info, monetary accounts
  | 'payments'      // Send money, transfers, internal moves
  | 'transactions'  // Read transaction history, search
  | 'cards'         // Card management, limits, freeze
  | 'savings'       // Savings jars/goals, auto-save rules
  | 'scheduling'    // Scheduled and recurring payments
  | 'contacts'      // Payees, IBANs, address book
  | 'webhooks'      // Webhook registration, management
  | 'meta';         // ToolSearch, health, session

// The 8 ALWAYS_LOAD tools (loaded into context on every session):
const ALWAYS_LOAD_TOOLS = [
  'bunq_tool_search',              // Meta-tool: discovers deferred tools
  'bunq_get_account_balance',      // Most frequently needed read
  'bunq_list_accounts',            // Foundation for all other operations
  'bunq_create_draft_payment',     // Soft-block mechanism — safety critical
  'bunq_freeze_card',              // Emergency safety tool
  'bunq_emergency_lock_all_cards', // Nuclear option — always available
  'bunq_get_session_status',       // Health check
  'bunq_health_check',             // MCP server health
] as const;
TypeScript

// packages/shared/src/types/swarm.ts
// BunqSwarm multi-agent debate types

type SwarmAgentName =
  | 'receipt-agent'
  | 'cashflow-agent'
  | 'risk-sentinel'
  | 'savings-agent'
  | 'investment-agent'
  | 'coach-agent';

type SwarmVerdictType = 'APPROVE' | 'VETO' | 'FLAG' | 'HOLD' | 'WARN';

interface SwarmVote {
  agentName: SwarmAgentName;
  verdict: SwarmVerdictType;
  confidence: number;              // 0.0 - 1.0
  reasoning: string;               // max 120 chars — enforced
  dataPoints: string[];            // specific numbers/facts that drove the verdict
  suggestedAction?: string;        // what the agent recommends if vetoing
}

interface SwarmDebate {
  id: string;
  triggeredBy: string;             // event ID that triggered the debate
  eventDescription: string;        // human-readable: "€2,400 to Luxury Furniture Store"
  amountEurCents: number;
  merchantName: string;
  votes: SwarmVote[];
  synthesisResult: SynthesisResult;
  startedAt: number;
  completedAt: number;
  totalDurationMs: number;
}

interface SynthesisResult {
  overallVerdict: 'PROCEED' | 'BLOCK' | 'WARN_AND_HOLD';
  vetoCount: number;               // agents that voted VETO or FLAG
  approveCount: number;
  confidence: number;              // weighted average of all agent confidences
  narrative: string;               // the message shown to user, max 200 chars
  recommendedModality: 'voice' | 'push' | 'soft_block' | 'draft_payment';
  executionPlanSuggestion?: Partial<ExecutionPlan>; // if swarm suggests an action
}

// Debate trigger threshold:
// Trigger debate if: amount > €50 AND type = PAYMENT_OUT AND merchant is new
// OR: amount > €200 regardless of merchant
// OR: balance after payment < rent_amount + €100 buffer
interface DebateTriggerCriteria {
  amountThresholdEurCents: 5000;   // €50 — soft threshold
  highAmountThresholdEurCents: 20000; // €200 — always debate
  isPaymentOut: true;
  rentBufferEurCents: 10000;       // €100 buffer above rent
}
TypeScript

// packages/shared/src/types/memory.ts
// KAIROS Daemon memory types (identical to KAIROS standalone spec, extended)

// [All types from KAIROS Finance spec Section 3 apply here in full]
// Extensions for the merged system:

interface ExecutionPlan {
  id: string;
  createdBy: 'voice_command' | 'intervention_engine' | 'dream_mode' | 'swarm_recommendation';
  // NEW: swarm_recommendation = suggested by BunqSwarm, confirmed by user
  swarmDebateId?: string;          // links plan to the swarm debate that produced it
  steps: PlanStep[];
  narratedText: string;
  status: 'pending_confirmation' | 'confirmed' | 'executed' | 'cancelled';
  expiresAt: number;
  executedAt?: number;
  createdAt: number;
  mcpToolsUsed: string[];          // which Finn MCP tools were called to build this plan
}

interface InterventionRecord {
  id: string;
  patternId?: string;
  triggerEventId?: string;
  type: InterventionType;
  modality: 'voice' | 'push' | 'soft_block' | 'draft_payment';
  message: string;
  riskScore: number;
  swarmDebateId?: string;          // NEW: links to swarm debate if one was triggered
  swarmVotes?: SwarmVote[];        // NEW: included in intervention if swarm ran
  userResponse: 'confirmed' | 'dismissed' | 'pending' | 'timeout';
  timestamp: number;
  resolvedAt?: number;
}
🔧 SECTION 4: Finn MCP Server — Complete Implementation
This is Layer 1. It must be built first. Everything else depends on it.

4.1 MCP Server Bootstrap
The TypeScript SDK implements the full MCP specification, making it easy to create MCP servers that expose resources, prompts and tools, and build MCP clients that can connect to any MCP server.
3

TypeScript

// packages/finn-mcp/src/server.ts
import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { StreamableHTTPServerTransport } from '@modelcontextprotocol/sdk/server/streamableHttp.js';
import Fastify from 'fastify';
import { registerAllTools } from './registry/index.js';
import { registerToolSearch } from './toolsearch/index.js';
import { initializeBunqAuth } from './bunq/auth.js';
import { startWebhookReceiver } from './bunq/webhook-receiver.js';

// :::STRICT_REQUIREMENT:::
// Transport: Streamable HTTP (NOT stdio).
// Streamable HTTP is required for remote server deployment and Claude Desktop
// compatibility. stdio only works for local CLI integrations.
// :::END_STRICT_REQUIREMENT:::

export async function createFinnMcpServer() {
  const server = new McpServer({
    name: 'finn-mcp',
    version: '1.0.0',
    // Server instructions: critical for ToolSearch discoverability.
    // These instructions tell Claude when to search for Finn MCP tools.
    instructions: `
      Finn MCP is the complete bunq banking API as MCP tools.
      Use ToolSearch to discover banking operations. Search examples:
        - "balance account" → bunq_get_account_balance
        - "send payment transfer" → bunq_create_payment
        - "savings jar goal" → bunq_create_savings_jar
        - "freeze card emergency" → bunq_freeze_card
        - "transaction history spending" → bunq_list_transactions
      Always search before assuming a tool doesn't exist.
      All payment execution requires a confirmed ExecutionPlan.
      Read operations (balance, transactions) are always safe to call.
    `
  });

  // Initialize bunq authentication (3-step flow)
  await initializeBunqAuth();

  // Register ToolSearch meta-tool FIRST (it's an ALWAYS_LOAD tool)
  await registerToolSearch(server);

  // Register all 300+ bunq tools (most with defer_loading: true)
  await registerAllTools(server);

  return server;
}

// Fastify HTTP wrapper for Streamable HTTP transport
export async function startFinnMcpServer(port: number = 3001) {
  const app = Fastify({ logger: false });
  const server = await createFinnMcpServer();

  // MCP endpoint — all clients connect here
  app.post('/mcp', async (request, reply) => {
    const transport = new StreamableHTTPServerTransport({
      sessionIdHeader: 'x-finn-session-id',
    });
    await server.connect(transport);
    await transport.handleRequest(request.raw, reply.raw, request.body);
  });

  // Bunq webhook receiver (separate from MCP endpoint)
  app.post('/webhooks/bunq', async (request, reply) => {
    // IP validation: 185.40.108.0/22
    const clientIp = request.ip;
    if (!isValidBunqIp(clientIp)) {
      reply.status(403).send({ error: 'Forbidden' });
      return;
    }
    await handleBunqWebhook(request.body, server);
    reply.status(200).send({ ok: true });
  });

  app.listen({ port, host: '0.0.0.0' });
  logger.info({ port }, 'Finn MCP Server online');
}
4.2 Tool Registry — The 300+ bunq Operations
TypeScript

// packages/finn-mcp/src/registry/index.ts
// Master tool registry. All tools registered here.
// ALWAYS_LOAD: 8 tools. DEFER: everything else.

import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { z } from 'zod';
import { permissionGate } from '../permissions/gate.js';
import { bunqClient } from '../bunq/client.js';

// ToolSearch (the meta-tool) is registered in toolsearch/index.ts
// The remaining 7 ALWAYS_LOAD tools are registered below first.
// All other tools use defer_loading: true.

export async function registerAllTools(server: McpServer): Promise<void> {
  // ── ALWAYS_LOAD TOOLS (7 — ToolSearch is the 8th, registered separately) ──

  // 1. Get Account Balance — most commonly needed, always available
  server.registerTool(
    'bunq_get_account_balance',
    {
      title: 'Get bunq Account Balance',
      description: 'Get the current balance of a bunq monetary account in EUR. ' +
                   'Use for: checking balance, affordability checks, low balance detection.',
      inputSchema: z.object({
        monetaryAccountId: z.number().optional()
          .describe('Account ID. If omitted, returns primary account balance.'),
      }),
      // NOTE: No defer_loading field = loaded into context always
    },
    async ({ monetaryAccountId }) => {
      await permissionGate.check('bunq_get_account_balance', 'READ', null);
      const accountId = monetaryAccountId ?? await bunqClient.getPrimaryAccountId();
      const account = await bunqClient.get(`/v1/user/{userId}/monetary-account/${accountId}`);
      return {
        content: [{
          type: 'text',
          text: JSON.stringify({
            balanceEur: account.balance.value,
            currency: account.balance.currency,
            accountId: account.id,
            accountDescription: account.description,
          })
        }]
      };
    }
  );

  // 2. List Accounts — foundation for all account operations
  server.registerTool(
    'bunq_list_accounts',
    {
      title: 'List All bunq Accounts',
      description: 'List all monetary accounts including savings jars, main accounts, and sub-accounts. ' +
                   'Returns IDs, balances, and descriptions. Essential first call for any account operation.',
      inputSchema: z.object({}),
    },
    async () => {
      await permissionGate.check('bunq_list_accounts', 'READ', null);
      const accounts = await bunqClient.get('/v1/user/{userId}/monetary-account');
      return {
        content: [{ type: 'text', text: JSON.stringify(accounts.map(a => ({
          id: a.id,
          description: a.description,
          balanceEur: a.balance?.value,
          type: a.sub_type,
          status: a.status,
        })))}]
      };
    }
  );

  // 3. Create Draft Payment — soft-block mechanism, safety critical, always available
  server.registerTool(
    'bunq_create_draft_payment',
    {
      title: 'Create Draft Payment (Soft Block)',
      description: 'Create a DRAFT payment that holds funds without executing the transfer. ' +
                   'Use for: intercepting suspicious payments, requiring user review before execution. ' +
                   'Draft payments do NOT move money until explicitly confirmed by the user in the bunq app.',
      inputSchema: z.object({
        monetaryAccountId: z.number(),
        amountEur: z.string().describe('Amount in EUR format, e.g. "234.50"'),
        counterpartyIban: z.string(),
        counterpartyName: z.string(),
        description: z.string().max(140),
        executionPlanId: z.string().describe('Required: confirmed ExecutionPlan ID'),
      }),
    },
    async (input) => {
      // Draft payments are classified as WRITE — require confirmed plan
      await permissionGate.check('bunq_create_draft_payment', 'WRITE', input.executionPlanId);
      const result = await bunqClient.post(
        `/v1/user/{userId}/monetary-account/${input.monetaryAccountId}/draft-payment`,
        {
          entries: [{
            amount: { value: input.amountEur, currency: 'EUR' },
            counterparty_alias: {
              type: 'IBAN',
              value: input.counterpartyIban,
              name: input.counterpartyName,
            },
            description: input.description,
          }],
        }
      );
      return { content: [{ type: 'text', text: JSON.stringify({ draftPaymentId: result.id, status: 'DRAFT' }) }] };
    }
  );

  // 4–7. Freeze card, Emergency lock, Session status, Health check
  // [Implemented similarly — all ALWAYS_LOAD, DESTRUCTIVE permission level for freeze/lock]

  // ── DEFERRED TOOLS (all with defer_loading: true) ────────────────────────────

  // Payments category
  server.registerTool(
    'bunq_create_payment',
    {
      title: 'Execute Confirmed bunq Payment',
      description: 'Execute a payment from a bunq account to an IBAN or bunq alias. ' +
                   'Transfers money immediately. ' +
                   'Use for: sending money, paying invoices, transfers to own accounts. ' +
                   'REQUIRES: confirmed ExecutionPlan. Will be rejected without one.',
      inputSchema: z.object({
        monetaryAccountId: z.number(),
        amountEur: z.string().describe('Amount in EUR, e.g. "950.00"'),
        counterpartyIban: z.string(),
        counterpartyName: z.string(),
        description: z.string().max(140),
        executionPlanId: z.string(),
      }),
      // defer_loading: true — injected only when ToolSearch discovers this tool
      annotations: { defer_loading: true },
    },
    async (input) => {
      await permissionGate.check('bunq_create_payment', 'WRITE', input.executionPlanId);
      const result = await bunqClient.post(
        `/v1/user/{userId}/monetary-account/${input.monetaryAccountId}/payment`,
        {
          amount: { value: input.amountEur, currency: 'EUR' },
          counterparty_alias: { type: 'IBAN', value: input.counterpartyIban, name: input.counterpartyName },
          description: input.description,
        }
      );
      return { content: [{ type: 'text', text: JSON.stringify({ paymentId: result.id, status: 'EXECUTED' }) }] };
    }
  );

  // [Additional deferred tools follow same pattern:]
  // bunq_list_transactions, bunq_search_transactions, bunq_create_savings_jar,
  // bunq_transfer_to_savings_jar, bunq_create_auto_save_rule,
  // bunq_schedule_payment, bunq_cancel_scheduled_payment,
  // bunq_list_contacts, bunq_get_card_limits, bunq_update_card_limits,
  // bunq_update_payment_description, bunq_register_webhook,
  // bunq_list_upcoming_payments, bunq_get_subscription_list,
  // ... and 280+ more
}
4.3 ToolSearch — The Meta-Tool Engine
The pattern: provide all tool definitions with defer_loading: true for tools that shouldn't be loaded immediately. Claude sees only the tool search tool and any non-deferred tools initially. When Claude needs additional tools, it searches using a tool search tool. The API returns 3-5 most relevant tool_reference blocks. These references are automatically expanded into full tool definitions. Claude selects from the discovered tools and invokes them. This keeps your context window efficient while maintaining high tool selection accuracy.
4

If you're building an MCP server, the server instructions field becomes more useful with Tool Search enabled. Server instructions help Claude understand when to search for your tools, similar to how skills work.
2

TypeScript

// packages/finn-mcp/src/toolsearch/index.ts
// Finn MCP's ToolSearch implementation.
// Implements BM25 keyword search + Ollama semantic search hybrid.

// :::CRITICAL NOTE FROM PRODUCTION RESEARCH:::
// Tool search requires claude-sonnet-4-5 or claude-opus-4-5.
// Haiku models do NOT support tool_reference blocks.
// The MCP client (KAIROS, BunqSwarm) must use Sonnet 4+ or Opus 4+ as their model.
// :::END NOTE:::

import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';
import { z } from 'zod';
import { buildBm25Index, searchBm25 } from './indexer.js';
import { semanticSearch } from './matcher.js';
import { getAllToolDefinitions } from '../registry/index.js';

let toolIndex: BM25Index | null = null;

export async function registerToolSearch(server: McpServer): Promise<void> {
  // Build the search index from all registered tools at startup
  const allTools = getAllToolDefinitions();
  toolIndex = await buildBm25Index(allTools);
  logger.info({ toolCount: allTools.length }, 'ToolSearch index built');

  server.registerTool(
    'bunq_tool_search',
    {
      title: 'Search Finn MCP Banking Tools',
      description:
        'Search for bunq banking API tools by describing what you want to do. ' +
        'Returns the 3-5 most relevant tool schemas. Always call this first when you ' +
        'need a banking operation and are not sure which tool to use. ' +
        'Examples: "check balance", "send payment", "freeze card", "create savings goal", ' +
        '"list recent transactions", "schedule recurring payment".',
      inputSchema: z.object({
        query: z.string()
          .min(2)
          .max(100)
          .describe('Natural language description of the banking operation you need.'),
        maxResults: z.number().min(1).max(5).default(3)
          .describe('Maximum number of tools to return (1-5). Default: 3.'),
      }),
      // This tool is ALWAYS_LOAD — no defer_loading annotation
    },
    async ({ query, maxResults }) => {
      if (!toolIndex) throw new Error('ToolSearch index not initialized');

      // Hybrid search: BM25 keyword + semantic vector
      const [bm25Results, semanticResults] = await Promise.all([
        searchBm25(toolIndex, query, maxResults * 2),
        semanticSearch(query, maxResults * 2),  // Ollama nomic-embed-text
      ]);

      // Merge and deduplicate, weighted: BM25 40% + semantic 60%
      const merged = mergeSearchResults(bm25Results, semanticResults, maxResults);

      logger.info({ query, resultsCount: merged.length }, 'ToolSearch query');

      // Return tool_reference blocks (MCP protocol format)
      return {
        content: merged.map(tool => ({
          type: 'tool_reference' as const,
          tool_name: tool.name,
        }))
      };
    }
  );
}

// packages/finn-mcp/src/toolsearch/indexer.ts
// BM25 index built from tool names + descriptions + searchKeywords

interface BM25Index {
  documents: IndexedTool[];
  idf: Map<string, number>;
  avgDocLength: number;
}

interface IndexedTool {
  name: string;
  tokens: string[];               // tokenized name + description + keywords
  length: number;
}

export function buildBm25Index(tools: FinnToolDefinition[]): BM25Index {
  const documents: IndexedTool[] = tools.map(tool => {
    const text = [
      tool.name.replace(/_/g, ' '),
      tool.description,
      tool.searchKeywords.join(' '),
      tool.category,
    ].join(' ').toLowerCase();

    const tokens = tokenize(text);
    return { name: tool.name, tokens, length: tokens.length };
  });

  const avgDocLength = documents.reduce((sum, d) => sum + d.length, 0) / documents.length;
  const idf = calculateIdf(documents);

  return { documents, idf, avgDocLength };
}

export function searchBm25(
  index: BM25Index,
  query: string,
  maxResults: number
): ScoredTool[] {
  const queryTokens = tokenize(query.toLowerCase());
  const k1 = 1.5, b = 0.75;       // Standard BM25 parameters

  const scores = index.documents.map(doc => {
    const score = queryTokens.reduce((sum, token) => {
      const tf = doc.tokens.filter(t => t === token).length;
      const idf = index.idf.get(token) ?? 0;
      const numerator = tf * (k1 + 1);
      const denominator = tf + k1 * (1 - b + b * (doc.length / index.avgDocLength));
      return sum + idf * (numerator / denominator);
    }, 0);
    return { name: doc.name, score };
  });

  return scores
    .filter(s => s.score > 0)
    .sort((a, b) => b.score - a.score)
    .slice(0, maxResults);
}
4.4 Permission Gate Layer
TypeScript

// packages/finn-mcp/src/permissions/gate.ts
// Every tool call passes through here. No exceptions.

type PermissionLevel = 'READ' | 'WRITE' | 'DESTRUCTIVE';

interface PermissionDecision {
  allowed: boolean;
  reason: string;
  planId?: string;
  level: PermissionLevel;
  timestamp: number;
}

class PermissionGate {
  async check(
    toolName: string,
    level: PermissionLevel,
    executionPlanId: string | null
  ): Promise<void> {
    const decision = await this.evaluate(toolName, level, executionPlanId);
    await auditLog.record(decision);

    if (!decision.allowed) {
      throw new Error(`Permission denied: ${decision.reason}`);
    }
  }

  private async evaluate(
    toolName: string,
    level: PermissionLevel,
    executionPlanId: string | null
  ): Promise<PermissionDecision> {

    // READ: always allowed — log and return
    if (level === 'READ') {
      return { allowed: true, reason: 'Read operation auto-approved', level, timestamp: Date.now() };
    }

    // WRITE: requires confirmed ExecutionPlan
    if (level === 'WRITE') {
      if (!executionPlanId) {
        return {
          allowed: false,
          reason: 'Write operation requires a confirmed ExecutionPlan ID. ' +
                  'Create a plan first, narrate it to the user, receive confirmation, then execute.',
          level,
          timestamp: Date.now(),
        };
      }

      // Verify plan exists and is in 'confirmed' status
      const plan = await this.getAndValidatePlan(executionPlanId);
      if (!plan || plan.status !== 'confirmed') {
        return {
          allowed: false,
          reason: `ExecutionPlan ${executionPlanId} is not in 'confirmed' status. ` +
                  `Current status: ${plan?.status ?? 'not found'}`,
          level,
          timestamp: Date.now(),
        };
      }

      return {
        allowed: true,
        reason: `Write approved via confirmed plan ${executionPlanId}`,
        planId: executionPlanId,
        level,
        timestamp: Date.now(),
      };
    }

    // DESTRUCTIVE: requires 2-step confirmation + 10-second delay
    if (level === 'DESTRUCTIVE') {
      if (!executionPlanId) {
        return { allowed: false, reason: 'Destructive operation requires confirmed plan', level, timestamp: Date.now() };
      }

      const plan = await this.getAndValidatePlan(executionPlanId);
      if (!plan || plan.status !== 'confirmed' || !plan.destructiveConfirmedAt) {
        return {
          allowed: false,
          reason: 'Destructive operations require 2-step confirmation. ' +
                  'Step 1: User confirms intent. Step 2: User confirms again after 10-second delay.',
          level,
          timestamp: Date.now(),
        };
      }

      // Verify the 10-second delay was observed
      const delayObserved = Date.now() - plan.destructiveConfirmedAt > 10_000;
      if (!delayObserved) {
        return {
          allowed: false,
          reason: 'Destructive operation requires 10-second mandatory delay between confirmations.',
          level,
          timestamp: Date.now(),
        };
      }

      return { allowed: true, reason: 'Destructive operation: 2-step confirmation verified', level, planId: executionPlanId, timestamp: Date.now() };
    }

    return { allowed: false, reason: 'Unknown permission level', level, timestamp: Date.now() };
  }
}

export const permissionGate = new PermissionGate();
4.5 bunq Authentication (in Finn MCP)
text

:::STRICT_REQUIREMENT:::
bunq auth lives EXCLUSIVELY in packages/finn-mcp/src/bunq/auth.ts.
No other package performs bunq authentication. KAIROS and BunqSwarm
do not know bunq auth exists — they call Finn MCP tools and the MCP
server handles all authentication transparently.

The 3-step bunq auth sequence (identical to KAIROS standalone spec):
  Step 1: POST /v1/installation → installation token + server public key
  Step 2: POST /v1/device-server → device registration
  Step 3: POST /v1/session-server → session token (refresh if > 55 min idle)

All signed with RSA-SHA256. Required headers on every request:
  Cache-Control, User-Agent, X-Bunq-Language, X-Bunq-Region,
  X-Bunq-Client-Request-Id (unique per request), X-Bunq-Geolocation,
  X-Bunq-Client-Authentication, X-Bunq-Client-Signature.

The signer (packages/finn-mcp/src/bunq/signer.ts) is the ONLY module
that reads BUNQ_PRIVATE_KEY from env. No other module touches this key.
:::END_STRICT_REQUIREMENT:::
4.6 Webhook Bridge — bunq Events → MCP Notifications
TypeScript

// packages/finn-mcp/src/bunq/webhook-receiver.ts
// Converts bunq webhook events into MCP server-initiated notifications.
// This is what allows KAIROS to react in real-time without polling.

import { McpServer } from '@modelcontextprotocol/sdk/server/mcp.js';

// :::CRITICAL:::
// MCP server-initiated notifications are a protocol feature:
// servers can push messages to clients when async events occur.
// We use this to push bunq webhook events to KAIROS and BunqSwarm
// without them needing to poll Finn MCP.
// :::END:::

export async function handleBunqWebhook(
  payload: BunqWebhookPayload,
  server: McpServer
): Promise<void> {
  const event = parseBunqWebhook(payload);
  logger.info({ eventType: event.type, accountId: event.monetaryAccountId }, 'Bunq webhook received');

  // Convert to MCP resource update notification
  // Clients subscribed to the 'bunq://events/live' resource receive this
  await server.notification({
    method: 'notifications/resources/updated',
    params: {
      uri: `bunq://events/live`,
      metadata: {
        eventType: event.type,
        amountEurCents: event.amountEurCents,
        merchantName: event.merchantName,
        timestamp: event.timestamp,
        accountId: event.monetaryAccountId,
      }
    }
  });

  // Also emit to the internal event bus for KAIROS's heartbeat loop
  internalEventBus.emit('bunq:event', event);
}

// Register the live events resource (clients can subscribe for real-time updates)
export function registerLiveEventsResource(server: McpServer): void {
  server.registerResource(
    'bunq-live-events',
    'bunq://events/live',
    {
      title: 'bunq Live Transaction Events',
      description: 'Real-time stream of bunq account events. Subscribe to receive ' +
                   'instant notifications of payments, card transactions, and mutations.',
      mimeType: 'application/json',
    },
    async (uri) => ({
      contents: [{
        uri: uri.href,
        text: JSON.stringify({ status: 'streaming', description: 'Subscribe to receive events' })
      }]
    })
  );
}
🤖 SECTION 5: BunqSwarm — The Multi-Agent Debate System
Layer 2. Connects to Finn MCP as a client. All agents are read-only.

5.1 BunqSwarm MCP Client
TypeScript

// packages/bunqswarm/src/mcp-client.ts
// BunqSwarm's connection to Finn MCP.
// READ-ONLY: This client may only call tools with permissionLevel = 'READ'.
// It CANNOT call bunq_create_payment, bunq_create_draft_payment, or any WRITE tool.

import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

export class SwarmMcpClient {
  private client: Client;

  async connect(finnMcpUrl: string): Promise<void> {
    this.client = new Client({ name: 'bunqswarm', version: '1.0.0' });
    const transport = new StreamableHTTPClientTransport(new URL(finnMcpUrl));
    await this.client.connect(transport);
    logger.info({ finnMcpUrl }, 'BunqSwarm connected to Finn MCP');
  }

  // READ-ONLY wrappers — swarm agents call these, never raw tool calls
  async getBalance(accountId?: number): Promise<{ balanceEur: string }> {
    const result = await this.client.callTool({
      name: 'bunq_get_account_balance',
      arguments: { monetaryAccountId: accountId },
    });
    return JSON.parse(result.content[0].text);
  }

  async listTransactions(accountId: number, days: number): Promise<Transaction[]> {
    // Calls ToolSearch first if bunq_list_transactions is deferred
    const tools = await this.client.callTool({
      name: 'bunq_tool_search',
      arguments: { query: 'list transactions history spending', maxResults: 3 },
    });
    // Then calls the discovered tool
    const result = await this.client.callTool({
      name: 'bunq_list_transactions',
      arguments: { monetaryAccountId: accountId, days },
    });
    return JSON.parse(result.content[0].text);
  }

  // Enforce read-only: this client will throw if asked to call a write tool
  async callTool(name: string, args: Record<string, unknown>): Promise<unknown> {
    const toolDef = TOOL_REGISTRY.get(name);
    if (toolDef?.permissionLevel !== 'READ') {
      throw new Error(
        `BunqSwarm is read-only. Tool '${name}' is a ${toolDef?.permissionLevel} operation. ` +
        `Swarm agents can only read. Return a SwarmVote recommendation instead.`
      );
    }
    return this.client.callTool({ name, arguments: args });
  }
}
5.2 The Debate Engine
TypeScript

// packages/bunqswarm/src/debate.ts
// The core multi-agent debate. All 6 specialist agents run in parallel.
// Synthesis agent runs after all votes are collected.

import { Anthropic } from '@anthropic-ai/sdk';
import { SwarmMcpClient } from './mcp-client.js';

// :::STRICT_REQUIREMENT:::
// ALL 6 agents run in parallel via Promise.all.
// Never run agents sequentially — the debate would take 6x as long.
// Each agent uses claude-haiku-4-5 (fast + cheap).
// Synthesis agent uses claude-sonnet-4-5 (needs better reasoning).
// Total debate time target: < 8 seconds.
// :::END:::

export interface DebateEvent {
  id: string;
  amountEurCents: number;
  merchantName: string;
  counterpartyIban: string;
  description: string;
  userAccountId: number;
  timestamp: number;
}

export async function runSwarmDebate(
  event: DebateEvent,
  mcpClient: SwarmMcpClient,
  userProfile: UserProfile
): Promise<SwarmDebate> {
  const debateStart = Date.now();

  // Fetch shared context ONCE (not per agent — avoid redundant API calls)
  const [currentBalance, last30DaysTransactions, accounts] = await Promise.all([
    mcpClient.getBalance(event.userAccountId),
    mcpClient.listTransactions(event.userAccountId, 30),
    mcpClient.listAccounts(),
  ]);

  const sharedContext = {
    event,
    currentBalanceEur: parseFloat(currentBalance.balanceEur),
    daysUntilRent: getDaysUntilRent(userProfile),
    rentAmountEur: (userProfile.rentAmount ?? 0) / 100,
    savingsGoals: userProfile.savingsGoals,
  };

  // ── All 6 agents run in PARALLEL ──────────────────────────────────────────
  const [cashflowVote, riskVote, savingsVote, investmentVote, coachVote, receiptVote] =
    await Promise.all([
      runCashflowAgent(sharedContext, last30DaysTransactions),
      runRiskSentinel(sharedContext, last30DaysTransactions),
      runSavingsAgent(sharedContext, accounts),
      runInvestmentAgent(sharedContext, userProfile.investmentPreferences),
      runCoachAgent(sharedContext, last30DaysTransactions),
      runReceiptAgent(sharedContext),  // Checks if merchant is known/trusted
    ]);

  const votes = [cashflowVote, riskVote, savingsVote, investmentVote, coachVote, receiptVote];

  // ── Synthesis agent runs AFTER all votes are in ───────────────────────────
  const synthesisResult = await runSynthesisAgent(event, votes, userProfile);

  return {
    id: generateId(),
    triggeredBy: event.id,
    eventDescription: `€${event.amountEurCents / 100} to ${event.merchantName}`,
    amountEurCents: event.amountEurCents,
    merchantName: event.merchantName,
    votes,
    synthesisResult,
    startedAt: debateStart,
    completedAt: Date.now(),
    totalDurationMs: Date.now() - debateStart,
  };
}

async function runCashflowAgent(
  ctx: SharedContext,
  transactions: Transaction[]
): Promise<SwarmVote> {
  const client = new Anthropic();
  const balanceAfterPayment = ctx.currentBalanceEur - (ctx.event.amountEurCents / 100);
  const rentBuffer = ctx.rentAmountEur + 100;  // €100 buffer above rent

  const agentContext = {
    currentBalanceEur: ctx.currentBalanceEur,
    paymentAmountEur: ctx.event.amountEurCents / 100,
    balanceAfterPaymentEur: balanceAfterPayment,
    daysUntilRent: ctx.daysUntilRent,
    rentAmountEur: ctx.rentAmountEur,
    rentBufferEur: rentBuffer,
    estimatedDailySpend: calculateAvgDailySpend(transactions, 30),
    projectedBalanceAtRent: balanceAfterPayment - (calculateAvgDailySpend(transactions, 7) * ctx.daysUntilRent),
  };

  const response = await client.messages.create({
    model: 'claude-haiku-4-5',
    max_tokens: 200,
    system: `You are the CashFlow Agent in a financial guardian AI swarm.
             Analyze if this payment puts the user at financial risk.
             Focus ONLY on cash flow: balance after payment, rent coverage, daily burn rate.
             
             Output JSON only:
             {
               "verdict": "APPROVE" | "VETO" | "WARN",
               "confidence": 0.0-1.0,
               "reasoning": "max 120 chars",
               "dataPoints": ["specific numbers that drove your verdict"]
             }`,
    messages: [{ role: 'user', content: JSON.stringify(agentContext) }]
  });

  const result = JSON.parse(response.content[0].text);
  return {
    agentName: 'cashflow-agent',
    verdict: result.verdict,
    confidence: result.confidence,
    reasoning: result.reasoning.slice(0, 120),
    dataPoints: result.dataPoints,
  };
}

// [All other agents follow identical pattern — bounded context, haiku, JSON output]
// runRiskSentinel: checks merchant history, fraud signals, unusual amounts
// runSavingsAgent: checks if savings jars are on track, alternate funding sources
// runInvestmentAgent: checks if investment goals are at risk
// runCoachAgent: checks behavioral patterns (stress signals, time of day, recurrence)
// runReceiptAgent: checks if merchant is known, category match, anomalies

async function runSynthesisAgent(
  event: DebateEvent,
  votes: SwarmVote[],
  profile: UserProfile
): Promise<SynthesisResult> {
  const client = new Anthropic();
  const vetoCount = votes.filter(v => v.verdict === 'VETO' || v.verdict === 'FLAG').length;
  const approveCount = votes.filter(v => v.verdict === 'APPROVE').length;

  // Fast-path: if all approve, skip synthesis LLM call
  if (vetoCount === 0) {
    return {
      overallVerdict: 'PROCEED',
      vetoCount: 0,
      approveCount,
      confidence: votes.reduce((sum, v) => sum + v.confidence, 0) / votes.length,
      narrative: `All ${approveCount} advisors cleared this payment.`,
      recommendedModality: 'push',
    };
  }

  const response = await client.messages.create({
    model: 'claude-sonnet-4-5',   // Better reasoning for synthesis
    max_tokens: 400,
    system: `You are the Synthesis Agent. You receive votes from ${votes.length} financial advisor
             AI agents and produce a final verdict and user-facing narrative.
             
             Rules:
             - If 3+ agents VETO/FLAG: overallVerdict = BLOCK
             - If 1-2 agents VETO/FLAG: overallVerdict = WARN_AND_HOLD  
             - narrative must be conversational, max 200 chars
             - recommendedModality: "voice" if urgent, "push" if moderate, "soft_block" if high risk
             
             Output JSON only matching SynthesisResult schema.`,
    messages: [{
      role: 'user',
      content: JSON.stringify({
        event: { amount: event.amountEurCents / 100, merchant: event.merchantName },
        votes: votes.map(v => ({ agent: v.agentName, verdict: v.verdict, reasoning: v.reasoning })),
        vetoCount,
        approveCount,
      })
    }]
  });

  return JSON.parse(response.content[0].text) as SynthesisResult;
}
⚡ SECTION 6: KAIROS Daemon — MCP Client Layer
Layer 3. The always-on guardian that orchestrates everything via Finn MCP.

6.1 KAIROS MCP Client
TypeScript

// packages/kairos-daemon/src/mcp-client.ts
// KAIROS's connection to Finn MCP.
// WRITE-ENABLED: Can call any tool, but only via confirmed ExecutionPlans.
// This is the ONLY place in the entire monorepo that calls Finn MCP WRITE tools.

import { Client } from '@modelcontextprotocol/sdk/client/index.js';
import { StreamableHTTPClientTransport } from '@modelcontextprotocol/sdk/client/streamableHttp.js';

export class KairosMcpClient {
  private client: Client;
  private isConnected = false;

  async connect(finnMcpUrl: string): Promise<void> {
    this.client = new Client({ name: 'kairos-daemon', version: '1.0.0' });
    const transport = new StreamableHTTPClientTransport(new URL(finnMcpUrl));
    await this.client.connect(transport);
    this.isConnected = true;

    // Subscribe to live bunq events via MCP resource notifications
    await this.client.subscribeResource({ uri: 'bunq://events/live' });
    this.client.setNotificationHandler(
      'notifications/resources/updated',
      (notification) => {
        if (notification.params.uri === 'bunq://events/live') {
          internalEventBus.emit('bunq:event', notification.params.metadata);
        }
      }
    );

    logger.info({ finnMcpUrl }, 'KAIROS connected to Finn MCP');
  }

  // READ operations — called freely by heartbeat loop + oracle
  async getBalance(accountId?: number) {
    return this.callTool('bunq_get_account_balance', { monetaryAccountId: accountId });
  }

  async listAccounts() {
    return this.callTool('bunq_list_accounts', {});
  }

  async searchTools(query: string, maxResults = 3) {
    return this.callTool('bunq_tool_search', { query, maxResults });
  }

  // WRITE operations — ONLY called from executeConfirmedPlan()
  // All write calls route through this single gateway
  async executeConfirmedPlan(plan: ExecutionPlan): Promise<PlanExecutionResult> {
    if (plan.status !== 'confirmed') {
      throw new Error(`Cannot execute plan ${plan.id}: status is '${plan.status}', must be 'confirmed'`);
    }
    if (Date.now() > plan.expiresAt) {
      throw new Error(`Plan ${plan.id} expired at ${new Date(plan.expiresAt).toISOString()}`);
    }

    const results: PlanStepResult[] = [];

    // Execute steps SEQUENTIALLY — financial operations must be ordered
    for (const step of plan.steps) {
      try {
        logger.info({ planId: plan.id, step: step.order, tool: step.mcpToolName }, 'Executing plan step');

        const result = await this.callTool(step.mcpToolName, {
          ...step.toolArguments,
          executionPlanId: plan.id,  // Required by Permission Gate for all WRITE ops
        });

        results.push({ stepOrder: step.order, status: 'success', result });
        await plansStore.updateStepStatus(plan.id, step.order, 'executed');

      } catch (error) {
        results.push({ stepOrder: step.order, status: 'failed', error: error.message });
        await plansStore.updateStepStatus(plan.id, step.order, 'failed');
        // Halt on first failure — do not continue partial execution
        throw new Error(`Plan execution halted at step ${step.order}: ${error.message}`);
      }
    }

    await plansStore.updateStatus(plan.id, 'executed');
    return { planId: plan.id, steps: results, completedAt: Date.now() };
  }

  private async callTool(name: string, args: Record<string, unknown>): Promise<unknown> {
    if (!this.isConnected) throw new Error('KAIROS MCP client not connected');
    const result = await this.client.callTool({ name, arguments: args });
    const content = result.content[0];
    if (content.type !== 'text') throw new Error(`Unexpected content type: ${content.type}`);
    return JSON.parse(content.text);
  }
}

export const kairosMcpClient = new KairosMcpClient();
6.2 KAIROS Heartbeat Loop (MCP-Aware)
TypeScript

// packages/kairos-daemon/src/heartbeat/loop.ts
// The KAIROS heartbeat — now powered by Finn MCP tool calls

const HEARTBEAT_INTERVAL_MS = 30_000;
const MAX_BLOCKING_BUDGET_MS = 15_000;

export async function startHeartbeatLoop(userId: string): Promise<void> {
  let ctx = { tick: 0, lastBalance: 0, activeInterventionId: undefined as string | undefined };

  // React to real-time bunq events IMMEDIATELY (don't wait for next tick)
  internalEventBus.on('bunq:event', async (event: BunqEvent) => {
    logger.info({ eventType: event.type }, 'Real-time event received — triggering immediate tick');
    await runHeartbeatTick(userId, ctx, event);
  });

  // Periodic tick for proactive checks (even without new events)
  setInterval(async () => {
    ctx.tick++;
    try {
      await runHeartbeatTick(userId, ctx, null);
    } catch (err) {
      logger.error({ err, tick: ctx.tick }, 'Heartbeat tick failed');
    }
  }, HEARTBEAT_INTERVAL_MS);
}

async function runHeartbeatTick(
  userId: string,
  ctx: HeartbeatContext,
  triggerEvent: BunqEvent | null
): Promise<void> {
  const tickStart = Date.now();

  // ── PHASE 1: RECALL (via Finn MCP read tools) ─────────────────────────────
  const [currentBalance, userProfile, activePatterns] = await Promise.all([
    kairosMcpClient.getBalance(),          // Finn MCP: bunq_get_account_balance
    profilesStore.getUserProfile(userId),
    patternsStore.getActivePatterns(userId),
  ]);

  // ── PHASE 2: REASON ───────────────────────────────────────────────────────
  const shouldRun = triggerEvent !== null ||
                    Math.abs(currentBalance.balanceEurCents - ctx.lastBalance) > 0 ||
                    ctx.tick % 10 === 0;  // Proactive check every 5 minutes

  if (!shouldRun) return;

  // Check if this event warrants a full BunqSwarm debate
  const shouldDebate = triggerEvent &&
    triggerEvent.type === 'PAYMENT_OUT' &&
    (triggerEvent.amountEurCents > 5000 ||
     currentBalance.balanceEurCents - triggerEvent.amountEurCents <
       (userProfile.rentAmount ?? 0) + 10000);

  let swarmDebate: SwarmDebate | undefined;

  if (shouldDebate && triggerEvent) {
    // Spawn BunqSwarm debate (parallel to ongoing tick processing)
    swarmDebate = await runSwarmDebate(
      {
        id: triggerEvent.id,
        amountEurCents: triggerEvent.amountEurCents,
        merchantName: triggerEvent.merchantName,
        counterpartyIban: triggerEvent.counterpartyIban,
        description: triggerEvent.description,
        userAccountId: triggerEvent.monetaryAccountId,
        timestamp: triggerEvent.timestamp,
      },
      swarmMcpClient,
      userProfile
    );

    logger.info({
      debateId: swarmDebate.id,
      verdict: swarmDebate.synthesisResult.overallVerdict,
      durationMs: swarmDebate.totalDurationMs,
    }, 'Swarm debate complete');
  }

  // Run pattern-based oracle (fast — no LLM calls)
  const patternHits = matchPatterns(activePatterns, triggerEvent, currentBalance, userProfile);

  // ── PHASE 3: REACT ────────────────────────────────────────────────────────
  const shouldIntervene =
    (swarmDebate && swarmDebate.synthesisResult.overallVerdict !== 'PROCEED') ||
    patternHits.length > 0;

  if (shouldIntervene && !ctx.activeInterventionId) {
    const intervention = await triggerIntervention({
      userId,
      triggerEvent,
      swarmDebate,
      patternHits,
      currentBalance: currentBalance.balanceEurCents,
      userProfile,
    });
    ctx.activeInterventionId = intervention.id;

    // Push to frontend via WebSocket
    websocketServer.broadcast(userId, { type: 'intervention', payload: intervention });
  }

  ctx.lastBalance = currentBalance.balanceEurCents;

  const elapsed = Date.now() - tickStart;
  if (elapsed > MAX_BLOCKING_BUDGET_MS) {
    logger.warn({ elapsed, tick: ctx.tick }, 'Heartbeat exceeded 15s blocking budget');
  }

  await tickLogsStore.append({ tick: ctx.tick, timestamp: Date.now(),
    verdict: shouldIntervene ? 'INTERVENE' : 'CLEAR', balanceEurCents: currentBalance.balanceEurCents });
}
6.3 Voice Pipeline (ToolSearch-Powered)
TypeScript

// packages/kairos-daemon/src/voice/pipeline.ts
// Voice → ToolSearch → Plan → Confirm → Execute
// The agent discovers which bunq tools to use by calling ToolSearch FIRST.

export async function processVoiceCommand(
  audioBuffer: Buffer,
  userId: string
): Promise<{ plan: ExecutionPlan; narratedText: string; audioBase64: string }> {

  // ── PHASE 1: TRANSCRIBE ──────────────────────────────────────────────────
  const transcript = await transcribeWithWhisper(audioBuffer);

  // ── PHASE 2: READ CURRENT STATE via Finn MCP ─────────────────────────────
  const accounts = await kairosMcpClient.listAccounts();
  const profile = await profilesStore.getUserProfile(userId);

  // ── PHASE 3: DISCOVER TOOLS via ToolSearch ───────────────────────────────
  // The agent doesn't assume which tools to use — it searches first
  // This is the core ToolSearch pattern: discover → inject → use
  const client = new Anthropic();

  const planningResponse = await client.messages.create({
    model: 'claude-opus-4-5',
    max_tokens: 1500,
    system: `You are the KAIROS Finance voice command planner.
             
             You have access to Finn MCP — a banking API via MCP tools.
             Use bunq_tool_search to discover which tools you need for this command.
             
             PLANNING RULES (these are absolute):
             1. Call bunq_tool_search with the banking operation you need
             2. Review the returned tools
             3. Build an ExecutionPlan with specific steps and exact amounts
             4. Write a natural-language narration of the plan
             5. STOP. Do not execute anything. Return the plan only.
             
             Output: ExecutionPlan JSON with narratedText field.`,
    tools: [
      {
        name: 'bunq_tool_search',
        description: 'Search for bunq banking tools by describing what you need',
        input_schema: {
          type: 'object',
          properties: {
            query: { type: 'string', description: 'What banking operation you need' },
            maxResults: { type: 'number', default: 3 },
          },
          required: ['query'],
        },
      }
    ],
    messages: [{
      role: 'user',
      content: `Voice command: "${transcript}"
                
                Account state: ${JSON.stringify(accounts)}
                User profile: ${JSON.stringify({
                  savingsGoals: profile.savingsGoals,
                  investmentPreferences: profile.investmentPreferences,
                  rentAmount: profile.rentAmount,
                })}
                
                Build an ExecutionPlan. Use bunq_tool_search to discover which tools you need.
                Return only the plan — do not attempt to execute anything.`
    }]
  });

  // Handle tool use (ToolSearch) + final plan extraction
  const plan = await handlePlanningResponse(planningResponse, client, accounts, profile, transcript);

  // Save plan with pending_confirmation status
  await plansStore.save({ ...plan, status: 'pending_confirmation', createdBy: 'voice_command' });

  // Generate TTS audio of the narration
  const audioBase64 = await textToSpeech(plan.narratedText);

  return { plan, narratedText: plan.narratedText, audioBase64 };
}
6.4 Receipt Vision Pipeline
TypeScript

// packages/kairos-daemon/src/receipt/pipeline.ts
// Vision extraction + Finn MCP tool calls for categorization

export async function processReceiptImage(
  imageBase64: string,
  userId: string
): Promise<{ extraction: ReceiptExtractionResult; plan?: ExecutionPlan }> {
  const client = new Anthropic();

  // ── STAGE 1: Vision Extraction ───────────────────────────────────────────
  const extractionResponse = await client.messages.create({
    model: 'claude-opus-4-5',
    max_tokens: 800,
    messages: [{
      role: 'user',
      content: [
        { type: 'image', source: { type: 'base64', media_type: 'image/jpeg', data: imageBase64 } },
        { type: 'text', text: `Extract all data from this receipt as JSON:
          { merchantName, merchantCategory, amount (EUR cents integer), currency, date (ISO 8601),
            lineItems: [{description, amount}], taxAmount, confidence (0.0-1.0) }` }
      ]
    }]
  });

  const extraction: ReceiptExtractionResult = JSON.parse(extractionResponse.content[0].text);

  // ── STAGE 2: Self-Verification ────────────────────────────────────────────
  if (extraction.lineItems?.length) {
    const lineTotal = extraction.lineItems.reduce((sum, item) => sum + item.amount, 0);
    if (Math.abs(lineTotal - extraction.amount) > 100) {
      extraction.anomalyFlag = `Sum mismatch: items=€${lineTotal/100}, total=€${extraction.amount/100}`;
      extraction.confidence *= 0.7;
    }
  }

  // ── STAGE 3: Finn MCP — Find Matching Savings Jar ────────────────────────
  const accounts = await kairosMcpClient.listAccounts();
  const savingsJars = accounts.filter(a => a.type === 'SAVINGS');
  const matchingJar = findBestJarMatch(extraction.merchantCategory, savingsJars);

  // ── STAGE 4: Build Plan (if jar found) ───────────────────────────────────
  let plan: ExecutionPlan | undefined;
  if (matchingJar) {
    // Use ToolSearch to find the internal transfer tool
    await kairosMcpClient.searchTools('internal transfer savings jar');

    plan = {
      id: generateId(),
      createdBy: 'intervention_engine',
      status: 'pending_confirmation',
      narratedText: `Got it — ${extraction.merchantName}, €${extraction.amount/100}. ` +
                    `Log to your ${matchingJar.description} jar?`,
      mcpToolsUsed: ['bunq_update_payment_description', 'bunq_transfer_to_savings_jar'],
      steps: [
        {
          order: 1,
          mcpToolName: 'bunq_update_payment_description',
          description: `Tag receipt: ${extraction.merchantName} - ${extraction.date}`,
          toolArguments: { description: `Receipt: ${extraction.merchantName} ${extraction.date}` },
          status: 'pending',
        },
      ],
      expiresAt: Date.now() + 5 * 60 * 1000,
      createdAt: Date.now(),
    };
    await plansStore.save(plan);
  }

  return { extraction, plan };
}
🌙 SECTION 7: Dream Mode (forked — same as KAIROS standalone)
Dream Mode implementation is identical to the KAIROS standalone spec (Section 8), with one addition: it uses kairosMcpClient for any bunq data reads instead of direct bunq API calls.

text

Key difference from KAIROS standalone:
  KAIROS standalone: dream worker calls bunq API directly
  Finn+KAIROS merged: dream worker connects to Finn MCP as a lightweight client

The forked child process must:
  1. Create its own SwarmMcpClient instance
  2. Connect to Finn MCP at process.env.FINN_MCP_URL
  3. Call only READ tools for the consolidation pass
  4. Never call WRITE tools (no executionPlanId available in dream context)
  5. Return DreamSession via process.send() to parent

All other Dream Mode behavior: identical to KAIROS standalone spec Section 8.
🖥️ SECTION 8: Frontend — Three New Components
The merged frontend has all KAIROS components plus three new ones for the swarm and MCP visibility.

8.1 SwarmDebateCard — The Killer Demo Component
TypeScript

// packages/frontend/src/components/SwarmDebateCard.tsx
// Shows the live multi-agent debate in real-time.
// This is the component that will make judges remember you.

// Layout when a debate is in progress:
┌─────────────────────────────────────────────────────────────┐
│  ⚖️ SWARM DEBATE IN PROGRESS                     2.3s...    │
│  €2,400 → Luxury Furniture Store                            │
├─────────────────────────────────────────────────────────────┤
│  🏦 CashFlow    [●●●●○] 80%  ❌ VETO                        │
│  Balance after: €180. Rent in 12 days.                      │
├─────────────────────────────────────────────────────────────┤
│  📈 Investment  [●●●●○] 75%  ❌ VETO                        │
│  Goal behind €600 this month.                               │
├─────────────────────────────────────────────────────────────┤
│  🧠 Coach       [●●●○○] 65%  🚩 FLAG                        │
│  3 late-night purchases this week. Stress signal.          │
├─────────────────────────────────────────────────────────────┤
│  🔍 Risk        [●●●●●] 90%  ⏸ HOLD                         │
│  First time at this merchant. High-value.                   │
├─────────────────────────────────────────────────────────────┤
│  🏺 Savings     [●●○○○] 45%  ⚠️ WARN                        │
│  Furniture jar: €340. Only partial coverage.                │
├─────────────────────────────────────────────────────────────┤
│  🧾 Receipt     [●●●○○] 60%  ✅ APPROVE                      │
│  Merchant category matches home furnishing.                 │
├─────────────────────────────────────────────────────────────┤
│  SYNTHESIS: 4 advisors flagged this.                        │
│  "You'd have €180 until rent. Sleep on it?"                 │
│                                                             │
│  [🛑 Hold payment]  [✅ Proceed anyway]  [💬 Tell me more]  │
└─────────────────────────────────────────────────────────────┘

// Animation: agents appear one-by-one as their votes come in (WebSocket streaming)
// Each agent pill: green (APPROVE), red (VETO), yellow (WARN/FLAG), orange (HOLD)
// Confidence shown as 5-dot progress bar
// Synthesis section appears after all 6 votes are visible
8.2 ToolActivityFeed — The MCP Transparency Component
TypeScript

// packages/frontend/src/components/ToolActivityFeed.tsx
// Shows real-time Finn MCP tool calls — makes the infrastructure visible.
// This is a key demo differentiator: judges can SEE the MCP calls happening.

// Layout (collapsible panel, default collapsed):
┌─────────────────────────────────────────────────────────────┐
│  🔧 Finn MCP Activity  ▼                                    │
├─────────────────────────────────────────────────────────────┤
│  ✅ bunq_tool_search("check balance")          12ms         │
│  ✅ bunq_get_account_balance(account: 2847391) 84ms         │
│  ✅ bunq_list_transactions(days: 30)           211ms        │
│  ⏳ bunq_tool_search("savings jar transfer")   ...          │
└─────────────────────────────────────────────────────────────┘

// Streams via WebSocket — each tool call emitted by KAIROS/Swarm as it happens
// Shows: tool name, arguments summary, duration, success/failure status
// Color coded: green = READ, orange = WRITE (requires confirmation), red = DESTRUCTIVE
8.3 AgentStatusPanel
TypeScript

// packages/frontend/src/components/AgentStatusPanel.tsx
// Header-level panel showing system health

┌────────────────────────────────────────────────────────────────────┐
│  Finn MCP  ● Online │ KAIROS ● Watching │ Swarm ● Ready │ 🔋 Live  │
└────────────────────────────────────────────────────────────────────┘

// Finn MCP status: connected / reconnecting / offline
// KAIROS status: watching (heartbeat running) / sleeping (no recent events)
// Swarm status: ready / debating (with agent count) / completed
// Battery icon = WebSocket connection strength
🗺️ SECTION 9: API Routes
text

FINN MCP SERVER (port 3001):
  POST /mcp                          → Streamable HTTP MCP endpoint
  POST /webhooks/bunq                → bunq webhook receiver (185.40.108.0/22 only)
  GET  /health                       → Finn MCP health check
  GET  /tools                        → List all registered tools + load strategies (debug)

KAIROS DAEMON (port 3000):
  POST /api/voice                    → multipart audio → transcribe → plan → TTS
  POST /api/plans/:planId/confirm    → confirm plan → executeConfirmedPlan()
  DELETE /api/plans/:planId          → cancel plan
  POST /api/receipt                  → multipart image → vision → Finn MCP categorize
  POST /api/interventions/:id/respond → { response: 'confirmed'|'dismissed' }
  GET  /api/status                   → system health, tick count, debate count
  GET  /api/dream/today              → today's DreamSession if exists
  GET  /api/tools/activity           → last 20 Finn MCP tool calls (for ToolActivityFeed)
  WS   /ws/:userId                   → WebSocket: interventions, debates, tool activity
📐 SECTION 10: Tech Stack
Layer	Technology	Why
MCP Server	@modelcontextprotocol/sdk McpServer	Official SDK, Streamable HTTP transport
MCP Transport	Streamable HTTP	Required for remote deployment; stdio is local-only
MCP Client	@modelcontextprotocol/sdk Client	Same SDK, bidirectional
Tool Search	BM25 (custom) + Ollama nomic-embed-text	Hybrid: keyword precision + semantic recall
Primary LLM	claude-opus-4-5	Planning agent, synthesis agent, vision, dream mode
Sub-Agent LLM	claude-sonnet-4-5	Swarm agents — NOT haiku (haiku lacks tool_reference support)
Voice STT	whisper.cpp local binary	Zero API cost, offline capable
Voice TTS	ElevenLabs API → espeak-ng fallback	Demo quality → offline fallback
Daemon Runtime	Node.js 22 + Fastify 5	Non-blocking I/O for heartbeat
Memory	better-sqlite3 + sqlite-vec	Local-first, vector search, zero cloud
Embeddings	Ollama nomic-embed-text	100% local, 768-dim, fast
Scheduler	node-cron 3.x	Dream Mode 2am cron
Process isolation	child_process.fork()	Dream Mode isolation
Monorepo	Turborepo + pnpm workspaces	Fast builds, layer boundaries
Frontend	React 19 + Vite 6 + Tailwind 4 + shadcn/ui	Speed + polish
Real-time	ws 8.x native WebSocket	Sub-100ms intervention delivery
Tunnel	cloudflared or ngrok	Expose both ports for hackathon
🗺️ SECTION 11: Build Order for Your Coding Agent
text

PHASE 0: Monorepo Scaffolding (20 mins)
  Task 0.1: Turborepo + pnpm workspace scaffold
            → All directories from Section 1
            → tsconfig.json (strict) in all packages
            → CLAUDE.md at repo root (from Section 2)
            → .env.example (from Section 12)

  Task 0.2: All shared types (Section 3)
            → packages/shared/src/types/mcp.ts
            → packages/shared/src/types/swarm.ts
            → packages/shared/src/types/memory.ts (KAIROS types)
            → packages/shared/src/types/interventions.ts
            → packages/shared/src/logger.ts (pino)

  Task 0.3: .mcp.json at repo root
            { "mcpServers": { "finn-mcp": {
              "url": "http://localhost:3001/mcp",
              "transport": "streamableHttp" } } }

PHASE 1: Finn MCP — bunq Auth + Core (45 mins)
  Task 1.1: bunq auth (packages/finn-mcp/src/bunq/auth.ts)
            → 3-step: installation → device-server → session-server
            → Session refresh at 55-minute idle threshold
  Task 1.2: Request signer (packages/finn-mcp/src/bunq/signer.ts)
            → RSA-SHA256 signing of all requests
            → All 8 required headers
  Task 1.3: bunq typed client (packages/finn-mcp/src/bunq/client.ts)
            → get(), post() with auto-signing and retry (exp backoff, 3 attempts)
  Task 1.4: Session manager (packages/finn-mcp/src/bunq/session.ts)
            → getValidSession() — checks expiry, refreshes if needed

PHASE 2: Finn MCP — MCP Server + Tool Registry (60 mins)
  Task 2.1: McpServer bootstrap (packages/finn-mcp/src/server.ts)
            → McpServer with Streamable HTTP transport
            → Server instructions text (for ToolSearch discoverability)
            → Fastify wrapper for HTTP + webhook endpoints
            → IP validation for bunq webhook endpoint (185.40.108.0/22)
  Task 2.2: Permission Gate (packages/finn-mcp/src/permissions/gate.ts)
            → READ: auto-approve + log
            → WRITE: verify confirmed ExecutionPlan
            → DESTRUCTIVE: 2-step confirm + 10s delay
            → Audit log for all decisions
  Task 2.3: 8 ALWAYS_LOAD tools (packages/finn-mcp/src/registry/always-load.ts)
            → bunq_tool_search (placeholder — implemented in Phase 3)
            → bunq_get_account_balance
            → bunq_list_accounts
            → bunq_create_draft_payment
            → bunq_freeze_card
            → bunq_emergency_lock_all_cards
            → bunq_get_session_status
            → bunq_health_check
  Task 2.4: Deferred tool categories (packages/finn-mcp/src/registry/categories/)
            → accounts.ts: bunq_get_account_details, bunq_list_monetary_accounts
            → payments.ts: bunq_create_payment, bunq_get_payment, bunq_list_payments
            → transactions.ts: bunq_list_transactions, bunq_search_transactions
            → cards.ts: bunq_get_card_limits, bunq_update_card_limits
            → savings.ts: bunq_create_savings_jar, bunq_transfer_to_savings_jar,
                          bunq_create_auto_save_rule
            → scheduling.ts: bunq_schedule_payment, bunq_cancel_scheduled_payment,
                              bunq_list_upcoming_payments
            → contacts.ts: bunq_list_contacts, bunq_get_contact_by_iban
            → webhooks.ts: bunq_register_webhook, bunq_list_webhooks
  Task 2.5: Webhook bridge (packages/finn-mcp/src/bunq/webhook-receiver.ts)
            → Parse BunqWebhookPayload
            → MCP server notification (notifications/resources/updated)
            → Internal event bus emit

PHASE 3: Finn MCP — ToolSearch (45 mins)
  Task 3.1: BM25 indexer (packages/finn-mcp/src/toolsearch/indexer.ts)
            → tokenize all tool definitions at startup
            → Build IDF map, calculate avgDocLength
            → searchBm25() with k1=1.5, b=0.75
  Task 3.2: Semantic matcher (packages/finn-mcp/src/toolsearch/matcher.ts)
            → Ollama nomic-embed-text embeddings for all tool descriptions
            → cosine similarity search
            → Returns ranked ScoredTool[]
  Task 3.3: ToolSearch tool registration (packages/finn-mcp/src/toolsearch/index.ts)
            → registerToolSearch() registers bunq_tool_search as McpServer tool
            → Hybrid merge: BM25 40% + semantic 60%
            → Returns tool_reference blocks (MCP protocol)
  Task 3.4: Smoke test Finn MCP
            → Start server: cd packages/finn-mcp && pnpm dev
            → Connect Claude Desktop with .mcp.json
            → Test: "What is my account balance?" → should call bunq_get_account_balance
            → Test: ToolSearch("investment goal") → should return savings tools

PHASE 4: KAIROS Daemon — Memory + MCP Client (30 mins)
  Task 4.1: SQLite setup (packages/kairos-daemon/src/memory/db.ts)
            → All migrations from shared data model
            → transactions, patterns, profiles, plans, interventions, tick_logs, dream_sessions
  Task 4.2: All memory stores (packages/kairos-daemon/src/memory/)
            → transactions.ts, patterns.ts, profiles.ts, plans.ts, interventions.ts
  Task 4.3: KAIROS MCP Client (packages/kairos-daemon/src/mcp-client.ts)
            → Client connecting to Finn MCP at FINN_MCP_URL
            → Resource subscription for 'bunq://events/live'
            → executeConfirmedPlan() — the single write gateway
            → Read wrappers: getBalance(), listAccounts(), searchTools()

PHASE 5: BunqSwarm — All Agents + Debate Engine (60 mins)
  Task 5.1: SwarmMcpClient (packages/bunqswarm/src/mcp-client.ts)
            → READ-ONLY client connecting to Finn MCP
            → Read wrappers: getBalance(), listTransactions(), listAccounts()
            → Enforce read-only: throw if WRITE tool is requested
  Task 5.2: All 6 swarm agents (packages/bunqswarm/src/agents/)
            → receipt.ts, cashflow.ts, risk-sentinel.ts
            → savings.ts, investment.ts, coach.ts
            → Each: claude-sonnet-4-5, max_tokens 200, JSON output
            → Bounded context per agent (not shared full transaction history)
  Task 5.3: Synthesis agent (packages/bunqswarm/src/synthesis.ts)
            → claude-opus-4-5, max_tokens 400
            → Fast-path if all agents APPROVE (skip LLM call)
            → Produces SynthesisResult with narrative + modality recommendation
  Task 5.4: Debate engine (packages/bunqswarm/src/debate.ts)
            → runSwarmDebate(): fetch shared context → Promise.all(6 agents) → synthesis
            → DebateTriggerCriteria check before spawning debate
            → Target: < 8 seconds total debate time

PHASE 6: KAIROS Daemon — Heartbeat + Interventions (30 mins)
  Task 6.1: Heartbeat loop (packages/kairos-daemon/src/heartbeat/loop.ts)
            → 30s periodic tick + immediate event-driven tick
            → Recall phase: Finn MCP read calls
            → Reason phase: DebateTriggerCriteria check → runSwarmDebate if needed
            → Pattern matching (local — no LLM)
            → React phase: triggerIntervention if needed
  Task 6.2: Intervention Engine (packages/kairos-daemon/src/intervention/)
            → selectModality() decision matrix
            → All handler types: LOW_BALANCE, IMPULSE_BUY, SALARY_RECEIVED,
                                  SUBSCRIPTION_DUPLICATE, DREAM_SUGGESTION
            → WebSocket broadcast to frontend

PHASE 7: Voice + Receipt Pipelines (30 mins)
  Task 7.1: Voice pipeline (packages/kairos-daemon/src/voice/pipeline.ts)
            → Whisper transcription
            → Claude planning agent with bunq_tool_search tool available
            → Plan saved as pending_confirmation
            → TTS via ElevenLabs → espeak fallback
  Task 7.2: Receipt pipeline (packages/kairos-daemon/src/receipt/pipeline.ts)
            → Claude vision extraction
            → Self-verification (line items sum check)
            → Finn MCP: listAccounts → find savings jar
            → Plan creation for jar logging
  Task 7.3: API routes (packages/kairos-daemon/src/api/routes.ts)
            → All routes from Section 9
            → WebSocket server at /ws/:userId

PHASE 8: Dream Mode + Pattern Brain (30 mins)
  Task 8.1: Pattern Brain (packages/kairos-daemon/src/pattern-brain/)
            → Markdown pattern files in data/patterns/
            → SQLite storage + sqlite-vec embeddings
            → refinePattern() after confirmed interventions
            → maybeCreateNewPattern() after novel confirmed interventions
  Task 8.2: Dream Mode (packages/kairos-daemon/src/dream-mode/)
            → scheduler.ts: node-cron 2am, child_process.fork()
            → worker.ts: connects to Finn MCP as lightweight client
            → Consolidation pass + suggestion generation + morning briefing
            → 10-minute kill safeguard on forked process

PHASE 9: Frontend (60 mins)
  Task 9.1: Shared hooks
            → useKairosWebSocket.ts (reconnect with exp backoff)
            → useVoice.ts (MediaRecorder + TTS playback)
  Task 9.2: Core components
            → VoiceOrb.tsx (voice command UI)
            → ReceiptScanner.tsx (camera + vision)
            → ConfirmationModal.tsx (plan display + expiry countdown)
            → DreamBriefing.tsx (morning modal + suggestions)
  Task 9.3: New swarm + MCP components
            → SwarmDebateCard.tsx (real-time debate visualization)
            → ToolActivityFeed.tsx (live MCP tool call feed)
            → AgentStatusPanel.tsx (system health header)
  Task 9.4: App.tsx layout
            → Header: AgentStatusPanel
            → Center: VoiceOrb
            → Bottom row: ReceiptScanner, ToolActivityFeed (collapsed)
            → Overlays: SwarmDebateCard, ConfirmationModal, DreamBriefing

PHASE 10: Integration + Demo Seed (30 mins)
  Task 10.1: Startup sequence (packages/kairos-daemon/src/index.ts)
             1. Finn MCP server starts (port 3001)
             2. KAIROS MCP client connects to Finn MCP
             3. BunqSwarm MCP client connects to Finn MCP
             4. SQLite migrations run
             5. Warm-start: fetch 200 transactions via Finn MCP
             6. KAIROS Fastify server starts (port 3000)
             7. Heartbeat loop starts
             8. Dream Mode scheduled
  Task 10.2: Demo seed script
             → 90-day realistic transaction history
             → 3 planted anomalies (duplicate subscription, late-night purchase, rent risk)
             → 5 pre-seeded patterns with high confidence
             → 1 completed DreamSession with 3 suggestions
  Task 10.3: .mcp.json for Claude Desktop demo
             → Enables any judge to connect Claude Desktop to Finn MCP
             → They can type "What did I spend last month?" and watch it work
🌍 SECTION 12: Environment Variables
Bash

# .env.example

# ── Finn MCP Server ──────────────────────────────────────────────────────
FINN_MCP_PORT=3001
FINN_MCP_URL=http://localhost:3001/mcp     # Used by KAIROS + BunqSwarm clients

# ── bunq ─────────────────────────────────────────────────────────────────
BUNQ_API_KEY=                              # bunq Personal Access Token
BUNQ_PRIVATE_KEY=                          # RSA-2048 private key, base64-encoded PEM
BUNQ_ENVIRONMENT=sandbox                   # 'sandbox' for hackathon
BUNQ_USER_ID=                              # Retrieved after auth, stored in Finn MCP
BUNQ_MONETARY_ACCOUNT_ID=                  # Primary account to monitor
WEBHOOK_URL=                               # HTTPS URL bunq sends events to (Finn MCP)

# ── Anthropic ─────────────────────────────────────────────────────────────
ANTHROPIC_API_KEY=                         # Anthropic API key

# ── Voice ─────────────────────────────────────────────────────────────────
ELEVENLABS_API_KEY=                        # ElevenLabs TTS
ELEVENLABS_VOICE_ID=                       # Voice ID
WHISPER_BINARY_PATH=./bin/whisper          # Path to local whisper.cpp binary
WHISPER_MODEL_PATH=./models/ggml-base.bin  # Whisper model file

# ── Ollama (local embeddings for ToolSearch + Pattern Brain) ───────────────
OLLAMA_BASE_URL=http://localhost:11434

# ── KAIROS Daemon ─────────────────────────────────────────────────────────
KAIROS_PORT=3000
DB_PATH=./packages/kairos-daemon/data/kairos.db
PATTERNS_PATH=./packages/kairos-daemon/data/patterns

# ── Application ──────────────────────────────────────────────────────────
NODE_ENV=development
LOG_LEVEL=info
USER_TIMEZONE=Europe/Amsterdam             # For Dream Mode scheduling
🎬 SECTION 13: Demo Script (4 Minutes)
text

[0:00 - 0:20] THE ECOSYSTEM REVEAL
Open Claude Desktop. Show .mcp.json already loaded.
Type: "What is my current balance?"
Watch Claude call bunq_tool_search("account balance")
→ ToolSearch returns bunq_get_account_balance
→ Claude calls it → "Your balance is €2,347.80"

Say to judges: "That's Claude Desktop — any MCP client — talking directly
to bunq's live API through Finn MCP. Any team can build on this."

[0:20 - 1:00] THE MORNING BRIEFING
Switch to the KAIROS web app.
DreamBriefing modal appears automatically.
Voice plays: "Good morning. You spent €340 on food delivery — €140 over usual.
Rent is in 6 days, balance looks comfortable. One suggestion for you."
Show suggestion card: "Redirect €100 food delivery savings to Holiday jar?"
Tap "Do it" → Finn MCP: bunq_tool_search → bunq_transfer_to_savings_jar → executed.
ToolActivityFeed shows the chain of MCP tool calls in real time.

[1:00 - 1:40] THE SWARM DEBATE (The showstopper)
Trigger the pre-seeded large payment (€2,400 furniture store).
SwarmDebateCard slides up — agents appear one by one:
  CashFlow: ❌ VETO — "Balance after: €180. Rent in 12 days."
  Investment: ❌ VETO — "Goal behind €600 this month."
  Coach: 🚩 FLAG — "3 late-night purchases this week."
  Risk: ⏸ HOLD — "First-time merchant, high-value."
  Savings: ⚠️ WARN — "Furniture jar: €340 partial coverage only."
  Receipt: ✅ APPROVE — "Category matches home furnishing."
Synthesis appears: "4 advisors flagged this. You'd have €180 until rent."
Tap "Hold payment" → Finn MCP creates bunq draft payment (NOT confirmed).
Voice plays the intervention message.

[1:40 - 2:20] VOICE INVESTMENT EXECUTION
Tap VoiceOrb. Speak:
"My bonus arrived — move 30% to savings and invest the rest in green funds"
Watch ToolActivityFeed:
  → bunq_tool_search("savings transfer")
  → bunq_tool_search("investment payment")
  → bunq_list_accounts
  → Plan built: €450 → Easy Savings, €1,050 → Peaks IBAN
TTS plays: "Got it. €450 to Easy Savings, €1,050 to your Peaks account. Confirm?"
Tap Confirm → executeConfirmedPlan() → Finn MCP writes two payments.
Success confirmation plays.

[2:20 - 2:50] THE RECEIPT SCAN
Tap camera. Point at printed receipt (IKEA, €234.50).
Extraction appears instantly: IKEA / €234.50 / Furniture / today.
Finn MCP suggests: "Log to your Home savings jar?"
Tap confirm → Finn MCP: bunq_update_payment_description executes.

[2:50 - 3:30] THE COUP DE GRÂCE — Claude Desktop
Return to Claude Desktop (still connected to Finn MCP).
Type: "Show me my top spending categories this month and suggest where to cut"
Watch: bunq_tool_search → bunq_list_transactions → claude analyzes →
"Your top 3 categories: Food Delivery (€340), Transport (€124), Entertainment (€89).
Food delivery is 68% above last month. Want me to create a food budget rule?"
Type: "Yes, €200 limit on food delivery this month"
Watch: bunq_tool_search → plan created → Claude presents plan → confirm →
bunq saves budget rule.

Final line to judges:
"Finn MCP is the gift to the bunq ecosystem. KAIROS is the always-on guardian.
BunqSwarm is the intelligence. Together: the complete €10,000 stack."
✅ SECTION 14: Compliance With Altura Spec-Driven Approach
Markdown

ALTURA COMPLIANCE MAP:

✅ Monorepo (Turborepo, enforced boundaries per CLAUDE.md layer contract)
✅ AI-First tooling (.mcp.json — Claude Code + Claude Desktop connect natively)
✅ Spec-Kit (this document = /specs/ directory content)
✅ Markdown DSL (:::STRICT_REQUIREMENT::: blocks throughout)
✅ Scout & Compress (CLAUDE.md Section 8: "Scout before coding")
✅ CLAUDE.md (repo root, Section 2 of this spec)
✅ Spec PR → Code flow (read entire spec before writing code — enforced by prefix prompt)

CRITICAL ADDITIONS FOR THIS PROJECT vs KAIROS STANDALONE:
  The Layer Contract (CLAUDE.md Section 1) is the most important Altura guardrail.
  Without it, a coding agent will happily import kairos-daemon from bunqswarm,
  create a second bunq auth module in KAIROS, and call bunq write endpoints
  from swarm agents. The Layer Contract prevents all three failure modes.

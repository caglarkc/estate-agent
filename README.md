# EstatePilot

AI-powered copilot for UK estate agent consultants to triage inbound customer messages, match property listings, score leads, draft replies, and generate CRM follow-up notes with human-in-the-loop approval.

## Key Features

- **3-Panel Consultant Workbench**:
  - **Messages Panel** (`MessagePanel`): Displays inbound customer messages and flags cooling leads via `detectDriftAlerts` (`lastContactDays > 2` and `sentimentSignal === "fading"`).
  - **Agent Workbench & Trace** (`AgentChat`, `AlternativesPanel`, `ApprovalButtons`, `TracePanel`): Streams live agent execution steps, displays alternative available listings, and lets the consultant edit, approve, or regenerate drafts.
  - **Property & Insights Inspector** (`PropertyCard`, `LeadScore`, `InsightsPanel`): Shows matched property metadata, rule-based lead temperature (`HOT` / `WARM` / `COLD`), proactive alerts, and an on-demand LLM manager summary.
- **Intent-Routed Declarative Workflows**: Extracts structured JSON intent (`availability`, `pricing`, `viewing`, `application_status`, `general`) via `extractIntent` and runs the corresponding workflow through `workflowRunner`.
- **Listing-Faithful Self-Critique**: In the `viewing` workflow (used for `viewing` and `availability` intents), a dedicated `self-critique` LLM step and `merge` step validate the generated draft against matched property data so unverified property details are not fabricated.
- **Human-in-the-Loop Approval Gate**: `approvalGate` manages `idle` -> `pending` -> `approved` | `edited` | `regenerated` transitions; approving a draft automatically runs `createFollowUp` to produce a two-sentence CRM note.
- **Morning Briefing & Proactive Engine**:
  - `generateBriefing` produces 3-4 priority bullets on app load from message and listing metrics (`MorningBriefing`).
  - `startProactiveEngine` checks every 30 seconds for aging `pending`/`approved` leads (>= 2 minutes) and repeat senders (>= 2 processed messages).
- **Multi-Provider LLM Support**: Switches between Anthropic, OpenAI, Google Gemini, OpenRouter, and local Ollama via `VITE_LLM_PROVIDER`.

## Tech Stack

- **Frontend**: React 18, TypeScript, Vite, Tailwind CSS
- **Testing**: Vitest, React Testing Library, jsdom
- **LLM Integration**: Direct browser `fetch` client (`src/lib/llmClient.ts`) supporting Anthropic, OpenAI, Gemini, OpenRouter, and Ollama
- **Data**: Local mock listings (`src/data/mockListings.json`) and customer messages (`src/data/mockMessages.ts`)

## Architecture

```text
Customer Message
      │
      ▼
agentController.runAgent()
  ├── extractIntent() ──► llmClient
  └── getWorkflow(intent_type) ──► workflowRunner
        │
        ├── viewing   (viewing / availability): searchListings -> checkAvailability? -> scoreLead -> draft-reply -> self-critique -> merge
        ├── pricing   (pricing):                searchListings -> scoreLead -> draft-reply
        ├── status    (application_status):     draft-reply
        └── general   (general / fallback):     searchListings -> checkAvailability? -> scoreLead -> draft-reply
      │
      ▼
approvalGate (pending -> approved | edited | regenerated)
      │
      └── on approve ──► createFollowUp ──► llmClient (CRM note)
```

### Tool Registry

`src/agent/toolRegistry.ts` registers five tools invoked by workflow steps and the approval gate:

- `searchListings`: Matches `mockListings.json` against extracted `city`, `pet`, `furnished`, `bedrooms`, and `property_keywords`, returning a `primary` match and up to three `available` `alternatives`.
- `checkAvailability`: Returns property `status` and `viewing_slots` for a matched property ID.
- `scoreLead`: Computes a rule-based `HOT` / `WARM` / `COLD` score and signal list from intent and message keywords.
- `draftReply`: Prompts the configured LLM to draft a listing-faithful customer reply.
- `createFollowUp`: Prompts the configured LLM to generate a two-sentence CRM follow-up note after approval.

Outside the registry, `generateBriefing` generates startup priorities and `detectDriftAlerts` flags fading leads.

## Project Structure

```text
.
├── index.html
├── package.json
├── vite.config.ts
├── vitest.config.ts
├── .env.example
└── src/
    ├── App.tsx                     # Main 3-panel workspace and state orchestration
    ├── agent/
    │   ├── agentController.ts      # Intent extraction, self-review helpers, runAgent entry point
    │   ├── approvalGate.ts         # Approval state transitions and CRM follow-up trigger
    │   ├── proactiveEngine.ts      # 30s background interval for aging and repeat-contact alerts
    │   ├── toolRegistry.ts         # Central registry for agent tools
    │   ├── workflowRunner.ts       # Executor for tool, llm, conditional, and merge steps
    │   ├── workflowTypes.ts        # Declarative workflow step type definitions
    │   └── workflows/              # Intent-specific workflow definitions (viewing, pricing, status, general)
    ├── components/                 # UI panels, cards, trace view, approval controls, modal
    ├── data/                       # Mock property listings (JSON) and customer messages (TS)
    ├── lib/llmClient.ts            # Multi-provider LLM HTTP client
    ├── prompts/                    # Markdown system prompts loaded by workflowRunner
    ├── tools/                      # Individual tool implementations + briefing & drift detection
    ├── types/index.ts              # Shared domain interfaces
    └── test/
        ├── setup.ts                # Vitest setup with mocked fetch/env for non-integration runs
        └── integration/            # Integration test suites
```

## Getting Started

### Prerequisites

- Node.js (v18+ recommended) and npm

### Installation

```bash
git clone https://github.com/caglarkc/estate-agent.git
cd estate-agent
npm install
```

### Configuration

Copy `.env.example` to `.env` and configure your chosen LLM provider:

```bash
cp .env.example .env
```

Available environment variables (`src/lib/llmClient.ts`):

| Variable | Default | Description |
|---|---|---|
| `VITE_LLM_PROVIDER` | `anthropic` | Provider to use: `anthropic`, `openai`, `gemini`, `openrouter`, or `ollama` |
| `VITE_ANTHROPIC_API_KEY` | — | Anthropic API key (`claude-sonnet-4-20250514`) |
| `VITE_OPENAI_API_KEY` | — | OpenAI API key (`gpt-4o`) |
| `VITE_GEMINI_API_KEY` | — | Google Gemini API key |
| `VITE_GEMINI_MODEL` | `gemini-2.0-flash` | Gemini model ID |
| `VITE_OPENROUTER_API_KEY` | — | OpenRouter API key |
| `VITE_OPENROUTER_MODEL` | `mistralai/mistral-7b-instruct` | OpenRouter model ID |
| `VITE_OLLAMA_BASE_URL` | `http://localhost:11434` | Local Ollama base URL |
| `VITE_OLLAMA_MODEL` | `llama3.2` | Local Ollama model name |

### Running the App

```bash
npm run dev       # Start Vite dev server (default: http://localhost:5173)
npm run build     # Type-check with tsc -b and build production bundle
npm run preview   # Preview production build locally
```

## Testing

```bash
npm test                 # Run Vitest suite once
npm run test:integration # Run integration tests under src/test/integration
npm run test:watch       # Run Vitest in watch mode
npm run test:ui          # Open Vitest UI
```

For standard (non-integration) test runs, `src/test/setup.ts` mocks `globalThis.fetch` and `import.meta.env` unless `VITE_LLM_PROVIDER` is set to `gemini`. Running `npm run test:integration` uses the provider credentials configured in `.env` and may make live network calls to your LLM provider.

## License

Licensed under the [Apache License 2.0](LICENSE).

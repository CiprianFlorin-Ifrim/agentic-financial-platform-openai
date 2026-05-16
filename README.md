# Agentic Financial Platform

A multi-agent deal pricing and scenario analysis system built with Google ADK, FastAPI, and React -- powered by OpenAI models. Banking professionals upload loan scenarios as CSV files and receive ranked recommendations from a six-agent pipeline with real-time streaming and animated agent tracing.

The project is a stateful, multi-agent system where six specialized AI agents coordinate through an orchestration graph, call deterministic financial engines, persist results to a database, and stream their execution progress to the frontend in real time.


## Interface

<img width="1530" height="952" alt="boot" src="https://github.com/user-attachments/assets/5df5c268-6a21-4091-be4f-1ac359966836" />
<br>
<img width="1530" height="952" alt="conversation" src="https://github.com/user-attachments/assets/42e12e84-8e17-4922-94f3-f2f53ab9ba12" />


## Demo

[![Demo Video](https://img.youtube.com/vi/Hs51BHn9rI0/maxresdefault.jpg)](https://youtu.be/Hs51BHn9rI0)


## What Was Built

A production-style financial platform where AI agents perform actions for users instead of just generating text. The system:

- Parses uploaded CSV files containing loan deal scenarios.
- Routes each scenario through a risk engine (Basel III capital calculations) and a revenue engine (NII, cost of capital, return on RWA).
- Scores and ranks all scenarios using a composite optimization function that balances bank profitability against client pricing.
- Persists the best deal to a SQLite database.
- Maintains conversational memory across turns so users can ask follow-up questions about previous results.
- Streams the entire pipeline execution to the frontend as SSE events, with an animated agent trace panel showing which agent is active at each step.

The main layer is the orchestration agent. It decides when to delegate, what parameters to pass, how to interpret engine outputs, and how to present results. The financial calculations themselves are deterministic, the agents reason about when and how to use them.


## How It Uses OpenAI APIs

Six agents powered by OpenAI models via Google ADK's model registry:

| Agent | What It Does | OpenAI Model |
|-------|-------------|--------------|
| IRIS  | Routes user intent. Answers simple questions directly, delegates complex analysis to FAO. | gpt-4.1 |
| FAO   | Orchestrates the full deal pipeline. Calls ARIA, PRISM, APEX, NEXUS in sequence via tool use. | gpt-4.1 |
| ARIA  | Calls the risk-weighted asset engine. Interprets Basel III capital charges. | gpt-4.1-mini |
| PRISM | Calls the revenue modelling engine. Analyzes NII and return metrics. | gpt-4.1-mini |
| APEX  | Runs the composite scoring function. Selects and explains the optimal deal. | gpt-4.1-mini |
| NEXUS | Persists deals to SQLite. Retrieves historical results on request. | gpt-4.1-mini |

Every agent uses OpenAI function calling (tool use) to invoke deterministic Python tools. The models reason about which tools to call, with what arguments, and how to synthesize the outputs. Two model tiers keep costs low: gpt-4.1 for orchestration (deeper reasoning across agents) and gpt-4.1-mini for leaf agents (single tool calls, fast execution). This follows the small-big approach.


## Why AI Was Necessary

The agents have to make real decisions and so they need to reason about the data they have and the tools at their disposal, together with the output they have to create:

- IRIS decides whether a query needs the full pipeline or can be answered directly. A greeting gets a direct response. A CSV upload triggers a six-agent pipeline. This routing cannot be hardcoded because user intent is ambiguous.
- FAO sequences four specialist agents, passing outputs from one as inputs to the next. It handles partial failures, missing data, and edge cases in the scenario set.
- APEX normalizes competing metrics (return on RWA vs interest rate), applies weighted scoring, and writes a human-readable explanation of the trade-offs. The scoring function is deterministic but the interpretation requires language understanding.
- NEXUS interprets unstructured save requests ("save the best deal", "commit to database", "store that result") and maps them to structured database operations.

Without AI, this would require a rigid form-based UI, whilst with AI, users interact naturally and the system figures out the execution path.


## Architecture

```
User
  |
IRIS (interface agent, gpt-4.1)
  |
  |-- answers directly: greetings, acronyms, platform questions
  |-- transfers to FAO for pipeline tasks (sub_agents)
        |
        FAO (orchestrator, gpt-4.1)
          |-- AgentTool -> ARIA   (gpt-4.1-mini)  risk-weighted assets
          |-- AgentTool -> PRISM  (gpt-4.1-mini)  revenue modelling
          |-- AgentTool -> APEX   (gpt-4.1-mini)  scoring and selection
          |-- AgentTool -> NEXUS  (gpt-4.1-mini)  deal persistence
```

IRIS handles conversation and routes pipeline requests to FAO via ADK's sub_agents mechanism (transfer_to_agent). FAO delegates to four specialist agents via AgentTool. This design gives real-time visibility into sub-agent execution in the SSE event stream while keeping conversation handling separate from pipeline logic.


## Engines

ARIA and PRISM wrap deterministic calculation engines (no LLM calls):

- `backend/engines/aria.py` -- Basel III standardised approach: rating-based risk weights, collateral modifiers, product-type modifiers, tenor scaling.
- `backend/engines/prism.py` -- Revenue model: NII, cost of capital (12% hurdle), operating costs (20% of NII), return on RWA, revenue score.


## Backend

FastAPI application serving three routers:

- `POST /assistant/chat` -- SSE streaming endpoint. Accepts JSON or multipart (CSV upload). Streams progress stages and text tokens to the frontend.
- `GET /deals` and `GET /deals/{id}` -- REST endpoints for querying saved deals.
- `POST /engines/aria` and `POST /engines/prism` -- Direct engine access for testing.

Key backend components:

- `backend/config.py` -- Model configuration (STD_MODEL, LITE_MODEL).
- `backend/database.py` -- SQLite with tables: deals, scenario_runs, agent_sessions, traces, logs.
- `backend/session_service.py` -- ADK-compatible SQLiteSessionService with full BaseSessionService contract.
- `backend/telemetry.py` -- OpenTelemetry spans and Python log records written to SQLite.
- `backend/agents/csv_parser.py` -- Validates and parses uploaded CSV/Excel files into Scenario objects.


## Frontend

React/Vite single-page application with:

- Real-time SSE streaming with token-by-token text rendering.
- Animated agent trace panel showing pipeline progress (IRIS, FAO, ARIA, PRISM, APEX, NEXUS).
- CSV/Excel file upload with drag-and-drop staging.
- Markdown rendering via Streamdown with table support and CSV download.
- IBM Carbon-inspired dark theme with IBM Plex Mono/Sans typography.
- Carbon-style tooltips on agent nodes and controls.


## Project Structure

```
agentic-financial-platform/
  .env                              OPENAI_API_KEY
  backend/
    main.py                         FastAPI entry point, telemetry init
    config.py                       STD_MODEL + LITE_MODEL
    database.py                     SQLite tables and helpers
    telemetry.py                    OpenTelemetry + logging to SQLite
    session_service.py              ADK SQLiteSessionService
    schemas.py                      Pydantic request/response models
    agents/
      interface_agent.py            IRIS
      fao_agent.py                  FAO orchestrator
      aria_agent.py                 ARIA risk agent
      prism_agent.py                PRISM revenue agent
      apex_agent.py                 APEX scoring agent
      nexus_agent.py                NEXUS persistence agent
      csv_parser.py                 CSV/Excel parser
    engines/
      aria.py                       Deterministic RWA calculator
      prism.py                      Deterministic revenue modeler
    routers/
      assistant.py                  SSE streaming endpoint
      deals.py                      REST deal queries
      engines.py                    Direct engine endpoints
  frontend/
    src/
      components/AssistantPanel.jsx Main chat and agent panel
      api.js                        SSE client
      App.jsx                       Root component
      main.jsx                      Entry point
      styles/theme.css              Design tokens
    vite.config.js                  Dev server with backend proxy
```


## How to Run

Prerequisites: Python 3.11+, Node.js 18+, an OpenAI API key.

Backend:

```bash
conda create -n agentic-platform python=3.13
conda activate agentic-platform
pip install google-adk litellm fastapi uvicorn python-dotenv pandas openpyxl opentelemetry-api opentelemetry-sdk
echo "OPENAI_API_KEY=your-key" > .env
uvicorn backend.main:app --reload
```

Frontend:

```bash
cd frontend
npm install
npm run dev
```

The frontend runs on localhost:5173 and proxies API requests to localhost:8000.

No API keys are included in this repository. Create a `.env` file in the project root with your own key.


## Usage

1. Open localhost:5173 in a browser.
2. Ask a question ("What does ARIA stand for?") to test IRIS direct responses.
3. Upload a CSV file with columns: scenario_id, loan_amount, tenor_years, interest_rate, collateral_type, client_rating, product_type.
4. Type "Analyse all scenarios and recommend the best deal" to trigger the full pipeline.
5. Watch the agent panel animate as IRIS, FAO, ARIA, PRISM, and APEX activate in sequence.
6. Type "Save the best deal to NEXUS" to persist the result.
7. Type "Show me all saved deals" to retrieve from the database.


## CSV Format

```csv
scenario_id,loan_amount,tenor_years,interest_rate,collateral_type,client_rating,product_type
S1,5000000,5,0.045,secured,BBB,term_loan
S2,5000000,5,0.038,real_estate,A,term_loan
S3,5000000,5,0.052,unsecured,BB,revolving
```

Valid collateral types: secured, unsecured, real_estate.
Valid client ratings: AAA, AA, A, BBB, BB, B, CCC.
Valid product types: term_loan, revolving, bond.


## Telemetry

OpenTelemetry tracing and Python logging are written to the SQLite database on startup. Two tables:

- `traces` -- span ID, trace ID, parent span, name, duration, attributes, events.
- `logs` -- timestamp, level, logger, message, correlated trace/span IDs.

Query traces:

```bash
sqlite3 backend/cse_platform.db "SELECT name, duration_ms FROM traces ORDER BY recorded_at DESC LIMIT 10;"
```


## Model Configuration

The platform supports any OpenAI model. Change the tier in `backend/config.py`:

```python
# Budget (for short demos)
STD_MODEL  = "openai/gpt-4.1"
LITE_MODEL = "openai/gpt-4.1-mini"

# Frontier
STD_MODEL  = "openai/gpt-5.5"
LITE_MODEL = "openai/gpt-5.4-mini"
```

Or override via environment variables in `.env`:

```
STD_MODEL=openai/gpt-4.1
LITE_MODEL=openai/gpt-4.1-mini
```

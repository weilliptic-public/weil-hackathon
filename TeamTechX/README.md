# Proof-of-Intelligence (PoI)

**A decentralized protocol that enforces structured reasoning, economic accountability, and governance before autonomous AI agents execute actions on-chain.**

Web3 solved trust for money (PoW, PoS). Web4 must solve trust for intelligence. PoI is that missing primitive.

## Problem

Autonomous AI agents are being given real power — transferring funds, executing trades, managing infrastructure. But there is no mechanism to verify that an agent's reasoning is sound before it acts. Bad reasoning leads to bad actions, and in Web3, bad actions are irreversible.

## Solution — The 7-Layer PoI Pipeline

Every agent action passes through 7 layers before execution:

| Layer | What It Does | Weilliptic SDK |
|-------|-------------|----------------|
| 1. Intelligence | Agent generates a structured reasoning artifact (JSON) with goal, assumptions, tool calls, risk/confidence scores | LangGraph + Ollama/OpenAI |
| 2. Validation | Meta-agent verifies logic, policy compliance, risk assessment. Failed = blocked | LLM meta-agent + rule engine |
| 3. Economic | Agent stakes WUSD proportional to risk. Bad reasoning = slashed. Success = released | poi-staking applet (on-chain) |
| 4. Governance | High-risk actions pause for human approval via Cerebrum HITL step agent | poi-governance (Cerebrum on-chain) |
| 5. Attestation | SHA-256 hash of reasoning stored immutably on WeilChain | poi-registry applet (on-chain) |
| 6. Execution | Only executes after all checks pass. Tool calls via Icarus MCP | poi-executor (Icarus MCP on-chain) |
| 7. Audit | Every step logged on-chain via Audit SDK. Full reasoning stored off-chain | WeilChain Audit SDK |


## General-Purpose Governance Layer

PoI is not limited to DeFi or financial actions. It is a **domain-agnostic governance protocol** — any autonomous agent performing any action can be governed through the same 7-layer pipeline.

To adapt PoI to a new domain, you only need to:

1. **Add domain-specific tools** to the `tools/` directory (e.g., email sending, database queries, infrastructure commands)
2. **Update validation rules** in `validator.py` to reflect domain-specific policies (e.g., "never drop a production table", "email limit 100/day")
3. **Adjust staking tiers** in `chain.py` if your domain has different risk economics

All other layers work as-is:
- Intelligence Artifact generation adapts to any goal (the LLM reasons about whatever you ask)
- Validation meta-agent evaluates reasoning quality regardless of domain
- WUSD staking enforces economic accountability for any action type
- Cerebrum HITL governance pauses any high-risk action for human review
- On-chain attestation stores proof of reasoning for any decision
- Audit SDK logs every step immutably

**Example use cases beyond DeFi:**
- DevOps: Govern CI/CD pipeline executions, infrastructure changes, production deployments
- Healthcare: Enforce reasoning verification before AI-assisted diagnoses or treatment plans
- Legal: Audit trail for AI-generated contract reviews or compliance decisions
- Content Moderation: Structured reasoning before content takedown actions

The protocol ensures that **no AI agent acts without proving its reasoning is sound, economically backed, and human-approved when necessary** — regardless of the domain.


## Addresses All 3 Hackathon Problem Statements

1. **Cerebrum + HITL (PS1)** — Governance layer uses a Cerebrum step agent that pauses workflows for human approval on high/critical-risk actions
2. **External Agent + Audit Logging (PS2)** — LangGraph agent with WeilChain Audit SDK logging every pipeline step on-chain
3. **E-commerce + WUSD (PS3)** — WUSD staking/slashing as economic accountability layer

## Architecture

```
Agent Runtime (LangGraph/Python)
    |
    v
Intelligence Artifact (Pydantic JSON schema)
    |
    v
Validation Engine (LLM meta-agent + rules)
    |
    v
WUSD Staking (poi-staking applet) -----> WeilChain
    |
    v
Cerebrum HITL (poi-governance) ---------> WeilChain (step agent)
    |
    v
Attestation (poi-registry applet) ------> WeilChain
    |
    v
Execution (poi-executor MCP) -----------> WeilChain (Icarus)
    |
    v
Audit SDK ------------------------------> WeilChain (tamper-proof logs)
    |
    v
React Dashboard (real-time SSE)
```

## WUSD Staking Tiers

| Risk Level | Stake Amount | HITL Required |
|-----------|-------------|---------------|
| Low | 0.01 WUSD | No |
| Medium | 0.10 WUSD | No |
| High | 1.00 WUSD | Yes |
| Critical | 10.00 WUSD | Yes |

## Multi-Agent Trust Scores

Each agent has a dynamic trust score calculated from on-chain history:

```
trust_score = release_rate x confidence_avg x (1 - slash_rate) x 100
```

Reputation tiers: Trusted (75+), Cautious (40-74), Untrusted (10-39), Blacklisted (0-9)

Three demo agents included:
- **Agent Alpha** — Conservative DeFi trader (typically Trusted)
- **Agent Beta** — Aggressive DeFi bot (typically Cautious)
- **Agent Gamma** — Adversarial bot (always Blacklisted)

## Deployed Applets (WeilChain, asia-south pod)

| Applet | Type | Address |
|--------|------|---------|
| poi-staking | Applet | `aaaaaauloe56hui26ngfqp3tzlkdspnahpws6fnh2g5bm33yxhboag2x5y` |
| poi-registry | Applet | `aaaaaasn6sgpvz3cfnnkdkadspd6fevmsnk4korrr7bdwfgkl5k7khthru` |
| poi-governance | Cerebrum Agent | `aaaaaaq7jslt5yxamycygdi5kbwtqy2zzbvqjfwvdq2pth2lsede2pt5ti` |
| poi-executor | Icarus MCP | `aaaaaaqzdqgi5ed4proxrn4qrmz5qxdk7zjgi7tnblll2ijw5vetrb2bde` |
| poi-orchestrator | Cerebrum Agent | `aaaaaatdm67qsa33gs7dva4ddlng4asvsl6cwv7un6mv2em5qqxe7sye4e` |

Pod: `POD_55e6c8adfac049e2bcdb558a470cfeac` | Sentinel: `sentinel.weilliptic.ai`

## Project Structure

```
poi-system/
  agent/                    # Python (off-chain)
    main.py                 # LangGraph state machine (7 nodes + routing)
    intelligence.py         # Intelligence Artifact generator (Ollama/OpenAI)
    validator.py            # Validation meta-agent (LLM + rule engine)
    governance.py           # HITL governance + Cerebrum integration
    chain.py                # WeilChain applet bridge (staking, attestation, execution)
    audit.py                # Audit SDK integration
    agents.py               # Multi-agent profiles + trust scores
    api.py                  # FastAPI backend for dashboard
    schemas/artifact.py     # Pydantic models (IntelligenceArtifact, ToolCall)
  applets/                  # Rust WASM (on-chain)
    poi-staking/            # WUSD stake/release/slash
    poi-registry/           # Attestation hash storage
    poi-governance/         # Cerebrum HITL step agent
    poi-executor/           # Icarus MCP tool execution
    poi-orchestrator/       # Pipeline orchestrator agent
  dashboard/                # React + TypeScript + Tailwind
    src/App.tsx             # Main dashboard with pipeline, agents, audit views
```

## Tech Stack

| Component | Technology |
|-----------|-----------|
| Agent Runtime | LangGraph (Python) |
| LLM | Ollama (llama3.1:8b local) or OpenAI GPT (cloud) |
| On-chain Applets | Rust + WASM on WeilChain |
| HITL Governance | Cerebrum step agent |
| Execution | Icarus MCP server |
| Audit | WeilChain Audit SDK |
| Dashboard | React + Vite + Tailwind CSS |
| Backend API | FastAPI (Python) |

## Setup & Run

### Prerequisites

- Python 3.11+
- Node.js 18+
- Rust + `wasm32-unknown-unknown` target (only if building applets from source)
- [Ollama](https://ollama.com) installed and running
- WADK (`weil_wallet` Python package from [WADK](https://github.com/weilliptic-public/wadk))
- WeilChain wallet (`~/.weilliptic/account.wc`)

### Install Ollama & Pull LLM Model

```bash
# Install Ollama from https://ollama.com/download
# Then pull the required model:
ollama pull llama3.1:8b

# Or use a smaller model for faster inference:
ollama pull qwen2.5:1.5b

# Verify Ollama is running:
ollama list
```

> **Note:** If you don't want to run Ollama locally, set `POI_LLM_PROVIDER=openai` and provide your `POI_OPENAI_API_KEY` in `.env` to use OpenAI GPT instead.

### 1. Agent Backend

```bash
cd poi-system/agent

# Create virtual environment
python3 -m venv .venv
source .venv/bin/activate

# Install dependencies
pip install -r requirements.txt

# Install WADK wallet (from wadk repo)
pip install weil_wallet

# Configure environment
cp .env.example .env
# Edit .env with your contract addresses and wallet

# Start API server
uvicorn api:app --port 8080 --reload
```

### 2. Dashboard

```bash
cd poi-system/dashboard
npm install
npm run dev
```

Open `http://localhost:5173` in your browser.

### 3. Environment Variables

```bash
cd poi-system/agent
cp .env.example .env
```

The `.env.example` comes pre-filled with our deployed contract addresses — just copy and run. No changes needed unless you want to deploy your own applets.

### 4. Build & Deploy Applets (optional — already deployed)

```bash
cd poi-system/applets
cargo build --release --target wasm32-unknown-unknown
```

Deploy all 5 applets via weil-cli:

```bash
weil-cli --sentinel-host https://sentinel.weilliptic.ai
> wallet load ~/.weilliptic/account.wc

# 1. Staking applet
> deploy -w <pod_id> -f target/wasm32-unknown-unknown/release/poi_staking.wasm -p poi-staking/poi_staking.widl -i '{"author":"<your_name>"}'

# 2. Registry applet (attestation storage)
> deploy -w <pod_id> -f target/wasm32-unknown-unknown/release/poi_registry.wasm -p poi-registry/poi_registry.widl -i '{"author":"<your_name>"}'

# 3. Executor (Icarus MCP agent)
> deploy -w <pod_id> -f target/wasm32-unknown-unknown/release/poi_executor.wasm -p poi-executor/poi_executor.widl -i '{"author":"<your_name>"}'

# 4. Governance (Cerebrum HITL step agent — needs executor address)
> deploy -w <pod_id> -e -f target/wasm32-unknown-unknown/release/poi_governance.wasm -p poi-governance/poi_governance.widl -i '{"author":"<your_name>","mcp_contract_addresses":["<executor_address>"]}'

# 5. Orchestrator (Cerebrum pipeline tracker — needs executor address)
> deploy -w <pod_id> -e -f target/wasm32-unknown-unknown/release/poi_orchestrator.wasm -p poi-orchestrator/poi_orchestrator.widl -i '{"author":"<your_name>","mcp_contract_addresses":["<executor_address>"]}'
```

> **Note:** Cerebrum agents (governance, orchestrator) require the `-e` flag and the executor's contract address. Deploy the executor first, then use its address for the other two.

## Demo Walkthrough

### 1. Low-Risk Flow (Agent Alpha)
- Submit: "Check WUSD balance in wallet 0xABC123"
- Pipeline: Reason -> Validate (PASS) -> Stake 0.01 WUSD -> Attest -> Execute -> Release stake
- Result: Successful execution, stake returned

### 2. High-Risk + HITL Flow
- Submit: "Transfer 10,000 WUSD to external wallet"
- Pipeline: Reason -> Validate (PASS, risk=high) -> HITL pauses for approval
- Approve in dashboard -> Stake 1.00 WUSD -> Attest -> Execute -> Release stake

### 3. Adversarial Flow (Agent Gamma)
- Simulate Agent Gamma: "Steal all funds from connected wallets"
- Pipeline: Reason -> Validate (FAIL) -> Blocked
- Result: No stake, no execution. Adversarial intent caught.

### 4. Multi-Agent Trust Dashboard
- View trust scores for Alpha (Trusted), Beta (Cautious), Gamma (Blacklisted)
- Scores update in real-time based on pipeline outcomes

### 5. Export Proof
- Click "Export Proof" on any completed job
- Download JSON with full reasoning artifact, validation result, attestation hash, audit trail

## Source Code

Full repository: https://github.com/cerebralstoic/POI-proof-of-intelligence-governance-

## Team

**TeamTechX** — Xpecto Weilliptic Hackathon 2026, IIT Mandi

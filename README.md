ChainVest
Blockchain-Verified AI Financial Decision Engine

ChainVest is an agentic AI system for financial decision-making that evaluates startups for venture capital investment, loans, and risk assessment while ensuring full transparency and auditability.

Unlike traditional AI systems that operate as black boxes, ChainVest provides:

Structured financial evaluation

Explainable AI reasoning

Blockchain-verified audit trails

Tamper-proof execution logs

Every step of the decision workflow is recorded on-chain, creating a verifiable and trustworthy AI decision engine.

Problem Statement

AI systems are increasingly used in financial decision-making such as:

Startup investment evaluation

Loan approvals

Risk scoring

However, most AI systems lack:

Visibility into intermediate reasoning

Verifiable proof of calculations

Tamper-proof audit trails

Transparency for compliance and trust

ChainVest solves this by building a multi-step agentic AI system where every step is structured, explainable, and recorded on-chain.

Key Features
Financial Analysis Engine

Evaluates startup performance using:

Monthly revenue growth

Burn rate trends

Runway estimation

Revenue volatility

Unit Economics Engine

Analyzes:

LTV/CAC ratio

Payback period

Contribution margin

Sustainability score

Risk Scoring System

Generates explainable structured scores:

Growth Score

Runway Score

Volatility Score

Financial Score

Unit Score

Overall Score

Explainable AI Output

Provides clear reasoning:

Risk summary

Strengths

Weaknesses

Final decision explanation

Blockchain Audit Trail

Each workflow step logs:

Timestamp

Execution step

State hash

Output hash

Blockchain transaction hash

Ensuring:

✔ Tamper-proof verification
✔ Transparent AI decisions
✔ Regulatory compliance readiness

System Architecture

Workflow:

Financial Tool
→ Unit Economics Tool
→ Aggregation Engine
→ LLM Reasoning
→ Final Decision

Each step is:

Executed by a structured tool

Logged on-chain

Recorded with transaction hash

Tech Stack
Backend

Python

FastAPI

LangGraph

Frontend

Next.js

React

TailwindCSS

Blockchain + Audit

WeilChain

Weil MCP

Weil Applets

WADK

AI Reasoning

OpenAI API (mock used during development)

Repository Structure
Team-Beamer
│
├── agent
│   ├── workflow.py
│   ├── aggregator.py
│   ├── llm_reasoning.py
│   └── state.py
│
├── audit
│   └── auditor.py
│
├── blockchain
│   └── logger.py
│
├── schemas
│
├── tools
│   ├── financial_trends.py
│   └── unit_economics.py
│
├── chainvest-ui   (Next.js frontend)
│
├── weil_applet_rust
├── weil_mcp
│
├── api.py
├── run_test.py
├── requirements.txt
├── workflow.png
└── README.md
How to Run the Project
Step 1 — Clone Repository
git clone https://github.com/YOUR_USERNAME/weil-hackathon.git
cd weil-hackathon/Team-Beamer
Step 2 — Setup Python Environment

Mac/Linux:

python3 -m venv venv
source venv/bin/activate

Windows:

python -m venv venv
venv\Scripts\activate
Step 3 — Install Dependencies
pip install -r requirements.txt
Step 4 — Run Backend
uvicorn api:app --reload

Runs on:

http://127.0.0.1:8000
Step 5 — Run Frontend

Open new terminal:

cd chainvest-ui
npm install
npm run dev

Runs on:

http://localhost:3000
Using the App

Select analysis mode

Enter financial inputs

Run analysis

You will see:

Risk scores

AI explanation

Blockchain audit trail

Execution logs






Blockchain audit trail

Execution logs

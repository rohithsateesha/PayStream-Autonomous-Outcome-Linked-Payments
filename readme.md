# PayStream

**Pay only for the service you actually received.** PayStream is an AI agent that watches a service while it runs and decides, every few seconds, whether to charge, reduce or pause the payment.

Built at a Pine Labs × AWS hackathon in March 2026.

![PayStream dashboard during an incident: the charge rate has dropped below 20 kW and payments are paused](docs/dashboard.png)

## The problem

You plug your car into a charger that promises 22 kW. Halfway through it drops to 14 kW, but you still pay the full price. Getting that money back means raising a complaint, collecting proof and waiting.

With PayStream, the merchant writes the promise in plain English:

> pause payment if charge rate drops below 20kW

The agent then checks the live readings against that promise and only releases payment while it is being kept.

## What happens in a session

1. The merchant types a rule, or lets the agent watch the first three readings and suggest one.
2. A reading comes in every 5 seconds.
3. The agent compares it with the rule and picks one action: **charge**, **reduce** or **pause**. It gives a one-sentence reason each time.
4. After three pauses in a row, it declares an incident and rates how serious it is.
5. When the session ends, it writes a settlement report and creates one Pine Labs order for the amount that was earned.
6. If money was withheld, it can also draft a breach notice listing every failed interval.

In the demo session, 6 of 24 intervals fall below 20 kW, so the customer pays ₹90 instead of ₹120.

The same flow works for five scenarios: EV charging, cloud API latency, delivery times, solar output and freelance milestones.

## Architecture

```mermaid
flowchart LR
    UI[React dashboard] -->|rule in plain English| API[FastAPI backend]
    SIM[Telemetry simulator] -->|reading every 5s| AGENT[Payment agent]
    API --> AGENT
    AGENT <-->|charge, reduce or pause| LLM[Claude Haiku on AWS Bedrock]
    AGENT --> INC[Incident manager]
    AGENT --> SET[Settlement engine]
    SET -->|one order per session| PL[Pine Labs API]
    API <--> DB[(DynamoDB: rules)]
    API -->|WebSocket events| UI
```

## Design decisions

- **One payment order per session.** A card can't be charged every 5 seconds, so each interval is tracked internally and Pine Labs is called once, at settlement.
- **It keeps working without the LLM.** Every Bedrock call has a rule-based fallback, so a failed model call never stops a session.
- **The money is added up in code.** The model picks the action and explains it. The totals and the withheld amount are calculated in Python.

## Run it locally

You need Python 3.11 or 3.12 and Node 20+. No AWS or Pine Labs account is needed for the demo.

```bash
git clone https://github.com/rohithsateesha/PayStream-Autonomous-Outcome-Linked-Payments.git
cd PayStream-Autonomous-Outcome-Linked-Payments/paystream
cp .env.example .env

# Backend
python -m venv venv
source venv/bin/activate          # Windows: venv\Scripts\activate
pip install -r requirements.txt
cd backend
uvicorn main:app --port 8000

# Frontend, in a second terminal from the paystream folder
cd frontend
npm install
npm run dev                       # opens on http://localhost:5173
```

Click **Compile Rule**, then **Start EV Charging Session**. The charger slows down at around 25 seconds and recovers at around 55 seconds.

To use the real model, add AWS keys with Bedrock access to `.env` and run `python infra/setup_aws.py` once to create the DynamoDB table.

## Limits

This is a hackathon prototype. The readings are simulated, sessions are kept in memory, and there is no login.

## Stack

Python, FastAPI, WebSockets, AWS Bedrock (Claude Haiku), DynamoDB, Pine Labs API, React, Tailwind, Recharts

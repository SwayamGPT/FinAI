# FinAI

A personal finance app with a rules-based engine. You enter your salary, expenses, assets, debts and goals, and it works out your financial health, a debt payoff date and whether your goals are realistic. An AI advisor answers questions using those results.

> For education and information only. This is not financial advice.

## Features

- Email or Google sign-in
- Expenses, assets, liabilities and goals
- Health score, net worth, monthly surplus and emergency fund
- Debt payoff date and a 12-month net worth projection
- An AI advisor, limited to 20 questions per user per day
- Installable as an app (PWA)

All the numbers come from the engine, which is plain code with no AI in it. The same input on the same date always gives the same result, and money is calculated with `Decimal`. The AI only writes the advisor's replies.

## Built with

FastAPI and MongoDB on the back end; React, Vite and Tailwind CSS on the front end; an LLM through OpenRouter for the advisor.

## Run it

Needs Python 3.11 or newer, Node.js 20.19 or newer, and MongoDB.

**Backend**, on http://localhost:8000:

```bash
cd backend
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
uvicorn main:app --reload
```

Create `backend/.env` first:

| Variable | Default | Purpose |
|---|---|---|
| `SECRET_KEY` | none, required | Signs the login tokens |
| `MONGO_URI`, `DB_NAME` | none, required | Database server and name |
| `ENCRYPTION_KEY` | none | Encrypts saved advisor chats. **Without it they are stored as plain text** |
| `OPENROUTER_API_KEY` | none | Needed for the AI advisor |
| `GOOGLE_CLIENT_ID` | none | Needed for Google sign-in |
| `CORS_ORIGINS` | local and deployed site | Allowed front ends, separated by commas |
| `ACCESS_TOKEN_MINUTES` | `60` | How long a login lasts |

Create an `ENCRYPTION_KEY` with:

```bash
python -c "from cryptography.fernet import Fernet; print(Fernet.generate_key().decode())"
```

**Front end**, on http://localhost:5173, in a second terminal:

```bash
cd frontend
npm install
npm run dev
```

Create `frontend/.env` first:

| Variable | Purpose |
|---|---|
| `VITE_API_URL` | Set to `http://localhost:8000`. Without it the site uses the deployed backend |
| `VITE_GOOGLE_CLIENT_ID` | Needed for Google sign-in |

**Tests:**

```bash
cd backend
pip install -r requirements-dev.txt
python -m pytest
```

## How the engine works

The code is in `backend/services/financial_engine.py`.

| Result | How it is calculated |
|---|---|
| Net worth | Savings + assets − debts |
| Monthly burn | Rent + this month's expenses + loan payments |
| Surplus | Salary − monthly burn |
| Emergency months | (Savings + assets with a liquidity score of 4 or 5) ÷ monthly burn |
| Recommended investment | The lower of 30% of the surplus and 20% of salary |
| Debt payoff | Half of any surplus goes to extra payments. If interest is at least the payment, or payoff takes over 30 years, it reports a debt trap |
| Projection | Net worth over 12 months, adding the surplus and 0.5% monthly growth |

**Goals** are compared with the surplus, one at a time:

| Status | Monthly saving needed |
|---|---|
| On Track | Within the surplus |
| At Risk | More than the surplus |
| Unrealistic | More than twice the surplus |

**Health score**, out of 100, starts at 50:

- +15 for a positive surplus
- +15 for more than 3 months of emergency funds
- −20 for a debt trap, or a payoff longer than 60 months

## API

Everything is under `/v1`, except `/health`. FastAPI's interactive docs are at `/docs`.

| Path | What it does |
|---|---|
| `/v1/auth/register`, `/login`, `/google-login`, `/logout` | Accounts |
| `GET /v1/finance/data` | Everything for the dashboard, including the engine's results |
| `POST /v1/finance/onboard` | Saves the profile |
| `POST /v1/finance/{expenses, assets, liabilities, goals}` | Adds an entry |
| `DELETE /v1/finance/{expenses, assets, liabilities, goals}/{id}` | Deletes an entry |
| `POST /v1/ai/advisor`, `GET /v1/ai/advisor/history` | The AI advisor |

## Deploy

`backend/Dockerfile` runs the API on the port in `PORT`, or 8080 if that is not set.

## License

Copyright (c) Swayam Gupta. Source-available and free to use for any purpose. You may change your own copy and send pull requests, but you may not copy the code into another project or use it to build a clone. See [LICENSE](LICENSE) for the full terms.

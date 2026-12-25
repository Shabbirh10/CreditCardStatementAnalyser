# SmartSpend AI

A personal finance app that turns a bank statement PDF into something you can actually use. Upload a statement, see where the money went, and ask questions about your spending in a chat.

![SmartSpend dashboard](assets/screenshot_dashboard.jpg)
![Chat terminal](assets/screenshot_terminal.jpg)

## What it does

- Reads bank statement PDFs and extracts transactions. It tries regex extraction first and falls back to Gemini for statements with awkward layouts.
- Categorises transactions with a small scikit-learn Random Forest classifier (food, shopping, transport and so on) and flags possible duplicate charges.
- Lets you ask questions like "How much did I spend on Swiggy this month?" Answers are pulled from your statement data and streamed back.
- Shows monthly spending trends, category breakdowns, recurring subscriptions, a portfolio tracker with live prices and a financial news feed.

## Stack

Next.js, Tailwind CSS, Recharts and Framer Motion on the frontend. Flask and SQLAlchemy on the backend, with SQLite by default. The classifier is trained with scikit-learn, and the chat uses Google Gemini.

## Run locally

You need Python 3.11+, Node 18+ and a Gemini API key.

```bash
git clone https://github.com/Shabbirh10/SmartSpend-AI.git
cd SmartSpend-AI

cp backend/.env.example backend/.env    # put your GEMINI_API_KEY in here
./start_app.sh
```

The script creates a virtualenv, installs dependencies, trains the classifier on first run, initialises the database and starts the backend on http://localhost:8000 and the frontend on http://localhost:3000.

There's a sample statement at `demo_statement.pdf`, or use the "Sample PDF" button on the page.

## Docker

```bash
docker compose up --build
```

Frontend: http://localhost:3000. Backend health check: http://localhost:8000/health.

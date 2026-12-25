# SmartSpend AI

Upload a bank statement PDF and get a spending dashboard plus a chat assistant you can ask about your transactions. Uses a scikit-learn classifier for categories and Gemini for fallback PDF parsing and chat.

![SmartSpend dashboard](assets/screenshot_dashboard.jpg)
![SmartSpend chat](assets/screenshot_terminal.jpg)

## Run it

You need Python 3.11+, Node 18+ and a Gemini API key.

```bash
cp backend/.env.example backend/.env    # add GEMINI_API_KEY
./start_app.sh
```

Open http://localhost:3000. The backend runs on http://localhost:8000. Use the "Sample PDF" button, or upload `demo_statement.pdf` from the repo.

Or with Docker: `docker compose up --build`.

# LyRa

A prototype agent that pays bills for you in a real browser. Tell it "pay my electricity bill" and it opens the site, logs in, fetches the amount, asks you to confirm, pays, and verifies the payment went through, driving Chromium with Playwright the whole way.

> Runs against the three mock provider sites in `backend/dummy_sites/` (electricity, a subscription, a gold-savings plan). No real accounts or payments are involved.

## How it works

1. **Route.** The request is routed to a provider workflow (`agent/intent.py`, `workflows/`).
2. **Act.** Playwright opens the provider's site, logs in and fetches the bill (`agenticai/browser_actions/`). Each action has its own test.
3. **Human in the loop.** If a bill is due, the agent fills in the payment, then pauses in a `waiting_for_confirmation` state. Nothing is paid until you confirm it in the browser.
4. **Track.** Every run gets a session token. `GET /status/{token}` returns its state and step-by-step logs.

## Run it

```bash
cd backend
pip install fastapi uvicorn playwright
playwright install chromium
uvicorn main:app --reload
```

Then open `frontend/index.html` and send a command such as "pay my electricity bill".

## Status

This is an early prototype. The live agent runs the electricity flow end to end. The subscription and gold workflows are scaffolded. Intent detection is keyword-based, and everything targets the bundled mock sites.

# Negotium

An AI-assisted negotiation-training prototype. Learners practice simulated conversations, receive contextual coaching, and review performance afterwards. Scenarios cover salary, promotion, client rates, vendor contracts and conflict resolution.

## Architecture

- **Frontend:** Next.js, React, Tailwind CSS, Framer Motion and NextAuth with Google OAuth.
- **Backend:** FastAPI, Groq-powered agent simulations and MongoDB.
- **Agents:** scenario designer, opponent, shadow coach and post-session analyst.

## Local development

Frontend:

```sh
npm ci
npm run dev
```

Backend (from `backend/`):

```sh
python -m venv .venv
# Activate the virtual environment.
pip install -r requirements.txt
uvicorn app.main:app --reload --host 127.0.0.1 --port 8000
```

Copy `.env.local.example` to `.env.local` and configure OAuth, NextAuth and MongoDB. Set the backend's Groq, Opik and MongoDB configuration through its environment. Do not commit credentials or expose private backend secrets to the browser.

## Deployment considerations

Use synthetic negotiation scenarios locally. Frontend sign-in alone does not secure the FastAPI session endpoints; backend authentication, per-session ownership checks, and privacy review are needed before real negotiation data or a public deployment. No production readiness or live service is asserted here.

Copyright 2026. All rights reserved. External contributions are not currently accepted.

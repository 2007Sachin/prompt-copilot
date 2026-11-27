# PromptCopilot

A workbench for building, scoring and comparing LLM prompts, so prompt quality becomes something you can see and iterate on instead of guess.

**Live app:** [prompt-copilot-six.vercel.app](https://prompt-copilot-six.vercel.app) (sign-in required)

## Problem

Most people write prompts by trial and error: no structure, no way to tell whether a change helped, and no record of what worked. Teams end up with prompts that drift between people and models.

## Approach

Treat a prompt like a product spec: assemble it from proven parts, score it before running it, generate alternatives, and keep a history.

```mermaid
flowchart LR
    A[Use case + technique<br/>+ length + output format] --> B[Prompt builder]
    B --> C[Heuristic score<br/>clarity, structure, schema]
    B --> D[APE: generate and<br/>score variants]
    B --> E[Run on chosen model<br/>OpenAI, Anthropic, Groq, Gemini]
    E --> F[Side-by-side comparison]
    B --> G[(History in Supabase)]
```

## What it does

- **Builder:** combines 5 use cases, 20 prompting techniques (zero-shot, few-shot, chain of thought, step-back, self-consistency and more), 3 length modes and 5 output formats.
- **Scoring:** a heuristic score rewards an output schema, clear constraints and section structure, and penalises vague wording.
- **Auto prompt engineering (APE):** generates prompt variants and ranks them.
- **Multi-model runs:** bring your own OpenAI, Anthropic, Groq or Gemini key and compare outputs, tokens and estimated cost.
- **History and usage:** prompts and usage stats are saved per user in Supabase; sign-in is handled by Clerk.

System tasks (generation, scoring, variants) run on a fixed model, `llama-3.3-70b-versatile` on Groq, so results stay comparable whichever model the user picks for the final run.

## Tech stack

React, TypeScript, Vite, Tailwind CSS, Framer Motion, Recharts · Clerk (auth) · Supabase (storage) · OpenAI, Anthropic, Groq and Google Generative AI SDKs · Vercel

## Run locally

```bash
npm install
cp .env.example .env     # values below
npm run dev              # http://localhost:5173
```

| Variable | Purpose |
| --- | --- |
| `VITE_SUPABASE_URL` | Supabase project URL |
| `VITE_SUPABASE_ANON_KEY` | Supabase anon (public) key |
| `VITE_CLERK_PUBLISHABLE_KEY` | Clerk publishable key |

Database: run `supabase-setup.sql`, then `schema.sql`, in the Supabase SQL editor. Model API keys are entered by each user in Settings, not in `.env`.

Checks: `npm run typecheck`, `npm run lint`, `npm test` (prompt-engine smoke test), `npm run build`. Deployment notes are in `DEPLOYMENT_GUIDE.md`.

## Product notes

- Scoring is deliberately heuristic and instant, so feedback arrives while typing rather than after a paid model call.
- Separating the system model from the user's model keeps scores consistent across providers.
- User API keys are stored in the browser and only obfuscated there. Moving model calls behind a server would be the next step before wider use.

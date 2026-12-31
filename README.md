# CampusCode Frontend

Web client for **CampusCode**, which turns a public GitHub repository into an evidence-backed engineering scorecard. You submit a repository URL, follow ingestion and evaluation live, then explore the scores, citations, knowledge graph and repository chat.

> This repository contains the frontend only. Reviews need a separate CampusCode backend on `http://localhost:8080`.

## Features

- **Repository review:** submit a public GitHub URL and track its status
- **Live evaluation:** progress streamed as server-sent events
- **Scorecard:** overall and per-dimension scores (architecture, maintainability, testing, reliability, security, performance), charts and citations
- **Knowledge graph:** a backend-rendered Cognee view, plus an interactive graph inside the report
- **Repository chat:** streamed answers about the indexed code
- **Export:** download the report as JSON, or print it
- **Sample report and demo tour:** usable without a backend

## Architecture

```mermaid
flowchart LR
    user([User])

    subgraph browser["Browser: React single-page app"]
        direction TB
        router["App.tsx<br/>routes and protected pages"]

        subgraph pages["Pages"]
            landing["Landing"]
            dash["Dashboard<br/>Scorecard.tsx"]
            review["RepositoryReview.tsx<br/>ingestion, graph, report"]
        end

        subgraph parts["Feature components"]
            modals["Auth and demo modals"]
            graphx["ReportGraphExplorer"]
            chat["RepositoryChatPanel"]
        end

        auth["AuthContext<br/>demo auth"]
        api["lib/api.ts<br/>REST and SSE client"]
        store[("localStorage<br/>accounts, ingestion IDs")]
    end

    subgraph server["Backend (separate, localhost:8080)"]
        rest["/api/repositories/*"]
        cognee[("Cognee<br/>code knowledge graph")]
    end

    github[(GitHub)]

    user --> router
    router --> landing & dash & review
    router --> modals
    modals --> auth
    auth --> store
    dash --> store
    dash --> api
    review --> graphx & chat
    review --> api
    chat --> api
    api -- "HTTP / SSE via Vite proxy" --> rest
    rest --> cognee
    rest -- "reads repository" --> github
```

The backend internals are inferred from the API contract and UI text; its code is not in this repository.

## Review flow

```mermaid
sequenceDiagram
    actor U as User
    participant F as Frontend
    participant B as Backend

    U->>F: Submit GitHub URL
    F->>B: POST /api/repositories/ingestions
    B-->>F: ingestion ID
    loop every 2.5 s until COMPLETED or FAILED
        F->>B: GET /ingestions/{id}
        B-->>F: QUEUED, INGESTING, COGNIFYING...
    end
    F->>B: POST /ingestions/{id}/evaluations/stream
    B-->>F: SSE progress, then completed or failed
    F->>B: GET /ingestions/{id}/report/graph-context
    B-->>F: graph nodes and edges
    U->>F: Ask a question
    F->>B: POST /ingestions/{id}/chat/stream
    B-->>F: SSE delta, then final or error
```

Paths after the first request are shortened; all start with `/api/repositories`.

## Tech stack

React 19, TypeScript, Vite 8, React Router 7, Tailwind CSS 4, Three.js (hero animation), Lucide and Font Awesome icons.

## Getting started

**Requirements:** Node.js 20.19+, 22.13+ or 24+, and npm.

```bash
git clone https://github.com/Ojashwa-droid/campuscode-frontend.git
cd campuscode-frontend
npm ci
npm run dev
```

Open the URL Vite prints (usually `http://localhost:5173`). The dev server proxies `/api` to `http://localhost:8080`; change the target in `vite.config.ts` if your backend runs elsewhere.

**Demo login:** `demo@campuscode.ai` / `password123`

| Command | Purpose |
| --- | --- |
| `npm run dev` | Start the dev server |
| `npm run build` | Type-check and build into `dist/` |
| `npm run preview` | Preview the production build |
| `npm run lint` | Run ESLint |

## Routes

| Path | Page | Needs sign-in |
| --- | --- | --- |
| `/` | Landing | No |
| `/dashboard` | Workspace: submit, history, sample report, profile | Yes |
| `/dashboard/ingestions/:ingestionId` | Ingestion and evaluation progress | Yes |
| `/dashboard/ingestions/:ingestionId/graph` | Knowledge graph | Yes |
| `/dashboard/ingestions/:ingestionId/report` | Scorecard and chat | Yes |

## Backend API

All paths are prefixed with `/api/repositories`.

| Method | Path | Returns |
| --- | --- | --- |
| POST | `/ingestions` | New ingestion |
| GET | `/ingestions/{id}` | Ingestion status |
| POST | `/ingestions/{id}/evaluations/stream` | SSE: `progress`, `completed`, `failed` |
| GET | `/ingestions/{id}/report` | Evaluation report |
| GET | `/ingestions/{id}/report/graph-context` | Report graph |
| POST | `/ingestions/{id}/chat/stream` | SSE: `delta`, `final`, `error` |
| GET | `/graph/visualization?repositoryUrl=` | HTML graph, shown in a sandboxed iframe |

Request and response types are in [`src/lib/api.ts`](src/lib/api.ts).

## Project structure

```text
src/
├── App.tsx            # Routes and providers
├── pages/             # Landing, dashboard, review pages
├── components/        # auth, dashboard, demo, landing, ui, graph, chat
├── context/           # Auth and toast state
├── lib/               # API client, types, sample report
├── styles/            # Design tokens and base styles
└── types/             # Auth types
```

## Current limitations

- **Authentication is a demo.** Accounts live in `localStorage`, GitHub sign-in is simulated (no OAuth), and API requests carry no credentials. Do not use real passwords or treat protected routes as secure.
- **Sessions are not saved.** Refreshing the page signs you out.
- **History is per browser.** Only ingestion IDs are stored locally, up to 30 per email.
- **Production needs its own proxy.** The `/api` proxy exists only in the dev server.

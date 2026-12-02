# DevFlow AI

![CI](https://github.com/kristopher1027/devflow-ai/actions/workflows/ci.yml/badge.svg)

**Connect a GitHub repository and ask questions about its code.** DevFlow imports repositories through a GitHub App, stores a snapshot of their files, retrieves relevant source and documentation, and uses an AI model to answer with references to the files and lines used.

> **Status: Active development.** The Go API has been deployed to Render and its health endpoint has returned an OK response. The project is still being developed; do not assume that every integration is configured or that the complete application is a production-ready public service.

## What it does

1. **Create a workspace and project**, then connect GitHub by installing a GitHub App with read-only repository-content access.
2. **Import** repositories accessible to that installation.
3. **Sync** a repository: DevFlow records a snapshot of the default branch at its latest commit, downloads source and documentation files, and splits them into searchable chunks.
4. **Ask** a question in plain English. DevFlow retrieves relevant chunks, builds bounded context, and asks the configured AI provider to answer using the repository context. Answers include source references pinned to the synced commit.
5. **Explain** a repository with an overview of its purpose, technology stack, structure, and setup.

## Architecture

```mermaid
flowchart LR
    Browser["React + TypeScript app"] -->|"/api (same origin)"| API["Go API"]
    API --> DB[("PostgreSQL")]
    API -->|"GitHub App JWT"| GitHub["GitHub API"]
    API -->|"question + retrieved code"| AI["Gemini or Claude"]
```

The API is layered: HTTP handlers call services, services hold application rules, and repositories communicate with PostgreSQL. Interfaces keep the layers independently testable.

```text
apps/
  api/                     Go API
    cmd/server/            wiring and start-up
    internal/
      auth/ config/ database/ domain/
      http/                handlers, middleware, routing
      service/             business rules, workers, retrieval, AI orchestration
      repository/          PostgreSQL access
      integration/         GitHub, Anthropic, Gemini, AI provider
  web/                     React + TypeScript + Vite front end
docs/                      plans and change history
docker-compose.yml         local PostgreSQL
docker-compose.staging.yml containerized staging stack
```

### How a question gets answered

Import discovers repositories, then Sync creates a snapshot and a background worker ingests files and chunks. At question time, retrieval ranks relevant chunks, the context builder enforces a size budget, and the prompt packager labels repository content as untrusted input. The model's answer is returned with source files and line ranges.

## Engineering highlights

- **Background jobs:** imports and syncs use worker queues, retries, and job status tracking.
- **Security:** session cookies are HttpOnly; only a hash of the session token is stored; workspace roles are checked in the service layer; secrets are read from environment configuration.
- **Prompt-injection awareness:** repository files are treated as untrusted input and are not allowed to override system instructions.
- **Provider-agnostic AI:** a provider interface supports Gemini and Claude implementations.
- **Automated tests:** the repository includes API tests, PostgreSQL-backed integration tests, web-client tests, and a GitHub Actions CI workflow.

## Deployment status

The Go API has been deployed to Render and its `/health` endpoint has returned:

```json
{
  "service": "devflow-api",
  "status": "ok"
}
```

This confirms API process health at the time of the check; it does not by itself verify GitHub App installation, repository import/sync, AI-provider configuration, frontend availability, or end-to-end production readiness.

A reproducible containerized staging stack is documented in [STAGING.md](STAGING.md). It includes the web app, API, PostgreSQL, and migrations. The staging guide requires deployment secrets to be configured outside version control and HTTPS ingress before remote users sign in.

## Run locally

Requirements:

- Docker and Docker Compose
- Go version specified in `apps/api/go.mod`
- Node.js 22
- The `migrate` CLI

### 1. Start PostgreSQL

```bash
docker compose up -d
```

### 2. Apply database migrations

```bash
migrate -path apps/api/internal/database/migrations \
  -database 'postgres://devflow:devflowpassword@localhost:5432/devflow?sslmode=disable' up
```

### 3. Configure and start the API

Configure the following environment variables as needed:

| Variable | Purpose |
| --- | --- |
| `DATABASE_URL` | PostgreSQL connection string |
| `GITHUB_APP_ID` | GitHub App ID |
| `GITHUB_APP_PRIVATE_KEY` | GitHub App private key |
| `GEMINI_API_KEY` or `ANTHROPIC_API_KEY` | Enables AI answers (optional) |
| `AI_PROVIDER` | `gemini` or `anthropic` (optional) |
| `GEMINI_MODEL` / `ANTHROPIC_MODEL` | Optional model overrides |
| `PORT`, `DEVFLOW_COOKIE_SECURE` | Listen port and cookie Secure flag |

```bash
cd apps/api
export DATABASE_URL='postgres://devflow:devflowpassword@localhost:5432/devflow?sslmode=disable'
go run ./cmd/server
```

Without an AI key, the API can start but AI actions remain unavailable. GitHub repository imports also require valid GitHub App configuration.

### 4. Start the web app

In another terminal:

```bash
cd apps/web
npm install
npm run dev
```

Open [http://localhost:5173](http://localhost:5173). Create an account and workspace, connect a GitHub App installation, create a project, and import repositories.

## API overview

Authenticated routes require the session cookie unless stated otherwise.

| Method and path | Purpose |
| --- | --- |
| `POST /auth/register`, `/auth/login`, `/auth/logout` | Account and session management |
| `GET`, `POST /workspaces` | List and create workspaces |
| `GET`, `POST /workspaces/{id}/projects` | Manage workspace projects |
| `GET`, `POST`, `PATCH /workspaces/{id}/github` | Manage workspace GitHub connection |
| `POST /projects/{id}/repositories/import` | Queue repository import |
| `GET /projects/{id}/repositories` | List project repositories |
| `POST /repositories/{id}/sync` | Queue repository sync |
| `GET /github/repository-import-jobs/{id}`, `/repositories/sync-jobs/{id}` | Check job status |
| `POST /repositories/{id}/ask` | Ask a question with source references |
| `POST /repositories/{id}/explain` | Generate a repository explanation |

## Tests

Run the backend tests with a migrated PostgreSQL database configured:

```bash
cd apps/api
DATABASE_URL='postgres://devflow:devflowpassword@localhost:5432/devflow?sslmode=disable' go test ./...
```

Run the web tests:

```bash
cd apps/web
npm test
```

The CI workflow is available under [GitHub Actions](https://github.com/kristopher1027/devflow-ai/actions).

## Roadmap

- Complete and verify the hosted end-to-end flow, including GitHub installation, repository import/sync, AI answers, and frontend access.
- Add semantic search with embeddings (pgvector) alongside keyword retrieval.
- Improve GitHub connection management and automatic re-sync through webhooks.
- Expand repository analysis with pull-request and issue context.
- Strengthen job recovery, durable queue processing, and operational observability.

See [PROJECT_PROGRESS.md](PROJECT_PROGRESS.md) for the detailed development record and [STAGING.md](STAGING.md) for the containerized staging procedure.

## License

MIT. See [LICENSE](LICENSE).

## Author

**Christopher Okoh**

- [GitHub](https://github.com/kristopher1027)
- [LinkedIn](https://www.linkedin.com/in/christopher-okoh-391933430/)
- [Portfolio](https://christopher-okoh.vercel.app/)
- [Email](mailto:xtopher1027@gmail.com)

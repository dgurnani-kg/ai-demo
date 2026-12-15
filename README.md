# AI-Ready Repo — library-service

A deliberately small Spring Boot + React application, set up the way we think a repo should
be set up before anyone points an AI client at it. Built as the demo for the internal
session on agents, skills, workflows and guardrails.

**The app is not the point.** It is three entities and one screen. The point is everything
in `.claude/`, `CLAUDE.md`, and the two gates.

## Prerequisites

| Tool | Version | Check |
|---|---|---|
| Java | 21 | `java -version` |
| Node | 20+ | `node -v` |
| Git | any recent | `git --version` |

No local Gradle install is needed — the wrapper (`./gradlew`) is committed and downloads
the right Gradle version on first run.

## Setup

```bash
git clone <this-repo-url>
cd library-service        # or wherever you cloned it
```

1. **Start the backend** (first run also triggers Flyway migrations against an in-memory
   H2 database, so there's nothing to provision):

   ```bash
   ./gradlew bootRun
   ```

   Runs on `:8080`. The H2 console is at `http://localhost:8080/h2-console`
   (JDBC URL `jdbc:h2:mem:library`, user `sa`, empty password).

2. **Start the frontend**, in a second terminal:

   ```bash
   cd frontend
   npm ci
   npm run dev
   ```

   Runs on `:5173` and proxies `/api` to the backend on `:8080`. Open
   `http://localhost:5173`.

3. **Run the gate** to confirm everything is wired correctly:

   ```bash
   ./check.sh
   ```

   This runs the full backend check (Spotless + all tests, including the architecture and
   contract tests) and the frontend check (regenerate types from the contract, then
   `tsc --noEmit`). It should print `GATE GREEN`.

### First-run notes

- The first `./gradlew bootRun` or `./gradlew check` downloads Gradle itself and all
  dependencies — expect it to be noticeably slower than every run after.
- `npm run dev` and `npm run check` both regenerate `frontend/src/api/schema.d.ts` from
  `api/openapi.yaml` before anything else runs. If the frontend ever looks like it's
  using stale types, that's the first thing to re-run (`cd frontend && npm run gen:api`).
- If port `8080` or `5173` is already in use, stop whatever is holding it or change
  `server.port` in `src/main/resources/application.yaml` / the `server.port` block in
  `frontend/vite.config.ts`.

### Individual commands

```bash
./gradlew check             # spotless + all backend tests — the backend half of the gate
./gradlew bootRun            # :8080, H2 console at /h2-console
cd frontend && npm run dev   # :5173, proxies /api to :8080
cd frontend && npm run check # regenerates types from the contract, then tsc --noEmit
./check.sh                   # both halves of the gate, in one shot
```

## What is where

| Path | What it is |
|---|---|
| `CLAUDE.md` | Standing orders. Loaded every turn, so kept short on purpose. |
| `api/openapi.yaml` | The contract. Read-only everywhere except one skill. |
| `.claude/agents/` | Four scoped workers, each with explicit writable paths. |
| `.claude/skills/` | Three procedures, loaded on demand. |
| `.claude/hooks/` | What actually blocks things. Not editable from a session. |
| `.claude/workflows/` | The fan-out script for a multi-layer feature. |
| `src/test/.../architecture/` | ArchUnit rules — layering, cycles, injection style. |
| `src/test/.../contract/` | Every response validated against the contract. |
| `presentation/` | The animated flow explainer for the talk. |
| `DEMO.md` | Step-by-step instructions for running this repo as a live demo. |

## The four primitives, in one line each

- **CLAUDE.md** — knowledge that is always loaded, and therefore always paid for.
- **Skill** — a procedure loaded only when relevant. Costs nothing until it is needed.
- **Agent** — a scoped worker with its own context window and restricted tools.
- **Workflow** — deterministic orchestration, with an explicit cost in tokens.
- **Hook** — the only one of these that enforces anything.

> Skills are knowledge. Agents are labour. Workflows are management. Hooks are the law.

## The guardrails, concretely

Four things fail the build, regardless of what any model decided:

1. **`ArchitectureTest.layersAreRespected`** — a controller that calls a repository.
2. **`ApiContractTest`** — a response with a field the contract never promised. Every
   schema sets `additionalProperties: false`, which is what makes this bite.
3. **`npm run check`** — UI code reading a field the contract never promised. The
   TypeScript types are generated from `api/openapi.yaml`, never hand-written.
4. **`guard-protected-paths.sh`** — edits to the contract, to an applied Flyway migration,
   or to the hooks themselves.

The first three are ordinary tests your team already knows how to write. That is the
argument: you do not need new tooling to make this safe, you need the checks you already
believe in, wired so that nothing can route around them.

## The one rule worth taking away

If a convention matters, it belongs in a test or a hook. A convention that only lives in
prose is a convention that will be broken by the third agent that reads it quickly.

## Next

Once `./check.sh` is green, see **[DEMO.md](DEMO.md)** for step-by-step instructions on
using this repo to see agents, skills, and hooks actually work.

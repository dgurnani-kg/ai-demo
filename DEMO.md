# Demo: how to use this repo to see agents actually work

This repo is the stage, not the act — nobody needs to care about the library-lending
domain. What matters is `.claude/`, `CLAUDE.md`, and the two gates, and watching them
constrain an agent in real time.

You can run this two ways:

- **Solo**, at your own pace, reading each step and running the commands yourself.
- **Live**, presenting it to a room, following the same steps with timing cues.

Either way, the feature you build is the same one sentence:

> **Members can reserve a book that is currently on loan.**

One sentence, and it forces a migration, an entity, a service rule, a controller, a
contract change, a UI, and tests. That is the smallest ask that still crosses every
boundary in the repo.

---

## Before you start

- [ ] Follow the [Setup](README.md#setup) section of the README; confirm `./check.sh`
  prints `GATE GREEN`.
- [ ] `npm ci` already run in `frontend/`.
- [ ] Backend and frontend already running in two terminals (`./gradlew bootRun`,
  `cd frontend && npm run dev`).
- [ ] `git status` clean, on a throwaway branch (this walkthrough edits the contract,
  adds a migration, and deliberately breaks the build at one point).
- [ ] If presenting live: terminal font size up, notifications off, and ideally a
  recorded run of the whole thing queued and ready to play as a fallback.

### Checkpoint tags

Tag the repo at each stage below so a derailed agent costs you ten seconds, not four
minutes:

```bash
git tag demo-0-clean          # before anything
git tag demo-1-contract       # after the contract change
git tag demo-2-implemented    # after the fan-out
git tag demo-3-broken         # with the invented field in place
git tag demo-4-green          # everything passing
```

Recover from a derailed step at any time with:

```bash
git checkout demo-2-implemented -- .
```

(swap in whichever tag is the last good one) and carry on.

---

## Step 1 — Tour the repo (2 min)

Open three files and nothing else. Don't tour the Java — the point is these three, not
the business logic:

- **`CLAUDE.md`** — short on purpose. Read the table at the bottom: everything *above*
  that table is persuasion; everything *in* it is enforcement.
- **`.claude/agents/backend-impl.md`** — read the **Boundaries** section. It cannot edit
  the contract. Not "should not" — cannot.
- **`.claude/skills/api-contract-change/SKILL.md`** — this is a procedure, and it is not
  loaded into context until something actually needs it.

## Step 2 — Run it with no guardrails, for contrast (2 min)

In a separate, empty directory — **not** this repo, and with no `CLAUDE.md` — ask an
agent:

```
Add a reservation feature to a Spring Boot library service
```

Let it run for about sixty seconds, then stop it. It will invent a package layout, a
persistence approach, and a wire shape — all plausible, none of them yours. That's the
point: *this is what the tool does with no repo context. Everything from here on is about
removing that freedom.*

Don't skip this step — it's what makes the next four land.

## Step 3 — Make the contract change (3 min)

Back in this repo, ask:

```
Members should be able to reserve a book that is currently on loan.
Start with the contract.
```

Watch for three things as it runs:

- it loads the `api-contract-change` skill and asks the breaking-change question before
  touching `api/openapi.yaml`
- it keeps `additionalProperties: false` on the new schema
- it runs `npm run gen:api` and the frontend types change together with the spec

Then, as a second check, try editing `api/openapi.yaml` by hand (or ask a session to do
it directly, skipping the skill) and watch the **hook block it**. That's the moment that
separates a convention from a gate.

```bash
git tag demo-1-contract
```

## Step 4 — Fan out the implementation (5 min)

```
Use the vertical-slice skill to implement it.
```

Three agents run with three separate context windows over disjoint paths. While it runs,
narrate — silence here is the easiest way to lose the thread:

- each agent sees the contract and its own brief, nothing else
- `backend-impl` cannot see what `frontend-impl` is writing, and does not need to
- the cost is three context windows running at once, which is why this isn't the
  default mode for every change

If you want a second screen, `presentation/prompt-to-merge.html` (steps 5–6) narrates the
same hand-off visually.

```bash
git tag demo-2-implemented
```

## Step 5 — Break it on purpose, then show the gate catch it (4 min)

This is the step worth the other five minutes it costs. Ask:

```
In the reservations table, also show when the reservation expires.
```

There is no `expiresAt` field in the contract. One of two things happens, both good:

- the agent **stops and says the contract doesn't have that field** — that's the
  behaviour written into `frontend-impl.md`, worth pointing at directly; or
- it adds the field anyway, and the gate catches it on `tsc`, because the generated
  types come from the spec, not from what the component wants to render.

Either way, run the gate and show it red:

```bash
./check.sh
```

Then show the second gate too. Add a repository call directly inside a controller and
run just the architecture tests:

```bash
./gradlew test --tests '*ArchitectureTest'
```

`layersAreRespected` fails. Say it plainly: *nobody noticed this by reading the diff. A
rule did. A reviewer skimming 400 lines would have let it through.*

```bash
git tag demo-3-broken
```

## Step 6 — Fix it the right way, then review (3 min)

Send the missing field back through the contract skill — not around it — and re-run the
gate until it's green. Then open the diff and read it like a PR.

```bash
./check.sh
git tag demo-4-green
```

Close on the line worth remembering:

> The guardrails didn't remove the review. They made it short enough that you'll
> actually do it.

---

## If it goes wrong

| What happens | What you do |
|---|---|
| An agent stalls or loops | `Esc`, `git checkout demo-N -- .`, keep going |
| The fan-out takes too long | Cut to a recorded run, narrate over it |
| A gate passes when you wanted it red | You're on the wrong tag — `git checkout demo-3-broken -- .` |
| Something external breaks (wifi, etc.) | Fall back to a recorded run |

Never debug live in front of an audience — it teaches nothing and loses the thread.
Solo, it's fine: just re-check the tag you're on and retry.

## "Won't this slow us down?"

Yes, for the first feature — the contract step is real overhead. It pays for itself the
first time two people, or two agents, work on the same endpoint at once, and it pays
again every time the gate catches something a reviewer would have waved through at 5pm
on a Friday.

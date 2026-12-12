# dev-swarm

A multi-vendor coding **swarm**. A Claude (Sonnet 5.5) brain takes your prompt,
enriches it, fans it out into tasks, and drives each through a bounded pipeline of
ten specialists — Claude (direct SDK and claude-native), GPT-6.2 Sol
(Codex CLI and pi) and Codex Luna (GPT-6 Luna via pi) —
plus an eleventh, on-demand GPT-6.2 Sol `support` worker for debugging,
troubleshooting, log/data analysis, and boilerplate. The brain writes no code
and never merges; the human merges the PRs.

## Roster

| Role | Worker | Harness | Model | Effort | Purpose |
|---|---|---|---|---|---|
| **brain** | dev-swarm | `claude-sdk` | `claude-sonnet-5-5` | high | takes the goal, fans out, orchestrates |
| **research** | researcher | `codex` | `gpt-6.2-sol` | high | online / local research; Playwright browser (`explore`) |
| **plan** | planner | `codex` | `gpt-6.2-astra` | high | PRD + clarifying questions (`explore`) |
| **implement** | implementer | `codex` | `gpt-6.2-sol` | high | NORMAL tasks: review PRD, code + tests, open PR; Playwright browser (`implement`) |
| **expert** | expert implementer | `codex` | `gpt-6.2-astra` | high | DIFFICULT tasks only: hard bugs / failed fixes; Playwright browser (`implement`) |
| **expert-opus** | fallback expert implementer | `claude-native` | `claude-opus-5-5` | high | takes over a task `expert` declined more than once; different model family (`implement`) |
| **review** | code reviewer | `claude-native` | `claude-opus-5-5` | high | cross-model diff review (`review`) |
| **review-grok** | third-family reviewer | `grok` | `grok-4.7` | Grok default | reviews the same diff in parallel; neither GPT nor Claude (`review`) |
| **qa** | QA / visual-check | `claude-native` | `claude-opus-5-5` | high | run & see: browser/visual (`review`) |
| **designer** | designer | `claude-native` | `claude-opus-5-5` | high | design, taste, look & feel, UX, style: design brief before build + design review of the live app (`explore`/`review`) |
| **sanitize** | sanitizer / content-integrity | `pi` (openai-codex) | `openai-codex/gpt-6-luna` | medium | scan diff for invisible/anomalous Unicode; flag possible disclosure signals to the human (`implement`) |
| **docs** | document writer | `pi` (openai-codex) | `openai-codex/gpt-6.2-sol` | medium | README + LEARNING (`implement`) |
| **host** | host / preview | `pi` (openai-codex) | `openai-codex/gpt-6-luna` | medium | serve latest on an unused port + Tailscale URL (`implement`) |
| **support** | support (on-demand) | `pi` (openai-codex) | `openai-codex/gpt-6.2-sol` | high | debug/troubleshoot, log/data analysis, boilerplate (`explore`/`implement`) |

**Permissions:** the swarm runs headless, no per-action approval prompts. The
pi workers (`docs`, `host`, `support`, `sanitize`) and the
`codex` workers (`research`, `plan`, `implement`, `expert`) and the `grok` worker
(`review-grok`) use **`bypassPermissions`**, which gives them
uninterrupted headless autonomy directly. The `claude-native` workers (`designer`,
`expert-opus`, `review`, `qa`) use **`auto`** instead — `bypassPermissions`
(`--dangerously-skip-permissions`) does
not reliably clear Claude Code's per-worktree "trust this folder?" dialog for a
headless claude-native sub-agent in a fresh git worktree (confirmed: it hung on
boot), while `auto` both auto-approves tool calls and skips that trust dialog.
Safety does **not** come from prompting — it comes from the `blast_radius`
guardrail every worker carries: the catastrophic set (force-push, `rm -rf /`,
hard-reset to a remote ref) stays denied regardless.

**Roster discipline:** the brain has exactly these eleven sub-agents and no
others. It must never dispatch to an `agent_id` outside this roster (via
`sys_session_create`, `sys_session_send`, or any other path), and never
improvise a substitute when a roster worker's provider is down — a provider
outage means drop that worker, tell the human exactly what's blocked, and
stop. Any one-off deviation requires the human's explicit, in-the-moment
sign-off, never an inference from something said earlier. (This is a
hardened rule, not a suggestion: a previous session's brain went off-roster
to an ad-hoc Codex session during a `pi` outage to keep a task moving: then
the brain itself got stuck before it could relay a follow-up correction
narrowing that session's role, and the unsupervised session kept going and
self-merged a PR with no review/QA gate.)

**No waiting inside a turn:** the brain dispatches workers and then ends its
turn; Omnigent wakes it with a notice when a worker finishes. It never blocks
or polls for a worker from inside a turn, because Omnigent kills any single
turn that runs past its turn cap (3 hours by default) and the session then
fails. (Learned the hard way: two runs died when the brain waited in-turn on a
QA worker that had stalled.) A worker with no result after 45 minutes is
treated as stuck: the brain cancels it, tells the human, and re-dispatches it
once.

## Task vs question (the brain decides first)

The brain classifies your prompt before doing anything. A **question** never
activates the swarm — the brain answers directly, or (if it can't) dispatches
`research`, synthesizes the findings, and answers you with sources. Only a **task**
(build / change / fix / ship / investigate the codebase) runs the pipeline below.

## Pipeline (per task; independent tasks may fan out in parallel)

1. **research** *(if needed)* — gather external facts (docs, APIs, prior art,
   error messages) online or locally, and feed them into planning.
2. **plan → PRD gate** — the planner drafts a PRD and asks the **human**
   clarifying questions; the brain relays them and waits. Once answered, the plan
   is finalized into a clear PRD (scope, acceptance criteria, verification) that
   also **labels each task's difficulty** (normal/difficult) so the brain can route
   one owner per task, and **flags `ui` tasks**.
   - **design** *(`ui` tasks — anything needing design sense)* — `designer` (Claude Opus) turns the PRD into
     a design brief: layout, hierarchy, type, colour, states, motion, copy,
     accessibility and checkable design criteria. The implementer builds to it.
3. **implement / expert — one owner per task** — the PRD labels each task's
   difficulty, and the brain delegates it to **exactly one** implementer:
   **normal → `implement` (GPT-6.2 Sol)**, **difficult → `expert` (GPT-6.2 Astra)**. The two
   **never work the same task** (no wasted tokens). The chosen worker reviews the
   PRD (asks blocking questions if needed), writes code + tests, drives to green,
   opens its own PR. A fix `implement` can't land (repeated review/QA failures,
   HARD flags) **hands off** to `expert` with the full history — one at a time,
   never both at once.
   - **expert declines → `expert-opus`.** If `expert` refuses or won't attempt a
     task, the brain re-dispatches it once with the objection answered. If it
     declines **again**, the task goes to **`expert-opus`** (Claude Opus 5.5,
     high: same effort, different model family) with the full history and both
     decline messages, and the human gets a one-line note. If `expert-opus`
     declines too, the task stops and the human decides. A clarifying question
     or a failed attempt is not a decline.
4. **review** (Claude Opus **and** Grok, in parallel) — both judge the diff vs
   the PRD. A round passes only if both pass; blocking issues from both go back
   as one fix-task, and a failed round counts as one strike. If Grok is
   unavailable, review continues with Claude alone.
   - fail → back to **implement**, retry.
   - **3 failures → STOP the whole swarm and alert the human** (with the review
     history). No silent looping.
   - pass → QA.
5. **qa** (Claude Opus, live/visual) — runs the app and checks it works and looks
   right.
   - fail → back to **implement**, re-QA.
   - **hard problem, or the same failure more than 3 times → consult `LEARNING.md`
     first** (a past session may have already solved it) and fold what it says
     into the next attempt.
   - **more than 3 failures → back to `plan`** to re-plan with the QA feedback +
     whatever LEARNING had (the plan, not just the code, is likely wrong).
   - pass → **design review** for `ui` tasks, otherwise sanitize.
   - **design review** *(`ui` tasks only)* — `designer` walks the live app in a
     real browser at mobile and desktop widths and judges taste, look and feel,
     and UX against the brief. BLOCKING issues go back to the implementer
     (counted as QA strikes); POLISH notes go to the human. Pass → sanitize.
6. **sanitize** (Codex Luna via pi) — scans the final diff for invisible or
   anomalous Unicode (zero-width characters, bidi control characters — the
   Trojan Source class, CVE-2021-42574, homoglyphs). Cleans unambiguous noise
   directly; anything that could be an intentional signal — an
   attribution/disclosure marker, a watermark, a license notice — gets
   reported to the human, never silently stripped. This is a content-integrity
   and security check, not a tool for hiding that a change is AI-generated:
   `Co-authored-by:` trailers and any AI-authorship attribution stay untouched.
7. **docs** — updates the **README** from all the changes, and appends to
   **LEARNING.md** — a cross-session memory written *for agents in future
   sessions*: what was tried, what failed and why, what worked, and the gotchas.
8. **host** — pulls the latest changes and serves the app on an **unused port**,
   returning a **Tailscale preview URL** for the human.

**New task while a preview is up:** the brain first tells `host` to **kill** the
running app and wait, then runs the new task's pipeline and re-hosts — so the
preview never shows stale code.

## Support (on-demand, any stage)

`support` isn't a numbered pipeline stage — the brain dispatches it whenever a
worker's report needs deeper diagnostic digging, raw logs/data need making
sense of before planning or fixing anything, or a task needs
boilerplate/scaffolding generated before an implementer should spend tokens on
it. It runs on **GPT-6.2 Sol at high effort via pi** (root-causing needs judgment),
kept free of the fixed pipeline — and returns root-cause findings, log/data
analysis, or scaffold files (written directly into the worktree when asked).
It never opens a PR; the brain routes its output back into the pipeline at
whichever stage needs it (usually `plan` for a root-cause that changes the
plan, or straight to the task's owning implementer for a fix or scaffold).

## Independent review

Implementers run on **GPT via the Codex CLI** (GPT-6.2 Sol for normal tasks,
GPT-6.2 Astra for difficult ones); the reviewer runs **Claude Opus 5.5** — a
different model family, so review is an independent cross-check, not the same
model grading its own work. The reviewer gets only the diff + PRD (never the
worktree) and never edits; only the implementer opens a PR. Run-and-see QA and the
design review also run on **Claude Opus 5.5**; research (GPT-6.2 Sol) and
planning (GPT-6.2 Astra) run via the **Codex CLI**.

## LEARNING.md — cross-session memory

`docs` maintains `LEARNING.md` specifically so that **agents in later sessions**
(which start with no memory of this run) can read what already failed and worked.
Point future dev-swarm runs at it. The brain also consults it **within** a run —
whenever QA hits a hard problem or the same failure repeats more than 3 times, it
reads `LEARNING.md` first (a prior session may have already solved it) before
spending more fix attempts.

## Visual QA & browser access

`qa` runs on **`claude-native`** (Claude Code), which has the Playwright/
browser MCP configured (`~/.claude.json`) — so real screenshots and live
visual/UI checks work out of the box. `designer` also runs on
**`claude-native`** with the same access and uses real screenshots for its
design review. `research`, `implement` and `expert`
(Codex CLI) and the pi workers (`host`, `support`) have the Playwright MCP
configured in their own tool's settings; they should prefer TEXT/DOM
(`browser_navigate` + `browser_snapshot`) and leave the systematic
pixel/visual pass to `qa`.

## Host requirements (the runner)

- A **Claude provider** (`omnigent setup`) and Claude Code signed in — for the
  brain, `designer`, `review`, `qa`.
- **`codex`** (Codex CLI, authenticated) — for `research` (`gpt-6.2-sol`),
  `plan` (`gpt-6.2-astra`), `implement` (`gpt-6.2-sol`) and `expert`
  (`gpt-6.2-astra`). Models and
  reasoning effort are pinned in each agent config.
- **`pi`** signed in to the **openai-codex** (ChatGPT/Codex subscription)
  provider — `pi auth login openai-codex --no-browser` — for `docs`, `host`,
  `support`, `sanitize` (`openai-codex/gpt-6-luna` for host/sanitize, `openai-codex/gpt-6.2-sol` for
  docs/support; provider-qualified).
- **`tailscale`** on PATH + host on the tailnet — for `host` preview URLs.
- A browser MCP (Playwright) for `qa` visual checks and `research` browsing.

## Layout

```
dev-swarm/
  config.yaml                # brain (claude-sdk sonnet-5.5, high) + full pipeline
  agents/
    research/config.yaml     # codex gpt-6.2-sol (high) — online/local research
    plan/config.yaml         # codex gpt-6.2-astra (high) — PRD + questions
    implement/config.yaml    # codex gpt-6.2-sol (high) — normal implementer
    expert/config.yaml       # codex gpt-6.2-astra (high) — expert implementer (hard tasks)
    expert-opus/config.yaml  # claude-native claude-opus-5-5 (high) — fallback when expert declines twice
    review/config.yaml       # claude-native claude-opus-5-5 (high) — cross-model review
    review-grok/config.yaml  # grok grok-4.7 (Grok default effort) — third-family review, in parallel
    qa/config.yaml           # claude-native opus-5.5 (high) — QA / visual
    designer/config.yaml     # claude-native claude-opus-5-5 (high) — design brief + design/UX review
    sanitize/config.yaml     # pi openai-codex/gpt-6-luna (medium) — invisible-Unicode / integrity scan
    docs/config.yaml         # pi openai-codex/gpt-6.2-sol (medium) — README + LEARNING
    host/config.yaml         # pi openai-codex/gpt-6-luna (medium) — serve (unused port) + Tailscale URL
    support/config.yaml      # pi openai-codex/gpt-6.2-sol (high) — on-demand debug/log-data/boilerplate
  README.md
```

## Install (server side) / run

Seeded as a persistent built-in via `OMNIGENT_BUILTIN_AGENT_DIRS` (mounted repo in
the server's docker-compose override), so it appears in the app's **Agents**
picker. Refresh after editing: `git pull` in the mounted checkout, restart the
server container.

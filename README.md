# omni-agents

Custom [Omnigent](https://github.com/omnigent-ai/omnigent) agent configurations.

Each subdirectory is a self-contained agent spec (a top-level `config.yaml`, plus
an `agents/` folder for any sub-agents) that Omnigent can discover and launch.

## Agents

- **[`dev-swarm/`](./dev-swarm/)** — a multi-vendor coding **swarm**. A Claude
  (Sonnet 5.5) brain takes your prompt, asks clarifying questions and **enriches**
  it, then fans it out through a **bounded pipeline** of specialists: a Claude
  Opus **researcher**, a GPT-6.2 Astra **planner** (writes the PRD), GPT-6.2 Sol
  and Astra **implementers** (Codex CLI), a Claude Opus cross-model **reviewer**, a
  Claude Opus **QA/visual** worker, a Claude Opus **designer** (design, taste,
  look and feel, UX and style), Codex Luna (GPT-6 Luna via pi) **sanitizer**
  and **host** (serves the latest code behind a **Tailscale preview URL**), and
  GPT-6.2 Sol (via pi) **document writer** (README + LEARNING) and on-demand
  **support** workers. Bounded loops (review 3 strikes → stop + alert; QA more than 3 →
  replan, consulting `LEARNING.md`), and **no kiro dependency**. See its
  [README](./dev-swarm/README.md).
- **[`polly-kiro/`](./polly-kiro/)** — a kiro-powered **dynamic-delegation**
  orchestrator (pi + kiro-provider workers, pi/minimax brain). See its
  [README](./polly-kiro/README.md).
- **[`gopo-kiro/`](./gopo-kiro/)** — *archival.* A kiro-powered **fixed-pipeline**
  orchestrator (pi + kiro-provider workers: plan → execute → verify → qa) — the
  predecessor to `dev-swarm`, kept for reference. **Not seeded** into the Agents
  picker. See its [README](./gopo-kiro/README.md).

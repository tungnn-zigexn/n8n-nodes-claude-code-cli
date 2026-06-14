## Week 4 — Capstone: Build to Level 6

### Task path

- [x] **Default** — Week 3 N8N standup bot
- [ ] **A** — Week 2 React portfolio
- [ ] **B** — Real work project: _name it_

### Current level

- **Project:** N8N bidirectional Daily Standup bot (Week 3), built on the
  `n8n-nodes-claude-code-cli` community node (Docker-exec mode).
- **Current level on the 8-Level ladder (before this exercise):** **Level 5** —
  it uses a working MCP tool (`run_standup_workflow`) and the Claude Code node,
  but had **no automated safety net**: a failed API call or a malformed Claude
  response would still flow downstream and "post garbage".
- **Target:** at least **Level 6 (Harness Engineering)**.

### Foundation evidence (Levels 3–5)

- **L3/L4 — Context & Compounding:** the Claude Code node system prompt defines
  the agent's behavior and output contract; the node uses **Resume Session**
  with a fixed UUID so standups compound (the "Memory check" line recalls the
  previous run). Documented in [`AGENT.md`](./AGENT.md).
- **L5 — MCPs & Skills:** the **Standup MCP Server** workflow exposes
  `run_standup_workflow` as an MCP tool (Direction 2: Claude → N8N), wired in
  Week 3 and still working. The standup workflow itself also integrates the
  GitHub and Redmine REST APIs (Direction 1: N8N → Claude).

### Harness build (Level 6)

- **(1) Tests / validation added:**
  - Framework / approach: **N8N validation nodes** (two `IF` gates) +
    **error-handling branch** (`Stop And Error`).
  - What they cover:
    - **`Validate Input`** (before the Claude call): asserts the aggregated
      `activity` is **non-empty** AND mentions both **`GitHub`** and
      **`Redmine`** — i.e. the upstream data is well-formed. Stops early so a
      bad fetch never burns a Claude call.
    - **`Validate Output`** (after the Claude call): asserts
      `success === true` AND the standup text contains all four required
      sections: **`Yesterday`**, **`Today`**, **`Blockers`**, **`Memory check`**.
  - Files (link):
    [`workflows/daily-standup.harness.workflow.json`](./workflows/daily-standup.harness.workflow.json)
    (Redmine API key redacted; credentials are reference-only)
  - Passing? [x] Yes
- **(2) Gate that runs on every change:**
  - [ ] GitHub Actions CI workflow
  - [ ] Pre-commit hook
  - [x] **N8N validation + error branch gating every execution**
  - What happens on failure: the failing `IF` routes to a **`Stop And Error`**
    node (`Fail: Bad Input` / `Fail: Bad Output`). The execution turns **red**
    and **halts** — the standup is **never posted**, and a red execution log +
    error message surface for alerting. Because the gate sits inline, it runs on
    **every single execution**, manual or triggered.

### Backpressure demo (red → green)

- **Failure I introduced on purpose:** forced the aggregation Code node to emit
  an empty `activity` (`return [{ json: { activity: '' } }];`), simulating
  GitHub + Redmine both returning no usable data.
- **Gate caught it (RED):** `Validate Input` took the **false** branch →
  `Fail: Bad Input` (`❌ Input invalid: activity data missing or malformed`).
  **Claude Code did not run** (no wasted API cost) and no standup was posted.
  _Screenshot:_ [`screenshots/red-gate-caught.png`](./screenshots/red-gate-caught.png)
- **Fixed, gate passes (GREEN):** removed the temporary line; execution ran
  green through `Validate Input → Claude Code → Validate Output →
  ✅ Standup Ready`.
  _Screenshot:_ [`screenshots/green-gate-passed.png`](./screenshots/green-gate-passed.png)

### Bonus (optional)

- [ ] Lint / type-check in the gate
- [ ] Logging / observability on the agent

### Optional — Level 7 (Background Agents)

- **Pattern used:** _not attempted in this submission_ (can be added by putting
  a Schedule Trigger in front of the workflow and relying on the error branch as
  the unattended safety net).
- **Evidence:** —

### Optional — Level 8 (Autonomous Agent Teams)

- **Tool:** _not attempted_
- **What the team produced:** —
- **What broke (honest reflection):** —

### Acceptance criteria (Default — check all that apply)

- [x] 1. Project + path chosen; current level stated, targeting Level 6
- [x] 2. L3/L4 evidence: N8N system-prompt doc present (`AGENT.md`, linked)
- [x] 3. L5 evidence: working MCP tool named (`run_standup_workflow`) + API integrations
- [x] 4. Harness part 1: validation nodes added and passing (files linked)
- [x] 5. Harness part 2: validation + error branch gates every execution
- [x] 6. Backpressure demonstrated: failure caught (red) then fixed (green), both captured
- [ ] 7. (Bonus) lint/type-check or observability added
- [ ] 8. (Optional — L7) background agent run
- [ ] 9. (Optional — L8) 2+ agents coordinated

### Reflection

- **What did your harness catch that a human reviewer might have missed?**
  A silent empty fetch. If GitHub/Redmine return nothing (expired token, wrong
  repo, gateway hiccup), the old flow would still ask Claude to "summarize
  nothing" and post a hollow standup that *looks* fine at a glance. The input
  gate stops it before a single token is spent.
- **Which level was your project at before, and what one change moved it to Level 6?**
  Level 5 → Level 6. The one change: inserting inline validation gates whose
  failure path is a hard `Stop And Error`, so every execution must pass an
  automated check before anything is posted.
- **What would you still verify manually (at least two items):**
  1. The *semantic quality* of the standup — the gate checks sections exist, not
     that "Today" is actually sensible.
  2. That the **Memory check** line genuinely reflects yesterday's standup (the
     resume-session memory is correct), not just that the literal text is present.
- **If you tried L7/L8 — would you trust it on real work yet? Why or why not?**
  Not attempted here. With only structural validation, I would not yet run it
  fully unattended on real channels — I'd first add semantic/output-quality
  checks and an alert sink before trusting a scheduled background run.

### 60-second share (for live session)

My project is a bidirectional N8N + Claude standup bot; the harness now catches
empty/garbage input and malformed standups by failing the execution red before
anything is posted; the one thing I'd still check by hand is whether the
standup's content is actually *correct*, not just structurally complete.

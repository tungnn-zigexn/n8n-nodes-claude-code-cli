# Screenshots — backpressure demo (red → green)

Drop the two captures here (or attach them directly in the PR description):

- `red-gate-caught.png` — execution where **Validate Input** routed to
  **Fail: Bad Input** (red), Claude Code did NOT run, standup was NOT posted.
- `green-gate-passed.png` — execution where all nodes are green through
  `Validate Input → Claude Code → Validate Output → ✅ Standup Ready`.

Optional:

- `canvas.png` — the full workflow canvas showing the harness wiring.

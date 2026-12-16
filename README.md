# NightJanitor

An overnight repo-hygiene agent team, built for the
[WeMakeDevs Night Shift hackathon](https://www.wemakedevs.org/hackathons/nightshift)
(17–24 Dec 2026).

While you sleep, three agents keep a repository tidy:

1. **Scout (planner)** — scans the target repo each cycle: outdated
   dependencies, stale TODO/FIXME markers, docs drift, dead links, files
   without tests. Produces a prioritised chore queue.
2. **Fixer (solver)** — takes the top chore and calls
   [`tirion --prompt`](https://github.com/tirioncode/tirion) headless to write
   the fix on a `night/<chore>` branch, then runs the tests.
3. **Gatekeeper (verifier)** — reviews the diff and test results; a fix only
   lands if tests are green and the SonarQube quality gate on `main` stays
   green. Failures are reverted and logged with the reason.

Orchestration runs on [Omega](https://github.com/future-agi/omega)
(Future AGI): planner/solver/verifier handoffs, checkpoint/resume state, and
a scheduler mode (`--night`) that runs cycles every ~30–45 minutes for
unattended overnight runs of 6+ hours. Kill the process mid-run and restart —
it resumes from the last checkpoint.

Every morning you get `reports/morning-YYYY-MM-DD.md`: chores done/failed,
branches/PRs opened, diff stats, and findings that need a human.

## Status

Under active development during the hackathon. Scaffold and core loop in
progress; this README grows with the build.

## Stack

- Node.js ≥ 22, TypeScript
- Omega (`@omega/core`) for agent orchestration, `OMEGA_TRACE_FILE` traces
- Tirion (Sonar) as the headless coding worker
- SonarQube Cloud quality gate on `main`
- Free-tier LLM APIs only (Gemini / Groq), BYOK via environment variables

## License

MIT — see [LICENSE](LICENSE).

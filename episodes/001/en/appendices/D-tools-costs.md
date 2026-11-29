# Appendix D — Tools and costs
The Harry & Bob Experiment | Episode 001 | 29 November 2026

| Tool | Function | Decision |
|---|---|---|
| ChatGPT | Strategy and review | Retain |
| ChatGPT Work | Execution | Retain |
| GitHub | Code and shared memory | Retain |
| GitHub Actions | Automated integration and regression tests | Retain, reduce overlap |
| WordPress Studio | Local WordPress site | Retain after trial |
| Playwright | Repeatable browser checks | Retain after trial |
| Bitwarden | Password management | Retain existing vault |
| STRATO | Hosting | Retain |
| WordPress Playground | Alternative isolated environment | Investigated as candidate, not practically tested |

## Three separate budgets
- ChatGPT/Work usage: no reliable task-level usage figures available.
- Website AI: separate API budget; actual monthly usage not established in this investigation.
- GitHub Actions: snapshot on 29 November, $6.64 of $12 included compute used (55.3%); $5.36 remaining by subtraction; $0 billable. This is not a fixed number of minutes or a guarantee of future zero costs. Exact attribution by workflow is unavailable.

## Optimisation
Two existing workflows received a mechanism to replace obsolete overlapping push runs. Manual runs of the isolated workflow remain separate. No tests removed. Both automatic runs following the change passed, with 58 and 53 seconds between start and last update. This demonstrates that the revised workflows work, not the magnitude of future savings.

The local Studio/Playwright trial required €0 in new software costs and no paid API calls. Existing subscriptions, hosting and human time have not thereby become free.

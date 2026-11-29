# Appendix E — WordPress Studio and Playwright practical trial
The Harry & Bob Experiment | Episode 001 | 29 November 2026

## Question and method
Can a local test website support a scoped chatbot interface check without changing the public website? An empty WordPress Studio site running WordPress 7.1.5 and checked MEGA (tested candidate version) source code was used. Playwright 1.65.1 with Chromium build 1255 executed one scenario. AI and news were disabled; no chatbot question was submitted.

| Width (CSS px) | Outcome |
|---:|---|
| 320 | Passed |
| 360 | Passed |
| 390 | Passed |
| 768 | Passed |
| 1440 | Passed |

Checks: horizontal page overflow, widget visibility, opening/closing, visible input field, panel within viewport and JavaScript page errors. No errors found. Five screenshots were saved locally, not included in this public-facing draft appendix.

## Human contribution and costs
Three main actions: download, install/open, and create/start an empty site. A prepared folder was not accepted; the default folder worked. Exact click count and total installation time were not measured. Screenshots were taken approximately 2.2 seconds apart; this is not total test duration. €0 new software costs, no new CI run, paid API call or live change during this trial.

## Limits and follow-up
No evidence for provider responses, full website styling, hosting behaviour or database concurrency. A follow-up trial of concurrent InnoDB budget reservations was not performed: the local site uses SQLite. The existing isolated MariaDB test environment is a possible future route, not an implemented solution.

A separate existing regression test did confirm that a simulated failed budget reservation causes no additional HTTP call. That evidence was reused; no new test was run.

## Recommendation
Retain Studio and Playwright for suitable local regression tests. Use the appropriate database environment for database-specific trials. Do not repeat tests without reason.

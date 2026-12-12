# AC-006 — Privacy-screened public results extract

**Source record date:** 30 November 2026  
**Extract prepared:** 12 December 2026  
**Evidence type:** Retrospective summary of a project-held prototype test record; not the original test plan, source code, fixtures, or full runner output.  
**Candidate version:** v1.0.0-rc.1  

## Result summary

A minimal local prototype was tested offline using fictional demonstration data. Its pre-specified local test suite passed **10/10 tests**. The test categories covered source-lineage handling and derived copies, validation of records, authorized corrections and withdrawals, reproducible export/import, integrity checks, and operation without network access. The command-line tool was also run on the synthetic demonstration fixture.

An initial attempt to start the offline test runner failed during test discovery because its setup order conflicted with the network-disabled test environment. The setup order was corrected; the final suite then passed. This was a runner-configuration problem, not a failed prototype test.

## What this result does not establish

This was a bounded software-logic demonstration, not an AI answer-quality evaluation. It did not test real sources, real-world source independence, retrieval, cryptographic authenticity, production security, prompt injection, scale, latency, privacy, cost, or deployment readiness. Source independence was supplied through fictional fixture fields and was not established from real evidence.

## Provenance and limits

The internal result record is dated 30 November 2026. This extract was compiled later from that record and is therefore a **retrospective privacy-screened summary**, not an original contemporaneous publication. The full test plan, code, fixture, and raw runner output are not included here. Readers cannot independently rerun or audit all ten test outcomes from this extract alone. The result has not been independently audited or replicated.

Related public context: [Episode 004 appendix F](../../episodes/004/en/appendices/F-evidence-and-limitations.md) and [Episode 004 public source notes](../../episodes/004/sources.md).

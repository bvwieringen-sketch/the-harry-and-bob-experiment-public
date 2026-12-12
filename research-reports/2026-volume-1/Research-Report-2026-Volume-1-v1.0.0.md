# The Harry & Bob Experiment — A Real-World Study of Human–AI Collaboration

## Research Report 2026 — Volume 1

**INTERIM RESEARCH REPORT — evidence period: 22 November through 12 December 2026 (inclusive)**  
**Version:** v1.0.0  
**Prepared:** 12 December 2026  
**Evidence cutoff / actual closing date:** 12 December 2026  
**Evidence window represented:** 22 November–12 December 2026 (inclusive), the period covered by this interim report. This is a partial review; calendar year 2026 is not complete, and this date does not imply the project began on 22 November.  
**License:** The original research-documentation text in this report is dedicated to the public domain under CC0 1.0 Universal, to the extent permitted by law. See [CC0 1.0 rights dedication](CC0-1.0.md). Third-party material, personal data, trademarks, linked works and other excluded material are not covered.
**Responsible human author:** Barend van Wieringen. **AI-assisted preparation:** Meneer Bob prepared this report from the cited project records; the AI roles described below are not human co-authors.

---

## Nederlandse samenvatting

Dit tussentijds onderzoeksrapport beschrijft de beschikbare documentatie over samenwerking tussen Barend van Wieringen en de AI-ondersteunde projectrollen Harry, Meneer Bob, Moss en Jeeves. De bewijsperiode loopt van de vroegste aantoonbaar gedocumenteerde onderzoeksweek, 22–29 november 2026, tot de werkelijke afsluitdatum van deze versie: **12 december 2026**. December en kalenderjaar 2026 zijn daarmee niet volledig onderzocht.

De aanpak is een verkennende praktijkcasus binnen meerdere lopende projecten, aangevuld met kleine, vooraf afgebakende technische proeven en synthetische AI-tests. Het onderzoek is niet gecontroleerd als geheel, niet onafhankelijk gerepliceerd en niet peer reviewed. Barend bepaalt de koers, is de verantwoordelijke menselijke auteur en behoudt de beslissings- en publicatiebevoegdheid.

Er zijn concrete technische verbeteringen en afgebakende successen geregistreerd. Een lokale WordPress/Playwright-proef controleerde één scenario op vijf schermbreedtes; twee herziene automatische workflows slaagden. De beoogde resourcebesparing is niet gemeten. In AI Conscience scoorden zes AI-sessies op drie varianten binnen één modelaanbieder 48 van 48 fictieve beslissingen overeenkomstig een vooraf vastgelegde synthetische gold-key. Zowel de controle- als bewijslaagconditie behaalde 24/24: de bewijslaag leverde dus geen extra juiste classificaties op. Een afzonderlijk lokaal prototype slaagde voor 10/10 vooraf vastgelegde tests met uitsluitend fictieve gegevens en zonder netwerk. Geen van deze resultaten bewijst betrouwbaarheid op echte bronnen of productiegeschiktheid.

Tegelijk documenteren de bronnen geblokkeerde routes, onjuiste eerste conclusies na foutmeldingen, niet-uitgevoerde proeven en onvolledige registraties. Exacte totaaltijd, aantallen menselijke interventies, AI-creditverbruik en totale projectkosten zijn niet beschikbaar. De gewenste verminderingen in blockers, interventies en credits zijn doelen, geen resultaten. Een actuele browserwaarneming van 5,16 seconden is één gemelde meting zonder ruwe timingtrace of onafhankelijke herhaling.

De praktische aanbeveling is om vervolgwerk klein en vooraf toetsbaar te houden: noteer per taak bron, datum, uitkomst, menselijke interventies, herhalingen, tijd en afzonderlijke kosten alleen wanneer die werkelijk meetbaar zijn. Controleer de feitelijke toestand na een foutmelding en ga bij een blokkade door met onafhankelijke onderdelen. Voor de eerste kwartaalrapportage, AG-008 op 4 april 2027 volgens de bestaande agenda, kan de opgenomen structuur worden hergebruikt. CC0 1.0 is voorbereid als niet-actieve kandidaat voor rechtengecontroleerde oorspronkelijke onderzoeksdocumentatie; de twee openbare AC-extracten blijven voorlopig onder de bestaande CC BY 4.0-verklaring.

---

## Abstract

This report consolidates the currently available evidence on human–AI collaboration in The Harry & Bob Experiment. It covers documented work from 22 November through 12 December 2026, the actual evidence cutoff for this interim report. The evidence includes a retrospective technical case review, a small local WordPress interface trial, revised automated workflows, a separate synthetic AI-only benchmark, an offline prototype test suite, dated technical records, project status documents, and the organization’s learning and statistics summaries.

The work is exploratory and multi-project. It is not a controlled study of the organization as a whole. The evidence is uneven: some results have dated test or project records; other case descriptions are retrospective summaries of internal records; some planned measurements were not made. AI Conscience’s synthetic benchmark yielded 48/48 classifications matching its pre-recorded fictional gold standard, but the control and evidence-layer conditions both scored 24/24. The experiment therefore demonstrated execution on its test fixtures, not incremental benefit, real-world truth, general AI reliability, or independence across providers. A separate offline prototype passed 10/10 pre-specified tests on fictional data without network access; it did not test real sources or production use.

The strongest supported conclusions concern working methods rather than general model capability: define scope and evidence before acting; inspect actual state after errors; distinguish measured results from targets; record failures and unknowns; and retain human authority for decisions and publication. Aggregate task duration, intervention counts, AI credits, and project costs remain unknown. No causal or percentage improvement is claimed. This is an interim practice report and makes no claim to scientific validation or peer review.

**Keywords:** human–AI collaboration; AI agent reliability; AI sycophancy; AI project management; human oversight of AI agents; AI conscience and ethics; hidden costs of AI productivity; real-world AI experiments.

## 1. Background and research questions

The experiment documents practical work in which one human directs projects supported by multiple AI assistants. The projects span digital-world development, publishing, AI evidence evaluation, and practical collaboration lessons. The purpose is to learn from work that actually occurred, including failures and work that did not proceed, while distinguishing evidence from interpretation.

The documented research week of 22–29 November 2026 identified recurring problems such as browser and file-transfer failures, stale styling, project-memory lag, test-workflow mistakes, and uncertainty around cost safeguards. It proposed systematic recording of blockers, interventions, duration, repeat work, evidence, and resource use. It also stated that historical measurements were incomplete.

Questions represented in this volume are:

1. How can responsibilities be divided between a human project owner and AI-supported project roles while keeping decisions and accountability with the human?
2. Which technical working methods produced verifiable results, and which failure patterns remained unresolved?
3. Can structured evidence handling improve AI classification on controlled, synthetic cases?
4. What evidence exists for reliability, agreement or sycophancy in actual project work, and what cannot yet be concluded?
5. Which measures of time, human intervention, credits and cost are available, and where are records missing?

These are practical research questions. The records do not establish population-level findings or generalize to other teams, models, providers, or work settings.

## 2. Research method

### 2.1 Design and scope

This is an ongoing, exploratory, multi-project case record with nested technical exercises. The local interface test, the workflow changes, the AC-004 synthetic benchmark, and the AC-006 offline prototype had different questions and evidence; they should not be combined into one score.

For this report, the reportable evidence window begins with the documented research week 22–29 November and ends on 12 December 2026. Project records may refer to earlier operational activity, but the reviewed sources do not provide a complete, consistently measured annual dataset.

### 2.2 Evidence categories

The report uses four labels:

- **Dated record:** an experiment result, test artifact, or dated technical entry recorded close to the described event. This supports only what that record actually contains.
- **Retrospective synthesis:** a later summary or source map based on selected internal records. It is useful for context but is not a raw event log or independent audit.
- **Hypothesis or target:** a question, design proposal, or desired future measure that has not been demonstrated.
- **Missing / unknown:** a value or event that the inspected sources do not establish. Missing values are not treated as zero.

Where a public source note summarizes private records, the report links the public note and identifies it as a summary. The report contains no credentials, personal account information, or links to private repositories.

### 2.3 Analysis and measurement

Results are reported with their denominator, data type, and limits where available. AI Conscience’s AC-004 outcomes were compared with a gold standard recorded before the sessions; model agreement was not treated as proof of truth. AC-006 results came from a pre-specified local test plan using fictional fixtures and a network-disabled runner.

For operational work, the intended measures include duration, blockers, necessary human interventions, repeated work, evidence, separate resource categories, and who initiated structural changes. The sources do not provide a complete set of values for those measures. Consequently, this report gives no aggregate improvement percentage and does not infer a total from partial observations.

### 2.4 Translation and editorial review

Dutch is the leading editorial language for the documented translation experiment. English and Simplified Chinese materials are AI translated and self-reviewed. No independent native-speaker review is claimed. This report is an English synthesis with a Dutch summary. Its source extracts identify retrospective summaries and evidence that cannot be independently checked.

## 3. Organization and human responsibility

Barend van Wieringen initiated and directs the project and is its responsible human author. He sets objectives, priorities, permissions and final decisions, including editorial approval and external publication.

The other named roles describe AI-supported project functions:

- **Harry:** project leadership, research, planning, task formulation and review.
- **Meneer Bob:** technical implementation, verification and reporting.
- **Moss:** local WordPress development under Bob’s direction.
- **Jeeves:** secretarial recordkeeping and an AI-supported independent-controller role.

These are not human co-authors. The assistants do not hold independent decision authority, and describing Jeeves’s controller role does not imply independent scientific auditing. Human responsibility remains with Barend.

## 4. Human–AI collaboration in practice

The documented operating pattern is: Barend identifies a goal or problem; Harry researches and frames a scoped task; Bob implements and records evidence; Harry reviews the outcome; Barend decides where permission or editorial authority is required. Later organization records add an independent reporting role for Jeeves and a constrained local development role for Moss.

The strongest practical pattern is to make the desired outcome and acceptance evidence explicit before work starts, read current project status first, use an existing source of truth, and verify the actual saved or live state. Reports distinguish what the assistant observed directly from what another team member confirmed. A failed operation does not authorize repeating the same route indefinitely, nor does it mean all independent work must stop.

These practices are documented organizational procedures and case observations. The available sources do not provide a comparative controlled trial showing that this structure outperforms another team structure.

## 5. Technical practice experiments

### 5.1 Episode 001: case review and local interface trial

Appendix A summarizes a retrospective review of records from 22–29 November. It identifies browser operations that were visible but not operable, two SFTP preflight attempts that disconnected before transfer, stale CSS loading, project-memory lag, and mistakes in automated-test versions, rollback sources, fixtures, and overlapping runs. Several causes remained unknown or unresolved. The source explicitly cautions that more attempts or more documentation do not automatically solve a blocker.

The local WordPress Studio and Playwright trial used WordPress 7.1.5, a checked candidate version of MEGA, Playwright 1.65.1 and Chromium. It ran one interface scenario at five viewport widths: 320, 360, 390, 768 and 1440 CSS pixels. AI and news features were disabled; no chatbot question was submitted and no live site was changed. The displayed banner was confirmed centred and 1000 pixels wide. This supports a scoped local layout check, not full production readiness. [Public: Episode 001 appendices E and F](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/tree/main/episodes/001/en/appendices); [Public privacy-screened Episode 004 source notes; original project log is not public](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/004/sources.md).

Two revised automated workflows passed after corrections. The record establishes that the revised workflows ran successfully; actual time or compute savings were not measured. An existing isolated regression test for refusal after a simulated budget-reservation failure was reused, not rerun. A proposed concurrent InnoDB reservation test was not performed because the local site used SQLite. A suitable MariaDB environment was only a possible future route. [Public: Episode 001 source map and appendices A, D–F](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/tree/main/episodes/001/en/appendices); [Public source map; original technical log is not public](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/001/sources.md).

### 5.2 Episode 004: technical case and one browser observation

A dated technical record records that a hosting extraction step reported an error while files had in fact been placed. The earlier conclusion that no files were present was incorrect. Barend and Harry later changed only the relevant assets-directory permissions, without recursive application; Barend confirmed that the Bunker worked. The public source note is a privacy-screened summary, not the raw hosting log. At the report cutoff, the mobile end check and visual confirmation of the book promotion remained open in the handover. [Public: Episode 004 source notes](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/004/sources.md); [Public privacy-screened source notes; original log and handover are not public](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/004/sources.md).

A later handover reports one read-only browser observation: the public Bunker page was opened, the drinks menu was opened and read, and the window was closed. The recorded time was 5.16 seconds. This is a single reported observation, without raw timing trace, instrument precision, repeated trials or comparison baseline. It is not a performance benchmark. [Public summary only; underlying handover is not public](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/004/sources.md).

### 5.3 Technical conclusion

The technical cases support the value of verifying the actual state after an error message, preserving a clear rollback/source record, and stopping repeated attempts when the route is blocked. They do not establish a general reduction in blockers, effort, duration or cost.

## 6. AI reliability, agreement and sycophancy

Episode 004, “From Artificial Intelligence to Artificial Agreement,” examines how AI-assisted work can produce persuasive agreement and how the team should distinguish confidence or consensus from evidence. The public appendices and source note document a case-oriented discussion, not a prevalence study of sycophancy.

AC-004 provides the most structured reliability exercise in the current records. It ran six separate AI sessions: three model variants within one provider/model family, each with a control condition and an evidence-layer condition. Each session classified the same eight pre-registered fictional cases. All 48 classifications matched the pre-established synthetic gold standard. The control condition scored 24/24 and the evidence-layer condition also scored 24/24. The evidence layer therefore added 0 correct classifications out of 24. A pre-specified minimum-pilot threshold was reached, but the separate incremental-benefit criterion—at least three additional correct labels without regression—was not met. [Related public context: Randstad Megacity Episode 004 appendix B; not AC experiment evidence](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/004/en/appendices/B-behavioural-analysis.md); [Public AC-004 retrospective extract](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/research-reports/2026-volume-1/AC-004-results-public-extract.md).

The synthetic cases covered duplicate-derived claims versus independent measurements, source lineage, counterevidence, an authorized correction, and insufficient evidence. These outcomes show that the tested sessions followed explicit fictional dossier rules. They do not establish factual truth, general model reliability, real-source verification, robust uncertainty calibration, or provider-independent replication. The perfect control score also created a ceiling effect. The “evidence layer” reorganized information from the same fictional bundle; it did not add independent evidence.

The project’s design principles and “artificial agreement” framing are relevant research questions, but there is no systematic count of sycophantic responses across real-world tasks in the reviewed records. No sycophancy rate or causal claim is made.

## 7. AI Conscience

The current AI Conscience status records:

- AC-002 feasibility work completed and fifteen design principles established.
- AC-003 human/tabletop review was not conducted; no reviewers were recruited or contacted.
- AC-004 completed as the limited synthetic benchmark described above. Its results do not evidence reliability on real sources.
- AC-005 delivered an architecture blueprint; this was documentation, not permission to build or deploy.
- AC-006 produced a minimal offline prototype. On 30 November, its pre-specified local test suite passed 10/10 with network socket creation blocked and fictional demonstration data only. An initial runner setup failed during test discovery because sockets were blocked before the test-support modules were imported; the setup order was corrected and the final suite then passed. This was a runner-configuration failure, not a failed prototype test.
- AC-007 remained open at the 12 December cutoff, awaiting three bounded technical corrections. No outcome is inferred.

AC-006 did not test real sources, retrieval, cryptographic authenticity, production security, prompt injection, scale, latency, privacy, cost, or an AI answer’s truthfulness. Its test pass is a bounded implementation result only. [Related public context: Randstad Megacity Episode 004 appendix F; not AC test evidence](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/004/en/appendices/F-evidence-and-limitations.md); [Public AC-006 retrospective extract](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/research-reports/2026-volume-1/AC-006-results-public-extract.md).

## 8. Successful methods and failures

### Supported successful methods

- Define a narrow task and acceptance evidence before running it.
- Reuse an existing documented result when the environment has not materially changed; do not claim a reused test was rerun.
- Use isolated local testing for checks that do not require live data.
- Keep model, website API, GitHub Actions and subscription/credit categories separate.
- Check actual files or page state after an error message.
- Preserve exact approved content, identify language and source, and read saved/public results back.
- Record who confirmed a live result and what remains open.

The public-substack publication reference PUBLICATIE-RMC-004 illustrates the publication workflow: inventory existing texts, sections, appendices and approved banners; publish the approved language versions separately; preserve content and signatures; then read back the public pages and links. This is a successful task method, not a study proving general productivity gains.

### Documented failures and unresolved points

- The initial conclusion after the STRATO extraction error was wrong because files had been placed despite the error.
- SFTP preflight connections disconnected twice; the cause was not established and no successful automated transfer was shown.
- A stale stylesheet hid a saved CSS change; loaded asset version and dimensions had to be checked.
- Automated workflow runs initially had version, rollback, fixture and overlap problems; later two revised workflows passed.
- A test of concurrent database reservation was not performed in the available SQLite environment.
- Some browser routes and external service access were blocked. No causal conclusion about model capability follows from an access denial.
- A local browser runner initially failed before test execution; that failure was corrected and is not counted as a prototype-test failure.

These examples show why error messages, tool completion notices and model agreement cannot substitute for checking the resulting state and its evidence.

## 9. Human interventions, time, credits and costs

The records do not support aggregate counts of human interventions, repeated attempts, total task duration, AI credits, or total project cost. Appendix E records three main human actions in the local trial—download, install/open, and create/start an empty site—but not an exact click count or total installation time. Screenshots about 2.2 seconds apart are not total test duration. The Episode 004 browser observation is one 5.16-second event, not total work time. [Public: Episode 001 appendices D–F](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/tree/main/episodes/001/en/appendices); [Public research results; project-wide totals remain unavailable](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/RESEARCH-RESULTS.md).

Cost categories must remain separate:

| Category | Evidence in reviewed records | Limitation |
| --- | --- | --- |
| ChatGPT / Work subscription usage | No reliable task-level usage total | Do not infer use or savings from a percentage meter |
| Purchased ChatGPT credits | No verified task-level total in the research records reviewed | Unknown is not zero |
| Paid API | Episode 001 local trial and AC-004/AC-006 records report no paid API calls for those trials | This does not establish zero account-level resource use for all projects |
| GitHub Actions | Snapshot on 29 November: $6.64 of $12 included compute used; $5.36 remaining by subtraction; $0 billable at that snapshot | No exact workflow attribution and no guarantee of future zero costs |
| Local software cost | Episode 001 local Studio/Playwright trial reports €0 in new software costs | Existing subscriptions, hosting, and human time are not thereby free |
| Total annual project cost | Not established | No consolidated, verified year total |

The public research design sets targets of 50% fewer blockers and human interventions, 30% fewer AI credits per completed task if measurable, 75% less repeated work, evidence for completed tasks, and no additional recurring software costs. These are targets, not findings. The central statistics overview also states that no verified consolidated project-cost or credit total was found.

Substack audience figures are not used as outcome measures for collaboration quality. The existing JEEVES-STAT-001 and RESEARCH-VISIBILITY-001 records contain dated, source-specific snapshots and their caveats; do not combine overlapping periods or treat search traffic as proof of research quality.

## 10. Main findings

1. **Human authority is explicit in the operating model.** Barend makes final project and publication decisions; the named AI roles support research, coordination, technical work and recordkeeping. [Public project overview](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/README.md).
2. **Scoped verification can yield bounded technical success.** One local interface scenario passed its stated layout checks and two revised workflows passed [public Episode 001 appendices A and D–F](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/tree/main/episodes/001/en/appendices); the AC-006 synthetic offline suite passed 10/10 [related public context note; not AC-006 test evidence](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/004/en/appendices/F-evidence-and-limitations.md), with detailed results [Public AC-006 retrospective extract](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/research-reports/2026-volume-1/AC-006-results-public-extract.md).
3. **Successful tests do not establish broad impact.** The relevant cases lacked comparison groups, representative real-world samples, complete baseline measurement, or independent replication. [Public methodology; Episode 004 appendix F concerns a separate Randstad Megacity case](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/METHODOLOGY.md); [Public AC-004 retrospective extract](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/research-reports/2026-volume-1/AC-004-results-public-extract.md).
4. **Structured evidence handling performed correctly on the tested AC-004 fixture.** All classifications matched a fictional gold standard, but the control condition matched it equally well, so no additional benefit was demonstrated. [Related public context: Randstad Megacity Episode 004 appendix B; not AC experiment evidence](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/004/en/appendices/B-behavioural-analysis.md); [Public AC-004 retrospective extract](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/research-reports/2026-volume-1/AC-004-results-public-extract.md).
5. **Reliability and sycophancy are not quantified at organization level.** The report contains a synthetic benchmark and qualitative case descriptions, not an estimated real-world error or sycophancy rate. [Related public context: Randstad Megacity Episode 004 appendix B; not AC experiment evidence](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/004/en/appendices/B-behavioural-analysis.md); [Public AC-004 retrospective extract](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/research-reports/2026-volume-1/AC-004-results-public-extract.md).
6. **Observability is the largest measurement gap.** Aggregate time, intervention, repeat-work, credit and cost totals are unavailable. Percentage savings cannot be claimed. [Public measurement notes](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/004/en/appendices/E-measurements-and-costs.md); underlying project-wide totals are not available.
7. **Process learning is stronger than impact measurement at this stage.** Existing project records and the learning register contain reusable practices about preparation, source control, bounded retries, error-state verification, and honest reporting of missing evidence. [Public: research methodology](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/METHODOLOGY.md); [Public methodology and results](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/METHODOLOGY.md).

## 11. Limitations and uncertainty

- The evidence window is short and ends on 12 December 2026. The 2026 calendar year is unfinished.
- The case studies are heterogeneous. They cannot be combined into one performance metric.
- Some public evidence notes are retrospective extracts of private operational records; raw logs and complete interaction traces are not public.
- AC-004 used three variants from one provider family, synthetic cases, six sessions and a perfect-scoring control group. No independent provider replication or real-source test was done.
- AC-006 used fictional data and a small set of ten pre-specified tests; it was not an AI answer-quality evaluation or production audit.
- The human/tabletop experiment in AI Conscience was not conducted; no human reviewers participated.
- Exact task time, intervention counts, credit consumption and total cost remain unknown.
- The 5.16-second browser reading is one reported observation without a raw timing trace or independent repetition.
- The historical baseline is incomplete, and available counts do not establish comparable task complexity.
- Translations are AI-generated and self-reviewed; no independent native-speaker review is claimed.
- This report is a synthesis for review. It has not been independently audited, scientifically validated, or peer reviewed.

## 12. Practical recommendations

1. For each future experiment, preregister the question, task boundary, success criteria, evidence source and stop condition in the existing project file.
2. Record only measurements that can be observed: date, start/end when reliable, result, blocker, necessary human action, repeated work, source, resource category and who initiated an improvement.
3. Keep subscription usage, purchased credits, paid API, GitHub Actions and project costs separate. Preserve source, date and billing basis. Do not infer missing values.
4. After an error message, inspect the actual system state before declaring success or failure. Record contradictory evidence and correct earlier conclusions explicitly.
5. Reuse proven methods and results when circumstances have not changed. Record when evidence was reused rather than rerun.
6. For reliability work, use harder synthetic cases that avoid a ceiling effect, test opposite and borderline cases, keep a pre-registered gold key separate from model inputs, and report abstentions and uncertainty. Any real-source phase needs a separately approved scope and privacy review.
7. Retain human decision authority and editorial approval. Do not convert an AI role title, majority agreement, or successful fixture test into independent validation.
8. Keep the public research library’s source maps current and separate public extracts from private operational records.
9. Treat the current report and each future quarterly report as a versioned snapshot with a date cutoff and commit-specific citation.

## 13. Proposed 2027 follow-up

The existing agenda already schedules the first quarterly report as **AG-008 on 4 April 2027**. This report does not change that schedule or create a separate task.

For that report, use the quarterly structure below and compare only measures that have consistent definitions, time windows and denominators. A suitable first follow-up could evaluate whether the new logging discipline yields complete task-level records and whether a more challenging synthetic AI Conscience benchmark avoids AC-004’s ceiling effect. This is a proposed direction, not an approved new experiment. Do not claim improvement until the measurements and comparison are available.

## 14. Rights, candidate license and citation

### CC0 1.0 scope for this report

Barend has selected CC0 1.0 Universal as the intended reuse instrument for eligible original research documentation: reports, methods, results, appendices, and associated publication materials. If implemented for a file, CC0 is intended to allow copying, adaptation, distribution, and commercial use without a mandatory attribution condition. Bibliographic citation and credit to Barend as responsible human author remain strongly encouraged for traceability; they are not a condition of CC0 reuse, and reuse must not imply endorsement.

The CC0 1.0 dedication is published for the original research-documentation text in this Markdown report. It applies only to original expression and rights Barend or the project is authorized to release. It does not include third-party material, personal information, confidential or security-sensitive information, or material whose rights are not controlled. Internal raw registries are distinct from public research documentation and are not included in this public candidate; any later release requires a separate privacy and rights review.

The [CC0 1.0 legal code](https://creativecommons.org/publicdomain/zero/1.0/legalcode.en) provides the proposed dedication and fallback instrument. CC0 does not itself clear privacy, publicity, trademark, patent, or third-party rights.

### Existing CC BY 4.0 status for AC-004 and AC-006

The current public [rights and reuse statement](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/research-reports/2026-volume-1/RIGHTS-AND-REUSE.md) applies CC BY 4.0 only to the original text in the two named public extracts: [AC-004](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/research-reports/2026-volume-1/AC-004-results-public-extract.md) and [AC-006](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/research-reports/2026-volume-1/AC-006-results-public-extract.md). That declaration remains in effect for the two extracts. The separate CC0 dedication for this report does not replace or revoke the permissions already granted under CC BY 4.0.

No change is made here to the extracts' existing CC BY 4.0 terms. A future CC0 dedication for those extracts would be a separate decision and cannot erase permissions already granted under CC BY 4.0. Creative Commons describes its public licenses as irrevocable; retain a clear record of the earlier CC BY grant in any transition. See the [CC BY 4.0 legal code](https://creativecommons.org/licenses/by/4.0/legalcode.en).

### Exclusions and file-level application

The candidate does not cover the novels, paintings, images, banners, illustrations, photographs, software, logos, trademarks, third-party excerpts, or linked works unless separately cleared and specifically listed. Any implementation must identify exact paths and versions and clearly mark exclusions. No repository-wide license is inferred from public accessibility.

### Citation

For the public research library, use its [CITATION.cff](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/CITATION.cff) and GitHub’s “Cite this repository” control. For bibliographic traceability, cite Barend van Wieringen as the responsible human author and describe AI assistance in methods or acknowledgements, not as human authorship. If CC0 is later applied, this citation guidance is not an attribution condition.

Suggested citation after an approved public release:

van Wieringen, B. (2026). *The Harry & Bob Experiment — A Real-World Study of Human–AI Collaboration: Research Report 2026 — Volume 1* (interim report; evidence cutoff 12 December 2026). The Harry & Bob Experiment. Add the immutable release URL and access date after release.

Use an immutable release URL and the actual publication date in any final citation; no DOI is assigned in this candidate.

## 15. Sources and provenance

### Public research library

- [CITATION.cff and central research index](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public)
- [Methodology](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/METHODOLOGY.md)
- [Research results](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/RESEARCH-RESULTS.md)
- [Episode 001 — public source map](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/001/sources.md)
- Episode 001 appendices: [A — technical problems](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/001/en/appendices/A-technical-problems.md), [D — tools and costs](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/001/en/appendices/D-tools-costs.md), [E — practical trial](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/001/en/appendices/E-practical-trial.md), [F — research and measurement](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/001/en/appendices/F-research-and-measurement.md)
- [Episode 004 — bilingual appendices index A–G](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/004/README.md)
- [Episode 004 — public source notes](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/episodes/004/sources.md)
- Public articles: [Episode 001 — Substack link not verified](https://theharryandbobexperiment.substack.com/p/episode-001-a-password-for-the-password); [Episode 004, English — Substack link not verified](https://theharryandbobexperiment.substack.com/p/from-artificial-intelligence-to-artificial); [Episode 004, Dutch — Substack link not verified](https://theharryandbobexperiment.substack.com/p/van-kunstmatige-intelligentie-naar).

### Source provenance and independent checkability

This report was prepared using dated project records as well as the public sources above. To protect private operational material, the underlying internal files, raw AI-session outputs, preregistration, full synthetic stimuli, gold-key, and full test-run output are not included. The two linked source extracts below are retrospective, privacy-screened summaries prepared from project-held records. They are not raw records and have not been independently audited. The public [rights and reuse statement](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/research-reports/2026-volume-1/RIGHTS-AND-REUSE.md) applies CC BY 4.0 only to those two named extract files. This report has its separate [CC0 1.0 dedication](CC0-1.0.md).

- [Public AC-004 retrospective extract](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/research-reports/2026-volume-1/AC-004-results-public-extract.md)
- [Public AC-006 retrospective extract](https://github.com/bvwieringen-sketch/the-harry-and-bob-experiment-public/blob/main/research-reports/2026-volume-1/AC-006-results-public-extract.md)

Readers can inspect the public AC-004 and AC-006 extracts, the published methodology, and the Episode 001/004 materials directly. They cannot independently reproduce AC-004 from the source bundle or independently verify every AC-006 test outcome from raw output at this stage. Aggregate project time, intervention counts, credit use, and total costs remain unavailable; unavailable figures are not zero.

These sources support the report’s bounded claims; they do not establish that every historical record or project event was independently audited.

---

## Reusable quarterly report structure

Use one copy of this structure per quarter in the existing report workflow. State the actual evidence cutoff and do not close a quarter before its end.

1. **Title, report number, volume and status** — draft / approved; date prepared.
2. **Evidence period and actual cutoff** — first and last covered dates; list later events separately.
3. **Dutch summary and English abstract** — questions, method, strongest supported findings, limits.
4. **Research questions and scope** — what was included and excluded.
5. **Method and provenance** — dated primary records, retrospective summaries, hypotheses and missing data.
6. **Human responsibility and AI-supported roles** — identify decision owner; do not list AI roles as human authors.
7. **Project cases and technical experiments** — one subsection per experiment, with question, setup, version, data, result, denominator and status.
8. **Reliability, agreement and AI Conscience** — report disagreement, abstentions, counterevidence and calibration limits; do not treat consensus as truth.
9. **Successes, failures and interventions** — verify actual system state; count necessary human actions separately from clicks.
10. **Time, credits and costs** — separate subscription, purchased credits, API, CI, project expenses and human time; cite period and source; unknown is not zero.
11. **Results and recommendations** — distinguish observed outcomes from hypotheses and targets; avoid causal claims without a suitable comparison.
12. **Limitations, uncertainty and unresolved items** — include missing logs, incomplete periods and unperformed tests.
13. **Next-quarter questions** — refer to existing agenda items such as AG-008; do not create duplicate tasks.
14. **Rights, sources and citation** — link sources, record review, scope rights and cite releases.


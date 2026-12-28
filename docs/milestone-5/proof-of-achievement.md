# Milestone 5 proof of achievement

**Status:** SUBMITTED — AWAITING CATALYST REVIEW\
**Document type:** Public final-milestone evidence synthesis scaffold

This document is the dedicated Milestone 5 Proof of Achievement workspace. It complements [closeout.md](closeout.md): the close-out file remains the operational completion checklist and final gate, while this file is intended to become the concise reviewer-facing synthesis of verified Milestone 5 evidence.

Its presence is **not** evidence that Milestone 5 is complete. Do not change this document to a completed achievement statement until the cited evidence has been captured, independently verified, reconciled against [traceability.md](traceability.md), and the final [close-out gate](closeout.md#close-out-gate) has been satisfied.

The original scaffold source baseline was `4c968ce4fe93b3d7f2ff038ac6c9d67aa012076e`, tree `3045ab00430f04fd239adc1cfe584200899bcc44`. The **interim evidence checkpoint** assessed on 2 November 2026 is merged `main` `94f7c2a82c8320a88f17bbb7a75f88ec73c82e1c`, tree `e44630954836c9662f7db9c689878157ae27c495`, including documentation [PR #211](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/pull/211). This is not a final close-out source seal or evidence of completed Milestone 5 outcomes.

**Current checkpoint (2026-12-28; post-submission):** See [M5-EVD-013](evidence-register.md#m5-evd-013--catalyst-final-milestone-submission). Project 1300195 Milestone 5 PoA, with all four reviewer reports and PCV, was submitted at 13:26 UTC (portal minute precision); the operator-supplied receipt shows zero reviews submitted. SUBMITTED — AWAITING CATALYST REVIEW. Adoption/community/support thresholds are project-reported, not independently verified. Release 0.27.0 provenance and B1–B3 implementation remain verified within their documented scope. PR #236 merged at `6a72077da1010d46f9be763585a4eb41f38ecc14`, with post-merge CI [#52296458587](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/actions/runs/52296458587) SUCCESS; that exact snapshot is the submitted evidence anchor. Post-submission integration/seal and two handover findings remain open. No Catalyst approval or funding release is claimed.

## Evidence model and boundaries

Milestone 5 evidence is recorded in [evidence-register.md](evidence-register.md):

- `M5-FND-###` records planning, analysis, methodology, or implementation foundations that do not by themselves prove a contractual outcome.
- `M5-EVD-###` records executed evidence such as validated releases, submissions, measured adoption, community/support activity, post-launch work, handover review, or close-out submission.

This Proof of Achievement should link to the detailed evidence rather than reproduce private raw logs, credentials, analytics identifiers, support transcripts, infrastructure details, or user data. Public claims must remain bounded by what each evidence source actually measures.

A GitHub release counter is evidence of that counter, not automatically distinct human downloads. WordPress.org active-install values may be bucketed or rounded. For the site-traffic requirement, Cloudflare Web Analytics `Visits` is the selected source-defined metric for the fixed canonical URL/window; it must not be relabelled as deduplicated people/users. Event attendance and feedback counts must represent distinct humans. Causality between a post-launch adjustment and adoption/usability outcomes must not be overstated.

## 1. Release and distribution evidence

Final synthesis should record, with exact provenance:

- released plugin version/tag;
- final public source SHA/tree;
- installable package filename and SHA-256;
- build/package validation result;
- GitHub Release URL and publication timestamp;
- initial and final release-asset counter observations used for the Milestone 5 measurement window;
- actual WordPress.org submission date, requested/assigned slug, submission reference, reviewer state, and directory status;
- any reviewer-requested corrections and their exact implementation/release provenance.

Current verified foundations:

- [`M5-FND-001`](evidence-register.md#m5-fnd-001--milestone-5-delivery-scaffold) establishes the final-milestone planning/evidence scaffold.
- [`M5-FND-002`](evidence-register.md#m5-fnd-002--m5-01-release-readiness-analysis-and-owner-decisions) records M5-01 release-readiness analysis and owner decisions.
- [`M5-FND-003`](evidence-register.md#m5-fnd-003--m5-02-validated-release-architecture) records the validated M5-02 release architecture.

These foundation entries do not by themselves prove contractual outcomes. Executed release/distribution evidence includes [`M5-EVD-002`](evidence-register.md#m5-evd-002--formal-github-0250-release-publication), verifying the initial GitHub `0.25.0` tag/release and its exact source/package provenance. The current supported public release is [`0.27.0`](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/releases/tag/0.27.0), published on GitHub at `2026-11-06T20:59:14Z` and through WordPress.org SVN revision `3788784`. [`M5-EVD-009`](evidence-register.md#m5-evd-009--0270-publication-provenance-and-bounded-release-handover-review) records the exact source SHA `b22a7990f035e27ad80928d8786fc1fd14ea3077`, tree `3ddfec7a37dde265c2ce92765d0a3be8536b6c08`, GitHub package SHA-256 `06590341dabf00ef7023c65a9ffa731cb986fb1d9a49d46c0f45252b70b2e49b`, SVN publication, and 79/79 WordPress.org package payload comparison. It also records the bounded documentation review and its open findings. PR #235 merged provenance is recorded in M5-EVD-011; the terminal post-reconciliation `main` SHA/tree/evidence-register snapshot remains pending. Release publication does not establish distinct downloaders or the active-install threshold.

## 2. Adoption, marketing, and community evidence

Final synthesis should evaluate the contractual campaign/adoption outcomes using [adoption-and-metrics.md](adoption-and-metrics.md) and [marketing-and-community.md](marketing-and-community.md), including:

- targeted outreach across at least two relevant channels;
- at least 25 plugin downloads under the documented combined WordPress.org/GitHub methodology;
- at least 10 active installations under the strongest available privacy-safe measurement method;
- at least 250 unique visits to the canonical NMKR Connect plugin webpage;
- at least one community engagement event with at least 10 distinct attendees;
- campaign/event dates, channels/platforms, measurement windows, and limitations.

Evidence should distinguish measured platform values from inferred or estimated concepts and should preserve any measurement limitations explicitly.

Campaign execution began on two distinct public channels: X at `2026-10-05T17:28:48.194Z` (`M5-EVD-004`) and LinkedIn at `2026-10-05T17:56:12.806Z` (`M5-EVD-005`). The 2 November 2026 evidence reconciliation added [five newer public-post references (`M5-EVD-006`)](evidence-register.md#m5-evd-006--five-additional-public-campaign-posts-2-november-2026), [three reported direct messages only as an aggregate (`M5-EVD-007`)](evidence-register.md#m5-evd-007--targeted-private-outreach-aggregate-only-2-november-2026), and [two scheduled Google Meet demos plus intake/presenter materials (`M5-EVD-008`)](evidence-register.md#m5-evd-008--two-community-demo-sessions-scheduled-and-intake-assets-prepared). All three historical entries remain `CAPTURED`; later project-reported outcomes and missing independent corroboration are recorded in M5-EVD-010.

## 3. Support, user feedback, and post-launch enhancement evidence

Final synthesis should use [support-and-feedback.md](support-and-feedback.md) and [post-launch-enhancements.md](post-launch-enhancements.md) to record:

- initial post-launch support delivered to early adopters;
- actionable feedback from at least 5 distinct users;
- privacy-safe feedback themes and resulting prioritization decisions;
- the issue/decision trail connecting real feedback or observed usage to any selected early bug fix or minor adjustment;
- implementation, review, validation, and release provenance for a qualifying post-launch change;
- observed post-change results where evidence permits, without unsupported causal claims.

Synthetic tests, seeded accounts, internal team actions, or automated traffic must not be counted as real adopters, attendees, visitors, or independent feedback users.

## 4. Handover and final public source evidence

Final synthesis should link the bounded [handover.md](handover.md) review recorded in `M5-EVD-009`, preserve its open findings, and record:

- user documentation accuracy for the released package;
- developer/architecture documentation accuracy;
- release/build/package procedure;
- WordPress.org maintenance/SVN procedure once known through the actual workflow;
- dependency/static-check maintenance expectations;
- support and security-reporting routes;
- known release limitations;
- final public repository SHA/tree/tag/release.

The proof should not duplicate mature user/developer/security documents; it should index the final reviewed state and its verification evidence.

## 5. PCR, PCV, and Catalyst close-out evidence

Final synthesis should use [pcr-pcv.md](pcr-pcv.md) and the final evidence register to record:

- Project Completion Report (PCR) public/reviewer-accessible reference and submission timestamp;
- Project Close-out Video (PCV) public URL and submission timestamp;
- Catalyst submission/reference where available;
- reviewer-access check;
- exact Milestone 5 outcomes quoted in the PCR/PCV;
- any requirement that remained partially met, not met, or awaiting an external decision.

Catalyst submission is distinct from Catalyst reviewer approval. WordPress.org submission is distinct from directory approval/listing. This repository must not pre-claim either external decision.

## Requirement disposition

This table is the post-submission evidence disposition snapshot. PARTIALLY MET denotes the verified evidence qualification, not an assertion that the reported target was missed. [traceability.md](traceability.md) remains the canonical live requirement map until final reconciliation.

| ID | Current disposition | Evidence / next proof requirement |
| --- | --- | --- |
| `M5-REQ-001` | PARTIALLY MET | two-channel campaign actions recorded; independent post-content/channel analytics incomplete. `M5-EVD-004`–`007`, `M5-EVD-010` (captured) |
| `M5-REQ-002` | PARTIALLY MET | project reports >=25 eligible downloads; direct downloads excluded; independent final channel breakdown/dedup unavailable. `M5-EVD-001`–`003`, `M5-EVD-010` (captured) |
| `M5-REQ-003` | PARTIALLY MET | 16 distinct active installations reported 18 Dec, including outside WordPress.org; independent corroboration unavailable. `M5-EVD-001`, `M5-EVD-003`, `M5-EVD-010` (captured) |
| `M5-REQ-004` | PARTIALLY MET | 890 total and >=250 qualifying Visits reported; independent window/filter/export not corroborated; not unique people. `M5-EVD-003`, `M5-EVD-004`, `M5-EVD-010` (captured) |
| `M5-REQ-005` | PARTIALLY MET | 18 distinct participants reported including >=10 at one event; attendance/dedup/Q&A not independently verified. `M5-EVD-008`, `M5-EVD-010` (captured) |
| `M5-REQ-006` | PARTIALLY MET | six actionable distinct users reported; case-level qualification/mappings not independently verified. `M5-EVD-010` (captured); #216 qualitative intake only |
| `M5-REQ-007` | COMPLETE | consolidated reports prepared, with reported results and explicit methodological limitations; not independent verification of those outcomes. `M5-EVD-010` (captured report contents) |
| `M5-REQ-008` | COMPLETE | PCR submitted 2026-12-28 13:26 UTC per captured portal receipt; link-reader permission checked; approval pending. `M5-EVD-012`, `M5-EVD-013` (captured submission) |
| `M5-REQ-009` | AWAITING EXTERNAL | 3:44 YouTube PCV link submitted 2026-12-28 13:26 UTC per captured portal receipt; Unlisted and link-accessible; mode acceptance pending. `M5-EVD-012`, `M5-EVD-013` (captured submission) |
| `M5-REQ-010` | PARTIALLY MET | bounded release handover reviewed; FAQ uninstall wording and distinct security-reporting route remain open. `M5-EVD-009`, `M5-EVD-011` |
| `M5-REQ-011` | PARTIALLY MET | release provenance verified; submitted main anchor verified; post-submission integration/seal pending. `M5-EVD-009`, `M5-EVD-011` |
| `M5-REQ-012` | PARTIALLY MET | nine support recipients reported; case-level dated resolution records not independently verified. `M5-EVD-010` (captured) |
| `M5-REQ-013` | COMPLETE | WordPress.org approved and published `ROCSI Connector for NMKR` 0.25.0 under slug `rocsi-connector-for-nmkr`; see #111/#128. |
| `M5-REQ-014` | COMPLETE | B1–B3 selected and implemented following qualitative intake; B4 conditional, B5 deferred. `M5-EVD-011`, #216, PRs #221–223 |
| `M5-REQ-015` | COMPLETE | B1–B3 merged, validated within recorded scope, and distributed in 0.27.0. `M5-EVD-009`, `M5-EVD-011`, #224, PR #225 |
| `M5-REQ-016` | PARTIALLY MET | historical checkpoints and final reported results documented; final source exports not independently corroborated. `M5-EVD-001`–`006`, `M5-EVD-010` (captured) |
| `M5-REQ-017` | PARTIALLY MET | qualitative intake and B1–B3 selection traceable; individual feedback-to-decision mappings not independently corroborated. `M5-EVD-010` (captured), `M5-EVD-011` |
| `M5-REQ-018` | COMPLETE | reports describe bounded validation and limitations; no causal adoption improvement established. `M5-EVD-010` (captured report contents), `M5-EVD-011` |

At final reconciliation, replace lifecycle labels with the allowed final dispositions from [traceability.md](traceability.md): `COMPLETE`, `PARTIALLY MET`, `NOT MET`, `AWAITING EXTERNAL`, or justified `NOT APPLICABLE`.

## Final provenance

The submitted evidence anchor and capture of the submission receipt are recorded; terminal post-submission identifiers remain pending.

| Field | Value |
| --- | --- |
| Submitted `main` anchor | `6a72077da1010d46f9be763585a4eb41f38ecc14` (PR #236) |
| Final `main` SHA | TBD — post-submission integration pending |
| Submitted tree | `1b528947e87670b8acd77d844554b0484971ae82` |
| Final tree | TBD — post-submission integration pending |
| Released plugin version/tag | 0.27.0 ([tag](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/tree/0.27.0)) |
| Installable package / SHA-256 | GitHub ZIP `06590341dabf00ef7023c65a9ffa731cb986fb1d9a49d46c0f45252b70b2e49b`; M5-EVD-009 |
| GitHub Release | [0.27.0](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/releases/tag/0.27.0) |
| WordPress.org slug/status | `rocsi-connector-for-nmkr`; stable 0.27.0, SVN r3788784 |
| Submitted evidence-register commit | `6a72077da1010d46f9be763585a4eb41f38ecc14` |
| Final evidence-register commit | TBD — post-submission integration pending |
| PCR reference | [Submitted reviewer PCR](https://docs.google.com/document/d/1v8nzFpE9YVfNrSfW5xRp2LV6hbDOMJw3XYwMV7eHy8E/edit); submitted 2026-12-28 13:26 UTC (captured receipt) |
| PCV URL | [Submitted PCV](https://youtu.be/jVQOlkREmw0); Unlisted, link-accessible; submitted 2026-12-28 13:26 UTC (captured receipt) |
| Catalyst submission/reference | [Catalyst Milestone 5](https://milestones.projectcatalyst.io/projects/1300195/milestones/5) — 2026-12-28 13:26 UTC (minute precision); captured receipt; awaiting reviewer decision |

## Achievement statement

**Submitted evidence synthesis available:** see M5-EVD-010–013. The PoA was submitted on 28 December 2026 at 13:26 UTC; external acceptance, the post-submission main seal, and remaining evidence qualifications are not resolved.

When M5-10 is reached, replace this placeholder with a concise evidence-backed statement that:

1. identifies the exact final public source/release provenance;
2. summarizes the verified release/submission, adoption, community, support, feedback, enhancement, handover, PCR, and PCV outcomes;
3. cites the relevant `M5-EVD-*` records;
4. states every unmet, partially met, or externally pending requirement plainly; and
5. distinguishes project-side completion evidence from WordPress.org or Catalyst external approval.

## Finalization gate

This document may be promoted from `NOT READY` to a final Proof of Achievement only after:

1. every prerequisite `M5-REQ-*` row has been reconciled in [traceability.md](traceability.md);
2. every cited `M5-EVD-*` record is `VERIFIED` in [evidence-register.md](evidence-register.md);
3. final source/release/package provenance has been independently checked;
4. adoption/community/support measurements and their limitations have been reconciled;
5. the final handover review is complete;
6. PCR and PCV submission references are verified; and
7. [closeout.md](closeout.md) preserves the same final dispositions, limitations, external states, and provenance.

The Proof of Achievement and close-out checklist must agree, but they serve different purposes: **this file is the reviewer-facing evidence synthesis; [closeout.md](closeout.md) is the operational completion control record.**

# Milestone 5 evidence register

**Status:** SUBMITTED — AWAITING CATALYST REVIEW\
**Document type:** Evidence schema and canonical index

Add evidence entries only after an actual event, measurement, review, submission, support interaction, release, validation, or other qualifying activity occurs. Planning and implementation foundations may be recorded, but they do not by themselves prove a contractual outcome.

## Evidence namespace

Use stable IDs:

- `M5-FND-###` — analysis, planning, methodology, or implementation foundations that do not by themselves prove a contractual outcome;
- `M5-EVD-###` — executed evidence, observed metrics, submissions, support/community activity, validated releases, or completed bounded assessments.

Do not recycle IDs. If an entry becomes obsolete, mark it `SUPERSEDED` and link the successor.

## Entry schema

Each evidence record should include:

| Field | Meaning |
| --- | --- |
| Evidence ID | Stable `M5-FND-*` or `M5-EVD-*` identifier |
| Requirement(s) | `M5-REQ-*` rows supported |
| Work package | Package that produced or consumed the evidence |
| Description | What actually happened/was observed |
| Source/platform | GitHub, WordPress.org, site analytics, event platform, support channel, Catalyst, private DEV, etc. |
| Captured UTC | Time evidence was captured |
| Relevant SHA/version | Exact repository/release/runtime identity where applicable |
| Public/private class | What may be published and what corroboration remains private |
| Public reference | Public URL/file/PR/commit/report when available |
| Private corroboration | `YES`, `NO`, or `NOT NEEDED`; never include secrets/private paths |
| Status | `PLANNED`, `CAPTURED`, `VERIFIED`, `SUPERSEDED`, or `REJECTED` |
| Limitations/non-claims | Measurement, scope, causality, privacy, or external-status limitations |

## Foundation entries

### M5-FND-001 — Milestone 5 delivery scaffold

- **Requirements:** all, as planning/traceability only
- **Work package:** pre-M5-01 scaffold
- **Description:** establishes the living delivery plan, requirement matrix, evidence schema, domain workspaces, risk/decision log, and close-out gates.
- **Source/platform:** public GitHub repository
- **Captured UTC:** 2026-09-02
- **Relevant SHA/version:** PR #105 merge `2c746d39b0b785e12e0d6898b2805859915dee36`; tree `884f3c5b7034048878214536728c99a15a42962e`
- **Public/private class:** public
- **Public reference:** PR #105 and `docs/milestone-5/`
- **Private corroboration:** NOT NEEDED
- **Status:** VERIFIED
- **Limitations/non-claims:** planning foundation only; proves no adoption, submission, support, post-launch adjustment, or Catalyst completion outcome.

### M5-FND-002 — M5-01 release-readiness analysis and owner decisions

- **Requirements:** `M5-REQ-010`, `M5-REQ-011`, `M5-REQ-013` as release-planning foundations only
- **Work package:** M5-01
- **Description:** records the WordPress.org/release-readiness analysis and owner decisions covering free shortcode availability, Freemius removal, MIT licensing, analytics defaults/privacy direction, uninstall cleanup, release version, and the deferred name/slug gate.
- **Source/platform:** public GitHub issue #107
- **Captured UTC:** 2026-09-02
- **Relevant SHA/version:** analysis baseline `283ccb82a57bdce06d2fc3256caa6d03caa72583`; tree `9d2bf30c729253b6a8fbc70c5d7b76fe77c27285`
- **Public/private class:** public
- **Public reference:** issue #107
- **Private corroboration:** NOT NEEDED
- **Status:** VERIFIED
- **Limitations/non-claims:** analysis and decision evidence only; no WordPress.org submission, acceptance, release validation, or runtime validation claim.

### M5-FND-003 — M5-02 validated release architecture

- **Requirements:** `M5-REQ-010`, `M5-REQ-011`, `M5-REQ-013` as implementation foundations only
- **Work package:** M5-02
- **Description:** records the reviewed and merged implementation of the free release architecture, dependency removal, privacy/lifecycle changes, metadata, and package tooling, together with its sanitized validation result.
- **Source/platform:** public GitHub issue #108, PR #109, and private DEV validation
- **Captured UTC:** 2026-09-03
- **Relevant SHA/version:** reviewed PR #109 head `f40073d9888ef8b2c4b82bf67f352ff57a1c5d09`; merged main `3712406c38f801fa81a30782991a34e4a028b902`; shared tree `da32cd2b9c6ab41c53526992506d7bd9555d583e`
- **Public/private class:** public
- **Public reference:** issue #108 and PR #109
- **Private corroboration:** YES
- **Status:** VERIFIED
- **Limitations/non-claims:** exact-head and post-merge DEV validation and focused release/package checks passed without real NMKR synchronization. Package execution was not repeated on DEV because that VM lacked the `zip` command. This foundation establishes M5-02 completion only; final release publication, name/slug selection, WordPress.org submission, and directory acceptance remain pending under M5-03.

## Executed evidence entries

### M5-EVD-001 — synchronized pre-campaign adoption baseline

- **Requirements:** `M5-REQ-002`, `M5-REQ-003`, `M5-REQ-004`, `M5-REQ-016`
- **Work package:** M5-04
- **Description:** synchronized T0 baseline. Cloudflare showed **10 Visits / 11 Page views** for the canonical filtered page. WordPress.org reported **42** cumulative downloads and the public active-install bucket **Fewer than 10**. GitHub Releases was empty, so no installable GitHub Release asset existed at T0.
- **Source/platform:** Cloudflare Web Analytics; WordPress.org Plugins API/public directory; GitHub Releases API/repository
- **Captured UTC:** `2026-09-27T05:21:31Z` (Europe/Bucharest `2026-09-27 08:21:31`, UTC+03:00)
- **Relevant SHA/version:** website `3671f1bd24646385b316fa84ab621b8e53356e8a`; plugin main `f14d53dd80405c8a1062dabafdb7b7cee56d7f2f`; WordPress.org `0.25.0`; SVN r`3708672`
- **Public/private class:** public aggregate values and methodology; authenticated Cloudflare screenshot retained separately as corroboration
- **Public reference:** canonical landing page, WordPress.org plugin page, GitHub repository, issue #163, and website Phase 6 issue #11
- **Private corroboration:** YES
- **Status:** VERIFIED
- **Limitations/non-claims:** Cloudflare `Visits` are not deduplicated people. Filters were Site `rocsi.eu`, Exclude bots `Yes`, Host `connector-for-nmkr.rocsi.eu`, Path `/`, with dashboard window `Last 24 hours (GMT+3)`. That is a rolling pre-campaign snapshot, not a cumulative counter. WordPress.org `downloaded=42` is cumulative and not a distinct-human count. Active installs are publicly bucketed as `Fewer than 10`; do not infer an exact count. GitHub asset baseline is not applicable because no Release asset existed. Pre-baseline verification traffic is excluded from campaign growth claims.

### M5-EVD-002 — formal GitHub 0.25.0 release publication

- **Requirements:** `M5-REQ-002`, `M5-REQ-011`, `M5-REQ-016`
- **Work package:** M5 pre-launch distribution provenance / issue #188
- **Description:** formal GitHub Release `0.25.0` was published for the already-public WordPress.org stable version. The tag resolves exactly to the approved source commit. The installable asset and checksum asset were published, and their initial GitHub download counters were captured at zero.
- **Source/platform:** GitHub Release/tag/assets API and public repository
- **Captured UTC:** `2026-10-05T13:47:12Z`
- **Relevant SHA/version:** tag `0.25.0` -> commit `5b12e674e6312170cae132f40c710e97fe29dfdf`; tree `941b7f21ecd67a22a0ae84f90cc700fb88cbceb3`; installable asset SHA-256 `d0f80324736a4e91b21bb512e22ee03c249c2b730076a35bafa29a70daf36ef6`
- **Public/private class:** public
- **Public reference:** https://github.com/ROCSI-eu/WordPress-NMKR-Connect/releases/tag/0.25.0 and issue #188
- **Private corroboration:** NOT NEEDED
- **Status:** VERIFIED
- **Limitations/non-claims:** this release was created after the sealed M5 T0 checkpoint, where no GitHub Release asset existed. Initial `download_count=0` is a platform counter baseline, not a human-adopter count. The GitHub asset is the public WordPress.org-generated versioned ZIP whose extracted payload was independently verified identical to a package built from the exact approved source SHA; its archive hash remains distinct from the historical reviewer-submission ZIP hash. This evidence does not by itself establish a new synchronized Cloudflare/WordPress.org/GitHub adoption checkpoint or complete the campaign download requirement.

### M5-EVD-003 — synchronized pre-campaign adoption checkpoint

- **Requirements:** `M5-REQ-002`, `M5-REQ-003`, `M5-REQ-004`, `M5-REQ-016`
- **Work package:** M5 pre-launch measurement / issue #188
- **Description:** captured Cloudflare Web Analytics, WordPress.org, and GitHub release-asset counters in one bounded pre-campaign checkpoint after publication of the formal GitHub `0.25.0` Release and before any M5-05 campaign action.
- **Source/platform:** Cloudflare Web Analytics authenticated dashboard; WordPress.org Plugins API/public listing; GitHub Release API/public repository
- **Captured UTC:** checkpoint window `2026-10-05T16:59:31Z` to `2026-10-05T17:00:11Z`
- **Relevant SHA/version:** plugin `0.25.0`; GitHub Release/tag `0.25.0`; exact released source remains `5b12e674e6312170cae132f40c710e97fe29dfdf`
- **Observed values:** Cloudflare `9 Visits / 9 Page views` for `Last 24 hours (GMT+3)` with Site=`rocsi.eu`, Exclude bots=`Yes`, Host=`connector-for-nmkr.rocsi.eu`, Path=`/`; WordPress.org cumulative downloads `77`; public active-install bucket `Fewer than 10`; GitHub installable asset `download_count=0`; GitHub checksum asset `download_count=0`.
- **Public/private class:** public aggregate values / private authenticated-dashboard corroboration
- **Public reference:** issue #188 and maintained Milestone 5 measurement documents; GitHub Release https://github.com/ROCSI-eu/WordPress-NMKR-Connect/releases/tag/0.25.0
- **Private corroboration:** YES — authenticated Cloudflare screenshot retained outside the public repository
- **Status:** VERIFIED
- **Limitations/non-claims:** Cloudflare values are a rolling 24-hour dashboard snapshot and are not subtracted from T0 to derive campaign visits. WordPress.org `77` is a cumulative platform download counter, not distinct human downloaders. The numerical increase from T0 (`42`) to T1 (`77`) occurred before the targeted M5-05 campaign and is not attributed to that campaign. WordPress.org's API `active_installs=0` field is not interpreted as precise zero because the public directory exposes the bucket `Fewer than 10`. GitHub asset counters measure asset downloads, not distinct people. Campaign measurement begins only when the first M5-05 campaign action UTC is recorded; if launch is materially delayed, recapture a fresh synchronized checkpoint.


### M5-EVD-004 — first targeted M5-05 campaign action

- **Requirements:** `M5-REQ-001`
- **Work package:** M5-05 / issue #164
- **Description:** first real targeted Milestone 5 campaign action was published from `@NMKRConnect` on X. The post addresses NMKR Studio users who use WordPress, identifies public plugin version `0.25.0`, links the official WordPress.org install route and canonical documentation site, and invites genuine user feedback. Its publication UTC establishes the M5-05 campaign launch boundary.
- **Source/platform:** X public post / `@NMKRConnect`
- **Captured UTC:** publication boundary `2026-10-05T17:28:48.194Z`
- **Relevant SHA/version:** public plugin `0.25.0`; released source `5b12e674e6312170cae132f40c710e97fe29dfdf`; synchronized pre-campaign checkpoint `M5-EVD-003` preceded launch
- **Public/private class:** public
- **Public reference:** https://x.com/NMKRConnect/status/2107161092187365609
- **Private corroboration:** NOT NEEDED for the public post reference; any authenticated platform analytics captured later remain separately bounded
- **Status:** CAPTURED
- **Limitations/non-claims:** this is one targeted channel action, so the >=2-channel requirement is not yet satisfied. Publication itself proves no download, installation, visit, attendee, or feedback count and establishes no causal impact. The post invites feedback but does not count as feedback received. No pre-campaign WordPress.org activity is attributed to the campaign. The exact UTC is derived from the public X status ID `2107161092187365609`; independent content/analytics verification can promote this record from `CAPTURED` to `VERIFIED` without changing the launch boundary.


### M5-EVD-005 — second targeted M5-05 campaign action

- **Requirements:** `M5-REQ-001`
- **Work package:** M5-05 / issue #164
- **Description:** second targeted Milestone 5 campaign action was published from the ROCSI LinkedIn company page. The post targets WordPress users working with NMKR Studio, identifies public plugin version `0.25.0`, links the open-source repository, official WordPress.org install route, and canonical documentation site, and requests concrete feedback about setup friction, synchronization behaviour, documentation gaps, and missing use cases.
- **Source/platform:** LinkedIn public company-page post
- **Captured UTC:** publication boundary `2026-10-05T17:56:12.806Z`
- **Relevant SHA/version:** public plugin `0.25.0`; released source `5b12e674e6312170cae132f40c710e97fe29dfdf`; campaign launch remains `M5-EVD-004`
- **Public/private class:** public
- **Public reference:** https://www.linkedin.com/feed/update/urn:li:activity:7512933679732527104
- **Private corroboration:** NOT NEEDED for the public post reference; authenticated LinkedIn analytics, if captured later, remain separately bounded
- **Status:** CAPTURED
- **Limitations/non-claims:** X and LinkedIn now provide two distinct targeted public channels, but this record does not by itself complete all M5-05 acceptance criteria because platform analytics, the community event, attendance, feedback, and campaign-period adoption measurements remain outstanding. Publication proves no visit, download, installation, attendee, or feedback count. The feedback request does not count as feedback received. The UTC is derived from LinkedIn activity ID `7512933679732527104`; independent platform/content verification can promote this record from `CAPTURED` to `VERIFIED` without changing the recorded publication boundary.

### M5-EVD-006 — five additional public campaign posts, 2 November 2026

- **Requirements:** `M5-REQ-001`
- **Work package:** M5-05 / issue #164
- **Description:** five additional public campaign/community-demo posts were reported from two LinkedIn accounts and three X accounts, following the existing October two-channel launch. This is a grouped record of five distinct public post references, not five new platforms or five engaged users.
- **Source/platform:** public X status URLs and LinkedIn company/personal activity URLs; cross-conversation execution handoff
- **Captured UTC:** reported/captured 2026-11-02. Identifier-derived publication times: LinkedIn ROCSI company `15:19:54.950Z`, LinkedIn personal `15:21:58.675Z`, X `@NMKRConnect` `15:26:39.303Z`, X `@ROCSI_eu` `15:29:34.090Z`, X `@MihaiROCSI` `15:39:36.493Z`. Timestamp derivation from platform IDs is not independent post-content verification.
- **Relevant SHA/version:** current supported plugin `0.26.0` as recorded by issue #164 and release gate #200; historical campaign launch and baseline are unchanged.
- **Public/private class:** public posts and URL references
- **Public reference:** https://www.linkedin.com/feed/update/urn:li:share:7523041206390554627/ ; https://www.linkedin.com/feed/update/urn:li:activity:7523041725330780160/ ; https://x.com/NMKRConnect/status/2117277212827402303 ; https://x.com/ROCSI_eu/status/2117277945936888304 ; https://x.com/MihaiROCSI/status/2117280472598302723
- **Private corroboration:** NOT NEEDED for URLs; independently captured public post contents/platform analytics remain pending
- **Status:** CAPTURED
- **Limitations/non-claims:** public URL/id and execution-report evidence only. Independent external reads of post contents were unavailable at this reconciliation checkpoint. Reach, click-throughs, signups, installs, actual attendance, feedback and causal effects are not established; target metrics must be measured separately. These are not additional distinct platform channels beyond X and LinkedIn.

### M5-EVD-007 — targeted private outreach (aggregate only), 2 November 2026

- **Requirements:** `M5-REQ-001`
- **Work package:** M5-05 / issue #164
- **Description:** three individual targeted X direct messages were reported as sent in the separate M5-05 execution discussion. This is a private outreach-action report, not a response/feedback result.
- **Source/platform:** X private messaging; project operator's execution report
- **Captured UTC:** 2026-11-02 (exact individual send times not preserved in this public evidence)
- **Relevant SHA/version:** plugin `0.26.0` campaign baseline; no runtime/source change
- **Public/private class:** public-safe aggregate count only; recipients, message bodies and any authenticated send proof remain private
- **Public reference:** issue #164 / this evidence entry; no public direct-message URL
- **Private corroboration:** YES — any message-level records must remain privately controlled; independent send-proof audit pending
- **Status:** CAPTURED
- **Limitations/non-claims:** reported sent count is not independently verified delivery, reading, reply or engagement. No names, handles, private text, contact details or recipient mappings are published. Three messages are not three detailed feedback users, support cases, event registrations or attendees.

### M5-EVD-008 — two community demo sessions scheduled and intake assets prepared

- **Requirements:** `M5-REQ-005` as scheduling foundation only; `M5-REQ-006` as an intake-readiness foundation only
- **Work package:** M5-05 / issue #164; later intake under #165
- **Description:** two real Google Calendar/Meet sessions were created: Europe/Americas on 10 November 2026, `16:00–16:45Z` (18:00 Romania); Europe/Asia-Pacific on 12 November 2026, `08:00–08:45Z` (10:00 Romania). A registration form and responses spreadsheet, a community/product-feedback form and responses spreadsheet, a presenter slide deck and a presenter cue sheet were created in a separate restricted ROCSI Drive folder. Calendar event metadata and Drive files were directly checked during the 2 November reconciliation.
- **Source/platform:** ROCSI-connected Google Calendar and Google Drive (private event operations workspace)
- **Captured UTC:** 2026-11-02 (read-back checkpoint; event dates/times as above)
- **Relevant SHA/version:** public plugin `0.26.0` as campaign handoff baseline; event-demo deployment not validated by this record
- **Public/private class:** public-safe dates, session descriptions, aggregate form observation; registration records, event links, participant identities, private responses and workspace access stay private
- **Public reference:** issue #164 and this sanitized readiness record; no private Calendar or Drive URL included
- **Private corroboration:** YES — ROCSI Calendar/Drive metadata and response sheets
- **Status:** CAPTURED
- **Limitations/non-claims:** evidence of scheduling/assets only, not proof of events conducted, any actual attendance, detailed feedback, user adoption, or successful demo operation. Read-only response-sheet check on 2026-11-02 found zero nonempty registration response rows and zero feedback response rows at that moment (not a blanket statement about all channels). The two sessions must be measured for distinct actual human attendance, deduplicated across sessions. The feedback target requires five distinct actionable users, not forms created or invitations sent.

### M5-EVD-009 — 0.27.0 publication provenance and bounded release handover review

- **Requirements:** `M5-REQ-010`, `M5-REQ-011`; corroborates the published release state for `M5-REQ-013` without changing its historical completion record.
- **Work package:** M5-08
- **Description:** On 2026-12-28, performed a bounded read-only review of the public user/developer/maintenance documentation against the actual public `0.27.0` release and reconciled the release's exact GitHub, WordPress.org, package, and CI provenance. Reviewed the repository README, user guide, FAQ, troubleshooting guide, developer guide, validation policy, versioning policy, deployment policy, WordPress.org release checklist, release metadata, package/static/dependency scripts, and exact-release GitHub Actions checks. The review confirmed the published GitHub tag/release and WordPress.org SVN/API/directory distribution; 79 package payload files matched byte-for-byte between the validated GitHub package and WordPress.org-generated ZIP.
- **Source/platform:** public GitHub repository, GitHub Release/tag/Actions, WordPress.org SVN and public Plugins API/directory/download.
- **Captured UTC:** `2026-12-28T10:58:07Z`
- **Relevant SHA/version:** review baseline `main` `6f50ed70b6e8c670479254cac6f64bf8c36177d1`, tree `f7b7724736af974a92b9cc34e7a69b92f7d4cd93`; release tag `0.27.0` -> `b22a7990f035e27ad80928d8786fc1fd14ea3077`, tree `3ddfec7a37dde265c2ce92765d0a3be8536b6c08`; GitHub ZIP SHA-256 `06590341dabf00ef7023c65a9ffa731cb986fb1d9a49d46c0f45252b70b2e49b`; WordPress.org SVN revision `3788784`.
- **Public/private class:** public provenance and sanitized acceptance summary; private operational backups, credentials, raw logs, and private environment details are excluded.
- **Public reference:** [GitHub Release 0.27.0](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/releases/tag/0.27.0); [tag](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/tree/0.27.0); [publication receipt, issue #224](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/issues/224); [release preparation/acceptance PR #225](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/pull/225); [exact-release Phase 4 CI run #42146425753](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/actions/runs/42146425753); [WordPress.org plugin directory](https://wordpress.org/plugins/rocsi-connector-for-nmkr/).
- **Private corroboration:** YES — the public issue records sanitized STAGING acceptance; private backups and environment evidence remain outside Git.
- **Status:** VERIFIED
- **Limitations/non-claims:** exact-release CI reports Public-safe checks, Dependency audits, and Synthetic security rendering as SUCCESS. The dependency audit script runs `npm audit` and `composer validate --strict`; Composer audit is intentionally skipped because `composer.lock` contains zero packages and the runtime has no Composer package dependency. STAGING upgrade `0.25.0 → 0.27.0` passed, but populated NFT browser acceptance was established on DEV, not STAGING. No Production/customer-site deployment or real NMKR synchronization is claimed. This record does not establish campaign-period downloads, active installations, webpage visits, event attendance, distinct-user feedback, early-adopter support, post-launch impact, PCR/PCV Catalyst submission, or Catalyst approval. The bounded handover review identified an uninstall-wording discrepancy between the FAQ and user guide and found no distinct security-reporting route in the reviewed public documentation; both remain open follow-ups. This is not a full M5-08 adoption close-out or final post-merge `main` provenance seal.

### M5-EVD-010 — Reviewer reports and project-reported results

- **Requirements:** M5-REQ-001–008, 012, 014, 016–018; reported outcome and report preparation only.
- **Work package:** M5-05–M5-09
- **Source/platform:** four Google Drive reviewer reports, reviewed 2026-12-28; project-reported aggregate data.
- **Captured UTC:** 2026-12-28 (readback date; reported metrics dated separately).
- **Relevant SHA/version:** public stable 0.27.0; historical T0/T1 retained.
- **Public/private class:** aggregate and link-accessible reports only; no private case or participant records.
- **Public reference:** the report links and dated qualifications in the pre-submission reconciliation below.
- **Private corroboration:** NO — underlying final metric, attendance and individual support/feedback records were not independently checked in this reconciliation.
- **Status:** CAPTURED — report contents and permissions read back; underlying reported outcomes not independently verified.
- **Limitations/non-claims:** see detailed source/measurement limitations below; no synthetic counts or unsupported causality.

### M5-EVD-011 — Released B1–B3 and merged bounded handover review

- **Requirements:** M5-REQ-010, 011, 014, 015, 017, 018 (bounded implementation/decision evidence only).
- **Work package:** M5-07, M5-08
- **Source/platform:** GitHub merged PRs #221–223, #225 and #235, issues #216 and #224; M5-EVD-009.
- **Captured UTC:** 2026-12-28
- **Relevant SHA/version:** released 0.27.0 as in M5-EVD-009; main and PR #235 exact refs below.
- **Public/private class:** public source and sanitized acceptance.
- **Public reference:** PR and CI links in pre-submission reconciliation below.
- **Private corroboration:** YES — previously recorded DEV acceptance and bounded STAGING acceptance; not rerun here.
- **Status:** VERIFIED — merged change/release provenance and bounded previously recorded validation; no claim that aggregate feedback is independently verified.
- **Limitations/non-claims:** no causality, no new deployment/release, and no completion claim for two open handover findings.

### M5-EVD-012 — PCV link accessibility and report preparation

- **Requirements:** M5-REQ-008, 009 (preparation/access only)
- **Work package:** M5-09
- **Source/platform:** Google Drive permission metadata and unauthenticated YouTube watch page.
- **Captured UTC:** 2026-12-28
- **Relevant SHA/version:** not applicable to video access.
- **Public/private class:** link-accessible reviewer materials.
- **Public reference:** report and PCV references below.
- **Private corroboration:** NOT NEEDED for metadata/accessibility observation.
- **Status:** VERIFIED — link accessibility and metadata only.
- **Limitations/non-claims:** video Unlisted (not discoverable Public); Catalyst acceptance of this mode and actual submission/receipt remain unverified. No full audiovisual claim review performed in this check.

## Pre-submission reconciliation — 2026-12-28

The four reviewer reports ([Document 1](https://docs.google.com/document/d/1cXq2QnAtBF-JvBZTlSNMt0wdnbQFSqeVmciMnuPRBZ0/edit), [Document 2](https://docs.google.com/document/d/1ih8xmmNttN7J-tr3uiTpkUGqFmdP9rS8Ah5WckqP3eI/edit), [Document 3](https://docs.google.com/document/d/1EzOGY8yRStVl-rpbA8c3_ikSeAQrPfvfoRpHXLl3Ots/edit), [Document 4](https://docs.google.com/document/d/1v8nzFpE9YVfNrSfW5xRp2LV6hbDOMJw3XYwMV7eHy8E/edit)) were read back on 2026-12-28. Drive permission metadata shows anyone-with-link reader access for each report. They contain the same PCV URL and planned reporting/submission date of 2026-12-30; no submission receipt exists in the reviewed record. The [PCV](https://youtu.be/jVQOlkREmw0) page was accessible without authentication, titled “ROCSI Connector for NMKR — Project Catalyst Fund 13 | Project Close-Out”, duration 3:44, visibility **Unlisted**. This verifies link accessibility and metadata, not every video claim or Catalyst acceptance of the visibility mode.

The reports state that the contractual thresholds were reached on the basis of project-reported outcomes. These results remain **reported, not independently verified**; this is not evidence of failure to achieve them. Preserve the historical T0/T1, campaign and release checkpoints without overwriting them or treating reported results as independent platform measurements. The public stable release remains 0.27.0; no new publication, deployment or release is needed for this reconciliation.

- Campaign: X and LinkedIn launch records and additional captured actions (`M5-EVD-004`–`008`); remaining independent post-content, channel analytics and attendance records are unavailable in the reviewed package.
- Adoption: reported at least 25 eligible combined WordPress.org/GitHub downloads (direct downloads excluded); more than 100 across all channels is supplementary. 16 distinct active installations reported on 18 December, including installations outside the WordPress.org counter. Reported 890 total visits and at least 250 qualifying Cloudflare Web Analytics Visits; not deduplicated people. Final channel breakdown/deduplication and analytics window/filter/export not independently corroborated. Historical 18 December GitHub asset counts for 0.25/0.26/0.27 are 0/0/1, not a count of unique users.
- Community/support: reported 18 distinct participants including at least 10 at one event, six distinct actionable feedback users and nine support recipients. No independently checked attendance session records, deduplication, Q&A record, case-level resolution dates or individual mappings. Reported results dated 12 December except active installs above. Do not invent opaque case IDs for unverified cases.
- Enhancement: qualitative intake #216 is not itself a qualifying detailed-user count; B1–B3 were merged in [#221](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/pull/221), [#222](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/pull/222), [#223](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/pull/223) and released in 0.27.0 (#224, #225). DEV populated shortcode acceptance 10/10; STAGING empty-state upgrade acceptance, not populated acceptance. B4 conditional / B5 deferred. No causal adoption impact established.
- Release and documentation: [PR #235](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/pull/235) merged reviewed head `398acaaa6082b5478d83c4a59ef8da5f2e9658c5`; pre-reconciliation main `638c0344c6985dbcb74fd450a2452149f690b467`, tree `8df081102230f4cd402699a95ed10e6ffd0fbbcf`. CI [#52280959121](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/actions/runs/52280959121) and [#52293073698](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/actions/runs/52293073698) succeeded. `M5-EVD-009` remains bounded; FAQ uninstall wording and distinct private security-reporting route remain open. No new runtime or public distribution claims.

**Issue disposition:** #164 and #165 remain open with reported outcomes and missing independent source corroboration documented; #166 remains open pending final main/evidence seal and bounded handover findings; #167 remains open pending actual Catalyst submission and acceptance-gate reconciliation. Independent PR #226 (runtime uninstall fix) and PR #234 (operational policies) are out of scope and unchanged. No issue is automatically closed. A new review/merge checkpoint must be distinguished from the released-source SHA. The terminal reconciliation commit and submission receipt must be captured after they actually exist.


## Post-submission reconciliation — 2026-12-28

### M5-EVD-013 — Catalyst final milestone submission

- **Requirements:** M5-REQ-008, 009 (actual submission action; not external approval).
- **Work package:** M5-09, M5-10.
- **Source/platform:** operator-supplied screenshots of the Catalyst portal after submission, showing “Proof of Achievement created.”, the submitted content, “0 reviews submitted. Waiting for all reviewers to complete their task.” and “Submitted at: December 28, 2026 at 1:26 PM UTC”. No direct authenticated portal read was performed by the agent.
- **Captured UTC:** 2026-12-28 13:26 UTC (portal minute precision; seconds not asserted).
- **Relevant SHA/version:** submitted PoA links pin the evidence register and traceability to merged main `6a72077da1010d46f9be763585a4eb41f38ecc14`, tree `1b528947e87670b8acd77d844554b0484971ae82` (PR #236; terminal main CI [#52296458587](https://github.com/ROCSI-eu/WordPress-NMKR-Connect/actions/runs/52296458587) SUCCESS). Public release remains 0.27.0; this is a documentation anchor, not released code.
- **Public/private class:** aggregate submission facts and public/link-accessible references only; original portal screenshots and PDF archive retained privately, with integrity checks, not committed to GitHub. PDF exports are post-submission archival snapshots of the linked Google Docs, not portal-native receipts.
- **Public reference:** [Catalyst Milestone 5](https://milestones.projectcatalyst.io/projects/1300195/milestones/5); [Reviewer Index](https://docs.google.com/document/d/1cXq2QnAtBF-JvBZTlSNMt0wdnbQFSqeVmciMnuPRBZ0/edit), [Campaign evidence](https://docs.google.com/document/d/1ih8xmmNttN7J-tr3uiTpkUGqFmdP9rS8Ah5WckqP3eI/edit), [Handover evidence](https://docs.google.com/document/d/1EzOGY8yRStVl-rpbA8c3_ikSeAQrPfvfoRpHXLl3Ots/edit), [PCR](https://docs.google.com/document/d/1v8nzFpE9YVfNrSfW5xRp2LV6hbDOMJw3XYwMV7eHy8E/edit), [PCV](https://youtu.be/jVQOlkREmw0).
- **Private corroboration:** YES — original operator-provided portal captures preserved; four report PDF snapshots and archive integrity checked. Drive metadata confirms anyone-with-link reader permissions for all four documents; video remains Unlisted, link-accessible without sign-in per M5-EVD-012.
- **Status:** CAPTURED — actual submission evidenced by operator-supplied portal receipt screenshots; no independent authenticated portal read or reviewer decision.
- **Limitations/non-claims:** the historical planned date of 30 December in the pre-submission record was superseded by the reporting and actual submission date of 28 December 2026. All M5-EVD-010 reported measurement qualifications, M5-EVD-009/011 bounded review and open findings, and M5-EVD-012 visibility-mode qualification remain. Catalyst acceptance of Unlisted, reviewer approval, payment, and independent source corroboration are not established. No new deployment, release, or WordPress.org publication. Issues #164–167 are not automatically closed; independent PRs #226/#234 remain out of scope. The final post-submission main/evidence seal can only be recorded after integration.

## Public/private evidence boundary

### Suitable for the public repository

- aggregate counts and date windows;
- platform/source and measurement methodology;
- public campaign URLs/posts;
- public WordPress.org/GitHub/Catalyst references;
- redacted screenshots or exports where actually useful;
- exact public Git SHAs, release versions, and checksums;
- public-safe support/feedback summaries using opaque identifiers;
- documented limitations and non-claims.

### Keep private

- names, emails, direct-message identifiers, private site URLs, IPs, raw client identifiers;
- credentials, tokens, API keys, analytics secrets, private infrastructure details;
- raw private logs, database content, customer/adopter records, support transcripts, registration exports;
- private VM paths, deployment credentials, authenticated screenshots, or private evidence manifests.

## Verification rule

An entry becomes `VERIFIED` only after its source, timestamp/window, relevant SHA/version where applicable, public/private boundary, and limitations have been independently checked. A planning target or placeholder is never `VERIFIED` evidence.

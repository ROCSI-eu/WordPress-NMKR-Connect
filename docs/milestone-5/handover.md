# Maintenance and handover

**Status:** REVIEWED — BOUNDED; OPEN FINDINGS\
**Document type:** Final handover completeness checklist

Milestone 5 should consolidate and validate existing documentation rather than duplicate mature user/developer/security material unnecessarily.

## Existing public documentation to revalidate

- repository README/documentation hub;
- user guide;
- comprehensive FAQ;
- troubleshooting guide;
- developer guide;
- validation policy;
- prior milestone security/testing/evidence documentation.

The bounded release-specific review was performed on 2026-12-28 against public `main@6f50ed70b6e8c670479254cac6f64bf8c36177d1` and the published `0.27.0` source/package. Results and limitations are indexed as [`M5-EVD-009`](evidence-register.md#m5-evd-009--0270-publication-provenance-and-bounded-release-handover-review). This review does not close the separate adoption, support, feedback, attendance, or final Catalyst submission gates.

**Post-merge checkpoint (2026-12-28):** PR #235 is merged; main and CI provenance are captured in [M5-EVD-011](evidence-register.md#m5-evd-011--released-b1b3-and-merged-bounded-handover-review). This does not resolve the two documented findings or establish the terminal main seal. No new release or deployment is required for reporting.

## Final handover areas

| Area | Expected final state | Status |
| --- | --- | --- |
| User installation/configuration | Accurate for the released package and dependencies | REVIEWED — PASS |
| NMKR API setup/use | Current and public-safe | REVIEWED — PASS |
| Supported shortcodes/features | Matches free/released behavior | REVIEWED — PASS; five Free displays |
| Troubleshooting | Covers common install/sync/render/support paths | REVIEWED — PASS |
| Developer architecture | Current flows, data model, hooks, authorization, analytics/privacy, tests | REVIEWED — PASS |
| Release/build/package procedure | Reproducible process documented | VERIFIED — PASS |
| WordPress.org maintenance | Submission/SVN/version/readme/assets process documented after actual workflow is known | VERIFIED — PASS; actual SVN publication workflow reconciled |
| Dependency maintenance | Update/audit expectations documented | REVIEWED — PASS; Composer runtime dependency count is zero |
| Support route | GitHub/WordPress.org/private escalation routes accurately stated | PARTIAL — public-safe escalation template exists; exact destination and private security escalation channel are not specified |
| Known limitations | Final release limitations explicit | REVIEWED — PASS; bounded QA qualifications retained |
| Security reporting | Existing route reviewed; add narrow guidance only if genuinely missing | OPEN — no distinct security-reporting route found in reviewed public documentation |
| Public source provenance | Final SHA/tree/tag/release recorded | VERIFIED — PASS for release `0.27.0`; final post-merge `main` seal remains pending |

## Release-maintainer handover

Do not invent a large maintainer manual if existing developer documentation already explains architecture. Add the narrow operational material that is genuinely missing, especially:

- how to build an installable release from an exact commit;
- whether runtime Composer dependencies are included: none are required by the current plugin; `composer.lock` contains zero packages;
- package validation/checksum procedure;
- version/readme/changelog alignment;
- WordPress.org SVN publication workflow once learned through actual approval;
- dependency/static-check cadence;
- support/issue triage and privacy boundary.

## Documentation validation

**Bounded review performed:** 2026-12-28. The root README, user guide, FAQ, troubleshooting guide, developer guide, validation policy, versioning policy, deployment policy, WordPress.org release checklist, release metadata, package scripts, and exact-release CI evidence were read against public release `0.27.0`. See `M5-EVD-009` for exact refs and scope.

**Open findings retained:**

- The FAQ's uninstall summary is broader/less precise than the user guide's explicit statement that the plugin-owned roles/capabilities and recurring analytics cleanup hook are removed. The developer guide correctly cautions that the uninstall whitelist is not an exhaustive inventory of every possible plugin-owned state key. The FAQ/user-guide wording needs a focused technical reconciliation; the FAQ is outside this five-file PR scope and is not changed here.
- The reviewed public documentation provides a sanitized support/issue escalation template, but does not identify a distinct security-reporting route or a specific private security contact. No route is invented in this PR.
- STAGING acceptance for `0.27.0` covered empty-state shortcodes and release/update integrity; populated NFT browser acceptance was established on DEV, not STAGING. This qualification remains explicit.

No edits are made to the reviewed technical guides or release metadata in this PR. This is a bounded documentation audit, not a claim that every M5-08 adoption/support criterion is complete.

## Handover completion record

Populate only after validation:

| Item | Evidence ID / reference | Disposition |
| --- | --- | --- |
| User docs reviewed | `M5-EVD-009` | VERIFIED — bounded review; FAQ uninstall wording follow-up remains |
| Developer docs reviewed | `M5-EVD-009` | VERIFIED |
| Release procedure validated | `M5-EVD-009` | VERIFIED — exact package/build and CI evidence |
| Support path documented | `M5-EVD-009` | PARTIAL — public-safe issue template; private security escalation route not identified |
| WordPress.org maintenance path documented | `M5-EVD-009`, issue #224 | VERIFIED — actual SVN workflow and revision `3788784` |
| Final public source/release recorded | `M5-EVD-009` | VERIFIED for `0.27.0`; final post-merge `main` SHA/tree seal pending |

This file supports handover evidence; it does not itself prove that the final documentation is accurate until the final review is executed.

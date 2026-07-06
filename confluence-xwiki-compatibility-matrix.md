# Confluence → XWiki Component Compatibility Matrix

Every Confluence-side capability in scope for the migration, its nearest XWiki equivalent, and how that item is actually covered by the Sprint 1–5 delivery plan — which sprint carries it and on what date it lands.

**Compatibility legend**

| Symbol | Meaning |
|---|---|
| 🟢 Full | No known defect, verified in a scheduled pilot audit |
| 🟡 Planned fix | Known defect, ticketed and fixed within the plan |
| 🟠 Hybrid | Automated tooling + manual rework, both budgeted |
| 🔴 Gap | Escalated risk, no confirmed resolution date in the plan |
| ⚪ Not scheduled | Likely native XWiki support, but no user story audits it |

## A. Core Content Structure

| Confluence Component | XWiki Equivalent | Compatibility | Sprint | Delivery Date | Notes |
|---|---|---|---|---|---|
| Space | Wiki / Space | 🟢 Full | Sprint 2 | 23 Jul 2026 | Verified via export page-count ±1% check (US-1.1) |
| Page | Document | 🟢 Full | Sprint 2 | 23 Jul 2026 | US-1.1 export/push |
| Page ordering / tree position | Nested Pages hierarchy | 🟡 Planned fix | Sprint 1 → 2 | 9 Jul → 23 Jul 2026 | Named defect #2, ticketed US-0.1, fixed/re-audited US-1.2 |
| Blog Post | Blog Application | ⚪ Not scheduled | — | — | No user story audits blog content specifically |
| Labels / Tags | Tags | ⚪ Not scheduled | — | — | Recommend adding a matrix row in Phase 0 |
| Page Templates | XWiki Templates | ⚪ Not scheduled | — | — | No explicit acceptance criterion |
| Page Properties macro / metadata | XObjects / page metadata | ⚪ Not scheduled | — | — | Not named in any pilot's audit scope |

## B. Migration Mechanics — Format, Auth & Attachments

| Confluence Component | XWiki Equivalent | Compatibility | Sprint | Delivery Date | Notes |
|---|---|---|---|---|---|
| Storage format (XHTML-based XML) | XWiki XML export/import | 🟡 Planned fix | Sprint 1 → 2 | 9 Jul → 23 Jul 2026 | Named defect #3 (XML corruption), ticketed → fixed |
| Attachments | XWiki Attachments | 🟡 Planned fix | Sprint 1 → 2 | 9 Jul → 23 Jul 2026 | Named defect #1; 100% integrity target on 50-page sample (US-1.3) |
| User auth / account migration | XWiki Users + auth/SSO | 🟡 Planned fix | Sprint 1 → 2 | 9 Jul → 23 Jul 2026 | Named defect #4 |

## C. Macros — Bootstrap Macro Set (8 types)

> The plan names "8 macro types" for the Bootstrap conversion (Phase 5, US-5.1/5.2) but doesn't enumerate them. The rows below are the standard set shipped by Bootstrap-macro apps for Confluence — **confirm against the actual macro inventory before Phase 5 execution.**

| Confluence Component | XWiki Equivalent | Compatibility | Sprint | Delivery Date | Notes |
|---|---|---|---|---|---|
| Alert / Callout Panel | Box macro (info/warning/error) | 🟢 Full | Sprint 3 | 13 Aug 2026 | 1:1 semantic match |
| Button | Button macro | 🟢 Full | Sprint 3 | 13 Aug 2026 | Direct equivalent |
| Grid (row / column layout) | Columns / layout macro | 🟢 Full | Sprint 3 | 13 Aug 2026 | Direct equivalent |
| Well / basic panel | Panel / Box macro | 🟢 Full | Sprint 3 | 13 Aug 2026 | Direct equivalent |
| Tabs | Tab / Tabbed-pane extension | 🟡 Planned fix | Sprint 3 | 13 Aug 2026 | Needs extension install + markup conversion |
| Accordion / Expand | Collapsible box (extension) | 🟡 Planned fix | Sprint 3 | 13 Aug 2026 | Same as above |
| Badge / Label | HTML macro / skin extension | 🟡 Planned fix | Sprint 3 | 13 Aug 2026 | No native macro; small conversion script |
| Progress Bar | Custom Velocity / extension | 🟠 Hybrid | Sprint 3 | 13 Aug 2026 | No off-the-shelf equivalent; likely manual rebuild per page |

## D. Complex Macros & Workflow

| Confluence Component | XWiki Equivalent | Compatibility | Sprint | Delivery Date | Notes |
|---|---|---|---|---|---|
| Card / rt-card macro (635 pages) | Panel/Card layout (manual rebuild) | 🟠 Hybrid | Sprint 4 | 20–22 Aug 2026 (est.) | Automated extraction all 635 pages (US-5.5); manual rebuild only for top 20–30 priority pages (US-5.6). Exit gate = macro count 0 by CQL |
| Comala Workflows (approval states) | No native equivalent — custom/manual workflow | 🔴 Gap | Sprint 4 | 18–19 Aug 2026 (est.) | Entirely manual, owner-by-owner (US-5.3/5.4). Not automatable by the export tool |
| Post-migration workflow page (archive / deprecation-notice / migration-info) | Warning box + Notifications | 🟡 Planned fix | Sprint 1 | 16 Jul 2026 | Jordi's gap — confirmed functional or ticketed (US-0.2) |

## E. Search, Query & Ratings

| Confluence Component | XWiki Equivalent | Compatibility | Sprint | Delivery Date | Notes |
|---|---|---|---|---|---|
| CQL (Confluence Query Language) | XWQL / HQL / Solr search syntax | ⚪ Not scheduled | — | — | Different query language; used internally as the Phase 5 verification tool, not a migrated end-user artifact |
| Page Ratings (`xwiki_ratings` Solr schema) | XWiki Ratings Application | 🔴 Gap | Sprint 1 | Escalated 9 Jul 2026 — no fix date confirmed | Escalated to Aimen (US-0.1); resolution not yet in any sprint |
| Built-in full-text search | XWiki Solr Search | ⚪ Not scheduled | — | — | No acceptance criterion in the plan |

## F. Permissions, Security & Access

| Confluence Component | XWiki Equivalent | Compatibility | Sprint | Delivery Date | Notes |
|---|---|---|---|---|---|
| Space permissions | XWiki Rights (space-level) | 🟢 Full | Sprints 2–3 | 23 Jul / 2 Aug / 4 Aug / 6 Aug 2026 | Re-tested with 3 sample accounts, all 4 pilots (US-1.3, 2.2, 3.2, 4.1) |
| Page-level restrictions | XWiki fine-grained Rights | 🟢 Full | Sprints 2–3 | 23 Jul / 2 Aug / 4 Aug / 6 Aug 2026 | Bundled into the same permission checks above |
| User / Group accounts | XWiki Users / Groups | 🟡 Planned fix | Sprint 1 → 2 | 9 Jul → 23 Jul 2026 | Tied to auth migration defect #4 (Category B) |

## G. Links & Navigation Integrity

| Confluence Component | XWiki Equivalent | Compatibility | Sprint | Delivery Date | Notes |
|---|---|---|---|---|---|
| Internal page links | Internal document references | 🟢 Full | Sprints 2–3 | 23 Jul / 2 Aug / 4 Aug / 6 Aug 2026 | 0 broken links per Broken Links admin check, all 4 pilots |
| Embedded attachment links | Attachment references | 🟢 Full | Sprints 2–3 | 23 Jul / 2 Aug / 4 Aug / 6 Aug 2026 | Verified alongside the same link-integrity checks |

## H–I. Versioning, Comments & Notifications

| Confluence Component | XWiki Equivalent | Compatibility | Sprint | Delivery Date | Notes |
|---|---|---|---|---|---|
| Page version history | Document history (native) | ⚪ Not scheduled | — | — | Recommend a spot-check inside Phase 1's audit |
| Page comments | Comments (native) | ⚪ Not scheduled | — | — | No acceptance criterion |
| Watches / notifications | Notifications / Watchlist | ⚪ Not scheduled | — | — | No acceptance criterion |

## K. Appendix — Tooling Hardening (not a Confluence component)

Phase 6 items harden the migration tool itself. Listed for completeness since they consume Sprint 4 capacity, but there is no Confluence-side artifact to map — **excluded from the compatibility rollup below**.

| Delivery Item | What it is | Sprint | Delivery Date | Notes |
|---|---|---|---|---|
| MDC logging (jobId/runId) | Export tool observability | Sprint 4 | 24 Aug 2026 (est.) | US-6.1 |
| Catch-block classification (~40 blocks) | Export tool error handling | Sprint 4 | 24 Aug 2026 (est.) | US-6.1 |
| validate.sh regression guard | CI safeguard for getPages() | Sprint 4 | 25 Aug 2026 | US-6.2 |

## Two open risks the plan does not yet close

Everything marked 🔴 Gap above has a scheduled *activity* but no scheduled *resolution*:

- **Solr `xwiki_ratings` schema break** — escalated to Aimen in Sprint 1 (9 Jul 2026). No fix ticket or sprint slot exists yet; if unresolved by Phase 1, Page Ratings should be added as an explicit exception to the Phase 1 sign-off.
- **Comala Workflows** — by design there is no automated conversion path; US-5.3/5.4 budget manual, owner-by-owner edits in Sprint 4 only for the pages already identified. Any Comala pages discovered late (outside the 4 pilot spaces) are not covered by this plan's hours.

## Rollup — Overall Plan Compatibility

| Status | Count | Share of 32 components | Reading |
|---|---|---|---|
| 🟢 Full | 10 | 31% | Migrates cleanly, already verified by a scheduled pilot |
| 🟡 Planned fix | 9 | 28% | Known issue, fix is on the calendar |
| 🟠 Hybrid | 2 | 6% | Needs manual work the plan already budgets |
| 🔴 Gap | 2 | 6% | Open risk, no confirmed resolution date |
| ⚪ Not scheduled | 9 | 28% | Likely fine technically, but the plan never checks it |

**On-track for delivery (Full + Planned fix): 59%.** **At-risk (Hybrid + Gap): 13%.** **Uncovered by any acceptance criterion (Not scheduled): 28%** — the recommended action is to add these 9 rows to the CXE Compatibility Matrix created in US-0.1 so they get a pass/fail answer during the existing 4 pilot audits, at no extra sprint cost.

---

*Component list assumes the Confluence "Bootstrap Macros" app's standard 8-macro set (Category C) since the plan names the count but not the macros — confirm against the actual site inventory before Phase 5 execution. Delivery dates for individual user stories inside a sprint are estimated pro-rata from each Epic's stated day-range and effort hours where the Sprint table itself doesn't give a per-story date; Sprint boundaries, the four named defects, the Solr escalation, and the 3 Sept release date are exactly as stated in the plan.*

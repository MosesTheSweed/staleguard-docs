# StaleGuard Security & Data Residency

**Vendor:** Gary Wolff, doing business as Wolff Labs
**Product:** StaleGuard – AI-Ready Docs & Stale Page Cleanup for Confluence
**Last updated:** December 25, 2026

This document helps Confluence administrators and security reviewers evaluate StaleGuard. It describes where the app runs, what it can access, where data is stored, and how activity can be audited.

## 1. Architecture at a glance

| Property | StaleGuard |
| --- | --- |
| Platform | Atlassian Forge (native Confluence global page, Custom UI) |
| Hosting | Entirely within Atlassian Cloud / Forge |
| External egress URLs | **None declared** in the app manifest |
| External servers or databases operated by Wolff Labs | **None** |
| Third-party services, analytics, or trackers | **None** |
| Data storage | Confluence (page content and nudge comments) and Atlassian Forge hosted storage (settings, state, audit log) |
| Runs on Atlassian | **Eligible** (no external egress; data stored in Forge hosted storage) |

Because StaleGuard has no backend outside Atlassian, there is no Wolff Labs infrastructure that could receive, store, or leak customer data.

## 2. Permissions (scopes)

StaleGuard requests the minimum Confluence and Forge scopes needed for its features.

| Scope | Why StaleGuard needs it |
| --- | --- |
| `storage:app` | Store thresholds, nudge and snooze policy, per-page state, scheduled auto-nudge settings, and the audit log in Forge hosted storage |
| `read:space:confluence` | List the spaces the current user can view |
| `read:page:confluence` | Read pages, labels, page bodies, and version history to calculate staleness and detect trivial edits |
| `read:user:confluence` | Resolve owner and author account IDs to display names |
| `search:confluence` | Use CQL search so **My Pages** and single-space scans find the right pages on large sites |
| `write:comment:confluence` | Post an optional, polite footer comment when a nudge is sent and comment nudges are enabled |

Milestone 3 (Bulk & Scheduled Nudging) adds a Forge scheduled trigger but **no new scopes**.

### User-context access

Dashboard scans run **as the signed-in user** (`asUser()`). Confluence permission checks still apply, so users only see spaces and pages they can already view. StaleGuard does not grant anyone access to content they could not otherwise open.

### Scheduled Auto-Nudge

When an admin enables Scheduled Auto-Nudge, the scheduled run executes as the app so it can operate without a user being signed in. It is **off by default**, respects the admin's space scope (personal spaces excluded by default), excluded users, snoozes, cooldowns, and weekly caps, and records each run in the audit log.

## 3. Data handled

StaleGuard reads page metadata (title, space, labels, last-updated date, versions, owner/author) and page bodies of recent versions to detect trivial edits and run the AI Check. It stores:

- Global and per-space staleness thresholds
- Nudge/snooze policy (maximum snoozes per page, maximum snooze duration, excluded users, comment preference)
- Per-page snooze and nudge history
- Scheduled Auto-Nudge configuration and last-run details
- Cached trivial-edit results
- Audit log entries

StaleGuard does not store copies of page content outside Confluence, and it does not collect passwords, payment details, or credentials.

## 4. AI Check

The AI Check analyzes page content with **local heuristics inside the Forge function**. No content is sent to an external AI provider. StaleGuard includes a pluggable provider hook for Atlassian's Forge LLM capability (`@forge/llm`), designed so that any future LLM analysis stays within Atlassian's platform. If that changes, this document and the Privacy Policy will be updated before release.

## 5. Data residency

StaleGuard stores its app data exclusively in **Atlassian Forge hosted storage** (the Forge Key-Value Store), which Atlassian has enabled for data residency:

- If an admin installs StaleGuard on a Confluence site pinned to a supported location, StaleGuard's stored data is located there too.
- If an admin migrates a pinned Confluence site to another location, StaleGuard's stored data migrates with it.
- Because StaleGuard declares no external egress and uses no remote backend, its in-scope end-user data stays within Forge hosted storage.

Page content and nudge comments remain in Confluence and follow Confluence data residency.

Reference: [Forge data residency](https://developer.atlassian.com/platform/forge/data-residency/)

## 6. Retention and deletion

- Data is kept in the site's Forge hosted storage while StaleGuard is installed.
- On uninstall, Atlassian soft-deletes the app's Forge hosted storage and deletes it after Atlassian's retention period (currently documented as 28 days after uninstallation). Wolff Labs has no access to this data.
- Nudge footer comments remain in Confluence until the customer deletes them.

Reference: [Data lifecycle for Forge-hosted storage](https://developer.atlassian.com/platform/forge/storage-reference/hosted-storage-data-lifecycle/)

## 7. Auditability and admin control

- **Owners & Audit** tab: shows owner-level summaries (active pages, stale %, nudges sent, active snoozes) and a chronological audit log of StaleGuard actions, including bulk and scheduled nudge runs.
- **CSV export**: export the current dashboard view for offline review or reporting.
- **Guardrails**: site-wide nudge policy (maximum snoozes, snooze duration, excluded users), per-page cooldown, maximum nudges per owner per week, personal-space exclusion, and a **Dry Run** preview that shows what Scheduled Auto-Nudge would do without posting comments.
- **Confirmation before bulk actions**: Bulk Nudge shows a confirmation modal with the pages, owners, and skipped pages before any comment is posted.

## 8. Platform security

StaleGuard inherits the security controls of Atlassian Cloud and Forge, including Atlassian's infrastructure security, encryption, and tenant isolation. See the [Atlassian Trust Center](https://www.atlassian.com/trust) for Atlassian's certifications and compliance reports.

## 9. Vulnerability reporting and support

To report a security concern or ask a security question, contact Wolff Labs through the support portal: <https://wolfflabs.atlassian.net/helpcenter/DEV> or by email at support@wolfflabs.atlassian.net

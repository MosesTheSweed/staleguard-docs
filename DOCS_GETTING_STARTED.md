# StaleGuard Getting Started Guide

**StaleGuard – AI-Ready Docs & Stale Page Cleanup for Confluence** · by Wolff Labs

StaleGuard helps Confluence teams find stale pages, see how AI-ready their documentation is, and politely remind page owners to review outdated content, all inside Confluence.

## 1. Installation

1. In Confluence, go to **Apps → Explore more apps** (or visit the Atlassian Marketplace) and search for **StaleGuard**.
2. Click **Try it free** or **Get it now** and approve the requested permissions.
3. After installation, open **Apps → StaleGuard** in the Confluence navigation.

StaleGuard is free for sites with up to 10 users and $0.75 per user per month for sites with 11 or more users.

## 2. The dashboard

The dashboard shows:

- **AI Readiness Score** and KPI cards for total active, fresh, stale, and archived pages
- **Space health** with per-space page counts and AI readiness
- A sortable **page table** with page title, days since update, labels, status (Fresh, Stale, Archived), badges (Trivial edit, Snoozed, Nudged), and actions

StaleGuard follows your Confluence **light or dark mode** automatically.

## 3. Configuring staleness and trivial edits

Open **Settings** from the dashboard.

### Staleness thresholds

- **Global threshold (days):** default **90**. A page not substantively updated within this period is marked stale. Allowed range: 1 to 3,650 days.
- **Per-space overrides:** set a different threshold for individual spaces, for example a shorter window for fast-changing runbooks.

### Trivial edits

Small edits such as fixing a typo or adding whitespace should not make an outdated page look fresh. StaleGuard marks the latest edit as a **Trivial edit** when fewer than **20 non-whitespace characters** changed or the change is whitespace-only. When the trivial-edit setting is enabled, trivial edits **do not reset the staleness clock**; StaleGuard looks back to the last substantive edit.

Click **Save settings** when done.

## 4. Filtering and rescanning

- **Search** by page title or space.
- Filter by **Status**, **Space**, **Owner**, and **Label**.
- **Exclude labels:** enter comma-separated labels to hide matching pages.
- **My Pages:** show only pages you own. My Pages and single-space scans use targeted Confluence queries and can cover up to **2,000 pages**.
- **Hide chips:** quickly hide **Archived**, **Snoozed**, **Nudged**, or **Trivial edit** pages.
- **Rescan** to refresh the dashboard after content changes.

## 5. Manual and bulk nudging

### Nudge Owner (single page)

From a stale page's row, choose **Nudge Owner** to remind the owner to review the page. When comment nudges are enabled in the nudge policy, the nudge is posted as a polite footer comment on the page.

### Snooze

Owners or reviewers can **Snooze** a page to defer it temporarily, within the site-wide snooze policy.

### Nudge Policy (Settings)

- **Max snoozes per page:** default 2
- **Max snooze duration (days):** default 14
- **Excluded users:** users who should never be nudged
- **Comment nudges:** enable or disable footer comments

### Bulk Nudge

1. Apply filters (Space, Owner, Label, and others) to narrow the dashboard to the stale pages you want to address.
2. Click **Bulk Nudge**.
3. Review the **confirmation modal**, which shows the pages to nudge, the unique owners who will be notified, and pages that will be skipped with reasons (for example snoozed, in cooldown, excluded owner, or weekly cap reached).
4. Confirm to start. Nudges are processed in small batches with a progress bar; you can cancel while it runs.
5. Review the batch summary in **Owners & Audit**.

Bulk Nudge picks the **stalest pages first** and respects the per-page cooldown and the maximum nudges per owner per week.

## 6. Setting up Scheduled Auto-Nudges

Scheduled Auto-Nudge is **off by default**. To enable it, open **Settings**:

1. Turn on **Enable Auto-Nudge**.
2. Choose the **Frequency**: Weekly, Biweekly, or Monthly.
3. Set **Max nudges per owner per week** (default 3). The stalest pages are prioritized.
4. Set the **Per-page cooldown** in days (default 14). This is shared with Bulk Nudge so a page is not nudged twice in a short period.
5. Choose the **Space scope**: exclude personal spaces (default), include all spaces, or select specific spaces.
6. Click **Preview Next Auto-Nudge** (**Dry Run**) to see exactly which pages and owners would be nudged, plus skip counts, **without posting any comments**.
7. Save settings.

Each scheduled run records a summary in **Owners & Audit**, including the time, number of pages nudged, skipped counts, and any errors.

## 7. AI Check

Click **Analyze** / **AI Check** on a page to assess how AI-ready and current its content is. The check uses local heuristics that run inside Atlassian and lists the **Reasons** behind the result. StaleGuard also includes a pluggable hook for Atlassian's Forge LLM capability for future expansion, without sending content outside Atlassian.

## 8. Owners & Audit and CSV export

- Open the **Owners & Audit** tab to see each owner's active pages, stale percentage, nudges sent, and active snoozes. Click through an owner to review their pages.
- Review the **Audit log** for a chronological record of nudges, snoozes, settings changes, and scheduled runs.
- Click **Export CSV** to download the current (filtered) dashboard view as a CSV file for reporting.

## 9. Permissions StaleGuard requests

| Permission | Purpose |
| --- | --- |
| Store app data | Save settings, snooze and nudge state, and the audit log in Forge storage |
| Read spaces and pages | Scan content you can view and calculate staleness |
| Read user display names | Show owners and authors |
| Search Confluence | Find your pages with My Pages on large sites |
| Write comments | Post optional footer-comment nudges |

StaleGuard runs inside Atlassian, declares no external connections, and stores its data in Atlassian Forge storage. See [Security & Data Residency](SECURITY_AND_DATA_RESIDENCY.md) and the [Privacy Policy](PRIVACY_POLICY.md).

## 10. Support

Need help? Contact Wolff Labs: <https://wolfflabs.atlassian.net/helpcenter/DEV> or by email at support@wolfflabs.atlassian.net

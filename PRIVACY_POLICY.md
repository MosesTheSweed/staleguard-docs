# StaleGuard Privacy Policy

**Vendor:** Gary Wolff, doing business as Wolff Labs
**Product:** StaleGuard – AI-Ready Docs & Stale Page Cleanup for Confluence
**Effective date:** December 25, 2026
**Last updated:** December 25, 2026

This Privacy Policy explains how StaleGuard, a Confluence app built on Atlassian Forge by Wolff Labs, handles data. It is written to be read alongside the [Atlassian Privacy Policy](https://www.atlassian.com/legal/privacy-policy) and the [Atlassian Marketplace Terms of Use](https://www.atlassian.com/licensing/marketplace/termsofuse).

## 1. Summary

- StaleGuard is a **100% native Atlassian Forge app** (Custom UI) that runs entirely inside Atlassian's cloud.
- It declares **no external egress URLs** and uses **no external servers, databases, or third-party services** operated by Wolff Labs or anyone else.
- All StaleGuard data stays inside **your Confluence site** and **Atlassian Forge hosted storage** for your installation.
- Wolff Labs **does not receive, collect, store, or have access to** your Confluence content or StaleGuard data.
- StaleGuard uses **no third-party analytics, tracking, advertising, or telemetry**.

## 2. Who is responsible for your data

Your organization (the Atlassian customer that installs StaleGuard) controls the Confluence content and the StaleGuard settings stored in its site. Atlassian hosts and processes that data as part of Atlassian Cloud and the Forge platform. Wolff Labs does not act as a recipient or processor of that data because it is never transmitted to Wolff Labs.

## 3. Data StaleGuard accesses

StaleGuard reads Confluence data **on behalf of the signed-in user** (`asUser()`), so Confluence's own permission checks apply. A user only sees spaces and pages they can already view in Confluence.

| Data | Purpose |
| --- | --- |
| Space names and IDs | List spaces, apply per-space staleness thresholds, and scope scans |
| Page metadata (title, space, last-updated date, version history, labels, owner/author account IDs) | Identify stale pages, detect trivial edits, filter by space, owner, or label |
| Page content (body text of recent versions) | Compare versions to detect trivial or whitespace-only edits, and run the on-demand AI Check using local heuristics inside the Forge function |
| User display names | Show owners and authors in the dashboard, Owners & Audit tab, and CSV export |
| Actions taken in StaleGuard (nudges, snoozes, settings changes, scheduled runs) | Maintain the audit log and enforce nudge, snooze, cooldown, and weekly-cap policies |

## 4. Data StaleGuard stores

StaleGuard stores only what it needs to operate, in **Atlassian Forge hosted storage** (the Forge Key-Value Store) for your installation:

- Staleness settings: global threshold and per-space overrides
- Nudge and snooze policy: maximum snoozes per page, maximum snooze duration, excluded users, and comment-nudge preference
- Per-page state: snooze status and nudge history (used for cooldowns and weekly caps)
- Scheduled Auto-Nudge settings and last-run information
- Cached trivial-edit inspection results
- The StaleGuard audit log

When a nudge is sent as a Confluence footer comment, that comment is stored in Confluence like any other comment and follows your Confluence retention settings.

StaleGuard does **not** store copies of your page content outside Confluence.

## 5. Data sharing and transfers

- **No external egress.** StaleGuard's Forge manifest declares no external URLs, so the app does not send data to Wolff Labs or any third party.
- **No sale or sharing.** Wolff Labs does not sell, rent, or share personal data, and never receives it.
- **AI Check.** The AI Check runs local heuristic analysis inside the Forge function. StaleGuard includes a pluggable hook for Atlassian's Forge LLM capability (`@forge/llm`). If that hook is enabled in a future release, any processing would take place within Atlassian's platform, and this policy will be updated before such a change ships.
- **CSV export.** Exports are generated in your browser and downloaded by the user who requests them. What happens to an exported file afterwards is controlled by your organization.

## 6. Data location and residency

StaleGuard stores its data only in Atlassian Forge hosted storage, which supports Atlassian data residency. If your Confluence site is pinned to a supported location, Forge hosted storage for StaleGuard is located there too, and it moves with your site if an admin migrates it. See [Security & Data Residency](SECURITY_AND_DATA_RESIDENCY.md).

## 7. Data retention and deletion

- StaleGuard data remains in your site's Forge hosted storage while the app is installed.
- When StaleGuard is uninstalled, Atlassian manages the data under its Forge hosted storage lifecycle: the data is soft-deleted and then deleted after Atlassian's retention period. Atlassian's current documentation describes a storage retention period of 28 days after uninstallation. Wolff Labs cannot access or restore this data.
- Footer comments posted by nudges remain in Confluence until your organization deletes them.

## 8. Security

StaleGuard relies on Atlassian Cloud and Forge security controls, including Atlassian's encryption, access controls, and platform certifications. Access to Confluence content is governed by Confluence permissions. See [Security & Data Residency](SECURITY_AND_DATA_RESIDENCY.md) for details.

## 9. Your privacy rights

Depending on where you live, laws such as the EU/UK General Data Protection Regulation (GDPR) and the California Consumer Privacy Act (CCPA/CPRA) may give you rights to access, correct, delete, restrict, or export personal data.

Because Wolff Labs does not hold StaleGuard or Confluence data, requests about data in your Confluence site should be directed to your organization's Confluence administrators, who can manage Confluence content and uninstall the app. If you contact Wolff Labs with a privacy request, we will help route it appropriately and respond as required by applicable law.

## 10. Children's privacy

StaleGuard is a business productivity app and is not directed to children.

## 11. Changes to this policy

We may update this policy when StaleGuard's features or data handling change. The "Last updated" date above will reflect the latest revision. Material changes will be noted in the app's Marketplace release notes.

## 12. Contact

Questions about this policy can be sent through the Wolff Labs support portal: <https://wolfflabs.atlassian.net/helpcenter/DEV> or by email at support@wolfflabs.atlassian.net

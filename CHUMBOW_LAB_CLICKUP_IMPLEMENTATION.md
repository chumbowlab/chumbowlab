# Chumbow Lab ClickUp Operating System — Implementation Note

**Status date: 11 December 2026**

## Operating architecture
The connected ClickUp workspace contains dedicated Executive Office, CMFI Kenya, Chumbow Lab and Career & Opportunities spaces. Personal Operations is organised as a folder within Executive Office. The existing Professional Services Space and its records remain preserved.

## Verified migration
- 35 active, evidence-backed Notion HQ Tasks were migrated into the corresponding ClickUp lists.
- Original Notion task-page links and supplied source URLs were retained in the ClickUp task descriptions.
- Confirmed status, priority, due dates, next actions and blocker notes were carried over where available.
- No owner was invented; migrated tasks remain unassigned where the source had no assignee.
- Seven generic playbook-planning tasks without source links or project-specific evidence were deliberately deferred for scoping.
- All migrated task IDs were read back successfully. The Notion source records were not deleted or archived.
- A separate Google Search Console 403 indexing issue was captured as a new ClickUp task with its source email link.

## Implementation limits verified
- The connected ClickUp operator catalogue does not expose dashboard creation. No native executive or Space dashboard was created.
- Native ClickUp Doc creation returned **Access denied**. Master Docs and supporting playbooks therefore remain outstanding.
- Workspace custom-field creation was rejected with **FIELD_073 — plan upgrade required**. No custom fields were created.
- No task-template creation operator was exposed.
- The ClickUp automation catalogue includes triggers for Gmail, Google Calendar, HubSpot, GitHub and generic webhooks, but no Notion, WordPress or Metricool trigger. Hostinger Mail reports zero webhooks and Metricool has no available connector in this workspace.
- No cross-platform event-driven sync was enabled because deduplication, retries and audit logging could not be verified end to end. Scheduled AI briefings are not live sync.

## Change-control boundaries
No production WordPress content or settings were changed, no CRM records were modified, no calendar events were created or altered, no email was sent, and no social content was published. The existing Professional Services records were left untouched. Public case studies must describe only verified capabilities and must not imply live two-way sync.


## 12 December 2026 — native Docs follow-through

Four native ClickUp Docs were created and read back successfully:
- Executive Operating System: https://app.clickup.com/1200410000017269/docs/123rgxu5hvn-315
- Operating Manual & Control Standards: https://app.clickup.com/1200410000017269/docs/123rgxu5hvn-335
- Delivery & Automation Playbooks: https://app.clickup.com/1200410000017269/docs/123rgxu5hvn-355
- Executive Briefing & Decision Register: https://app.clickup.com/1200410000017269/docs/123rgxu5hvn-375

The hierarchy readback confirms the four operating Spaces and existing Professional Services Space remain. Workspace and Chumbow Lab Space custom-field reads return no fields. Dashboard-specific create/list operators are not exposed; no dashboard was created or misrepresented as a view. No native task-template create operator was exposed. No automation was enabled because end-to-end deduplication, retries and audit logging are not yet proven. Metricool is not exposed as a connected connector in this run.

12 Dec task snapshot: 43 open tasks, 42 unassigned, and ten open tasks with due dates before 12 Dec. The overdue set includes PHP/WordPress security verification (27 Nov), RKC fee decision (30 Nov), Meridian control evidence pack (6 Dec), Hostinger renewal and Google/Notion security verification (8 Dec), Northstar workshop and Meridian data-controls remediation (9 Dec), Pavago and Remote Roles application steps (10 Dec), and VettedAI audition (11 Dec). This list is a current task snapshot; verify status evidence before closing anything.

Notion Operations HQ and the Automation & Integration Register were updated with these verified results. Notion source tasks and Professional Services records remain preserved. No email was sent, no calendar event changed, no CRM record modified, no social content published and no production WordPress content changed.

The approved dashboard and custom-field specification is documented in the ClickUp page https://app.clickup.com/1200410000017269/docs/123rgxu5hvn-315/123rgxu5hvn-195. This is a specification only; no dashboards or custom fields have been created.

## Cross-platform snapshot — 12 December 2026

- Notion HQ Tasks: 55 records (38 Not started, 4 In progress, 13 Done); no active task created after 11 Dec. 35 verified active tasks remain migrated; seven ambiguous playbook ideas remain deferred.
- HubSpot: 82 contacts, 58 companies, 0 deals. A new contact, Constance from Ahrefs (constance.tan@ahrefs.com), was created 11 Dec and remains unclassified pending review. Audit-log permission is unavailable, so the actor cannot be verified. No CRM records changed.
- WordPress: CMFI Kenya 38 plugins (26 active, 12 inactive), 14 updates available; collactgo.com 17 active plugins, 13 updates available. Wordfence 9.2.0 on CMFI and 9.1.1 on collactgo.com, with 9.2.1 offered on both. No production updates applied.
- Metricool connector not available. Calendar read-only; no event changes. Gmail/Hostinger drafts saved for review; no email sent. No production website or social publication changes.

## Permission and execution guardrails — 12 December 2026

HubSpot issued an optional-scope notice for the ChatGPT connector requesting Ads data read/view and create/delete/modify permissions. No approval was granted. HubSpot audit-log access is unavailable, so the actor behind the new Ahrefs-sender contact cannot be verified.

ClickUp accepted the initial Docs and task-description writes, then reached its 100/100 daily MCP allowance. The four native Docs and dashboard/field specification page were read back successfully. Final readback of the last task-description updates was blocked by the exhausted allowance; no further ClickUp calls were attempted. Re-read those updated tasks after the allowance resets. Native dashboards, fields, templates and automations remain incomplete as described above.

## Daily cross-platform verification — 13 December 2026

- ClickUp account time is Africa/Nairobi; the authenticated account reports Sunday 13 December 2026. Read/search endpoints are responding. The connector does not expose a daily write-quota meter, so write availability cannot be certified; no further ClickUp writes were attempted. Four native Docs and the dashboard/field specification from 12 Dec remain the verified assets. Dashboard create/list operators are not exposed; custom-field reads still return no fields. Native templates are not exposed. No automation or event-driven sync is enabled because end-to-end deduplication, retries and audit logging remain untested.
- ClickUp read-only task filters show 10 open overdue commitments and 3 due 13–20 Dec; all 13 are unassigned. Workspace task search previously returned 43 open tasks; no ownership was inferred.
- HubSpot read-only search now reports 84 contacts and 60 companies (0 deals was last verified on 12 Dec; not re-queried in this pass). New contact records include WhatSync and Webflow system/vendor senders; the Ahrefs contact remains unclassified. New company records include updates.whatsync.app and hello.webflow.com. These may be integration/vendor records, not qualified prospects. No CRM records changed; audit-log permission remains unavailable.
- WordPress read-only inventory: CMFI Kenya 38 plugins / 26 active / 14 updates; collactgo.com 17 plugins / 17 active / 13 updates. No plugin or production content changed. Fresh backup and rollback evidence remain prerequisites.
- Hostinger Mail admin@cmfikenya.com: three existing drafts remain in INBOX.Drafts (Millie, Nur, Francis). Two newer unseen messages remain: Millie's ministry enquiry and Nur's mentorship follow-up; the immigration response and Wordfence report remain unseen. No duplicate draft was created and no message was sent, moved, deleted or marked read.
- Gmail search/profile calls failed because the connector requires an eligible link_id that was not available in this run. Gmail status and new Gmail drafts could not be verified. Metricool connector remains unavailable.
- Google Calendar read-only: nine recurring work blocks appear each day from 13–20 Dec in Africa/Nairobi. No external appointments were identified in the returned range. No events changed.
- GitHub implementation note and both Notion HQ pages were updated and read back with this verified snapshot. Lovable project knowledge was not changed because it is already at the 10,000-character limit; no portfolio code or deployment changed.


## Daily cross-platform verification — 14 December 2026

- ClickUp account timezone verified as Africa/Nairobi. Read-only filters return 44 open tasks, 42 unassigned, ten overdue through 13 Dec and three due 14–20 Dec; all 13 due/overdue tasks are unassigned. A dashboard search returned zero native dashboards. Four native Docs remain verified. The connector exposes no daily write-quota meter, so reset after the prior 100/100 allowance exhaustion cannot be confirmed; no ClickUp writes were attempted and final task-description readbacks remain queued.
- Wordfence advisory received 14 Dec reports Popup Maker supply-chain compromise affecting Core 1.17.1–1.24.0 and advises updating outside wp-admin. Current inventory: CMFI Kenya Popup Maker 1.25.0 inactive; collactgo.com has no Popup Maker; both sites run Wordfence 9.2.1. This does not constitute forensic clearance. A separate collactgo Wordfence notice says auto-update did not run due to LiteSpeed/.htaccess compatibility; no .htaccess change was made.
- Google Search Console reports collactgo.com indexing exclusions: duplicate without user-selected canonical, Google-selected canonical mismatch, and 404. These are distinct from the existing 403 task pending URL-level evidence. OpenSEO reports one critical issue in a one-page audit; details remain unreviewed.
- WordPress inventory: CMFI Kenya 39 plugins (26 active, 13 inactive), one update for inactive BuddyPress 14.5.6 → 14.5.7; collactgo.com 17 active plugins, zero updates. No production changes. Gmail Primary and Business were reviewed; no reply was appropriate to the automated security/indexing notices. Hostinger Mail has one new unseen Wordfence advisory; three existing drafts remain unchanged.
- HubSpot read-only inventory: 84 contacts, 60 companies, zero deals; no CRM records changed. Recent WhatSync/Webflow sender records may be system/vendor records, not qualified prospects. GitHub access for chumbowlab verified. Metricool connector remains unavailable.
- Google Calendar review covers 14–21 Dec: nine recurring Africa/Nairobi work blocks daily, no external appointments identified; no calendar changes. Notion HQ and Integration Register were appended with this verified snapshot. Lovable project knowledge is 9,962/10,000 characters; no replacement or truncation was made.

No emails were sent, no labels changed, no calendar events altered, no CRM records modified, no social posts published and no production website content or settings changed.


## WordPress activity-log correction — 14 December 2026

Jetpack activity logs show 13 plugin updates on each production site, all attributed to the actor label `Server`, between 05:53:30Z and 05:55:36Z. This briefing run did not initiate them and the logs do not identify a human actor. CMFI Kenya updates: Wordfence 9.2.0→9.2.1; AI Provider for OpenAI 1.3.0→1.3.1; Burst Statistics 3.7.6→3.7.7; FluentSMTP 2.4.5→2.5.0; Hostinger AI 3.1.13→3.1.14; Hostinger Hub 3.0.9→3.0.10; Hostinger Reach 1.8.13→1.8.14; Hostinger Tools 3.0.84→3.0.85; Jetpack 16.4→16.5; LiteSpeed Cache 7.9.4→7.9.5; Rank Math 1.0.283→1.0.284; Simple CAPTCHA with Cloudflare Turnstile 1.44.8→1.45.1; UpdraftPlus 1.26.16→1.26.17. collactgo.com updates: Wordfence 9.1.1→9.2.1; WooPayments 11.3.0→11.3.1; WooCommerce PayPal Payments 4.2.2→4.2.3; UpdraftPlus 1.26.16→1.26.17; Site Kit 1.192.0→1.193.0; Rank Math 1.0.282→1.0.284; LiteSpeed Cache 7.9.4→7.9.5; Jetpack 16.4→16.5; Hostinger Tools 3.0.83→3.0.85; Hostinger Reach 1.8.11→1.8.14; Hostinger Hub 3.0.7→3.0.10; Hostinger AI 3.1.11→3.1.14; Burst Statistics 3.7.5→3.7.7. Current inventory shows no pending updates on collactgo.com and one update for inactive BuddyPress on CMFI Kenya. No backup-complete event was confirmed. Verify backups, front-end, forms, SMTP and admin/security logs before closing maintenance.


## Daily cross-platform verification — 18 December 2026

- ClickUp account time verified as Africa/Nairobi, 18 Dec 2026. Read-only task filter returned 12 open tasks due by 18 Dec; all 12 are unassigned. Next known commitment is Northstar patient access redesign due 19 Dec. Five Spaces remain, including the preserved Professional Services Space. Workspace custom-field inventory returned zero fields. Search confirmed the Executive Operating System Doc and its Executive Control Centre and Dashboard/Custom-Field Specification pages; these are documentation, not live dashboards. The four master Docs and 35 migrated active Notion tasks remain previously verified; seven ambiguous ideas remain deferred. The connector exposes no daily write quota/reset meter, so no ClickUp writes were attempted and remaining flagship work stays queued.
- WordPress activity logs show CMFI posts published 15–17 Dec by cron using Paul Chumbow's author identity: “Brotherly Love and Community: Living as the Family of God”, “The Crown of Life: Enduring Trials with Faithfulness”, and “The Crown of Righteousness: Finishing the Race and Loving Christ’s Appearing”. Publication is verified; intended schedule/approval was not independently checked. Current plugin inventories report 9 updates available on CMFI Kenya (including active Hostinger, Rank Math, CAPTCHA, and WooCommerce updates; BuddyPress update is inactive) and 8 on collactgo.com. No plugin or content changes were made. WordPress.com PHP/Core version tools reject both Hostinger-managed sites; verify versions in Hostinger hPanel.
- Hostinger Mail: new Rooted & Rising Limited partnership/grant inquiry from Samuel Thiong'o (16 Dec), Chapala Theological Seminary no-fee training invitation (17 Dec), Millie response (16 Dec), Augustine's weekday conversation request (14 Dec), and Wordfence custom-plugin testing guidance (17 Dec). A non-committal acknowledgement draft for Samuel was saved as INBOX.Drafts UID 9; not sent. Existing Millie drafts UID 5 and UID 8 are duplicates and both preserved; Augustine draft UID 7 remains.
- Gmail Primary and Business profile calls returned empty results and inbox search rejected the linked-account IDs. Gmail state could not be verified and no Gmail draft was created. HubSpot connected-user response says onboarding is incomplete; previous 84-contact/60-company/0-deal counts are historical, not refreshed. No CRM changes. Metricool connector unavailable.
- Notion Operations HQ and Automation & Integration Register updated with this audit snapshot. No Notion source task, ClickUp task, calendar event, CRM record, production WordPress content, or social post was changed. No tested end-to-end event-driven sync exists; scheduled reviews are not real-time sync.


## Daily executive review — 19 December 2026

- ClickUp read-only task filter (due on/before 26 Dec, open only) returned 13 tasks: 12 overdue and one due today (Northstar patient access redesign, 19 Dec). All 13 returned tasks have no assignee. The last full workspace-wide unassigned count remains 42/44 from the previous complete snapshot; a fresh all-open task count is pending. Workspace custom-field inventory remains empty. Dashboard search returned zero native dashboards. The four master Docs and 35-task Notion migration remain previously verified; seven ambiguous tasks remain deferred. The ClickUp connector exposes no daily write quota/reset meter; the daily write reset cannot be confirmed, so no ClickUp writes were attempted. Outstanding work remains queued.
- ClickUp task readback confirms the WordPress security task still requires PHP/Core verification on both production sites, restore testing and smoke tests. Its evidence records a Hostinger automatic backup at 06:00 EAT on 14 Dec and successful updates to 13 active CMFI plugins. Northstar patient access redesign remains active, high priority, unassigned and due 19 Dec. RKC fee-decision task remains open and unassigned; its existing Notion source link is retained.
- WordPress plugin inventories on 19 Dec: CMFI Kenya 39 plugins (26 active, 13 inactive), nine updates available; collactgo.com 17 active plugins, eight updates available. No updates were applied. CMFI activity log records a scheduled post published 18 Dec, “A Life with Purpose: Let God’s Word Shape Your Goals”; WordPress cron is the actor and Paul Chumbow is the post author. This verifies publication, not prior editorial approval. Collactgo activity log records new update availability for WooCommerce and PDF Invoices & Packing Slips. Hostinger-managed PHP/Core version checks remain unavailable through the WordPress.com hosting tools.
- Gmail is now accessible. Primary inbox search shows new unread LinkedIn notifications and a Jobgether remote-roles digest; an important RKC thread has a follow-up from Chanelle dated 18 Dec. The existing Gmail RKC draft asking for refund/withdrawal terms and final application deadlines remains saved and was not duplicated. Business inbox includes Metricool product news, LinkedIn notifications and a Google Search Console achievement email reporting 10 clicks for cmfikenya.com in 28 days (dated 18 Dec). No Gmail message was sent, deleted, relabelled or unsubscribed.
- Hostinger Mail admin@cmfikenya.com inbox has unread Wordfence guidance (17 Dec), a Chapala Theological Seminary no-fee training invitation (17 Dec), the Rooted & Rising partnership/grant inquiry (16 Dec), Millie's response (16 Dec), Augustine Makau's conversation request (14 Dec), and the Popup Maker advisory (14 Dec). Existing drafts include Rooted & Rising UID 9, Millie UID 8 and UID 5 (duplicate pair preserved), Augustine UID 7, Nur UID 6, and Francis UID 4. No new duplicate draft was created; no message was sent, deleted, moved or marked read.
- Google Calendar is owner-accessible. The 19–26 Dec window contains the established nine recurring work blocks each day in Africa/Nairobi; no confirmed external appointments were identified in the returned events. No calendar events changed.
- Notion Operations HQ and Automation & Integration Register updated with this snapshot. GitHub implementation documentation updated. HubSpot onboarding check returns NOT_STARTED; historical CRM counts are not a fresh snapshot. No CRM records changed. Metricool connector remains unavailable; its email newsletter does not establish a connected analytics account.
- Event-driven sync remains unconfigured. The automation event-source discovery endpoint returned NOT_FOUND, and no complete deduplication/retry/audit test is available. Scheduled briefings remain review workflows, not real-time synchronization. Lovable knowledge remains at 9,962/10,000 characters and was left unchanged to avoid truncation.

No production WordPress content/settings, CRM records, social posts, Notion source task records, calendar events or email messages were changed. No emails were sent.


## 19 December 2026 — full platform audit and implementation follow-through

### ClickUp state and task control
- The daily write allowance was available during this run: seven existing task statuses were updated to Waiting / Blocked, the Francis Mlelwa task was already Waiting / Blocked, and two new non-duplicate tasks were created and read back.
- Post-write snapshot: 46 open tasks, 44 unassigned, 12 overdue and one due today (Northstar patient access redesign). No owner or due date was invented.
- New task: Refresh CMFI Kenya homepage and Sermons page to the latest verified 13 December message — https://app.clickup.com/t/123rgxuf5t3.
- New task: Integrate verified Heinrich Alaka scouting case study into Chumbow Lab portfolio — https://app.clickup.com/t/123rgxuf5t4.
- Seven status changes reflect real blockers: full backup/restore and Hostinger hPanel, PHP/Core verification, Wordfence auto-upgrade verification, RKC decision and document submission, Hostinger Agent Plus renewal, and Google/Notion security authorisation. Francis's reply was already sent; leadership referral remains outstanding.
- Notion HQ Tasks remains 55 records (38 Not started, 4 In Progress, 13 Done). 35 active tasks remain migrated; seven ambiguous/unlinked playbook ideas remain in Notion. All Notion source records and the existing Professional Services Space remain preserved.

### WordPress / CMFI Kenya
- Current CMFI inventory: 39 plugins (26 active, 13 inactive), eight active updates and one inactive BuddyPress update. collactgo.com: 17 active plugins, eight updates.
- CMFI Wordfence is 9.2.1; Popup Maker is inactive at 1.25.0, outside the advisory's affected 1.17.1–1.24.0 range.
- Homepage still labels the 13 Dec message as “THIS SUNDAY'S MESSAGE” on 19 Dec. Sermons page says “FEATURED SERMON · 6 DECEMBER 2026” while its lead image is from 13 Dec. The 13 Dec sermon is https://cmfikenya.com/crowns-rewards-and-the-christian-race/. The 18 Dec article is a related article, not a new Sunday sermon.
- Events page contains no Crowns Day promotion; the Crowns Day Announcement plugin is inactive.
- No full files-and-database backup/restore path is verified for both sites. Hostinger hPanel is not connected; Jetpack Backup did not expose a plan. No production edits or plugin updates were applied.
- General settings show public registration enabled with Subscriber as default; admin email is paulchumbow57@gmail.com while SMTP sender is admin@cmfikenya.com. GTranslate is inactive. FluentSMTP and form 245 have not had an end-to-end test.

### SEO and analytics
- CMFI OpenSEO: 50 pages, 29 findings (18 long titles, 10 long meta descriptions, one page-limit warning; 277 URLs not crawled).
- collactgo.com: 50 pages, 200 findings (48 missing H1, 48 thin content, 48 duplicate content, 47 short meta descriptions, six long titles, one long description, one slow response, one page-limit warning; 248 URLs not crawled). The older one-page 503 finding is historical; the latest audit did not report a site-wide server error.
- Chumbow Lab portfolio: 30 pages, 23 findings (13 long titles, six long meta descriptions, one thin /blog page, two canonicalized contact variants and one heading-order issue).
- OpenSEO Search Console and Analytics integrations are not connected for these projects.
- Lovable analytics (21 Nov–19 Dec): 106 visitors, 233 pageviews, 2.2 pageviews per visit; latest seven days: five visitors and five pageviews. Lovable project status is needs_attention / out_of_credits; no portfolio code or deployment was changed.

### Football scouting assets
- Four GitHub SVG assets were corrected and fetched back successfully: landscape and vertical player-attributes cards now use confirmed role, club, height, weight and experience details and explicitly state that match statistics/independent ratings were not supplied. Career-history and recruitment-contact footers no longer show the unverified CHUMBOWLAB.COM domain.
- The public Lovable portfolio has no scouting route/reference. Integration remains blocked by Lovable credits. The recruitment contact card still contains player contact details; verify player consent before wider distribution.

### Other connected systems
- Asana: nine assigned operating tasks; six overdue, one due today and two future. Profile, case-study and timezone work remains open.
- Trello: nine private boards exist with overlapping executive/project/career structures; Executive Office last activity is 7 Dec. No Trello cards or boards were changed.
- Upwork: identity verified, 17 Connects (13 free, 4 paid), zero active contracts and zero invitations. No proposals submitted in this review.
- HubSpot CONTACT, COMPANY and DEAL read/write access is available; no CRM records changed and current record counts were not refreshed in this pass. Metricool connector remains unavailable.

### Implementation limitations and safety
- Four native ClickUp Docs were previously verified. Attempts to append the current audit to all four Docs returned Access denied; no Doc update is claimed.
- Native dashboard creation remains unavailable; custom fields remain blocked by FIELD_073; no native templates or event-driven automations were enabled.
- No email was sent, no calendar event changed, no CRM record changed, no social post published, and no production WordPress content/settings were changed.


## 19 December 2026 — final reconciliation after additional platform checks

- Final ClickUp snapshot after four new task creations: 48 open tasks, 46 unassigned, 12 overdue and one due today. Four new non-duplicate tasks track (1) CMFI homepage/Sermons page date mismatch, (2) Heinrich Alaka scouting portfolio integration, (3) Collactgo Featured Catalog image-only filtering, and (4) CMFI English/Swahili support.
- ClickUp daily MCP limit reached 100/100 during the final readback; connector reported retry after approximately 23h52. No further ClickUp calls were made. Final readback of all newly created tasks and remaining flagship writes are queued.
- Attempts to append this audit to the four existing native ClickUp Docs returned Access denied. Existing Docs remain previously verified; no document update is claimed.
- Collactgo homepage Featured Catalog uses a latest-eight-products shortcode, not an image-only query. The separate New Arrivals section uses the same shortcode and must remain unchanged. Product-query response does not expose image metadata; WordPress code deployment is unavailable for the current site. No product records or production page content were changed.
- CMFI GTranslate is inactive and the site language is en_GB; English/Swahili coverage is not verified. A task now tracks a human-reviewed bilingual experience. No automatic translation was enabled.
- HubSpot current read-only snapshot: 89 contacts, 63 companies and zero deals. Newest records include apparent vendor/newsletter senders (Microsoft Azure, LinkedIn, Adobe, Zapier and Google Business Profile); this is an unconfirmed classification. No CRM records changed.
- Asana notes updated with portfolio analytics, Upwork status, CMFI case-study status, portrait audit and calendar/timezone evidence; no Asana task was marked complete because acceptance criteria remain open.
- Trello inventory: nine private boards with overlapping executive/project/career structures; Executive Office last activity 7 Dec. No board/card changed. Upwork: identity verified, 17 Connects (13 free, 4 paid), zero active contracts and zero invitations; no proposals submitted.
- No email sent, no calendar event changed, no CRM record changed, no social post published and no production WordPress content/settings changed.


## 19 December 2026 — final connected-platform coverage

- Dropbox searches for CMFI Kenya delivery reports, Heinrich Alaka scouting assets, Founder Operations Hub case-study material and Paul Chumbow CV/portfolio evidence returned no matching files. No Dropbox files changed.
- Slack searches across accessible public/private channels and DMs for CMFI, Collactgo, scouting and Chumbow Lab from 12–19 Dec returned no matching messages. No Slack messages changed.
- Calendly current-user lookup returned an internal connector error; the last verified account-level timezone mismatch remains unresolved. No booking or calendar changes were made.
- A new ClickUp task now tracks CMFI English/Swahili support because GTranslate is inactive and bilingual coverage is not verified. No automatic translation was enabled.
- ClickUp final snapshot remains 48 open, 46 unassigned, 12 overdue and one due today. The connector's 100/100 daily limit was reached; final readback of the latest task batch is queued until reset.

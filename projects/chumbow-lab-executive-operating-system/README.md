# Chumbow Lab Executive Operating System

**A practical operating model for founder support, executive coordination, digital operations and client delivery.**

> Clarity · Control · Execution

This is a documented workspace architecture implemented in ClickUp by Paul Chumbow under the Chumbow Lab identity. It is designed to make work visible, accountable, evidence-led and manageable without pretending that a task board alone creates operational maturity.

## Architecture

The connected ClickUp workspace uses four dedicated operating Spaces plus a Personal Operations folder:

| Area | Scope |
|---|---|
| Executive Office | Daily briefings, inbox follow-ups, meetings, decisions, stakeholder coordination, executive projects and reviews |
| CMFI Kenya | Website operations, technical change control, SEO, content, communications, leadership administration and ministry reporting |
| Chumbow Lab | Client growth, onboarding, client delivery, WordPress builds, AI automation, portfolio and authority content |
| Career & Opportunities | Applications, freelance proposals, networking, interviews and professional learning |
| Personal Operations | Daily priorities, weekly planning, personal projects and recurring responsibilities; represented as a folder within Executive Office due to workspace Space limits |

The pre-existing Professional Services Space was retained intact. Its client and engagement records were not migrated or removed during the initial build.

## Management system

The standard workflow is:

Backlog → Ready → In Progress → Waiting / Blocked → In Review → Completed → Closed

Status describes the stage of work. Risk is assessed separately.

A material task should include:
- A clear outcome and context
- An accountable owner
- A due date where applicable
- Priority and risk
- Definition of done / acceptance criteria
- Dependencies and next action
- Source or evidence link

## Executive cadence

**Daily:** priorities, overdue commitments, upcoming deadlines, meetings, decisions, important correspondence, blockers and unassigned work.

**Weekly:** outcomes, missed commitments, risk changes, decisions required, capacity and next-week priorities.

**Monthly:** strategic objectives, delivery quality, recurring bottlenecks and evidence-backed improvement.

## Governance

- Preserve source records and maintain traceability.
- Do not delete, merge, archive or migrate legacy records without explicit approval.
- Keep sensitive personal, client, ministry, financial and authentication information out of broadly visible task descriptions.
- Review AI-generated summaries and extracted actions before they become commitments.
- Require a verified restore point, change record, test and rollback plan before production website changes.
- Public case studies must be authorised, accurate and explicit about prototype versus production status.

## Cross-platform source-of-truth model

| Platform | Authoritative role |
|---|---|
| ClickUp | Execution, tasks, project status, owners, due dates and dependencies |
| Notion | Durable knowledge, SOPs, meeting records, architecture and governance |
| Gmail | Original correspondence |
| Google Calendar | Scheduled commitments and meeting events |
| GitHub | Code, issues, pull requests and technical evidence |
| WordPress | Published website content and live site state |
| HubSpot | CRM contacts, companies, deals and relationship records |
| Metricool | Social scheduling and analytics after channels are connected |
| Hostinger | Hosting, DNS, mailboxes and infrastructure controls |

These links do not imply automatic two-way synchronisation. Each platform remains authoritative for its own records; information is transferred only through reviewed workflows.

## Implementation evidence and limitations

The ClickUp architecture includes:
- Four new operating Spaces
- A Personal Operations folder
- Thirteen folders and twenty-seven lists
- Five pinned operational views
- Eight operating tags
- An active ClickUp AI Skill: **Chumbow Lab Executive Operations Standard**

Premium SVG identity assets are stored in the assets/clickup-icons/ directory.

**Important implementation boundaries:** Native ClickUp Doc creation returned Access denied in the connected workspace session. Native Dashboard creation was not exposed by the available connected operation catalog, so pinned list views are used for navigation. HubSpot's goal is set to manageSalesPipeline but onboarding remains incomplete; Metricool has no social network connected; Google Calendar metadata reports UTC while some event instances explicitly use Africa/Nairobi. No live event-driven two-way integrations or automatic external-message/calendar actions were enabled as part of this build.

## Public evidence and further context

- [Chumbow Lab portfolio](https://paulchumbow254.lovable.app)
- [GitHub profile](https://github.com/chumbowlab)
- [CMFI Kenya](https://cmfikenya.com)
- [LinkedIn](https://www.linkedin.com/in/paul-chumbow)
- [Notion operating system record](https://app.notion.com/p/42f695e7a371812eb73efd20b7ed0e0c?pvs=204)

**Owner:** Paul Chumbow · Chumbow Lab · Nairobi, Kenya  
**Tagline:** Turning Ideas Into Systems That Work.


## Operating system update — 7 December 2026

The Notion Operations HQ now contains the [Executive Operating System Integration Blueprint](https://app.notion.com/p/42f695e7a371812eb73efd20b7ed0e0c?pvs=204), and its integration register and source-of-truth decision have been updated. ClickUp is the target execution system; Notion remains the knowledge and governance layer. Existing Notion tasks and Professional Services client records are preserved pending reconciliation.

Two recurring ChatGPT operations automations have been created:
- Daily Executive Briefing — starts 8 December 2026, approximate 08:00 Africa/Nairobi. [Automation](https://chatgpt.com/automations/6b1688de36dc81919847a53ea6d008f2)
- Weekly Operations Review — starts Monday 14 December 2026, approximate 08:00 Africa/Nairobi. [Automation](https://chatgpt.com/automations/6b1688e397f88191a0b00e7c6825b43b)

These scheduled reviews can prepare Gmail drafts and reconcile clearly matching records where tools permit, but they are not a real-time two-way sync. They do not send emails, invite calendar attendees, change CRM records, publish social content or modify production websites without review.

Outstanding: native ClickUp dashboards, native master Docs, custom fields, migration of active Notion tasks, and a tested event-driven sync provider/webhook layer. ClickUp's daily connector limit was reached during this implementation; no pending feature is represented as complete.

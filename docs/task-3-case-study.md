# Task 3 — CRM / Client Management Dashboard UI

## Project overview
**Northstar CRM** is a responsive B2B CRM concept for a small creative agency. It centralizes lead acquisition, sales pipeline visibility, client engagement and follow-up execution in one workspace.

## Problem
Small agencies often track prospects across spreadsheets, email threads and personal reminders. This fragments context, makes pipeline health difficult to understand and causes follow-ups to slip.

## Goals
- Make lead status and estimated opportunity value easy to scan.
- Keep company/contact details and next actions connected.
- Give account owners a clear view of client engagement.
- Make daily follow-up work actionable and easy to complete.

## Main screens / views
1. **Overview dashboard** — KPI cards, lead pipeline, lead-source breakdown, recent leads and today's follow-ups.
2. **Leads & pipeline** — searchable/filterable lead table with contact, service, estimated value, stage and next follow-up.
3. **Clients & accounts** — client directory and selected account detail with primary contact, project status, account owner, last interaction, next milestone and notes.
4. **Tasks & follow-ups** — today/upcoming/overdue/completed views with due date, owner, priority and status.
5. **Add lead modal** — captures company, contact, service, estimated value and pipeline stage.

## Workflow logic
A new opportunity enters the **New** stage. After initial outreach it moves to **Contacted**, then **Qualified**, **Proposal**, and finally **Won** or **Lost**. Each lead carries an owner and a next follow-up date/time. Once a lead becomes a client, its active project and engagement health are visible in the client directory. Tasks connect daily work to the pipeline so calls, proposal emails and check-ins are not lost.

## UX decisions
- A persistent left navigation separates the four core work areas without hiding context.
- KPI cards surface the most important business signals before detailed data.
- Consistent stage labels make pipeline progress visible at a glance.
- Tables use clear column labels and restrained status tags to support quick scanning.
- Search and status filters reduce effort when the lead/client list grows.
- Follow-up checkboxes provide immediate completion feedback.
- Responsive layout collapses the sidebar into horizontal navigation on smaller screens.
- High-priority tasks use a distinct status tag to make urgent actions noticeable.

## Visual system
- Primary: indigo/teal accents for navigation, primary actions and selected states.
- Background: very light neutral grey to separate workspace surfaces.
- Cards: white with subtle borders and rounded corners.
- Typography: clean sans-serif with clear hierarchy and compact metadata.
- Status colors: restrained blue for new, amber for contacted, green for positive progress and red for overdue/high-priority states.

## Interaction notes
The web prototype supports navigation between views, adding a lead, searching and filtering lead/client tables, and marking tasks complete. Export/import and deeper client profile actions are illustrative demo actions. All names, companies, monetary values, dates, metrics and activity records are fictional sample data. The prototype does not connect to a real CRM, send messages, store data on a server or create real reminders.

## Canva visual design
[Edit the five-page CRM dashboard UI](https://www.canva.com/d/NFER9YcLmlsPoO1) | [View design](https://www.canva.com/d/tZXykCs8ig82vRN). The committed Canva design contains five pages: dashboard workflow summary, Leads & Pipeline, Clients & Accounts, and Tasks & Follow-ups. The new screens include sample lead stages and table, client directory and selected account panel, and follow-up task table with due dates and priority. All data is illustrative. These pages are editable layouts, not a live CRM or a wired clickable prototype.

## QA checklist
- [x] Desktop dashboard layout
- [x] Responsive web navigation and card layout
- [x] View switching
- [x] Add-lead validation and insertion
- [x] Lead/client search and lead status filter
- [x] Task completion interaction
- [x] Sample-data and demo-only disclosure
- [x] Canva overview, Leads, Clients and Tasks views created and committed
- [ ] Final human visual inspection of all Canva page previews and mobile behavior

## Deliverables
- Live prototype: `https://abhisingh222.github.io/FUTURE_UIUX_01/task-3/`
- Source: `task-3/index.html`
- This case study: `docs/task-3-case-study.md`

## Real-world agency use case
A small agency owner can review new opportunities each morning, assign or follow up with prospects, monitor proposals, identify clients needing attention and complete daily outreach from one dashboard. The information architecture can later be extended with role permissions, real integrations, activity history, reporting and persistent storage.

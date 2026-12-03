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
3. **Clients** — client directory with active project, last activity and engagement health.
4. **Tasks & follow-ups** — checkable task list and upcoming reminders.
5. **Add lead modal** — captures company, contact, service, estimated value and pipeline stage.

## Workflow logic
A new opportunity enters the **New** stage. After initial outreach it moves to **Contacted**, then **Proposal**, and finally **Won** when the work is confirmed. Each lead carries an owner and a next follow-up date/time. Once a lead becomes a client, its active project and engagement health are visible in the client directory. Tasks connect the daily work to the pipeline so that calls, proposal emails and check-ins are not lost.

## UX decisions
- A persistent left navigation separates the four core work areas without hiding context.
- KPI cards surface the most important business signals before the detailed data.
- The pipeline uses consistent stage labels and compact lead cards to make progress visible at a glance.
- Tables use clear column labels and restrained status tags to support quick scanning.
- Search and status filters reduce effort when the lead/client list grows.
- Follow-up checkboxes provide immediate completion feedback.
- Responsive layout collapses the sidebar into a horizontal navigation on smaller screens.
- High-priority tasks use a distinct status tag to make urgent actions noticeable.

## Visual system
- Primary: Indigo blue for navigation, primary actions and selected states.
- Background: cool light grey to separate workspace surfaces.
- Cards: white with subtle borders and rounded corners.
- Typography: system sans-serif with clear hierarchy and compact metadata.
- Status colors: neutral blue for new, amber for contacted, green for proposal/won, red for at-risk or high-priority states.

## Interaction notes
The prototype supports navigation between views, adding a lead, searching and filtering lead/client tables, and marking tasks complete. Export/import and deeper client profile actions are illustrative demo actions. All names, companies, monetary values, dates, metrics and activity records are fictional sample data. The prototype does not connect to a real CRM, send messages, store data on a server or create real reminders.

## Canva visual design draft
[Edit the CRM dashboard UI draft](https://www.canva.com/d/aq5eM1uPtZ9jYCt) | [View design](https://www.canva.com/d/vDkISwBoBrctWpj). The generated Canva design currently contains one overview dashboard page. Separate Leads, Clients and Tasks views plus responsive states still need to be added and reviewed.

## QA checklist
- [x] Desktop dashboard layout
- [x] Responsive navigation and card layout
- [x] View switching
- [x] Add-lead validation and insertion
- [x] Lead/client search and lead status filter
- [x] Task completion interaction
- [x] Sample-data and demo-only disclosure
- [ ] Expand the Canva dashboard draft into Leads, Clients and Tasks views; review responsive states and interactions

## Deliverables
- Live prototype: `https://abhisingh222.github.io/FUTURE_UIUX_01/task-3/`
- Source: `task-3/index.html`
- This case study: `docs/task-3-case-study.md`

## Real-world agency use case
A small agency owner can review new opportunities each morning, assign or follow up with prospects, monitor proposals, identify clients needing attention and complete daily outreach from one dashboard. The information architecture can later be extended with role permissions, real integrations, activity history, reporting and persistent storage.

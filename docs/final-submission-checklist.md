# Final Internship Submission Checklist — UI/UX Design

This document tracks the three tasks in the Future Interns UI/UX Design handbook. Canva is being used as the alternative design tool because Figma access/tool quota was unavailable. Canva drafts now exist, but their completeness and prototype interactions still require review.

## Task deliverables

| Task | Required deliverable | Current artifact | Non-Figma status |
|---|---|---|---|
| 1 — Local Service Business Website Redesign | Homepage, service page, contact/lead page, rationale | Live website, source, case study, rationale, Canva one-page website UI draft | Code prototype tested by user; Canva draft needs multi-page coverage and visual review |
| 2 — Mobile App UI for Appointment Booking | Onboarding, service/specialist, date/time, confirmation, rationale | Live interactive booking prototype, case study, Canva six-page mobile UI draft | Six pages created; contact details and final confirmation screen need coverage/review |
| 3 — CRM / Client Management Dashboard UI | Lead pipeline, client list, task/follow-up screens, rationale | Responsive CRM prototype, case study, Canva one-page dashboard UI draft | Code prototype tested by user; Canva draft needs separate view coverage and visual review |

## Links

- Task 1 live site: https://abhisingh222.github.io/FUTURE_UIUX_01/
- Task 1 case study: https://github.com/abhisingh222/FUTURE_UIUX_01/blob/main/docs/task-1-case-study.md
- Task 1 rationale: https://github.com/abhisingh222/FUTURE_UIUX_01/blob/main/docs/design-rationale.md
- Task 1 Canva UI draft (edit): https://www.canva.com/d/w1TCic5-eUAuCTa
- Task 1 Canva UI draft (view): https://www.canva.com/d/RXgBPy6ACkVcIBi
- Task 2 live prototype: https://abhisingh222.github.io/FUTURE_UIUX_01/task-2/
- Task 2 case study: https://github.com/abhisingh222/FUTURE_UIUX_01/blob/main/docs/task-2-case-study.md
- Task 2 design specification: https://github.com/abhisingh222/FUTURE_UIUX_01/blob/main/docs/task-2-figma-design-spec.md
- Task 2 Canva UI draft (edit): https://www.canva.com/d/N3Paa-KDLKM_Ipl
- Task 2 Canva UI draft (view): https://www.canva.com/d/x54NyX2cguyju9l
- Task 3 live prototype: https://abhisingh222.github.io/FUTURE_UIUX_01/task-3/
- Task 3 case study: https://github.com/abhisingh222/FUTURE_UIUX_01/blob/main/docs/task-3-case-study.md
- Task 3 Canva UI draft (edit): https://www.canva.com/d/aq5eM1uPtZ9jYCt
- Task 3 Canva UI draft (view): https://www.canva.com/d/vDkISwBoBrctWpj

## Remaining before submission

### Canva design follow-up
- [ ] Task 1: expand the current one-page Canva website draft into separate homepage, services and contact/estimate pages; review mobile layouts and navigation.
- [ ] Task 2: review the six-page Canva mobile draft; add/confirm contact-details validation and final appointment-confirmation screens; verify the complete flow.
- [ ] Task 3: expand the current one-page Canva dashboard draft into overview, leads, clients and tasks/follow-ups views; review responsive layout and interactions.
- [ ] Check all Canva designs visually in the editor and confirm the shared links open for reviewers.
- [ ] Replace remaining Figma-only wording/links in documentation if Canva is accepted by the evaluator.

### Account / portal actions
- [ ] Confirm the official portal's per-task repository naming requirement. The handbook specifies `FUTURE_UX_TaskNumber` (for example `FUTURE_UX_02`); the selection email previously referenced `FUTURE_UIUX_01`. Do not rename or split repositories until the portal instructions are checked.
- [ ] Confirm the portal opening date and submit each required task through the official portal using the candidate credentials. Never publish candidate IDs or private offer-letter details in a public repository.
- [ ] Confirm each repository is public and accessible to reviewers.
- [ ] Save the final submission confirmation/receipt.

## Final browser QA (perform on desktop and mobile)

### Task 1
- [ ] Homepage loads without broken assets.
- [ ] Header navigation opens Home, Services and Contact.
- [ ] Primary CTAs lead to the intended contact/lead section.
- [ ] Service enquiry preselection works.
- [ ] Required-field and invalid-email feedback is visible.
- [ ] Mobile menu opens/closes and layout has no horizontal overflow.
- [ ] Footer links work.

### Task 2
- [ ] Welcome/onboarding entry works.
- [ ] Select a service and specialist.
- [ ] Select a future date and an available time slot; unavailable slot cannot be selected.
- [ ] Enter address and valid contact number.
- [ ] Review booking and reach confirmation.
- [ ] Invalid phone number is rejected.
- [ ] Confirm that this is a demo only: no real booking or server-side data storage.

### Task 3
- [ ] Overview, Leads, Clients and Tasks navigation switches views.
- [ ] Add-lead form rejects an empty company name and inserts a valid lead.
- [ ] Lead search and status filter work.
- [ ] Client search works.
- [ ] Task checkbox updates completion state and remaining-task count.
- [ ] Mobile layout remains usable without horizontal overflow.
- [ ] Confirm that all names, figures and records are fictional sample data.

## Honest scope and limitations
The three prototypes are front-end demonstrations. They do not connect to a production backend, send messages, create real appointments, persist CRM data, or schedule real reminders. Sample business names, contacts, prices, dates, ratings, pipeline metrics and availability are illustrative. Do not describe these demos as production systems.

## Submission readiness rule
A task is ready to submit only after its required design deliverable is complete and reviewed (or the official evaluator confirms a code prototype is acceptable), the live link is checked in a browser, the repository naming requirement is met, and the official portal submission is completed. The Canva links currently point to draft designs, not final verified prototypes.

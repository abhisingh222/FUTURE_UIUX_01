# QA Notes and Prototype Limitations

## Evidence currently available
- Task 1 website and key responsive interactions were manually checked by the user. The user confirmed the Home, Services and Contact / Estimate path. The enquiry form is a front-end demonstration.
- Task 2 user confirmed the end-to-end booking flow worked in their browser through the appointment-confirmation state. The flow is a front-end demonstration only.
- Task 3 user confirmed the dashboard, Leads / Clients views, search/filters and Add Lead form during browser checks. The CRM prototype is a front-end demonstration only.
- The latest Canva Task 2 design has eight pages: welcome, service, specialist, date/time, address, review, contact details and request confirmation. The date and Noida sample address are consistent.
- The latest Canva Task 3 design has five pages: dashboard workflow summary, Leads & Pipeline, Clients & Accounts, and Tasks & Follow-ups. The new pages contain illustrative records and formatted text hierarchy.
- The Canva Task 1 design has six pages: original homepage visual, desktop services/booking, desktop contact/estimate, mobile homepage, mobile services and mobile contact/estimate. The user supplied desktop/mobile screenshots covering Home, Services and Contact/Estimate; screenshot-based visual review is complete and the user accepted the design. The public Canva reviewer link and in-editor click wiring have not been independently verified.
- GitHub Pages deployment for the latest code commit `0987d458a10701faec917738bbf8b1de3b92b4c1` completed successfully (workflow run #64). Documentation updates made after that deployment will trigger a fresh deployment; this documentation-only change does not alter the site source.

## What this QA note does not claim
- It does not claim automated browser testing.
- It does not claim production readiness, backend integration, data persistence, email delivery, real appointment booking or real reminders.
- It does not claim the Canva pages are fully wired clickable prototypes.
- It does not claim Figma prototypes are complete.
- A successful GitHub file fetch is not proof that GitHub Pages has finished deploying.

## Final checks to run
Open the live links from the final submission checklist in a fresh browser tab. Test the listed user journeys on desktop and a narrow mobile viewport. Before portal submission, independently open the Canva public view link as a reviewer. The submitted screenshots were reviewed in chat; do not describe that as a verified external link test. If any site source changes are made, retest the affected flow and verify the GitHub Pages deployment before submitting.

# QA Notes and Prototype Limitations

## Evidence currently available
- Task 1 website and key responsive interactions were manually checked by the user. The user confirmed the Home, Services and Contact / Estimate path. The enquiry form is a front-end demonstration.
- Task 2 user confirmed the end-to-end booking flow worked in their browser through the appointment-confirmation state. The user reached the final review step. On 4 Dec 2026, contact validation was tightened in code to require a name of at least two alphabetic characters (allowing spaces, apostrophes, periods and hyphens) and exactly 10 digits; the phone input is limited to 10 characters. GitHub Pages workflow run #73 completed successfully. The flow remains a front-end demonstration only.
- Task 3 user confirmed the dashboard, Leads / Clients views, search/filters and Add Lead form during browser checks. The CRM prototype is a front-end demonstration only.
- The latest Canva Task 2 design has eight pages: welcome, service, specialist, date/time, address, review, contact details and request confirmation. The date and Noida sample address are consistent.
- The latest Canva Task 3 design has five pages: dashboard workflow summary, Leads & Pipeline, Clients & Accounts, and Tasks & Follow-ups. The new pages contain illustrative records and formatted text hierarchy.
- The Canva Task 1 design has six pages: original homepage visual, desktop services/booking, desktop contact/estimate, mobile homepage, mobile services and mobile contact/estimate. The user supplied desktop/mobile screenshots covering Home, Services and Contact/Estimate; screenshot-based visual review is complete and the user accepted the design. The user confirmed the public Canva reviewer link opens and that the visible pages and buttons/navigation work.
- GitHub Pages deployment for the Task 2 validation fix commit `7e49c48e0051bc8ec0cc0116e33ad94493c2ad68` completed successfully (workflow run #73).

## What this QA note does not claim
- It does not claim automated browser testing.
- It does not claim production readiness, backend integration, data persistence, email delivery, real appointment booking or real reminders.
- It does not claim the Canva pages are fully wired clickable prototypes.
- It does not claim Figma prototypes are complete.
- A successful GitHub file fetch is not proof that GitHub Pages has finished deploying.

## Final checks to run
Open the live links from the final submission checklist in a fresh browser tab. Test the listed user journeys on desktop and a narrow mobile viewport. Before portal submission, independently open Task 2 and Task 3 Canva public view links as a reviewer. Task 1's public view link and navigation/buttons were confirmed by the user. If any site source changes are made, retest the affected flow and verify the GitHub Pages deployment before submitting.

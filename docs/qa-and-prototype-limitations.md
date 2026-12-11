# QA Notes and Prototype Limitations

## Evidence currently available
- Task 1 website and key responsive interactions were manually checked by the user. The user confirmed the Home, Services and Contact / Estimate path. The enquiry form is a front-end demonstration.
- Task 2 user tested the live booking flow with sample details and confirmed that it reaches the demo confirmation state. The form checks for a name of at least two characters and an Indian mobile number with exactly 10 digits. The update was deployed to GitHub Pages on 4 Dec 2026. This is still a front-end demo; it does not place a real booking or send or save the details.
- Task 3 user confirmed the dashboard, Leads / Clients views, search/filters and Add Lead form during browser checks. The CRM prototype is a front-end demonstration only.
- The latest Canva Task 2 design has eight pages: welcome, service, specialist, date/time, address, review, contact details and request confirmation. The date and Noida sample address are consistent.
- The latest Canva Task 3 design has five pages: dashboard workflow summary, Leads & Pipeline, Clients & Accounts, and Tasks & Follow-ups. The new pages contain illustrative records and formatted text hierarchy.
- The Canva Task 1 design has six pages: original homepage visual, desktop services/booking, desktop contact/estimate, mobile homepage, mobile services and mobile contact/estimate. The user supplied desktop/mobile screenshots covering Home, Services and Contact/Estimate; screenshot-based visual review is complete and the user accepted the design. The user confirmed the public Canva reviewer link opens and that the visible pages and buttons/navigation work.
- GitHub Pages deployment for the Task 2 validation fix commit `7e49c48e0051bc8ec0cc0116e33ad94493c2ad68` completed successfully (workflow run #73).

## What this QA note does not claim
- The checks recorded here are manual checks reported by the user; no automated browser test is being claimed.
- It does not claim production readiness, backend integration, data persistence, email delivery, real appointment booking or real reminders.
- It does not claim the Canva pages are fully wired clickable prototypes.
- It does not claim Figma prototypes are complete.
- A successful GitHub file fetch is not proof that GitHub Pages has finished deploying.

## Final checks to run
Before submitting, open the Task 2 and Task 3 Canva view links as an external reviewer and check that the screens are readable at presentation size. The user has already confirmed the Task 1 Canva view link and the main website flows. If any website code is changed, check the affected journey again and wait for the GitHub Pages deployment to finish.

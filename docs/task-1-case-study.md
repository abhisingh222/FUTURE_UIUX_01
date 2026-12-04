# NivaasCare — Task 1 Case Study

## Project overview
**Brief:** Redesign a local service business website with a strong focus on lead generation and conversion optimization.

**Concept:** NivaasCare is a fictional home-services concept for Delhi NCR. The proposed website helps visitors understand available services and request an estimate.

**Scope:** Homepage, service detail page, contact / lead-capture page, responsive desktop and mobile layouts, and UX rationale.

**Canva visual design:** [Edit website UI](https://www.canva.com/d/7XdsBVL-1NScyLh) | [View design](https://www.canva.com/d/Cr4buFpjXPVBNUO). The committed Canva file contains six pages: original homepage visual, desktop services/booking journey, desktop contact/estimate, mobile homepage, mobile services, and mobile contact/estimate. The desktop/mobile screenshots supplied in chat covering Home, Services and Contact/Estimate were reviewed; the user accepted the design as-is. This is screenshot-based visual review. External reviewer access to the Canva view link and in-editor clickable navigation have not been independently verified.

**Previous Figma file:** [NivaasCare — Figma](https://www.figma.com/design/pftUOxZ0eThvlpzZTweT97)

**Prototype / repository:** [FUTURE_UIUX_01 on GitHub](https://github.com/abhisingh222/FUTURE_UIUX_01)

**Live preview:** [GitHub Pages website](https://abhisingh222.github.io/FUTURE_UIUX_01/)

## Problem statement
People looking for home-service support need to quickly understand what services are offered, what each service covers, whether the provider serves their locality, and how to request an estimate. Vague service descriptions and unclear next steps create friction and can cause visitors to leave before enquiring.

## UX goals
1. Communicate the service and its value immediately.
2. Make the core service categories easy to compare and explore.
3. Place a clear estimate-request action at key decision points.
4. Collect only the details needed to follow up on an enquiry.
5. Keep the experience readable and usable on smaller screens.

## Primary audience and needs
- Busy households comparing local home-service options.
- People preparing for a seasonal refresh or move-in.
- Visitors who know the room or area they need help with but are unsure which service to choose.

These are design assumptions for the concept, not findings from user research.

## Information architecture and flow
1. **Home:** value proposition → service overview → process explanation → estimate CTA.
2. **Services:** service scope and use cases → service-specific enquiry link.
3. **Contact:** selected service (when arriving from a service link) → contact and locality details → enquiry confirmation state.

## Conversion decisions
- **Single primary action:** “Get an estimate” is repeated in the navigation, hero and closing CTA.
- **Progressive detail:** the homepage gives a short overview; the service page provides more context before the visitor commits.
- **Contextual enquiry:** service links pass the selected service into the contact page, reducing repeated decisions.
- **Low-friction form:** name, phone, email, service and locality are required; the message field is optional.
- **Trust through clarity:** the interface explains scope confirmation and next steps rather than fabricating reviews, ratings or certifications.

## Visual and responsive system
- Forest-green and warm-neutral palette communicates calm, care and reliability.
- Manrope headings and DM Sans body text establish a clear hierarchy.
- Repeated spacing, card and CTA treatments make the pages feel like one system.
- Desktop layouts use wider two-column compositions; mobile layouts stack content and collapse navigation.
- Interactive controls include visible keyboard focus and reduced-motion support.

## Accessibility considerations
- Semantic landmarks and headings support navigation.
- Form controls have visible labels and native validation.
- Focus-visible styling supports keyboard users.
- Mobile navigation exposes its expanded state.
- Reduced-motion preferences are respected.

## Success metrics to validate
These are proposed measures, not observed results:
- Homepage hero CTA click-through rate.
- Service-card to contact-page click-through rate.
- Form start-to-completion rate.
- Field-level abandonment and validation error rate.
- Mobile vs desktop enquiry completion.

## Prototype limitations and launch requirements
- NivaasCare, its contact details, service area and operational statements are sample concept content and must be replaced with verified business information.
- The enquiry form is front-end only. It validates fields and displays an explanatory demo state; it does not transmit or store enquiries.
- Before production, connect a secure form endpoint, publish a privacy notice, verify service coverage and scope, and test the booking process with real users.

## Validation checklist
- [x] Homepage, service page and contact / lead page exist in the live web prototype.
- [x] Service-specific links lead to the contact form with the selected service prefilled.
- [x] Required fields and native form validation are present.
- [x] Mobile navigation and responsive layouts are implemented.
- [x] UX rationale and project documentation are included.
- [x] User confirmed the main web navigation and contact/estimate path in browser checks.
- [x] Canva six-page website design created and committed, including desktop and mobile services/contact screens.
- [x] Review the desktop/mobile screenshots supplied in chat for Home, Services and Contact/Estimate; user accepted the design as-is.
- [ ] Independently verify the public Canva view link opens for an external reviewer; in-editor click wiring is not verified.
- [ ] Official Task Submission Portal submission.

## Official internship submission requirements
The selection email instructs the intern to create the public repository **FUTURE_UIUX_01**, upload design files/prototypes/resources, and submit the repository link through the official task submission form. It also requires sharing the offer letter on LinkedIn, tagging Future Interns and using **#futureinterns**. The handbook says all completed tasks must be submitted only through the official Task Submission Portal using the CIN ID. It separately specifies the UI/UX repository naming pattern **FUTURE_UX_TaskNumber**. Because the selection email explicitly names FUTURE_UIUX_01, confirm the conflict in the portal instructions before changing the repository name.

**Current handoff:** The public repository, responsive web prototype and GitHub Pages deployment are in place. The six-page Canva design has received screenshot-based desktop/mobile review and was accepted by the user. External reviewer-link access and official portal submission remain unverified.

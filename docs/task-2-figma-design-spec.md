# Task 2 — NivaasCare Mobile UI Design Specification

## Purpose
This document describes the eight-screen Canva visual design for the NivaasCare appointment-booking concept and how it relates to the separate interactive web prototype hosted on GitHub Pages.

## Design direction
- Product: NivaasCare, a fictional Delhi NCR home-services concept.
- Format: mobile portrait screens, 375 × 794 px Canva page frames.
- Visual tone: calm, clear and approachable.
- Palette: deep green for primary actions and selected states; warm off-white backgrounds; pale mint panels; dark ink headings; muted grey supporting text; small warm-gold accents.
- Typography: clean sans-serif with clear heading, body and label hierarchy.
- Components: service cards, specialist cards, progress indicators, date/time selection, address fields, review rows, contact fields and confirmation messaging.

## Eight-screen sequence

### 1. Welcome
- NivaasCare brand header and home-interior visual.
- Main heading: “Welcome to NivaasCare”.
- Supporting line: “Book home services with care”.
- Primary action: “Continue as guest”.
- Secondary action: “Sign in”.
- “Sample booking flow” note.

### 2. Choose a service
- Service choices: Home Cleaning, Meal Preparation, Handyman Support and Garden Care.
- Each choice uses an icon, short description and selected/unselected state.
- Continue action moves the visual flow forward.

### 3. Choose a specialist
- Fictional profiles: Priya Kapoor, Arjun Mehta, Leah Chen and Ravi Menon.
- Role descriptions, illustrative ratings and sample review counts are shown.
- The selected specialist is visually highlighted.
- The screen explicitly identifies profiles and ratings as fictional/illustrative.

### 4. Pick a date and time
- December 2026 calendar and selectable time slots.
- Unavailable time slots are visually disabled.
- The selected sample date is Wednesday, 16 December 2026, with 10:30 selected.
- Availability is illustrative and is not connected to a live calendar.

### 5. Service address
- Address line 1, optional address line 2, town/city and postcode fields.
- A separate panel shows the illustrative sample address: Sector 62, Noida, Uttar Pradesh 201309.

### 6. Review your request
- Summary of Home Cleaning, Priya Kapoor, Wednesday, 16 December 2026, 10:30 AM and the Sector 62, Noida sample address.
- A notice states that this is an illustrative request and no booking is confirmed yet.

### 7. Contact details
- Full name, Indian mobile number and optional email are displayed as sample details.
- The screen states that the details are shown for the sample request only and that no data is submitted.

### 8. Demo confirmation
- Heading: “Demo request complete”.
- Repeats the same sample service, specialist, date, time and address as the review screen.
- Disclaimer states that the screen does not create a real booking or send customer data.

## Consistency and presentation checks
- Keep the same selected date/time on screens 4, 6 and 8: Wednesday, 16 December 2026 at 10:30 AM.
- Keep the sample address consistent on screens 5, 6 and 8.
- Keep fictional-profile and illustrative-availability disclosures visible.
- Keep the confirmation language clearly demo-only; do not imply a real appointment was booked.
- Check text fit, readable labels, button visibility and spacing at mobile presentation size.
- The Canva pages are visual layouts. The separate GitHub Pages prototype provides the interactive booking flow.

## Interactive prototype
The live prototype is in `task-2/index.html`. It is a front-end demonstration with selectable services and specialists, date/time selection, address and contact validation, a review step and a demo confirmation state. It does not authenticate users, check real provider availability, process payments, notify specialists, create appointments, or transmit/store entered personal information.

## Scope and limitations
All service details, specialist names, ratings, dates, time slots and contact information are illustrative. The audience is an assumed target group, not a research-validated persona. Before any real launch, the concept would need user testing, verified provider information, a scheduling backend, privacy controls and accessibility testing.

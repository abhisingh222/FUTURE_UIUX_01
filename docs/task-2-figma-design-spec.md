# Task 2 — Mobile UI Design and Prototype Handoff
## NivaasCare Mobile App UI for Appointment Booking

This document records the layout, copy and interactions used for the Task 2 mobile design. It can be used as a reference when reviewing or updating the Canva screens and the live web demo.

## 1. Design direction
- Product: NivaasCare — home-service appointment booking.
- Platform: mobile-first app UI.
- Visual tone: calm, trustworthy, clean, approachable.
- Primary device frame: 390 × 844 px (iPhone 14/15-sized frame).
- Use Auto Layout for cards, buttons, form fields, navigation and vertical screen stacks.
- Keep a consistent 22 px horizontal content margin and an 8 px spacing system.

## 2. Color and typography tokens

| Token | Value | Use |
|---|---|---|
| Ink | #172A26 | Main text and headings |
| Primary green | #176B55 | Primary buttons, selected states, links |
| Mint | #E7F3ED | Selected cards, icon backgrounds, success |
| Paper | #F7F8F5 | App background |
| White | #FFFFFF | Cards and inputs |
| Muted | #71807A | Supporting text |
| Line | #E5EAE5 | Borders and dividers |
| Gold | #E9AD50 | Small highlight accents |

Typography: Inter (or a close sans-serif fallback). Use bold/extra-bold headings, medium body text, and compact labels. Suggested scale: H1 29/33 px, H2 21/26 px, body 15/22 px, labels 12/16 px, captions 11/15 px.

## 3. Screen-by-screen design

The eight Canva screens follow this order. Each frame should use the same app shell: status bar, NivaasCare header, content area and bottom navigation where applicable.

### Frame 01 — Welcome
- Brand header with green N mark and NivaasCare wordmark.
- Eyebrow: “A better way to care for your home”.
- Friendly home illustration / simple house icon in a soft mint-to-cream panel.
- Heading: “Home care, made simple.”
- Supporting copy describing the three-step booking process.
- Primary CTA: “Get started”.
- Small reassurance note: “No account needed to explore · Secure booking”.
- Interaction: Get started → Service Selection.

### Frame 02 — Service Selection
- Back link and three-step progress indicator (step 1 active).
- Heading: “What does your home need?”
- Supporting copy: “Choose a service to see available specialists.”
- Four selectable service cards in a 2-column grid:
  - Home cleaning — From ₹499 · 2–4 hrs
  - Deep cleaning — From ₹899 · 3–5 hrs
  - Plumbing — From ₹299 · 1–2 hrs
  - AC service — From ₹599 · 1–2 hrs
- Recommended specialist cards for Rahul Kumar and Sunita Patel, with sample ratings/tags.
- Primary CTA: “Continue to schedule”.
- Interaction: selecting a service changes selected-card styling; Continue → Date & Time.

### Frame 03 — Date & Time
- Back link and progress indicator (steps 1 and 2 active).
- Heading: “Pick a date & time”.
- Horizontally scrollable date chips.
- Time-slot grid with a visibly unavailable/disabled slot.
- Address text field with label “Service address”.
- Primary CTA: “Continue”.
- Interaction: selected date and time use mint fill/green border; Continue remains disabled until a time and address are supplied; Continue → Booking Review.

### Frame 04 — Booking Review
- Back link and progress indicator (all three steps active).
- Heading: “Almost there.”
- Summary card showing selected service, specialist, date/time and starting price.
- Name and mobile-number fields.
- Primary CTA: “Confirm appointment”.
- Small terms note below the CTA.
- Interaction: validate required contact information; valid confirmation → Success.

### Frame 05 — Booking Confirmation
- Centered green checkmark inside a mint circle.
- Eyebrow: “Booking request received”.
- Heading: “You’re all set!”
- Supporting confirmation message.
- Receipt card with booking ID, service, date/time and specialist.
- Primary CTA: “Back to home”.
- Small demo disclaimer: “Demo prototype · No real appointment is created”.
- Interaction: Back to home → Welcome.

## 4. Reusable components and variants
Build reusable components with clear names:
- Button / Primary / Default, Disabled
- Service Card / Default, Selected
- Specialist Card / Default
- Date Chip / Default, Selected
- Time Slot / Default, Selected, Disabled
- Input / Default, Focus, Error
- Progress Step / Inactive, Active
- Summary Row / Label + Value
- App Header
- Bottom Navigation Item / Default, Active

## 5. Prototype connections
Connect the frames in this sequence:
Welcome → Service Selection → Date & Time → Booking Review → Booking Confirmation.
Add back navigation from Service Selection to Welcome, Date & Time to Service Selection, and Booking Review to Date & Time. Back to home returns to Welcome.

Use Smart Animate only for small state changes (selected card/chip and progress); use simple dissolve or instant navigation between full screens.

## 6. Accessibility and UX checks
- Maintain readable contrast for body text and controls.
- Do not communicate selected/disabled states by color alone; use border, text or icon changes too.
- Keep tap targets at least 44 × 44 px.
- Give every input a visible label; placeholders are examples, not labels.
- Show clear disabled and validation states.
- Keep the primary CTA in a consistent position near the bottom of the content.

## 7. Prototype scope note
Prices, specialist names, ratings, dates, time slots and booking ID are sample demonstration data. The prototype does not create a real appointment or transmit/store user information. Preserve this disclaimer in the case study and presentation.

## 8. Completion checklist
- [ ] Five editable mobile frames created.
- [ ] Reusable components and variants created.
- [ ] Auto Layout applied to cards, fields and screen stacks.
- [ ] All forward and back prototype links connected.
- [ ] Selected, disabled and validation states represented.
- [ ] Prototype tested from Welcome through Confirmation.
- [ ] Canva public view link opens for an external reviewer.

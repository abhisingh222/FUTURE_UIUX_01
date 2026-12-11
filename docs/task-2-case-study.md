# Task 2 — NivaasCare Appointment Booking App

## Overview
This mobile booking concept follows the NivaasCare website from Task 1. It gives someone a simple way to choose a service, pick a time and check the details before reaching the demo confirmation screen.

## Problem
When arranging help at home, people need to compare the available services, choose a time that suits them and know what information they will be asked for. A single long form can make those steps harder to follow.

## Target user
People arranging a home service from their phone. This is the audience assumed for the concept; it has not been confirmed through user research.

## Primary user flow
1. **Welcome:** explain the benefit and let users explore without forcing account creation.
2. **Service:** choose a service and review a recommended specialist with a rating and availability cue.
3. **Specialist:** compare the selected professional and service details.
4. **Schedule:** select a date and available time slot.
5. **Address:** enter the Delhi NCR service location.
6. **Review:** check service, specialist, date, time and address before proceeding.
7. **Contact details:** enter name, Indian mobile number and optional email; the sample screen clearly identifies illustrative contact data.
8. **Request confirmation:** show a confirmation-style receipt and repeat the sample appointment details.

## UX decisions
- **Guest-first entry:** avoids an unnecessary sign-up barrier before the user understands the service.
- **Progress indicator:** communicates how much work remains and keeps the task focused.
- **Service cards:** make options scannable and show indicative starting prices and duration.
- **Specialist preview:** lets the user see the example specialist profile before continuing.
- **Date and time separation:** reduces cognitive load by handling one scheduling decision at a time.
- **Unavailable slot state:** demonstrates that booked times cannot be selected.
- **Review before confirmation:** makes service, specialist, date, time and address visible together.
- **Contact capture:** separates customer details from service selection and marks the email as optional.
- **Confirmation receipt:** gives a clear final state and restates the selected details.

## Visual system
- Brand: NivaasCare.
- Primary: deep green for trust, actions and selected states.
- Background: warm off-white with pale mint surfaces.
- Typography: clean sans-serif with clear size and weight hierarchy.
- Components: rounded service cards, selection chips, progress indicators, form fields and full-width primary actions.
- Layout: mobile portrait screens designed around a narrow smartphone viewport.

## Canva visual design
[Edit the eight-screen mobile UI](https://www.canva.com/d/l24FEnXRQ3gVNiP) | [View design](https://www.canva.com/d/Vt_6PjWz1_lVkbC). The committed Canva design contains eight pages: welcome, service selection, specialist selection, date/time, service address, booking review, contact details and request confirmation. The selected sample date is **Wednesday, 16 December 2026 at 10:30 AM** and the sample service address is **Sector 62, Noida, Uttar Pradesh 201309**, consistent with the Delhi NCR concept. The contact number and email are fictional examples. The confirmation screen is labelled “Demo request complete” and is a visual demo state, not a real booking receipt. The date and time are consistent across the date/time, review and confirmation screens.

## Interaction prototype
Open `task-2/index.html` in a browser. The functional prototype consolidates the journey into five mobile states: welcome, service and specialist selection, date/time/address, booking review/contact details, and confirmation. Service cards and specialist cards are selectable; dates are generated from the current day, one time slot is visibly unavailable, the address and contact fields are validated, and the review/confirmation repeat the chosen service, specialist, date, time and address. The UI is a front-end demonstration; it does not authenticate users, check a real calendar, process payment, notify a specialist, or create an actual appointment.

## Real-world considerations before launch
- Connect availability to a live scheduling backend and prevent double-booking.
- Verify specialist identity, service coverage and ratings.
- Show cancellation, rescheduling, pricing and visit-duration policies before confirmation.
- Protect phone/address data and obtain consent for notifications.
- Add payment/deposit options only if the service business requires them.
- Provide accessible labels, keyboard focus, sufficient contrast and screen-reader announcements for status changes.

## Success measures to test
- Completion rate from service selection to confirmation.
- Drop-off at date/time selection.
- Time to complete a booking.
- Slot-change and validation error rates.
- Cancellation and no-show rates after a real backend is connected.

## Limitations
This is a concept prototype using sample services, sample prices, sample specialist profiles and illustrative availability. No real customer, provider or appointment data is used. The contact and confirmation screens are examples only; the prototype does not send or save the details entered. Usability testing with target users and operational validation are still required.

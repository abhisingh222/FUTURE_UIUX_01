# Task 2 — NivaasCare Appointment Booking App

## Overview
A mobile-first appointment-booking experience for NivaasCare, the fictional home-cleaning and home-services brand established in Task 1. The app prototype turns the website's enquiry-led journey into a structured booking flow.

## Problem
A customer looking for home help needs to understand service options, identify a suitable specialist, choose a convenient slot, and know what happens after booking. A long generic enquiry form makes those decisions feel uncertain.

## Target user
Busy homeowners and renters who want to arrange a trusted home service from a phone with minimal effort. This is a design assumption for the concept, not research-backed demographic data.

## Primary user flow
1. Welcome: explain the benefit and let users explore without forcing account creation.
2. Service: choose a service and review a recommended specialist with a rating and availability cue.
3. Schedule: select a date and available time slot, then provide the service address.
4. Details and confirmation: review the booking summary, enter contact details, validate the phone number, and see a clear confirmation state.

## UX decisions
- **Guest-first entry:** avoids an unnecessary sign-up barrier before the user understands the service.
- **Three-step progress indicator:** communicates how much work remains and keeps the task focused.
- **Service cards:** make options scannable and show indicative starting prices and duration.
- **Specialist preview:** adds a human trust cue before commitment.
- **Date and time separation:** reduces cognitive load by handling one scheduling decision at a time.
- **Unavailable slot state:** demonstrates that booked times cannot be selected.
- **Review before confirmation:** makes service, specialist, date, time and indicative price visible together.
- **Inline validation:** prevents incomplete contact details from being submitted.
- **Confirmation receipt:** gives a reference ID and restates the appointment details.

## Visual system
- Brand: NivaasCare.
- Primary: deep green for trust, actions and selected states.
- Background: warm off-white with pale mint surfaces.
- Typography: system sans-serif with clear size and weight hierarchy.
- Components: rounded service cards, selection chips, progress bars, form fields and full-width primary actions.
- Layout: 390–410 px mobile canvas with responsive viewport behavior.

## Canva visual design draft
[Edit the six-page mobile UI draft](https://www.canva.com/d/N3Paa-KDLKM_Ipl) | [View design](https://www.canva.com/d/x54NyX2cguyju9l). The generated design currently contains six mobile pages: welcome, service selection, specialist selection, date/time, address and booking review. It still needs a dedicated contact-details/validation screen and final appointment-confirmation screen, followed by visual and flow review.

## Interaction prototype
Open `index.html` in a browser. The service cards, date picker, time slots, back/continue controls, validation and confirmation state are interactive. The UI is a front-end demonstration; it does not authenticate users, check a real calendar, process payment, notify a specialist, or create an actual appointment.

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
This is a concept prototype using sample services, sample prices, sample specialist profiles and illustrative availability. No real customer, provider or appointment data is used. Usability testing with target users and operational validation are still required.

# Task 2 — NivaasCare appointment-booking app

## About the project

For Task 2, I designed a mobile booking experience for the NivaasCare home-services concept. The flow lets someone choose a service, select a time, add an address and review the details.

- [Open the interactive demo](https://abhisingh222.github.io/FUTURE_UIUX_01/task-2/)
- [View the eight-screen Canva design](https://canva.link/xtzj8f550v7avpk)
- [Open the Canva edit link](https://www.canva.com/d/IiK569DgrYIoA0t)
- [Read the design notes](task-2-design-notes.md)

## The flow

The Canva design shows these eight screens. The Welcome screen acts as the opening/onboarding step; this prototype does not include account login:

1. Welcome
2. Choose a service
3. Choose a specialist
4. Pick a date and time
5. Add a service address
6. Review the request
7. Add contact details
8. Demo confirmation

The GitHub Pages prototype is a separate working demonstration of the same general journey. It includes selectable service and specialist cards, date and time selection, an address field, a review step and a demo confirmation screen. Some sample names and options differ between the visual design and the web demo, so they should be treated as examples rather than live service data.

## Design choices

- I used a step-by-step flow instead of putting every question on one screen.
- The review step gives the user a chance to check the details before continuing.
- One time slot is disabled to show how an unavailable option could look.
- The confirmation screen clearly says it is a demo and not a real appointment.

## Testing and limitations

The user tested the main booking flow with sample details. The prototype checks that the name looks valid and that the mobile number contains exactly 10 digits. It also requires a time and address before the user can continue.

This is still a front-end demo. It does not check a real calendar, confirm a real specialist, take payment, send messages or create an appointment. Details entered in the form are not sent to or saved on a server. The dates and availability shown in the Canva screens are fixed examples; the live demo generates dates from the current day.

## What I would improve next

If I continued this project, I would make the sample content match across the Canva screens and web demo, test the flow on different phone sizes and connect it to a secure booking system only after the service details were verified.

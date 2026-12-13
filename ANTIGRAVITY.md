# Antigravity Project Brief: Vietjet

Use this file as the entry point when working on the Vietjet travel website. Read `GEMINI.md` for repository-wide rules, then consult `PRD.md`, `ARCHITECTURE.md`, and `UI_DESIGN.md` for the relevant feature. Use `TASKS.md` as the implementation checklist.

## Project Goal

Build and maintain a Vietnamese travel booking website named **Vietjet** for browsing flights and tours, adding selections to a cart, and submitting a booking request.

## Non-Negotiable Constraints

- Use only HTML, CSS, and vanilla JavaScript. Keep the site as a static multi-page application; do not add a backend or a frontend framework.
- Use SQLite in the browser through `sql.js` (WebAssembly), with persistence in `localStorage`, following `ARCHITECTURE.md` and the existing SQL files.
- Use a bright, white interface with Vietjet red `#ee1d23` as the primary color. Keep layouts responsive and accessible.
- Preserve the existing file structure and working code. Make focused changes, reuse existing utilities, and do not replace working files wholesale.
- Keep all user-facing website copy in Vietnamese unless a label conventionally requires another language.
- Never claim that a real email has been sent when only displaying a preview. With no backend or configured email provider, save the booking and show an email confirmation preview from `lvhd27032000@gmail.com` to the customer's address. Real delivery requires a separately configured email service and verified sender; do not expose SMTP credentials in browser code.

## Required User Journeys

1. Home: search one-way or round-trip flights by origin, destination, and dates; browse eight featured tours; choose an airline to browse its flights.
2. Flights: filter and sort flights by the criteria in `PRD.md`, then open a flight detail page.
3. Flight detail: review route, schedule, airline, aircraft, and services; choose Economy or Business and add the selection to the cart.
4. Tours: filter and sort tour packages, then open a tour detail page.
5. Tour detail: review flight information and the day-by-day itinerary, then add the tour to the cart.
6. Cart: remove individual items or clear the cart, enter customer details, register the booking, persist it in SQLite, clear the cart, and show a success state with an email preview.

## Working Rules

- Before implementation, inspect the relevant page, JavaScript module, shared stylesheet, and nearby database helpers. Follow existing patterns and avoid unrelated refactors.
- Keep navigation and selected IDs/search criteria in URL query parameters as described in the existing documents.
- Validate user input, handle missing or invalid IDs, empty results, empty carts, and database initialization failures with clear Vietnamese UI states.
- Do not add dependencies unless a requirement cannot reasonably be met by the existing stack. Any static development server is for serving files only, not application backend functionality.
- After each change, run the narrowest available validation and manually check the affected user journey at desktop and mobile widths when browser testing is available.
- Update `TASKS.md` only when implementation status actually changes. Do not mark work complete without verifying it.

## Acceptance Checklist

- All six pages are linked and the primary journeys above work end to end.
- Flight and tour listings use SQLite data and their filters/sorting update visible results correctly.
- Cart changes persist across page navigation and totals reflect quantities and selected fare classes.
- Booking submission validates required fields, stores a booking, empties the cart, and shows an honest confirmation/email-preview state.
- The layout remains usable on mobile, uses the specified brand colors, and has no broken images or console errors in the changed flow.
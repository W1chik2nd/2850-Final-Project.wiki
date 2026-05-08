# Accessibility Testing Evidence

## Summary

We ran a WAVE audit on the pages of the system and corrected all Level A and 
Level AA errors that WAVE identified. Most of the errors that were identified were 
contrast, grey text that didn't meet the 4.5:1 contrast ratio (WCAG minimum) and broken 
ARIA labelling on the booking and manage booking pages. One of the issues that WAVE 
identified caused a later error that broke the route map which we had to fix later.

## When We Tested

May 2026

## Testing Tools Used

- WAVE browser extension
- Manual keyboard walkthrough of the booking flow
- Manual NVDA screen reader walkthrough of the booking flow
- Manual colour-blind mode check: Activated the colour-blind mode and ensured all colour-blind users could easily use the 
  system
- Manual text size enlargement check: Enlarged the text size and ensured all pages of the system still render correctly.

---

## What We Fixed

### Contrast (WCAG 2.1 AA — 1.4.3)

Secondary labels, status badges, metadata text, and disabled buttons were all 
failing. We changed the CSS in one place rather than going template by template, 
so it fixed everywhere at once. All affected elements now have a contrast ratio of 4.5:1 
(WCAG contrast ratio required).

### ARIA and Form Labels (WCAG 2.1 A — 1.3.1, 4.1.2)

Three different issues, all on booking and manage-booking:

- Many booking form inputs didn't have `<label>` elements
- Duplicate `id` attributes on manage-booking were breaking `aria-describedby`
- An `aria-labelledby` pointed at an element that had been renamed in a previous 
  refactor which worked fine before then silently stopped working after

Each one got fixed in its own `.peb` template. We ran WAVE after each to make 
sure it fixed before moving on.

---

## The Visual Route Map Problem

While we were going through the flight summary contrast fixes, the route map stopped 
working. 

We'd swapped out a wrapper `<div>` that the map's JavaScript was using to find 
its container. WAVE counted it as an error that was fixed, but in reality another issue 
came up.

We didn't catch this error via WAVE, but actually whilst we were doing a manual test of 
booking a flight. We do a manual check after any edit, not just before merges, in order to 
ensure everything still works as intended. 

Rolling back just the wrapper and doing a narrower fix sorted it, the map came 
back whilst keeping the contrast improvement.

Lesson learned: WAVE tells you about markup, not about what your JavaScript 
assumes the DOM looks like. And that small targeted changes are a lot safer than 
rewriting a big portion of the template.

---

## Full Page Audit Results
 
Every user page was audited using WAVE. The table below shows the final WCAG Errors after all fixes were applied.
 
| Route | Template | Level A errors | Level AA errors |
|---|---|---|---|
| /home | index.peb | 0 | 0 |
| /login | login.peb | 0 | 0 |
| /register | register.peb | 0 | 0 |
| /forgot-password | forgot-password.peb | 0 | 0 |
| /results | results-fragment.peb | 0 | 0 |
| /passenger-details | passenger-details.peb | 0 | 0 |
| /seats | seats.peb | 0 | 0 |
| /seats (small aircraft) | seat-small.peb | 0 | 0 |
| /seats (middle aircraft) | seat-middle.peb | 0 | 0 |
| /seats (large aircraft) | seat-large.peb | 0 | 0 |
| /review-pay | review-pay.peb | 0 | 0 |
| /confirmation | confirmation.peb | 0 | 0 |
| /booking-success | booking-success.peb | 0 | 0 |
| /booking-closed | booking-closed.peb | 0 | 0 |
| /flight-summary | flight-summary.peb | 0 | 0 |
| /manage-booking | manage-booking.peb | 0 | 0 |
| /manage-booking/details | manage-booking-detail.peb | 0 | 0 |
| /manage-booking/seat-change | manage-booking-seat-change.peb | 0 | 0 |
| /add-booking | add-booking.peb | 0 | 0 |
| /loyalty | loyalty.peb | 0 | 0 |
| /loyalty/history | loyalty-history.peb | 0 | 0 |
| /loyalty/rewards | loyalty-rewards.peb | 0 | 0 |
| /loyalty/calculator | loyalty-calculator.peb | 0 | 0 |
| /experience | experience.peb | 0 | 0 |
| /help | help.peb | 0 | 0 |
| /shared-itinerary | shared-itinerary.peb | 0 | 0 |

---

## Margaret's Persona Drove This

Our Margaret persona uses a screen reader and has low vision. Her job story is 
finding and booking a flight on her own. The missing form labels meant her screen 
reader had nothing to announce for the booking inputs, she'd be tabbing through 
fields whilst having no idea what any of them were for. Which made it a priority for us to 
fix in order to satisfy her goals.

The contrast work mattered beyond her too. Bad contrast affects anyone on a dim 
screen, reading in sunlight, or with any kind of colour sensitivity. Bad contrast isn't 
only an accessibility issue, the text is just hard for anyone to read.
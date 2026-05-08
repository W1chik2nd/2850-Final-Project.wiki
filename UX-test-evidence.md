# UX Testing Integrated Throughout the Project

This document explains how UX testing was used throughout the Aerovantage project and how the results led to concrete design improvements and refactoring. The testing was mostly lightweight and iterative rather than one single formal session at the end. This matched how the project was built: each main user journey was checked as soon as it became usable, then adjusted before the next related feature was added.

## Testing Approach

The team used repeated walkthroughs of the main user journeys while building the application. We focused on whether a user could understand what to do next without being told, whether the page state was clear, and whether mistakes were easy to recover from.

The journeys tested were:

- Searching for a flight from the home page.
- Selecting flights from the results page.
- Moving through passenger details, seat selection, review, and payment.
- Managing existing bookings.
- Logging in and signing up.
- Viewing loyalty points and rewards.
- Using the admin management pages.
- Changing language, currency, theme, and accessibility preferences.

The most useful feedback came from testing the same flow more than once after changes. Some problems were not obvious from the wireframes, but became clear once the pages were connected and users had to move through the whole booking process.

## Summary of UX Findings and Improvements

| Area tested | What was noticed during testing | Improvement made | Link to implementation |
|---|---|---|---|
| Home flight search | Users needed more guidance when entering airports. Plain text fields made it too easy to type unclear city or airport names. | Airport fields were changed to autocomplete-style comboboxes with hidden airport-code values. | `src/main/resources/templates/user/index.peb`, `src/main/resources/static/js/main.js`, `src/main/resources/static/css/search.css` |
| Home flight search | Passenger selection was not clear enough as a basic input because adults and children have different rules. | Passenger selection was refactored into a popover with adult and child steppers. | `src/main/resources/templates/user/index.peb`, `src/main/resources/static/js/main.js` |
| Home flight search | One-way journeys felt cluttered when the return date was always visible. | Return date became conditional based on the trip type. | `src/main/resources/templates/user/index.peb`, `src/main/resources/static/js/main.js` |
| Flight results | After searching, it was easy to forget which route was currently being shown. | A route summary area was added at the top of the results page. | `src/main/resources/templates/user/results-fragment.peb` |
| Flight results | Users wanted to edit a search without going back to the home page. | A “Modify search” panel was added so the user can correct the route/date/passenger details in place. | `src/main/resources/templates/user/results-fragment.peb`, `src/main/resources/static/js/results.js` |
| Booking flow | When moving from results to passenger details and payment, the overall process felt long and unclear. | A booking progress strip was added across the booking pages. | `src/main/resources/templates/user/results-fragment.peb`, `src/main/resources/templates/user/passenger-details.peb`, `src/main/resources/templates/user/review-pay.peb` |
| Passenger details | Users needed to add or edit passenger details without losing their place in the booking flow. | Passenger add/edit forms were handled through modal-style panels and inline controls. | `src/main/resources/templates/user/passenger-details.peb`, `src/main/resources/templates/user/confirmation.peb` |
| Seat selection | Seat choice needed clearer feedback because selected, unavailable, and pending seats can look similar if only colour is used. | Seat pages were given clearer legends, labels, and state handling. The colour-blind stylesheet also supports this part of the journey. | `src/main/resources/templates/user/seats.peb`, `src/main/resources/static/css/seats.css`, `src/main/resources/static/css/color-blind.css` |
| Review and pay | Users wanted a final check of passengers, seats, baggage, and total price before paying. | Checkout was split into review sections: order summary, passenger information, seats, baggage, and payment. | `src/main/resources/templates/user/review-pay.peb`, `src/main/resources/static/js/review-pay.js` |
| Review and pay | Payment needed to be clear as a demo rather than a real card payment system. | Payment method cards and demo-only card details text were added. | `src/main/resources/templates/user/review-pay.peb` |
| Manage booking | A single booking list became hard to scan once past, upcoming, and refunded trips were included. | Booking tabs were added for upcoming, past, and refunded trips. | `src/main/resources/templates/user/manage-booking.peb` |
| Manage booking | Empty booking pages looked like errors when there were no trips. | Empty states were added with clear actions to search flights or add an existing booking. | `src/main/resources/templates/user/manage-booking.peb` |
| Manage booking | Delete and rebook actions felt risky without confirmation or state feedback. | Delete confirmation modal, disabled rebook states, and loading text were added. | `src/main/resources/templates/user/manage-booking.peb`, `src/main/resources/static/js/manage.js` |
| Login | Users sometimes typed passwords incorrectly and had no quick way to check. | A show/hide password toggle was added. | `src/main/resources/templates/user/login.peb` |
| Register | Password requirements were only clear after submission, which made the form feel frustrating. | Live password rules and confirm-password validation were added. | `src/main/resources/templates/user/register.peb` |
| Loyalty | A plain points balance did not explain what the user could do next. | The loyalty page became a dashboard with tier progress, points, history preview, rewards preview, and calculator access. | `src/main/resources/templates/user/loyalty.peb`, `src/main/resources/static/css/loyalty.css` |
| Admin pages | Admin users needed a quick overview before opening detailed tables. | Management overview cards, charts, report links, and workspace cards were added. | `src/main/resources/templates/admin/overview.peb`, `src/main/resources/static/css/management.css` |
| Accessibility | Keyboard and screen-reader use needed more support than the wireframes showed. | Skip links, ARIA labels, semantic landmarks, focus states, and accessible dialog/combobox patterns were added. | `src/main/resources/templates/user/*.peb`, `src/main/resources/static/css/base.css` |
| Visual comfort | Some users may need larger text, dark mode, or stronger contrast. | Theme controls, larger font-size modes, and colour-blind support were added. | `src/main/resources/static/css/theme.css`, `src/main/resources/static/css/color-blind.css`, `src/main/resources/static/js/theme.js` |
| International users | Longer translated labels could break layouts if the design only fitted English. | Layouts were made more flexible and language/currency menus were added globally. | `src/main/resources/i18n/`, `src/main/resources/templates/user/partials/language-menu.peb`, `src/main/resources/templates/user/partials/currency-menu.peb` |

## Examples of Testing Leading to Refactoring

### 1. Search form changed from static form to guided input flow

The early search page followed the wireframe closely, but testing showed that the most error-prone part was not the visual layout. It was the data entry. Airport names, passenger counts, and return dates all needed guardrails.

The search form was therefore refactored around guided controls:

- Autocomplete for origin and destination.
- Hidden airport-code fields for reliable backend submission.
- Trip-type radio controls.
- Conditional return-date display.
- Passenger popover with steppers.

This improved the UX because users are less likely to submit an invalid search, and it improved the code because the frontend now sends clearer structured values to the server.

### 2. Booking flow gained persistent progress feedback

When the booking pages were tested as a full flow, the individual pages worked, but the journey felt disconnected. Users could move from results to passenger details, seats, and payment, but there was not enough feedback about how many steps remained.

The booking progress strip was added to connect the pages visually. This was a design improvement and also a structural refactor because several booking templates now share the same progress pattern:

- Results: current step is flight selection.
- Passenger details: previous flight selection steps are complete.
- Seat selection: passenger details are complete.
- Review and pay: final step is active.

This made the journey feel more predictable and reduced the need for explanatory text.

### 3. Manage booking changed from a simple list into task-based sections

The wireframe showed the idea of managing bookings, but testing the implemented flow showed that “manage booking” contains different tasks:

- View upcoming trips.
- Check past trips.
- Handle refunded trips.
- Rebook where allowed.
- Delete old records.
- Open detailed booking information.

To make these tasks easier, the page was refactored into tabs and booking cards. This reduced visual noise and made actions appear only where they are relevant. For example, delete and rebook are not treated as generic actions for every booking state.

### 4. Authentication forms were improved after validation testing

Login and registration were tested by deliberately entering incomplete and incorrect data. The main issue was that browser validation alone did not explain the project-specific requirements clearly enough.

The forms were improved with:

- Custom validation messages.
- Password visibility toggles.
- Live password strength/rule feedback.
- Password confirmation mismatch feedback.
- Clear movement between login and sign-up pages.

This is a good example of UX testing leading to small but important refactoring. The page still looks simple, but the behaviour is much more supportive.

### 5. Admin pages were redesigned around operational scanning

The admin-side wireframe was useful as a starting point, but testing the admin area showed that staff users do not want to read through every table immediately. They need to know what needs attention first.

The admin UI was therefore changed to include:

- Overview metrics.
- Report generation access.
- Booking peak charts.
- Workspace cards.
- Request and complaint queues.
- Empty states for tables with no current records.

This changed the admin experience from a set of isolated pages into a clearer operations dashboard.

## UX Testing Across the Project Timeline

| Project stage | UX testing activity | Resulting design or refactoring impact |
|---|---|---|
| Initial wireframes | Checked whether the planned pages covered the main user journeys. | Confirmed the need for home search, results, checkout, manage booking, auth, loyalty, and admin pages. |
| Early implementation | Walked through each page after its first working version. | Added clearer labels, form validation, and global navigation consistency. |
| Booking-flow integration | Tested the journey from search to payment as one continuous flow. | Added booking progress indicators, better return links, and clearer review/pay sections. |
| Manage booking integration | Tested viewing, deleting, rebooking, and empty booking states. | Added tabs, confirmation modals, disabled states, and empty-state actions. |
| Accessibility pass | Checked keyboard movement, skip links, contrast modes, and form labelling. | Added accessibility preferences, semantic labels, and colour-blind support. |
| Internationalisation pass | Checked pages with translated labels and global language/currency controls. | Adjusted layouts to tolerate longer labels and right-to-left language direction. |
| Final review | Rechecked the main pages against the original wireframes and final requirements. | Produced final justification for design changes and confirmed the final UI supports the intended user tasks. |

## Clear Link Between UX Testing and Final Improvements

The most important point is that the design did not only change for visual reasons. Most changes came from testing how the system felt when used as a working product:

- If users could enter the wrong thing, the form was made more guided.
- If users did not know where they were, progress and route summaries were added.
- If a page could be empty, an empty state was added.
- If an action could be risky, confirmation and disabled states were added.
- If a label or layout could break in another language, the layout was made more flexible.
- If colour alone carried meaning, extra labels or accessibility support were added.
- If admin users needed to make decisions quickly, summary cards and queues were added.

This shows UX testing was integrated throughout the project rather than added only at the end. The testing directly shaped the final interface and several pieces of frontend refactoring.

## Reflection

The biggest lesson from testing was that wireframes are good for planning structure, but they do not show every real state a user will meet. Once the pages became interactive, the project needed more feedback, more recovery paths, and clearer task progress.

The final Aerovantage UI is therefore more detailed than the original wireframes, but the extra detail is purposeful. It helps users search, book, pay, manage trips, and use account features with fewer mistakes and less confusion.

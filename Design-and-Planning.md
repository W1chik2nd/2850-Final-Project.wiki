# Wireframes 

***
## Log In Page
![E1F2A5FA-A6F4-4B80-8050-5FB1453662EA](https://github.com/user-attachments/assets/b8191eee-729b-44d1-879c-1442a4265730)

| Design change | Justification |
|---|---|
| The login page was redesigned as a split layout with a branded visual panel and a focused form panel. | The wireframe includes the login function, but the final split layout improves trust and makes the page feel part of the Aerovantage product rather than a generic account form. |
| Login accepts email or username. | This gives users more flexibility and reduces failed login attempts when they forget which identifier they used. |
| Password visibility toggle and forgot-password link were added. | These are expected authentication UX patterns. They reduce typing errors and provide a recovery path. |
| Inline success/error messaging was added. | Users need immediate feedback when login fails or after actions such as password reset. |
| Header language/currency controls remain available. | Even before logging in, users may need to change language or currency to understand the interface. |

***
## Sign Up Page
![8638A2FE-A075-4D0A-9011-84BCACC7BEBA](https://github.com/user-attachments/assets/ea67da78-f2d7-46d3-b298-b3deef0e9e09)

| Design change | Justification |
|---|---|
| The sign-up page uses the same split visual/form system as login. | Reusing the authentication layout creates consistency between account entry points and reduces the learning curve. |
| Password rules were added and shown interactively. | The system enforces stronger passwords, so users need visible guidance before submission. This reduces frustration compared with only showing an error after submit. |
| Confirm-password validation and live mismatch feedback were added. | This prevents account creation mistakes and helps users correct errors immediately. |
| A clear secondary action returns users to login. | Users who already have an account should be able to recover from choosing the wrong page without using browser back. |

***
## Home Page/Book Flight
<img width="1002" height="660" alt="Home Page:Book Flight" src="https://github.com/user-attachments/assets/9ca95cc2-efb2-4dd7-8fe9-a97e6da924da" />

| Design change | Justification |
|---|---|
| The wireframe search form was moved into a polished flight-search card placed over/near a full-width hero image. | The wireframe establishes the booking search as the main action. The final design keeps that priority but makes the page feel like an airline website instead of a plain form. The hero image creates immediate travel context while the card keeps the task-focused search controls prominent. |
| Airport fields were changed from plain inputs into autocomplete comboboxes with hidden airport-code fields. | Users often know city names, airport names, or IATA codes. Autocomplete reduces input errors and improves speed. Hidden code fields also ensure the backend receives reliable airport identifiers instead of ambiguous text. |
| Passenger selection was changed into an interactive popover with adult/child steppers. | A single text or number field is not clear enough for multi-passenger booking. The popover allows users to adjust passenger counts without leaving the search form and prevents invalid combinations such as zero adults. |
| One-way and return trips were implemented as selectable trip-type pills with conditional return-date behaviour. | This reduces clutter for one-way searches while still supporting round trips. It also prevents users from thinking a return date is required when it is not. |
| Announcement banner support was added above the hero. | Airline users need to see urgent service messages such as delays, disruptions, or policy updates before booking. This was not in the wireframe but is important for a real airline system. |
| Language and currency menus were added to the header. | The final system supports internationalisation and multi-currency pricing, so these controls need to be globally available before the user begins searching. |

***
## Flight Results 
<img width="1033" height="573" alt="Flight Results" src="https://github.com/user-attachments/assets/00013367-34d7-410b-bc33-b5abc758a7ee" />

| Design change | Justification |
|---|---|
| A route summary hero was added at the top of the results page. | The wireframe shows results, but the final page makes the selected route highly visible so users can confirm they are viewing the correct origin, destination, and trip direction before choosing a flight. |
| A booking-progress strip was added. | Flight selection is only one step in a longer booking journey. The progress strip tells users where they are and what remains, reducing uncertainty and abandonment. |
| “Modify search” was implemented as a slide/dialog panel rather than a static repeated form. | Keeping the form hidden until needed saves space for flight results while still allowing correction. This is especially useful on smaller screens where a permanent search form would push results too far down. |
| Round-trip behaviour was split into outbound and inbound selection steps. | This makes complex round-trip booking easier to understand. Users choose one direction at a time instead of trying to compare outbound and inbound flights in one dense page. |
| Result controls and labels use semantic form elements and ARIA attributes. | Search result filtering and modification are interactive areas, so accessibility support is needed for keyboard and screen-reader users. |

***
## Checkout Page
<img width="794" height="1251" alt="image" src="https://github.com/user-attachments/assets/6fb62836-94f6-42d0-a1fc-e5c0054d36f0" />

| Design change | Justification |
|---|---|
| Checkout was expanded into grouped sections: order summary, passenger information, seats, baggage allowance, and payment. | The wireframe shows a checkout concept, but the final implementation must support real review before payment. Grouping related information helps users verify the booking systematically. |
| Payment methods were presented as selectable cards, including debit/credit card, PayPal, and points. | Cards make payment choices easier to compare and tap. The loyalty points option also connects checkout to the reward system, which is part of the final product scope. |
| A demo card form and payment note were added. | Because this is a project system rather than a live payment gateway, the UI makes the payment simulation clear and avoids implying that real card details are stored. |
| Baggage allowance was added to review. | Baggage is a major booking decision in airline UX. Showing it before payment reduces surprises and supports user trust. |
| The same booking-progress strip appears here with earlier steps marked complete. | This keeps the user oriented at the final stage and visually confirms that previous steps are finished. |


***
## Confirmation Page
<img width="1206" height="1368" alt="image" src="https://github.com/user-attachments/assets/a3fa5029-0253-40d5-90c9-af93b1f874d2" />

| Design change | Justification |
|---|---|
| The final page separates the main itinerary/passenger content from a right-side trip and price summary. | The wireframe communicates that users should confirm booking details. The implemented two-column layout improves scanning by separating editable traveller information from fixed cost information. |
| Passenger cards include checkboxes, edit buttons, seat status, and seat-selection buttons. | The wireframe is static, but the implemented booking flow requires users to select existing passengers, add new passengers, and choose seats. These controls make the page operational rather than only informational. |
| Add/edit passenger interactions were implemented with modal dialogs. | Modals keep users in the booking context while editing details. This avoids losing the selected flight or making users navigate away from the confirmation step. |
| A sticky/bottom payment action bar was added. | The main call to action remains available after users scroll through long passenger or fare details. This improves completion rate and reduces the chance that users miss the next step. |
| A return link uses stored session information when possible. | Users may need to return to their actual search results instead of a generic home page. This preserves journey continuity. |


***
## Loyalty Page
<img width="600" height="390" alt="image" src="https://github.com/user-attachments/assets/c6e49a88-c95e-4a58-836c-f11c7f9fdeb4" />

| Design change | Justification |
|---|---|
| The loyalty page was expanded from a simple points concept into a dashboard with tier, progress, redeemable miles, history preview, rewards preview, and calculator entry. | Loyalty is not only a balance display. Users need to understand current status, next tier progress, and how points can be used. The dashboard layout supports these decisions. |
| A progress-ring visual was added for tier movement. | Tier progress is easier to understand visually than as plain text. It gives users a quick sense of how close they are to the next level. |
| History and rewards are shown through switchable panels. | This keeps the page compact while still giving access to the two most important loyalty tasks: checking activity and spending miles. |
| Reward cards include images, categories, descriptions, and points cost. | Rewards need to feel concrete and comparable. Visual cards help users evaluate what their points can buy. |
| The page keeps global account, language, currency, theme, and accessibility controls. | Loyalty information is account-specific and price/value-related, so these global controls remain relevant. |


***
## Manage Booking Page
![Manage Booking](https://github.com/user-attachments/assets/94d97ccc-b873-49a7-b706-6f4e3586406a)

***
## Manage Booking Portal
<img width="1012" height="641" alt="image" src="https://github.com/user-attachments/assets/a5c2c0f8-9caf-4e5f-9987-d12e689840a2" />

| Design change | Justification |
|---|---|
| Booking records were changed into rich destination-based cards with route, date, booking reference, status, price, and actions. | The wireframes show the need to view bookings, but the final cards make each trip easier to recognise quickly. Destination imagery and route hierarchy support faster visual scanning. |
| Tabs were added for upcoming, past, and refunded trips. | Users manage different types of bookings differently. Separating them prevents long mixed lists and makes actions such as rebook/delete context-specific. |
| Empty states were added with links back to search or add an existing booking. | A blank page would feel broken. Empty states explain what happened and provide the next useful action. |
| Delete and rebook flows include disabled states and confirmation modals. | These actions can affect user data. Confirmation and disabled states reduce accidental destructive actions and explain when an action is unavailable. |
| Chat assistant support was added on manage booking pages. | Managing reservations can involve problems such as changes, cancellations, refunds, or missing bookings. A support entry point directly on this page improves task completion. |

***
## Manage Booking (Admin View) Page
![Manage Booking (Admin Side)](https://github.com/user-attachments/assets/b31b74ec-4232-4b62-95ec-e3726a897ce6)

| Design change | Justification |
|---|---|
| The admin side was expanded into a management dashboard with overview, flights, reservations, requests, announcements, and complaints. | The wireframe focuses on admin booking management, but the final product requires staff to manage wider airline operations. Splitting the tools into sections prevents one overloaded admin page. |
| Key metrics and operational snapshots were added. | Admin users need fast situational awareness before opening detailed tables. Metrics such as bookings, flights, requests, and complaints support faster decisions. |
| Report generation and chart-style summaries were added. | The project includes report generation. Visual summaries help administrators identify popular flights and peak booking windows before downloading reports. |
| Admin navigation differs from customer navigation. | Staff tasks are operational rather than travel-focused, so the admin header prioritises management sections instead of Book/Experience/Loyalty. |
| Status indicators, queues, and workspace cards were added. | Admin workflows require triage. Status labels and workspace cards help staff identify what needs attention first. |






# Sprint Goal 1:
* Develop a system where a user can log-in, search, and share flights using an accessible and responsive interface. 

## Sprint 1 DoD:

**Working & Verified**

Acceptance Criteria manually checked: 
 * User can successfully register and log in.

 * User can search for flights by origin and destination and view results.

 * User can modify his search to look for other flight options.

 * The interface is responsive (scales correctly on mobile and desktop) and accessible (Includes ARIA Labels).

At least one failure case handled:
 * If a user searches for a route that does not exist, or enters incorrect login credentials, the system does not crash.

Errors return meaningful responses: 
 * Invalid logins return specific UI messages like "Incorrect password" or "No account found", and empty searches display "No flights found for this route".

**Code Quality Baseline**

Naming and formatting follow class standard: Variables, classes, and database models (Airports, Flights) use standard Kotlin conventions. Format checks are also checked by ./gradlew ktlintCheck.

Route is thin: Authentication logic is successfully separated into UserRepo.kt so the business logic is not embedded directly in the Ktor routing.

No unsafe !! without justification: Nullable values from the database or session cookies are handled safely using safe calls (?.) or Elvis operators (?:).

No obvious duplicated logic: Reusable database queries and UI components (like the Pebble filter cards) are consolidated.

**Testing**

At least one of the following: 
 * Automated GitHub CI tests successfully verify the backend routing and tests written.

 * A written manual test checklist run across different devices to verify the responsive and accessible interface.

**Pull Request & Integration**

Opened as a PR: Code for the search integration and UI was opened as a Pull Request and not pushed directly to the main branch.

At least one teammate reviewed it: Peer review was conducted before merging.

Reviewer confirmed: The code is understandable, meets this exact DoD, and does not break existing application functionality.

PR builds and runs after merge: The project passes the GitHub CI pipeline and successfully boots via ./gradlew run on the main branch.


***

# Sprint Goal 2:
* Develop an end-to-end booking flow that allows users to reserve flights, select specific seats, earn/track loyalty points, and receive digital confirmation of their booking.

## Sprint 2 DoD:
**1. Working & Verified**

Acceptance Criteria Met:
 * User can select a flight and see a checkout page.

 * User can select an available seat.

 * Booking is saved to the database (new Bookings table).

 * Loyalty points are successfully calculated and added to the user's account.

 * User receives a digital confirmation screen with a unique reference code.

Failure Case Handled: 
 * If a user attempts to book a seat that has already been taken by someone else, the system catches the error and returns a meaningful "Seat unavailable" message instead of crashing.

**2. Code Quality Baseline**

* Thin Routes: The heavy database logic (inserting the booking, updating loyalty points) is handled in a separate file like BookingRepo.kt. The route in Routing.kt only handles receiving the request and sending the response.

* Safety: There are no unsafe !! operators used when fetching user IDs or flight data from the database.

* Clean Code: Naming follows class standards, and there is no obvious duplicated logic between the new checkout routes and the old search routes.

**3. Testing**

Validation: The feature includes at least one automated test (ex. a test verifying that loyalty points calculate correctly) OR a documented manual test checklist that a teammate has run through (ex. try and double-book a seat).

**4. Pull Request & Integration**

Process: All new feature are submitted as a PR and not pushed directly to the main branch.

Review: At least one teammate has reviewed the PR, confirming the code is understandable, meets DoD, and doesn't break the previous existing flight search functionality.

Build: The Ktor project successfully builds and runs after the merge, we have configured GitHub Actions to require a passing CI build (green checkmark) before any teammate is allowed to approve and merge the PR.

***

# Sprint Goal 3:
* Develop a Manage Booking portal where passengers can (via PNR and Surname) self-manage their flights, and airline staff (Admins) can search and modify any booking to provide customer support.

## Sprint 3 DoD:
**1. Working & Verified**

Acceptance Criteria Met:

* Passenger can successfully retrieve their booking using a valid PNR and Last Name.

* Airline Admin (Alex) can successfully search the system and retrieve any booking.

* Both user types can view the full flight itinerary, passenger list, and currently assigned seats on a responsive dashboard.

* Both user types can update specific passenger details.

* Both user types can change seat assignments, which correctly unlocks the old seat and locks the new one in the database.

Failure Case Handled:
 
 * If Alex (Admin) and a passenger both have the manage booking portal open at the same time, and both try to change seat assignment at the same time, the PostgreSQL database detects the race condition and safely rolls back the second transaction.

* If a passenger attempts to change their seat or update their passport details for a flight that has already departed, or is within 24 hours of takeoff (check-in period), the Ktor backend intercepts the request and safely blocks the database transaction.

Errors return meaningful responses:

* Seat/data conflict attempts return the UI message: "This booking was just updated by another user or agent. Please refresh the page to see the latest details before making changes."

* Late modification attempts return the UI message: "This flight is within 24 hours of departure. Online modifications are locked. Please see an agent at the desk."

**2. Code Quality Baseline**

* Thin Routes: The route in Routing.kt is thin.

* Safety: There are no unsafe !! operators used.

* Clean Code: Naming follows class standards.

**3. Testing**

Validation: The feature includes a of couple automated tests.

**4. Pull Request & Integration**

Process: All new feature are submitted as a PR and not pushed directly to the main branch.

Review: At least one teammate has reviewed the PR, confirming the code is understandable, meets DoD, and doesn't break the previous existing features.

Build: The Ktor project successfully builds and runs after the merge, we have configured GitHub Actions to require a passing CI build (green checkmark) before any teammate is allowed to approve and merge the PR.

***

# Sprint Goal 4:
* Stabilise and polish the full system so it is ready for demo and presentation - fixing any bugs and making sure every documented feature works perfectly.

## Sprint r DoD:
**1. Working & Verified**

Acceptance Criteria Met:

* Every feature from Sprints 1–3 works correctly on the main branch with no crashes, broken routes, or half-finished UI states visible to a user.

* The interface passes a final accessibility check — no Level A WCAG errors, ARIA labels are present where needed, and the site is navigable by keyboard alone.

* The full user journey (search → book → manage booking → admin view) runs cleanly from start to finish.

* All known bugs logged on the GitHub are fixed.


Failure Case Handled:
 
 * Any case found during final testing returns a sensible error message rather than a stack trace or blank screen.

Errors return meaningful responses:

* The full error message vocabulary is consistent.

**2. Code Quality Baseline**

* Thin Routes: The route in Routing.kt is thin.

* Safety: There are no unsafe !! operators used.

* Clean Code: Naming follows class standards.

**3. Testing**

Validation: The feature includes a of couple automated tests.

**4. Pull Request & Integration**

Process: All new feature are submitted as a PR and not pushed directly to the main branch.

Review: At least one teammate has reviewed the PR, confirming the code is understandable, meets DoD, and doesn't break the previous existing features.

Build: The Ktor project successfully builds and runs after the merge, we have configured GitHub Actions to require a passing CI build (green checkmark) before any teammate is allowed to approve and merge the PR.

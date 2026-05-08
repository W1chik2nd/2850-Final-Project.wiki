# ✈️ Flight Booking System
> COMP2850 Group Project | University of Leeds | 2025/26

A full-stack flight booking web application built in Kotlin, developed as part of the COMP2850 Software Engineering Group Project. The system allows customers to search and book flights, manage their reservations, communicate with the airline, and includes an admin dashboard for staff to manage flights and generate reports.

---

## Team Members

| Name | GitHub Username |
|------|-----------------|
| Abdelrahman Ahmed | @aabdo95 |
| Weize Zheng | @W1chik2nd |
| Peijun Gu | @hfnz4996 |
| Mohamed Tamamy | @mohamedtamamy |

Product Owner: Ban Adil (@BanAdil)

---

## Tech Stack

- **Language:** Kotlin
- **Framework:** Ktor
- **Database:** PostgreSQL and H2 Database
- **Build Tool:** Gradle
- **Testing:** Kotest
- **CI:** Github Actions 

---

## Getting Started

### Java Version

This project runs on **Java 21**. Before starting the application, check your Java version:

```bash
java -version
```

If your local Java version is different, switch to a Java 21 JDK first, then run the Gradle commands below.

### Run the Application

```bash
git clone https://github.com/aabdo95/COMP2850-Final-Project.git
cd COMP2850-Final-Project
./gradlew run
```

Then open your browser and navigate to:
```
http://localhost:8080
```

---

##  Test Accounts

| Role  | Username | Password |
|-------|----------|----------|
| Admin |  admin   |   admin  |

---

##  Running Tests

```bash
./gradlew test
```
---

##  Check Formatting

```bash
./gradlew ktlintCheck
```
---

## Documentation and Evidence

Project documentation is stored under `docs/`.

| Document | Purpose |
|----------|---------|
| `docs/coding-standards/kotlin-coding-standard.md` | Team Kotlin, Ktor routing, service-layer, naming, formatting, validation, and error-handling standards agreed before implementation. |
| `docs/coding-standards/database-schema-standard.md` | Team database schema conventions for table names, column names, keys, indexes, nullability, and money/date handling. |
| `docs/coding-standards/testing-and-security-standard.md` | Team testing, security, CI, and evidence standards agreed before implementation. |
| `docs/security-testing.md` | Evidence summary for the automated security tests, including report paths and test coverage. |
| `docs/ux-testing.md` | Evidence summary for the ux testing as well as changes made after each test. |
| `docs/accessibility-testing.md` | Evidence of accessibility testing, including WAVE audits, keyboard/screen-reader checks, colour-blind mode testing, and fixes made for WCAG issues. |

Security test evidence can be regenerated with:

```bash
./gradlew cleanTest test --tests com.flightbooking.SecurityTest
```

The generated Gradle reports are available under:

```text
build/reports/tests/test/
build/test-results/test/
```

---

## Features

**Booking System**
- Search flights by departure airport, destination, date, and passenger count (with fuzzy search)
- Select a flight and enter passenger details to complete a booking
- Interactive seat map with window/aisle/middle selection and real-time seat locking (race conditions)
- View all current reservations under your account
- Simulated payment flow with booking confirmation and PDF ticket generation

**Management System**
- Admin dashboard showing all reservations and flight availability
- Generate reports: bookings per flight, most popular routes, and peak booking times
- Post site-wide announcements
- Respond to customer complaints with loyalty points compensation

**User Interaction**
- Request booking modifications or cancellations
- Submit a complaint form
- Receive notifications when requests are processed
- Download PDF booking confirmation

**Additional Features**
- Internationalisation — Full UI translation across 11 languages
- Multi-currency Support — Display prices in 10 currencies
- Dark Mode & Accessibility Preferences — Dark/light theme as well as a high-contrast mode for colorblind support
- Shared Itinerary — Generate a shareable link to your booking itinerary to share with others
- AI Chatbot Assistant
- Seat selection during booking
- Ability to cancel or modify reservations
- Interactive visual map
- Loyalty points system

---

## Project Structure

```
COMP2850-Final-Project/
├── .github/                  # GitHub Actions workflows
├── database/                 # Database setup and migrations
├── docs/                     # Project documentation, coding standards, and test evidence
├── src/
│   ├── main/
│   │   ├── kotlin/com/flightbooking/
│   │   │   ├── i18n/         # Internationalisation
│   │   │   ├── models/       # Data models
│   │   │   ├── plugins/      # Ktor plugin configuration
│   │   │   ├── AppEnvironment.kt
│   │   │   ├── Application.kt
│   │   │   ├── FlightSearch.kt
│   │   │   ├── Routing.kt
│   │   │   ├── Static.kt
│   │   │   └── Templating.kt
│   │   └── resources/
│   │       ├── i18n/         # Language files
│   │       ├── static/       # CSS, JS, images
│   │       └── templates/    # HTML templates
│   └── test/                 # Unit tests (Kotest)
├── .env                      # API keys
```
 
---

*Last updated: May 2026 | Abdelrahman Ahmed*

# Kotlin Coding Standard

## Purpose

This standard defines the Kotlin rules agreed before implementation for the AeroVantage flight booking application. All production code, route handlers, service-layer logic, database access code, and tests should follow these conventions to keep the project consistent across team members.

## Formatting

- Code must pass `./gradlew ktlintCheck`.
- Use 4 spaces for indentation.
- Keep lines readable and let ktlint handle wrapping.
- Use trailing commas in multi-line function calls, constructor calls, and collection literals.
- Prefer expression bodies for short, single-purpose functions.
- Prefer block bodies when logic has branching, side effects, database transactions, or multiple steps.

Example:

```kotlin
fun emailExists(email: String): Boolean =
    transaction {
        Users.selectAll()
            .where { Users.email eq email.trim() }
            .limit(1)
            .count() > 0
    }
```

## Package And File Organisation

- Use the root package `com.flightbooking`.
- Put database table definitions and domain services under `com.flightbooking.models`.
- Put Ktor plugins such as database, email, and chat setup under `com.flightbooking.plugins`.
- Keep application bootstrapping in `Application.kt`.
- Keep route definitions in `Routing.kt` unless a new route group becomes large enough to justify extraction.
- Tests should mirror the application package under `src/test/kotlin/com/flightbooking`.

## Naming

- Use `PascalCase` for classes, data classes, objects, and table objects.
- Use `camelCase` for variables, functions, properties, and parameters.
- Use descriptive names tied to the flight booking domain: `BookingDetailFlight`, `SeatLockRequest`, `FlightDisruptionNotificationResult`.
- Route test names should describe method, path, condition, and expected result.

Example:

```kotlin
"GET /management should redirect unauthenticated user to login" {
    // test body
}
```

## Data Classes

- Use `data class` for request models, view models, service results, and DTO-like structures.
- Keep nullable fields explicit when the source data can be missing.
- Give Boolean fields readable names such as `loggedIn`, `isDelayed`, `deliverySkipped`, or `success`.
- Keep route parsing and domain result shapes separate when possible.

Example:

```kotlin
data class UserSession(
    val loggedIn: Boolean,
    val username: String,
    val email: String,
    val role: String = "",
)
```

## Services And Repositories

- Use service or repository `object`s for stateless domain operations.
- Keep database access inside `transaction {}` blocks.
- Keep route handlers thin where practical: parse input, call a service, then respond.
- Put repeated validation or transformation logic into named helper functions.
- Return small result objects for operations that can partially succeed or need user-facing messages.

## Routing

- Use explicit HTTP methods: `get`, `post`, `put`, and `delete`.
- Public routes should be easy to distinguish from protected routes.
- Protected HTML routes should redirect unauthenticated users to `/login` with a safe internal redirect path.
- Protected API routes should return `401 Unauthorized` rather than rendering a login page.
- Invalid request data should return `400 Bad Request` or redirect with a specific failure state, depending on whether the route is API or HTML.

## Validation

- Validate user input before passing it to service logic.
- Trim user-facing string inputs such as username and email.
- Use helper functions for repeated validation rules, such as strong passwords, email format, passport numbers, and redirect paths.
- Never trust redirect query parameters directly. Use `sanitizeRedirectPath`.

## Error Handling

- Catch only errors that can be handled meaningfully.
- Convert known database duplicate or unique constraint errors into user-facing messages.
- Re-throw unknown exceptions instead of hiding them.
- Avoid swallowing exceptions except for non-critical background warm-up tasks.

## Comments And Documentation

- Use KDoc for table objects, public services, and data classes that represent important domain concepts.
- Comments should explain business intent, not restate obvious syntax.
- Keep comments short and specific.

Example:

```kotlin
/**
 * Temporary seat holds used while a booking or seat-change flow is in progress.
 */
object SeatLocks : Table("seat_lock") {
    // schema
}
```

## Security Rules

- Passwords must be hashed with bcrypt before storage.
- Do not log passwords, tokens, or secret environment values.
- Use `AppEnvironment` for environment lookups.
- Do not commit real `.env` secrets.
- Check authentication before reading or mutating user-owned data.
- Admin routes must verify the user role before exposing management functionality.

---

# Testing And Security Standard

## Purpose

This standard defines the testing and security rules agreed before implementation for the AeroVantage application. It sets the expected approach for automated tests, route security checks, CI execution, and evidence collection throughout development.

## Test Structure

- Put tests under `src/test/kotlin/com/flightbooking`.
- Name test classes after the feature or flow under test, such as `SecurityTest`, `LoginPageTest`, `SeatSelectionTest`, or `ManageBookingTest`.
- Use readable test names that describe the request, condition, and expected result.
- Keep focused unit tests for helper functions and integration-style tests for routes.

Example:

```kotlin
"POST /api/seat-lock should return 401 without login" {
    testApplication {
        application { module() }
        // request and assertions
    }
}
```

## Required Test Categories

| Category | Required Coverage |
|---|---|
| Public routes | Public pages such as `/home`, `/login`, and `/register` return `200`. |
| Protected HTML routes | Unauthenticated users are redirected to `/login`. |
| Protected API routes | Unauthenticated requests return `401 Unauthorized`. |
| Input validation | Missing, blank, malformed, or invalid fields are rejected. |
| Authentication | Login, registration, wrong password, and valid credentials are tested. |
| Authorization | Admin pages and management actions require admin access. |
| Booking and seat flows | Booking details, seat locks, seat changes, and invalid states are tested. |
| Security-specific behaviour | Open redirect attempts and unsafe redirect paths are blocked. |

## Security Test Expectations

- HTML pages that require login should return a `302` redirect to `/login`.
- API endpoints that require login should return `401`, not an HTML login page.
- Redirect query parameters must be sanitized.
- Admin-only routes should not expose management content to unauthenticated or non-admin users.
- Tests should assert exact status codes and important headers where possible.
- Avoid broad assertions such as only checking whether a page contains the word `login`.

Example:

```kotlin
response.status.value shouldBe 302
response.headers[HttpHeaders.Location] shouldBe "/login?redirect=/management"
```

## Test Data

- Use Ktor `testApplication` for route tests.
- The test environment uses an isolated in-memory H2 database in PostgreSQL compatibility mode.
- Tests may create users, bookings, seats, or flights where needed.
- Test data should be unique where duplicate keys could clash.
- Do not depend on production database state.

## Evidence Requirements

Security and quality evidence should include:

- Source test files.
- Gradle HTML test reports.
- JUnit XML test output.
- Terminal output showing `BUILD SUCCESSFUL`.
- GitHub Actions screenshots or logs when available.
- A short markdown summary explaining what was tested and why.

The security evidence document is stored at:

```text
docs/security-testing-evidence.md
```

## Commands

Run all tests:

```bash
./gradlew test
```

Run security tests:

```bash
./gradlew cleanTest test --tests com.flightbooking.SecurityTest
```

Run style checks:

```bash
./gradlew ktlintCheck
```

Run both style and tests before submission:

```bash
./gradlew ktlintCheck test
```

## CI Standard

- GitHub Actions should run on pushes and pull requests to `main`.
- CI should set up JDK 21.
- CI should run Gradle build, ktlint, and tests.
- A failed test or ktlint check should block merging.
- CI logs and screenshots can be used as external evidence of automated quality checks.

## Handling Failures

- Fix failing tests before using a report as evidence.
- Regenerate Gradle reports after fixing tests.
- If a test report shows `0 tests`, rerun with `./gradlew cleanTest test`; empty reports can be produced by an incorrect `--tests` filter.
- Do not submit evidence from failed or empty test runs.


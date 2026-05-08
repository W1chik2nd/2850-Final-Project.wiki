# Security Testing Evidence

## Summary

Security tests were added and executed for the AeroVantage flight booking application. The tests focus on unauthenticated access control, protected route redirects, API authorization failures, public route availability, and open redirect prevention.

## Test Date

May 2, 2026

## Test Command

```bash
./gradlew cleanTest test --tests com.flightbooking.SecurityTest
```

Result:

```text
BUILD SUCCESSFUL
```

## Automated Report Evidence

Gradle automatically generated the test evidence after the security test suite ran.

| Evidence | Location | Result |
|---|---|---|
| HTML security test report | `build/reports/tests/test/classes/com.flightbooking.SecurityTest.html` | 12 tests, 0 failures, 100% successful |
| HTML test summary | `build/reports/tests/test/index.html` | Successful test run |
| JUnit XML result | `build/test-results/test/TEST-com.flightbooking.SecurityTest.xml` | `tests="12"`, `failures="0"`, `errors="0"` |
| Source test file | `src/test/kotlin/com/flightbooking/SecurityTest.kt` | Security test implementation |

## Security Areas Covered

| Area | Test Evidence | Expected Security Behaviour |
|---|---|---|
| Protected loyalty route access | `GET /loyalty should redirect unauthenticated user to /login` | Unauthenticated users are redirected to `/login?redirect=/loyalty`. |
| Loyalty history access control | `GET /loyalty/history should redirect unauthenticated user` | Unauthenticated users cannot access loyalty history directly. |
| Loyalty rewards access control | `GET /loyalty/rewards should redirect unauthenticated user` | Unauthenticated users cannot access rewards directly. |
| Booking details access control | `GET /manage-booking/details should redirect unauthenticated user to login with encoded return path` | Protected booking details redirect to login and preserve a safe encoded return path. |
| Admin dashboard access control | `GET /management should redirect unauthenticated user to login` | Unauthenticated users cannot access the management dashboard. |
| Admin PDF report access control | `GET /management/report.pdf should redirect unauthenticated user to login` | Unauthenticated users cannot download the admin PDF report. |
| API authorization | `GET /api/manage-booking/detail should return 401 without login` | Protected API endpoints return `401 Unauthorized` without a valid session. |
| Seat lock API authorization | `POST /api/seat-lock should return 401 without login` | Seat lock mutation APIs reject unauthenticated requests. |
| Open redirect prevention | `GET /language should block open redirect attempts` | External redirect attempts such as `//evil.example` are replaced with `/home`. |
| Public page availability | `/home`, `/login`, `/register` tests | Public pages remain accessible without authentication. |

## Report Values Observed

From `build/reports/tests/test/classes/com.flightbooking.SecurityTest.html`:

```text
12 tests
0 failures
0 ignored
3.325s duration
100% successful
```

From `build/test-results/test/TEST-com.flightbooking.SecurityTest.xml`:

```xml
<testsuite name="com.flightbooking.SecurityTest" tests="12" skipped="0" failures="0" errors="0">
```

## Conclusion

The application has automated security testing evidence for authentication gates, API authorization checks, safe redirects, and public route access. The latest local Gradle run completed successfully with 12 security tests and no failures.

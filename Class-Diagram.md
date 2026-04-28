The user enters the system through `Routing`, which calls service objects such as `FlightService`, `BookingService`, `SeatService`, and `LoyaltyService`. These services contain the business logic.

The database layer is represented by Exposed `Table` objects. For example, `Users`, `Bookings`, `Flights`, `Tickets`, and `Seats` are Kotlin objects that map to database tables.

The central booking flow is:

1. A `Users` record can own many `Bookings`.
2. A `Bookings` record can include many `Passengers` through `BookingPassengers`.
3. A `Tickets` record links a booking, passenger, and flight.
4. A `Seats` record belongs to a flight.
5. A `SeatAssignments` record links a ticket to a seat.
6. A `Payments` record belongs to a booking.

The loyalty flow is:

1. A user has one `LoyaltyAccounts` record.
2. A user can have many `LoyaltyTransactions`.
3. Rewards are stored in `RewardsCatalog`.
4. Redeemed rewards are stored in `UserRewardInventories`.
5. Rewards applied to a booking are stored in `BookingEnhancementApplications`.

The flight search flow uses `Flights`, `Airports`, `Airlines`, and `Fares`, then returns DTOs such as `Itinerary` and `Leg` for the UI.

---

```mermaid
classDiagram
    direction LR

    class Routing {
        +configureRouting()
    }

    class UserRepo {
        +findById(userId)
        +findByEmailOrUsername(identifier)
        +createUser(username, email, password)
        +updatePassword(userId, password)
    }

    class FlightService {
        +getAllAirports()
        +searchAirportSuggestions(query)
        +searchAirlineSuggestions(query)
        +searchItineraries(...)
        +buildResultsViewModel(...)
        +invalidateSearchCache()
    }

    class BookingService {
        +createBooking(...)
        +getBookingsForUser(userId, bookingType)
        +getBookingDetailForUser(userId, bookingId)
        +updateBookingSeatsForUser(...)
        +requestRefundForUser(...)
        +changeFlightDate(...)
        +sendConfirmationEmail(...)
    }

    class SeatService {
        +getSeatAvailability(flightId, travelDate, draftId)
        +lockSeat(input)
        +unlockSeat(input)
        +clearDraftLocks(userId, draftId)
    }

    class LoyaltyService {
        +getDashboard(userId)
        +getAccountSummary(userId)
        +redeemReward(userId, rewardId)
        +calculatePointsForTier(tier, spend)
        +getPointsEarnedForBooking(pnr)
    }

    class PassengerService {
        +getPassengersByUserId(userId)
        +addPassenger(userId, input)
        +updatePassenger(userId, passengerId, input)
        +deletePassenger(userId, passengerId)
    }

    class AdminService {
        +buildOverview()
        +buildFlightsPage(...)
        +buildReservationsPage(...)
        +createFlight(input)
        +invalidateCaches()
    }

    class ComplaintService {
        +submitTicket(userId, subject, content)
        +buildUserComplaintsView(userId)
        +buildAdminComplaintsPage()
        +replyToTicket(...)
    }

    class SharedItineraryService {
        +createSharedItinerary(userId, name, request)
        +getSharedItinerary(shareId)
        +payloadJson(record)
    }

    class ChatService {
        +handleSearchMessage(request)
        +buildRoundtripReturnOptions(request)
    }

    class EmailService {
        +isConfigured()
        +sendBookingConfirmation(...)
        +sendPasswordResetCode(...)
    }

    class BookingPdfService {
        +buildBookingPdf(...)
    }

    class AdminReportPdfService {
        +buildReport(...)
    }

    class Users {
        userId
        username
        role
        email
        passwordHash
        createdAt
    }

    class Airlines {
        airlineIataCode
        airlineName
    }

    class Airports {
        airportIataCode
        airportName
        city
        country
        latitude
        longitude
        timezone
    }

    class Flights {
        flightId
        airlineIataCode
        originalAirport
        destinationAirport
        status
        aircraftType
        departureTimeUtc
        arrivalTimeUtc
    }

    class FlightStatusOverrides {
        overrideId
        flightId
        travelDate
        status
        changedBy
        changedAt
    }

    class Fares {
        flightId
        economy
        economyTax
        business
        businessTax
        first
        firstTax
    }

    class Bookings {
        bookingId
        bookingReference
        userId
        status
        totalPrice
        createdAt
    }

    class Passengers {
        passengerId
        userId
        fullName
        passportNumber
        dateOfBirth
        ffpNumber
    }

    class BookingPassengers {
        bookingId
        passengerId
        passengerType
    }

    class Tickets {
        ticketId
        bookingId
        passengerId
        flightId
        cabinClass
        ticketStatus
        travelDate
    }

    class Seats {
        seatId
        flightId
        seatNumber
        seatType
        seatPosition
    }

    class SeatAssignments {
        seatAssignmentId
        ticketId
        seatId
        travelDate
        status
        lockedBy
    }

    class SeatLocks {
        seatLockId
        seatId
        flightId
        passengerId
        userId
        bookingDraftId
        expiresAt
    }

    class Payments {
        paymentId
        bookingId
        amount
        currency
        method
        status
        paidAt
    }

    class LoyaltyAccounts {
        userId
        rewardPoints
        tierPoints
        tierLevel
    }

    class LoyaltyTransactions {
        transactionId
        userId
        bookingId
        type
        rewardPoints
        tierPoints
    }

    class RewardsCatalog {
        rewardId
        name
        pointsCost
        cashPriceGbp
        category
        isActive
    }

    class UserRewardInventories {
        inventoryId
        userId
        rewardId
        availableQuantity
    }

    class BookingEnhancementApplications {
        applicationId
        userId
        bookingId
        rewardId
        inventoryId
        flightId
        status
    }

    class SupportTickets {
        ticketId
        userId
        subject
        content
        status
        respondedBy
    }

    class SharedItineraries {
        shareId
        createdByUserId
        tripType
        origin
        destination
        outboundData
        inboundData
        status
    }

    class Leg {
        flightId
        airline
        from
        to
        departure
        arrival
        durationMin
    }

    class Itinerary {
        stops
        legs
        totalDurationMinutes
        totalPrice
    }

    class FlightData {
        flightId
        from
        to
        departure
        arrival
        fareType
        price
    }

    class LoyaltyDashboardData {
        pointsBalance
        tierPoints
        tierInfo
        history
        rewards
        wallet
    }

    class LoyaltyHistoryItem
    class LoyaltyRewardItem
    class LoyaltyWalletItem

    Routing ..> UserRepo
    Routing ..> FlightService
    Routing ..> BookingService
    Routing ..> SeatService
    Routing ..> LoyaltyService
    Routing ..> PassengerService
    Routing ..> AdminService
    Routing ..> ComplaintService
    Routing ..> SharedItineraryService
    Routing ..> ChatService
    Routing ..> EmailService

    UserRepo ..> Users
    FlightService ..> Flights
    FlightService ..> Airports
    FlightService ..> Airlines
    FlightService ..> Fares
    FlightService ..> Itinerary
    Itinerary "1" *-- "1..*" Leg

    BookingService ..> Bookings
    BookingService ..> Passengers
    BookingService ..> Tickets
    BookingService ..> Payments
    BookingService ..> SeatAssignments
    BookingService ..> BookingEnhancementApplications
    BookingService ..> EmailService
    BookingService ..> BookingPdfService

    SeatService ..> Seats
    SeatService ..> SeatLocks
    SeatService ..> SeatAssignments
    SeatService ..> Tickets

    LoyaltyService ..> LoyaltyAccounts
    LoyaltyService ..> LoyaltyTransactions
    LoyaltyService ..> RewardsCatalog
    LoyaltyService ..> UserRewardInventories

    PassengerService ..> Passengers
    AdminService ..> Flights
    AdminService ..> Bookings
    AdminService ..> Tickets
    AdminService ..> AdminReportPdfService
    ComplaintService ..> SupportTickets
    ComplaintService ..> EmailService
    SharedItineraryService ..> SharedItineraries
    SharedItineraryService ..> FlightData
    ChatService ..> FlightService

    Airlines "1" <-- "0..*" Flights : airline
    Airports "1" <-- "0..*" Flights : origin
    Airports "1" <-- "0..*" Flights : destination
    Flights "1" *-- "1" Fares
    Flights "1" <-- "0..*" FlightStatusOverrides

    Users "1" <-- "0..*" Bookings
    Users "1" <-- "0..*" Passengers
    Users "1" <-- "0..1" LoyaltyAccounts
    Users "1" <-- "0..*" LoyaltyTransactions
    Users "1" <-- "0..*" SupportTickets
    Users "1" <-- "0..*" SharedItineraries

    Bookings "1" <-- "0..*" Tickets
    Passengers "1" <-- "0..*" Tickets
    Flights "1" <-- "0..*" Tickets
    Bookings "1" <-- "0..*" Payments

    Bookings "1" <-- "0..*" BookingPassengers
    Passengers "1" <-- "0..*" BookingPassengers

    Flights "1" <-- "0..*" Seats
    Tickets "1" <-- "0..1" SeatAssignments
    Seats "1" <-- "0..*" SeatAssignments
    Seats "1" <-- "0..*" SeatLocks
    Users "1" <-- "0..*" SeatLocks
    Passengers "1" <-- "0..*" SeatLocks

    RewardsCatalog "1" <-- "0..*" UserRewardInventories
    Users "1" <-- "0..*" UserRewardInventories
    RewardsCatalog "1" <-- "0..*" BookingEnhancementApplications
    Bookings "1" <-- "0..*" BookingEnhancementApplications
    UserRewardInventories "0..1" <-- "0..*" BookingEnhancementApplications

    LoyaltyDashboardData "1" *-- "0..*" LoyaltyHistoryItem
    LoyaltyDashboardData "1" *-- "0..*" LoyaltyRewardItem
    LoyaltyDashboardData "1" *-- "0..*" LoyaltyWalletItem
```
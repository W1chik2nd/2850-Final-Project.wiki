## User Stories

### Mohamed’s User Stories (Amir)

#### User Story 1 — Fast Booking & Last-Minute Changes  
As **Amir** (a time-efficient businessman),  
I want to quickly book flights and manage last-minute changes within a single interface,  
So that I can maintain my professional schedule despite shifting deadlines.

**Priority:** Must Have | **Sprint:** 1

**Acceptance Criteria:**
 
- **Given** I have an existing confirmed booking,    
  **When** I open the manage booking page and request a date change,     
  **Then** the system updates my travel date and sends a confirmation email without requiring me to re-enter passenger details.    

- **Given** a flight is departing in less than 3 hours,  
  **When** I open the manage booking page and request a flight change to that flight,  
  **Then** the system rejects it with an explanation.  


#### User Story 2 — Visual Seat Selection for Comfort  
As **Amir** (a business traveller who values comfort),  
I want to select my preferred aisle seat from a clear visual seat map,  
So that I can travel comfortably and avoid uncertainty.

**Priority:** Should Have | **Sprint:** 2

**Acceptance Criteria:**  
- **Given** I am on the seat selection screen,  
  **When** I click on an available aisle seat on the aircraft map,  
  **Then** the seat should be highlighted and my total price updated if there is a selection fee.  

- **Given** a seat is already reserved by another passenger,  
  **When** I view the seat map,  
  **Then** that seat should be greyed out and unclickable to avoid confusion.


#### User Story 3 — VAT Receipt / PDF Invoice  
As **Amir** (the corporate expense claimant),  
I want to download a PDF receipt for my booking immediately after payment,  
So that I can upload it to my company's expense portal for reimbursement.

**Priority:** Should Have | **Sprint:** 2

**Acceptance Criteria:**  
- **Scenario 1: Generating the PDF**  
  **Given** I have successfully completed payment,  
  **When** I click the **"Download Invoice"** button on the confirmation page,  
  **Then** a PDF file should download containing the **Booking Reference**, **Flight Dates**, and **Total Price including VAT**.  

- **Scenario 2: Accessing Past Receipts**  
  **Given** I am logged into my account,  
  **When** I view my **"Past Bookings"** history,  
  **Then** I should see a **"Download Receipt"** button next to every completed flight.

---

### Weize’s User Stories (Margaret)

#### User Story 1 — Full Keyboard + Screen Reader Booking  
As **Margaret** (a visually impaired traveller using a screen reader),  
I want to navigate the entire booking interface using only keyboard controls and audible cues (ARIA labels),  
So that I can book flights independently without needing sighted assistance.

**Priority:** Must Have | **Sprint:** 1

**Acceptance Criteria:**  
- **Given** I am using a screen reader,  
  **When** I tab through the flight results,  
  **Then** the system should audibly announce the **flight number**, **time**, and **price** using ARIA labels.  

- **Given** I am navigating without a mouse,  
  **When** I press the **'Enter'** key on the **"Search Flights"** button,  
  **Then** the system should progress me to the next page showcasing the avaliable flights immediately.


#### User Story 2 — Fuzzy Destination Search  
As **Margaret** (an older traveler who may make typing errors),  
I want to have the search bar suggest the correct destination even if I misspell it or miss a character,  
So that I can find my flights without the frustration of "No Results Found" errors or having to search again.

**Priority:** Should Have | **Sprint:** 2

**Acceptance Criteria:**  
- **Given** I am typing a destination in the search bar,  
  **When** I type **"Lodon"** instead of **"London"**,  
  **Then** the system should display **"London"** as the top suggested result.  

- **Given** I am typing a destination in the search,  
  **When** I type something that doesn't match any of the avaliable airpots
  **Then** the system should prompt me to retype a valid airport without taking me to a "No results found" and making me search again.


#### User Story 3 — Plain-Text Email Confirmation  
As **Margaret** (the family organizer),  
I want to receive a plain-text booking confirmation via email,  
So that my screen reader can read the flight details to me without getting stuck on complex images or layout tables.

**Priority:** Should Have | **Sprint:** 2

**Acceptance Criteria:**  
- **Scenario 1: Plain Text Availability**  
  **Given** I have completed a booking,  
  **When** the confirmation email arrives in my inbox,  
  **Then** it must be a **"Plain Text"** email that lists the **Reference Number** and **Flight Times** clearly.  

- **Scenario 2: Screen Reader Parsing**  
  **Given** I am viewing the confirmation page,  
  **When** I use my screen reader (e.g., NVDA),  
  **Then** it must read the itinerary in a logical order rather than reading column headers randomly.

---  

### Peijun’s User Stories (Alex)

#### User Story 1 — Cancel/Delay Flight from Dashboard  
As **Alex** (the Operations Agent),  
I want to change a flight's status to cancelled or delayed via the dashboard,  
So that public users stop booking tickets for that flight immediately.

**Priority:** Must Have | **Sprint:** 3

**Acceptance Criteria:**  
- **Scenario 1: Instant Propagation**  
  **Given** Flight 101 is currently **"On Time"**,  
  **When** I change the status to **"Cancelled"** in the Admin Panel,  
  **Then** any user currently viewing Flight 101 on the public search page must see the button change to **"Unavailable"** upon their next refresh.  

- **Scenario 2: Preventing New Bookings**  
  **Given** Flight 101 has just been marked **"Cancelled"**,  
  **When** a user tries to submit a payment for a seat in their cart,  
  **Then** the transaction must fail with a **"Flight no longer available"** error message.


#### User Story 2 — Search Booking by Reference  
As **Alex** (the support agent),  
I want to search for a booking using the unique booking reference number,  
So that I can instantly pull up the correct customer details without scrolling through thousands of records.

**Priority:** Must Have | **Sprint:** 3

**Acceptance Criteria:**  
- **Scenario 1: Successful Search**  
  **Given** a booking exists with reference **"xxyy"**,  
  **When** I enter **"xxyy"** into the admin search bar,  
  **Then** the specific booking details (**passenger name, seat, price**) appear on screen.  

- **Scenario 2: Handling Not Found**  
  **Given** I enter a reference that does not exist (e.g., **"zzzz"**),  
  **When** I hit search,  
  **Then** the system must display **"No booking found"** rather than crashing or showing a blank table.


#### User Story 3 — Admin Seat Lock to Prevent Double Booking  
As a flight reservation system administrator,  
I can instantly lock a specific seat when booking it for someone,  
So that a customer on the public website cannot accidentally book the same seat that I’m booking for someone else.

**Priority:** Must Have | **Sprint:** 3

**Acceptance Criteria:**  
- **Given** that a seat is currently **"Available"** on the public website,  
  **When** I select that seat in the Admin Panel to begin a manual booking,  
  **Then** the seat status must instantly change to **"Unavailable"** for all other users on the public website.  

- **Given** I have locked a seat for a manual booking,  
  **When** I close the admin session or fail to complete the booking within a set time limit (**10 minutes**),  
  **Then** the system must unlock and return the seat to **"Available"** status for public customers.

---  

### Abdelrahman’s User Stories (Sam, Chloe, and Mateo):

### Sam User Stories: 

#### User Story 1 — Fast Search Results  
As **Sam** (the tech literate student),  
I can see flight search results load in a couple seconds,  
So that I don't get frustrated and assume the website is broken or unsafe.

**Priority:** Must Have | **Sprint:** 1

**Acceptance Criteria:**  
- **Given** that I have submitted a flight search,  
  **When** the system processes the request,  
  **Then** the results must be loaded and shown to me within a couple seconds on a standard 4G connection.  

- **Given** that the search results are being fetched from the database,    
  **When** the response time exceeds a couple seconds,    
  **Then** the system must display a loading screen to reassure me that the site is functioning.   


#### User Story 2 — Price Per Person (All Taxes Included)  
As **Sam** (the budget organizer),  
I can see the total trip price (including all taxes) immediately on the search results,  
So that I know exactly how much money to request from my friends before we book.

**Priority:** Must Have | **Sprint:** 1

**Acceptance Criteria:**
 
- **Given** I am viewing flight search results,    
  **When** a flight is listed,    
  **Then** the price shown is the final total including all taxes and fees with no hidden charges added at checkout.   

- **Given** I select a flight and reach the review page,    
  **When** I review the order summary,   
  **Then** the total matches what was shown on the results page for the number of passengers I selected.   


#### User Story 3 — Visual Map with Stopovers  
As **Sam** (the visual planner),  
I can view my flight route and stopovers plotted on an interactive map,  
So that I can instantly understand if a cheaper route has a complex or unreasonable layover.

**Priority:** Could Have | **Sprint:** 2

**Acceptance Criteria:**  
- **Given** I have selected a flight from **"London"** to **"Tokyo"** with a stop in **"Dubai"**,  
  **When** I view the details page,  
  **Then** the map must show three pins (**London, Dubai, Tokyo**) and a line connecting them.  

- **Given** the map API fails to load or the airport coordinates are missing,  
  **When** I view the flight details,  
  **Then** the system must fail gracefully and show a text-based list of stopovers instead of a broken map.


#### User Story 4 — Share Itinerary Link  
As **Sam** (the group’s planner),  
I can copy a direct link to a specific flight itinerary,  
So that I can share it in my group chat and get approval from my friends without them having to search for it themselves.

**Priority:** Could Have | **Sprint:** 3

**Acceptance Criteria:**
 
- **Given** I am viewing a booking confirmation or itinerary,   
  **When** I click "Share Itinerary",    
  **Then** a unique link is generated that anyone can open to view the itinerary without needing an account.   

- **Given** an itinerary link has been generated,   
  **When** someone opens it,   
  **Then** they see the flight details but cannot make changes to the booking.   

### Chloe User Stories:

#### User Story 1 — Account Creation
As a frequent solo traveler (Chloe),  
I can create a secure account,  
So that I don't have to manually enter my personal information every time I book a new trip.

**Priority:** Must Have | **Sprint:** 1

**Acceptance Criteria:**  
- **Given** the user is on the registration page,  
  **When** they enter a properly formatted email and a secure password and submit the form,   
  **Then** the system creates a new account, securely stores the data, and redirects them to the login page with a success message. 

- **Given** the user is filling out the registration form,   
  **When** they enter an invalid email format or an unsafe password,   
  **Then** the system prevents account creation and displays an error message explaining why.


#### User Story 2 — Previous Bookings
As a budget-conscious student (Chloe),   
I can view a history of my past flights and exactly how much I paid for them,   
So that I can estimate a realistic budget for my upcoming trips. 

**Priority:** Should Have | **Sprint:** 2

**Acceptance Criteria:**  
- **Given** the user is logged into their account,   
  **When** they navigate to the "Previous Bookings" section     
  **Then** the system displays a chronological list of their past trips. 

- **Given** the user is viewing their booking history  
  **When** they look at a specific past trip,  
  **Then** the interface clearly displays the date, destination, airline, and the exact final price paid. 

#### User Story 3 — Loyalty Progarm
As a strategic budgeter (Chloe), 
I can see a dedicated loyalty rewards page where I can view my loyalty points and redemption options, 
So that I can track my progress toward free flights and easily decide how to spend my miles.

**Priority:** Should Have | **Sprint:** 2

**Acceptance Criteria:**  
- **Given** the user is logged into their account and navigates to the "Loyalty Dashboard" page,  
  **When** the dashboard loads,  
  **Then** the system clearly displays their current, up-to-date points balance at the top of the screen.

- **Given** the user has previously booked flights,  
  **When** they view the rewards dashboard,  
  **Then** the system displays a "Points History" section showing the exact amount of miles earned for past trips and the amount of points redeemed on flights.

### Mateo User Stories:

#### User Story 1 — Colorblind-Friendly UI & Dark Mode 
As Mateo (a user with visual accessibility needs), 
I want to customize accessibility settings in my user profile, 
So that the entire booking system automatically adjusts its colour mode and contrast to be easily readable for me across all devices. 

**Priority:** Should Have | **Sprint:** 3


**Acceptance Criteria:**  
- **Given** I am logged into my account and navigating the profile settings page,  
  **When** I customize the accessibility settings,    
  **Then** the entire website must instantly showcase the options I customized. 

- **Given** I have previously customized accessibility settings on my account using my laptop,  
  **When** I log into the flight booking application on my mobile device,  
  **Then** the interface must automatically load with the settings I already applied without requiring me to customize it again. 


#### User Story 2 — Native Language Translation
As Mateo (an international exchange student), 
I want to select my native language from a global dropdown menu, 
So that I can accurately read the baggage policies and fare rules without needing to copy and paste text into a translator. 

**Priority:** Should Have | **Sprint:** 3

**Acceptance Criteria:**  
- **Given** I am on the flight search page,  
  **When** I change the language option from "English" to "Spanish",   
  **Then** all pages of the website now show in Spanish. 


- **Given** I have switched the site language to Spanish,  
  **When** I encounter a highly specific English term that cannot be directly translated,  
  **Then** the system should display the original term rather than a broken literal translation.

#### User Story 3 — Automated Chatbot Support
As Mateo (an introverted user who experiences language anxiety),   
I want to use an integrated text-based AI chatbot for booking assistance,   
So that I can resolve my issues at my own pace without the pressure of speaking to a human agent over the phone. 

**Priority:** Should Have | **Sprint:** 3

**Acceptance Criteria:**  
- **Given** I need help understanding a certain policy/condition,   
  **When** I open the Chatbot widget and type my question in my native language,   
  **Then** the chatbot should detect my language and reply with an accurate, translated answer to my question. 

- **Given** the chatbot cannot resolve my specific issue,     
  **When** it no longer can automate a solution,     
  **Then** it should offer to open a text-based support ticket rather than prompting me to call a support line number.

## Personas

### Persona #1: Sam (Student Traveller) — (Abdelrahman)

**Context & Role:**  
Sam, 21. Final year university student with a tight budget but loves travelling. He plans ahead to get the best travel deals. As a computer science student, he is highly tech-literate and gets annoyed by slow or unresponsive websites. He travels with friends, so he needs to share flight details easily for group approval.

**Goals & Success:**  
- **Efficiency:** Find the cheapest dates and routes without slow loading screens.  
- **Price Transparency:** See the full price (including taxes) upfront to split costs accurately.  
- **Collaboration:** Easily share flight details (e.g., **Copy Link** / **Share Itinerary**) with a group chat to get approval before booking.

**Pain Points:**  
- **Unresponsive Interfaces:** Buttons not reacting immediately or pages freezing during search.  
- **Mobile Incompatibility:** Sites breaking on mobile viewports when researching between lectures.  
- **Confusing Layovers:** Dislikes text-only itineraries; prefers visualising layovers.

**Constraints & Non-goals:**  
**Constraints:**  
- If the website takes too long to load, he assumes it is buggy and unsafe.  
- Uses a student debit card with a daily spending limit and no credit facility. He cannot front the cost for the whole group, so he must know the **price per person**.  
- Rarely books immediately; he must wait for group approval, so sharing the itinerary is essential.

**Non-goals:**  
- Doesn’t care about luxury (upgrades, lounge access). Expects the system to show the cheapest standard fare without upsells.  
- Does not care about miles/tier points; always chooses the cheapest ticket.  
- Doesn’t care which airline operates the flight; will book unknown carriers if cheaper.

---

### Persona #2: Amir (Business Traveller) — (Mohamed)

**Context & Role:**  
Amir, 58. Management consultant travelling frequently for client meetings across cities. Books on short notice and often adjusts plans due to schedule changes. He prefers the fastest routes and comfortable seats. Primarily books on laptop during work hours but checks booking details on mobile while travelling.

**Goals & Success:**  
- **Time Efficiency:** Filter **direct flights only** and sort by **shortest duration** to find the quickest route.  
- **Comfort:** Book a comfort seat in advance.  
- **Flexibility:** Easily modify or cancel bookings when plans change.  
- **Loyalty Value:** Track and benefit from loyalty points automatically.

**Pain Points:**  
- Slow loading or cluttered booking flows.  
- Unclear seat availability or booking status.  
- Delays in processing modification/cancellation requests.  
- Having to call support to modify trips or request a VAT invoice.

**Constraints & Non-goals:**  
**Constraints:**  
- Needs quick booking and last-minute modifications near departure time.  
- Uses both laptop and mobile; requires consistent performance across devices.  
- Requires immediate, itemised VAT receipt for reimbursement.

**Non-goals:**  
- Does not care about price; prioritises convenience and time.  
- Travels solo; will never use **Share Itinerary** and views those buttons as clutter.  
- Does not care about hotel/transfer upsells; company arranges these.

---

### Persona #3: Margaret (Accessibility User) — (Weize)

**Context & Role:**  
Margaret, 68. Retired teacher who enjoys travelling with her family and books holiday flights for them. Due to age-related vision decline, she increases text size and sometimes uses a screen reader. She prefers clear, simple, well-structured interfaces.

**Goals & Success:**  
- **Fuzzy Search:** Can make spelling mistakes but expects the system to return intended results without retyping.  
- **Verification:** Wants a **Review** step showing itinerary in plain-text, high-contrast format for manual reading or screen reader confirmation.  
- **Accessible Retrieval:** Needs booking confirmation via plain-text email or a simple PDF (not graphic-heavy HTML emails).

**Pain Points:**  
- **Screen Reader Compatibility:** Incomplete support makes navigation difficult.  
- **Timer Anxiety:** Session countdowns cause panic; she abandons purchases to avoid rushed mistakes.  
- **Contrast Issues:** Cannot read low-contrast text (e.g., grey placeholder text on white background).

**Constraints & Non-goals:**  
**Constraints:**  
- **Keyboard Navigation:** Uses tab key; focus state must be thick, high-contrast, and clearly visible.  
- **Screen Reader Tags:** All images need alt-text; icons need aria-labels for screen readers.  
- **Zoom Stability:** Layout must not break or require horizontal scrolling at high zoom levels.

**Non-goals:**  
- Does not care about animations or fancy UI; just wants to book easily.  
- Does not want complex account creation.  
- Does not prioritise frequent flyer status or airline reward points.

---

### Persona #4: Alex (Admin User) — (Peijun Gu)

**Context & Role:**  
Alex is the administrator of the flight reservation system and works in the airline operations office. He understands reservation and ticketing procedures and can quickly query prices and seat availability. He verifies customer booking information, maintains reservation accuracy, handles errors/system issues, and ensures stable system operation.

**Goals & Success:**  
- **Accuracy:** Ensure reservation info is correct and seat allocation matches system records.  
- **Reduce Impact:** Prevent double/over-booking; when selecting a seat/flight to modify, the system must **instantly lock** it from the public interface to prevent race conditions.  
- **Efficiency:** Manage disruptions (e.g., cancellations) via a single **update status** action that notifies affected passengers and blocks new bookings automatically.

**Pain Points:**  
- Wastes time scrolling long lists to find a booking; needs search by **booking reference**.  
- Public site updates lag after cancellations, allowing new bookings for cancelled flights and creating refund workload.  
- Must restart bookings when public users take seats he was booking for customers (race condition frustration).

**Constraints & Non-goals:**  
**Constraints:**  
- **Delay Prediction:** Cannot predict delays/cancellations; needs frequent flight status monitoring.  
- **Inventory Lock:** Selecting a seat for rebooking must instantly lock inventory from the customer side.  
- **Legacy Hardware:** Office computers are 4 years old with limited bandwidth; app must be lightweight.

**Non-goals:**  
- Does not care about interface attractiveness; wants stability, accuracy, and speed.  
- Not responsible for adding flights or adjusting prices; does not want those capabilities.  
- Does not need tutorials; he is an expert user.

***
### Persona #5: Chloe (Solo traveller) — (Abdelrahman)

**Context & Role:**

Chloe, 27. Starbucks Barista who loves taking solo trips to explore new cities or visit long-distance friends. Since she pays for everything herself, she is highly strategic about collecting loyalty points and air miles to help fund her independent travels. She manages all her own itineraries and relies on seamless digital experiences to keep her personal travel data organized in one place. 

 
**Goals & Success:**

* **Account Creation:** Wants to create a secure account to save her searches and traveler details so she doesn't have to input the same information everytime she books a trip. 

* **Loyalty Maximization:** Wants to securely save her frequent flyer numbers to her profile so they automatically apply to every booking she makes, ensuring she never misses out on points.  

* **Budget Tracking:** Wants to easily view her past booking history and exactly how much she paid for previous trips so she can accurately estimate budgets for future holidays.  

**Pain Points:**

* **Data Loss:** Gets incredibly frustrated when she finds the perfect flight but loses it because she couldn't save her session or create an account.  

* **Missed Rewards:** Hates having to manually hunt down and type in her 10-digit airline loyalty numbers for every single flight, which sometimes leads to typos and missing out on valuable miles.  

* **Financial Uncertainty:** Dislikes losing track of what she spent on flights last year, making it hard to tell what a "good deal" looks like now when booking new trips.  

**Constraints & Non-goals:**

**Constraints:**  

* Chloe sometimes uses public Starbucks Wi-Fi, so she relies on secure login/logout features to keep her personal booking data, payment info, and loyalty numbers safe. 

* Chloe often researches flights on her phone during her work breaks. Because her sessions are frequently interrupted, the system must keep her securely logged in so she doesn't lose her flight selection when she closes her browser/phone. 

**Non-goals:**

* Chloe doesn’t care for luxury business class upgrades right now, her primary use for loyalty points is to score free economy flights for herself later. 

* Chloe doesn't want promotional spam emails, she only creates an account for the functional benefit of saving data, reviewing history, and earning miles. 

***
### Persona #6: Mateo (International Exchange Student) — (Abdelrahman)

**Context & Role:**

Mateo, 20. An international exchange student studying abroad. He frequently books flights to visit his home country for the holidays or takes short weekend trips to explore nearby cities. He has Deuteranopia (red-green colour blindness). Because English is his second language, he sometimes struggles with complex language that concern his booking (like specific baggage allowances or fare conditions). He is introverted and gets nervous speaking on the phone, preferring digital/text-based communication where he can take his time to read and respond.
 
**Goals & Success:**

* **Language Translation:** Wants to instantly switch the website's language to his native language so he can confidently understand.

* **Website Colour Theme:** Wants to toggle a colourblind-friendly interface (or high-contrast Dark Mode) so he can easily differentiate between  the colours of the website. 

* **Non-human Support:** Wants torResolve booking issues or ask questions via an automated chatbot rather than calling a human customer service agent.  

**Pain Points:**

* **Colour-Reliant UI::** Seat maps that use only red and green colours to show availability, making it impossible for him to know which seats are actually free.   

* **Language Barrier:** Misunderstanding ticket policies because they are written in dense, complex English. 

* **Phone Anxiety:** Having to call a support hotline when a flight is changed, worrying he might not understand the agent's accent or that they won't understand his 

**Constraints & Non-goals:**

**Constraints:**  

* Mateo cannot rely on colour alone to convey information, so the interface must use distinct shapes/icons or text labels alongside high contrast colours to ensure he can easily navigate the site.

* Mateo books using a foreign bank account. To manage his study abroad budget, the system must show him the final price in his native currency upfront.

**Non-goals:**

* Mateo doesn't want to talk to a human agent under any circumstances unless absolutely necessary. 

* Maeto doesn't care about reading a translated travel blog or destination guides, he just needs the basic booking tools and website translated.  
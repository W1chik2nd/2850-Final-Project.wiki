# How Our Personas and User Stories Changed

We started with four personas: Alex (admin), Margaret (accessibility), Amir (business traveller), Sam (student). They were fine for Sprint 1. Chloe and Mateo both came later, and both times the reason was basically the same, we wanted to implement a feature but then realised we had no actual user to build it for.

---

## Chloe

After Sprint 1 we decided to add a loyalty points system. Then we looked at the four personas and none of them really needed it. Alex is staff. Amir expenses his flights. Sam wants cheap fares. Margaret's only requirement is being able to use the site at all. We were about to spend a sprint on a feature with nobody behind it.

That's where Chloe came from. She's a barista who travels solo and uses loyalty points to pay for trips she couldn't otherwise afford. Not as a bonus, that's how she funds travel. She needed frequent flyer numbers saved to her account so they applied automatically. She also needed booking history with actual prices, not just a list of trips, she looks back at what she spent to work out whether a new price is reasonable.

Loyalty account creation went from Could Have to Must Have. Loyalty points automatically getting added to the users' account after completing a booking was just a thought and then went straight to Should Have. Booking history with pricing was previously just an admin feature and became a proper user feature.

---

## Mateo

Language switching, currency conversion, the chatbot, and colour-blind mode were all being discussed before we created Mateo's persona. We'd started some of them mid-project because they seemed like good features to have and the infrastructure was already there.

So we created Mateo. He's an international exchange student with Deuteranopia who books in a second language and pays with a foreign bank account.

Writing his constraints out was when we noticed the seat map issue. It used red and green to show availability. For someone who can't distinguish those colours, that's just two identical looking colours. Colour-blind mode wasn't a must-have at the start, we added it because once we'd written down Mateo's constraints we couldn't really justify not doing it.

The chatbot moved up for similar reasons. It had been on the backlog for weeks without anyone prioritising it. Mateo's job story was basically "sort out booking problems without calling anyone" and that was clear enough.

Language switching also got proper acceptance criteria, the whole interface has to switch, not just bits of it. Currency conversion picked up a constraint: the converted total has to appear before payment, not after, because Mateo's bank flags unexpected foreign charges. Colour-blind mode and dark mode both went from Could Have to Should Have in the same sprint, the CSS work for both was overlapping anyway so we did them together.

---

## Summary

| Story | Before | After | Why |
|---|---|---|---|
| Loyalty system | Could Have | Must Have | Chloe — no other persona needed it |
| Loyalty points auto-added to account | Not in backlog | Should Have | Chloe had lost miles before from mistyping numbers |
| Booking history with prices | Admin report only, won't have (for user) | Should Have, user-facing | Chloe uses old prices to judge whether new ones are fair |
| Language switching | Could have | Should Have | Mateo gave it something to actually test |
| Currency conversion | Could have | Should Have | Mateo's bank flags unexpected foreign charges |
| Colour-blind mode | Not in backlog | Should Have | Seat map was two identical-looking states for Mateo |
| AI chatbot | Could Have | Should Have | Mateo won't call customer support |
| Dark mode | Could Have | Should Have | CSS overlapped with colour-blind mode, did both |
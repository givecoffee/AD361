# Defect Management

Defect:
the actual result doesn't match the expected result, and the problem is in the product itself

Test issue:
the problem is with the test, not the app (wrong steps, wrong data, environment not set up right)

Requested change:
something someone wants that isn't in the requirements, so the app isn't technically "wrong"

Needs more investigation:
we can see something off but we don't have enough info yet to say whose problem it is

The big thing I kept reminding myself is that a finding isn't automatically a defect. You have to go back to the requirements and ask "does the requirement actually say this?" If it doesn't, it's probably a change request. If the requirement says it and the app doesn't do it, that's a defect.

Severity = how bad the impact is
Priority = how soon it should get fixed

These don't always line up. Something can be low severity but high priority (like a typo on the home page before a launch) or high severity but lower priority (a crash in a feature nobody uses yet).

## Requirements I tested against

- R1: A reservation may include 1-12 guests
- R2: A reservation may last 1-31 nights
- R3: Check-in must occur before checkout
- R4: All requested nights must be available
- R5: A valid reservation includes a one-time $50 cleaning fee
- R6: Invalid information must produce an error

## Starting the app

Same as LP06, the app needs 2 terminals in GitBash (or whatever terminal you prefer):

```
cd ~/LP08/airbnb-clone-ts
npm install
npx json-server --watch db.json --port 3001
```

Then in the second terminal:

```
npm run dev
```

json-server is the rentals data on port 3001 and the app runs on 5173. I started on the Home page every time so the rentals would load (they only load from Home, which I found back in LP06).

## Step 1: Classify the Findings

| Finding | Classification | Explanation |
| ------- | -------------- | ----------- |
| 1. Booking form accepts more than 12 guests (13 and 100 both saved) | Product defect | R1 says 1–12 guests. The guests field only has min="1" so 0 gets blocked but there is no max at all. Expected an error, got a saved booking instead. |
| 2. There's no checkout date or number of nights on the form, only one "Date" field | Product defect | R2 and R3 are about nights and check-in before checkout. With only one date there's no way to book more than one night or check the dates are in the right order. The requirement exists and the app just doesn't do it. |
| 3. Same rental can be booked twice on the same date (Ski Chalet on 12/24 twice) | Product defect | R4 says all requested nights must be available. Nothing checks existing bookings before saving a new one, so you can double book a place. |
| 4. Rental dropdown shows Cozy Cabin, but if you don't touch it the booking saves with a blank rental | Product defect | R6 says invalid info must produce an error. A booking with no rental is invalid and there's no error. The dropdown looks like it has a value but the form state is still empty. |
| 5. No price, total, or $50 cleaning fee shown anywhere | Needs more investigation | R5 says the fee is included, but the app doesn't show or store any pricing for bookings at all. I can't tell if the fee is "missing" or if pricing just isn't built in this version yet. Would need to ask the product owner if pricing is in scope for this build before calling it a defect. |
| 6. Home page is blank and the rental dropdown is empty | Problem with the test | This happened when json-server wasn't running. The app needs the API on port 3001 and the starter README doesn't mention it. Once I started json-server everything loaded, so this was my setup, not the app. |
| 7. No confirmation after booking and bookings are gone after a page refresh | Requested change | It would be a better experience, but none of the requirements say anything about a confirmation message or saving bookings after refresh. So it's a change request, not a defect. |

Finding 6 was a good reminder that if you report something like that as a defect, a developer is going to spend time on it and then come back with "works on my machine." Checking the environment first saves everyone time.

## Step 2: Defect Report

I picked finding 1 since it maps straight to one requirement and it's really easy for someone else to reproduce.

| Field | Information |
| ----- | ----------- |
| Defect ID | NVB-001 |
| Title | Add Booking form accepts guest counts above the 12 guest limit |
| Date Reported | 12/06/2026 |
| Reporter | Rae |
| Application or Feature | North Vacation Booking, Add Booking form (/bookings/add) |
| Test Environment | Local build, Vite dev server at localhost:5173, json-server at localhost:3001 with the provided db.json, Chrome and Firefox on desktop |
| Preconditions | json-server is running on port 3001 and the app is running. User starts on the Home page so the rentals list loads. |
| Steps to Reproduce | 1. Open http://localhost:5173/ and wait for the rentals to show. 2. Click Add Booking in the nav bar. 3. Pick Cozy Cabin from the Rental dropdown. 4. Set Date to 12/20/2026. 5. Type 13 in Number of Guests. 6. Click Confirm Booking. 7. Click Bookings in the nav bar. |
| Expected Result | The booking is not saved and an error says the number of guests must be between 1 and 12. |
| Actual Result | No error shows. The booking saves and the Bookings page shows "Rental: Cozy Cabin Date: 2026-12-20 Guests: 13". Same thing happens with 100 guests. |
| Severity | Medium |
| Priority | High |
| Status | New |
| Related Requirement or Test Case | R1: A reservation may include 1–12 guests. Also R6: Invalid information must produce an error. Guest partitions from LP03 (1–12 valid, 13 and up invalid). |
| Supporting Evidence | Screenshot of the form with 13 entered, screenshot of the Bookings page showing the 13 and 100 guest bookings. A short screen recording of the steps would also help. |

Form with 13 guests entered:

![13 guests on the form](screenshots/guests13Form.png)

![Add booking with 13 guests](screenshots/AddBooking13Guests.gif)

Bookings page after submitting 13 and 100:

![bookings over the guest limit](screenshots/bookingsOverLimit.png)

![bookings over 100](screenshots/BookingsAt100.gif)

Possible cause: in AddBooking.tsx the guests input only has min="1" and no max="12", and handleSubmit sends the form data straight to addBooking without checking anything. So the only validation is whatever the browser does with the HTML attributes.

How I'd track it: New → Assigned to a dev → Fixed → Retest with 12 (should pass), 13 (should error), 0 and 1 to make sure the low end still works → Closed if all pass, or Reopened if 13 still saves.

## Step 3: Severity and Priority

| Defect | Severity | Priority | Explanation |
| ------ | -------- | -------- | ----------- |
| 1. Accepts more than 12 guests | Medium | High | Booking still works, but it lets through bookings that break a business rule (more people than a place is meant to hold). The fix is small (add a max and a check) so it should be done before the next release. |
| 2. No checkout date / number of nights | High | High | A major part of booking a vacation doesn't work. You can't book more than one night, and R2 and R3 can't even be tested until this exists. Not critical since you can still make a booking, but it needs to be there before release. |
| 3. Double booking the same rental and date | High | Urgent | This is the one that would cause real problems for customers. Two people showing up to the same place on the same night. That's money, refunds, and trust, so fix it right away. |
| 4. Blank rental saves when dropdown isn't touched | High | High | The booking is basically useless without a rental, and since Cozy Cabin looks selected by default a lot of users would hit this without knowing. Higher severity than the guest bug, but it's a quick fix (set the default value or add a placeholder option and require it). |

Defect 3 is the only one I marked Urgent. Defects 2 and 4 are just as severe, but double booking actually hurts someone outside the app, and the other two just give bad or incomplete booking data.

## Root causes and what could prevent these

Looking at the code, most of these come from the same place. The form trusts whatever is typed in and saves it with no validation, and there's no check against other bookings. A shared validation function that checks the guests, dates, and rental before calling addBooking would cover findings 1, 2 (once checkout exists) and 4.

For process, having the requirements turned into test cases before the form was built (like the equivalence partitions we did in LP03) would have caught the 13 guest boundary early. And adding json-server to the starter README would stop finding 6 from happening to the next tester.

## AI Disclosure

AI used for the drafting of this write-up as well as testing ideas.

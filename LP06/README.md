# Experience-Based Testing  

Main focal points: 

Error Guessing:
predicting what might break

Exploratory Testing:
have a goal in mind and take notes

Checklist-based Testing:
a list of specific checks, noting whether each one passes or fails

Acceptance testing:
can the user do what they need to do?

First three are more from the tester perspective, while the last type of testing is ensuring the user is able to finish what they came to do. 

Error guessing - we went through some of the login / account creation examples so now we can poke at the booking form. It has a few parts to test and there is a goal at the end (to book a stay)

Booking there can be a few things that can go wrong, before opening any of the files or starting on anything I did ask myself what are a few things that could go wrong with booking:

1. You might try to book and forget to put how many people are staying. (empty field or maybe you want to edit it later)
2. You are somehow able to book an earlier date than your current date. 
3. The choices dropdown seems to not save the choices you made (maybe a particular room or accommodation)
4. The format that all of the information is in on the confirmation page is confusing. (Using computer-generated times in UTC for example)
5. You are not able to view your booking afterwards.

These are just a few things we could look out for, but the goal is to allow the user to complete a booking and all of the information that is required is sent with something in it (no incorrect time logic, empty fields, etc.)

## Exploratory testing 

Testing WITHOUT script, but we have a goal in mind. Ya try something, you see what happens, and then you let it roll into what you want to try next. The goal in the end is what keeps you on track and going down other testing avenues. The charter, the goal you have in mind, has a formula somewhat like this:

Explore (the feature in mind) with (what you try) to discover (more about what you want to learn)

For our search example, the search bar needs to account for different spellings, partial names, and capitalization differences (not being case sensitive). However, for booking we are looking to have a charter that ties around some of the guesses made earlier. (Just throwing spaghetti at the wall and seeing what sticks)

## Charter 

Explore 'Add Booking' form with empty fields, past dates, and different rental choices to discover whether a booking gets saved with complete and correct info. 

## Starting the app

In GitBash, navigated to the project folder, app directory and used the command to install, run the JSON server, start the database, and then launch the app:

```
cd ~/StarterLP06/airbnb-clone-ts
```

```
npm install
```

```
npx json-server --watch db.json --port 3001
```

(Leave this server open, you will need this for your list of rentals) App needs 2 terminals: json-server (data on port 3001) + npm run dev (app on 5173). If Home is blank, json-server isn't running.

```
npm run dev
```

Leave 2 terminals opened and here are the rentals resources for the browser: http://localhost:3001/rentals 

JSON server up (1st terminal:

![JSON server up](screenshots/JSONserverUp.png)

App running (2nd terminal):

![App is running](screenshots/AppRunning.png)

Trying to book without touching the dropdown (observed it showed Cozy Cabin) but did not touch it, put a date of 01/01/2027, left number of guests at 1. After clicking Confirm Booking, checked Bookings and it does not show a location. 

Included is gif of this:
![booking for no rental](screenshots/bookingNoRental.gif)


Interesting note: I noticed is that the rentals only load when you visit the Home Page first. 

|What I Tried|What Happened|What I Decided to Try Next|
|---|---|---|
|Left the Rental dropdown alone (it showed Cozy Cabin), picked 01/01/2027, guests at 1, clicked Confirm Booking|Booking showed up on the Bookings page but Rental was blank. Also nothing happened on screen after I clicked Confirm, no message and the form kept my info|Actually pick a rental to see if it saves when I change the dropdown|
|Picked Beachfront Condo, 02/01/2027, 1 guest|Saved correctly with Beachfront Condo|So the dropdown only saves if you change it. Next try guess #1, leave guests empty|
|Picked Ski Chalet, 03/01/2027, deleted the guest number so it was empty|It let me submit. Booking shows "Guests:" with nothing after it|Try bad guest numbers instead of empty ones|
|Guests at 0, -2, and 1.5|Browser blocked all three with a popup (has to be 1 or more, has to be a whole number)|Try a really big number since there's a minimum but maybe no maximum|
|Guests at 500|Went through, no limit at all|Move on to guess #2, past dates|
|Picked Cozy Cabin, date 01/01/2020|Went through, no problem. You can book a date from years ago|Try leaving the date empty to compare|
|Left the date empty|Browser blocked it with "Please fill out this field." The date is the only field that's actually required|Since nothing happens after Confirm, try clicking it twice|
|Picked Luxury Villa, 05/05/2027, clicked Confirm Booking twice|Luxury Villa shows up twice on the Bookings page|Guess #5, refresh the Bookings page to see if they stick around|
|Refreshed the Bookings page|Every booking was gone and the page was totally blank, not even a "no bookings yet" message|Refresh/open the Add Booking page directly instead of clicking from Home|
|Typed localhost:5173/bookings/add straight into the URL bar|Rental dropdown was completely empty. I could still submit with just a date and it saved a booking with no rental|Out of time, saving the rest for another session|

What I figured out: the app keeps bookings in memory only (React state), not in the json-server database, so a refresh wipes everything. Also the rentals only get loaded when you visit Home first, which is why the dropdown is empty if you go straight to Add Booking. The dropdown bug is sneaky because it LOOKS like Cozy Cabin is picked, but what you see and what the app saves are two different things.

Ideas for a future session (outside my charter):

- Search only looks at rental names, not cities. Searching "Seattle" might not find Cozy Cabin
- Can you even pick Cozy Cabin on purpose? It's already the one showing, so selecting it again might not count as a change
- What do the More / Save / heart / share buttons on the rental cards actually do

## Step 3: Checklist-Based Testing

Checklist is more like a to-do list of specific checks. Each one is one small thing with a clear pass or fail, and you can reuse it every time the form changes. A lot of these came straight out of my guesses and exploring.

|Check|Result|Notes|
|---|---|---|
|Can't submit without a date|Passed|Browser blocks it, "Please fill out this field."|
|Can't submit with 0 or negative guests|Passed|Browser blocks it, has to be 1 or more|
|Can't submit with the guests field empty|Failed|Saves with nothing after "Guests:"|
|Can't book a date in the past|Failed|01/01/2020 went through|
|The rental shown in the dropdown is the one that gets saved|Failed|Showed Cozy Cabin, saved blank|
|Clicking Confirm Booking twice only makes one booking|Failed|Made two Luxury Villa bookings|
|User gets a message or is taken to Bookings after confirming|Failed|Nothing happens, form just sits there|
|Bookings are still there after refreshing|Failed|All gone after a refresh|
|Bookings page says something when there are no bookings|Failed|Totally blank page|

2 out of 9 passed, and both of the passing ones are only because the browser handles them (the `required` and `min="1"` on the inputs), not the app itself.

## Step 4: Acceptance Testing

This one is from the user's side. Not "does this one field work" but "can I actually book my stay and see it". Uses Given, When, Then:

- Given = where I'm starting
- When = what I do
- Then = what should happen (specific enough to say pass or fail)

|Given, When, Then|Result|Notes|
|---|---|---|
|Given I am on the Add Booking page, when I choose Beachfront Condo, a date, and 2 guests and click Confirm Booking, then the Bookings page should show Beachfront Condo with that date and 2 guests|Passed|Shows up correctly when I change the dropdown myself|
|Given I am on the Add Booking page and the dropdown shows Cozy Cabin, when I pick a date and click Confirm Booking without changing the dropdown, then the Bookings page should show Cozy Cabin|Failed|Rental is blank. The user would think they booked Cozy Cabin|
|Given I just filled out the form, when I click Confirm Booking, then I should see a confirmation or be taken to my bookings|Failed|Nothing happens on screen. Clicking again made a duplicate booking|
|Given I made a booking, when I refresh the page or come back later, then my booking should still be on the Bookings page|Failed|Everything is gone after a refresh|
|Given I open the Add Booking page from a bookmark or the URL bar, when the page loads, then the Rental dropdown should list the rentals|Failed|Dropdown is empty unless I visit Home first|

The checklist says the guests field CAN be left empty. The acceptance tests say that even when everything is filled in right, the user can't count on their booking being there later. So the happy path works one time, but only if you do it exactly right and never refresh. 


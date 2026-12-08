# Enhancing Testing with Large Language Models

The point of this one is that an LLM can speed up test design, but it doesn't know the requirements unless you give them to it, and it will fill the gaps with stuff that sounds right. Whatever it gives back, I'm still the one responsible for checking it.

LLM used: Gemma 4 E4B (Q4_K_M), running locally in LM Studio. Both full responses are saved in the llm-responses folder:

- [General prompt and response](llm-responses/01-general-prompt.md)
- [Contextual prompt and response](llm-responses/02-contextual-prompt.md)

## Why I used a local LLM (Gemma 4 E4B)

I already have LM Studio set up on my PC with a few models, so I wanted to see how one I can run myself holds up instead of using a big cloud model.

Why Gemma 4 E4B specifically:

- It's small (about 5.9 GB). It was fast too, the general prompt ran at about 115 tokens/sec and started answering in under a tenth of a second
- This assignment is about catching what the LLM gets wrong. A smaller model is more likely to invent stuff and slip on details, so it gives me more to actually evaluate. A really strong model might just hand me clean answers and I'd have less to talk about
- Nothing leaves my computer. For a class assignment it doesn't matter much, but if these were real requirements from a company, not pasting them into someone else's website would matter
- It's free to run as many times as I want

The tradeoff is that small models know less and fill in gaps more confidently, so I knew going in I'd have to check everything. That's kind of the point of the assignment anyway.

I also had Inkling 2 Mini, Qwen3.5 9B, and LFM2.5 1.2B installed. Inkling is a lot stronger but too big for my GPU so it runs slower, and LFM2.5 at 1.2B is probably too small to even follow the format I asked for. Gemma felt like the middle ground.

## Requirements

- R1: A reservation must be between 1 and 31 nights
- R2: A reservation must include between 1 and 12 guests
- R3: The price is $200 per night
- R4: Each valid reservation includes a one-time $50 cleaning fee
- R5: Each guest over five costs an additional $25 per night
- R6: The check-in date must occur before the checkout date
- R7: The checkout date is not counted as a reserved night
- R8: All requested nights must be available
- R9: Invalid booking information produces an error
- R10: Unavailable dates produce an unavailable error

Price formula I used to check everything:

```
total = (nights x 200) + (guests over 5 x 25 x nights) + 50
```

## Step 1: My Own Test Ideas

I did these before touching the LLM. Most of them come from the partitions and boundaries I already worked out in LP03.

| Requirement | Input or Action | Expected Result |
| ----------- | --------------- | --------------- |
| R1, R3, R4, R7 | Check-in 12/20/2027, checkout 12/23/2027, 2 guests | Valid. 3 nights (12/23 isn't counted). 3 x $200 + $50 = $650 |
| R1, R9 | Check-in 01/01/2027, checkout 02/02/2027 (32 nights), 2 guests | Error, no booking created |
| R2, R9 | 2 nights, 13 guests | Error, no booking created |
| R5 | Check-in 12/20/2027, checkout 12/23/2027, 6 guests | Valid. $600 + (1 x $25 x 3) + $50 = $725. If it shows $650 the extra guest fee is missing, if it shows $675 it's only being charged once instead of per night |
| R6, R9 | Check-in and checkout both 12/20/2027 | Error, no booking created |
| R8, R10 | The night of 12/21/2027 is already booked. Request 12/20 to 12/23, 2 guests | Unavailable error, no booking created |
| R7, R8 | Only the night of 12/23/2027 is booked by someone else. Request 12/20 to 12/23, 2 guests | Valid, $650. 12/23 is my checkout day so I'm not actually staying that night |

The last one is the one I was most curious about. R7 and R8 together mean a booking that ends on someone else's check-in day should go through, and that's an easy one for an app (or an LLM) to get wrong.

## Step 2: General Prompt

Prompt: "Create tests for a vacation booking application."

Gemma gave back around 43 tests in 5 sections plus a small summary table. The interesting part is that it decided "vacation booking" meant a travel package site, with flights, airport transfers, resort fees, and room types. Our app is more like an Airbnb style rental where you book nights at a place. With no context it just picked whatever kind of vacation booking it thought was most likely and ran with it.

It also formatted everything with emoji headings and bold text, which looks organized, but most of the tests don't have an expected result at all. Only about 8 of them say what should happen.

| AI-Generated Idea | Useful, Vague, Unsupported, or Incorrect | Explanation |
| ----------------- | ---------------------------------------- | ----------- |
| I.A Happy path (search, select 3 nights double occupancy, enter details, promo code, pay by card, get confirmation) | Vague | 3 nights is a real input, but there's no guest count, no dates, and no price. Promo codes, payment, and the confirmation email aren't in our requirements. "Double occupancy room" doesn't exist in our app |
| I.B.1 Search dates where nothing is available | Vague | Sort of hits R8 and R10, but it's a search, not a booking, and there's no expected result. R10 says we should get an unavailable error |
| I.B.2 Book a date range at the maximum allowed duration (e.g. 365 days) | Incorrect | Our max is 31 nights, not 365. Also it's testing right at the max without saying if that should pass or fail. It needs 31 (valid) and 32 (error) |
| I.B.3 Invalid number of guests (negative, or more than room max) | Vague | Right idea for R2 but no real numbers. Should be 0 and 13, with an expected error |
| I.B.4 Select dates in the past | Unsupported | Not in the requirements. Makes sense in real life, but I can't say it should fail based on what we were given |
| I.B.5 Package with mandatory components like airport transfer | Unsupported | Nothing about packages or add-ons in our app |
| II.A.4 Verify taxes, resort fees, and service charges are added | Incorrect | None of those exist here. And it completely misses the two fees we do have: the $50 cleaning fee and the $25 per night extra guest fee |
| II.A and II.B Credit cards, PayPal, expired card, insufficient funds, CVV | Unsupported | No payment requirements at all |
| II.B.4 Network timeout during payment, retry without double booking | Unsupported | The double booking part is a good instinct, but it's tied to payment, which we don't have |
| III.A Registration, login, password reset, social login | Unsupported | No accounts in the requirements |
| III.B.2 Cancellation refunds based on policy | Unsupported | No cancellation policy |
| III.B.3 Change a flight from economy to business class | Unsupported | This one made it really obvious it was guessing. There are no flights in our app |
| IV.A.3 Search with filters like "$2000 max, December 2024" | Unsupported | No search filters in the requirements, and December 2024 is already in the past |
| V.A.2 Multiple users try to book the last room at the same time, no overbooking | Useful | This one actually fits R8 and R10, and it's basically the double booking defect from LP08. Hard to run by hand, but it's a real risk |
| Summary table: insufficient funds with "Card declined code 51" | Unsupported | Very specific detail that sounds real but has nothing to do with our requirements |

Requirements it didn't test at all:

- R1 nights range (1 to 31). The only duration test used 365
- R2 guest range (1 to 12). No numbers given
- R3 $200 per night. No test has a real price
- R4 $50 cleaning fee. Never mentioned
- R5 $25 extra guest fee. Never mentioned
- R6 check-in before checkout. Not one test checks the date order
- R7 checkout night not counted. Nothing about how nights are counted
- R10 unavailable error. It mentions sold out dates but never says the expected result is an unavailable error

So out of 43ish tests, I'd only call 1 useful as is (V.A.2) and maybe 3 more useful once I add real numbers. The other problem is how confident it sounds. "Card declined code 51" and "365 days" read like real specs, and if I didn't have the requirements in front of me I might have believed them.

## Step 3: Contextual Prompt

The full prompt is in [02-contextual-prompt.md](llm-responses/02-contextual-prompt.md). How it covers what the instructions asked for:

- Role: "You are a software tester helping me design black-box test ideas"
- Mindset: "I am the tester responsible for the final test cases, so I will review and correct everything you give me"
- Task: create test ideas using only the listed requirements
- Context: all 10 requirements pasted in and numbered so it can reference them
- Techniques and risks: equivalence partitioning, boundary values, pricing, night counting, availability
- Number: exactly 12
- What each idea contains: ID, requirement numbers, input, expected result with exact price or which error
- Don't invent: told it no taxes, fees, discounts, cancellations, login, or minimum stay, and no made-up error messages. Also told it to list questions instead of guessing

I called out the specific things it invented in the general response, since I already knew that's where it would wander off.

## Step 4: Evaluating the Contextual Response

Same model (Gemma 4 E4B), new chat. 114.54 tokens/sec, 2587 tokens.

First thing I noticed is that the rules in my prompt actually worked. No taxes, no payments, no flights, and it said "error" and "unavailable error" like I asked instead of making up messages. Everything it tested is at least about one of our requirements.

The math is a different story. I checked every price with the formula and 3 out of the 7 valid bookings have the wrong total. The weird part is that in T07 and T08 the steps are right, it just doesn't add its own numbers correctly at the end. If you only skim the "Math:" line it looks like it showed its work, so you'd assume it's right.

All of its dates are also in 2024 and 2025, which are in the past now. Past dates aren't against any of our requirements, but a real app might reject them for a different reason and that would make a test fail for the wrong reason. I moved everything to 2027 in my final test cases.

| AI-Generated Idea | Accept, Revise, or Reject | Reason | Required Correction |
| ----------------- | ------------------------- | ------ | ------------------- |
| T01: 10/01 to 10/02, 1 guest, $250 | Accept | Lowest valid boundary for nights and guests. Math is right | Move to a future date |
| T02: 10/10 to 10/13, Oct 11 blocked, unavailable error | Revise | Right idea and right error, but "dates are blocked" doesn't say how to set that up or for which rental | Precondition: create an existing booking for the same rental covering the night of the 11th first |
| T03: Check-in and checkout same day, error | Accept | 0 nights, tests R6 | Future date |
| T04: 01/01 to 01/32, error | Revise | January 32nd doesn't exist. If this errors it's because the date is invalid, not because it's over 31 nights. Also 01/01 to "01/32" would only be 31 nights anyway, which is the max valid stay. So it's not testing what it says | Use 01/01/2027 to 02/02/2027 (32 real nights) |
| T05: 10 nights, 1 guest, $2,050 | Accept | Middle of the valid nights partition. Math is right. It's listed as testing R2 but 1 guest isn't really testing the guest rule | Fix the requirement label to R1, R3, R4 |
| T06: 08/01 to 08/02, 1 guest, $250 | Reject | Exact same test as T01 with different dates | None, it's a duplicate |
| T07: 10 nights, 6 guests, $2,175 | Revise | Wrong total. Its own steps say $2,250 + $50, which is $2,300, but it wrote $2,175. Also has a typo "$6 - 5" | Expected total is $2,300 (2000 + 1 x 25 x 10 + 50) |
| T08: 4 nights, 12 guests, $1,875 | Revise | Wrong total. It got the $375 nightly rate right and 4 x 375 = $1,500, but then added $375 instead of the $50 cleaning fee | Expected total is $1,550 (800 + 7 x 25 x 4 + 50) |
| T09: 03/01 to 03/32, 5 guests, 31 nights, $6,250 | Revise | The price is right for 31 nights, but March 32nd doesn't exist either. And this is the same date range as T04 (1st to the "32nd") except T04 expects an error and T09 expects a valid booking. It contradicts itself | Use 03/01/2027 to 04/01/2027 (31 real nights) |
| T10: 0 guests, error | Accept | Just below the guest minimum | Future date |
| T11: Same day check-in and checkout, error | Reject | Same test as T03, just 3 guests instead of 2 | None, it's a duplicate |
| T12: 3 nights, 5 guests, $2,050 | Revise | Wrong total, $600 + $50 is $650. Its math line says "$600 + $1,450" which doesn't come from anything | Expected total is $650 |

The questions at the end:

- Q1 asks if Monday to Tuesday is 1 night. That's literally what R7 already says, so it's not really unclear. It just didn't trust the requirement
- Q2 asks if the app checks real calendar dates. It only asked because it made up January 32nd itself. But it actually turned into a good test idea (see Step 5)

Still missing from the response:

- 13 guests (just over the max). It tested 0 but never the top of the guest range
- A real 32 night test (T04 doesn't work)
- Checkout before check-in. It only tested same day, never checkout earlier than check-in
- The 5 to 6 guest boundary side by side. T12 has 5 guests and T07 has 6, but with different night counts, so you can't compare them
- My checkout night availability case (R7 + R8)

So the final count: 4 accepted, 6 revised, 2 rejected.

Can these actually be performed? Not against our starter app right now. The Add Booking form only has one Date field, no checkout date, and doesn't show a price (defect 2 and finding 5 in LP08). The rentals in db.json are also $120 to $450 a night instead of $200. So these are written against the requirements, and most of them would be blocked on the current build. The LLM had no way to know that since I only gave it the requirements.

## Step 5: Comparing the Prompts

The contextual prompt was way more useful. From the general prompt I'd keep 1 test as is out of about 43. From the contextual one I accepted 4 and could fix 6 more, and every single one was about our actual requirements.

Adding the requirements changed what it thought the app even was. Without them Gemma guessed it was a travel package site with flights and resort fees. With them it stayed on nights, guests, and price, and it used our real numbers (31 nights, 12 guests, $200, $50, $25). The rules about not inventing things also worked, which surprised me a little for a small model.

One weakness in the general response: it guessed the wrong kind of app, so most of the tests were for features that don't exist, and almost none had an expected result you could pass or fail.

One weakness that stayed in the contextual response: the math. Having the formula didn't stop it from getting 3 of 7 totals wrong, and it made up dates like January 32nd. It looked confident the whole time.

An LLM idea I hadn't considered: entering a date that doesn't exist, like February 31st. Gemma did it by accident and then asked about it in Q2, but it's a real test for R9 (invalid booking information should give an error). I wouldn't have thought to try it.

An idea I made that the LLM missed: only the checkout night is booked by someone else, and the booking should still go through. It needs R7 and R8 together. Gemma also missed 13 guests and checkout before check-in, which I had in Step 1.

Thinking about why I picked a small local model, I think it was the right call for this assignment. A stronger model probably wouldn't have gotten the math wrong, and then I wouldn't have learned that "showing the math" isn't the same as the math being right.

## Step 6: Final Test Cases

Preconditions for all of these unless it says otherwise: the booking form has a check-in date, a checkout date, and a guest count, it shows the total price, the rental is $200 a night, and every date is available.

| Test Case ID | Requirement | Preconditions | Inputs or Actions | Expected Result | Source |
| ------------ | ----------- | ------------- | ----------------- | --------------- | ------ |
| TC-01 | R1, R3, R4, R7 | Default | Check-in 12/20/2027, checkout 12/23/2027, 2 guests, submit | Booking created. 3 nights, total $650 | Human-generated |
| TC-02 | R1, R3, R4, R7 | Default | Check-in 03/01/2027, checkout 04/01/2027, 5 guests, submit | Booking created. 31 nights, total $6,250 | AI-generated and revised |
| TC-03 | R1, R9 | Default | Check-in 01/01/2027, checkout 02/02/2027, 2 guests, submit | Error. No booking created | AI-generated and revised |
| TC-04 | R2, R9 | Default | Check-in 03/10/2027, checkout 03/12/2027, 13 guests, submit | Error. No booking created | Human-generated |
| TC-05 | R2, R9 | Default | Check-in 12/01/2027, checkout 12/03/2027, 0 guests, submit | Error. No booking created | AI-generated and verified |
| TC-06 | R3, R4, R5 | Default | Check-in 09/01/2027, checkout 09/04/2027, 5 guests, submit | Booking created. 3 nights, total $650, no extra guest fee | AI-generated and revised |
| TC-07 | R3, R4, R5 | Default | Check-in 09/01/2027, checkout 09/04/2027, 6 guests, submit | Booking created. 3 nights, total $725 ($600 + $75 + $50) | Human-generated |
| TC-08 | R2, R3, R4, R5 | Default | Check-in 07/01/2027, checkout 07/05/2027, 12 guests, submit | Booking created. 4 nights, total $1,550 ($800 + $700 + $50) | AI-generated and revised |
| TC-09 | R6, R9 | Default | Check-in 11/15/2027, checkout 11/15/2027, 2 guests, submit | Error. No booking created | AI-generated and verified |
| TC-10 | R8, R10 | A booking already exists for the same rental from 10/11/2027 to 10/12/2027 | Check-in 10/10/2027, checkout 10/13/2027, 2 guests, submit | Unavailable error. No booking created | AI-generated and revised |
| TC-11 | R7, R8 | A booking already exists for the same rental from 12/23/2027 to 12/25/2027 | Check-in 12/20/2027, checkout 12/23/2027, 2 guests, submit | Booking created. 3 nights, total $650. No unavailable error | Human-generated |
| TC-12 | R9 | Default | Type check-in 02/27/2027 and checkout 02/31/2027 (not a real date), 2 guests, submit | Error. No booking created | AI-generated and revised |

TC-06 and TC-07 use the same dates on purpose so the only difference is the 6th guest. TC-10 and TC-11 are a pair too. Same kind of setup, but one overlaps a real night and one only touches the checkout day, so if the app gets the overlap check wrong, one of them should catch it.

TC-12 depends on the form letting you type a date. A date picker might not even let you pick February 31st, which would also be fine since it still can't be booked.

## Step 7: Reflection

1. What did the LLM help you complete more quickly?

Getting a first list down. Gemma gave me 12 test ideas in a few seconds with inputs already filled in, and running it locally meant I could rerun it as much as I wanted. It also gave me the fake date idea (February 31st), which I hadn't thought of.

2. What did it misunderstand, overlook, or invent?

Without the requirements it invented a whole different app: flights, packages, airport transfers, resort fees, taxes, and a 365 day max stay. With the requirements it stopped inventing features, but it got 3 of 7 prices wrong, used dates that don't exist (January 32nd and March 32nd), repeated two tests, and gave two tests with the same date range opposite expected results. It missed 13 guests, checkout before check-in, and the checkout night case.

3. What knowledge did you need to evaluate its response?

The requirements, the price formula, how to count nights when checkout isn't counted, and equivalence partitioning and boundary values from LP03 so I could tell which edges it missed. I also needed to know the actual app from LP06 and LP08 to realize most of these can't run on the current build yet. And honestly just basic math, since I had to redo every total.

4. What could happen if a tester used the response without reviewing it?

Three tests would have the wrong expected price, so they'd fail against an app that's actually correct, and a developer would waste time "fixing" pricing that isn't broken. Or worse, if the app had the same mistake, the test would pass. T04 would "pass" because January 32nd isn't a real date, so you'd think the 31 night limit was working when you never actually tested it. And with no 13 guest test, the guest limit bug from LP08 would get through.

5. Which testing decisions should remain the responsibility of the tester?

Deciding what's actually a requirement, checking every expected result and calculation, picking the boundaries, making sure the inputs are even real and possible, deciding if a test can run on the actual app, and deciding pass or fail. The LLM is good for a first draft, especially a free local one, but it doesn't know the product and it sounds just as confident when it's wrong.

## AI Disclosure

The LLM parts of this assignment (Steps 2 to 4) were done with Gemma 4 E4B running locally in LM Studio. Claude was used to clean up this write-up.

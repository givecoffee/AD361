# Lab 04: Test Planning and Defect Management

This is the same Counter app from Lab03, so I already know what it's supposed to do: Increment adds 1, Decrement subtracts 1, and Reset sets the count back to 0. This time the goal is less about exploring and more about doing it the "planned" way. Write the plan first, design the test cases, run them, and if something fails, write it up so someone else could find it too. Included the firefox screenshots as well as Chrome. 

## Starting the app

Same setup as Lab03. In GitBash:

```
cd ~/AD361/Lab04/counter-app
npm install
npm run dev
```

Then open http://127.0.0.1:5173 (Firefox wouldn't connect to localhost last time so I just use 127.0.0.1).

Note: the starter package.json had @rolldown/binding-linux-x64-gnu in it again. That's a Linux-only package and it breaks npm install on Windows, so I removed it like I did in Lab03. Vite still pulls in the right one for whatever computer you're on.

## Step 1: Test Plan

|Section|Description|
|---|---|
|Test objective 1|Confirm the count starts at 0 and each button changes it the right way (Increment +1, Decrement -1, Reset to 0)|
|Test objective 2|Confirm the count stays correct when the buttons are used in a mix, one after the other|
|In scope|The count display, the Increment, Decrement, and Reset buttons, using them alone and in sequence|
|Out of scope|Saving the count after a refresh, styling and layout, performance, other browsers besides Firefox|
|Test approach|Manual testing in the browser for each test case, plus the same test cases written as Jest + React Testing Library tests so they can be rerun after a fix|
|Test environment|Windows, GitBash, Node + npm, Vite dev server at 127.0.0.1:5173, Firefox|
|Tools|The Counter app, Jest, React Testing Library, VS Code, Git, GitHub|
|Product risk|A button does the wrong math and the user ends up with a count that doesn't match what they clicked. Since the whole app is just counting, a wrong count makes the app pointless.|
|Entry criteria|npm install finishes with no errors, the app loads at 127.0.0.1:5173, and npm test runs|
|Exit criteria|All test cases have been run, every failure has been run a second time to confirm it, and any defects found are reported|

Assumption: negative numbers are allowed. Nothing says the count has to stop at 0, and Lab03 let it go negative, so Decrement from 0 should show -1.

Out of scope doesn't mean those things don't matter. The refresh one came up in Lab03, but there's no requirement that says the count should be saved, so I'm not counting it against the app here.

## Step 2: Test Cases

|Test Case ID|Starting State|Actions|Expected Result|
|---|---|---|---|
|TC01|Page just loaded|Don't click anything|Count: 0, with Increment, Decrement, and Reset buttons showing|
|TC02|Count: 0|Click Increment once|Count: 1|
|TC03|Count: 0|Click Decrement once|Count: -1|
|TC04|Count: 0|Click Increment twice, then Reset|Count goes to 2, then back to 0|
|TC05|Count: 0|Click Increment 3 times, Decrement once, then Reset|Count goes 1, 2, 3, then 2, then 0|

TC04 and TC05 are the ones with multiple actions in a row. TC04 has to move the count off of 0 before clicking Reset, otherwise Reset would "pass" even if it didn't do anything (same thing I figured out in Lab03).

These are also in counter-app/src/App.test.tsx with the same IDs in the test names, so I can match a failed Jest test back to the table.

## Step 3: Executing the Tests

I ran each test case by hand in Firefox first, then ran npm test.

|Test Case ID|Actual Result|Pass or Fail|
|---|---|---|
|TC01|Count: 0, all three buttons show|Pass|
|TC02|Count: 1|Pass|
|TC03|Count: 1|Fail|
|TC04|Count went to 2, then 0|Pass|
|TC05|Count went 1, 2, 3, then 4 (not 2), then Reset brought it to 0|Fail|

Rerunning the failed tests:

- TC03: refreshed the page and clicked Decrement again. Still went to 1. Tried it a third time, clicked Decrement 3 times from 0 and got 3 instead of -3. Reproducible every time.
- TC05: refreshed and did it again, still landed on 4. Reproducible.

Both failures are the same problem. Decrement is adding instead of subtracting. TC05 only failed because it uses Decrement, the Increment and Reset parts of it worked.

Decrement from 0:

![Decrement from zero](screenshots/DecrementFromZero.png)

Increment 3 times then Decrement once:

![Mixed sequence](screenshots/MixedSequence.png)

Jest results from npm test, 3 passed and 2 failed (TC03 and TC05):

![Test results](screenshots/TestResults.png)

The weird thing is that coverage is still 100% across the board.

Tests Ran:

![tests ran #1](screenshots/TestsRan1.png)

![tests ran #2](screenshots/TestsRan2.png)

```
npm test -- --coverage
```

|Coverage Type|Percentage|
|---|---|
|Statements|100%|
|Branches|100%|
|Functions|100%|
|Lines|100%|

In Lab03 I wrote that if Increment was written as count + 2 it would still be 100% covered and only the expect lines would catch it. That's basically what happened here, just with Decrement. Every line ran, the line just does the wrong thing. Coverage tells you what ran, not if it was right.

These are also the same tests that passed in Lab03. So if this was a real project, rerunning old tests after a code change is exactly how this would get caught (regression testing).

## Step 4: Defect Report

|Field|Information|
|---|---|
|Defect ID|CTR-001|
|Title|Decrement button increases the count instead of decreasing it|
|Related Test Case|TC03 (also causes TC05 to fail)|
|Date Reported|12/06/2026|
|Reporter|Rae|
|Test Environment|Windows, GitBash, Vite dev server at http://127.0.0.1:5173, Firefox|
|Preconditions|npm install done, app running with npm run dev, page freshly loaded showing Count: 0|
|Steps to Reproduce|1. Open http://127.0.0.1:5173. 2. Check the heading says Count: 0. 3. Click Decrement once. 4. Look at the count.|
|Expected Result|Count: -1|
|Actual Result|Count: 1. Clicking Decrement 3 times from 0 shows Count: 3. Happens every time.|
|Severity|High|
|Priority|High|
|Status|New|
|Supporting Evidence|Screenshot of Count: 1 after one Decrement, screenshot of the TC05 sequence landing on 4, Jest output showing TC03 and TC05 failing|

Severity is High because Decrement is one of only three features in the whole app and it completely doesn't do its job. It's not Critical since the app still loads and the other two buttons work. Priority is High because it should be fixed before any release, and it's a one line fix so there's no reason to wait.

Possible cause: in App.tsx the Decrement button has the same onClick as Increment.

```
<button onClick={() => setCount(count + 1)}>Increment</button>
<button onClick={() => setCount(count + 1)}>Decrement</button>
```

It looks like a copy and paste from the Increment line where the + never got changed to a -. It should be setCount(count - 1).

Confirmation testing once it's fixed: rerun TC03 and TC05 by hand and with npm test. If both pass, also rerun TC01, TC02, and TC04 to make sure the fix didn't break anything else, then move the status to Closed. If either one still fails, it goes back to Reopened.

## Reflection

Planning first made this go a lot faster than Lab03. Since I already wrote down what each button should do and what "done" looked like, I knew right away the Decrement result was a failure and not something I had to stop and think about. Having the test cases also written as Jest tests means confirmation testing is just running npm test again instead of clicking everything by hand.

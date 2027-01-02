# Exp Track versions

How the numbers go: 1.0, 1.0.1, 1.0.2 ... 1.0.9, then 1.1, 1.1.1 ... Every update raises `VER` in `index.html` and adds its own section on top of this list. Older sections are not changed. Each version is also a commit, so its code can be opened again.

## 1.1.1 (2 January 2027)

- Savings on the home page, under Bills, Installments, Goals and Owed to me, in the size of Balance. It is the balance (card and cash) less unpaid bills and installments, the daily limit of the days that are left, and the fuel budget that is left (and the usual car wash, once there is a usual one). Tapping it shows the sum line by line.
- What is not spent of a day's limit joins Savings when the day is over, what is left of the fuel budget when the month is over, a cancelled bill at once. Goals are inside Savings.
- The salary starts a month: only when it is in, the month's money is held back, once. Before that Savings stays as it was. From the 25th on a salary belongs to the next month. January 2027 counts as started.
- Salary into the bank and salary in cash are one account. Words that count: Salary, Cash salary, wages, payroll, and the same in Urdu and Hindi. Money in To sort has a Salary button too.

## 1.1 (2 January 2027)

Code of this version: commit 4570d7c

- New built-in category: Customer car parking, for customers' cars paid with his own card. Cut from the balance and My money, part of the month's total, but not of the daily limit, the daily average or the bonus. Month, tap "Spent so far": "Customer car parking this month" under Car wash, with the amount and how many times.
- His own monthly parking: a bank email from TAMM, Mawaqif, Q Mobility or DARB between 391 and 409 AED marks the bill "Mawaqif parking" as paid. The bill now waits for that email and is no longer marked by its date. Names and amounts are in `PARK` in the code.
- Every other email from these names goes to To sort, with Transport and Customer car parking first. No "Always" box there, because own and customers' parking come from the same company.
- Tolls, DARB and Salik: To sort too, and here the "Always" box is shown.

## 1.0.9 (2 January 2027)

Code of this version: commit 919a2e1

- Car wash is a built-in category. It is taken from the balance and My money like everything else, but not counted in the daily limit, the daily average or the bonus.
- It has no fixed budget (the first code of 1.0.9 had 90 AED): what was spent is what counts. Month, tap "Spent so far": a line "Car wash this month" with the amount and how many times. After a whole month it also says what is usual, the average of up to three months, and the estimate of the month uses that.
- Car washes recorded earlier under Transport or Other move there once; balances do not change.
- Analytics, Daily average: a small line says what is left out, "Excluding bills & ins, fuel, car wash".

## 1.0.8 (2 January 2027)

Code of this version: commit b0437a3

- The coloured box round "Google Sheet" when Settings opens is gone, and so is the same ring on any other button. It now shows only for someone moving with a keyboard.

## 1.0.7 (2 January 2027)

Code of this version: commit cb26548

- To sort: a small tick box "Always put (shop) here" above the categories. Ticked, every later bank email of that shop goes to that category by itself, and its other payments still waiting go there too. Not ticked, only this one payment is placed.
- Not shown for transfers to people, for Tabby and Tamara, and when the email has no shop name. Undo in History takes the tick back too.

## 1.0.6 (2 January 2027)

Code of this version: commit 56986b4

- History is no longer a list. Settings, History puts a blue strip on top with Undo, Redo, Cancel and Done. Each tap goes one step back or forward and shows it on the real pages, so every page can be opened and looked at. Deleted things come back too: Owed to me, bills, installments, goals, categories and entries.
- Nothing is real until Done and "Are you sure?". Cancel leaves everything as it was. While the strip is on nothing can be added, and bank emails wait.
- Redo also works later, after Done; entries added in between stay. It keeps the last 20 steps. What came from bank emails stays.
- Test mode: the words now say what it does. Everything moves like real and goes back when it is turned off.

## 1.0.5 (2 January 2027)

Code of this version: commit 5a2d058

- Lend money: two boxes, Cash and Card, under Back by. Then "Is everything correct?". Returned and Part work the same way.
- To sort, "Paid back": always asks which person it was, then "Are you sure?".
- Owed to me: hold a box for 2 seconds to delete the entry. What was not given back returns to where it came from, unless the balance was corrected after the lending.
- "Are you sure?" before everything done by hand that moves money or deletes something. Not for entries told to the Finance Assistant.
- Record only is gone. Its switch in Settings is now Test mode: try anything, it all goes away when it is turned off.
- Settings, History: the last 20 steps. Tapping one shows the money at that time, what would be taken back and what stays. "Go back to here" takes his own steps back; bank emails stay. Going back is a step too, so it can be undone.
- Finance Assistant: an arrow beside every answer that changed something takes back just that one; saying "undo" does the same. The answer also names the category.
- The talk is kept for good, in its own Google Sheet "Exp Track Chat" (needs the new Google code; until then it waits on the phone). The same talk shows in both places.
- A transfer that comes in two emails, from Mashreq Digital at once and Mashreq Alert hours later, is counted once. They are paired one to one; one without a partner waits in To sort.
- After a card email the bank's Available limit is compared with Card. If they differ, To sort asks where the money went. Card is never changed without a yes.

## 1.0.4 (2 January 2027)

Code of this version: commit 4a5b9ab

- The app can be open in two places (Safari and the home screen) without taking a payment twice. One bank email is one payment, and a bill or installment is paid once for its date, whichever place read it.
- A corrected balance stays corrected: what the other place still had from before the correction is not taken again. Card and Cash each remember their own time of correction.
- Deleting or changing an entry from before the last correction no longer moves the balance.
- A payment that is already in the list twice is removed once at opening, with a note on the home page.

## 1.0.3 (1 January 2027)

Code of this version: commit 0e183a8

- A bank email that names Tabby or Tamara, with exactly the amount of an installment, marks that installment paid. Its name in the app does not matter, and paying early counts. If it was already marked by its date or by hand, the money is not taken twice.
- When two different installments have that same amount, it asks in To sort which one was paid.
- A different amount never marks an installment; the payment goes to To sort.
- An installment is never marked paid by its date any more, only by the email or by hand. When its date comes it stays in the list in red, with a red sign on the home page too. The Auto paid button for installments is gone. Monthly bills work as before.
- Installment payments are shown as Installments and no longer as Bills: in the Card and Cash lists, the entries, Categories and the export. Old entries too; amounts did not change.

## 1.0.2 (1 January 2027)

Code of this version: commit 84f4a0c

- Edit mode is now called "Record only" and is a switch in Settings. It does the same as before: bills and installments change, My money does not. The pencil button on the home page is gone; while it is on, the strip with "Turn off" still shows.
- No pencil beside the fuel budget and the daily limit. A tap still shows "Hold to change" and holding still opens them.

## 1.0.1 (1 January 2027)

Code of this version: commit 9077a16

- Categories: the "Rename or remove category" box is gone. Holding a category made by the user for 3 seconds opens Rename and Remove. The app's own categories stay fixed.
- The fuel budget and the daily limit open for changing only when held for 1 second. A small pencil marks these two (not the categories), a tap shows "Hold to change", and the box fills while it is held.
- While the mic listens, "Listening..." stands above with a light moving through the letters. "Thinking..." replaces "Converting voice..." and stays until the answer.
- Swiping the Finance Assistant page down no longer turns the mic on. It stays on only if it was already on.

## 1.0 (1 January 2027)

Code of this version: commit f1e3649

The first numbered version. Everything the app can do at this point:

**Home**
- My money, with unpaid bills, this month's installments and goal money already taken off.
- Spent today with a bar; the bar follows the daily limit. Pull the words sideways for another day, tap for the calendar.
- Day line from 12 to 12: theme colour, yellow from 74% of the limit, turning red from 90%.
- Swipe up for the day's entries.
- Boxes for Balance, Bills, Installments, Goals and Owed to me. Any month by pulling the month's name.

**Balance, Card and Cash**
- Wallets for Card and Cash that open, turn from one side to the other, and close by swiping down.
- A month of a wallet step by step with what was left after each step; money that came in stands out; corrections are written down.

**Bills, installments, lending**
- Bills and installments paid by themselves on their date or by the matching bank email; paid, unpaid and edit by hand; red dot when due.
- Money lent, with dates, a sign when it is due, and history.

**Other pages**
- Month: spent against the estimate, fuel on its own, Spending graph with its own month, Day by day.
- Categories: To sort with numbers for unclear payments; transfers and money in wait there for a decision. Remittance, Tools, Fuel and Food shops categories.
- Analytics: savings, daily average without bills, installments and fuel.
- Goals with progress.
- Suggestions for new categories, made only after a yes.

**Finance Assistant**
- Spoken or typed, understands Urdu, Hindi and English, writes in Urdu script, answers aloud in Hindi, asks when a word sounds wrong.
- Keeps listening in the sphere while other pages are open.
- Test mode and Edit mode.

**Bank emails and backup**
- Card payments and salary come in from bank emails, checked on opening and every 30 seconds.
- Google Sheet sync: every place the app is connected keeps the same data, on opening, every 30 seconds while it is in front, and right away when the page is left.
- Google script of 1 January 2027: looks back two days for missed emails, leaves out code emails and emails without an amount.

**Look**
- Zen design, six colours that follow the time of day, swipe back and swipe down to close, soft tick while pulling.
- Version number in Settings.
- Settings shows for the Google Sheet, the Claude key and the voice key whether each is connected, and why not. Each is tried for real on opening Settings or with Check now.
- Home screen icon: the green circle with a small rising line inside, on black.

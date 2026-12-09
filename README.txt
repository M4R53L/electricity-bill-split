Electricity Bill Split

The app splits an electricity bill between Home 1 and Home 2.
Open the app: https://m4r53l.github.io/electricity-bill-split/

Where the data is
Warning: the app keeps saved bills in this browser on this device only.
- If you clear the browser data, the browser deletes the saved bills.
- Another device does not show the saved bills.
- To send a result to another device, click "Copy the result".

Split one bill
1. Enter the current reading of each home in step 1.
2. Check the previous reading of each home.
3. Enter the bill total, the fixed payment and the KVA payment in step 2.
4. Choose how to split the fixed charges: "50/50" or "By kWh".
5. Enter the bill end date.
6. Read the amount each home pays in step 3.
7. Click "Save this bill".
The app fills in the previous readings from the last saved bill.

Split more than one bill
Use this if you have no readings between the bills.
Warning: all bills must have the same VAT %. If the VAT % is different, split each bill alone.
Warning: the app uses 1 average kWh price for all the bills.
1. Enter the readings from the start date of the first bill as previous readings.
2. Enter the readings from the end date of the last bill as current readings.
3. Enter the amounts of the first bill under "Bill 1".
4. Click "Add another bill" for each other bill.
5. Enter the amounts of each other bill.
6. Enter the end date of the last bill.
7. Click "Save this bill".
To remove a bill from the sum, click "Remove" on that bill.

View or change a saved bill
1. Click "Saved bills".
2. Click "View" next to the bill.
3. Change the fields.
4. Click "Update this bill".
To leave the saved bill without a change, click "Start a new bill".

Delete a saved bill
Warning: you cannot undo a delete.
1. Click "Saved bills".
2. Click "Delete" next to the bill.
3. Click "Confirm delete" within 4 seconds.

The split
- Usage of a home = current reading - previous reading.
- Fixed charges = (fixed payment + KVA payment) x (1 + VAT %).
- Usage charges = bill total - fixed charges.
- Each home pays its kWh share of the usage charges.
- With "50/50", each home pays half of the fixed charges.
- With "By kWh", each home pays its kWh share of the fixed charges.

Starting readings (1 December 2026)
- Home 1: 18462.3 kWh
- Home 2: 25384.1 kWh

Change the names
Type over "Home 1" and "Home 2" in step 1.

Change the starting readings
1. Open index.html.
2. Find the line that starts with: var DEF=
3. Change startA, startB and startDate.
4. Commit and push the change.
5. Wait 2 minutes.
6. Reload the app.

The font
The app loads its font from Google Fonts.
If the font does not load, the app uses a system font.
The app works the same with both fonts.

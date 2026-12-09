Electricity Bill Split
Splits an electricity bill between 2 homes.
https://m4r53l.github.io/electricity-bill-split/

Warning: saved bills stay in this browser only. Clearing browser data deletes them.

Use
1. Enter the readings and the bill amounts.
2. Choose "50/50" or "By kWh" for the fixed charges.
3. Click "Save this bill".

Several bills: click "Add another bill". Use readings from the first bill start to the last bill end.
Saved bills: click "View" to load, "Update this bill" to save changes.

Starting readings (1 Dec 2026): Home 1 18462.3, Home 2 25384.1.
To change them, edit "var DEF=" in index.html, then commit and push.

Formulas
Usage: current reading - previous reading
kWh share: home usage / usage of both homes
Fixed charges: (fixed payment + KVA payment) x (1 + VAT %)
Usage charges: bill total - fixed charges
Home pays (50/50): usage charges x kWh share + fixed charges / 2
Home pays (By kWh): bill total x kWh share

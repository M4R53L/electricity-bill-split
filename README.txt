Electricity Bill Split

Open the app
1. Unzip the folder.
2. Double-click index.html. It opens in your browser.

Where the data is
- Saved bills stay in the browser on this PC only.
- If you clear the browser data, the saved bills are deleted.
- If you move index.html to another folder, the browser may start a new empty list.
- Another PC or phone does not see the saved bills. Send the result with "Copy result as text".

Starting readings (1 December 2026)
- Home 1: 18462.3 kWh
- Home 2: 25384.1 kWh
To change the names, type over them in step 1.
To change the starting readings, open index.html in a text editor and edit the line that starts with: var DEF=

The split
- Usage of a house = current reading - previous reading.
- Fixed charges = (fixed payment + connection-size payment) x (1 + VAT). Each house pays half.
- Usage charges = bill total - fixed charges. Each house pays its kWh share.

The page loads its font from Google Fonts. Without internet it uses a system font and works the same.

Electricity Bill Split

Open the app
https://m4r53l.github.io/electricity-bill-split/

Where the data is
- Saved bills stay in the browser on this device only.
- If you clear the browser data, the saved bills are deleted.
- Another PC or phone does not see the saved bills. Send the result with "Copy result as text".

Starting readings (1 December 2026)
- Home 1: 18462.3 kWh
- Home 2: 25384.1 kWh
To change the names, type over them in step 1.
To change the starting readings, edit the line in index.html that starts with: var DEF=
Then commit and push. The site updates in about a minute.

The split
- Usage of a house = current reading - previous reading.
- Fixed charges = (fixed payment + connection-size payment) x (1 + VAT). Each house pays half.
- Usage charges = bill total - fixed charges. Each house pays its kWh share.

The page loads its font from Google Fonts. If the font can't load, it uses a system font and works the same.

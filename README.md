# Lantern Road (repo: sakura-chase)

A deliberately small phone web app for Keren and Gabush's April 2027 trip to Vietnam. Three screens:

- **Today**: the day's plan, tonight's hotel (with a big "show to taxi" card and directions), and arrows to look at other days. Before the trip it shows a countdown.
- **Money**: add who paid for what; it keeps a running "who owes whom" in shekels. No accounts.
- **Phrases**: local phrases to read out or show full screen, plus emergency numbers.

All trip content (dates, cities, hotels, days, currencies, phrases) lives in **`trip.json`**. To change destination, edit that one file; the app code doesn't change.

Works offline after the first visit (`sw.js`). Payments sync between the two phones through an encrypted file on the `sync-data` branch; the key exists only inside the personal links.

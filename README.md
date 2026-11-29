# pickled-drip-link

A tiny static site (GitHub Pages) used as the web address behind the device-link QR codes in the Pickled Drip app.

- `/` — a plain landing page.
- `/link/?c=CODE` (or `/link/#CODE`) — shows an 8-character link code and a button that opens the Pickled Drip app (`pickleddrip://link?c=CODE`), with manual-entry instructions as a fallback.
- `/link/?j=CODE` — a TV's "join without typing" request: the same code and an "Approve in Pickled Drip" button that opens `pickleddrip://link?j=CODE`.

No analytics, no cookies, no external scripts, fonts or images. The code is validated in the page and never sent anywhere.

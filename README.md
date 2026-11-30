# pickled-drip-link

A tiny static site (GitHub Pages) used as the web address behind the device-link QR codes in the Pickled Drip app.

- `/` — a plain landing page.
- `/link/?c=CODE` (or `/link/#CODE`) — shows an 8-character link code and a button that opens the Pickled Drip app (`pickleddrip://link?c=CODE`), with manual-entry instructions as a fallback.
- `/link/?j=CODE` — a TV's "join without typing" request: the same code and an "Approve in Pickled Drip" button that opens `pickleddrip://link?j=CODE`.
- `/add/#c=CODE&k=KEY&a=APIKEY` — "Add from your phone": the TV's QR opens it; the viewer types an M3U link or an Xtream login, the page encrypts it in the browser for that TV (ECDH P-256 + HKDF + AES-GCM; the TV's key comes only in the `#fragment`) and hands the sealed box to the Pickled Drip mailbox. The only page here that talks to a server (the Supabase project, pinned in its CSP `connect-src`). Protocol: van-dashboard `docs/PICKLED_DRIP_PLAYLISTS.md` › "From your phone".

The `/add/` page's inline script is allowed by its SHA-256 in the CSP: after editing the script, recompute it (`python3 -c "import re,hashlib,base64;s=open('add/index.html').read();print(base64.b64encode(hashlib.sha256(re.search(r'<script>(.*?)</script>',s,re.S).group(1).encode()).digest()).decode())"`) and replace the `sha256-…` in its CSP.

No analytics, no cookies, no external scripts, fonts or images. The code is validated in the page and never sent anywhere.

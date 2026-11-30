JourKnows PH Workshop Certification Portal
==========================================
index.html   Self-contained page (all images embedded). Host it anywhere, or serve it
             locally (python -m http.server) and open http://localhost:8000.
assets/      The images used, for future edits (logo, mascots, emblem, signature).
samples/     Example certificates (PNG + PDF) for both workshops.

Before going live (inside index.html):
1. Paste your Google Apps Script web app URL into CFG.API.
2. Fill in date / venue / speaker per workshop in the WS object (blank = left off the certificate).
Fonts (Figtree, Bricolage Grotesque, Montserrat) load from Google Fonts, so the page needs internet.

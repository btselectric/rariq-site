# Guestbook wiring — the one remaining step

The guestbook page (`guestbook.html`) is built, designed, deployed, and linked in
every page's nav and footer. Its form + signature display activate the moment three
values are pasted into `GB_CONFIG` at the top of the page's last script block.
Until then the page shows an honest "opening soon" state (no dead form, no fake
signatures).

## Mechanism

Google Form (collects) → linked Google Sheet (stores) → the page reads the sheet's
gviz JSON feed and renders signatures newest-first. Zero cost, no ads, no branding
on the page. The form collects **name / where from / message only — no email
field**, and the page additionally strips anything that looks like an email address
before display. Moderation = delete the row in the Sheet (Brendon owns it). A
honeypot field blocks basic bots.

## The step (Brendon, signed in as rariqapp@gmail.com — or a browser task using his saved Google login)

1. Go to **forms.google.com** → start a **Blank form**. Title it `RariQ Guestbook`.
2. Add exactly three questions, in this order:
   - `Your name` — Short answer — **Required ON**
   - `Where are you from?` — Short answer — Required OFF
   - `Your message` — Paragraph — **Required ON**
3. Settings (gear/Settings tab): **"Collect email addresses" → OFF** ("Do not collect"),
   **"Limit to 1 response" → OFF**.
4. Click the **Responses** tab → click the green **Google Sheets icon** ("Link to Sheets")
   → **Create** — this makes the linked response spreadsheet.
5. Open that spreadsheet → **Share** (top right) → General access →
   **"Anyone with the link" → Viewer** → Done. (This is what lets the page read it.)
6. Send Koda **two links**: (a) the form link (in the form: **Send** button → link icon → copy),
   and (b) the spreadsheet link (copy from the browser address bar while in the sheet).

That's all Brendon has to do.

## What Koda does with the two links (≈2 minutes)

1. From the form link, open the form page source and note the three `entry.NNNNN`
   field ids (name/from/message) and the form id; build:
   `formAction = https://docs.google.com/forms/d/e/<FORM_ID>/formResponse`
2. From the sheet link, take the sheet id and build:
   `feedUrl = https://docs.google.com/spreadsheets/d/<SHEET_ID>/gviz/tq?tqx=out:json&sheet=Form%20Responses%201`
   (adjust the `sheet=` param to the response tab's exact name if it differs).
3. Paste the three values into `GB_CONFIG` in `guestbook.html`, commit, push, and
   verify live: submit a test signature, watch it appear on the page, then delete
   the test row from the Sheet and confirm it disappears.

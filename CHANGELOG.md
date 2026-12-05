## Moved from CLAUDE.md (2026-12-05)

```
emails/
  WelcomeHebrew.tsx        — Welcome email for new subscribers
  Newsletter.tsx           — Weekly tips newsletter
  Announcement.tsx         — Course/event announcement (dark bg)
  PlainText.tsx            — Simple personal text message
src/
  templates.ts             — Template registry (name → component + metadata)
  sendTemplate.ts          — Send any template by name via CLI
  sendEmail.ts             — Original single-template sender
  quickSend.ts             — Quick plain text email sender
  automation.ts            — Click-tracking server + auto-reply
  sendAutoEmail.ts         — Send email with tracked button
  webhook.ts               — Express webhook listener for tracking
workshop/
  index.html               — Workshop signup form (3 fields: name, email, WhatsApp)
  gallery.html             — Design gallery with 8 form styles
docs/
  index.html               — GitHub Pages copy of workshop form
  gallery.html             — GitHub Pages copy of gallery
n8n/
  workshop-reminders-workflow.json  — Original n8n workflow export
  youtube-description-updater.json — Bulk update YouTube video descriptions
  build_gems_workflow.py           — GEMS webinar n8n workflow generator
  rebuild_emails.py                — Rebuild email nodes as Code nodes
29.03.26 Gem Youtube Live/         — GEMS Webinar event folder (local + deployed to VPS as gems-webinar/)
  index.html                       — Single-step signup form (name, email, phone, consent)
  thank-you.html                   — Post-registration page with survey → unlocks event details
  email-preview.html               — Interactive email preview for all 4 campaign emails
  assets/
    style.css                      — All styles (separated)
    script.js                      — Countdown, form submit, redirect logic
30.03.26 Cheat Code Live/          — Cheat Code Live event folder (deployed to VPS as cheat-code-live/)
  index.html                       — Landing page with micro-survey popup (name + email only)
  thank-you.html                   — WhatsApp group redirect (registration completion)
  checkout.html                    — Challenge checkout page (197 NIS, opens at end of live)
  email-preview.html               — Interactive email preview for all 4 campaign emails
  assets/
    script.js                      — Countdown, survey popup, form submit, redirect logic
```

## GEMS Webinar (29 March 2026)
- **Event:** YouTube Live — Gemini Gems in education
- **Date:** Sunday, March 29, 2026, 20:00-21:00 Israel time
- **YouTube Live:** https://youtube.com/live/y8xEvEEoVAo
- **Channel:** עומרי אירם | בינה בהוראה (UCJL8oq86cIJ2_qfdwcXAV_w)
- **Signup form:** https://omri-iram.co.il/gems-webinar/
- **Thank-you page:** https://omri-iram.co.il/gems-webinar/thank-you.html
- **Email preview:** https://omri-iram.co.il/gems-webinar/email-preview.html
- **Google Sheet:** 1Dpn2QTnmoEa70bO1x9Bq3iJPWVekiUlF8oWgscDv-fQ (tab: גיליון1)
- **Apps Script:** AKfycbwB7JaxpULgTMvIMsJxk5vP3FH91FFs-Q4LuPch_wdQtPl9kOPgKBzredZUX2IEM7IJRg
- **n8n workflow ID:** zNpRoSoxjw6ydoho
- **Local folder:** `29.03.26 Gem Youtube Live/` → renamed from `28.03.26` (deployed to VPS as `/var/www/omri-iram.co.il/gems-webinar/`)
- **Form flow:** Single-step signup → redirect to thank-you.html?name=...&email=... → survey shown first → post-survey content revealed
- **Survey location:** Always on thank-you.html (NOT on landing page)
- **A/B testing:** Variant stored in `localStorage` as `gems_variant`
- **Email schedule:** Confirmation (immediate) → Fri AM reminder (09:00) → Fri PM last reminder (16:00) → Recording (after event)
- **Shabbat rule:** No emails during Shabbat — last reminder Friday 16:00, event is Sunday 20:00

## Cheat Code Live (30 March 2026)
- **Event:** YouTube Live — Building a personal AI assistant in 3 minutes (for teachers)
- **Offer at end:** "אתגר נחיתה רכה מפסח: בונים צוות AI אישי ב-5 ימים" — 197 NIS (Win Your Money Back)
- **Date:** Monday, March 30, 2026, 20:00-21:00 Israel time
- **Signup form:** https://omri-iram.co.il/cheat-code-live/
- **Thank-you page:** https://omri-iram.co.il/cheat-code-live/thank-you.html
- **Checkout page:** https://omri-iram.co.il/cheat-code-live/checkout.html
- **Email preview:** https://omri-iram.co.il/cheat-code-live/email-preview.html
- **n8n workflow ID:** cZtW8xnqMNva3ZMu
- **Local folder:** `30.03.26 Cheat Code Live/` (deployed to VPS as `/var/www/omri-iram.co.il/cheat-code-live/`)
- **Form flow:** Name + email → micro-survey popup (AI level) → submit to Sheets → thank-you.html → WhatsApp group
- **Survey:** Popup on landing page BEFORE form submits (beginner / advanced), answer saved to Sheets
- **Email schedule:** Confirmation (immediate) → Morning 30.03 09:00 → Afternoon 30.03 17:00 → Recording 31.03 12:00
- **Pending setup:**
  - Create Google Sheet + deploy Apps Script → update `GOOGLE_SCRIPT_URL` in `assets/script.js`
  - Create WhatsApp group → update `WHATSAPP_GROUP_URL` in `thank-you.html`, `email-preview.html`, and n8n workflow
  - Connect payment provider → update `REPLACE_WITH_PAYMENT_URL` in `checkout.html`
  - Activate n8n workflow in n8n UI (ID: cZtW8xnqMNva3ZMu)
  - Update `SHEET_ID` in `n8n/build_cheat_code_workflow.py` after creating the Google Sheet


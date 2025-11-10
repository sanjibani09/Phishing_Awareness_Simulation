
# Account Security Alert — Phishing Awareness Simulation (Safe)

**Scenario:** Suspicious login detected from new location (2025‑style).  
**Purpose:** Teach recognition of urgent security alerts and safe next steps, without collecting any credentials.

## What’s included
- `alert_email.html` — A training email you can paste into your mailer (subject: `[Simulation] Security alert: New sign‑in to your account`).  
- `landing.html` — A static landing page that looks like a sign‑in, but **never** transmits or stores data; it shows education when the button is clicked.  
- `metrics.csv` — A starter sheet to record who received the email, who clicked, and who reported it.

## Ethical guardrails
- **Consent:** Inform participants this is a simulation and part of coursework. Provide an opt‑out.  
- **No credential collection:** This kit blocks submission and wipes fields locally.  
- **Use internal addresses:** Send only from your domain (e.g., training@your‑school.edu).  
- **Educate immediately:** The landing page reveals the simulation before anything sensitive could be entered.  
- **Never impersonate a real brand/domain.** Use generic “Account Security Center” wording and a training domain.

## Quick start
1. Host `landing.html` (GitHub Pages, Netlify, college web server, or local lab).  
2. Replace the button link in `alert_email.html` with your hosted URL, appending a participant id, e.g.:  
   `https://yourhost/landing.html?uid=STUDENT001`
3. Send the HTML email to your test group (bcc). Keep `[Simulation]` in the subject.  
4. Observe which `uid`s open the landing page (web server logs or link‑shortener analytics), and log results in `metrics.csv`.  
5. Debrief in class using the “Red flags” section shown on the landing page.

## Optional tracking (privacy‑preserving)
- Track **clicks only** by unique `?uid=` parameters and your web server access logs.  
- Do **not** track keystrokes or record passwords.  
- Add a “Report simulation” link in the email to credit participants who report it.

## Rubric ideas
- % who clicked, % who reported, mean time to report, improvement after feedback.

---

Made for coursework. Keep it kind and educational.

# BriefReady

Paste a client's project request and get a draft brief that separates what is **Confirmed**, **Unclear** and **Missing**. Every Confirmed and Unclear point quotes the client's exact words. The brief and checklist use confirmed details only and show "To be confirmed" for everything else. It also writes a prioritised list of questions to send to the client.

## Run it
It is one static file with no build step and no dependencies.
1. Open `index.html` in any modern browser (double-click it), or
2. Serve the folder: `python3 -m http.server 8000` and visit http://localhost:8000

Fonts load from Google Fonts when online and fall back to system fonts offline.

## Demo accounts
Password for all accounts: `demo123`

| Account | Email |
|---|---|
| Aarav Mehta (freelance web developer) | freelancer@demo.briefready |
| Studio Nine (design agency) | agency@demo.briefready |
| Riya Sharma (student) | student@demo.briefready |

Sign-in is simulated in the browser to demonstrate per-account saved briefs. There is no server and no real authentication, so do not use real passwords.

## Features
- Original request shown with highlights (solid underline = confirmed, dashed = unclear); click a highlight to jump to its finding
- Rule-based extraction: project type, size, features, dates, budget, revisions, platform, responsibilities, negations ("no login needed")
- Vague-word detection ("modern", "ASAP", "a few", "maybe") and a missing-decisions checklist
- Editable brief, checklist and questions, with copy and `.md` download
- Override any label; paste the client's reply and re-run
- My briefs: save and reopen per account (browser local storage)

## Privacy
Everything runs in the browser. Nothing is uploaded. Saved data stays in local storage on this device.

## Project layout
- `index.html` : the whole app (HTML, CSS, JavaScript)
- `docs/BriefReady_Innovation.pdf` : innovation overview

## Customising the rules
Edit the `analyse` function, the `VAGUE` list and the `FIELDS` list near the top of the script in `index.html`.

## Limitations
Fixed rules can miss unusual phrasing, which is why labels can be overridden. A future option is an opt-in AI assist that may only suggest items passing the same exact-quote check.

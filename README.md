# Shortlist Studio: setup

A free recruiting app in one file. Paste a JD, get LinkedIn Recruiter Lite searches, drop in candidate profiles, get a ranked shortlist with outreach drafts.

## One-time setup (5 minutes)

1. Save `shortlist-studio.html` somewhere permanent, like Documents. Don't run it from Downloads if you clean that folder; your data is tied to the file's location.
2. Double-click it to open in **Chrome** (or Edge).
3. Get a free Gemini API key: go to <https://aistudio.google.com/apikey>, sign in with Google, click **Create API key**, copy it. No credit card needed.
4. In the app, click **Settings**, paste the key, click **Test and save**.

## Daily use

1. **New role**: paste the client's JD (or upload the PDF). The app pulls out must-haves, years, location.
2. **Requirements**: fix anything it got wrong. Tick **Knockout** on skills that are non-negotiable.
3. **Search**: copy the filters and boolean strings into LinkedIn Recruiter Lite. Start with **Balanced**.
4. For each promising person on LinkedIn: **More > Save to PDF**.
5. **Screen profiles**: drag all the PDFs in at once. Each gets a score out of 100 with reasons.
6. **Shortlist**: ranked list, track status, open a candidate for the score breakdown, questions for the call, and outreach drafts. **Export CSV** to send the client.

## Good to know

- **Data lives in this browser on this computer.** Click **Backup** weekly and keep the file somewhere safe (Google Drive). Clearing browser data deletes it otherwise. **Restore** loads a backup on another computer.
- **Free tier limits**: Gemini's free tier allows a limited number of requests per minute and per day. Screening 20 to 30 profiles in a session is fine; if you hit the limit the app retries, or wait a minute.
- **Privacy**: on Google's free tier, what you send may be used by Google to improve its products. Don't upload anything a client has marked confidential.
- **Never automate LinkedIn.** The app never touches LinkedIn; you search and save PDFs yourself. Bots and scrapers get Recruiter Lite accounts banned.
- Scores are a first pass. A skill "not shown" usually means not written on the profile; ask about it on the call.

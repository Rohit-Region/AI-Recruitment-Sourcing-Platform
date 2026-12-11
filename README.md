# Shortlist Studio

A free recruiting app. Paste a JD, get LinkedIn Recruiter Lite searches, drop in candidate profiles, get a ranked shortlist with outreach drafts.

**Open the app: <https://rohit-region.github.io/AI-Recruitment-Sourcing-Platform/>**

## One-time setup (5 minutes)

1. Open the link above in **Chrome** (or Edge) and bookmark it. Always use the same browser and link; your data is saved there.
2. Get a free Gemini API key: go to <https://aistudio.google.com/apikey>, sign in with Google, click **Create API key**, copy it. No credit card needed.
3. In the app, click **Settings**, paste the key, click **Test and save**.

Prefer not to depend on the website? Download `shortlist-studio.html` from this repo and double-click it. That copy keeps its own separate data.

## Daily use

1. **New role**: paste the client's JD (or upload the PDF). The app pulls out must-haves, years, location.
2. **Requirements**: fix anything it got wrong. Tick **Knockout** on skills that are non-negotiable.
3. **Search**: copy the filters and boolean strings into LinkedIn Recruiter Lite. Start with **Balanced**.
4. **Feed** (keeps going page after page): on a results page, scroll to the bottom so all results load, press Ctrl/Cmd+A, Ctrl/Cmd+C, and paste into the **Feed**. Everyone on the page (about 25) gets a quick pre-score and appears as a card, best first. For each card press **K** (keep), **R** (reject) or **L** (later); **U** undoes. When the feed runs low, it tells you which page to paste next (page 2, 3, 4...). Works for any role and for Google X-ray pages too.
   - **No duplicates**: anyone already seen for this role is dropped automatically, even if they appear on another page or search.
   - **Rejected stays rejected**: a rejected person never comes back in this role's feed. Each role has its own rejections, so they can still appear for a different role. Restore mistakes from **Shortlist > Rejected**.
5. **Full screen the ones you kept**: open their profile, click **More > Save to PDF**, and drag the PDFs into **Full screen**. Each gets a full score out of 100 with reasons.
6. **Shortlist**: switch between **Fully screened**, **Pre-screened** and **Rejected**, track status, open a candidate for the score breakdown, questions for the call, and outreach drafts. **Export CSV** to send the client (rejected people are left out).

## Good to know

- **Data lives in this browser on this computer.** Click **Backup** weekly and keep the file somewhere safe (Google Drive). Clearing browser data deletes it otherwise. **Restore** loads a backup on another computer.
- **Free tier limits**: Gemini's free tier allows a limited number of requests per minute and per day. Screening 20 to 30 profiles in a session is fine; if you hit the limit the app retries, or wait a minute.
- **Privacy**: on Google's free tier, what you send may be used by Google to improve its products. Don't upload anything a client has marked confidential.
- **Never automate LinkedIn.** The app never touches LinkedIn; you search and save PDFs yourself. Bots and scrapers get Recruiter Lite accounts banned.
- Scores are a first pass. A skill "not shown" usually means not written on the profile; ask about it on the call.

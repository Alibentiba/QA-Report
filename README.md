# QA Report

A client-side QA dashboard. Load your TT1 data (file, link, or live Google sign-in),
browse the dashboard / test cases / bugs, edit results (stamped with the tester's name),
and — with live sync — write changes straight back to the Google Sheet. No backend of
its own; hostable free on GitHub Pages.

## Files
- `index.html` — the whole app
- `lib/xlsx.full.min.js` — SheetJS (Excel read/write), bundled locally
- `lib/chart.umd.min.js` — Chart.js (charts), bundled locally
- Google sign-in uses Google's hosted library (loaded only when you use Live sync)

## Sign in
Admin account is seeded in `index.html` (`getUsers()`), currently `bentibaali3@gmail.com`.
Open **Testers** to add testers. Accounts live in the browser (localStorage) — identity
for traceability, not strong security. ⚠️ Change the admin password before deploying public.

## Loading data (three ways)
1. **Upload file** — TT1 export (`.xlsx` / `.csv`). Fully private.
2. **Load from link** — paste the sheet URL (read-only; needs the sheet shared
   "Anyone with the link → Viewer").
3. **⚡ Live sync (Google)** — sign in with Google; read AND write a **private** sheet
   live. Setup below.

## Editing
In **Test Cases**, change any **Result** — your name + today's date fill **Tested By /
Tested On**. With Live sync on, it saves to the sheet immediately. Otherwise use
**Download updated .xlsx**.

---

## Deploy to GitHub Pages (free)
1. github.com → **New repository** → name **`QA-Report`** → Create.
2. **Add file → Upload files** → drag in `index.html`, `README.md`, and the `lib` folder → Commit.
3. **Settings → Pages →** Source: *Deploy from a branch*, Branch: `main`, folder `/ (root)` → Save.
4. Your URL (≈1 min later): **https://alibentiba.github.io/QA-Report/**

## Live sync setup (Google Sheets API — one time, free)
1. **console.cloud.google.com** → create a project (e.g. "Afiya QA").
2. **APIs & Services → Library** → search **Google Sheets API** → **Enable**.
3. **APIs & Services → OAuth consent screen** → User type **External** → fill app name +
   your email → **Save**. Under **Test users**, add your Google address (lets you use it
   without Google verification).
4. **APIs & Services → Credentials → Create credentials → OAuth client ID** →
   Application type **Web application** → under **Authorized JavaScript origins** add:
   - `https://alibentiba.github.io`
   - (optional, for local testing) `http://localhost:8000`
   → **Create** → copy the **Client ID** (`…apps.googleusercontent.com`).
5. Open the deployed app → **⚡ Live sync** → paste the **Client ID** and your **Sheet URL**
   → **Sign in with Google & load**. Grant access. Edits now write back live.

Notes: the signed-in Google user must have edit access to the sheet. The Client ID is
public (normal for browser OAuth) and is locked to your origin above. The sheet data
stays in Google, protected by Google sign-in — it is never made public by Live sync.

---

## Cloud multi-user mode (Firebase Auth + Firestore) — optional, free
Turns the app into a real multi-user system: secure accounts and ONE shared live database
(all testers see the same data and each other's edits in real time). Free on Firebase's
Spark plan. Activates only when you fill `FIREBASE_CONFIG` in `index.html`.

### Setup (one time, free)
1. **console.firebase.google.com → Add project** (e.g. "QA Report").
2. **Build → Authentication → Get started → Sign-in method → enable Email/Password.**
3. **Build → Firestore Database → Create database → Production mode →** pick a region.
4. **Firestore → Rules →** paste the rules below → **Publish**.
5. **Project settings (gear) → General → Your apps → Web app `</>`** → register → copy the
   `firebaseConfig` object.
6. In `index.html`, paste it into **`FIREBASE_CONFIG`**, and set **`ADMIN_EMAILS`** to your
   admin address(es). Deploy.
7. **Authentication → Settings → Authorized domains →** add `alibentiba.github.io`
   (`localhost` is already allowed).

### First run
- Open the deployed app → **Create an account** with your admin email (you get the admin
  role automatically) → sign in.
- Click **⬆ Import to cloud** → upload your TT1 `.xlsx` to seed the database.
- Testers **create their own accounts**; you set roles in **👥 Testers**.
- Any result a tester sets now saves to Firestore live for everyone; **Download .xlsx**
  exports the current cloud data.

### Firestore security rules (paste in step 4)
```
rules_version = '2';
service cloud.firestore {
  match /databases/{database}/documents {
    function signedIn() { return request.auth != null; }
    function isAdmin() {
      return signedIn()
        && exists(/databases/$(database)/documents/users/$(request.auth.uid))
        && get(/databases/$(database)/documents/users/$(request.auth.uid)).data.role == 'admin';
    }
    match /users/{uid} {
      allow read: if signedIn();
      allow create: if signedIn() && request.auth.uid == uid;
      allow update, delete: if isAdmin() || request.auth.uid == uid;
    }
    match /cases/{id} { allow read: if signedIn(); allow write: if signedIn(); }
    match /bugs/{id}  { allow read: if signedIn(); allow write: if isAdmin(); }
  }
}
```
(Testers can record case results; only admins import/manage bugs and roles.)

# Ours — Edward & Maria Budget PWA

A clean, real-time **"Yours, Mine & Ours"** Progressive Web App built for iOS Safari (**Add to Home Screen**), hosted 100% on **GitHub Pages** and synced live between two iPhones via **Cloud Firestore** (`shared/ours_v2`).

No Firebase Hosting, no `firebase.json`, no `.firebaserc`, and no PIN lock screen.

---

## Security Setup (Required Once in Firebase Console)

The app uses real **Firebase Authentication** (Email/Password primary for rock-solid iOS PWA support, plus optional Google Sign-In) with zero self-signup UI.

1. Open Firebase Console → project **`ours-budget-dd5ee`** → **Authentication → Sign-in method**:
   - Enable **Email/Password** (recommended for iOS "Add to Home Screen" PWAs).
   - Optionally enable **Google**.
2. Go to **Authentication → Users → Add user**:
   - Add **Edward's** email + password.
   - Add **Maria's** email + password.
3. Go to **Authentication → Settings → Authorized domains**:
   - Add your GitHub Pages domain (`doritosTorpedos.github.io` — lowercase `doritostorpedos.github.io`).
4. Go to **Firestore Database → Rules**:
   - Paste the contents of [`firestore.rules`](./firestore.rules), replace `'edward@example.com'` and `'maria@example.com'` with your real emails, and click **Publish**.
5. *(Optional defense-in-depth)* In `index.html`, set `ALLOWED_EMAILS = ['edward@...', 'maria@...']`. Leave it `[]` until you add your exact emails (Firestore Security Rules remain the real enforcement layer).

> **Note:** On Google Sign-In inside an iOS standalone Home Screen PWA, popups are sometimes blocked by Safari—use **Email & Password** for instant, persistent sign-in on iPhones.

---

## Install on iPhone (iOS Safari)

1. Open the GitHub Pages URL in **Safari**.
2. Tap **Share** → **Add to Home Screen** → **Add**.
3. Open **Ours** from your Home Screen and sign in once (session persists locally).

---

## What's Inside

- **Payday-Start Workflow:** Both **Edward** and **Maria** start at **$0.00 Remaining Spending** until paychecks/bonuses are logged. Use **Settings → Reset Monthly Activity to $0.00** at the start of each month (Shared Goal buckets are preserved by default, and Edward's countdowns & savings phase can advance automatically).
- **Edward ("Mine") — Dark Green (`#14532d` / `#166534`):**
  - Base income: `$1,300/mo` (variable)
  - Installments countdown: Payment A (`$200`, 1 mo left), Payment B (`$300`, 4 mo left), Payment C (`$172`, until Dec 2027)
  - Fixed subs/data: `$32.50/mo`, Foyer share: `$100/mo`, Ours share: `$100/mo`
  - Auto-scaling personal savings bar: `$100` (Mo 1) → `$250` (Mo 2–4) → `$450` (Mo 5+)
- **Maria ("Yours") — Purple (`#6b21a8` / `#7e22ce`):**
  - Base income: `$1,000/mo` fixed + variable bonuses
  - Fixed bills/subs: `$280/mo` (foyer, phone, fuel, hair), Ours share: `$100/mo`
  - Personal savings bar: `$200/mo`
- **Ours (Shared Pool) — Teal (`#0f766e` / `#0d9488`):**
  - Monthly contribution tracker: `$200/mo` (`$100` each)
  - 5 Goal Buckets: 🏡 Our House (`$15,000`), ✈️ Travel (`$3,000`), 🛡️ Emergency (`$5,000`), 🍷 Dates (`$1,000`), 💊 Pharmacy Opening (`$25,000`)
- **Dual USD / LBP Converter:** Editable rate (default `89,500 LBP / $1`), synced to both phones.
- **Strict Dynamic Category Filtering:** Changing transaction Type immediately rebuilds valid Categories with matching emojis.
- **Accurate Rollback:** Deleting any entry derives totals fresh and rolls back goal/savings bars and Remaining Spending immediately.
- **Chart.js Donut Breakdowns:** Shown on Edward & Maria tabs (shows "Planned Split" before payday, "Actual" once entries are logged).
- **Live Sync Dot:** Green = live Firestore connection, Amber = offline / local cache.
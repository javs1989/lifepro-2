# Life pro 2.0

Personal planner dashboard: Today, To-do, Calendar (day / week / month), year wheel, notes and settings.
Static site (one `index.html`), deployed on Vercel, data synced to Firebase.

## How data is stored
- Without signing in: the browser's localStorage.
- Signed in with Google: Firestore document `lifepro2/{uid}` in the same Firebase project as Lifepro 1.0.
  Changes sync live between devices; the newest version wins.

## Setup
1. Fill `firebase-config.js` with the web app config from Firebase console → Project settings.
2. Firebase console → Authentication → Sign-in method → enable **Google**.
3. Authentication → Settings → Authorized domains → add the Vercel domain (e.g. `lifepro-2.vercel.app`).
4. Firestore → Rules → add the `lifepro2/{userId}` block from `firestore.rules`.
5. Vercel → Add New → Project → import this repo. Framework preset: **Other**, no build command, output directory `.`.

Every push to `main` redeploys automatically.

# Deploy MedLoop to Vercel (send the link to Dad)

This folder is a complete, ready-to-publish website. It's a single `index.html` — no build step, no setup. Pick whichever method looks easiest.

---

## Easiest: drag-and-drop (no tools, ~2 minutes)

1. Go to **https://vercel.com** and sign in (free account — Google/GitHub sign-in is fine).
2. Click **Add New… → Project**.
3. Look for the **"deploy a folder" / drag-and-drop** option on the import screen.
4. Drag this whole **`medloop-deploy`** folder in.
5. Click **Deploy**. In a few seconds you'll get a link like `https://medloop-xxxx.vercel.app`.
6. Send that link to your dad. He opens it in any browser — phone, tablet, or computer.

*If the dashboard doesn't show a drag-and-drop box, use the CLI method below — it's the most reliable.*

---

## Most reliable: Vercel CLI (one command)

1. Install Node.js if you don't have it (https://nodejs.org).
2. Open Terminal and run:

   ```bash
   npm i -g vercel
   cd "path/to/medloop-deploy"
   vercel
   ```

3. Answer the prompts (accept the defaults — it's a static site, no build command needed).
4. Vercel prints a live URL. Run `vercel --prod` to promote it to the permanent link.
5. Send the link to your dad.

---

## What he'll see when he opens it

**First screen — two choices:**

- **View demo** — a sample sinus-infection recovery: 3 medications, a real dose history, symptoms and a doctor visit already filled in. A "Demo Mode" badge stays visible so it's never confused with real data. This is the one to try first.
- **Start fresh** — an empty profile, then a short setup, then he adds his own medication.

He can switch between them any time in **Settings → Reset demo data** / **Switch to fresh profile**.

**Tell him to add it to his home screen.** On iPhone: Share → Add to Home Screen. It then opens full-screen like a real app.

---

## Good to know

- **Nothing to install.** He opens the link and uses it.
- **His data stays on his device.** Everything he enters is saved in his own browser, private to him. Nothing is sent to a server or back to you.
- **Same device = his data persists.** Open it on his phone and his data lives on his phone. Opening on a different device starts fresh — this is the local-only prototype; the version that follows him across devices is the next phase.
- **Reminders are simulated in the browser.** Real push notifications that fire when the app is closed only work in the native app (`../medloop-app`). The prototype is honest about this — Settings → Reminder Reliability shows what's live and what's simulated.
- **The label scanner is a demo.** Tapping Capture loads a sample Amoxicillin label to review and confirm. No real OCR is wired up yet.
- **To update it later:** replace `index.html` in this folder with a new version and redeploy (drag-and-drop again, or `vercel --prod`).

---

## What this is

This is the polished single-file MedLoop prototype — the warm "care companion" build with the today view, schedule, care plan, records, dose log, exports and settings. It's the right thing to put in your dad's hands today.

The native app (real background reminders, Apple Health, caregiver SMS) lives in `../medloop-app` as a React Native / Expo project and deploys differently — it needs a Supabase backend first. See `../medloop-app/TODO.md`.

---

## Safety note

MedLoop is a reminder and organization tool, not a medical device. It doesn't give medical advice and doesn't replace a doctor or pharmacist. That wording is shown in the app itself, on the first screen.

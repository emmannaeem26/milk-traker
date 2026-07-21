# Milk Tracker — Desktop App (Electron)

Ye poora Electron project hai jisse aap ek asal Windows `Setup.exe`
banwa sakte hain. Ye Windows installer:

- Apna icon aur naam (Milk Tracker) rakhega
- Start Menu + Desktop shortcut banayega
- Taskbar mein alag se, apni window mein khulega (koi browser bar nahi)
- Windows ke "Apps & Features" mein show hoga aur wahan se hi
  poori tarah **uninstall** ho sakega
- Data `localStorage` mein hi save hoga (jaisa pehle tha), bas ab
  browser ki jagah is app ke andar

Is sandbox (Claude ka Linux container) mein Windows `.exe` seedha
compile nahi ho sakta — uske liye Windows environment chahiye. Neeche
do tareeqe diye hain, dono free hain aur inme se koi bhi easily
`Setup.exe` bana dega.

---

## Tareeqa 1 — Apne Windows PC par (sabse simple, ~10 minute)

1. [Node.js](https://nodejs.org) install karein (LTS version, agar
   pehle se nahi hai).
2. Is poore folder (`milk-tracker-electron`) ko apne PC par copy
   karein.
3. Folder ke andar, Command Prompt ya PowerShell khol kar likhein:

   ```
   npm install
   npm run dist
   ```

4. Kuch minute baad `dist` folder ke andar
   **"Milk Tracker Setup 1.0.0.exe"** ban jayegi — yehi aapki
   install file hai. Ise chalayen, install karein, aur app Start
   Menu / Desktop se khulegi.

---

## Tareeqa 2 — GitHub Actions se (bina apne PC par kuch install kiye)

1. Is folder ko ek naye GitHub repository mein upload/push karein
   (ismein `.github/workflows/build.yml` file already shamil hai).
2. GitHub par repo ke "Actions" tab mein jayein — build khud-b-khud
   chal jayegi (ya "Run workflow" button se manually chala sakte
   hain).
3. Build mukammal hone ke baad, us run ke "Artifacts" section se
   **Milk-Tracker-Setup.zip** download karein — usme aapki
   `Setup.exe` hogi.

---

## Files ka structure

- `main.js` — Electron ki window banata hai (browser bar ke bina)
- `index.html` — aapki milk tracker app (wahi jo pehle banayi thi)
- `icon.ico` — app ka icon
- `package.json` — build settings (electron-builder)

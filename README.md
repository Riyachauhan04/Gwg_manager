# 🚀 How to Deploy Your GwG Client Manager as an App

## What's in this folder:
```
gwg-app/
├── index.html      ← Your main app
├── manifest.json   ← App info (name, icon, colors)
├── sw.js           ← Service worker (makes it work offline)
├── icon-16x16.png  ← Browser tab icon
├── icon-32x32.png  ← Browser tab icon
├── icon-180x180.png ← iPhone home screen icon
├── icon-192x192.png ← Android home screen icon
├── icon-512x512.png ← Splash screen icon
└── README.md       ← This file
```

---

## Step-by-Step: Deploy on GitHub Pages (FREE)

### Step 1: Create a GitHub account
1. Go to https://github.com
2. Sign up (free) with your email
3. Verify your email

### Step 2: Create a new repository
1. Click the **+** button (top right) → **New repository**
2. Name it: `gwg-manager` (or anything you like)
3. Make sure **Public** is selected
4. Click **Create repository**

### Step 3: Upload your files
1. On the repo page, click **"uploading an existing file"** link
2. Drag ALL the files from this folder (index.html, manifest.json, sw.js, all icon files)
3. Write a commit message like "Initial upload"
4. Click **Commit changes**

### Step 4: Enable GitHub Pages
1. Go to your repo **Settings** (tab at the top)
2. Scroll down to **Pages** in the left sidebar
3. Under "Source", select **Deploy from a branch**
4. Under "Branch", select **main** and **/ (root)**
5. Click **Save**
6. Wait 1-2 minutes

### Step 5: Get your app URL
1. Go back to **Settings → Pages**
2. You'll see: "Your site is live at https://YOUR-USERNAME.github.io/gwg-manager/"
3. This is your app URL! 🎉

---

## Install as App on Your Phone

### Android (Chrome):
1. Open the URL in Chrome
2. You'll see an "Install" banner at the bottom — tap **Install**
3. OR: Tap ⋮ (three dots) → **Install app** or **Add to Home Screen**
4. The app icon appears on your home screen

### iPhone (Safari):
1. Open the URL in **Safari** (not Chrome)
2. Tap the **Share** button (box with arrow)
3. Scroll down and tap **Add to Home Screen**
4. Tap **Add**
5. The app icon appears on your home screen

---

## Install as App on Desktop

### Chrome:
1. Open the URL in Chrome
2. You'll see an install icon (⊕) in the address bar — click it
3. OR: Click ⋮ → **More tools** → **Install Grow with Gautami...**
4. Click **Install**
5. The app opens in its own window, no browser bar

### Edge:
1. Open the URL in Edge
2. Click ⋯ → **Apps** → **Install this site as an app**
3. Click **Install**

---

## Important Notes

⚠️ **Data is stored locally on each device.** If you install on your phone AND laptop, they have separate data. Use the Export/Import backup feature (Settings tab) to sync between devices.

💡 **To update the app:** Upload the new index.html to GitHub. The service worker will auto-update next time you open the app.

🔒 **Your data is private.** Nothing is sent to any server. Everything stays in your browser's local storage.

📱 **Works offline!** Once loaded, the app works even without internet.

---

## Quick Troubleshooting

**App won't install?**
→ Make sure you're using HTTPS (GitHub Pages does this automatically)

**Data disappeared?**
→ You probably cleared browser data. Always keep a backup (Settings → Export Backup)

**Icons not showing?**
→ Make sure ALL files are uploaded to GitHub, not just index.html

---

Made with ♥ for Grow with Gautami

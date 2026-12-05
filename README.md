# Ping Pong AI Smart Ring

Interactive obsidian CAD blueprint product landing page, real-time blood-flow PPG simulator, and Founders Waitlist web app for **Ping Pong AI Smart Ring**.

## Included Files
- `index.html` — Complete frontend + waitlist + Admin Console drawer (with automatic localStorage persistence and plug-and-play Firebase Firestore sync).
- `vercel.json` — Clean static deployment configuration for Vercel.
- `firebase-config.example.js` — Reference template for connecting your live Cloud Firestore backend.
- `assets/ping-pong-ai-blueprint.png` — High-resolution rebranded CAD blueprint graphic.

## Quick Deploy to Vercel
1. Unzip this folder.
2. Go to [vercel.com/drop](https://vercel.com/drop) and drag the folder onto the page, **or** run:
   ```bash
   npx vercel@latest --prod
   ```

## Push to Private GitHub Repo
```bash
git init
git add .
git commit -m "Initial commit: Ping Pong AI Smart Ring"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/ping-pong-ai.git
git push -u origin main
```

## Enable Live Cloud Waitlist (Firebase Firestore)
1. Create a project in [Firebase Console](https://console.firebase.google.com/).
2. Enable **Cloud Firestore** and **Authentication → Anonymous**.
3. Copy your Web App `firebaseConfig` into `FIREBASE_CONFIG` inside `index.html`.

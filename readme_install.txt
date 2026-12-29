Jaisalmer Trip Hisab - Install & Live Sync Guide
================================================

1. HOST ONLINE (FREE)
   - Unzip this folder.
   - Go to https://app.netlify.com/drop (log in with Google so the link never expires).
   - Drag and drop the unzipped folder `jaisalmer_trip_app` (or update your existing site under Deploys).
   - In Netlify: Manage -> make sure access is set to PUBLIC (not private).

2. ENABLE LIVE CLOUD SYNC (2 MIN, FREE)
   - Go to https://console.firebase.google.com/ -> Create a project -> name it `jaisalmer-trip`.
   - Build -> Realtime Database -> Create Database -> Start in test mode -> Enable.
   - Copy the `https://...firebaseio.com` (or `.firebasedatabase.app`) URL.
   - Open your app -> unlock Admin (PIN: 1221) -> click `Live Sync` (cloud icon) -> paste URL -> Save & Connect.
   - Click `Copy Link` inside the Live Sync box and share THAT link on WhatsApp!
   - When friends open it, their phones auto-connect and update within 1-3 seconds whenever Admin makes a change.

3. INSTALL AS PHONE APP
   - Android (Chrome): Open the live link -> 3 dots -> Add to Home screen / Install app.
   - iPhone (Safari): Open the live link -> Share icon -> Add to Home Screen.
   - Lifetime free APK: Paste your public Netlify URL on https://www.pwabuilder.com/ -> Package for Stores -> Android.

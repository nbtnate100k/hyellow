# Single-file GitHub Pages screen share

This project now uses a **single `index.html`** that can be hosted directly on GitHub Pages.

Flow:

1. You open the site and click **Create session**.
2. You get a **4-digit PIN** + a **phone link**.
3. Send the phone link to your customer.
4. Customer opens link and taps **Start sharing**.
5. On your laptop, enter the PIN and click **Connect** to view.

This is view-only and must be used with clear consent.

## iPhone support

- This page includes an iPhone fallback button: **Share camera (iPhone fallback)**.
- Full device screen capture from a regular iPhone browser page is still limited by iOS browser capabilities.
- For true full-screen iPhone remote support, use a native iOS helper app (ReplayKit Broadcast Upload Extension) as the sender.

## One-time setup (Firebase)

Because static HTML cannot host a signaling server, this uses Firebase Realtime Database for signaling.

1. Go to [Firebase Console](https://console.firebase.google.com/) and create a project.
2. Add a **Web App** in that project.
3. In **Build > Realtime Database**, create a database.
4. In `index.html`, replace `firebaseConfig` placeholders with your real values.
5. For quick testing, set database rules to:

```json
{
  "rules": {
    "sessions": {
      ".read": true,
      ".write": true
    }
  }
}
```

For production, lock these rules down.

## Publish on GitHub Pages

1. Create a new GitHub repo and upload this `index.html`.
2. In repo settings, open **Pages**.
3. Source: deploy from `main` branch, root folder.
4. GitHub gives you a URL like:
   `https://YOUR_USERNAME.github.io/YOUR_REPO/`

That URL is your support site. Use it to create sessions and send phone links.

## Notes

- Phone screen sharing support depends on browser/OS. Works best on recent Android Chrome.
- iPhone Safari has stricter limits for browser-based screen share.
- Some networks may require TURN for reliable WebRTC in difficult NAT/firewall setups.

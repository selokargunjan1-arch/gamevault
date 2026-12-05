# GameVault for Android Chrome (starter)

## What this version does
- Loads a PC giveaway feed from GamerPower when you tap **Find free games**.
- Shows giveaway details and a link to the listing.
- Can be installed as a PWA after it is hosted over HTTPS.
- Does NOT log into Steam/Epic/GOG or claim games.

## Install on Android
1. Put `index.html`, `manifest.webmanifest`, and `sw.js` on an HTTPS static host (for example, GitHub Pages).
2. Open the hosted URL in Chrome on Android.
3. Tap the Chrome menu (⋮) > **Add to Home screen** or **Install app**, if offered.
4. Open GameVault from the home screen.

Opening `index.html` as a local file is not enough for PWA installation/service-worker support.

## Important limitations
- Android Chrome does not support desktop Chrome extensions.
- Android may suspend tabs and service workers; this is not a reliable always-on daily scheduler.
- This starter does not automatically claim games. Store logins, CAPTCHA, OTP, terms, account checks, and anti-bot controls make unattended claiming unsafe/unreliable.
- Giveaway feeds can be incomplete or stale. Verify the official store page and expiry before claiming.
- The GamerPower endpoint is a third-party community feed, not an official Steam/Epic/GOG API.

## Next stage
A hosted backend can run a daily check and send push notifications. Claiming should remain a user-confirmed action on the official store unless a store provides an authorized supported API.

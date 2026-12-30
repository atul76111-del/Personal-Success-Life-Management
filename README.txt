DREAM TO REALITY — NATUR FIRST PROTOTYPE

Files:
- index.html: responsive app experience and onboarding
- manifest.webmanifest: installable PWA metadata
- icon.svg: app icon

Run locally:
1. Open index.html in a modern browser.
2. For installable PWA/service-worker support, host the folder on a static HTTPS host such as GitHub Pages.

Included:
- Nature-green welcome screen
- Seven-step onboarding
- Local profile persistence using browser localStorage
- Personal universe dashboard
- NATUR text mentor prototype with rule-based replies
- Browser speech input where supported
- Browser text-to-speech where supported
- Editable profile and local data erase control

Limitations:
- This is a front-end prototype, not a cloud-backed production app.
- NATUR responses are scripted/rule-based, not a connected generative AI model.
- Voice recognition support varies by browser/device.
- Profile data remains in the browser on the current device; clearing browser data may erase it.
- External nature/portrait photos load from Unsplash and require internet access.
- No login, cloud sync, push notifications, payments, analytics or backend are included.

Zero-cost approach: no paid API, subscription, developer or hosting service is required to run the local prototype. Public hosting and app-store distribution have separate terms; GitHub Pages can be used for a free web deployment.
- sw.js: service worker for app-shell caching when hosted over HTTPS or localhost.

## Hi there 👋

This repo now includes a practical guide for securing Android activities against overlays (tapjacking) and blocking screenshots on modern Samsung devices (like the S24 Ultra). Check out `SECURE_ACTIVITY_GUIDE.md` for:

- A `BaseSecureActivity` implementation that enforces `FLAG_SECURE` and rejects obscured touch events.
- A no-root functional test workflow using a Play Store overlay app (e.g., screen dimmer/blue light filter) to prove the protection works.

Feel free to adapt the sample code and testing steps to your own project.

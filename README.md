# Torn Timer — The Silent Brotherhood

Free fan-made Torn City timer: travel, chain, recovery, alerts and an always-on-top mini window.

## Publish on GitHub Pages

1. Create a **public** repository named `torn-timer` at https://github.com/new.
2. Upload **all files from this folder** to the repository root (not the containing folder). `index.html` must be in the root.
3. Go to **Settings → Pages → Build and deployment**.
4. Choose **Deploy from a branch**, `main`, `/ (root)`, then **Save**.
5. Your URL will be `https://YOUR_USERNAME.github.io/torn-timer/` after deployment.

## Using the timer

- Select destination and ticket type for a travel countdown (1 minute early).
- Select Chain to load the live countdown using your own Torn API key (1 minute early), or choose manual 4-minute mode.
- Use Always on top in a browser supporting Document Picture-in-Picture.
- Use Reset/Silence to choose the next timer.

## Privacy and security

Read [PRIVACY.md](PRIVACY.md) before entering an API key. Never commit a key to this repository. Each user must enter their own key. The timer is a client-side application; it has no backend. API functionality depends on the Torn API allowing cross-origin browser requests. The browser may limit alarms in background tabs or during sleep.

## Status

Public beta based on v1.3. Browser/API end-to-end testing is still required before calling this a stable release.

Unofficial fan project. Not affiliated with Torn or its operators.

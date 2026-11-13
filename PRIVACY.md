# Privacy — Torn Timer

This is a static client-side website. No custom analytics, accounts or backend are included in this package.

- **API key:** If you enter and save a Torn API key, the current version stores it in the browser's `localStorage` for this website. It is not uploaded to GitHub by saving it in the interface.
- **API requests:** The key is sent directly to `https://api.torn.com` in the request URL to fetch faction chain information. The API provider and browser/network infrastructure may log request URLs. Use a minimally privileged key and revoke it if compromised.
- **Other preferences:** Ticket type, API mode and auto-repeat preference are stored in browser `localStorage`.
- **Notifications:** Browser notification permissions are managed by the browser.
- **Hosting:** GitHub Pages serves the website and may process access logs under GitHub's own policies.

To clear locally stored timer data, clear site data for the GitHub Pages origin in your browser. Note: localStorage is scoped to the origin, not necessarily a single repository path.

Do not publish or share your API key in screenshots, issues, code, or messages.

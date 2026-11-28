# Security notes

- This is a browser-only static app. Everything in its HTML and JavaScript is public to site visitors.
- Never add provider secrets, private API keys, or privileged credentials to these files.
- The HTML Content Security Policy and `_headers` allow only the app's configured public data origins. Review and update both policies when adding an integration.
- Use HTTPS hosting. Keep host-level security headers enabled where available.
- The app stores user preferences locally in the browser. Do not enter sensitive or confidential project data into a public deployment unless you have assessed the data flow and added appropriate controls.
- For authenticated or billable inference, use a server-side service that enforces authentication, rate limits, budgets, and request validation.

Report suspected vulnerabilities privately to the repository maintainer; do not publish secrets or exploit details in a public issue.

# Notes for Claude

## Keep André's ticket agent up to date
After every meaningful change (content, rules, prices, flows, API):
1. Add a dated entry at the top of `CHANGELOG.md` in this repo, in plain language.
2. Post the same entry to `POST https://api.vaetestament.nl/v1/admin/changelog` with a Firebase **admin** ID token (`{ title, summary, areas }`). The worker stores it and pushes it to the ticket agent's webhook as `event: "changelog"`.
3. If you change facts the assistants use (fixed facts in `vaetestament-worker/src/handlers/faq.js` and `article-ask.js`, FAQ corpus, prices), the agent picks them up from `GET /v1/agent/knowledge` automatically; still mention them in the changelog.
Never expose client names, emails or files through the agent API.

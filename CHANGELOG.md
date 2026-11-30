# Changelog

Plain-language log of changes to VAEtestament (site, app and API). Newest first.

## 2026-11-30 (Search Console 404s)

- The two 404s in Search Console: https://vaetestament.nl/"> (a malformed link from outside our site) and http://vaetestament.nl/terms-and-conditions.html. The site now 301-redirects any address with stray quote/bracket characters at the end to the clean address, and the old terms URL on the Dutch domain to /algemene-voorwaarden.

## 2026-11-30

- Google Search Console reported 404s on vaetestament.nl. Sitemap (39 pages) and all internal links are fine; the 404s were four old article addresses. Added 301 redirects to the current articles (registreren stap-voor-stap, erfrecht, nieuwe VAE-wet 2026, wat gebeurt zonder testament).

## 2026-11-29 (later)

- Beneficiaries: only name, date of birth and relationship are needed; passport number, nationality and address are optional. The app now marks these as optional for every beneficiary and substitute (before: only beneficiary 1). Beneficiaries do not need to be informed and sign nothing. New FAQ + fixed fact.
- Executor: costs of settling the estate are paid from the estate before distribution (DIFC model will 7.1); a salary/fee cannot be included in a Property Will.

## 2026-11-29

**Help panel and tickets**
- Assistant labels each answer: known / partial / unknown. It no longer mentions WhatsApp itself and never guesses.
- Unknown, partial or "Nee, ik wil een persoonlijk antwoord" → holding message ("binnen 1 werkdag") + automatic ticket + email to support@ + webhook to the ticket agent.
- WhatsApp button only appears after an uncertain answer, a "Nee" click, or in the message form (no longer at the top of the panel).
- Admin panel: "Beantwoord" window with "Toevoegen aan kennisbank". Knowledge base is read by the assistant within ~5 minutes.
- Agent API: POST /v1/agent/tickets/answer (send an approved answer), GET /v1/agent/knowledge, GET /v1/agent/tickets (no names/emails), GET /v1/agent/changelog. Changelog entries are pushed to the webhook as event "changelog".

**Content and rules**
- Executor may be one of the two witnesses only if they inherit nothing (and are not the partner of a beneficiary). Witnesses may also not be a guardian or partner of a guardian.
- Witnesses need a passport (kept stricter than DIFC "passport or Emirates ID").
- Amending a will: AED 550 per will via the DIFC portal (official fee schedule; DIFC fees are VAT-exempt).
- Executor: costs of settling the estate are paid from the estate before distribution (DIFC model will, clause 7.1); a salary/fee cannot be put in a Property Will. Options: percentage as beneficiary, or agreement with the heirs.
- Refund policy: full refund within 14 days as long as the client has not logged in.

**Website (Dutch focus)**
- Homepage opens with the outcome: "Uw appartement in de VAE gaat straks naar wie ú kiest."
- André's intro video (40 sec, subtitles) in the hero: autoplay without sound when in view, "Tik voor geluid" restarts with sound.
- "Al klant? Log hier in" link on the homepage (login was hidden on phones).
- Smaller cookie banner on phones; mid-article free-call box; cookie-free counter for real views and key clicks.
- Stripe: iDEAL, Google Pay and Klarna active; payment pages say "Al klant? Betaal niet opnieuw".

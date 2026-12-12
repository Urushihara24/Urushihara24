# Vsevolod Samoylov · Manual QA Engineer

**Web · iOS & Android · REST API · PostgreSQL**

I test release candidates, reproduce defects on real devices, and trace failures across the UI, API, database, and logs. You get prioritized bug reports with reproduction steps, evidence, and a clear recommendation on what to fix before launch.

[Portfolio](https://vsevolodqa.ru/) · [Discuss a release on Telegram](https://t.me/vsevolod_qa)

![QA workflow: trace a failure from the UI through the API and data, then retest](assets/release-trace.gif)

## Selected commercial work

- **[Aeroflot · Web acceptance](https://github.com/Urushihara24/aeroflot-qa-case)** — Checked the ski resort landing page against Figma across 18 viewport sizes and documented seven distinct defects.
- **[PRTV.pro · SaaS regression](https://github.com/Urushihara24/prtv-pro-test-case)** — Completed 204 of 228 planned tests across web, mobile and Android TV. Documented 45 defects, including 10 integration defects.
- **[Offline messenger · iOS crash investigation](https://github.com/Urushihara24/ios-offline-messenger-qa-case)** — Reproduced a crash twice on a physical iPhone 13 and compared the two crash reports to isolate the failing screen.
- **[AI SaaS · End-to-end testing](https://github.com/Urushihara24/commercial-ai-saas-qa)** — Checked agent workflows, API integrations, and error states. The case includes anonymized QA artifacts.
- **[Mailshade · Chrome extension](https://github.com/Urushihara24/mailshade-qa-case)** — Exploratory testing with 19 findings and supporting evidence.

## Sample release decision

[ChatPlace · Test assignment](https://github.com/Urushihara24/chatplace-qa-test): The API returned `200 OK`, but the channel list was empty and paid onboarding could not continue. I documented the blocker, the affected checks, and why I recommended holding the release.

## How I can help

- **Release acceptance:** test against requirements or Figma and flag what blocks launch.
- **Regression and retesting:** verify fixes and check the flows most likely to break.
- **API and data:** validate responses, integration behavior, and data consistency with Postman and PostgreSQL.
- **Mobile:** check builds on physical iPhone and Android devices, and capture evidence with DevTools, Charles, Logcat, or logs.

Python complements my manual QA work: [API regression suite](https://github.com/Urushihara24/DummyJSON_Test) · [Exportum Bot](https://github.com/Urushihara24/Exportum_bot).

**Planning a release?** [Send the product link, target platforms, and release date](https://t.me/vsevolod_qa). I’ll suggest what to test first and estimate the effort.

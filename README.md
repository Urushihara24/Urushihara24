# Hey, I’m Vsevolod 👋

**Manual QA · Web · iOS & Android · REST API · PostgreSQL**

I like the bugs that make you follow the evidence from one layer to the next. A tap fails, the API tells one story, and the logs tell another. I test releases on real devices, follow those clues, and leave the team with a reproducible report and a clear fix-first list.

[Portfolio](https://vsevolodqa.ru/) · [Discuss a release on Telegram](https://t.me/vsevolod_qa)

<p align="center">
  <img src="https://github.com/user-attachments/assets/f3563df6-be53-4aba-ba97-0066c985e09e" width="500" alt="Pixel art: typing at a keyboard">
</p>

## A few projects I’ve tested

- **[Aeroflot · Web acceptance](https://github.com/Urushihara24/aeroflot-qa-case)** — Checked the ski resort landing page against Figma across 18 viewport sizes and documented seven distinct defects.
- **[PRTV.pro · SaaS regression](https://github.com/Urushihara24/prtv-pro-test-case)** — Completed 204 of 228 planned tests across web, mobile and Android TV. Documented 45 defects, including 10 integration defects.
- **[Offline messenger · iOS crash investigation](https://github.com/Urushihara24/ios-offline-messenger-qa-case)** — Reproduced a crash twice on a physical iPhone 13 and compared the two crash reports to isolate the failing screen.
- **[AI SaaS · End-to-end testing](https://github.com/Urushihara24/commercial-ai-saas-qa)** — Checked agent workflows, API integrations, and error states. The case includes anonymized QA artifacts.
- **[Mailshade · Chrome extension](https://github.com/Urushihara24/mailshade-qa-case)** — Exploratory testing with 19 findings and supporting evidence.

## Sample release decision

[ChatPlace · Test assignment](https://github.com/Urushihara24/chatplace-qa-test): The API returned `200 OK`, but the channel list was empty and paid onboarding could not continue. I documented the blocker, the affected checks, and why I recommended holding the release.

## Behind a bug report

![QA workflow: trace a failure from the UI through the API and data, then retest](assets/release-trace.gif)

## What I test

- **Release acceptance:** test against requirements or Figma and flag what blocks launch.
- **Regression and retesting:** verify fixes and check the flows most likely to break.
- **API and data:** validate responses, integration behavior, and data consistency with Postman and PostgreSQL.
- **Mobile:** check builds on physical iPhone and Android devices, and capture evidence with DevTools, Charles, Logcat, or logs.

Python complements my manual QA work: [API regression suite](https://github.com/Urushihara24/DummyJSON_Test) · [Exportum Bot](https://github.com/Urushihara24/Exportum_bot).

**Planning a release?** [Send the product link, target platforms, and release date](https://t.me/vsevolod_qa). I’ll suggest what to test first and estimate the effort.

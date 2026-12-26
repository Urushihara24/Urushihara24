<p align="center">
  <img src="https://github.com/user-attachments/assets/f3563df6-be53-4aba-ba97-0066c985e09e" width="360" alt="Pixel art: typing at a keyboard">
</p>

# Vsevolod Samoylov · Manual QA Engineer

**Web · iOS & Android · REST API · PostgreSQL**

I test products before release, trace failures from the UI through the API and data, and give developers the evidence they need to reproduce a bug. My reports make it clear what to fix before shipping and what can wait.

[Explore my portfolio](https://vsevolodqa.ru/) · [Discuss a release on Telegram](https://t.me/vsevolod_qa)

## Selected QA cases

| Case | What I checked and found |
| :--- | :--- |
| **[Супер Бокс · Вкусно — и точка](cases/superbox.md)** · VK Mini App | Checked QR and manual code entry on iOS and Android, prize eligibility and admin workflows. **483 checks** in the December 23 Mini App run. Verified fixes for prize lists and the audit log. |
| **[Aeroflot](https://github.com/Urushihara24/aeroflot-qa-case)** · Web acceptance | Compared a promo landing page with Figma at **18 viewport sizes** and reported **7 distinct defects**. |
| **[PRTV.pro](https://github.com/Urushihara24/prtv-pro-test-case)** · SaaS regression | **204 of 228** planned checks completed across web, mobile and Android TV. Documented **45 defects**, including **10 integration defects**. |
| **[Telaboro](https://github.com/Urushihara24/Telaboro-QA-Case-)** · Marketplace | Tested Android, the web admin panel and payment integration. Found a **release-blocking payment issue**: a successful payment flow could leave the transaction pending. |
| **[Offline messenger](https://github.com/Urushihara24/ios-offline-messenger-qa-case)** · iOS diagnostics | Reproduced a crash **twice on a physical iPhone 13** and matched the crash reports to the failing screen. |
| **[AI SaaS](https://github.com/Urushihara24/commercial-ai-saas-qa)** · End-to-end QA | Checked agent workflows, API integrations and error states. The public case includes anonymized QA artifacts. |
| **[Mailshade](https://github.com/Urushihara24/mailshade-qa-case)** · Chrome extension | Logged **19 findings** in exploratory testing, including a defect in a core feature. |

> **A sample release decision:** In my [ChatPlace test assignment](https://github.com/Urushihara24/chatplace-qa-test), the API returned `200 OK`, but paid onboarding still couldn't continue. I documented the blocker and the downstream checks it prevented, and recommended holding the release.

## How I work

<p align="center">
  <img src="assets/release-trace.gif" width="600" alt="QA workflow: follow a failure through UI, API and data, then retest">
</p>

- **Release acceptance:** test against requirements or Figma and flag what blocks launch.
- **Regression and retesting:** verify fixes and check the flows most likely to break.
- **API and data:** validate responses, integration behavior and data consistency with Postman and PostgreSQL.
- **Mobile:** test on physical iPhone and Android devices; investigate issues with Charles, Logcat or crash reports.

Python complements my manual QA work: [API regression suite](https://github.com/Urushihara24/DummyJSON_Test) · [Exportum Bot](https://github.com/Urushihara24/Exportum_bot).

**Planning a release?** [Send the product link, target platforms and release date](https://t.me/vsevolod_qa). I’ll suggest what to test first and estimate the effort.

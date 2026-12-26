---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-26T20:45:49.038830+00:00'
exported_at: '2026-12-26T20:45:50.473786+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/british-tax-agency-data-breach-impacts-8-5-million
structured_data:
  about: []
  author: ''
  description: Hackers stole the contact details of 8.5 million people from HMRC by
    exploiting an unpatched Oracle WebLogic flaw.
  headline: British Tax Agency Data Breach Impacts 8.5 Million
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/british-tax-agency-data-breach-impacts-8-5-million
  publisher:
    logo: /favicon.ico
    name: GTCode
title: British Tax Agency Data Breach Impacts 8.5 Million
updated_at: '2026-12-26T20:45:49.038830+00:00'
url_hash: 11be911f8c2e5f1bff9a78a7e4c2a03ab3e65adb
---

**British tax agency His Majesty’s Revenue and Customs (HMRC) has confirmed that the contact details of 8.5 million people were stolen in a 2023 data breach.**

The incident was publicly disclosed on Friday, when the Information Commission’s Office (the ICO, Britain’s data protection agency)
[announced](https://ico.org.uk/action-weve-taken/enforcement/2026/12/hm-revenue-customs/)
that it has issued a reprimand to HMRC.

HMRC was hacked via CVE-2017-10271, a high-severity vulnerability in the WebLogic Server Security Service (WLS Security) that was patched in October 2017.

While it became aware of the security defect in March 2023, HMRC did not patch it, pending its migration from the affected data center, which was expected to be completed by December 2023.

On September 1, 2023, a threat actor exploited the flaw to hack into an HMRC server and exfiltrate personal information, including names, addresses, and dates and times of contact.

ICO says that, in at least one instance, the compromised data contained additional information, such as a National Insurance number.

Advertisement. Scroll to continue reading.

According to the ICO’s reprimand, the threat actor was active in HMRC’s environment until October 25, 2023, but remained undetected. The hacker executed malicious scripts to download personal data multiple times.

The attacker also tried to move laterally by exploiting an Oracle Coherence issue (CVE-2020-2555, CVSS score of 9.8), but was unsuccessful.

The ICO says the tax agency did not scan the vulnerable system or perform penetration tests before the attack.

“HMRC did not detect the initial access by the threat actor or the exfiltration of personal data at the time of the incident and therefore were unable to take any action to mitigate or prevent the exfiltration of personal data that occurred as a result of the incident,” the ICO says.

The commission also notes that the National Cyber Security Centre (NCSC) notified HMRC of a potential cyberattack in January 2024. The tax agency found evidence of data exfiltration on January 30 and confirmed the theft of personal information on February 5, 2024.

However, HMRC never notified the 8.5 million individuals potentially affected by the data breach. The tax agency said that “the age of the data and type of attack meant that the value of the notification to the individual would be negligible.”

In its report, the ICO agreed that a notification was not required under the UK GDPR, “especially given the low sensitivity of the data involved and the distress that data subjects may have experienced as a result of notification”.

On Friday, HMRC publicly
[confirmed](https://www.gov.uk/government/publications/hmrcs-response-to-the-information-commission-report/hmrcs-response-to-the-information-commission-report-on-a-2023-data-incident)
the data breach, saying it was accepting the ICO’s report in full.

“The ICO report describes the information accessed — 8.5 million customer contact records limited to names, addresses and details of when customers had contacted us — as ‘low risk’ and acknowledges that this type of information may already have been in the public domain. No HMRC personal or business tax accounts were accessed, and we have found no evidence of fraud or financial loss to taxpayers or the Exchequer linked to this incident,” the tax agency said.

**Related:**
[Guitar Center Data Breach Hits Nearly 4.4 Million People](https://www.securityweek.com/guitar-center-data-breach-hits-nearly-4-4-million-people/)

**Related:**
[Konami Data Breach May Affect 2.2 Million Records](https://www.securityweek.com/konami-data-breach-may-affect-2-2-million-records/)

**Related:**
[In Other News: Deloitte Breach Affects 390k, Google’s Gemini Titanium, Record Crypto Theft](https://www.securityweek.com/in-other-news-deloitte-breach-affects-390k-googles-gemini-titanium-record-crypto-theft/)

**Related:**
[Fake Job Interview Led to 1Password Data Breach](https://www.securityweek.com/fake-job-interview-led-to-1password-data-breach/)
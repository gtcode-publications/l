---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-16T19:34:59.360833+00:00'
exported_at: '2026-12-16T19:35:00.907862+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/github-confirms-customer-data-stolen-in-may-cyberattack
structured_data:
  about: []
  author: ''
  description: GitHub has notified enterprise customers whose information was found
    in internal repositories stolen in a May supply chain attack.
  headline: GitHub Confirms Customer Data Stolen in May Cyberattack
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/github-confirms-customer-data-stolen-in-may-cyberattack
  publisher:
    logo: /favicon.ico
    name: GTCode
title: GitHub Confirms Customer Data Stolen in May Cyberattack
updated_at: '2026-12-16T19:34:59.360833+00:00'
url_hash: 5dc1455bd24a5c2ae0f3e1e13cb7f5993815352b
---

**GitHub on Thursday announced that it has notified enterprise customers whose information was compromised in a cyberattack that came to light in May.**

The Microsoft-owned company has completed its investigation and determined that hackers copied roughly 4,300 private internal repositories, approximately 500 more than
[initially reported](https://www.securityweek.com/github-confirms-hack-impacting-3800-internal-repositories/)
.

The
[TeamPCP](https://www.securityweek.com/topics/TeamPCP/)
hacking group claimed responsibility for the attack in May and offered to sell the stolen data for at least $50,000.

An external firm spent months examining the compromised repositories to establish the extent of customer data exposure.

GitHub said the repositories contained limited customer information, including records associated with managing, configuring, and supporting customer accounts. Some also contained individuals’ names and professional contact information.

The company has not disclosed how many customers were affected.

Advertisement. Scroll to continue reading.

“No data hosted within customer enterprises, organizations, or repositories was impacted,” GitHub explained.

The breach began on May 18, when an employee’s Nx Console extension for Visual Studio Code received a malicious automatic update in a supply chain attack.

The attacker used stolen credentials to obtain secrets through workflows in 11 repositories and download thousands of repositories. GitHub’s internal Slack workspace was also targeted.

GitHub temporarily suspended production deployments for roughly eight hours while replacing sensitive credentials. It also replaced a compromised GitHub Enterprise Server software update signing key in response to the incident.

A security review of the stolen code uncovered a limited number of vulnerabilities, which GitHub says have been addressed. According to the company, none were reachable or exposed externally.

[GitHub said](https://blog.github.com/security/update-on-the-may-2026-github-security-incident/)
it contained the incident on May 23. “Based on our review, we do not expect to identify additional impact,” the company noted.

GitHub is strengthening restrictions on employee software extensions, developing mechanisms to automatically disable suspicious access tokens, and improving protection for workflow audit records.

**Related**
:
[Avant Data Breach Impacts Close to 11 Million People](https://www.securityweek.com/avant-data-breach-impacts-close-to-11-million-people/)

**Related**
:
[Cobalt Strike Licenses Revoked After Mysterious Fortra Security Incident](https://www.securityweek.com/cobalt-strike-licenses-revoked-after-mysterious-fortra-security-incident/)

**Related**
:
[HashiCorp Restricts Software Releases Following Cyberattack](https://www.securityweek.com/hashicorp-restricts-software-releases-following-cyberattack/)

**Related**
:
[Microsoft Ships Out-of-Band Fix for Another Exploited IIS Flaw](https://www.securityweek.com/microsoft-ships-out-of-band-fix-for-another-exploited-iis-flaw/)
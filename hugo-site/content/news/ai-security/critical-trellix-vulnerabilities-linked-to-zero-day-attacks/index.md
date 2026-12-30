---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-30T17:34:53.291646+00:00'
exported_at: '2026-12-30T17:34:54.474073+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/critical-trellix-vulnerabilities-linked-to-zero-day-attacks
structured_data:
  about: []
  author: ''
  description: Trellix has confirmed zero-day attacks on HX customers, and ENISA lists
    three vulnerabilities in the endpoint security product as exploited.
  headline: Critical Trellix Vulnerabilities Linked to Zero-Day Attacks
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/critical-trellix-vulnerabilities-linked-to-zero-day-attacks
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Critical Trellix Vulnerabilities Linked to Zero-Day Attacks
updated_at: '2026-12-30T17:34:53.291646+00:00'
url_hash: 6dfc6ff82331058be9c2971583d21790191e9029
---

**The Canadian Centre for Cyber Security on Tuesday**
[**warned**](https://www.cyber.gc.ca/en/alerts-advisories/trellix-security-advisory-av26-1293)
**organizations about vulnerabilities affecting Trellix HX appliances, highlighting reports of in-the-wild exploitation.**

In an
[advisory](https://www.trellix.com/trust/security-update-for-trellix-hx-appliances/)
published on December 14, Trellix said it had released updates to address three vulnerabilities in HX, an endpoint security platform used to monitor endpoints for malicious activity and investigate security incidents.

The cybersecurity firm said it confirmed zero-day exploitation on December 5 following reports from a handful of customers. According to Trellix, the zero-day can be exploited remotely, without authentication, to take over HX appliances that are accessible from the internet.

Trellix released an initial patch on December 7, alerted customers, and began pushing automatic updates to appliances on December 12.

The three flaws, all rated critical, are described in their CVE records: CVE-2026-13403, a server-side request forgery (SSRF) flaw that enables unauthenticated remote command execution; CVE-2026-107105, an authentication bypass flaw that allows attackers to upload arbitrary files; and CVE-2026-107101, an authentication bypass flaw that can expose restricted information.

The wording in Trellix’s advisory suggests that only one of the security holes is a zero-day, but it does not specify which CVE it is.

Advertisement. Scroll to continue reading.

However, the Dutch National Cyber Security Centre (
[NCSC](https://advisories.ncsc.nl/2026/ncsc-2026-0568.html)
) indicated on December 15 that multiple vulnerabilities had been exploited.

The EU cybersecurity agency ENISA has
[added](https://euvd.enisa.europa.eu/enisa/EUVD-2026-155649)
[all](https://euvd.enisa.europa.eu/enisa/EUVD-2026-155651)
[three](https://euvd.enisa.europa.eu/enisa/EUVD-2026-155652)
Trellix HX flaws to its Known Exploited Vulnerabilities (KEV) catalog. The United States’ CISA has not yet added any of the weaknesses to its KEV list.

*SecurityWeek*
has reached out to Trellix for clarifications, including on whether attackers combined the flaws and whether all three were exploited as zero-days.

Trellix has not revealed who is behind the attacks, what the hackers’ goal was, or exactly how many customers have been affected.

The company has released patches and additional updates to help find and remove malicious code. IoCs are being shared with customers on request.

Separately, Trellix has
[patched](https://www.trellix.com/trust/security-update-for-trellix-_x-appliances/)
two unspecified vulnerabilities affecting its NX, EX, FX, AX, VX, and CMS appliances. The company discovered these flaws during routine testing and is unaware of any in-the-wild exploitation.

Trellix disclosed in May that hackers had
[breached](https://www.securityweek.com/trellix-source-code-repository-breached/)
part of its source code repository. There is currently no evidence linking that incident to the HX attacks.

**Related**
:
[Apple Resolves iOS Zero-Day Linked to Highly Targeted Attack](https://www.securityweek.com/apple-resolves-ios-zero-day-linked-to-highly-targeted-attack/)

**Related**
:
[Ivanti Halts ITSM Cloud in Response to AI-Assisted Cyberattack](https://www.securityweek.com/ivanti-halts-itsm-cloud-in-response-to-ai-assisted-cyberattack/)

**Related**
:
[Max-Severity Vulnerabilities Patched in Apache Traffic Server](https://www.securityweek.com/max-severity-vulnerabilities-patched-in-apache-traffic-server/)
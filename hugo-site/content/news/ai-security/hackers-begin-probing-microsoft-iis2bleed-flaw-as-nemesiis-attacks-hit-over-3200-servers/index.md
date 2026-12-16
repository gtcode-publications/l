---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-16T06:21:27.540557+00:00'
exported_at: '2026-12-16T06:21:28.375845+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html
structured_data:
  about: []
  author: ''
  description: Attackers are probing Microsoft’s patched IIS2Bleed flaw, which could
    expose sensitive server memory and enable RCE under certain IIS configurations.
  headline: Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit
    Over 3,200 Servers
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Hackers Begin Probing Microsoft IIS2Bleed Flaw as NemesIIS Attacks Hit Over
  3,200 Servers
updated_at: '2026-12-16T06:21:27.540557+00:00'
url_hash: 84420e3b9d5b88c6fbf69ea5f42b16c4da5ce5c1
---

**

Ravie Lakshmanan
**

Dec 11, 2026

Vulnerability / Windows Security

Threat actors have been observed probing for a newly patched Microsoft HTTP.sys vulnerability called
**IIS2Bleed**
, according to
[Previdian](https://previdian.com/CVE-2026-145705)
.

The threat intelligence firm said it detected activity targeting
**[CVE-2026-145705](https://thehackernews.com/2026/12/iis2bleed-researchers-turn-75-rated.html)**
(CVSS score: 7.5) against its decoy honeypots.

The vulnerability is a high-severity out-of-bounds read in the Windows HTTP.sys driver that could be exploited to leak the contents of web.config, including its machineKey, which an attacker can use to run commands on the server. It was
[patched](https://thehackernews.com/2026/12/microsoft-patches-record-1329-security.html)
by Microsoft as part of its December 2026 Patch Tuesday updates.

As of writing, Previdian has recorded 61 exploitation attempts from seven unique IP addresses located in China, Germany, Finland, India, South Korea, Switzerland, and the U.S.

"The requests are consistent with scanning for the vulnerability, which can expose sensitive server memory to unauthenticated attackers," Ryan Dewhurst said in a statement shared with The Hacker News. "Under certain IIS configurations, the disclosure of cryptographic secrets could also lead to remote code execution."

"While we haven't confirmed successful exploitation, we're now seeing evidence of real-world interest in the vulnerability."

It's worth noting that while IIS2Bleed can be weaponized to leak the machineKey that ASP.NET uses to protect ViewState and requires no credentials, the vulnerability hinges on a
[few preconditions](https://iis2bleed.com/)
that may limit its exploitation potential -

* HTTP/2 or HTTP/3 must be enabled (HTTP/2 is the default for HTTPS sites on IIS 10)
* web.config has an
  [8.3 short name](https://techcommunity.microsoft.com/blog/iis-support-blog/iis-short-name-enumeration/3951320)
* ASP.NET does not handle every request (i.e., runAllManagedModulesForAllRequests is not true)
* web.config holds an explicit machineKey

"Keys that ASP.NET generates automatically are stored outside web.config," Broadcom-owned Symantec
[said](https://www.security.com/threat-intelligence/nemesiis-iis2bleed-iis-vulnerabilities)
. "ASP.NET Core sites are outside the web.config route."

In light of probing attempts targeting the flaw, organizations are advised to prioritize applying Microsoft's December Windows security updates, specifically on internet-facing IIS servers.

The development comes as two other security flaws impacting ASP.NET (
[CVE-2026-142748](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html)
aka NemesIIS, CVSS score: 9.8) and IIS (
[CVE-2026-105519](https://thehackernews.com/2026/12/microsoft-releases-emergency-patch-for.html)
, CVSS score: 8.1) have come under active exploitation in the wild, with the former registering
[nearly 24,000 exploitation attempts](https://previdian.com/CVE-2026-142748)
so far.

"The exploitation activity [targeting CVE-2026-142748] started on December 9," Huntress
[said](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet)
. "As of December 10 at 21:16 UTC, we have seen 3,247 servers (in about 2,945 organizations under 1,656 partners) impacted by NemesIIS exploitation."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-15T23:36:43.333001+00:00'
exported_at: '2026-12-15T23:36:44.171872+00:00'
feed: https://isc.sans.edu/rssfeed.xml
language: en
source_url: https://isc.sans.edu/diary/rss/33592
structured_data:
  about: []
  author: ''
  description: 'NemesIIS - patch your Microsoft IIS servers immediately, Author: Bojan
    Zdrnja'
  headline: NemesIIS - patch your Microsoft IIS servers immediately, (Wed, Dec 9th)
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://isc.sans.edu/diary/rss/33592
  publisher:
    logo: /favicon.ico
    name: GTCode
title: NemesIIS - patch your Microsoft IIS servers immediately, (Wed, Dec 9th)
updated_at: '2026-12-15T23:36:43.333001+00:00'
url_hash: f968ecd8c70f6289434ecbd2968c171752106084
---

EDIT: since the full RCE exploit is out, and this can be easily made wormable, we are raising
[Infocon](https://isc.sans.edu/infocon.html)
to
**YELLOW**
.

While we have been flooded with various security vulnerabilities in last few weeks (or is it months?), there was one vulnerability patched yesterday which definitely needs your attention!

The vulnerability is NemesIIS (CVE-2026-142748), which is a Pre-Authentication Remote Code Execution (RCE) vulnerability in the ASP.NET runtime compilation pipeline on Microsoft IIS.

Microsoft released the patch in the December’s bundle (yesterday!) and what needs to be stressed out is that
**\*EVERY\***
Microsoft IIS server that runs ASP.NET on .NET framework without these patches is vulnerable.

The only case you are not vulnerable is if you installed the patch, or if you are running ASP.NET Core and .NET 5 or later.

A Proof of Concept exploit has been published, and a real code execution exploit can be easily achieved (and they are already floating around), here’s a screenshot of a compromised Microsoft IIS server in a real-world setup by my colleague Danko:

![](https://isc.sans.edu/diaryimages/images/image(5).png)

While this is running as a defaultapppool account, escalation to SYSTEM is trivial because (as you can see on this screenshot), the account has by default the SeImpersonatePrivilege privilege. In other words – if your IIS server is accessible, and not patched, getting SYSTEM on it is trivial.

We’ve seen a lot of vulnerabilities posted recently where real world exploitation was questionable or difficult (or required you to send gigabytes of traffic). This one is easy, comes in one request and extremely dangerous.
**PATCH PATCH PATCH**

Oh yes - I almost forgot.
If your server is publicly exposed, and you didn't patch I also suggest that you change your MachineKey.
The reason is that an attacker could have dumped your MachineKey and use to to achieve RCE through deserialization (which is there "as a feature") even after you patch!

-- Bojan

[@bojanz](https://x.com/bojanz)

[INFIGO IS](https://www.infigo.is)
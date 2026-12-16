---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-16T06:10:33.613642+00:00'
exported_at: '2026-12-16T06:10:41.481902+00:00'
feed: https://isc.sans.edu/rssfeed.xml
language: en
source_url: https://isc.sans.edu/diary/rss/33604
structured_data:
  about: []
  author: ''
  description: 'The Best Gift You Can Give This Holiday Season: A Secure Network,
    Author: Yee Ching Tok'
  headline: 'The Best Gift You Can Give This Holiday Season: A Secure Network, (Thu,
    Dec 10th)'
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://isc.sans.edu/diary/rss/33604
  publisher:
    logo: /favicon.ico
    name: GTCode
title: 'The Best Gift You Can Give This Holiday Season: A Secure Network, (Thu, Dec
  10th)'
updated_at: '2026-12-16T06:10:33.613642+00:00'
url_hash: cb3dae09b941ca0efa69881252b5b66d1511e504
---

Back in January 2025, I wrote a diary about a 12-year-old Netgear router vulnerability being actively exploited in the wild to install a Monero cryptocurrency miner [1]. The vulnerability was first disclosed in May 2013, but its CVE entry (CVE-2024-12847, CVSS 3.1 score 9.8) was formally assigned only on 10 January 2025. I wrapped up that diary by reminding everyone to take a moment to ensure their routers are up to date.

A year has passed. The holiday season is back, and so is the question that motivated that diary: are we actually patching the devices that sit at the front door of our home networks? Today's diary revisits matters we may forget amid our busy schedules and serves as a gentle reminder that the most effective defenses are often the least expensive. Surprising (or not surprisingly),
**Figure 1**
shows that CVE-2024-12847 remains as relevant as ever, even in 2026.

![](https://isc.sans.edu/diaryimages/images/Dec_2026_1_1.png)

**Figure 1:**
A Snippet of Web Honeypots Logs URL Search Associated with CVE-2024-12847

I did some brief research about cybersecurity issues regarding routers in 2025 and 2026. In November 2025, security researchers published their findings on Operation WrtHug, a campaign that compromised roughly 50,000 end-of-life ASUS WRT routers, primarily in Taiwan, the United States and Russia [2, 3]. Operation WrtHug chained six known vulnerabilities, the CVE-2023-41345 to -41348 command injection flaws, CVE-2024-12912 and CVE-2025-2492, via the ASUS AiCloud service [2, 4]. A majority of the affected devices were discontinued models running outdated firmware. The adversaries were harvesting devices whose owners had never applied patches available for two to three years. Operation WrtHug is a reminder that "basics" is not synonymous with "outdated advice". Patching, disabling unused remote management features, and retiring end-of-life hardware remain the controls that thwart most router exploitation attempts in the wild.

With that context in mind, here is the checklist I will be working through when I visit relatives' homes this festive season, which readers can consider adapting. It requires some free time and the device owner's consent. It shouldn't have any monetary impact, except for a replacement device if we discover hardware that can no longer be patched.

1. **Document the device.**
   Identify the router model and current firmware version (usually on the administration page or the device label). Photograph the label and the status page. If relatives are nervous about someone "messing with their internet", the photos provide a record of the original state.
2. **Check firmware updates first.**
   The administrator interface of most consumer routers includes a firmware update or router health check function. Enable automatic firmware updates where supported.
3. **Determine whether the device is end-of-life.**
   Check the vendor's support page for the model. If firmware development has ended and the installed version predates the last supported release, update to that final version and set expectations honestly with the relative: an EOL border router is a countdown, and budgeting for a replacement, even a modest one, eventually becomes the next best answer. Alternatively, you now know what to gift them this season.
4. **Turn off what is not needed.**
   When it comes to managing networks remotely or through WAN, features like cloud access services (think AiCloud and similar services) and UPnP can come into play. However, it's important to note that many households don't actually depend on UPnP. A key vulnerability for Operation WrtHug arose from a cloud-facing convenience feature. [2, 5].
5. **Replace default or ancient administrator credentials**
   , and use a passphrase that is not shared with the Wi-Fi password.
6. **Verify from the outside, if you can.**
   With the household's consent, a quick check using a phone hotspot (outside the home network) to confirm that the router's administration interface or unexpected ports are not reachable from the internet is a five-minute sanity check. Exercise care and be precise about what you scan: with permission, and only the household's own public IP address.
7. **Wi-Fi hygiene.**
   WPA3 or WPA2 with a strong passphrase, and a guest network for any smart home devices.
8. **A further triage.**
   If your relative permits: operating system updates on the family computers and phones, confirmation that a backup exists (ideally one copy offline), and multi-factor authentication on the important accounts (e.g., e-mails and any applications they often use).

A few more suggestions: Explain changes in simple terms so that it's easy to understand. Also, never take over someone else's devices without their permission. The aim is to empower them so they know how to update their router firmware on their own, not to create a situation where they feel uncomfortable saying no to you.

Twenty years into the "patch your systems" era, campaigns like Operation WrtHug demonstrate that most compromises do not require exotic techniques. They require a device nobody remembered to maintain. The holiday season offers us an opportunity to improve the lives of our loved ones, and it doesn't even have to cost you much beyond some time well spent. Additionally, the positive effects will continue long after the decorations come down.


**References**
:

[1]
&lt;https://isc.sans.edu/diary/31592&gt;

[2]
&lt;https://www.bleepingcomputer.com/news/security/new-wrthug-campaign-hijacks-thousands-of-end-of-life-asus-routers&gt;

[3]
&lt;https://www.securityweek.com/over-50000-asus-routers-hacked-in-operation-wrthug&gt;

[4]
&lt;https://www.thaicert.or.th/en/2025/11/21/operation-wrthug-targets-over-50000-asus-routers-to-build-a-global-botnet&gt;

[5]
&lt;https://isc.sans.edu/diary/Whats+the+deal+with+these+router+vulnerabilities/29288&gt;

-----------

Yee Ching Tok, Ph.D., ISC Handler

[Personal Site](https://poppopretn.com)

[Mastodon](https://infosec.exchange/@poppopretn)

[Twitter](https://twitter.com/poppopretn)
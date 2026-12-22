---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-22T00:56:34.496679+00:00'
exported_at: '2026-12-22T00:56:35.193809+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/new-randreaper-uefi-wiper-targets.html
structured_data:
  about: []
  author: ''
  description: Iran-aligned hackers targeted an Israeli defense-linked firm with RandReaper,
    a Rust-based UEFI wiper designed to render systems inoperable.
  headline: New RandReaper UEFI Wiper Targets Israeli Defense-Linked Firm to Destroy
    Disk Data
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/new-randreaper-uefi-wiper-targets.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: New RandReaper UEFI Wiper Targets Israeli Defense-Linked Firm to Destroy Disk
  Data
updated_at: '2026-12-22T00:56:34.496679+00:00'
url_hash: c8ae27052736d6ae5439f99cb960a86235c969dc
---

**

Ravie Lakshmanan
**

Dec 16, 2026

Cyber Warfare / Threat Intelligence

A newly identified Iran-aligned threat group has been observed targeting an Israeli company with military ties using a Rust-based Unified Extensible Firmware Interface (UEFI) wiper called
**RandReaper**
with an aim to render systems inoperable.

According to ESET, the target of the attack was an Israeli construction and device manufacturing company with connections to the defense industry. The incident took place in late March 2026. The Slovak cybersecurity company is tracking the activity under the name
**[Rusty Boots](https://thehackernews.com/2026/06/threatsday-bulletin-ai-agents-gone.html#iran-linked-israel-attacks)**
.

"While we could not attribute this activity to any known APT group and despite the fact that we do not typically see Iran-aligned groups targeting pre-OS boot stages, the form and function of the wiper and targeting do align with the malware development capabilities of Iran-aligned groups," ESET researcher Martin Smolár
[said](https://www.eset.com/blog/en/research/randreaper-uefi-wiper-targets-israeli-company/)
in a report shared with The Hacker News.

"Moreover, the imagery and word choice in the Hebrew messages left for the victims suggest that the operation might have been motivated, at least in part, by ideological hostility rather than a sole objective of causing disruption."

The exact initial access vector used to deliver the wiper is unclear, and it's also unknown how the malware was executed on the host, as it's not signed and would be blocked by UEFI Secure Boot, a mechanism that should be enabled by default on systems shipped with Windows 10 or Windows 11.

There are no signs of potential exploitation that would enable the attackers to circumvent the UEFI Secure Boot feature on the compromised systems.

That having said, the end goal of the malware is straightforward in that it rewrites all block devices on the system with random data generated using the
[RDRAND](https://en.wikipedia.org/wiki/RDRAND)
CPU instruction. If the CPU does not support the instruction, the malware does not wipe the data.

The wiper is delivered alongside a Rust installer, whose main purpose is to determine the firmware type (UEFI or legacy BIOS) and then deploy the final wiper component. On legacy BIOS machines, it attempts to rewrite the physical disk accessed through "\\.\PhysicalDrive0" with zeros and rewrites the Master Boot Record (MBR) with code that causes the device to display the following message after reboot:

```
Unfortunately, we have destroyed your system. You cannot do anything unless reinstalling your system!
```

On UEFI systems, the RandReaper binary embedded within the installer is deployed on the host. Regardless of whether the wiper is successfully deployed, the installer drops an image and sets it as a desktop wallpaper. The image contains Hebrew text that translates to "We do not intend to kill you. Entry to the place is forbidden until further notice."

"RandReaper shows that targeting the UEFI boot process does not necessarily require an advanced threat actor or tooling," Smolár said. "Its implementation flaws and the fact that the Rusty Boots operators did not even test the installer properly point to a relatively unsophisticated operation, yet one that might still have achieved its destructive objective under the right circumstances."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
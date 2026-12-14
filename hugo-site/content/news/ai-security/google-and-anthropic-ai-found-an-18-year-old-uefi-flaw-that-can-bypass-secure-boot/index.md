---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-14T00:35:31.545418+00:00'
exported_at: '2026-12-14T00:35:33.588652+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html
structured_data:
  about: []
  author: ''
  description: Google and Anthropic say AI models independently found an 18-year-old
    critical UEFI flaw as firmware updates continue to roll out.
  headline: Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass
    Secure Boot
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/google-and-anthropic-ai-found-18-year.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Google and Anthropic AI Found an 18-Year-Old UEFI Flaw That Can Bypass Secure
  Boot
updated_at: '2026-12-14T00:35:31.545418+00:00'
url_hash: c91957f1152d9adb234c80e993f44c8d37b2c8c6
---

AI models at
**Google**
and
**Anthropic**
independently found a critical flaw in EDK II's network-boot code months before its October disclosure, the two companies said in accounts published last week and on Monday.

The 18-year-old bug, tracked as
**CVE-2026-97631**
, allows an attacker who can reach a machine over the network while it boots to run code on it before the operating system loads. In lab testing, Google's researchers used it to boot a machine past
**Secure Boot**
.

The code fix already exists. What is still arriving, model by model, is the vendor firmware that carries that fix onto servers.

**EDK II**
is open-source code that most hardware makers use to build their UEFI firmware, the software that runs first when a computer switches on. The flaw lies in its PXE driver, which allows a machine to load its operating system over the network rather than from a local disk, a routine step when companies set up or reimage servers in bulk.

An attacker needs no password, but must reach the machine during the short window while it is network-booting, using oversized error messages that overflow a fixed memory buffer. A crash that stops the machine from booting is the guaranteed result. Running code also requires knowing the target's firmware build.

TianoCore, the open-source project that maintains EDK II, published its advisory on October 22 and rated the flaw 9.5 out of 10. The Hacker News covered
[the October disclosure](https://thehackernews.com/2026/10/critical-16-year-old-uefi-flaw-can-run.html)
at the time.

That earlier coverage called the bug 16 years old, dating it to the November 2010 code that carried it into the IPv6 path. The two companies trace the broken-length calculation further back to April 2008, which is the basis for the 18-year figure.

The same networking package was also the home of the
[PixieFail flaws](https://thehackernews.com/2024/01/pixiefail-uefi-flaws-expose-millions-of.html)
, nine bugs disclosed in its IPv6 code in January 2024.

The two discoveries ran on different tooling and proved different things. Google's firmware security team found the bug in May with a review pipeline built on its Gemini models, one that cross-checks candidate findings, filters duplicates, and tests reachability before an engineer sees them, the company wrote in a
[technical analysis](https://security.googlecloudcommunity.com/community-blog-42/pxecute-cve-2026-97631-eighteen-years-in-plain-sight-and-the-new-reality-of-firmware-embargoes-8595)
last week.

The team then built a proof of concept. A small piece of attack code repaired the corrupted memory so the machine would not crash, then patched the firmware's signature checks.

"With Secure Boot still enabled, the firmware booted an unsigned OS image without complaint," staff engineer Dan Holmes-Mitra wrote.

Anthropic said in a
[research writeup](https://www.anthropic.com/research/server-firmware-vulnerability)
on Monday that an unreleased internal research model, which it presents as Claude, found the same flaw in early September. The model worked from the code alone, without crash dumps or test tooling to point the way. It also produced a fix, unit tests, backported patches, and detection rules, which the company's researchers verified before the fix went to the maintainers.

The flaw also sat in code nobody owned. NetworkPkg, the EDK II package that holds the PXE driver, has had no designated maintainer since mid-2023, the writeup says, and in February TianoCore ranked it as its highest-priority unmaintained package.

Neither result covers every server. The bypass targeted vulnerable firmware in one lab, and whether code execution works on a given machine depends on its firmware build.

### Where the Fixes Stand

The code fix was merged into EDK II on October 15 and shipped in the project's stable release last week. The project's own
[security advisory](https://github.com/tianocore/edk2/security/advisories/GHSA-99cj-7hg9-mp4m)
, however, still listed the patched version as "Not patched currently today," and the
[stable release](https://github.com/tianocore/edk2/releases/tag/edk2-stable202611)
notes do not mention the bug.

A fixed source tree does not fix a server. Hardware makers build, test, and sign firmware for each model separately, and operators then have to install it.

| Vendor or project | Status |
| --- | --- |
| HPE | Fixed BIOS builds dated November 11 to 13 for ProLiant Gen10 through Gen12, Synergy, Apollo, and Alletra models, per its [security bulletin](https://support.hpe.com/hpesc/public/docDisplay?docId=hpesbhf05190en_us&amp;docLocale=en_US) . |
| Supermicro | Fixed BIOS versions listed per model across Intel, AMD, and Ampere lines in its [BIOS advisory](https://www.supermicro.com/en/support/security_BIOS_Oct_2026) . Many older boards get firmware only `By request` . |
| Microsoft Project Mu | Included the fix in its release branches, with tagged builds on October 26. |
| AMD | Rates its [vendor bulletin](https://www.amd.com/en/resources/product-security/bulletin/amd-sb-7081.html) Medium, lists the CVE as non-AMD code, and points customers to their hardware maker for BIOS updates. |
| Red Hat | Rates the flaw Critical. Systems that boot from local disk, and systems already running, are not exposed through this path, its [CVE page](https://access.redhat.com/security/cve/cve-2026-97631) says. |
| Debian | Fixed in the development branch. Stable releases still ship vulnerable packages, per its [security tracker](https://security-tracker.debian.org/tracker/CVE-2026-97631) . |
| Ubuntu | Every release still marked `Needs evaluation` in its [CVE record](https://ubuntu.com/security/CVE-2026-97631) . |
| Amazon Linux | Version 2 fixed on October 30. Amazon Linux 2023 is not affected, per its [CVE tracker](https://explore.alas.aws.amazon.com/CVE-2026-97631.html) . |

Updating one of these operating-system packages does not update the BIOS of a physical server.

When a machine's firmware is not yet updated, the available steps are to turn off PXE where it is not needed, keep provisioning networks isolated, and filter oversized ICMP error messages directed to them. Holmes-Mitra recommends such filters but warns that blocking all ICMP breaks Path MTU Discovery.

Anthropic estimates, based on past UEFI disclosures, that a critical firmware fix has taken 6 to 12 months or more to reach deployed machines, and it expects this one to take months as well. The danger, the writeup warns, is that "an exploit may be ready long before the update reaches deployed machines."

A third team, a major silicon vendor that has not been named, also found the flaw independently between May and September, Holmes-Mitra wrote. His account presents that as a sign of how easily well-resourced teams can find the same flaw.

This one did not stay secret. A coordinated disclosure had been planned for January 2027, The Hacker News reported in October, but on September 28 a contributor opened a public pull request describing the flaw and its fix instead of using the project's private process.

The maintainer who published the advisory later wrote in the
[patch review](https://github.com/tianocore/edk2/pull/13302)
that the embargo was "violated due to a mistake" that put the fix in the open.

The project is now weighing a faster track for bugs found by AI. An open
[policy proposal](https://github.com/tianocore/tianocore-wiki.github.io/pull/47)
, approved by eight reviewers but not yet merged, argues that secrecy adds little when a finding can be cheaply rediscovered. Its author, a project maintainer, wrote that a publicly available Claude model reproduced nearly every active security report for two code libraries for $3.96 in under ten minutes.

Kevin Davis of firmware vendor Insyde pushed back in the same discussion, writing that past project talks had settled on embargoes and that the existing 60-day window "already seems more aggressive than we've met in the past."

The disclosure itself ran through Akrites, a coordination body whose
[June launch](https://thehackernews.com/2026/06/weekly-recap-linux-kernel-flaws-ai.html)
by the Linux Foundation brought together the two companies, Microsoft, and others to coordinate fixes and disclosure for the open-source code that everyone ships.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
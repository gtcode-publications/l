---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-16T06:10:40.038360+00:00'
exported_at: '2026-12-16T06:10:41.472617+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/china-linked-hackers-use-nepal-tibet.html
structured_data:
  about: []
  author: ''
  description: StormBamboo sent flood-themed phishing emails to more than 200 targets,
    mostly Tibetan and Nepalese organizations, to deliver Sliver.
  headline: China-Linked Hackers Use Nepal-Tibet Flood Lures in Sliver Phishing Campaign
    Targeting Over 200
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/china-linked-hackers-use-nepal-tibet.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: China-Linked Hackers Use Nepal-Tibet Flood Lures in Sliver Phishing Campaign
  Targeting Over 200
updated_at: '2026-12-16T06:10:40.038360+00:00'
url_hash: 56a924eb7a65c88e33e1ce330e4c8f9a46d4987e
---

A China-nexus threat actor has been observed leveraging lures related to the August 2026 Nepal-Tibet floods to target  Tibetan organizations with an aim to deliver the
[Sliver](https://thehackernews.com/2023/01/threat-actors-turn-to-sliver-as-open.html)
implant.

The targeted spear-phishing campaigns have been attributed to a cyber espionage group that Volexity
[tracks](https://www.volexity.com/blog/2026/12/10/stormbamboo-exploits-a-disaster-in-nepal-for-targeted-spear-phishing/)
as
**[StormBamboo](https://thehackernews.com/2024/08/china-linked-hackers-compromise-isp-to.html)**
(formerly StormCloud), which
[overlaps with clusters](https://thehackernews.com/2025/12/china-linked-evasive-panda-ran-dns.html)
known as Bronze Highland, Daggerfly, and Evasive Panda.

Although it was
[first publicly documented](https://vb2020.vblocalhost.com/conference/presentations/a-new-chinese-apt-evasive-panda-group-targets-india-and-hong-kong-using-a-new-variant-of-mgbot-malware/)
in 2020, the threat actor is assessed to be operational since at least 2012, specifically focusing on individuals, government, and NGO entities in Asia, and Africa, including China, Tibet, Hong Kong, Macao, Myanmar, the Philippines, Taiwan, Vietnam, India, and Malaysia.

In one of the campaigns, StormBamboo is said to have sent the emails from a compromised email account belonging to the Bagmati Provincial Government in Nepal in an attempt to make the messages more convincing. In addition, the emails contained links to malicious files hosted on legitimate Indian websites also compromised by the attackers.

Some of the
[websites](https://github.com/volexity/threat-intel/blob/main/2026/2026-12-10%20StormBamboo/iocs.csv)
appearing in the phishing emails are listed below -

* Department of Consumer Affairs (doca.gov[.]in)
* National Institute of Rural Development (nird.gov[.]in)
* All India Institute of Medical Sciences, Raipur (www.aiimsraipur.edu[.]in)
* BSNL Bharat Oorja (oorja.bsnl[.]in)
* Visakhapatnam City Police (vizagcitypolice.gov[.]in), which is currently offline and has been
  [replaced by a new version](https://thecoastaltimes.in/dgp-launches-visakhapatnam-city-police-website-to-expand-citizen-services/)
  of the city portal as of May 2026
* Office of the Accountant General for Andhra Pradesh and Telangana (agaeapts.gov[.]in), which is no longer active
* Jaze Networks (jazenetworks[.]com)

"One week after the Nepal-Tibet floods on August 26, 2026, StormBamboo sent emails to Tibetan organizations urgently requesting help verifying casualties and missing persons," Volexity researchers Charlie Gardner and Paul Rascagneres said.

"StormBamboo sent these emails to more than 200 targets, primarily Tibetan and Nepalese organizations, but also international entities."

The email messages have been found to contain a link to a TAR.GZ archive ("Information%20on%20the%20deceased.tar.gz") hosted on "hr.aiimsraipur.edu[.]in," with the domain used in other phishing campaigns to distribute malware since at least March 27, 2026.

The archive, for its part, contains a ZIP archive that, once extracted, launches a DLL-based dropper and loader called HEADACHE (aka Roxwrapper), which then downloads the Sliver implant from "blog.tibetanmonasteries[.]com" and executes it on the compromised host. The backdoor uses the same domain for its command-and-control (C2).

The use of Roxwrapper has been
[previously attributed](https://thehackernews.com/2023/05/chinese-hacker-group-earth-longzhi.html)
to another China-linked threat group called Earth Longzhi, which is a sub-cluster under the APT41 (aka Winnti) umbrella. This tooling overlap has raised the possibility that the dropper is being shared by multiple Chinese operators, a practice commonly observed among hacking crews aligned with China.

It's suspected that the threat actor deliberately distributed HEADACHE in a ZIP file contained within a TAR.GZ archive as Windows strips the Mark of the Web metadata (
[MoTW](https://en.wikipedia.org/wiki/Mark_of_the_Web)
) metadata from files when they are unpacked using Windows Explorer, thereby preventing
[Microsoft Defender SmartScreen](https://learn.microsoft.com/en-us/windows/security/operating-system-security/virus-and-threat-protection/microsoft-defender-smartscreen/)
from warning the user before running the malicious payload.

Between March 26 and September 2, StormBamboo has been observed conducting no less than five phishing campaigns that employ HEADACHE to deliver Sliver, using compromised Indian government infrastructure and Taiwanese government email accounts.

In one case, the attackers leveraged a Microsoft Word attachment impersonating a CV of a Taiwanese individual employed at the Taipei City Hospital instead of embedding a malicious URL.

"Embedded in this document is a 1.74MB OLE object named oleObject1.bin," Volexity said. "If the victim clicks on the object in the document, the OLE object extracts Application Form.zip from the document. This step writes the HEADACHE loader to disk and executes it."

Some of the other attack vectors used by StormBamboo in its 2026 campaigns are as follows -

* **June 2026**
  - A fake VPN website ("lantern.it[.]com") to distribute Shell, a Go-based backdoor shared by Chinese hacking groups, along with the legitimate Lantern VPN and Bitdefender GravityZone software, via DLL sideloading.
* **July 2026**
  - The strategic web compromise of a Tibetan news website to fingerprint visitors and deliver
  [VShell](https://www.trellix.com/blogs/research/the-silent-fileless-threat-of-vshell/)
  and NIMPLANT through two malicious files, video.zip and Dilemma.rar, respectively.
  + Video.zip, which contains a DLL sideloading pair (a renamed version of "MpDlpService.exe" and "mpclient.dll") that's used to launch
    [VShell](https://www.nviso.eu/blog/nviso-analyzes-vshell-post-exploitation-tool)
  + Dilemma.rar, which also contains a DLL sideloading pair (a legitimate NVIDIA binary and "libcef.dll") that's used to launch a Rust variant of
    [NIMPLANT](https://github.com/chvancooten/nimplant)
    , an open-source C2 implant.

"The legitimate Lantern VPN installer was likely included in this infection chain to allay the victim's suspicions," Volexity said. "However, the presence of the GravityZone agent is less easily explained. Volexity assesses with low confidence that including this file was a mistake by the threat actor, potentially as the result of previous operations using GravityZone as a sideloading target."

Some of the tools in StormBamboo's arsenal are listed below -

* **DARKDROP**
  , a Linux backdoor
* **DROIDMAIN**
  , an Android information theft malware
* **FORKSET**
  , a Windows loader malware
* **[MACMA](https://thehackernews.com/2024/08/china-linked-hackers-compromise-isp-to.html)**
  (aka kAgent and Gimmick), a macOS backdoor
* **[Nightdoor](https://thehackernews.com/2024/03/chinese-state-hackers-target-tibetans.html)**
  (aka NetMM and Suzafk), a Windows and Android backdoor
* **[POCOSTICK](https://thehackernews.com/2024/07/chinese-hackers-target-taiwan-and-us.html)**
  (aka MGBot), a Windows backdoor
* **PROTOSTAR**
  , a Windows backdoor written in Rust
* **[SManager](https://thehackernews.com/2026/12/hackers-target-russia-and-belarus-with.html)**
  (aka DOWNTOWN, CoughingDown Core Module, and PhantomNet), a Windows backdoor
* **WACLOADER**
  , a loader for MACMA and PROTOSTAR
* **WACRELAY**
  , a passive/active Windows backdoor with network relay capabilities

Volexity has assessed with medium confidence that StormBamboo is part of a larger organization that contains multiple, distinct working groups, resulting in consistent yet distinct tradecraft and intrusion sets.

"StormBamboo aims to run a consistently high number of phishing campaigns at once while dedicating extra effort to specific, targeted operations against hardened targets," the company said. "The HEADACHE and Sliver activity discussed in this blog falls into the former category."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
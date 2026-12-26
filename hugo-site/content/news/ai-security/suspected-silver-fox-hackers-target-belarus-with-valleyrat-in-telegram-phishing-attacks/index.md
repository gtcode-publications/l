---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-26T01:14:42.857180+00:00'
exported_at: '2026-12-26T01:14:44.897946+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/suspected-silver-fox-hackers-target.html
structured_data:
  about: []
  author: ''
  description: A suspected Silver Fox campaign targets Belarus via Telegram phishing
    to deploy ValleyRAT, which can steal data, execute commands, and take screenshot
  headline: Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram
    Phishing Attacks
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/suspected-silver-fox-hackers-target.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Suspected Silver Fox Hackers Target Belarus With ValleyRAT in Telegram Phishing
  Attacks
updated_at: '2026-12-26T01:14:42.857180+00:00'
url_hash: 31472bf1e9224a6e6fe03686750bb3ab6db49e01
---

A threat actor known for primarily attacking Asian countries and Russia has been observed targeting Belarus, suggesting a possible expansion of the group's victimology footprint.

The activity,
[observed](https://securelist.com/tr/valleyrat-targets-belarus/122281/)
by Russian security vendor Kaspersky in October 2026, involves the deployment of ValleyRAT (aka Winos 4.0), a remote access trojan (RAT) with broader information gathering capabilities. The activity has been attributed to a Chinese hacking group called
**[Silver Fox](https://thehackernews.com/2025/09/silver-fox-exploits-microsoft-signed.html)**
with medium confidence.

While
[attacks](https://thehackernews.com/2026/03/silver-fox-expands-asia-cyber-campaign.html)
mounted by the
[group](https://thehackernews.com/2026/05/silver-fox-deploys-abcdoor-malware-via.html)
have
[leveraged](https://thehackernews.com/2026/07/silverfox-targets-japanese-manufacturer.html)
tax-themed phishing emails and bogus websites offering malware-laced installers for popular software as initial access vectors, recent attacks have indicated that the threat actor is capable of switching up its tactics to trick users into installing the malware.

In August 2026, Kaspersky
[said](https://securelist.com/valleyrat-backdoor-adware/121175/)
it observed ValleyRAT being distributed under the guise of an installer for a modified version of QN Wallpaper, a signed Chinese adware application. Specifically, the installer binary employs the "QnWallpaper.exe" binary to sideload a rogue DLL ("libcef.dll") and ultimately launch ValleyRAT.

The latest attack is something of a departure from these approaches in that it begins with a phishing message on Telegram, which contains a ZIP archive with a malicious Windows shortcut (LNK) file. Once launched, the LNK file runs an obfuscated PowerShell command to trigger a multi-stage sequence that ends with the deployment of ValleyRAT.

It's worth noting that Silver Fox has been previously observed approaching victims through Telegram, WeChat, QQ, and WhatsApp to deliver malicious payloads.

The ZIP file uses a purchase order lure to get the victim to unpack the archive. The PowerShell command, for its part, downloads another ZIP archive ("Yonhu-55.zip") from an external server ("82.23.246[.]75"), extracts its contents, and runs two executables -

* **chgport.exe**
  , a legitimate component of Tonghuashun software that's used to sideload "LoggerCollector.dll"
* **LoggerCollector.dll**
  , which loads shellcode from "BBC.bin" (or "PW.bin" in some cases) and runs it in memory
* **BBC.bin**
  , which contains encrypted shellcode that downloads ValleyRAT ("myABC.dll") from "137.220.155[.]23" and executes it
* **vmtoolsd.exe**
  , a legitimate binary associated with VMware Tools that's used to sideload "gmodule-2.0.dll"
* **gmodule-2.0.dll**
  , which sets up persistence for "LoggerCollector.dll" by modifying the Registry's autorun keys to add "chgport.exe" so that it runs automatically after every reboot or user sign-in

"MyABC.dll" is an Online module that's responsible for loading the core component of ValleyRAT, called Login ("myDCB.dll"), from the remote server. The malware is equipped to collect sensitive data, run commands, retrieve additional modules, take screenshots, and delete Telegram, QQ, and browser data.

The malware contains no functions designed to target or collect data from region-specific applications, indicating that the operators are using it as is without any modifications or adapting it to specific regions.

The use of Telegram as a malware distribution vector is likely no coincidence, as the messaging app is the most commonly used communication platform on Android in Belarus, according to
[Similarweb](https://www.similarweb.com/top-apps/google/belarus/communication/top-free/)
. In October 2026, Belarusian news outlet Nasha Niva
[reported](https://nashaniva.com/en/407471)
that more than three million people in the county use the platform monthly.

"Interestingly, we found a similar infection chain on victim hosts in China, though we saw no Telegram phishing in those cases," Kaspersky said. "This suggests the same multi-stage loading scheme may be used across regions and with different initial access vectors."

The disclosure comes as Palo Alto Networks Unit 42 said it detected a "multi-host intrusion" using ISO disk images delivered via web messaging between December 8 and 9, 2026, to likely deliver ValleyRAT.

"Each ISO pairs a renamed, legitimately signed profiling executable with an unsigned or tampered VSPMsg.dll," Unit 42 researchers Sophie Castro and Gabriel Sestieri
[said](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-15-Side-loading-activity-for-blockchain-staged-loader.txt)
. "These December 2026 builds add Polygon smart-contract staging, Salsa20 decryption, and DoH [DNS-over-HTTPS] rotation."

"Both C2 IP addresses and the persistence pattern match public ValleyRAT (Winos 4.0 / WinosStager) samples. We assess with moderate-to-high confidence that this chain delivers ValleyRAT (Winos 4.0)."

### Update

In a follow-up analysis published on December 22, 2026, LevelBlue
[said](https://www.levelblue.com/blogs/spiderlabs-blog/an-analysis-of-recent-valleyrat-campaigns)
it observed a new ValleyRAT attack campaign employing tradecraft not seen before since mid-2026, with the attackers using spam emails containing disk image files to trigger a
[DLL sideloading chain](https://www.levelblue.com/blogs/spiderlabs-blog/an-analysis-of-valleyrat-infection-campaigns-from-fake-installers-japanese-malicious-emails)
that installs ValleyRAT.

The sideloaded DLL, for its part, leverages "
[ComputerDefaults.exe](https://lolbas-project.github.io/lolbas/Binaries/ComputerDefaults/)
" to
[bypass](https://www.elastic.co/security-labs/threat-command/exploring-windows-uac-bypasses-techniques-and-detection-strategies)
Windows User Account Control (UAC) and obtain administrator privileges, and installs vulnerable drivers, as
[previously highlighted](https://thehackernews.com/2026/07/silverfox-targets-japanese-manufacturer.html)
by Cato Networks, to neutralize security controls.

The RAT malware then serves as a conduit for ManageEngine Endpoint Central. It involves the use of the curl utility to download and run "setup.exe," which then drops additional payloads required for installing Endpoint Central. This is accomplished using a VBScript that runs the legitimate ManageEngine installer ("UEMSAgent.msi").

Following the installation of ManageEngine, the attackers have been observed delivering more malware, including a Go-based program that collects Google Chrome and Microsoft Edge data stored on the host. This indicates that the end goal of the activity was information theft.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
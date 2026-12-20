---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-20T21:28:45.489917+00:00'
exported_at: '2026-12-20T21:28:46.214497+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/supply-chain-attack-on-engine-manufacturer-impacts-hundreds-of-organizations
structured_data:
  about: []
  author: ''
  description: Hackers distributed a credential stealer in a supply chain attack targeting
    Deutz AG’s update channel for engine-diagnostic software SerDia.
  headline: Supply Chain Attack on Engine Manufacturer Impacts Hundreds of Organizations
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/supply-chain-attack-on-engine-manufacturer-impacts-hundreds-of-organizations
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Supply Chain Attack on Engine Manufacturer Impacts Hundreds of Organizations
updated_at: '2026-12-20T21:28:45.489917+00:00'
url_hash: 1220cfd79b00df9c7ab97cbece338756cc825758
---

**Hundreds of organizations were targeted with credential-stealing malware in a software supply chain attack on Deutz AG, Microsoft reports.**

Hackers targeted a hosting service the German industrial engine manufacturer uses for distributing updates for SerDia, its official engine-diagnostic software, and pushed malicious updates to harvest credentials from its customers.

Microsoft observed the first infections on December 2, with widespread malware distribution seen on December 3, and estimates that over a thousand devices across hundreds of enterprises were affected.

The hackers breached a domain serving updates for Deutz AG’s SerDia software and used it to host malicious content. The official deutz[.]com domain was not impacted.

According to
[Microsoft](https://www.microsoft.com/en-us/security/blog/2026/12/14/agentic-offensive-framework-used-software-supply-chain-attack-affecting-hundreds/)
, the supply chain attack was likely automated using AOF, an agentic offensive framework potentially derived from Artex, the open source framework that has been
[widely used in cyberattacks](https://www.securityweek.com/barracuda-hacked-amid-surge-in-artex-powered-cyberattacks/)
over the past several months.

Artex was removed from GitHub in October 2026, but it continues to be distributed through archived copies, community forks, closed sources, and localized versions.

Advertisement. Scroll to continue reading.

As part of the campaign, flagged by
[Field Effect](https://fieldeffect.com/blog/credential-stealing-vbs-malware-deutz)
on December 4, the hackers compromised deutz-diagnose[.]de, the domain used to serve updates to the engine-diagnostic software, and directly placed scripts on it. They also used the compromised website as a destination for stolen data.

Microsoft could not confirm that the specific SerDia update script on the domain was compromised, but believes “this is the likely compromised update path leveraged to get the updater tool to download and execute their malicious payloads.”

The updater for SerDia was observed writing malicious scripts, a launcher, a shortcut, a PowerShell helper, and DLLs to customer devices. Persistence and malware execution were achieved through the all-users Startup folder and through a script.

The hackers deployed multiple Visual Basic Script (VBScript) files designed to harvest data from browsers (session cookies, logins, and encryption-key material), Windows’s credential manager, DPAPI files, service-account credential stores, registry hives, VPNs, email clients, and remote access tools.

The scripts also targeted SSH private keys and configuration, AWS and git credentials, Kubernetes, Docker, and NPM configuration, vault tokens, PowerShell history, unattended-installation files, and SerDia and Sontheim configuration and license files.

“We observed the revision and re-delivery of the collection script seven times in under two hours, a pace consistent with agentic tooling. Each re-delivery occurred through the compromised updater, allowing the operator to change and re-run collection logic at scale without a new intrusion step,” Microsoft notes.

Organizations are advised to isolate the potentially affected devices, remove the persistence mechanism, identify accounts that used the affected devices, rotate credentials, keys, sessions, and tokens, and rebuild the compromised endpoints.

“Block or disable the affected updater until the vendor publishes verified recovery guidance, and suspend it in deployment shares, internal mirrors, and software-distribution workflows. Review devices that received the payloads even if no execution was recorded, because the scripts run at a later sign-in,” Microsoft notes.

**Related:**
[Medical Imaging Giant RadNet Discloses Multiple Cybersecurity Incidents](https://www.securityweek.com/medical-imaging-giant-radnet-discloses-multiple-cybersecurity-incidents/)

**Related:**
[US Government Servers Hacked via NemesIIS Flaw in AI-Driven Attacks](https://www.securityweek.com/us-government-servers-hacked-via-nemesiis-flaw-in-ai-driven-attacks/)

**Related:**
[Microsoft Agent Framework Releases Poisoned With Credential Stealer](https://www.securityweek.com/microsoft-agent-framework-releases-poisoned-with-credential-stealer/)

**Related:**
[Trump Orders Federal Cybersecurity Review as AI-Fueled Attacks Hit States](https://www.securityweek.com/trump-orders-federal-cybersecurity-review-as-ai-fueled-attacks-hit-states/)
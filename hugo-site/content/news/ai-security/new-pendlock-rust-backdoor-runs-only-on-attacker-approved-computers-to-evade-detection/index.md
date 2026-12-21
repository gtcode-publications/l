---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-21T21:49:24.149254+00:00'
exported_at: '2026-12-21T21:49:24.852859+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html
structured_data:
  about: []
  author: ''
  description: New Rust-based Pendlock backdoor uses operator approval and host-specific
    encryption to restrict execution and evade malware analysis.
  headline: New Pendlock Rust Backdoor Runs Only on Attacker-Approved Computers to
    Evade Detection
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/new-pendlock-rust-backdoor-runs-only-on.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: New Pendlock Rust Backdoor Runs Only on Attacker-Approved Computers to Evade
  Detection
updated_at: '2026-12-21T21:49:24.149254+00:00'
url_hash: e6870311d610386d37c412004d0e588ef4ae3d1c
---

Cybersecurity researchers have disclosed details of a new Rust backdoor called
**Pendlock**
that executes only on machines the operator has approved.

The backdoor, according to Bitdefender, has been detected in two intrusions at a U.K. and an Italian organization. The malware was first detected in October 2026.

"The stager fingerprints the host and waits as the server holds it in 'pending,' and only on approval does it receive the main implant," Bitdefender
[said](https://businessinsights.bitdefender.com/pendlock-rust-implant-malware-research)
. "That implant arrives re-encrypted with a fresh key and locked to the computer name the stager reported, so a copy taken anywhere else exits immediately."

The approval gate mechanism is significant as it evades sandboxes and ensures each download is unique, thereby defeating hash-based detection. If the server response is "denied," no payload is released, and the stager exits.

The attack leverages a known technique called environmental keying, which uses cryptography to constrain execution to a specific target environment based on values present only on that machine, such as computer name, network shares, and volume serial number.

"By generating the decryption keys from target-specific environmental values, environmental keying can make sandbox detection, anti-virus detection, crowdsourcing of information, and reverse engineering difficult," MITRE
[notes](https://attack.mitre.org/techniques/T1480/001/)
in its ATT&amp;CK framework.

"These difficulties can slow down the incident response process and help adversaries hide their tactics, techniques, and procedures (TTPs)."

Pendlock is no different in that the malware is locked to the victim, with the threat actor building the implant for one particular computer. If it's copied to any other machine, it terminates immediately and does not trigger the malicious behavior.

Bitdefender's analysis has found that attempts to run Pendlock at the U.K. organization were blocked by endpoint security solutions. However, that was not the case with an earlier victim in Italy, where the malware did execute, ultimately leading to the discovery of an older C++ version and a Go-based Linux RAT called Orion that share the same infrastructure backend.

Pendlock is also a Rust rewrite of OpsAgent, a C++ remote access trojan linked to an extortion threat group called
[AuditTeam](https://www.dexpose.io/auditteam-strikes-russian-software-leader-i-sys/)
, according to Kaspersky. Attacks mounted by the crew have targeted dozens of organizations in Russia, Italy, the Philippines, Hong Kong, Senegal, Finland, and China. The campaign is assessed to have begun in January 2026.

Ransom notes dropped by AuditTeam demand an 'Audit &amp; Consulting fee' in exchange for vulnerability reports, framing extortion as a paid security audit that Kaspersky has called a distinctive model among ransomware groups.

OpsAgent offers file system management, process injection, privilege escalation, keylogging, screenshot capture, shellcode injection, and network pivoting capabilities. Over the course of the campaign, the framework has witnessed a transition from C++ to Rust (called OpsAgent-rs), while adding new capabilities including interactive shells, directory creation, and WebSocket upgrades.

"Its command-and-control domains use Amazon CloudFront subdomains, which OpsAgent discovers via a public GitHub repository," security researcher Vladimir Nestor
[said](https://securelist.com/auditteam-opsagent-forced-audit/122031/)
. "Two specialized modules extend its functionality. These tools let the group neutralize defenses and optionally destroy data."

This includes an antivirus/endpoint detection and response (AV/EDR) killer module that uses a signed Jiangmin driver to disable security programs, and a cryptor module that terminates database processes, encrypts files, and removes shadow copies.

Pendlock extends OpsAgent with a multi-stage deployment process and an approval gate that ties the main implant to a single victim. The stager is launched by a loader that only opens in the victim's domain. The loader is used to sideload a DLL, which is used to decrypt the Pendlock stager and run it inside a hidden, suspended "msiexec.exe" process.

Specifically, the loader derives its key material from the system's Active Directory (AD) DNS domain name, binding its functionality to the organization. The second lock is what restricts the implant to the one computer.

Next, the command-and-control (C2) server builds the implant for the host that sent the request and embeds a hash of that machine's computer name inside its encrypted configuration. The implant then constructs the hash of the computer name at its end and compares the result with the sealed value. It proceeds only if the values match.

"In the U.K., the commands that launched the chain came from another internal system running AhsayCBS (Ahsay Cloud Backup Suite), a backup product," Bitdefender explained.

"The U.K. implant (version 2.5.3) uses the computer name that the requesting stager reported, so a copy delivered to the victim's system is bound to that system's own name. Environmental keying is the one feature that version 2.5.3 adds over 2.5.2. The Italian implants we analyzed (version 2.5.2) had no keying, and one version 2.5.3 build served from the Italian C2 had it turned off."

Given that the Singapore-based company patched two vulnerabilities in its backup solution (
[CVE-2026-105133 and CVE-2026-105134](https://thehackernews.com/2026/11/attackers-exploit-ahsaycbs-flaws-to.html)
) around the same time, it's suspected that the attackers may have exploited them as an entry point. However, Bitdefender is careful to emphasize that it found no evidence that "the vendor or its product was otherwise involved in this activity."

It's worth mentioning that the two vulnerabilities have been
[weaponized](https://www.bitdefender.com/en-us/blog/businessinsights/technical-advisory-ahsaycbs-exploitation-chain-cve-2026-105133-cve-2026-105134)
in the wild as an exploit chain to bypass authentication and achieve command execution, allowing attackers to drop web shells, stage payloads, and conduct reconnaissance.

Pendlock supports 40 commands that allow interactive shells, file management, screenshot capture, keylogging, clipboard theft, process enumeration, code injection, credential theft, and execution of .NET programs and Windows executables entirely in memory. It also supports peer-to-peer links so that a machine lacking internet access can be controlled through another host connected to it.

Simultaneously, the malware takes steps to blind Event Tracing for Windows (ETW), makes Windows kernel calls through instructions inside ntdll, and installs no persistence mechanism of its own. The stager, for its part, loads the implant reflectively, effectively leaving no traces of the backdoor on the disk.

It's unclear who is behind the newly discovered attacks, and if they are financially motivated. Bitdefender also noted that it found no ransomware or ransom note on either of its victims.

"What first looked like a single blocked side-loading attempt on one UK system turned out to be the visible edge of a larger operation," Bitdefender said. "The operator came prepared with a loader keyed to the victim's own domain and a service-driven launch from another internal host."

"Behind that sat a C2 that releases payloads only to hosts it approves, re-keys every download and locks the implant to one machine. When the loader was blocked, the operator rebuilt it and tried again, three builds in nine days"

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
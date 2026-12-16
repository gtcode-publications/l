---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-16T06:21:26.652570+00:00'
exported_at: '2026-12-16T06:21:28.384857+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html
structured_data:
  about: []
  author: ''
  description: Microsoft says suspected Turla operators use ShadowWraith to run C#
    code in memory on infected Windows machines.
  headline: Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs
    C# in Memory
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Microsoft Details ShadowWraith Windows Backdoor That Compiles and Runs C# in
  Memory
updated_at: '2026-12-16T06:21:26.652570+00:00'
url_hash: d304b035c868e58df4680c615280a594ef42a51f
---

Attackers suspected of belonging to Russia's Turla espionage group are using a Windows backdoor called
**ShadowWraith**
that compiles and runs C# source code sent by its operators in memory on an infected machine, Microsoft said yesterday.

Because the code arrives from the operators, the backdoor's behavior is set after infection rather than being fixed in the file.

The company's threat intelligence team tracks the operators as
**Storm-2453**
, a cluster it "assesses with moderate confidence is a sub-cluster of Secret Blizzard," its name for the group other researchers call Turla.

The operators can send a block of code to run once, or have the backdoor compile it into a module that stays in memory for reuse. Other commands change a module's polling interval, add or remove command-server settings, stop execution, or remove the implant and its traces from the machine.

Storm-2453 mainly targets networks in Asia and the Middle East, and both it and a second Secret Blizzard sub-cluster actively target networks in Ukraine, where much of the group's current activity is concentrated, according to the company.

The analysis does not say when the backdoor was first observed, how it reaches a machine, or how many organizations were affected.

The company's
[technical analysis](https://www.microsoft.com/en-us/security/blog/2026/12/11/shadowwraith-frostymorph-reverse-engineering-secret-blizzards-net-arsenal/)
focuses on a single sample: a 64-bit .NET executable. The team says the backdoor stands out from other .NET malware for the effort put into protecting its communication channel and for that choice between running code once and keeping it as a module.

When it runs, the backdoor reads an XML configuration from a set file path or uses an encrypted copy built into the program. The team had seen only the built-in copy in use when it wrote the analysis, and it assesses that an operator could load the file later in an attack or during initial access.

A configuration can hold several command servers. Each outgoing message is encrypted with a fresh 32-byte AES key, wrapped with an RSA public key from the configuration, and the hash of the encrypted message is signed so the server can verify it came from the implant. The result then passes through a second, configurable obfuscation layer, an XOR scheme in the samples analyzed, and goes to the server in a POST request.

Secret Blizzard is the group whose Snake malware operations the U.S. Cybersecurity and Infrastructure Security Agency attributed to a unit within Russia's FSB's Center 16 on May 9, 2023, at the time of the
[Snake disruption](https://thehackernews.com/2023/05/us-government-neutralizes-russias-most.html)
.

Microsoft says its main targets are foreign ministries, embassies, government offices, defense departments and defense companies, and that it collects documents, PDFs and email.

The Storm label is the company's temporary name for a cluster of activity it has not yet tied with high confidence to a known actor. The second sub-cluster is what the company calls its Kazuar sub-cluster.

Kazuar is the backdoor that the company detailed in its
[Kazuar analysis](https://thehackernews.com/2026/05/turla-turns-kazuar-backdoor-into.html)
on May 14 as the basis for rebuilding into a modular botnet, and the sub-cluster mainly targets networks in Europe, Asia and South America.

The same report covers two tools already in public view.
**FrostyStash**
, used by the Kazuar sub-cluster, is the framework Google Threat Intelligence Group calls
**STOCKSTAY**
, Microsoft says. Google made it public on June 25 in an
[earlier disclosure](https://thehackernews.com/2026/06/google-details-turlas-new-stockstay.html)
.

FrostyStash splits its work across three programs: a network component that maintains a WebSocket connection to the command server, a system component that runs tasks such as file collection, screenshot capture, and command execution, and a bridge that passes work between them via a local SQLite database. Google's researchers traced suspected development of STOCKSTAY back to December 2022.

**FrostyMorph**
, the obfuscation library that protects both FrostyStash and Kazuar, is what the same researchers call
**K1MORPHER**
. It hides strings and other constants and builds the key to decode them from a GUID stored in the .NET assembly's metadata.

The company published a deobfuscator for it yesterday in its
[deobfuscator repository](https://github.com/microsoft/MIRAGE/tree/main/projects/FrostyMorph/FrostyMorphDeobfuscator)
on GitHub. The tool requires the .NET 10 SDK and a configuration file that specifies the sample's decryption functions, and its README says to run it only in a sandbox.

The report names no vulnerability, so the response is detection and hunting rather than patching. Microsoft Defender Antivirus names the samples Backdoor:Win64/ShadowWraith.A!dha and Backdoor:MSIL/ShadowWraith.B!dha, and Defender for Endpoint raises an alert called Secret Blizzard actor activity detected.

The rest of the report's hardening advice consists of Defender product settings and a firewall rule to block or restrict outbound RDP connections to public networks.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
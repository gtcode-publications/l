---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-23T21:28:57.823460+00:00'
exported_at: '2026-12-23T21:28:59.574830+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html
structured_data:
  about: []
  author: ''
  description: ClickFix attacks deploy SUOMIRAT, a Rust-based backdoor with new persistence
    mechanisms and operator-driven lateral movement capabilities.
  headline: New Rust-Based SUOMIRAT Backdoor With Worming Capabilities Deployed via
    ClickFix Attacks
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/new-rust-based-suomirat-backdoor-with.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: New Rust-Based SUOMIRAT Backdoor With Worming Capabilities Deployed via ClickFix
  Attacks
updated_at: '2026-12-23T21:28:57.823460+00:00'
url_hash: 3f7cfb7c7d371236277dbea9f91624c176076197
---

[ClickFix](https://thehackernews.com/2026/11/romulus-clickfix-attacks-deliver-rat.html)
social engineering lures served on compromised WordPress sites and delivered via the
[KongTuke](https://thehackernews.com/2026/06/new-mistic-backdoor-linked-to-kongtuke.html)
traffic distribution system (
[TDS](https://thehackernews.com/2025/06/wordpress-sites-turned-weapon-how.html)
) are being used to deploy a new Rust-based backdoor called
**SUOMIRAT**
.

"SUOMIRAT is delivered as a malicious loader DLL that decrypts, decompresses, and manually maps an embedded Rust agent into memory," Elastic Security Labs researchers Daniel Stepanic and Jia Yu Chan
[wrote](https://www.elastic.co/security-labs/threat-command/suomirat-rust-backdoor-clickfix-kongtuke)
in a technical report shared with The Hacker News.

"Observed samples abuse a legitimately signed Embarcadero binary as the host executable that runs the loader DLL."

The activity is being tracked by Elastic under the moniker
**REF1732**
, describing the malware as an evolution of a DLL artifact that Palo Alto Networks Unit 42 first
[documented](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-08-12-ClickFix-Campaign-Abuses-Mozilla-Firefox-Binary.txt)
in August 2026 as being distributed using ClickFix attacks and launched via DLL sideloading ("mozglue.dll") using legitimate signed Mozilla Firefox binaries ("plugin-container.exe").

The malware is designed to facilitate browser profile manipulation and command-and-control (C2) agent communication, as well as install a watchdog component that spawns and manages child processes, while configuring them to spoof their parent process.

Notably, it creates
[mutexes](https://www.baeldung.com/cs/what-is-mutex)
called "suomi\_com\_guard\_" and "suomi\_wd\_guard\_" prefixed to the computer name to ensure that only one instance of the malware is running at any given point in time.

SUOMIRAT improves upon its predecessor by incorporating new capabilities, such as a worming module, a persistence management framework, and a Node.js monitoring component. The latest attacks also abuse a legitimately signed Embarcadero binary to sideload the rogue DLL.

What's more, the surveillance component appears to monitor running processes for implants related to
[NodeSnake and Interlock RAT](https://thehackernews.com/2026/07/threatsday-cloud-bucket-hijacking.html#ransomware-tooling-overlap)
, both of which are malware families associated with an extortion threat actor tracked by IBM X-Force as
[Hive0163](https://thehackernews.com/2026/03/hive0163-uses-ai-assisted-slopoly.html)
. It's worth noting that both NodeSnake and Interlock RAT have been delivered via ClickFix lures, with the hacking crew known to rely on
[SocGholish](https://thehackernews.com/2026/06/operation-endgame-disrupts-socgholish.html)
and KongTuke for initial access.

"Our research into SUOMIRAT illustrates how quickly a previously undocumented malware can evolve in a short period of time," Stepanic, principal security research engineer at Elastic, said in a statement shared with The Hacker News.

"Within several months of its first appearance in ClickFix campaigns, the family branched out developing new features that include a persistence management framework, worming capability, and their own Node.js monitoring tied to NodeSnake / Interlock RAT. These additions suggest continued development around specific operational requirements."

The attack chain begins with KongTuke delivering ClickFix lures through compromised WordPress sites. KongTuke is the name given to a TDS that has pivoted from fake browser updates to ClickFix lures on infected websites. The kit is designed to fingerprint each visitor before loading the ClickFix element.

According to
[research](https://kbourdakos.gr/articles/supply-chain-clickfix-rotating-c2-wordpress-backdoor.html)
published by KKAA Solutions in October 2026, the WordPress sites are compromised by means of a supply chain attack, where the threat actors alter JavaScript files served by a trusted widget provider to inject malware that serves the ClickFix lure and checks if the visitor is currently logged in as a WordPress administrator.

If so, it abuses that elevated access to install a malicious plugin ("wmedia-optimizer") that can inject arbitrary JavaScript code into every visitor's browser, set up persistence by copying itself to the must-use plugin directory, and hide its presence from the site owner.

The end goal of the attack is to compromise WordPress sites and install malware that contacts an external server to fetch KongTuke JavaScript from a Base64-encoded URL that can show a ClickFix overlay, conduct credential theft, and other malicious activity.

"Depending on the implant, the browser either loads JavaScript directly from an external delivery host or retrieves it through a first-party path such as
[/asset-cache/fjs](https://ohey.ca/research/kongtuke-canada-dry-clickfix/)
," Elastic said. "In the latter case, the compromised website proxies requests to the adversary's infrastructure, making the malicious content appear to originate from the infected site."

The ClickFix paste-and-run commands initiated through this chain follow a three-step process to fetch and run the malware from attacker-controlled infrastructure -

* Retrieve a bootstrap batch script from the "/ue/c/&lt;identifier&gt;" route
* The bootstrap script then retrieves two payloads using curl -
  + A benign, legitimate executable from the "/ue/x/&lt;identifier&gt;" route
  + The SUOMIRAT payload from the "/ue/b/&lt;identifier&gt;" route

The resulting architecture places KongTuke as the delivery vehicle responsible for launching SUOMIRAT, which then acts as a persistent backdoor focused on executing additional tooling, including
[MintsLoader](https://thehackernews.com/2025/05/mintsloader-drops-ghostweaver-via.html)
.

SUOMIRAT features a loader and an agent. The loader reads its configuration from a set of runtime environment variables, including the campaign token and the C2 host. In the absence of a valid configuration, it uses a domain generation algorithm (
[DGA](https://www.akamai.com/glossary/what-are-dgas)
) to initiate C2 communication and launch the malware.

"SUOMIRAT uses environment variables to control execution modes; when SUOMI\_WORKER=1 is set, child processes enter a small task execution loop rather than initializing as a full C2 agent," Elastic said. "The runtime environment variables SUOMI\_AGENT and SUOMI\_BROWSER identify the execution role and control the loader behavior."

The execution modes are listed below -

* SUOMI\_AGENT=1 - Unpacks and starts the embedded agent in the current process
* SUOMI\_BROWSER=1 - Creates a new suspended headless browser and runs the agent inside the browser process
* When neither flag is enabled - Enters the child-process watchdog

Once launched, SUOMIRAT fingerprints the host and communicates with its C2 server using WinHTTP to fetch tasks, execute them, and return the results to the server. The supported task types are as follows -

* **cmd**
  /
  **shell**
  , to execute command and shell operations
* **powershell**
  , to execute PowerShell commands
* **exec**
  , to create a Windows process using CreateProcessW
* **file**
  , to perform file operations
* **screenshot**
  , to take screenshots
* **bof**
  , to load and run a Beacon Object File (COFF)
* **worm**
  , to run network reconnaissance, enumerate SMB-reachable hosts, and conduct Active Directory discovery, stage the payload on a writable share, and modify existing scripts matching specific extensions (.bat, .cmd, .ps1, .vbs, .vbe, .js, and .jse) to invoke the malware
* **persist**
  , to install persistence from different options (Startup folder, scheduled task, and Group Policy)
* **persist\_remove**
  , to remove persistence

While there is no indication of the use of the worm functionality in Elastic's telemetry, the mere presence of the feature indicates that the threat actors are looking to expand the scope of their infection within compromised networks.

"The worm module stands out as a unique capability, not often seen in commodity malware," Elastic said. "The feature is operator-driven by a dedicated task, meaning it does not execute automatically on infection."

"SUOMIRAT's worm module provides significant lateral movement capabilities. A single operator task can initiate host and share discovery, file staging, and the creation of Startup launchers or modifications to existing scripts, positioning SUOMIRAT to execute on additional hosts when permissions and network connectivity allow."

Elastic said it registered three sinkhole domains based on the DGA algorithm used by the malware on December 1, 2026, detecting beacon traffic from 170 unique IP addresses across 10 countries, including Canada, China, Colombia, France, Germany, Indonesia, Sweden, Switzerland, the U.K., and the U.S. Identified verticals span education, government, residential broadband, telecommunications, and cloud services.

"One notable characteristic in REF1732 is that KongTuke's payload delivery domains and SUOMIRAT’s DGA-generated C2 domains share the same generation scheme," Stepanic said.

"This infrastructure overlap suggests a single operator controls both the delivery layer and the backdoor, rather than a traditional initial access broker model where access is sold to a separate party. It also creates this unusually high-leverage disruption opportunity that we personally observed when sinkholing the DGA domains, doing so simultaneously affected new payload delivery and existing C2 sessions."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
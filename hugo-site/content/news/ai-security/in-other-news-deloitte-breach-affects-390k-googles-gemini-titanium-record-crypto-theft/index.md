---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-24T21:55:06.240714+00:00'
exported_at: '2026-12-24T21:55:07.839355+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/in-other-news-deloitte-breach-affects-390k-googles-gemini-titanium-record-crypto-theft
structured_data:
  about: []
  author: ''
  description: Deloitte payroll breach affects nearly 390,000, Google launches Gemini
    Titanium cyber model, and crypto theft hits record high.
  headline: 'In Other News: Deloitte Breach Affects 390k, Google’s Gemini Titanium,
    Record Crypto Theft'
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/in-other-news-deloitte-breach-affects-390k-googles-gemini-titanium-record-crypto-theft
  publisher:
    logo: /favicon.ico
    name: GTCode
title: 'In Other News: Deloitte Breach Affects 390k, Google’s Gemini Titanium, Record
  Crypto Theft'
updated_at: '2026-12-24T21:55:06.240714+00:00'
url_hash: 69d1ad9b5686755975eec3848efa0085f2702212
---

**Not every important security story gets its own article. SecurityWeek’s weekly**
[**cybersecurity news roundup**](https://www.securityweek.com/topics/in-other-news/)
**fills that gap with brief summaries of developments that are still relevant to defenders.**

This week’s edition covers data breaches, emerging malware, AI research, vulnerabilities, and other notable events, helping readers keep track of a fast-moving cybersecurity landscape.

**Here are this week’s highlights:**

**Deloitte breach affects nearly 390,000**

[Breach notification data](https://breachtally.com/notice/tx-ag/BR-0005615)
shows that nearly 390,000 people were affected by the
[breach of Deloitte’s employee payroll records](https://www.securityweek.com/deloitte-notifies-us-employees-of-payroll-data-breach/)
, which the company detected on September 21. The compromised information may include names, dates of birth, SSNs, and financial account details.

Advertisement. Scroll to continue reading.

**Bugs from Italian AI hacking alert land in CISA KEV**

[CISA’s latest KEV update](https://www.cisa.gov/news-events/alerts/2026/12/16/cisa-adds-22-known-exploited-vulnerabilities-catalog)
appears to draw heavily on a November alert from
[CSIRT Italia](https://csirt.regione.toscana.it/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate-bl01-261123-csirt-ita/)
about AI agents being used to hack large numbers of systems within hours. Of the 22 flaws added on December 16, 15 are on the Italian agency’s list of vulnerabilities exploited in those campaigns. Affected products include F5 BIG-IP, Veeam Service Provider Console, Grafana, Next.js and Apache Tomcat (some of the bugs were patched years ago), but neither agency has said how the individual flaws were used.

**OpenAI tests exploits that think on their feet**

OpenAI has described a
[technique](https://openai.com/index/dynamic-weird-machine-programming/)
in which an AI model steers an exploit as it runs, deciding what to do next based on what it reads from the target’s memory. In the company’s own tests on a heavily loaded server, GPT-6 Cyber achieved code execution in every run using a known NGINX vulnerability (
[CVE-2026-123007](https://www.securityweek.com/f5-patches-critical-nginx2root-flaws-as-poc-exploits-go-public/)
), while a hardcoded exploit stopped each time. The company says some flaws considered too difficult to exploit may now be reliably exploitable, and it’s urging defenders to add AI-assisted testing to their triage process.

**Malicious apps root Android phones and target iPhone wallets**

ESET has
[analyzed](https://www.eset.com/blog/en/research/trading-trouble-ghostbroker-roots-android-devices-darkswordbroker-targets-ios/)
two new mobile malware families distributed through AuroraEx, a fake crypto investment platform it believes is a pig butchering scam. GhostBroker exploits two Linux kernel flaws to gain temporary root access on Android devices, then streams the screen and gives attackers remote control. DarkSwordBroker poses as an iOS VPN app and relies on exploits, including one tied to the DarkSword exploit chain, to grab keychain data and the contents of more than 150 crypto wallet apps.

**Fake think tank and news pages lure foreign policy experts**

Iru has
[detailed an Iran-linked cyberespionage campaign](https://www.iru.com/blog/randapp-iranian-espionage-campaign)
that targets US foreign policy experts with fake Atlantic Council meeting and CBS News guest invitation pages. The fake Atlantic Council portal uses a ClickFix-style trick to get visitors to paste a command that installs a backdoor on Macs, while Windows users are served a separate backdoor. Iru hasn’t identified any victims so far.

**Cloud hacking contest pays out $810,000 for 12 zero-days**

Researchers
[earned $810,000](https://www.wiz.io/blog/zeroday-cloud-2026-hacking-competition-results)
for 12 zero-day vulnerabilities demonstrated at ZeroDay.Cloud, the hacking competition Wiz held at Black Hat Europe with AWS, Google Cloud and Microsoft. Idan Avishai won the title and $300,000 for a gVisor container escape and a pre-authentication remote code execution flaw in PostgreSQL. Other successful exploits targeted Envoy, Nvidia Container Toolkit, LiteLLM, the Linux kernel, Containerd and Docker.

**Barnes &amp; Noble security incident**

Barnes &amp; Noble has taken its Barnes &amp; Noble Press self-publishing site offline as a precaution after a
[cyberattack](https://help-press.barnesandnoble.com/hc/en-us/articles/60102254333851-Update-Regarding-the-BN-Press-Website)
at partner systems the platform depends on. The company says authors’ account and payment data were not compromised and book sales will continue, but authors can’t access their vendor accounts or upload and edit projects.

**NemesIIS flaw targeted by worm**

ESET has found a worm, called
[NemesIIS Autohunt](https://www.eset.com/blog/en/research/iis-servers-siege-week-nemesiis-exploitation/)
by its creators, that scans for internet-facing Microsoft IIS and ASP.NET servers and exploits the
[NemesIIS](https://www.securityweek.com/topics/nemesiis/)
vulnerability (CVE-2026-142748). The worm can attack targets its operators choose or pick its own, favoring a list of 34 countries, and its Simplified Chinese status messages suggest a Chinese-speaking author. ESET has also seen three China-aligned APT groups trying to exploit the vulnerability.

**Record year for crypto theft**

Hackers have stolen nearly $9 billion in cryptocurrency this year, more than three times the 2025 total, and the number of hacks has nearly tripled, according to
[TRM Labs](https://www.trmlabs.com/resources/blog/a-record-year-for-crypto-hacks-with-nearly-usd-9-billion-stolen)
. The October
[theft of $6.36 billion from Binance](https://www.securityweek.com/rigged-coding-assignment-abused-ai-tool-opened-path-to-6-billion-binance-heist/)
, which TRM attributes to North Korea, accounts for about 70% of the losses, and North Korea’s share of stolen funds has risen to 83%. TRM says AI may help explain a surge in small code exploits, but it can’t yet measure how much AI contributed.

**3 Venezuelans jailed for ATM jackpotting**

Three Venezuelan men have been
[sentenced](https://www.justice.gov/usao-sdin/pr/three-venezuelan-aliens-sentenced-federal-prison-atm-jackpotting-scheme)
in the US to between one year and 13 months in prison for trying to
[jackpot ATMs](https://www.securityweek.com/topics/atm-jackpotting/)
at Crane Federal Credit Union branches in Indiana. In October 2025 they used a master key to open three ATMs and tamper with their hard drives, but the scheme failed and they got no cash. They will be deported after serving their sentences.

**Broadcom warns of critical Kubernetes flaw in VMware products**

Broadcom has warned that a critical
[Kubernetes vulnerability (CVE-2026-126533)](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/40167)
affects VMware vSphere Supervisor, Data Services Manager, Telco Cloud Platform and vSphere Kubernetes releases. An attacker who can create or modify objects in an affected cluster could use it to gain cluster-wide access. VMware patches are still pending, but workarounds are available.

**Google joins frontier cyber model race with Gemini Titanium**

Google has launched
[Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
, a frontier AI model built for cyber defense work that ranges from vulnerability discovery and exploitation to malware reverse engineering and AI red teaming. Access is limited to approved partners through Fairwind Beacon, a new tier of its Fairwind Program with tighter vetting. Google says the model found five times more verified Chromium vulnerabilities than rival models, including 140 previously unknown ones. In addition, five researchers and research groups given 48 hours of early access reported more than 100 zero-days in critical systems.

**Related**
:
[In Other News: Cyber Command Hack, Celebrity Passports Exposed, Chinese Car Ban](https://www.securityweek.com/in-other-news-cyber-command-hack-celebrity-passports-exposed-chinese-car-ban/)

**Related**
:
[In Other News: Exploited Veeam Bugs, AI-Assisted Linux Hacking, PLC2Shell Vulnerabilities](https://www.securityweek.com/in-other-news-exploited-veeam-bugs-ai-assisted-linux-hacking-plc2shell-vulnerabilities/)
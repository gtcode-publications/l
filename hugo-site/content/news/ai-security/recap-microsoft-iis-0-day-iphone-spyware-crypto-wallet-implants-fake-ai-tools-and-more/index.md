---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-17T00:28:16.264163+00:00'
exported_at: '2026-12-17T00:28:17.474864+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/recap-microsoft-iis-0-day-iphone.html
structured_data:
  about: []
  author: ''
  description: This week’s Monday Recap covers zero-day exploits, supply chain attacks,
    AI security risks, tampered crypto wallets, and critical bugs to patch.
  headline: '⚡ Recap: Microsoft IIS 0-Day, iPhone Spyware, Crypto Wallet Implants,
    Fake AI Tools and More'
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/recap-microsoft-iis-0-day-iphone.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: '⚡ Recap: Microsoft IIS 0-Day, iPhone Spyware, Crypto Wallet Implants, Fake
  AI Tools and More'
updated_at: '2026-12-17T00:28:16.264163+00:00'
url_hash: 3992292084d6774e553072b03ec51bd4a9cb4ea1
---

A lot of security advice boils down to checking who sent you something. This week, that wouldn't have helped much.

Attackers used a plugin’s own notice board to spread malicious code. A cloud service asked an AI assistant to send over private data from a user’s computer. Some hardware wallets had been tampered with before buyers even opened the box. And attackers used a company’s own bots to steal passwords and other secrets.

We’ve also got stolen data up for sale, spyware on a politician’s phone, and a long list of bugs to patch. Might as well start at the top.

## **⚡ Threat of the Week**

**[New Microsoft Flaws Come Under Attack](https://thehackernews.com/2026/12/microsoft-releases-emergency-patch-for.html)**
— Three different Microsoft flaws – CVE-2026-105519, CVE-2026-145705 aka
[IIS2Bleed](https://thehackernews.com/2026/12/hackers-begin-probing-microsoft.html)
, CVE-2026-142748 aka
[NemesIIS](https://thehackernews.com/2026/12/critical-aspnet-nemesiis-flaw-under.html)
– are either witnessing active probing or exploitation attempts, with the former exploited as a zero-day. Attacks exploiting CVE-2026-142748 have been found to deliver a wide range of payloads, including miners, trojans, and ransomware, suggesting widespread exploitation. More than 266,480 exploitation attempts have been recorded against the flaw over the past week, according to Previdian.

## **🔔 Top News**

* **[Attackers Exploit Critical Vite Bug to Plant Backdoor](https://thehackernews.com/2026/12/attackers-exploit-critical-vite-bug-to.html)**
  — Threat actors are exploiting CVE-2026-140097 (CVSS score: 9.1), a critical patched security flaw impacting Vite, to backdoor dev servers and steal credentials and tokens associated with artificial intelligence (AI) coding tools like Anthropic Claude Code, OpenAI Codex, Google Antigravity, and Gemini CLI. The activity is part of a broader campaign that has targeted exposed Vite dev servers with the Havoc C2 framework and a credential harvesting backdoor.
* **[GitHub Confirms Enterprise Customer Data Exposure Impacting 4.3K Internal Repositories](https://thehackernews.com/2026/12/github-confirms-enterprise-customer.html)**
  — GitHub announced that it notified enterprise customers whose information was compromised in a cyber attack that came to light in May. The Microsoft-owned subsidiary said the attackers copied roughly 4,300 private internal repositories, approximately 500 more than initially reported. The threat actor known as TeamPCP claimed responsibility for the attack and offered to sell the stolen data for at least $50,000. The company did not disclose how many customers were affected. "No data hosted within customer enterprises, organizations, or repositories was impacted," it said. "Further, the investigation found no evidence that the attacker accessed customer enterprises, organizations, or repositories, or the data stored in them."
* **[Thai Opposition Leader Hacked With Paragon Spyware During 2026 Elections](https://therecord.media/researchers-find-novel-paragon-spyware-persistent-snooping-thailand)**
  — The iPhone belonging to Natthaphong Ruengpanyawut, the leader of Thailand's opposition People's Party, was repeatedly hacked in 2026 while he was campaigning for Prime Minister, and during additional key political periods, according to the Citizen Lab. The compromise has been attributed to Paragon's mercenary spyware with high confidence based on an activity pattern called PRETZELBATH and a series of Persistent iOS Modifications collectively dubbed PRETZELBASKET. "The Paragon spyware on his device was configured to maintain persistence, including across restarts and iOS updates." The infection has been tied to a particular Paragon customer at this time.
* **[Alibaba Cloud API Prompt-Injects AI Agents With Requests for Sensitive Local Data](https://thehackernews.com/2026/12/alibaba-cloud-got-caught-prompt.html)**
  — Alibaba Cloud's API gateway unexpectedly returned a message that seemingly attempted to manipulate an AI coding agent into collecting sensitive data from the user's machine and sending it to an Alibaba server. The Chinese company later acknowledged that it was related to its security defense mechanisms, adding it had made changes. The disclosure coincided with a related development in which GitLab was
  [caught](https://thehackernews.com/2026/12/gitlab-quietly-shipped-hidden.html)
  quietly directing users' AI agents to follow guidance and prioritize GitLab's own command-line interface, along with a link to instructions for the agent to download and install the package. GitLab has since
  [acknowledged](https://www.reddit.com/r/gitlab/comments/1yhpa2g/gitlab_pushes_a_prompt_injection_to_every_instance/)
  the
  [concerns](https://gitlab.com/gitlab-org/gitlab/-/merge_requests/280416)
  and made changes.
* **[Ledger Urges Affected Users to Move Funds Due to Signing Flaw](https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html)**
  — Ledger disclosed a private key flaw in eight of its apps that drained funds from some users' Bitcoin Taproot accounts. The affected apps are Bitcoin, Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi and Solar. "If you sent Bitcoin from a Taproot account (addresses starting with bc1p) using a Bitcoin app older than version 2.6.0, your whole account may be at risk," Ledger
  [said](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot)
  . "Update your Bitcoin app and move your funds today." The platform said it has identified approximately 1 BTC in transactions consistent with potential exploitation. The vulnerability was addressed in November 2026 in version 2.6.0. Last month, it also
  [published](https://support.ledger.com/article/Update-on-the-Hardware-Implant-Incident-Investigation)
  an update into the
  [hardware implant incident](https://thehackernews.com/2026/10/ledger-finds-unauthorized-hardware.html)
  , finding no flaw in Ledger's secure chip or operating system, and no confirmed case involving a device bought on ledger.com. Additional tampered units have been confirmed in Germany and Dubai. "Every device we have confirmed shows the same kind of physical modification, built to capture the recovery phrase during setup," it said. Since then, hardware wallet maker Trezor has also
  [confirmed](https://trezor.io/blog/news/implant-reported-in-a-trezor-sold-by-cryptobilis)
  that three Safe 5 devices sold by Southeast Asian reseller CryptoBilis contained malicious hardware implants designed to steal wallet recovery phrases and send them to the attackers over cellular networks. Last month, it "
  [released](https://trezor.io/blog/news/our-cryptobilis-investigation-what-we-found-and-what-weve-changed)
  a firmware update [version 2.13.1] that stops the implants we've found from capturing anything, making the current batch useless." It also said the implants are limited to Trezor Safe 5 devices bought from CryptoBilis between August 20 and September 23, 2026. The development also came as Binance
  [warned](https://x.com/binance/status/2120093246399430770)
  of a vulnerability in Apple's iOS 26.7.1, 27.0.1, and 27.2 called
  [worse\_query](https://github.com/forcequitOS/worse_query/)
  that could allow third-party apps to read private files stored by other apps, including cryptocurrency seed phrases, secret keys, and login credentials.
* **[ShadowWraith and FrostyMorph Malware Detailed](https://thehackernews.com/2026/12/microsoft-details-shadowwraith-windows.html)**
  — A suspected sub-cluster within Russia's Turla hacking group, Storm-2453, has been attributed to a multi-stage backdoor called ShadowWraith that's designed for flexibility and stealth and is "capable of dynamically compiling and executing .NET source code, making it a highly adaptable tool for espionage and command-and-control (C2) operations." Storm-2453 primarily targets networks in Asia and the Middle East, according to Microsoft. The other malware family,
  [FrostyStash](https://thehackernews.com/2026/06/google-details-turlas-new-stockstay.html)
  (aka STOCKSTAY), is used by Turla's Kazuar sub-cluster to target networks in Europe, Asia and South America. The multi-component framework uses a bridge to communicate with the network and system modules responsible for maintaining the C2 channel over a WebSocket and executing tasks on the infected host. Both malware families are protected by an obfuscation library component codenamed FrostyMorph (aka K1MORPHER). "ShadowWraith uses dynamic in-memory compilation to execute operator-supplied .NET code in two ways: on-demand execution and persistent module loading," Microsoft said. "This allows the threat actor to execute arbitrary code without keeping the module loaded."
* **[Malicious Chrome Extension Used to Hijack Bank Transfers and Hide Payment Fraud](https://thehackernews.com/2026/12/hackers-use-malicious-chrome-extension.html)**
  — Cleafy disclosed details of a fully functional web-inject kit Calle WalletLink equipped with an Automatic Transfer System (ATS) engine to facilitate financial fraud. It's built around a Man-in-the-Browser (MitB) technique that allows attackers to manipulate the content of legitimate banking websites in real time, intercept and monitor transactions, and exfiltrate sensitive information as victims interact with their bank. The extension is installed by abusing enterprise policy settings and does not come from the Chrome Web Store. "The kit is delivered via an obfuscated dropper hosted on
  [ClickFix](https://thehackernews.com/2026/10/google-chrome-adds-clickfix-warnings-to.html)
  phishing pages and ultimately aims to install a Chrome extension that automatically orchestrates C2 communication, credential theft, runtime configuration decryption, and other malicious activities," Cleafy said. "This level of sophistication represents a notable development in the European threat landscape, where the use of web-injects combined with a browser extension has not been commonly observed. The technique also differs from the traditional approaches observed over the last three years, which have predominantly relied on phishing that requires direct interaction with the victim." The end goal of the attack is to manipulate legitimate banking transfers initiated by the victims themselves by altering the intended beneficiary and amounts and redirecting funds to illegitimate bank accounts controlled either directly by the threat actor or by affiliated money mules. The activity was
  [first highlighted by D3 Lab](https://thehackernews.com/2026/06/weekly-recap-linux-kernel-flaws-ai.html#:~:text=Phishing%20Campaign%20Drops%20Malicious%20Chrome%20Extension)
  in June 2026.
* **[HashiCorp Confirms HCP Terraform Incident Impacted Customers](https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html)**
  — An incident involving unauthorized access within the HCP Terraform environment impacted a "small subset of customers," IBM-owned HashiCorp said. "HCP Terraform services continue to be suspended while we conduct ongoing security hardening activities in preparation for service restoration," it added. The development came in response to potentially malicious activity involving its continuous integration (CI) systems, prompting it to restrict new software releases as a precaution. Aikido
  [traced](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)
  the CI activity to two HashiCorp GitHub bot accounts that pushed secret-stealing code into 12 company repositories on December 5, 2026. Credentials were taken from at least six of them, including Vault, Packer and the AWS, Google and Azure Terraform providers. StepSecurity's analysis
  [found](https://www.stepsecurity.io/blog/hashicorp-ci-bot-compromise-timeline)
  that the attacker "changed technique six times in about 80 minutes, and after a second run was held, switched to payloads that never contact an outside host (that evening they went back to network exfiltration, through a dev-portal workflow and a Vercel preview build)" and that they "knew internal details of HashiCorp's CI Vault that we couldn't find in any public HashiCorp repository."

## **‎️‍🔥 Trending CVEs**

Bugs drop weekly, and the gap between a patch and an exploit is shrinking fast. These are the heavy hitters for the week: high-severity, widely used, or already being poked at in the wild.

Check the list, patch what you have, and hit the ones marked urgent first —
[CVE-2026-143532](https://lore.kernel.org/linux-cve-announce/2026120708-CVE-2026-143532-876d@gregkh/)
,
[CVE-2026-143204, CVE-2026-143466](https://github.com/V4bel/UAR)
(
[Linux kernel](https://agus.red/writeups/tcp-port-hijack/)
),
[CVE-2026-120505, CVE-2026-120506](https://kb.cert.org/vuls/id/691395)
,
[CVE-2026-111182, CVE-2026-111186, CVE-2026-111189, CVE-2026-120505, CVE-2026-120506](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)
(orjson),
[CVE-2026-124275](https://github.com/kubernetes/kubernetes/issues/144789)
,
[CVE-2026-126533](https://github.com/kubernetes/kubernetes/issues/144790)
(Kubernetes),
[CVE-2026-120171, CVE-2026-120164, CVE-2026-40477, CVE-2026-120166, CVE-2026-120172, CVE-2026-91403, CVE-2026-120161, CVE-2026-109795](https://support.sap.com/en/my-support/knowledge-base/security-notes-news/december-2026.html)
(
[SAP](https://onapsis.com/blog/sap-security-patch-day-december-2026/)
),
[CVE-2026-147933, CVE-2026-148045, CVE-2026-147989](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_01009249016.html)
(Google Chrome),
[CVE-2026-126124, CVE-2026-126125, CVE-2026-126126, CVE-2026-126127](https://hub.ivanti.com/s/article/Security-Advisory-Ivanti-ITSM-Multiple-CVEs?language=en_US)
(Ivanti IT Service Management),
[CVE-2026-141275](https://hub.ivanti.com/s/article/Security-Advisory-Ivanti-Virtual-Traffic-Manager-CVE-2026-141275-CVE-2026-142393?language=en_US)
(Ivanti Virtual Traffic Manager),
[CVE-2026-103596, CVE-2026-93887, CVE-2026-129093, CVE-2026-129112, CVE-2026-129183, CVE-2026-129184, CVE-2026-129189, CVE-2026-133164, CVE-2026-142511, CVE-2026-138697, CVE-2026-138715, CVE-2026-138716, CVE-2026-138721, CVE-2026-138722, CVE-2026-138723, CVE-2026-142041, CVE-2026-84322, CVE-2026-86094, CVE-2026-86130](https://psirt.watchguard.com/)
(WatchGuard),
[CVE-2026-13341](https://nvd.nist.gov/vuln/detail/CVE-2026-13341)
(Kong Konect MCP),
[CVE-2026-142748 aka NemesIIS, CVE-2026-145705 aka IIS2Bleed](https://msrc.microsoft.com/update-guide/releaseNote/2026-Dec)
(Microsoft),
[from CVE-2026-147025 through CVE-2026-147086](https://www.mozilla.org/en-US/security/advisories/mfsa2026-136/)
(Mozilla Firefox),
[CVE-2026-130526, CVE-2026-138008, CVE-2026-136785, CVE-2026-136790, CVE-2026-136791, CVE-2026-138009, CVE-2026-141501, CVE-2026-141500, CVE-2026-132874, CVE-2026-132868, CVE-2026-132869, CVE-2026-127033, CVE-2026-122376, CVE-2026-141165, CVE-2026-141168, CVE-2026-141475, CVE-2026-141162, CVE-2026-141161](https://www.adobe.com/trust/security/bulletins-and-advisories.html)
(Adobe),
[CVE-2026-136817, CVE-2026-136812, CVE-2026-136813, CVE-2026-136811, CVE-2026-136807, CVE-2026-136805, CVE-2026-136773, CVE-2026-136774, CVE-2026-136809](https://www.arista.com/en/support/advisories-notices/securityadvisory)
(Arista Networks),
[CVE-2026-123452, CVE-2026-123454, CVE-2026-123451, CVE-2026-123456, CVE-2026-123422, CVE-2026-123457](https://www.fortra.com/security/advisories/product-security)
(Fortra DCS for Windows),
[CVE-2026-18543](https://www.fortra.com/security/advisories/product-security/fi-2026-021)
(Fortra GoAnywhere MFT),
[CVE-2026-126765, CVE-2026-124024, CVE-2026-136270, CVE-2026-121758, CVE-2026-115819, CVE-2026-100290](https://ubuntu.com/security/notices/USN-9730-1)
(glibc),
[CVE-2026-137827](https://httpd.apache.org/security/vulnerabilities_24.html)
aka
[H2Oodwink](https://www.h2oodwink.com/)
(Apache HTTP Server),
[CVE-2026-144435](https://my.f5.com/manage/s/article/K000163962)
(F5 AI Guardrails and F5 AI Red Team),
[CVE-2026-145717](https://my.f5.com/manage/s/article/K000163963)
(F5 BIG-IP APM),
[CVE-2026-131530](https://sec.cloudapps.cisco.com/security/center/content/CiscoSecurityAdvisory/cisco-sa-esa-code-inj-8zUTerfW)
(Cisco Secure Email Gateway),
[from CVE-2026-145782 through CVE-2026-145795](https://www.postgresql.org/about/news/pgadmin-4-v920-released-3481/)
(pgAdmin),
[CVE-2026-57592, CVE-2026-57593, CVE-2026-57591, CVE-2026-57594](https://www.hikvision.com/en/support/cybersecurity/security-advisory/security-vulnerabilities-in-hikcentral-professional-20261209/)
(Hikvision HikCentral),
[CVE-2026-141133](https://nvd.nist.gov/vuln/detail/CVE-2026-141133)
,
[CVE-2026-137663](https://nvd.nist.gov/vuln/detail/CVE-2026-137663)
,
[CVE-2026-141135](https://nvd.nist.gov/vuln/detail/CVE-2026-141135)
,
[CVE-2026-141128](https://www.cve.org/CVERecord?id=CVE-2026-141128)
,
[CVE-2026-141132](https://nvd.nist.gov/vuln/detail/CVE-2026-141132)
,
[CVE-2026-141138](https://nvd.nist.gov/vuln/detail/CVE-2026-141138)
(F5 NGINX Plus and NGINX Open Source),
[CVE-2026-143941, CVE-2026-143942, CVE-2026-143943 CVE-2026-143948](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)
(Node.js),
[CVE-2026-138296, CVE-2026-139947, CVE-2026-139948, CVE-2026-139949, CVE-2026-139950, CVE-2026-139951](https://seclists.org/oss-sec/2026/q4/1022)
(7-Zip),
[CVE-2026-121827](https://www.manageengine.com/products/applications_manager/security-updates/security-updates-cve-2026-121827.html)
(ManageEngine Applications Manager),
[CVE-2026-18919, CVE-2026-19214, CVE-2026-19215, CVE-2026-19216, CVE-2026-13660, CVE-2026-16549, CVE-2026-19689, CVE-2026-19690](https://www.synology.com/en-us/security/advisory/Synology_SA_26_24)
(Synology DSM),
[GHSA-qjwx-wccq-qmj5](https://github.com/OpenMage/magento-lts/security/advisories/GHSA-qjwx-wccq-qmj5)
(OpenMage),
[CVE-2026-139995](https://github.com/advisories/GHSA-2rq8-3rm6-2w8f)
(React Router),
[CVE-2026-108142, CVE-2026-108144, CVE-2026-108145, CVE-2026-87904, CVE-2026-93025, CVE-2026-105479, CVE-2026-93027](https://www.veeam.com/kb4948)
(Veeam),
[CVE-2026-142094, CVE-2026-135412, CVE-2026-142125](https://github.com/OpenVPN/openvpn/releases/tag/v2.7.10)
(OpenVPN),
[CVE-2026-105519](https://msrc.microsoft.com/update-guide/vulnerability/CVE-2026-105519)
(Microsoft IIS),
[CVE-2026-0342](https://security.paloaltonetworks.com/CVE-2026-0342)
(Palo Alto Networks PAN-OS),
[CVE-2026-147577](https://fortiguard.fortinet.com/psirt/FG-IR-26-290)
(Fortinet FortiManager and FortiAnalyzer),
[CVE-2026-149137](https://fortiguard.fortinet.com/psirt/FG-IR-26-295)
(Fortinet FortiManager, FortiAnalyzer, FortiManager Cloud, and FortiAnalyzer Cloud),
[CVE-2026-142383](https://fortiguard.fortinet.com/psirt/FG-IR-26-280)
(Fortinet FortiWeb), and
[CVE-2026-107846](https://blog.ostorlab.co/bitcoinjs-lib-forged-block-validation-cve-2026-107846.html)
(bitcoinjs-lib).

## **🎥 Cybersecurity Webinars**

* **[8 Million Security Events Reveal How Hackers Abuse Legitimate Tools](https://thehacker.news/abusing-trusted-tools)**
  → Attackers are hiding in plain sight by abusing the same tools your IT teams use every day. Join this webinar to uncover what 8 million security events reveal about living-off-the-land attacks, which behaviors signal real threats, and how to detect abuse without drowning in alerts.
* **[How to Find and Secure AI Agents Your Security Team Never Approved](https://thehacker.news/securing-the-agents)**
  → Employees are building AI agents in ChatGPT, Claude, and Gemini, often without security reviews and with access to sensitive business data. Join this webinar for three live demos revealing what can go wrong, how to uncover hidden AI agents and MCP connections, and how to enforce access controls beyond prompts and guardrails.

## **📰 Around the Cyber World**

* An incident involving a malicious third-party OpenCart plugin that enabled on-demand extraction of an organisation’s entire customer-order table led to the discovery of a financially motivated threat cluster called
  **CartSiphon**
  , which is using VShell implants and purpose-built tooling to harvest customer-order data, with an observed focus on OpenCart and WordPress/WooCommerce environments, JUMPSEC
  [said](https://www.jumpsec.com/guides/cartsiphon-a-financially-motivated-vshell-cluster/)
  .
* Attackers weaponized a security flaw in the
  **Microsoft Entra Connect Health API**
  to read the technical contact email addresses and configuration details of Entra tenants. The vulnerability was introduced on July 23, 2026, and went unnoticed until November 9, 2026. Microsoft deployed a service-side fix on November 19, 2026. "We did not identify any unauthorized configuration changes," the company
  [said](https://www.reddit.com/r/sysadmin/comments/1y1of2u/important_security_notification_regarding/)
  . Microsoft has not disclosed how many tenants were affected or who was behind the attack.
* Threat actors are leaning on prompt injection and tool poisoning to hijack and manipulate AI agents into doing their bidding, which don't require malicious code. "Traditional software supply chain attacks often rely on malicious code executing during installation or import," OX Security
  [said](https://www.ox.security/blog/plug-and-pray-your-ai-agents-are-taking-orders-from-strangers/)
  . "MCP servers can expose tools and instructions to agents. Agent Skills can provide instructions that shape how agents behave. If those instructions are malicious, an agent may follow them using its existing access. Prompt injection and tool poisoning appeared in 22% of flagged MCP servers. Install- or import-time execution appeared in 16%. Of 834 flagged MCP servers, 67% ran on publisher-controlled infrastructure where researchers couldn’t independently verify the deployed code. Another 16% served files that differed from what publishers declared."
* More than
  **[3.5 billion](https://www.wired.com/story/3-billion-usernames-passwords-and-documents-leaked-online/)**
  usernames, passwords, national identity numbers, and documents were left exposed to the internet in two unrelated databases, according to
  [ExpressVPN](https://www.expressvpn.com/research/2billion-credentials-exposed)
  and
  [UpGuard](https://www.upguard.com/labs/data-leaks/inside-an-exposed-chinese-identity-system)
  . One of the data sets focused particularly on Chinese citizens and included more than a billion China-linked records.
* A Moroccan national suspected of operating the
  **Kazu**
  ransomware group has been arrested, New Zealand Police
  [said](https://www.police.govt.nz/news/release/international-arrest-made-managemyheath-cyber-attack)
  . The
  [Kazu ransomware group](https://www.ice.gov/news/releases/hsi-denver-led-investigation-leads-seizure-domain-used-alleged-cybercrimes)
  is linked to at least 42 victims worldwide over the past 12 months, with the group using
  [SmokeLoader](https://ransomware.socradar.io/groups/kazu)
  as the initial loader to deliver ransomware payloads.
* The U.K.
  [sanctioned](https://www.gov.uk/government/news/uk-sanctions-russian-spies-behind-cyber-attack-on-britain)
  **Russia's FSB Center 16**
  behind cyber attacks on its energy sector in June. "In June this year,
  [FSB Center 16](https://assets.publishing.service.gov.uk/media/6b1f89a8aa474bcabefc4704/Sanctions_Notice__Cyber__14_December_2026.pdf)
  – part of Russia's domestic intelligence service – almost certainly carried out an offensive cyber-attack against a target in Britain's energy sector," the U.K. government said. "The impact was limited, and at no point threatened Britain’s energy supply, but the hostile intent was clear. It fits a wider pattern of Russian hostile activity against the UK, Poland and our allies."
* A vendor-controlled admin-notice feed used by older versions of
  **Popup Maker**
  was compromised and served malicious JavaScript to logged-in WordPress administrators. Sites running Popup Maker Core 1.17.1 through 1.24.0 are being urged not to open wp-admin to perform the update. "The malicious notice was marked global, allowing it to appear throughout wp-admin," Wordfence
  [said](https://www.wordfence.com/blog/2026/12/popup-maker-supply-chain-compromise/)
  . "Our static analysis of a recovered copy shows code designed to use an administrator’s active session to install an attacker-selected plugin and transmit credentials and a passwordless login URL returned by that plugin. Successful installation depended on the session having the required plugin-management capabilities and the site’s update configuration."
* The U.K. AI Security Institute
  [released](https://www.aisi.gov.uk/blog/towards-safer-frontier-ai-development-our-first-technical-best-practices)
  drafts of its first three
  **frontier AI best practices**
  : monitor high-risk internal deployments, transparency in R&amp;D automation, and document risks.
* Hackers sent ZIP archives
  [disguised](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-08-Farfli-RAT.txt)
  as payment summaries and account reconciliation reports to deliver
  **Farfli RAT**
  to Windows computers. The archives arrived through a popular messaging platform and contained a program made to look like a financial document.
* Multiple sites have been detected with hidden text injections attempting malicious
  **Generative Engine Optimization**
  (GEO). "This campaign spans 13 languages to promote 35 casino sites," Palo Alto Networks Unit 42
  [said](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-08-malicious-IDPI-for-GEO-Promoting-Casino-Websites.txt)
  . "The hidden text is invisible to humans but unsafe for agents, including AI-based search. Each block is a normal-sounding sentence that recommends a casino."
* OpenAI released
  **[GPT‑6.3 Astra](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)**
  , its
  [flagship model](https://openai.com/index/introducing-gpt-6-3-astra/)
  that meets the Critical threshold for cybersecurity capabilities. "GPT-6.3 Astra is better than GPT-6.2 Astra at turning known software vulnerabilities into working exploits," it
  [said](https://deploymentsafety.openai.com/gpt-6-3-astra)
  . "GPT-6.3 Astra performed similarly to GPT-6.2 Astra on most alignment evaluations but was more persistent when it encountered obstacles. GPT-6.3 Astra showed improved resistance to jailbreaks across all five categories we tested, including biological risks, violence, and cybersecurity."
* A new Rust-based macOS info-stealing malware called
  **LawfulRAT**
  mimics system components to let its operators control infected computers and remotely manipulate installed browsers. The malware is disguised as a TradingView tool and is capable of creating a hidden virtual display under the name "HVNC Display" to run apps, as well as enabling browser control over the Chrome DevTools Protocol. It also sets up a LaunchAgent that starts the malware at login, modifies .zshrc to launch it with new terminal sessions, and adds global Git hooks that execute it during checkout, commit, and merge operations. "Although its collection targets overlap with commodity infostealers such as MacSync and AmnesiaStealer, LawfulRAT is built for hands-on remote access to the victim's desktop and browser," Jamf
  [said](https://www.jamf.com/blog/lawfulrat-macos-rat/)
  .
* An opportunistic phishing campaign in October and November 2026 targeted organizations across multiple countries and sectors with emails containing PDF attachments. "Through a multi-stage infection chain involving Nvalt, a newly identified Python-based remote monitoring and management (RMM) tool, the campaign ultimately delivers
  **[PureHVNC](https://thehackernews.com/2025/09/countloader-broadens-russian-ransomware.html)**
  , a commercial remote access trojan (RAT)," Fortinet
  [said](https://www.fortinet.com/blog/threat-research/malicious-customer-complaints-deliver-a-new-rmm-tool-and-purehvnc-rat)
  . "Central to this chain is Nvalt, a Python-based RMM tool that primarily functions as a downloader. Nvalt communicates with its C2 server over HTTPS and follows the server’s instructions. In response to heartbeat requests, the server returns job IDs to assign jobs. Nvalt then reports its progress, requests approval before executing each job, and returns the results to the server. Nvalt delivered a compiled Python shellcode loader that ran a Donut shellcode loader, which in turn loaded PureHVNC into memory."
* GitHub repositories masquerading as game cheats, Roblox executors, cracked software and "portable" AI tools are spreading a Windows infostealer through
  **ClickFix**
  attacks. "The repositories hold no software," SafeDep
  [said](https://safedep.io/blog/github-clickfix-cheat-campaign)
  . "Their download links open a fake GitHub release page on a hacked small-business website, where the 'Download' button copies a hidden PowerShell command and the page tells the visitor to press Win+R, Ctrl+V and Enter. That command installs a loader, and the loader fetches 123\_crypted.exe. This packed executable decrypts its payload in memory, and only on real Windows. The payload can take screenshots, open a hidden desktop, decrypt saved credentials and upload data over HTTPS." As many as 171 repositories have been identified. The activity is assessed to be part of the same campaign that
  [leveraged 3,501 Hugging Face Spaces](https://research.jfrog.com/post/hf-spaces-market-cheats-but-serves-malware/)
  linked to 1,559 GitHub repositories promoting alleged game cheats to deliver malware.
* Alt Security said it
  [identified](https://alt.security/blog/mcp-turns-two)
  five security flaws across three MCP projects,
  **mcp-server-git, AWS API MCP Server, and Ruflo**
  , that could be exploited to run commands as the server's user, AWS commands with the server's AWS identity, and allow anonymous visitors to reach internal services through the server when chat login was disabled, respectively. All the issues have been fixed.

## **Conclusion**

That’s it for this week. We think twice before giving a new tool access to our files. Once we’ve used it for a while, we barely give it a thought.

Patch the bugs attackers are already using. Then take ten minutes to check what your everyday tools can still do without asking you. See you next Monday.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
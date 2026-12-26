---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-26T01:14:43.246252+00:00'
exported_at: '2026-12-26T01:14:44.888385+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/recap-wechat-0-click-microsoft-365.html
structured_data:
  about: []
  author: ''
  description: Catch up on the latest cybersecurity news, including Microsoft 365
    spoofing, a 24-year-old Oracle flaw, WeChat spyware, and AI-powered cyberattacks.
  headline: '⚡ Recap: WeChat 0-Click, Microsoft 365 Spoofing, Redis Hack, AI Passcode
    Guessing and More'
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/recap-wechat-0-click-microsoft-365.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: '⚡ Recap: WeChat 0-Click, Microsoft 365 Spoofing, Redis Hack, AI Passcode Guessing
  and More'
updated_at: '2026-12-26T01:14:43.246252+00:00'
url_hash: 2bfa370fefb6ac67b021e14652b2e367fa8f677f
---

Somewhere in an old database, a security bug survived for 24 years. That's a long time for something nobody wants to find. And now that it's public, people are already poking at it.

The newer stuff isn't much more reassuring. A job interview can end in a company breach. An official software download can come with malware. Even a simple friend request can put a phone at risk without the owner doing much of anything. Then there are the emails that pass security checks despite coming from someone they shouldn't.

What's odd about this week is how much trouble starts with perfectly normal online activity. Nothing looks particularly wrong until someone digs a little deeper. By then, there may already be some cleaning up to do.

Here's what caught our attention this week.

## **⚡ Threat of the Week**

**[Microsoft 365 Flaw Lets Attackers Spoof Over 100 Brands and Bypass Email Authentication](https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html)**
— Microsoft addressed a flaw that allowed attackers to impersonate over 100 trusted brands, including GitHub, Cisco, Accenture, Hilton, American Airlines, and UBS, in a months-long malicious campaign that abused Microsoft 365 to bypass email authentication checks and land on users' inboxes. The campaign has been codenamed SoftSeal by Guardio. The attacker attempts to trick Microsoft into relaying a message claiming to be from a domain the attacker doesn't own.

[![Another Week of Critical CVEs](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjkY33BHGPJQi7XUQlmR30KIdsYRx9TW99FJYKWp3b8UlRPQ0NgdJHbZQFkRSBLUiQS2lIwt2wLaWyoztVyv2L72fmoD9_F11BRbeE501QrjLh3pjMyvPHIYW8NK_XXv3w2-2fIY_mbOzTls7h9Jf7eUA48dW9bVPhhZa-wX_A_RRuL1Ou0jDWpR6caZloN/s1600/RECAP.png "Another Week of Critical CVEs")

## Another Week of Critical CVEs. What Do You Do Before the Patches Land?](https://thehackernews.uk/exposure-closure-cisos)

A fix can wait on testing, a maintenance window or a third party. Before Remediation Lands, a guide by Picus CTO Volkan Erturk, shows how to reduce the attackers' opportunity window now with controls you already own, and how to prove the mitigation holds while the patch is on its way.

## **🔔 Top News**

* **[Oracle Fixes Critical Database Bug Lurking Since 2002](https://thehackernews.com/2026/12/24-year-old-oracle24shell-database-flaw.html)**
  — Oracle has patched a critical flaw that could allow attackers to remotely execute code without a database username or password. The vulnerability, tracked as CVE-2026-127507, has been dubbed Oracle24Shell. The flaw has been traced back to Oracle Database 9.2.0.1, released in 2002. Threat intelligence firm Lupovis has since
  [revealed](https://www.lupovis.io/blog/oracle24shell-cve-2026-127507-what-we-know-virtual-patch#is-oracle24shell-exploited-in-the-wild)
  that it's seeing probes for the flaw against its sensors from over 51 different IP addresses. No successful exploitation has been reported as of writing.
* **[Patched Zero-Click Exploit Targets WeChat Android App](https://thehackernews.com/2026/12/candiru-linked-wechat-exploit-enabled.html)**
  — The Citizen Lab disclosed details of a now-patched zero-click remote code execution exploit that targeted WeChat and Weixin's Android apps via friend requests. The activity, referred to as
  [BADFRIEND](https://www.wired.com/story/a-malicious-friend-request-could-hack-wechat-accounts-with-zero-clicks/)
  , has been attributed to Israeli spyware company Candiru. It chains together six flaws to gain attacker remote code execution on the victim's phone. "The exploit leverages WeChat's friend-request flow to gain access to the full privileges of the app," the Citizen Lab said. "The only action required from the victim was opening (or foregrounding) WeChat's app." It's suspected that it may have been used for development, testing, or product demonstrations of the WeChat exploit, with the exploit fired at phone numbers in Israel, Finland, China, and Yemen. "The visual design of the WeChat panel and the incredibly verbose nature of its logging raises the possibility that this implementation of the exploit chain may have been AI assisted," Citizen Lab said. "To our knowledge, this is the first public signal that well-known mercenary spyware companies are using LLMs."
* **[1Password Links November Breach to Fake Job Interview](https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html)**
  — 1Password revealed that attackers who broke into its systems last month first breached a developer's personal computer with malware as part of a fake job interview for a backend engineering role at a large European fintech company. The recruiter is said to have approached the 1Password developer in early November 2026 via LinkedIn and instructed them to complete a live coding challenge that involved downloading a repository. "While exploitation occurred on a personal device, our investigation indicates that the threat actor leveraged an established SSH connection to pivot to the developer's 1Password Linux device which only had partial security tooling deployed," 1Password said. "This compromise enabled the threat actor to steal the developer's 1Password GitHub CLI OAuth token for our internal GitHub organization." Armed with the token, the attacker escalated their access and stole a limited amount of customer account information from a subset of its customers. The activity has not been attributed to any known threat actor or group.
* **[Cisco Discloses New Flaw Under Attack](https://thehackernews.com/2026/12/cisco-discloses-actively-exploited-cvss.html)**
  — Cisco disclosed an actively exploited security flaw impacting Secure Firewall Adaptive Security Appliance (ASA) Software and Secure Firewall Threat Defense (FTD) Software (CVE-2026-131524, CVSS score: 10.0) that could allow an unauthenticated, remote attacker to execute arbitrary code on an affected device. Interestingly, the software releases that fix it came out in September 2026 as part of a Cisco security hardening release. However, Cisco went public with the vulnerability only last week. On December 16, 2026, Censys
  [counted](https://censys.com/advisory/cve-2026-131524/)
  about 132,000 hosts running ASA or FTD software.
* **[Germany Sends Android Alerts to Keenadu Malware Victims](https://thehackernews.com/2026/12/germany-sends-security-alerts-to.html)**
  — Germany's Federal Office for Information Security (BSI) sinkholed infrastructure associated with an Android malware called Keenadu and began using the channel to display pop-up warnings to users with infected devices. It's unclear how many devices have been affected by the malware and what percentage of that Android gear has been served the alert, although a report from Kaspersky in 2026 found more than 220,000 infected devices in the first ten months of 2026.
* **[Malware Found in Mailbird Official Downloads](https://thehackernews.com/2026/12/malware-found-in-official-mailbird.html)**
  — Certain copies of the Windows installer and in-app update for Mailbird Next version 4.38.2 were found to contain malware that could give an attacker access to infected computers. "All potentially impacted customers have been informed, although it's important to note that using version 4.38.2 does not by itself mean your computer was infected," Mailbird said. "No users on Mac or mobile were affected." Mailbird has released a 4.39.1 patch for Windows that "automatically detects, informs impacted users, and removes malware components it finds on the computer."
* **[Redis Development Systems Hacked](https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html)**
  — Redis replaced its package signing key after an attacker
  [ran unauthorized code](https://www.aikido.dev/blog/redis-github-accounts-compromised)
  on its
  [build systems](https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline)
  , leaked credentials and copied backups. The intrusion began on December 13, 2026, when the attacker breached a system Redis uses to track software test results and read credentials with a compromised key. The next day, compromised GitHub tokens allowed the attacker to push malicious workflows into public and internal Redis repositories. "The workflows ran in internal repositories and exposed a limited number of credentials," Redis
  [said](https://redis.io/blog/security-incident-redis-development-systems-122026/)
  . "We also confirmed that the attacker retrieved 8.4 MB of backup data from a small set of 26 entry-level Redis databases purchased through third-party services in Redis-managed storage. The attacker did not modify, replace, or publish any Redis software."

## **‎️‍🔥 Trending CVEs**

Bugs drop weekly, and the gap between a patch and an exploit is shrinking fast. These are the heavy hitters for the week: high-severity, widely used, or already being poked at in the wild.

Check the list, patch what you have, and hit the ones marked urgent first —
[CVE-2026-126533](https://research.jfrog.com/post/garbage-in-tokens-out/)
(Kubernetes),
[CVE-2026-65320](https://rahulkarne.com/#/cve/CVE-2026-65320)
(fastcore),
[CVE-2026-127507](https://www.zerodayinitiative.com/advisories/ZDI-26-1268/)
aka
[Oracle24Shell](https://xint.io/blog/oracle24shell-remote-code-execution)
(Oracle),
[CVE-2026-79062](https://kb.cert.org/vuls/id/171529)
(MediaTek Wi-Fi Access Point driver),
[CVE-2026-132152, CVE-2026-132179, CVE-2026-132183, CVE-2026-132184, CVE-2026-132186, CVE-2026-132187, CVE-2026-132188, CVE-2026-132189, CVE-2026-132190, CVE-2026-132191](https://kb.cert.org/vuls/id/690630)
,
[CVE-2026-132192](https://kb.cert.org/vuls/id/368168)
(SmartOS),
[CVE-2026-125350](https://support.apple.com/en-us/100100)
(Apple iOS, iPadOS, macOS Golden Gate, visionOS, and Safari 27.3),
[CVE-2026-150126, CVE-2026-150290, CVE-2026-150291](https://aws.amazon.com/security/security-bulletins/2026-216-aws/)
(AWS Defect Detection Application),
[GHSA-9qx2-v93v-6hh8, GHSA-q8jp-jrgg-wq7w, GHSA-36c5-qm92-2fc5, GHSA-686g-x7hq-qvqf, GHSA-chwp-3pfw-qxhq](https://github.com/owasp-modsecurity/ModSecurity/security/advisories)
(ModSecurity),
[CVE-2026-153134, CVE-2026-153207, CVE-2026-153241, CVE-2026-153227, CVE-2026-153324, CVE-2026-153226, CVE-2026-153268, CVE-2026-153270, CVE-2026-153124, CVE-2026-153315, CVE-2026-153260, CVE-2026-153100, CVE-2026-153102, CVE-2026-153115, CVE-2026-153117, CVE-2026-153119, CVE-2026-153280, CVE-2026-153281, CVE-2026-153284, CVE-2026-153285, CVE-2026-153299, CVE-2026-153172](https://chromereleases.googleblog.com/2026/12/stable-channel-update-for-desktop_0515809033.html)
(Google Chrome),
[CVE-2026-145930](https://agus.red/DirtyWrap)
aka DirtyWrap (Linux kernel),
[CVE-2026-154269](https://www.drupal.org/sa-core-2026-020)
,
[CVE-2026-154272](https://www.drupal.org/sa-contrib-2026-0417)
(Drupal),
[CVE-2026-151084](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-4-released/)
(Image::ExifTool and GitLab CE/EE),
[CVE-2026-151754](https://trust.barracuda.com/security/cve-2026-151754)
(Barracuda ESG),
[CVE-2026-143945](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability)
(Node.js),
[CVE-2026-152070, CVE-2026-152072, CVE-2026-152073, CVE-2026-152074, CVE-2026-152075, CVE-2026-152076, CVE-2026-152077, CVE-2026-152078, CVE-2026-152079, CVE-2026-155513, CVE-2026-152080](https://security-advisory.acronis.com/advisories)
(Acronis Backup plugin for cPanel &amp; WHM and Plesk),
[CVE-2026-128955, CVE-2026-128953](https://www.dell.com/support/kbdoc/en-us/000543474/dsa-2026-553-security-update-for-dell-system-update-dsu-vulnerabilities)
(Dell System Update),
[CVE-2026-138442, CVE-2026-133518, CVE-2026-129922](https://support.servicenow.com/kb?id=kb_article_view&amp;sysparm_article=KB3241765)
(ServiceNow AI Platform),
[CVE-2026-152654](https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0024)
(SonicWall SMA 1000 Series),
[CVE-2026-149556, CVE-2026-149557, CVE-2026-149558, CVE-2026-149568, CVE-2026-149559, CVE-2026-149565](https://support.broadcom.com/web/ecx/support-content-notification/-/external/content/SecurityAdvisories/0/39937)
(Broadcom VMware ESX, vCenter, Workstation, Fusion, and Remote Console),
[GHSA-6g5v-v6mm-qqfv](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv)
(LiteLLM),
[CVE-2026-146888, CVE-2026-146879, CVE-2026-146868, CVE-2026-146859, CVE-2026-146857, CVE-2026-155117, CVE-2026-155111 and CVE-2026-155112, CVE-2026-155121, CVE-2026-155120](https://www.mitel.com/support/security-advisories/mitel-product-security-advisory-misa-2026-0015)
(Mitel MiCollab and MiVoice Business Solution Virtual Instance),
[CVE-2026-123882, CVE-2026-123897, CVE-2026-123883, CVE-2026-59455, CVE-2026-59469, CVE-2026-59484, CVE-2026-59486, CVE-2026-59490, CVE-2026-59491, CVE-2026-59493, CVE-2026-59497, CVE-2026-123886](https://spring.io/security)
(Spring),
[CVE-2026-150577, CVE-2026-150543, CVE-2026-150536](https://trafficserver.apache.org/security-2026-12.html)
(Apache Traffic Server),
[CVE-2026-154961](https://github.com/xwiki/xwiki-platform/security/advisories/GHSA-5h3w-2vfr-q9vr)
(XWiki),
[CVE-2026-155756](https://www.connectwise.com/company/trust/security-bulletins/2026-12-18-r1soft-vulnerability-bulletin)
(ConnectWise R1Soft and Continuity Backup),
[CVE-2026-127507, CVE-2026-127506, CVE-2026-127508](https://aws.amazon.com/security/security-bulletins/2026-225-aws/)
(Amazon RDS for Oracle),
[CVE-2026-145795](https://paxleysoftware.com/insights/cve-2026-145795-pgadmin4-copy-encoding-rce)
(pgAdmin), and
[CVE-2026-127227](https://access.redhat.com/security/cve/cve-2026-127227)
(Keycloak).

## **🎥 Cybersecurity Webinars**

* **[See 3 Live Demos of How Business-Built AI Agents Create Security Risks](https://thehacker.news/securing-the-agents)**
  → Business-built AI agents can inherit employee permissions, creating security blind spots that traditional controls may miss. Join this webinar for three live demonstrations of AI agent security failures, practical authorization strategies, and a configuration checklist to help identify and address agent access risks.

## **📰 Around the Cyber World**

* On December 20, 2026, AI service desk
  **Thread**
  [disclosed](https://status.getthread.com/)
  unauthorized activity targeting its production environment, causing it to take the platform offline. The activity originated from the IP address "47.74.8[.]171." "Our engineering and security teams have a phased recovery plan in place and are working to restore Thread services safely," Thread said. "We expect services to begin restoring over the next 8 to 12 hours, starting with critical communication pathways."
* Quantum identified previously unknown vulnerabilities affecting
  **CatDV Server**
  that were exploited during a security incident involving a customer running CatDV Server 10.8.0. "The investigation indicates that attackers exploited a vulnerability in CatDV to create unauthorized administrator user accounts, which they subsequently used to obtain authenticated access to the application," Quantum
  [said](https://www.quantum.com/en/service-support/security-bulletins/)
  .
* Between 16 and 18 December 2026, an unknown threat actor used stolen
  **ScyllaDB**
  credentials to read secrets stored in its cloud accounts and to open network access to a limited number of customer clusters. "On some of those clusters, it then read data," ScyllaDB
  [said](https://www.scylladb.com/2026/12/19/scylla-cloud-security-incident/)
  . "We notified all 11 of those customers about the data breach. The access the attacker opened in our accounts has been removed, and the ScyllaDB-managed credentials have been rotated."
* A GitHub account named massimotest2028 was
  [observed](https://www.ox.security/blog/fork-pull-requests-build-secrets-aws-credentials/)
  opening 20 pull requests against 11 public repositories (Gemini CLI, Supabase, MUI, Chakra UI, tRPC, Excalidraw, nodejs.org, and Strapi) between December 18 and 19, 2026. "In gemini-cli and genesis-world, the attacker's code ran inside a GitHub Actions job that held secrets, and each job left an encrypted file in a public workflow artifact that is still downloadable," StepSecurity
  [said](https://www.stepsecurity.io/blog/massimotest2028-pull-request-ci-attack)
  . In the case of gemini-cli and genesis-world, the GitHub Actions runs leaked GEMINI\_API\_KEY and GENESIS\_REPO\_CONTENTS\_READ\_ONLY\_ACCESS\_TOKEN, respectively, while encrypted data from Supabase, Excalidraw, tRPC, MUI, Chakra UI, nodejs.org and Strapi were uploaded to ntfy.sh. "The attacker finds a command that the project's automation runs on every pull request, such as npm run build for a preview deploy or a test script in CI," SafeDep
  [said](https://safedep.io/blog/fork-pull-request-secret-theft-gemini-cli-supabase)
  . "The pull request points that command at a new script. The script collects secrets, encrypts them and sends them out. Supabase, tRPC, Chakra UI, Excalidraw, nodejs.org and Strapi use Vercel to build a preview of every pull request. MUI uses Netlify. Both services build pull requests from forks, so the attacker only had to change the build command." Since then, SafeDep
  [reported](https://safedep.io/blog/fork-pull-request-attack-returns-trpc-chakra-ui-genesis)
  that a new GitHub account, nespresso2020, opened 14 pull requests against 11 open-source projects in three hours on December 20, 2026. However, no secrets were stolen this time.
* Akamai said it's investigating a "limited, unauthorized access" to its
  **Akamai Guardicore environment**
  . "There is no evidence of unauthorized access to any customer environment, or that any other Akamai services are involved. Akamai has already contacted Akamai Guardicore customers and is taking additional steps to ensure the continued normal operation of Guardicore customer services," it
  [said](https://www.akamaistatus.com/incidents/pzz0wgbr70h6)
  .
* A new report from STAR Labs has uncovered
  **[BTMOB](https://thehackernews.com/2026/05/grandoreiro-malware-and-btmob-rat.html)**
  Android malware samples from December 2026 that make use of Brazilian lures and hide the trojan behind
  [CyberArmor](https://github.com/VexoraWebServices/CyberArmor)
  , an open-source Android APK hardening and reinforcement toolkit. "They took CyberArmor, a public hardening tool, switched off all of its runtime checks and used it only to encrypt the RAT’s dex files and assets," STAR Labs
  [said](https://starlabs.sg/blog/2026/12-keep-calm-and-cyberarmor-on-the-keys-in-the-door/)
  . "That hides BTMOB from a quick look at the APK, but not from analysis: the KEK ships inside the APK, right after a fixed marker, so one short script unpacks every sample."
* **GitHub**
  said it's adding a new post-quantum secure SSH key exchange algorithm, known alternately as sntrup761x25519-sha512 and sntrup761x25519-sha512@openssh.com, to our SSH endpoints for accessing Git data. "This only affects SSH access and doesn’t impact HTTPS access at all," GitHub
  [said](https://blog.github.com/engineering/platform-security/post-quantum-security-for-ssh-access-on-github/)
  . "These changes will keep your data secure both now and far into the future by ensuring they are protected against future decryption attacks carried out on quantum computers."
* In a related development,
  **GitLab**
  .com has also added support for post-quantum SSH keys. "It pairs a new post-quantum algorithm, ML-KEM or ML-DSA, with a classical one. An attacker has to break both, so you stay protected even if a flaw turns up in the newer algorithm," GitLab
  [said](https://about.gitlab.com/blog/gitlabcom-now-supports-post-quantum-ssh/)
  .
* **Hugging Face**
  has rotated the SSH host keys of hf.co (Git over SSH), ssh.hf.space (Spaces) and ssh.hf.jobs (Jobs) to support post-quantum cryptography. The changes took place on December 9, 2026, at 9 a.m. UTC. "hf.co, ssh.hf.space and ssh.hf.jobs refuse RSA signatures with SHA-1 (ssh-rsa)," the company
  [said](https://huggingface.co/blog/ssh-post-quantum)
  . RSA keys of any size keep working: every OpenSSH client since 7.2 (2016) signs them with SHA-2 (rsa-sha2-256 or rsa-sha2-512). Only older clients, or libraries that always sign with SHA-1, are affected."
* **Binance**
  outlined a roadmap to defend against the threat posed by quantum computing by unveiling a post-quantum roadmap. "By January 31, 2027, Binance.com will complete post-quantum upgrades to selected secure connections and internal key-management systems using ML-KEM and ML-DSA," the world's largest crypto exchange
  [said](https://www.binance.com/en/post-quantum-security)
  . "Binance is targeting the end of March 2027 to move all eligible cold-wallet operations, including bitcoin and other major coins, to single-use addresses, reducing public-key exposure where networks support this protection."
* **Microsoft**
  , for its part, has moved up its timeline to transition critical products and services to post-quantum cryptography and hybrid cryptography from 2029 to the end of 2027. "We are facing an AI-accelerated threat landscape – increased vulnerabilities, rapid exploitation, autonomous attacks, and now cryptographic risk," Microsoft
  [said](https://www.microsoft.com/en-us/security/blog/2026/12/18/accelerating-the-transition-to-stronger-cryptography/)
  . "While quantum computing advancements were the initial driver, and PQC the solution, this new AI risk solidifies the need to move to PQC more quickly and implement hybrid cryptography." The tech giant is expected to provide an update on its plan and roadmap in late January 2027. It has also joined the Post-Quantum Cryptography Alliance (
  [PQCA](https://pqca.org/)
  ), a Linux Foundation project established in 2024 to establish "high-assurance software implementations of standardized algorithms" and change cryptographic algorithms without having to rewrite applications.
* Anthropic said it's expanding safeguards on the use of
  **Claude for AI research**
  , adding it will block LLM pretraining research starting with its next Opus model. "We aren't blocking all AI research. Coding and machine-learning work on models other than LLMs (e.g., financial models, recommendation systems, or fraud prevention tools) aren't targeted," it
  [said](https://www.anthropic.com/news/expanding-safeguards-ai-research)
  . "We expect this approach to be unpopular, and we know it's already frustrated some of our customers. But we think it's the right thing to do for safety, and an important way to reduce the risks of accelerating AI development."
* JPCERT/CC has disclosed attacks mounted by the North Korea-linked
  **[Kimsuky](https://thehackernews.com/2026/05/kimsuky-deploys-httpspy-expands-arsenal.html)**
  group targeting Japanese organizations in October 2026. "In the observed attacks, spear-phishing emails with spoofed sender information were sent to the targets," JPCERT/CC
  [said](https://blogs.jpcert.or.jp/en/2026/12/kimsuky.html)
  . "The emails included a link to a cloud storage service hosting a compressed archive. Extracting the downloaded archive revealed a shortcut (LNK) file with a PDF icon. Executing this shortcut file leads to malware infection." Some of the
  [spear-phishing campaigns](https://www.enki.co.kr/jp/media-center/blog/inside-kimsuky-s-abuse-of-legitimate-remote-control-tools-across-northeast-asia)
  against South Korean and Japanese targets in the first half of 2026 have also led to the deployment of Chrome Remote Desktop and
  [AnyDesk](https://asec.ahnlab.com/jp/88519/)
  to establish persistent remote access, while simultaneously deploying PowerShell scripts that steal data from the host.
* Suspected
  **Chinese threat actors**
  have created an "
  [elaborate web of fake firms](https://www.memeticwarfare.io/p/guest-post-chinese-virtual-espionage)
  " with job opportunities aimed at luring current and former U.S. officials into revealing government secrets, CNN
  [reported](https://edition.cnn.com/2026/11/23/us/chinese-spies-job-listings-national-security-invs)
  . The U.S. Federal Bureau of Investigation (FBI) seized 13 websites tied to fake consulting firms in June 2026. China has denied the allegations.
* Apiiro said it discovered in a public GitHub repository ("headhunter705/log-server") the source code of the payload server that delivers stealer malware as part of the
  **[Contagious Interview](https://thehackernews.com/2026/12/fbi-exposes-north-korea-linked-fake.html)**
  campaign. The server looks like a harmless IP-lookup service, but has a dashboard with no password where the operators decide which candidates get a stealer malware called OtterCookie. "The log behind that code was left open, with entries from 5,691 distinct IP addresses and keyboard input stored for at least 89 of them," Apiiro
  [said](https://apiiro.com/blog/north-korean-hackers-keylogger-database)
  . "Git history and npm records tie the server, its keylogger, a fake CRM take-home and a wallet-stealing chess game to the same authors. The keylogger's author tested it against Astrill VPN exits."
* Three Venezuelan men,
  **Marcos Rodriguez-Sanchez, Deneiker Ramon Sanchez-Baracho, and Edison J. Inozoa-Navarro**
  , have been
  [sentenced](https://www.justice.gov/usao-sdin/pr/three-venezuelan-aliens-sentenced-federal-prison-atm-jackpotting-scheme)
  in the U.S. to between one year and 13 months in prison for their roles in an ATM jackpotting conspiracy at Crane Federal Credit Union branches in Indiana. In October 2025, they used a master key to open three ATMs and tamper with their hard drives, but the scheme failed, and the defendants were unable to obtain any cash.
* The U.S. Financial Crimes Enforcement Network (FinCEN) said it received nearly 5 million Bank Secrecy Act (BSA) reports in 2025 totaling
  **nearly $950 billion**
  in suspicious activity. "Of these, ~2.3 million BSA reports totaling ~$319 billion in value noted identity-related suspicious activity. Identity-related BSA reports accounted for 46% of all BSA reports submitted in 2025," FinCEN
  [said](https://www.fincen.gov/sites/default/files/100/FTA-Fraud-Dominates-Threat-Landscape.pdf)
  . "Of all identity-related BSA reports identified in 2025, typologies associated with fraud were the most prevalent, representing ~2 million BSA reports totaling ~$243 billion in suspicious activity – 83% of all identity-related volume and 66% of all identity–related value in 2025."
* The U.K. Information Commissioner's Office (ICO) said the number of reported hacks involving personal information has reached
  **3,270**
  for the first nine months of 2026. "The figures include a record 1,371 cyber incidents reported between July and September 2026, the highest quarterly total since our current records began in 2019," the ICO
  [said](https://ico.org.uk/about-the-ico/media-centre/news-and-blogs/2026/12/2026-set-to-be-record-year-for-cyber-attacks-involving-personal-data/)
  . "This was more than 80% higher than the same quarter in 2025 and surpassed the previous quarterly record of 1,127 reports, set in the second quarter of 2023."
* GitHub had added
  **weak and classical cryptography alerts**
  to AI Scan to better equip developers to move to post-quantum cryptography. "Each alert points to the relevant code or configuration, explains why AI Scan flagged it, and recommends what to investigate or change," GitHub
  [said](https://blog.github.com/changelog/2026-12-18-ai-scan-support-for-cryptographic-strength-and-pqc-migration-alerts-public-previ/)
  . "Review the findings in your repository code scanning alerts to prioritize fixes and migration work. The alerts are a starting point, not a complete cryptographic inventory or a compliance assessment.
* AT&amp;T has agreed to pay
  **$59 million**
  to
  [settle allegations](https://www.reuters.com/world/att-pays-59-million-settle-state-lawsuits-over-data-breaches-2026-12-17/)
  from 43 state attorneys general in the U.S. that it failed to protect customer data from two security breaches in 2019-2020 and April 2024. The company has also agreed to strengthen its data security practices, including its incident response and data loss prevention practices, and provide annual training on protecting customers' personal information.
* The Wall Street Journal reported that
  **U.S. banks**
  are facing AI-fueled cyber attacks from China and other state actors, citing people familiar with the matter. "The attacks appear to involve efforts to break into bank infrastructure as part of a broader campaign to gather intelligence on the U.S. financial system or even stand ready to disrupt it in a conflict," it
  [said](https://www.wsj.com/finance/banking/banks-facing-ai-fueled-cyberattacks-suspected-from-china-state-actors-043d9930?st=ytPCYW)
  . "Some of the attacks against banks appear to originate from Russia and North Korea."
* OpenAI's
  **GPT-6.3 Astra**
  model can infer some four-digit iPhone passcodes from videos showing thumb movements but not the screen, according to a
  [small test](https://x.com/Intelligence_ai/status/2132995321836052915)
  by benchmarking platform Intelligence. In tests with five videos, the model identified the correct passcode within ten guesses in four cases. It's worth noting that these were guesses generated by the model, not attempts entered on an iPhone. Gemini 4 Neon identified the correct passcode within ten guesses in one of the five videos. Claude Opus 5.5 failed to identify any of the codes.
* Russian special services have attempted to hijack the Signal accounts of employees of the Finnish government, societal influencers, and private companies of interest. "Intelligence-gathering in instant messaging applications has increased in 2026, targeting employees of the Finnish government, societal influencers, and private companies of interest to foreign intelligence services," the Finnish Security and Intelligence Service (SUPO)
  [said](https://supo.fi/en/-/state-intelligence-gathering-in-messaging-applications-has-increased)
  . "SUPO is aware of several phishing campaigns during which Russian intelligence services have attempted to gain access to the accounts of Finnish users on instant messaging platforms. The attackers have targeted especially persons working in foreign and security policy in central government and the management of defense companies in the private sector."
* Block has been
  [fined](https://www.justice.gov/usao-sdny/pr/cash-app-operator-block-charged-violating-bank-secrecy-act)
  **nearly $1 billion**
  for allowing Cash App to become "a fast lane for dirty money" and conduct billions of dollars of suspicious or criminal transactions.
* Mercer publicly acknowledged that a security incident prompted some customers to temporarily pause projects with the data-labeling startup. "We experienced a security incident that affected limited parts of our infrastructure," Mercor CEO Brendan Foody
  [said](https://x.com/BrendanFoody/status/2133639566049583109)
  . "Our security systems worked as designed, and the incident was contained within 24 hours. As soon as we discovered the unauthorized activity, we were in direct contact with all of our customers." Foody also stressed that the company does not distill models for Chinese labs.
* Agentic offensive frameworks like
  **[ARTEX](https://thehackernews.com/2026/10/chinese-hackers-use-ai-powered-artex-to.html)**
  were responsible for one in three "critical" incidents ReliaQuest investigated between September and November 2026, the cybersecurity company said. "An operator gives ARTEX an objective in plain language, and that’s all it takes to start a campaign," ReliaQuest
  [said](https://reliaquest.com/threat-research/threat-report/whats-trending-top-cyber-attacker-techniques-september-november-2026/)
  . "ARTEX then plans the attack, coordinates AI workers, and changes course when an approach fails. A human doesn’t have to stay at the keyboard for the intrusion to progress, so these tools can keep working around the clock and adjust quickly. That lowers the skill needed to run an intrusion, so more operators can attempt one, and smaller groups can target more organizations without growing their teams. Defenders should plan for more attempts and shouldn’t assume a less experienced attacker will do less damage."
* The
  **N0n ransomware group**
  made up around a quarter (24%) of all ransomware attacks in November 2026, with the actor found to have relied on AI tooling as a "force multiplier" to accelerate its activity, NCC Group
  [said](https://insights.nccgroup.com/l/898251/2026-12-11/31p98pp/898251/1797003776aOl0M3Zn/November_2026___CTI_Report_PAID__1_.pdf)
  . The group claimed 319 victims during the period, followed by The Gentlemen (110) and Qilin (82).
* A new phishing called
  **DarkApex**
  has paired access to Microsoft 365 mailboxes with AI tools that draft fraud emails from payment conversations in hijacked accounts for business email compromise (BEC) attacks. "Its console combines Microsoft 365 account access management with three AI-facing workflows: account profiling, impersonation email writing, and BEC drafting informed by existing payment conversations," Abnormal AI
  [said](https://abnormal.ai/blog/darkapex-ai-assisted-bec)
  . "In the BEC workflow, the console shows payment-related conversations and contacts in the account's mailbox before requesting a targeted email draft."
* Microsoft has
  [warned](https://techcommunity.microsoft.com/blog/exchange/reminder-smtp-auth-basic-authentication-will-be-disabled-by-default-soon/4583078)
  Exchange Online administrators that it will begin disabling
  **Basic Authentication**
  for SMTP AUTH toward the end of January 2027.

## **Conclusion**

One thing worth taking away from this week's stories is that security problems don't always announce themselves. Sometimes it's an old piece of code nobody has looked at in years. Sometimes it's a trusted tool doing something it was never meant to do. Both can cause a lot of trouble before anyone notices.

That's it for this Monday. Check what's running, what's exposed, and what still needs fixing. Give the less obvious stuff some attention, too. It's often where the next bad surprise comes from.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
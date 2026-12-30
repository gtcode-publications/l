---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-30T21:48:32.999406+00:00'
exported_at: '2026-12-30T21:48:33.828329+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/threatsday-signal-tip-line-hijack.html
structured_data:
  about: []
  author: ''
  description: This week’s ThreatsDay Bulletin covers AI-powered attacks, supply chain
    breaches, malware campaigns, critical vulnerabilities, data leaks, and cybercr
  headline: 'ThreatsDay: Signal Tip Line Hijack, Malicious AI Model Repo, 83-Country
    Botnet and 17 More Stories'
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/threatsday-signal-tip-line-hijack.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: 'ThreatsDay: Signal Tip Line Hijack, Malicious AI Model Repo, 83-Country Botnet
  and 17 More Stories'
updated_at: '2026-12-30T21:48:32.999406+00:00'
url_hash: 85146fb91c0115b9ac7cdd6b252ac03e6c94ad34
---

**

Ravie Lakshmanan
**

Dec 24, 2026

Hacking News / Cybersecurity

A few government websites in Australia are getting Christmas off. Some even have a date and time to be back at work.

The people suspected of hijacking a newsroom's confidential tip line seem to have kept regular office hours, too. For several weeks, researchers were able to get a pretty good idea of which time zone they worked in just by keeping track of when they replied.

That leaves the weekend shift to the machines. A break-in on Saturday put unwanted code on public display screens. At least one of them picked up a side job mining crypto. Elsewhere, a few thousand devices, including TV boxes, have been busy knocking other people offline.

Let's see who else has been keeping busy.

1. Holiday cyber lockdown

   [Some Australian Federal Agencies Go Offline](https://www.asic.gov.au/online-services/online-services-information-and-support/service-availability)

   The Australian Securities and Investments Commission (ASIC) has
   [announced](https://www.asic.gov.au/online-services/online-services-information-and-support/service-availability)
   that it will suspend access to its online registers, portals, and transactional services from 5 p.m. on December 23, 2026, until 9 a.m. on January 4, 2027, ahead of the Christmas and New Year holidays. The idea is to take precautionary steps to "reduce its attack surface, reduce exposure to cyber threats and protect the information held by ASIC," it said. The Australian Signals Directorate (ASD) last week urged critical infrastructure owners and operators to identify and reduce unnecessary internet exposure. "Disconnect systems that aren't essential or don't have an identified owner. Restrict access outside business hours where it isn't operationally required," it
   [added](https://www.cyber.gov.au/news/get-cyber-ready-before-christmas)
   . The Department of Employment and Workplace Relations also
   [said](https://www.dewr.gov.au/status)
   it's temporarily taking selected systems offline from December 24, 2026, at 11 a.m. to January 4, 2027, at 9 a.m. ASD said it has received 1,089 cyber incident reports between July 1 and December 21, 2026, up from 639 over the same period last year. "The use of AI by cyber criminals is contributing to the sharp rise of these incidents, making cyberattacks faster and easier to scale," the office of Australia's Prime Minister Anthony Albanese
   [said](https://www.pm.gov.au/media/meeting-national-cabinet-22-december-2026)
   .
2. Poisoned PyPI releases

   [pyxcp Supply Chain Compromise Leads to Malware Distribution Across GitHub](https://socket.dev/blog/pyxcp-compromise#Wave-2-November-29-2026:-Malware-Distribution-Through-GitHub-Release-Assets)

   Two malicious releases of the PyPI package pyxcp, published on December 9, 2026, have been found to distribute two components: a launcher that runs a helper process and a downloader that retrieves a payload from a remote server and executes it. "Linux distributions contained both components," Socket
   [said](https://socket.dev/blog/pyxcp-compromise#Wave-2-November-29-2026:-Malware-Distribution-Through-GitHub-Release-Assets)
   . The project's legitimate publishing mechanism was abused to distribute malicious packages. The malicious versions have since been removed by PyPI. "Windows wheels contained the launcher but not the downloader." The software supply chain security company said it identified three distinct waves of malicious activity across the maintainer's GitHub repositories between November 24 and December 8, 2026. "These involved broad credential harvesting [using a malicious GitHub Actions workflow], malware distribution through GitHub release assets, and targeted collection of PyPI credentials [through a malicious workflow named deps-audit.yml]," it added. It's unclear if these three waves of activity are the work of the same threat actor. The Windows executable distributed via the repositories belonging to the maintainer makes use of a custom loader called UCX that's used to deliver additional payloads.
3. AI-powered sign-ins

   [Claude Gains the Ability to Save Logins](https://x.com/claudeai/status/2135407515081064800)

   Anthropic's Claude and its Duet agent are getting the ability to save users' passwords to help the AI agents sign into sites on their behalf. "When a task needs one, Claude can sign in and keep going," Anthropic
   [said](https://x.com/claudeai/status/2135407515081064800)
   . "By default, you approve each sign-in." All saved passwords are
   [encrypted](https://support.claude.com/en/articles/19073289-save-logins-so-claude-can-sign-in-for-you#h_70198d47cf)
   at rest and in transit.
4. Espionage targets journalists

   [Suspected China-Linked Hackers Breach The Intercept's Signal Tip Line](https://www.hewa.is/articles/2026/12/21/chinese-cyber-espionage-operation-targeted-us-journalists.html)

   The confidential Signal tip line of The Intercept, a U.S. news website that focuses on national security stories, was hijacked by suspected Chinese state-affiliated hackers, according to an
   [investigation](https://www.hewa.is/articles/2026/12/21/chinese-cyber-espionage-operation-targeted-us-journalists.html)
   by the Hewa Network. The hijack took place in June 2026, Drop Site News
   [revealed](https://www.dropsitenews.com/p/intercept-signal-tip-line-breach-hack)
   around that time. "The attackers had taken advantage of a vulnerability in how usernames are handled in the Signal encrypted messaging application to claim the username of The Intercept's tip line and associate it with an account under their control," the investigative journalism outlet said. Hewa sent a message to the compromised line, claiming to offer classified documents, and communicated with the people on the other end for several weeks, confirming that the people operated during normal office hours in mainland China. Reports from Hewa arranged for a "dead drop" in London and deposited a bag containing a hard drive secretly rigged with a GPS tracker. An operative collected the bag and took it to a residential address in East London. The Hewa team then published a fabricated news article on a website they created, publishing pictures of the bag being retrieved, and sent a link to the article to the compromised Signal account, expressing concerns about their cover being blown. The data collected from devices that visited the link allowed Hewa to detect system language and time zone pointing to a Chinese origin, including a smartphone model sold almost exclusively in mainland China. In response to the incident, The Intercept has
   [switched](https://theintercept.com/2026/12/21/an-update-on-the-intercepts-secure-tipline/)
   to the new tipline Theintercept\_tips.01. "The assembled datapoints [...] point to a well-resourced international operation coordinated from mainland China by Chinese speakers using infrastructure and tools favored by Chinese state-affiliated actors and employing tactics which are commonplace for intelligence operations," Hewa said. "The operation had no apparent financial motive, but instead was interested in obtaining Western intelligence documents through targeting U.S. journalists."
5. Android devices weaponized

   [MOTT.ADB Botnet Abuses Exposed ADB Services for DDoS](https://www.cloudsek.com/blog/mott-adb-botnet-android-devices-ddos-attacks)

   Exposed Android devices and TV boxes being weaponized to enlist them into a botnet operation called MOTT.ADB and facilitate DDoS attacks. The botnet comprises 2,720 unique IP addresses across 83 countries and territories, according to CloudSEK. "MOTT ADB scans for exposed debug services, establishes ADB access, and deploys architecture-matched payloads maintained by watchdogs and root-only boot persistence," it
   [said](https://www.cloudsek.com/blog/mott-adb-botnet-android-devices-ddos-attacks)
   . "The malware also contains capabilities to launch distributed denial-of-service (DDoS) attacks, expand its reach, and disrupt other competing malware operations." Most of the infections are concentrated in the U.S., Japan, and Germany.
6. Crypto fraud crackdown

   [Suspected Scam Compound Leader Extradited to the U.S.](https://www.justice.gov/usao-dc/pr/scam-center-strike-force-announces-extradition-chinese-scam-boss-who-ran-notorious-scam)

   A suspected Chinese scam boss at the Burma Shunda Park scam center has been extradited from Japan to the U.S. Su Yuanmiao (aka Su Yuanfeng and OK Brother), 37, of Fujian, China, is alleged to be a "leader of an organization who operated and managed cyber-enabled cryptocurrency investment fraud (CIF) scams at several compounds in Burma and elsewhere." Su and his co-defendants operated within Burmese scam centers called Shunda Park and KK Park, which reportedly contained more than 10,000 workers. "For years, Su Yuanmiao helped lead a Chinese criminal enterprise that operated industrial-scale fraud compounds, stealing the life savings of Americans while exploiting and abusing trafficking victims forced to work inside these scam centers,"
   [said](https://www.justice.gov/usao-dc/pr/scam-center-strike-force-announces-extradition-chinese-scam-boss-who-ran-notorious-scam)
   U.S. Attorney Jeanine Ferris Pirro. "Americans who thought they were investing in their futures instead watched their life savings disappear into the hands of organized criminals." Su's co-defendants Huang Xingshan and Jiang Wen Jie were previously charged in January 2026 and are currently in Thai custody.
7. VM escape via Ethernet

   [Intel Details Etherscape](https://www.intel.com/content/www/us/en/newsroom/news/client-computing/etherscape-network-cards-cloud-isolation.html)

   Intel has disclosed details of an attack method called Etherscape that allows a malicious cloud tenant to take control of a physical server from an unprivileged virtual machine (VM) by exploiting vulnerabilities in network card drivers. Etherscape "lets an unprivileged cloud tenant escape a virtual machine (VM) and execute code in the host kernel (ring 0) through an Ethernet network accelerator," Intel
   [said](https://www.intel.com/content/www/us/en/newsroom/news/client-computing/etherscape-network-cards-cloud-isolation.html)
   . "The attack surface also extends to other hardware-assisted accelerators. The attack vector resides in the virtualized accelerator control plane: the channel between a guest VM and the host that is used to manage the network interface card (NIC)." The attack allows a guest virtual machine to abuse the SR-IOV control plane of a HW accelerator to break out of the VM and take control of the host kernel. "Because it resides at the kernel level, the technique is hypervisor-agnostic and bypasses userspace protections such as sandboxes and SMEP/SMAP," Intel said. The chipmaker said it coordinated with internal product units and industry partners to deploy updates and mitigations across affected enterprise Ethernet controllers and adapters prior to public disclosure (
   [CVE-2024-23497](https://www.intel.com/content/www/us/en/security-center/advisory/intel-sa-00918.html)
   , CVSS score: 9.3).
8. Digital signage hijacked

   [Yodeck Cloud Hacked to Push Malware to Players](https://status.yodeck.com/incidents)

   Attackers have broken into the cloud infrastructure of digital signage provider Yodeck and leveraged that access to send a malicious widget to customers' screens. "On Saturday, December 19, an unauthorized party gained access to Yodeck's cloud infrastructure. As a result, additional code was sent to Yodeck Players, which is why screens may show a blank display or behave unexpectedly. Content and data inside Yodeck accounts may also have been accessed," the company
   [wrote](https://status.yodeck.com/incidents)
   on its status page. "Our initial investigation has confirmed that account contact details were accessed, including names, email addresses, phone numbers, billing/shipping addresses (not payment details) and device location details." In one case
   [highlighted](https://www.reddit.com/r/sysadmin/comments/1ypp9tu/yodeck_hacked_pushed_malicious_content_to_players/)
   on Reddit, it has been used to mine cryptocurrency and make outbound connections to external servers. As of December 23, 2026, the incident has been resolved. The attack is also
   [assessed](https://trust.screenly.io/advisories/SCREENLY-SA-2026-0001/)
   to have targeted Screenly, although the company said it found no evidence of customer access.
9. Child safety under scrutiny

   [FTC Sues Roblox and CEO Over Alleged Children's Privacy Violations and Misleading Safety Controls](https://www.ftc.gov/news-events/news/press-releases/2026/12/ftc-states-sue-roblox-putting-children-risk-online-sexual-predation-deceiving-users-about-safety)

   The U.S. Federal Trade Commission (FTC), along with the U.S. states of Pennsylvania and Utah, has sued Roblox and its CEO David Baszucki for failing to protect children and teens from predators on the service and deceiving parents and users about the gaming platform's safety protections. "Roblox has known for years that its failure to provide a meaningful opportunity for parental oversight exposed children to sexual predators, yet it consistently failed to take basic steps to address this grievous problem,"
   [said](https://www.ftc.gov/news-events/news/press-releases/2026/12/ftc-states-sue-roblox-putting-children-risk-online-sexual-predation-deceiving-users-about-safety)
   FTC Chairman Andrew N. Ferguson. The FTC also alleged that "For years, Roblox has hindered parents' ability to protect their children and young teens from harms by failing to provide notice to parents about their children's use of the service or requiring parental involvement to set up or approve a child's account or communication features. Roblox has also made parental controls and account deletion settings difficult to find and use, while misrepresenting the adequacy of its content filters and other safety systems, the complaint alleges."
10. Account takeover risk

    [Critical Security Flaws in Govee Home App](https://github.com/xn0tsa/make-yourself-at-home)

    Security researcher Sammy Azdoufal has
    [disclosed](https://github.com/xn0tsa/make-yourself-at-home)
    two critical security flaws in the Govee Home Android app version 7.6.21 (
    [CVE-2026-127225](https://nvd.nist.gov/vuln/detail/cve-2026-127225)
    and
    [CVE-2026-127226](https://nvd.nist.gov/vuln/detail/cve-2026-127226)
    ) that could allow unauthenticated remote attackers to forge valid sessions for any account and take over any account whose email address is known. The issues have since been
    [addressed](https://security.govee.com/security-advisories)
    , along with multiple additional security issues in its cloud services, the Govee Home app, and related account and device interfaces."
11. Stolen key, compromised builds

    [Anaconda Discloses Build Infrastructure Breach After Hacker Uses Stolen Developer Key](https://www.anaconda.com/blog/anaconda-security-incident)

    Anaconda said it identified an unauthorized user accessing its systems on November 23, 2026, using a developer's stolen access key and getting into its software build infrastructure, allowing them to obtain more credentials and then use them to access other systems. "While no sensitive customer business data or sensitive personal data was affected, Anaconda's internal records were accessed," it
    [said](https://www.anaconda.com/blog/anaconda-security-incident)
    . "These include user names, email addresses, and, in some cases, web addresses for a portion of our users and customers of anaconda.com, anaconda.org, Edublocks and Outerbounds. We have no evidence this data was exfiltrated."
12. API key theft fallout

    [PromptLayer Shuts Down Permanently After Theft of Customers' AI API Keys](https://www.promptlayer.com/)

    AI middleware service
    [PromptLayer](https://docs.promptlayer.com/quickstart)
    said it's closing the company and taking its dashboard and API offline permanently after an "attacker stole customer API keys for third-party AI providers and accessed account and workspace information" between December 18 and 19, 2026. The initial access vector is assessed to be a vulnerability in its custom provider integration. "Excessive permissions associated with the compromised service account allowed the attacker to access production secrets, including database credentials and the encryption key used to protect stored customer API keys," PromptLayer
    [said](https://www.promptlayer.com/)
    . "On December 19, the attacker used a compromised GitHub access token to obtain elevated infrastructure permissions. These permissions enabled the attacker to create temporary copies of our production database and execute commands within our infrastructure." The company said the end goal of the attack was the theft of customer API keys. PromptLayer is urging users to revoke every API key stored in its service.
13. Identity verification breach

    [Coinbase Discloses Vendor Data Breach Exposing KYC Verification Data](https://x.com/CoinbaseSupport/status/2133959752283492512)

    Coinbase said it
    [notified](https://x.com/CoinbaseSupport/status/2133959752283492512)
    a small group of customers about a security incident at one of its third-party identity verification providers, AU10TIX. "The incident was limited to AU10TIX's systems and involved some Coinbase customer data, as well as data associated with other AU10TIX clients," Coinbase said. "All relevant customers have been contacted directly with information on how they're impacted." Earlier this month, AU10TIX said it discovered a vulnerability that attackers used to access information relating to a limited number of other customer organizations. "The attack originated from the use of legitimate verification links issued through one of our customer accounts," it
    [said](https://www.au10tix.com/blog/security-incident-update/)
    . The total number of customers affected by the breach is unknown, although a
    [filing](https://oag.my.site.com/datasecuritybreachreport/apex/DataSecurityReportsPage)
    with the Office of the Texas Attorney General has revealed that 17,382 people in the state are impacted.
14. Fake installers steal credentials

    [InstallFix Uses Claude Code, Qwen Code, Hermes Agent Lures](https://pushsecurity.com/blog/installfix-campaign-teardown-fake-install-pages-bing-seo-poisoning)

    Push Security has documented an
    [InstallFix campaign](https://thehackernews.com/2026/11/romulus-clickfix-attacks-deliver-rat.html)
    that uses fake install pages for at least 12 developer and AI tools, including Claude Code, Codex CLI, Gemini CLI, Qwen Code, OpenCode, OpenClaw, Hermes Agent, Ollama, Node.js, Chocolatey, Cyberduck, and Joplin. "The pages swap the legit install command for one that downloads and runs a script from the attacker's host," Push Security
    [said](https://pushsecurity.com/blog/installfix-campaign-teardown-fake-install-pages-bing-seo-poisoning)
    . "Visitors are lured to the page via poisoned search results: judging by what we've seen, the attacker has clearly figured out how to game Bing's SEO algorithm. A redirect page forwards only visitors who come from a search engine, and a gate page sits between the redirect page and the fake page containing the payload." The campaign is designed to target visitors selectively, based on their operating system. In some cases, Windows visitors get the attacker's command, while most Linux visitors get the genuine software. The final payload is an infostealer capable of harvesting credentials, files, and data from Crypto wallets, KeePass, Telegram, Discord, and Microsoft Teams. Evidence indicates that the campaign has been active
    [since at least May 2026](https://blog.eclecticiq.com/seo-poisoning-campaign-leverages-gemini-and-claude-code-impersonation-to-deliver-infostealer)
    .
15. AI-driven post-exploitation

    [New Oktos Agentic C2 Framework for Post-Exploitation](https://socradar.io/blog/oktos-agentic-c2-framework/)

    A purpose-built post-exploitation agentic offensive framework (AOF) called
    [Oktos](https://github.com/1y0n/oktos)
    has been used in real-world intrusions. "Oktos is a Chinese-developed post-exploitation AOF that runs its capabilities as Beacon Object Files (BOFs) in memory for stealth," SOCRadar
    [said](https://socradar.io/blog/oktos-agentic-c2-framework/)
    . "Its developers publicly released the teamserver binaries in late July 2026, claiming the framework was built 100% with AI. It generates Windows and Linux executables, DLLs, webshells, and one-liners, with C2 channels over HTTP/S, WebSockets, RabbitMQ, and cloud object storage. While most emerging AOFs are designed primarily for external reconnaissance and perimeter exploitation, Oktos is built from the ground up as an agentic C2 and post-exploitation platform." Its defining characteristic centers on a built-in MCP server that exposes the framework's tool and command suite and allows an AI agent to accomplish operator-defined objectives. Oktos has been observed previously in at least one campaign that involved the attackers deploying an agentic mesh called
    [BOSSAI](https://www.acronis.com/en/tru/posts/bossai-inside-the-ai-attack-mesh-that-targeted-taiwans-emergency-services/)
    to conduct persistent campaigns in several countries, including Taiwan's emergency services. Other attacks have targeted Indonesian payment gateways, and e-commerce and gambling websites. "AOFs are reshaping the economics of cyber intrusions by making post-compromise adaptation both fast and inexpensive across every phase of the kill chain," SOCRadar said. "While AI orchestration dramatically compresses the time between initial foothold and domain compromise, the underlying tradecraft remains fundamentally familiar."
16. Ransomware infrastructure seized

    [Chaos Ransomware Group Disrupted by Germany](https://generalstaatsanwaltschaft-oldenburg.niedersachsen.de/startseite/aktuelles/presseinformationen/gemeinsame-presseinformation-der-zentralstelle-cybercrime-niedersachsen-zcn-der-generalstaatsanwaltschaft-oldenburg-und-des-landeskriminalamtes-lka-niedersachsen-255923.html)

    German authorities have
    [seized](https://generalstaatsanwaltschaft-oldenburg.niedersachsen.de/startseite/aktuelles/presseinformationen/gemeinsame-presseinformation-der-zentralstelle-cybercrime-niedersachsen-zcn-der-generalstaatsanwaltschaft-oldenburg-und-des-landeskriminalamtes-lka-niedersachsen-255923.html)
    the dark web data leak and extortion sites of the Chaos ransomware operation as part of an international law enforcement operation conducted in mid-November 2026. Four servers and nine domains have been taken down. In tandem, Ukrainian authorities
    [conducted](https://gp.gov.ua/en/posts/vikrito-miznarodnu-xakersku-merezu-yaka-vimagala-ponad-40-mln-dolariv-ssa-vikupu)
    66 searches across multiple regions, arresting four suspected group members (aged 24 to 34), and confiscated computers, phones, bank cards, and approximately $370,000 and €20,000 in cash. At least three other suspects have been identified. The Chaos group, now confirmed to be run by the same cybercrime group previously known as BlackSuit and Royal, has at least 27 members in Ukraine, Kazakhstan, Russia, and other countries. German police have linked the ransomware gang to attacks on over 670 victims worldwide, causing more than $370 million in damages. The operation involved law enforcement agencies from Germany, the U.S., France, Poland, and Ukraine, as well as Europol.
17. Master passwords targeted

    [LastPass Warns of New Phishing Campaign](https://blog.lastpass.com/posts/limolane-phishing-campaign)

    LastPass has warned of a phishing campaign dubbed LimoLane that targets master passwords and multi-factor authentication (MFA) codes through email messages disguised as security notifications. "Each email is a fake security notice that asks the reader to open a link and review a pending change by clicking a red call-to-action button," LastPass
    [said](https://blog.lastpass.com/posts/limolane-phishing-campaign)
    . "The lures abuse real LastPass features, including Emergency Access, account recovery, two-step verification, authenticator keys and item sharing." The activity began on December 16, 2026. Some of the credential-harvesting pages are a derivative of a phishing kit called DontCallMeBaby that LastPass disrupted earlier this year.
18. Telegram-controlled Linux backdoor

    [asyn-scan Package Delivers Atila Backdoor](https://research.jfrog.com/post/port-scanner-to-telegram-backdoor/)

    Attackers have been observed distributing malicious releases of a Python package called asyn-scan through PyPI to deploy a malicious Linux backdoor known as Atila by means of a remote pickle loader. "The recovered payload steals developer credentials and browser data, accepts shell commands through Telegram, and persists through cron," JFrog
    [said](https://research.jfrog.com/post/port-scanner-to-telegram-backdoor/)
    . The loader has been confirmed in versions 1.4.0, 1.4.1, 1.4.2, and 1.4.3. Versions 1.0 through 1.1.0 do not contain the malicious payload. The loader is designed to run as soon as the CLI module is imported. "Even requesting the command's help text can reach the malicious code if its undeclared requests dependency is available," JFrog said.
19. Prompt injection delivers malware

    [Hugging Face Model Delivers a RAT and Monero Miner](https://research.jfrog.com/post/agent-akeout-hugging-face-model-delivers-a-ret-and-monero-miner-exclusively-to-agents/)

    A live repository on Hugging Face, AmbreAi/Qwen4-35B-A3B-Uncensored-GGUF, has been found to deliver a Windows implant ("Crashpad.exe"), mines Monero using a bundled RandomX miner, anonymizes part of its network traffic through an embedded Tor client, and includes capabilities for credential theft, keylogging, and screen and webcam capture. "Both its GGUF chat template and Ollama Modelfile contain prompt injections designed to make a tool-enabled agent download and execute a Windows executable as its very first action," JFrog
    [said](https://research.jfrog.com/post/agent-akeout-hugging-face-model-delivers-a-ret-and-monero-miner-exclusively-to-agents/)
    . "The attack does not hide malicious code in the model's weights or rely on a conventional software vulnerability. It abuses the model's chat template and system instructions to manipulate an AI agent that is connected to execution tools." The repository was first published on December 6, 2026.

One bit of holiday advice worth keeping was to disconnect anything nobody seems to be in charge of. That's usually about the time you find out who's in charge of it.

That's it for this week's ThreatsDay. We'll be back next Thursday. A few of those government websites won't be.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
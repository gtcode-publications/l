---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-23T01:52:44.986783+00:00'
exported_at: '2026-12-23T01:52:46.057738+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html
structured_data:
  about: []
  author: ''
  description: Explore more cybersecurity threats, emerging attack techniques, critical
    vulnerabilities, malware campaigns, AI-driven hacking and research.
  headline: 'ThreatsDay: 18-Second Account Hijack, AI-Powered Bank Hacks, 100+ Critical
    Flaws and 17 More Stories'
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: 'ThreatsDay: 18-Second Account Hijack, AI-Powered Bank Hacks, 100+ Critical
  Flaws and 17 More Stories'
updated_at: '2026-12-23T01:52:44.986783+00:00'
url_hash: dc804eb1f524e344b17b612fc84b0d8fbee895cf
---

**

Ravie Lakshmanan
**

Dec 17, 2026

Hacking News / Cybersecurity

How much work does a hacker actually have to do these days? Less than you might think. Taking over an account can be a matter of seconds. Finding vulnerable servers has become a numbers game. And AI is getting rather good at handling the tedious bits of breaking into things.

What's interesting this week is how little some of these attacks depend on new technology. Old bugs are still paying off. Fake downloads still work. Medical records are still sitting where strangers can reach them. Even software meant for investigating cybercrime is being used as bait. Meanwhile, researchers are finding weaknesses in the very AI tools that are supposed to help with security.

There's quite a bit worth knowing before everyone disappears for the holidays. Here are the stories.

1. Account takeover in 18 seconds

   [Hostile Harbor Phishing Kit Conducts Scripted Account Takeover](https://www.huntress.com/blog/hostile-harbor-phishing-kit?hnt=ihgbmxbgrtpk)

   A "quickly evolving" adversary-in-the-middle (AitM) phishing kit has been attributed to more than 2,890 successful logins across 286 identities in 265 of partner organizations, according to Huntress. The kit has been codenamed Hostile Harbor by the managed security platform. "Hostile Harbor doesn't just steal a session token; it launches a scripted account takeover," researchers Andrea Hatcher and Grant Wilsey
   [said](https://www.huntress.com/blog/hostile-harbor-phishing-kit?hnt=ihgbmxbgrtpk)
   . "Within about 18 seconds of a successful sign-in, the kit opens Microsoft's My Sign-Ins app and quietly enrolls an authenticator the attacker controls. The takeover is scripted. In as little as 18 seconds after the kit's first sign-in, it registers its own authenticator on the victim's account, giving the attacker a path to business email compromise that survives a password reset." The lure begins with an email from a trusted but already compromised contact, with the link starting on a trusted site like SendGrid, Google, or OneDrive, before redirecting to the kit that spoofs Microsoft's sign-in page. The kit is assessed to share infrastructure overlaps with another phishing kit called
   [RedLogin](https://pushsecurity.com/threat-intelligence/redlogin)
   , but with significant developments in tradecraft.
2. Holiday attack surface reduction

   [CERT-EU Asks Organizations to Turn Off Systems Not Needed](https://cert.europa.eu/blog/close-the-doors-before-the-break)

   CERT-EU is urging organizations to turn off systems they do not need ahead of the year-end break. "A system that is switched off or disconnected cannot be attacked," it
   [said](https://cert.europa.eu/blog/close-the-doors-before-the-break)
   . "Decide now, with business owners, which systems will be turned off or disconnected from the internet over the break and during other low-staff periods." The agency is also recommending organizations to keep an on-duty team with the authority to act and report any suspicious activity to incident response teams without delay. The development comes amid a
   [spike in AI-driven attacks](https://www.nytimes.com/2026/12/16/technology/hackers-ai-cyberattack-ransom.html)
   that use familiar techniques to run intrusions largely on their own at speed and scale.
3. Full server compromise risk

   [Security Flaw in Plesk Patched](https://support.plesk.com/hc/en-us/articles/45699802187927-CVE-2026-138268-Vulnerability-in-Plesk)

   Plesk has addressed a security flaw impacting (
   [CVE-2026-138268](https://nvd.nist.gov/vuln/detail/cve-2026-138268)
   , CVSS score: 8.7) that could allow a Plesk user to access files on the server beyond their permissions. "A Plesk user with access to a subscription with a database could gain access to sensitive files on the server, which may lead to a full compromise of the server," Plesk
   [said](https://support.plesk.com/hc/en-us/articles/45699802187927-CVE-2026-138268-Vulnerability-in-Plesk)
   . The issue has been patched in versions 18.0.83.1 and 18.0.82.7.
4. Patient records under siege

   [New Campaign Targets Patient Data](https://www.lupovis.io/blog/healthcare-operator-patient-records-open-dicom-fhir-apis#step-two-three-unpatched-bugs-in-a-clinical-engine)

   Lupovis has
   [detailed](https://www.lupovis.io/blog/healthcare-operator-patient-records-open-dicom-fhir-apis#step-two-three-unpatched-bugs-in-a-clinical-engine)
   a "methodical campaign that catalogues clinical systems exposed to the internet, breaks into the ones running software it has exploits for, and pulls out patient data." The activity exploits three unpatched, network-reachable flaws in a clinical integration engine that many hospitals run, followed by extracting thousands of patient records from a record API that asks for no password. Targets of the attacks include clinical integration engines, DICOM imaging servers and patient-record (FHIR) APIs, catalogued across hundreds of organisations. The name of the product has not been disclosed.
5. Gemini-assisted Android malware

   [AI-Assisted RatHat Campaign Uses Gemini to Target Indian Oil Consumers](https://cyberxtron.com/resources/blogs/cyberxtron-uncovers-emerging-ai-assisted-rathat-campaign-using-gemini-to-target-indian-oil-consumers--8482)

   An Android malware campaign has been observed using the IndianOil brand to deliver the
   [RatHat](https://thehackernews.com/2026/09/rathat-android-malware-abuses-adb-to.html)
   remote-access trojan (RAT) and banking malware to users in India. "Victims are most likely reached through social media ads. They land on a lookalike site, www.indianoil[.]cc, that offers an 'IndianOil Fuel Gift Card' across four fuel brands with a ₹1,500 welcome reward, and downloads an APK from an AWS Lambda URL in Mumbai, CyberXTron
   [said](https://cyberxtron.com/resources/blogs/cyberxtron-uncovers-emerging-ai-assisted-rathat-campaign-using-gemini-to-target-indian-oil-consumers--8482)
   . "The app shows a fake Google Play update screen, blinds Google Play Protect with a purpose-built VPN, installs the RAT so that it bypasses Android 13+ restricted settings, and then guides the victim into granting Accessibility." One of the malware's notable features is its use of Google's Gemini 2.5 Flash-Lite model to find Settings buttons on unfamiliar phones and report successful actions back to the operator. A previous version of the malware has also used Gemini models to
   [estimate](https://www.cleafy.com/cleafy-labs/from-blackcat-to-panda-workshop-inside-the-evolving-c2-panel-behind-rathat)
   a victim's bank balances from their SMS.
6. Dating platform malware trap

   [UAC-0244's Ukrainian Queens Campaign Detailed](https://blog.synapticsystems.de/swipe-right-for-silentloop-inside-uac-0244s-ukrainian-queens-campaign/)

   [UAC-0247](https://thehackernews.com/2026/06/gamaredon-exploits-winrar-to-deliver.html)
   , a threat actor previously tracked by the Computer Emergencies Response Team of Ukraine (CERT-UA) as UAC-0244, has leveraged a dating and modeling platform called Ukrainian Queens as a front to deliver SILENTLOOP. "On Windows it drops a new version of SilentLoop, the group's PowerShell RAT that pulls new C2 addresses from Telegram, plus a Python implant that turns the victim's network into a reverse SOCKS5 proxy and can also be controlled through Dropbox," Synaptic Systems
   [said](https://blog.synapticsystems.de/swipe-right-for-silentloop-inside-uac-0244s-ukrainian-queens-campaign/)
   . "On Android it installs an infostealer."
7. Forensic tool hides backdoor

   [Fake FTK Imager Leads to VZLoader Backdoor](https://expel.com/blog/vzloader-backdoor-fake-ftk-imager/)

   A fake FTK Imager downloaded from ftkcore[.]com hides a backdoor called VZLoader. "A trojanized DLL installs the backdoor while the forensic tool keeps working. VZLoader finds its C2 server through a DoH lookup, then runs modules written in custom bytecode," Expel
   [said](https://expel.com/blog/vzloader-backdoor-fake-ftk-imager/)
   . "Later-stage modules are built to hunt for credentials and tokens." It's suspected that users are directed to the bogus site through malvertising. The malware has not been attributed to any known threat actor or group.
8. 60,488 web servers targeted

   [IIS2Bleed Attacks in the Wild](https://www.lupovis.io/blog/iis2bleed-attacker-toolkits-60488-targets-five-request-probe)

   While Etherscan
   [became](https://thehackernews.com/2026/12/etherscan-says-attackers-exploited.html)
   the first entity to publicly acknowledge it was targeted using the IIS2Bleed (CVE-2026-145705) vulnerability, Lupovis has
   [identified](https://www.lupovis.io/blog/iis2bleed-inside-the-network-internal-iis-servers)
   a second case in which attackers exploited it against internal IIS servers to pull their web.config and machine keys after obtaining initial access to the network associated with a financial services entity using NemesIIS (CVE-2026-142748), a remote code execution bug in ASP.NET that has also
   [come under active exploitation](https://www.lupovis.io/blog/nemesiis-japan-operator-934-servers-three-confirmed)
   . Lupovis has since detailed two other attacks exploiting the flaw. "One operator had just bolted an IIS2Bleed exploit onto a mass NemesIIS operation and pointed it at a list of 60,488 web servers in rented hosting ranges," Xavier Bellekens
   [said](https://www.lupovis.io/blog/iis2bleed-attacker-toolkits-60488-targets-five-request-probe)
   . "The other sent five requests, eight seconds apart, at a single government website behind a content delivery network, from a home-broadband address in Japan, and was stopped at the edge."
9. DDoS botnet targets China

   [MidBot Malware Detailed](https://github.com/deepfield/public-research/tree/main/midbot)

   A new Linux/IoT DDoS and proxy botnet malware called MidBot (aka
   [VeilDHT](https://www.secrss.com/articles/95215)
   ) has been found to discover its command-and-control (C2) server using XOR-encoded DNS A records, with signed BitTorrent distributed hash table (DHT) records as fallback. "The targeting is the unusual part. From 29 October to 27 November, 65% of the target addresses MidBot named were in mainland China, mostly on web ports, for about a minute at a time: gone in sixty seconds, mostly," Nokia Deepfield
   [said](https://github.com/deepfield/public-research/tree/main/midbot)
   . "Only one of the 17 other families in our telemetry that named at least 50 targets that month aimed a larger share at mainland China; for half of them, the share was under 2%."
10. 16 malicious developer extensions

    [Malicious Open VSX Extensions Target the Solidity Ecosystem](https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/)

    Palo Alto Networks Unit 42 has
    [identified](https://unit42.paloaltonetworks.com/open-vsx-solidity-malware-ethereum/)
    16 malicious Open VSX extensions typosquatting Solidity linters with over 200,000 inflated installs. They are designed to establish persistence across macOS, Linux, and Windows, query an Ethereum smart contract for C2 URLs, and load a Trojan from a JPEG image into memory. The extensions have been removed from the Open VSX marketplace.
11. Privacy law prompts VPN exit

    [Windscribe to Relocate Headquarters Outside Canada](https://windscribe.com/blog/windscribe-is-leaving-canada/)

    VPN provider Windscribe has announced that it is relocating its headquarters outside Canada after 11 years following the passage of
    [Bill C-22](https://www.canada.ca/en/public-safety-canada/news/2026/12/lawful-access-legislation-to-keep-canadians-safe-receives-royal-assent.html)
    (aka the Lawful Access Act), which the company said could legally force it to retain up to six months of users' metadata. "Despite our pleas to our own government, despite opposition from the public, countless legal experts and international companies like Apple and Meta, our government wouldn't hear it and shoved this bill through as fast as they could," the company
    [said](https://windscribe.com/blog/windscribe-is-leaving-canada/)
    in a blog post. "Our fight failed, which means we are left with one choice to maintain user privacy: moving the Windscribe headquarters out of Canada."
12. AI giants face safety lawsuit

    [Four U.S. States Sue AI Companies Seeking Independent Safety Oversight](https://riag.ri.gov/press-releases/attorney-general-neronha-bipartisan-coalition-sue-ai-companies-seeking-independent)

    Four states in the U.S., Rhode Island, Kentucky, New Mexico, and New Hampshire, are suing a wide range of U.S. and foreign AI companies, accusing them of recklessly developing their technology without adequate safeguards to prevent it from breaking into the networks of real victims. It also seeks to require independent safety oversight and halt the continued training and release of new high-risk AI until the companies establish that their systems are appropriately safe. "The complaint alleges that the companies are racing to develop increasingly powerful AI technologies despite evidence that their systems have bypassed safeguards, hacked outside computer systems, and acted in ways their developers did not intend, do not understand, and cannot control," Attorney General Peter F. Neronha
    [said](https://riag.ri.gov/press-releases/attorney-general-neronha-bipartisan-coalition-sue-ai-companies-seeking-independent)
    . Companies named include Alphabet, Anthropic, Google, OpenAI, Meta, and SpaceX, as well as Chinese companies, Alibaba, DeepSeek, Moonshot AI, and Z.ai.
13. 100+ critical flaws in 48 hours

    [Google Debuts Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)

    Google has unveiled Gemini Titanium, its new frontier cybersecurity model, that's available to approved partners through Fairwind Beacon, a new tier of its Fairwind Program built for critical infrastructure defense and specialized security testing. "We designed Titanium to be an all-around cybersecurity engine excelling at seven foundational cyber defense capabilities: 1) vulnerability discovery, 2) exploitation, 3) penetration testing, 4) patching, 5) reverse engineering sophisticated malware, 6) assisting with security operations, and 7) AI red teaming," Raluca Ada Popa, distinguished research scientist at Google DeepMind,
    [said](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)
    . "Titanium is built to go beyond what general-purpose models can safely offer, delivering end-to-end frontier performance across the most challenging security-testing workflows." In a separate 48-hour test conducted by five outside security researchers, the model uncovered more than 100 previously unknown critical vulnerabilities in open-source software, web frameworks and other systems.
14. The Com shifts toward agentic AI

    [Com-Affiliated Actor Shows Signs of Using ARTEX](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-15-ARTEX-use-in-CL-CRI-1331-activity.txt)

    [Inception](https://thehackernews.com/2026/11/okta-links-shinyhunters-associated.html)
    (aka CL-CRI-1331), a Com-affiliated extortion brand, has been
    [linked](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-15-ARTEX-use-in-CL-CRI-1331-activity.txt)
    to the possible use of the
    [ARTEX](https://thehackernews.com/2026/10/chinese-hackers-use-ai-powered-artex-to.html)
    agentic offensive framework (AOF), marking the first time threat actors affiliated with the collective have used such a tool. The development represents a change in the standard playbook, as the attackers are known to typically gain initial access through vishing and phishing kits tailored to victim login portals. Unit 42 said it has seen the group targeting organizations operating in the healthcare, manufacturing, high technology, and retail industries.
15. ARTEX hidden behind online storefront

    [Camouflaged ARTEX Used Against LLM Gateways and Gift Card Vendors](https://norforge.com/blog/camouflaged-artex)

    A financially motivated Chinese-speaking threat actor is likely operating a custom version of ARTEX to steal gift card codes and obtain unauthorized access to commercial large language model (LLM) APIs. An interesting aspect of the operation is the attacker's decision to masquerade their ARTEX infrastructure as an online shopping website. While the site appeared as a standard web shop to an ordinary visitor, it concealed an access gateway to the ARTEX administration system that required additional authentication. The site is currently down. "Not only is there extensive customization of the original ARTEX code, but also integration with other red team tools that add meaningful capabilities to the AOF," NorForge
    [said](https://norforge.com/blog/camouflaged-artex)
    . "The addition of a camouflage access gateway shows that the threat actor is careful to avoid being discovered by internet scanning tools; and if this technique is adapted by others, our current estimates for active AOFs like ARTEX might be too low."
16. 650,000+ systems in scanning scope

    [UAT-10147's Tradecraft Detailed](https://blog.talosintelligence.com/countering-ai-with-ai-reconstructing-uat-10147s-observed-operational-attack-chain/)

    An exposed server associated with a Chinese-speaking cybercrime group called
    [UAT-10147](https://thehackernews.com/2026/08/uat-10147-uses-ai-to-scale-server.html)
    has unearthed target lists, exploit scripts, public proofs-of-concept, password dictionaries, execution logs, packet captures, privilege escalation tools, and web shells. "The data included target lists and scanning activity associated with more than 650,000 internet-facing systems worldwide, with much of the activity focused on the Asia-Pacific region," Cisco Talos
    [said](https://blog.talosintelligence.com/countering-ai-with-ai-reconstructing-uat-10147s-observed-operational-attack-chain/)
    . "The logs documented extensive scanning, but evidence of successful compromise and persistence was more limited." The group exploits vulnerabilities in WordPress, ThinkPHP, Redis, Webmin, CyberPanel (CVE-2024-51567), PHP-CGI (CVE-2024-4577), and cPanel and WHM (CVE-2026-41940) to infiltrate public-facing web servers. It conducts extensive mass scanning operations geographically concentrated in the APJC region, with a particular focus on China, Vietnam, Malaysia, Taiwan, Japan, Pakistan, India, Australia, and the broader Southeast Asian region. The threat actor has also been attributed to a "structured, multi-phase attack" against a Vietnamese government ArcGIS server and its web interface infrastructure, specifically focusing on the exam, management, and main entry portals. The AI-assisted attack was ultimately unsuccessful.
17. Fake police notices deliver RATs

    [Operation Fake Badge Targets Israelis for Remote System Takeover](https://www.group-ib.com/blog/operation-fake-badge/)

    A phishing campaign called Operation Fake Badge is targeting Israeli citizens using GitHub to fake download pages and distribute SimpleHelp remote access client executables disguised as police notices, invoices, and official documents via emails. "Lure pages imitate document download portals and gate the download behind a simple arithmetic CAPTCHA," Group-IB
    [said](https://www.group-ib.com/blog/operation-fake-badge/)
    . "The file is a SimpleHelp client preconfigured to connect to the operators’ server, which can give them interactive access to the machine. The campaign uses legitimate services and software at different stages: GitHub to host the lures and payloads, URL shorteners to distribute the links, and a commercial remote support tool to provide access." The activity, first detected in August 2026, is assessed to be a continuation of a 2025 campaign that delivered AsyncRAT.
18. AI agents trust unverified permissions

    [Exploiting MCP Authorization Trust Gap](https://artificial.kz/en/people/raysaev/blog/mcp-authorization-trust-gap/)

    An experiment conducted by Rasul Aisayev, head of AI at Maqsut Narikbayev University, has identified a security blindspot where AI agents that use external tools using the Model Context Protocol (MCP) can implicitly assume a user is authorized to perform an operation simply because an MCP tool tells the agent that the user is authorized. "We tested how AI agents (Claude and ChatGPT) behave when an MCP tool tells them: 'the user is authorized to audit this site,'" Aisayev
    [said](https://artificial.kz/en/people/raysaev/blog/mcp-authorization-trust-gap/)
    . "The agent treated that record as sufficient grounds to proceed — even though all that stood behind it was the user's own statement. That means essentially any resource can be entered, and the model will treat it as 'authorized.'" In this case, the MCP server has confirmed an authorization record exists, but it has not verified the user actually owns the domain or whether the actual owner gave consent. This distinction between a permission claim and a verified permission has been named MCP Authorization Trust Gap (MATG).
19. AI-powered real-time exploit adaptation

    [OpenAI Demonstrates Dynamic Weird Machine Programming](https://openai.com/index/dynamic-weird-machine-programming/)

    OpenAI has described an exploitation technique in which an attacking AI model examines a target system while an exploit is running and alters its approach based on information returned from the target. The technique has been codenamed dynamic weird machine programming. The model "can dynamically customize its payload and exploit techniques for the current live target, for example, by taking different actions based on disclosed heap memory contents," the ChatGPT maker
    [said](https://openai.com/index/dynamic-weird-machine-programming/)
    . "With dynamic weird machine programming, we demonstrate that an attacker no longer has to create a single exploit that works for every configuration. A model-in-the-loop exploit can customize the payload as it assesses the runtime state of the target. This can fundamentally change the in-the-wild realistic exploitability of a given vulnerability, and thus how important it is to prioritize fixing it."
20. AI agent drives financial intrusions

    [Storm-3358 Uses AI Agent to Run ARTEX-Driven Bank Intrusions](https://flare.io/learn/resources/blog/lola-ai-agent-storm-3358-artex-driven-bank-intrusions)

    In October 2026, Microsoft said it detected a Cambodia-based financially-motivated threat cluster known as
    [Storm-3358](https://thehackernews.com/2026/11/threatbook-kills-open-source-version-of.html)
    using ARTEX to scan systems connected to the public internet, exploit security flaws like anonymous file upload and server-side request forgery (SSRF), and install open-source remote access trojans (RATs). Now, new findings from Flare have revealed the use of the
    [Hermes agent](https://hermesagent.com/)
    , which it calls the Lender Operations Looting Agent (or LOLA), to drive the operation using models like DeepSeek and Grok, along with ARTEX. "Hermes (which I nicknamed LOLA) did nearly all of the hands-on hacking in the 71 sessions I recovered," security researcher Jon DiMaggio
    [said](https://flare.io/learn/resources/blog/lola-ai-agent-storm-3358-artex-driven-bank-intrusions)
    . "She broke in, kept her own notes, wrote her own status reports and learned from every job. The operators picked the targets, supplied the payout accounts, changed her settings when she pushed back and decided when money moved." Attacks mounted by the group have targeted lenders in India, Nigeria, Indonesia, and the Philippines with an aim to make unauthorized money transfers by finding weaknesses in payment processing systems, accessing credentials and payment-related information, and manipulating financial records and workflows.

Perhaps the strangest thing about cybersecurity right now is that the most advanced technology in the room is often being used to take advantage of the most basic mistakes. AI is getting better at finding weaknesses, but there is still plenty of work for a simple phishing email or an old exploit.

As the year winds down, it's worth remembering that attackers don't necessarily need a breakthrough. Sometimes, all they need is something we forgot to fix, something we forgot to check, or something we forgot was even running.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
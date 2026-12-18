---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-18T01:00:17.930611+00:00'
exported_at: '2026-12-18T01:00:25.548964+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/us-government-servers-hacked-via-nemesiis-flaw-in-ai-driven-attacks
structured_data:
  about: []
  author: ''
  description: The NemesIIS flaw has been exploited in an AI-powered campaign to hack
    US government servers and in ransomware attacks.
  headline: US Government Servers Hacked via NemesIIS Flaw in AI-Driven Attacks
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/us-government-servers-hacked-via-nemesiis-flaw-in-ai-driven-attacks
  publisher:
    logo: /favicon.ico
    name: GTCode
title: US Government Servers Hacked via NemesIIS Flaw in AI-Driven Attacks
updated_at: '2026-12-18T01:00:17.930611+00:00'
url_hash: 1786d8ca82a1126f2e28a09ca372bc7e692267b0
---

**At least 80 US government servers have been hacked as the exploitation of the new Microsoft .NET Framework vulnerability dubbed NemesIIS is accelerating.**

Tracked as CVE-2026-142748 (CVSS score of 9.8), NemesIIS is a code injection bug that could lead to remote code execution. In-the-wild exploitation
[started hours](https://www.securityweek.com/microsoft-nemesiis-vulnerability-exploited-within-hours-of-disclosure/)
after
[Microsoft patched it](https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/)
on December 8.

[Mass exploitation](https://www.securityweek.com/exploitation-of-nemesiis-net-framework-flaw-surges/)
was observed only days later, and security researchers now warn that attacks are accelerating.

According to Infrawatch, a Chinese-speaking threat actor likely used the Artex agentic AI penetration testing framework to automate attacks exploiting NemesIIS against US government agencies.

The attacker has deployed webshells on approximately 80 internet-facing sites belonging to 65 government entities: seven federal agencies, three US courts, 10 state agencies, and 45 municipal government bodies.

“The actor established web-shell backdoors across 81 US government servers between 9 December and 10 December 2026, a window of under 13 hours. On 31 of those servers, it recorded full system-level control,” Infrawatch
[reports](https://infrawatch.com/blog/artex-us-government-servers-nemesiis)
.

Advertisement. Scroll to continue reading.

Infrawatch believes the threat actor used Artex to orchestrate the intrusions in parallel, as the agent “carried out at least 928 individual tasks across 13 hours”.

The threat actor built the harness on top of publicly available proof-of-concept (PoC) code, using 23 variants to bypass firewalls and load balancers. The webshells harvested basic host information, but could also extract secret keys used to encrypt user sessions, the company says.

[Hudson Rock](https://www.infostealers.com/article/inside-an-exposed-nemesiis-workspace-targeting-government-systems/)
has discovered an exposed server containing evidence of exploitation against 91 distinct URL hostnames, including 90 ending in ‘.gov’. Only 44 hostnames had retained Windows execution identities, including 43 .gov hostnames.

Victims include local governments, civilian federal agencies, and a foreign ministry. The server also revealed an additional target population of 173 government servers, 107 military entities, and 311 broad potential victims.

A second, unrelated NemesIIS operation showed evidence of 527 compromised hosts across 273 organizations, the company
[reports](https://www.hudsonrock.com/blog/inside-a-second-nemesiis-attack-operation-527-compromised-hosts-across-273-organizations)
.

Attacks observed by Zero Networks
[suggest](https://zeronetworks.com/blog/nemesiis-are-attackers-hijacking-enterprise-servers-for-blockchain-profits)
that “attackers may be commandeering enterprise computing resources to support blockchain-based financial operations.”

The security firm identified evidence of automated exploitation, suspicious communication with Ethereum RPC services, and execution patterns involving internal IIS infrastructure, suggesting threat actors are moving beyond internet-accessible assets.

As of December 11,
[Censys](https://nemesiis.censys.com/)
was seeing 554,431 ASP.NET services running on unpatched builds. As of December 12,
[Huntress](https://www.huntress.com/blog/nemesiis-exploitation-iis-aspnet)
observed at least 3,395 servers across 3,066 organizations impacted by NemesIIS exploitation.

Astelia co-founder and CEO Alon Noy says that, in practice, very few servers are exposed. Out of 30,000 machines running vulnerable software within one enterprise, 760 met the exploit’s conditions, and only two were accessible from the internet.

“Focus on what’s reachable. A patch report will flag nearly every Windows server, but only internet-facing IIS servers running ASP.NET can be reached by an outside attacker. That list is usually short enough to handle the same day. Block the exploit at the edge until those servers are patched and restarted. Then check them for signs of compromise, because a patch doesn’t remove an attacker who’s already in,” Noy said.

On December 12, three days after adding the security defect to its Known Exploited Vulnerabilities (KEV) catalog, CISA flagged it as exploited in ransomware attacks.

Huntress and
[Palo Alto Networks](https://unit42.paloaltonetworks.com/nemesiis-cve-2026-142748/)
observed the bug being exploited in Sorry ransomware attacks, while Sophos says the Weaxor ransomware gang appears to have added the exploit to its arsenal. Sophos observed Weaxor samples on 22 servers across 21 organizations, but notes that they were in use before the vulnerability was disclosed.

“Threat actors exploiting this vulnerability have rapidly moved from reconnaissance to delivering backdoors, EDR killers, credential stealers, web shells, and cryptocurrency miners. Several campaigns carry artifacts of the Artex agentic offensive framework, and attempts to steal ASP.NET machine keys and cloud credentials continue at scale,” Sophos
[said](https://www.sophos.com/en-us/blog/nemesiis-exploitation-targets-asp-net-machine-keys)
on Friday.

**Related:**
[Microsoft Ships Out-of-Band Fix for Another Exploited IIS Flaw](https://www.securityweek.com/microsoft-ships-out-of-band-fix-for-another-exploited-iis-flaw/)

**Related:**
[Palo Alto Firewalls Targeted via Newly Patched SAML Vulnerability](https://www.securityweek.com/palo-alto-firewalls-targeted-via-newly-patched-saml-vulnerability/)

**Related:**
[Linux Kernel Flaw Targeted in LLM-Assisted Attacks Added to CISA KEV](https://www.securityweek.com/linux-kernel-flaw-targeted-in-llm-assisted-attacks-added-to-cisa-kev/)

**Related:**
[Fortinet Warns of Exploited FortiManager Vulnerability](https://www.securityweek.com/fortinet-warns-of-exploited-fortimanager-vulnerability/)
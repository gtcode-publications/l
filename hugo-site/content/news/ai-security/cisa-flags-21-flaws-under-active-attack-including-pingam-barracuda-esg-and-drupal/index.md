---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-24T17:39:17.153857+00:00'
exported_at: '2026-12-24T17:39:18.681969+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/cisa-flags-21-flaws-under-active-attack.html
structured_data:
  about: []
  author: ''
  description: CISA adds exploited PingAM, Barracuda ESG, and Drupal flaws to KEV
    as Barracuda confirms root access and persistence in attacks.
  headline: CISA Flags 21 Flaws Under Active Attack, Including PingAM, Barracuda ESG,
    and Drupal
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/cisa-flags-21-flaws-under-active-attack.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: CISA Flags 21 Flaws Under Active Attack, Including PingAM, Barracuda ESG, and
  Drupal
updated_at: '2026-12-24T17:39:17.153857+00:00'
url_hash: 73d77e45cf9bd7fb14f080b5e149bb6aba97b627
---

The U.S. Cybersecurity and Infrastructure Security Agency (CISA) has
[added](https://www.cisa.gov/news-events/alerts/2026/12/17/cisa-adds-three-known-exploited-vulnerabilities-catalog)
three security flaws impacting Ping Identity PingAM, Barracuda Email Security Gateway (ESG), and Drupal Core to its Known Exploited Vulnerabilities (
[KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
) catalog, citing evidence of active exploitation.

The first vulnerability is CVE-2026-133146 (CVSS score: 9.5), an incomplete list of disallowed inputs vulnerability in Ping Identity PingAM that could allow an attacker to register a username matching a reserved identity and gain temporary, unintended elevated access.

"The issue affects default, unhardened self-hosted deployments when self-service registration is exposed in the top-level realm, including certain deployments using PingIDM or ForgeOps," CISA said about CVE-2026-133146.

The addition of the vulnerability to the KEV catalog comes as CISA removed CVE-2026-80325 and CVE-2026-80326 (CVSS scores: 9.3), two critical flaws affecting Ping Identity PingIDM (formerly ForgeRock Identity Management), from the list. The vulnerabilities were
[added to the list](https://thehackernews.com/2026/12/cisa-warns-of-3-critical-pingidm-and.html)
earlier this month.

"Following further review and coordination with government and private sector partners, CISA has determined that there is insufficient evidence to support the continued inclusion of CVE-2026-80325 and CVE-2026-80326 in the Known Exploited Vulnerabilities (KEV) catalog," the agency
[said](https://www.cisa.gov/news-events/alerts/2026/12/04/cisa-adds-three-known-exploited-vulnerabilities-catalog)
.

Also added to the KEV catalog is
[CVE-2026-151754](https://thehackernews.com/2026/12/hackers-exploit-critical-barracuda-flaw.html)
(CVSS score: 9.2), an operating system command injection vulnerability in Barracuda ESG that could allow an unauthenticated remote attacker with access to the web interface to execute arbitrary operating system commands.

"We have identified exploitation activity affecting a limited number of ESG appliances," Barracuda confirmed in an advisory this week.

"Successful exploitation does not require valid credentials. If exploited, this vulnerability could allow a remote, unauthenticated attacker to execute commands on the appliance and, as observed in the activity we investigated, obtain root access to the device, install persistent malicious files, and remove log entries."

Data from Censys has
[identified](https://censys.com/advisory/cve-2026-151754/)
roughly 3,440 ESG appliances with internet-accessible mail services, with the U.S. accounting for nearly 980, followed by China, Germany, Japan, and Poland. The number of devices that are actually vulnerable is unknown.

Rounding off the list is a critical-rated missing authorization flaw in the Drupal core JSON:API module (
[CVE-2026-154269](https://thehackernews.com/2026/12/drupal-warns-of-actively-exploited.html)
, CVSS score: 5.3) that an unauthenticated remote attacker could exploit to access and disclose information that should otherwise be restricted.

"This issue is being exploited in the wild," Drupal said. "Sites that use another web services module (such as GraphQL) should ensure they install the latest security updates for those modules as well."

Federal Civilian Executive Branch (FCEB) agencies have been recommended to apply the necessary patches by December 20, 2026, to secure their networks against potential security threats.

### 18 Other Flaws Added to KEV Catalog

The disclosure also follows CISA's addition of
[multiple vulnerabilities](https://www.cisa.gov/news-events/alerts/2026/12/16/cisa-adds-22-known-exploited-vulnerabilities-catalog)
to the KEV catalog due to them being exploited in the wild in artificial intelligence (AI)-assisted campaigns using tools like ARTEX , CyberStrikeAI, DeepSeek Harness – Red Team, and PentAGI, according to CSIRT Italia. These include -

* CVE-2022-0342 - Zyxel Multiple Firewalls Improper Authentication Vulnerability
* CVE-2023-45648 - Apache Tomcat Improper Input Validation Vulnerability
* CVE-2024-25608 - Liferay Portal and DXP Open Redirect Vulnerability
* CVE-2024-37152 - Argo Project Argo CD Improper Authentication Vulnerability
* CVE-2024-38474 - Apache HTTP Server Improper Encoding or Escaping of Output Vulnerability
* CVE-2025-4123 - Grafana Cross-Site Scripting and Open Redirect Vulnerability
* CVE-2025-4388 - Liferay Portal and DXP Cross-Site Scripting Vulnerability
* CVE-2025-4576 - Liferay Portal and DXP Cross-Site Scripting Vulnerability
* CVE-2025-29927 - Vercel Next.js Improper Authorization Vulnerability
* CVE-2025-46337 - ADOdb SQL Injection Vulnerability
* CVE-2025-54249 - Adobe Experience Manager Server-Side Request Forgery Vulnerability
* CVE-2026-41225 - F5 BIG-IP Incorrect Use of Privileged APIs Vulnerability
* CVE-2026-58072 - Veeam Service Provider Console Path Traversal Vulnerability
* CVE-2026-58073 - Veeam Service Provider Console Authentication Bypass Using an Alternate Path or Channel Vulnerability
* CVE-2026-86934 - Claris FileMaker Server Authorization Bypass Through User-Controlled Key Vulnerability

"The operational flow adapts to the instructions provided: starting from a subnetwork specified by the operator, the system initiates reconnaissance of the assets within the assigned perimeter, assesses their potential for compromise, and proceeds to search for and exploit vulnerabilities, prioritizing known vulnerabilities and interfaces accessible without authentication," CSIRT Italia
[said](https://csirt.regione.toscana.it/impiego-di-agenti-di-ia-in-campagne-di-compromissione-automatizzate-bl01-261123-csirt-ita/)
.

"Following the compromise of an endpoint, the system can deploy tunnels and remote control components, using the device as a pivot point to reach the internal network and repeat reconnaissance and compromise activities on systems not directly accessible from the internet."

Another set of three vulnerabilities that have been added to the KEV catalog affect Apple software and Google Chromium -

* [CVE-2022-32793](https://nvd.nist.gov/vuln/detail/cve-2022-32793)
  (CVSS score: 7.5) - An out-of-bounds write vulnerability in the GPU Drivers component of Apple iOS, iPadOS, macOS, tvOS, and watchOS that could allow an application to disclose kernel memory.
* [CVE-2022-26771](https://nvd.nist.gov/vuln/detail/cve-2022-26771)
  (CVSS score: 8.4) - A memory corruption vulnerability in the IOSurfaceAccelerator component of Apple iOS, iPadOS, watchOS, and tvOS that could allow a malicious application to execute arbitrary code with kernel privileges.
* [CVE-2024-3157](https://nvd.nist.gov/vuln/detail/CVE-2024-3157)
  (CVSS score: 8.3) - An out-of-bounds write vulnerability in the Compositing component of Google Chromium that could allow a remote attacker who has compromised the GPU process to perform a sandbox escape via specific UI gestures potentially.

Their addition follows a
[joint investigation](https://www.lighthousereports.com/investigation/hidden-exploits/)
[published](https://securitylab.amnesty.org/latest/2026/12/the-spyware-supply-chain-behind-intellexas-zero-day-arsenal/)
by Amnesty International, Lighthouse Reports, Inside Story, Haaretz, and Mother Jones that
[outed](https://thehackernews.com/2026/12/researchers-identify-kryptos-logic-as.html)
U.S. cybersecurity company Kryptos Logic as a key supplier of zero-day exploits to
[Intellexa](https://thehackernews.com/2025/12/intellexa-leaks-reveal-zero-days-and.html)
, the Israeli company behind the Predator mercenary spyware, from at least 2021 until March 2024.

Kryptos Logic exploits have been used to target journalists and political opposition figures, including Greek journalist
[Thanasis Koukakis](https://thehackernews.com/2026/07/european-parliament-member.html)
and Egyptian political activist
[Ahmed Eltantawy](https://thehackernews.com/2023/09/latest-apple-zero-days-used-to-hack.html)
, with evidence indicating that Intellexa was also an early user of the
[DarkSword](https://thehackernews.com/2026/10/p7-darksword-ios-exploit-kit-adds.html)
iOS exploit kit in 2025 before its public exposure and subsequent proliferation.

"Notably Intellexa had a version of DarkSword ported to target iOS 26 devices, unlike the versions available to other threat actors in 2025 which only had implemented support for earlier iOS 18 versions," Amnesty International said.

DarkSword has also been found to retain code comments and constants from Kryptos Logic iOS exploit source code, suggesting that DarkSword's developers had access to Kryptos Logic code. The U.S. company has since revealed that it is not the author of DarkSword.

Earlier this month, Meta-owned WhatsApp
[urged](https://thehackernews.com/2026/12/whatsapp-to-force-iphone-users-to.html)
Apple iOS users to update their devices to the latest version to counter threats posed by iOS exploit kits, which have been used to infect vulnerable iPhones running older versions of the mobile operating system with data- and cryptocurrency-stealing malware.

The Hidden Exploits investigation has also exposed Claritas Insight Services for marketing a sophisticated zero-day exploit named ToughBrass (one of which includes
[CVE-2024-5436](https://nvd.nist.gov/vuln/detail/CVE-2024-5436)
) in early 2024 to remotely target and infect Snapchat users on both iOS and Android. Intellexa is assessed to have used the exploit in the wild later that year.

Claritas has denied that it "knowingly supplied" any exploits to Intellexa. Snapchat, for its part, said the vulnerability was patched before it was used in the wild, and no users were targeted or impacted by the exploit.

Intellexa is also said to have used a Chrome render exploit CVE-2023-4762, in an Android full chain with an exploit for CVE-2024-3157 to escape the Chrome sandbox. In September 2023, Google
[revealed](https://thehackernews.com/2023/09/latest-apple-zero-days-used-to-hack.html)
that it had detected an exploit chain that weaponized CVE-2023-4762 to deliver Predator on Android devices.

"The Chrome sandbox escape component targeted Chrome's Mojo inter-process communication (IPC)," Amnesty International said. "Internal strings contained in the Chrome sandbox escape component reference a framework named 'Exploitium' and specific exploits implemented as part of that framework, in this case 'chopin.'"

The new version of the chopin Chrome sandbox escape framework has since been observed targeting another Chrome flaw (
[CVE-2024-4671](https://thehackernews.com/2024/05/chrome-zero-day-alert-update-your.html)
) in
[attacks](https://thehackernews.com/2024/08/russian-hackers-exploit-safari-and.html)
conducted by a Russian state-backed actor tracked as APT29.

Further analysis has determined that Intellexa's Chopin exploit for CVE-2024-3157 and the in-the-wild chopin exploit for CVE-2024-4671 are closely structurally related, and almost certainly originate from the same developer (i.e., Kryptos Logic).

What's more, an Intellexa chain built for targeting iPhones targeting iOS versions up to iOS 17.2.1 has been found to contain a privilege escalation exploit called Gruber that's part of a broader privilege escalation framework internally known as Primus. The same exploits have also appeared in another iOS exploit kit dubbed
[Coruna](https://thehackernews.com/2026/03/coruna-ios-exploit-kit-uses-23-exploits.html)
.

"This evidence suggests that [...] Kryptos Logic had access to the Primus framework while its exploits were still zero-days," Amnesty said, adding the company was integrating the Primus framework along with new Safari exploits and supplying them to Intellexa in late 2023 and early 2024.

Given that Coruna was likely developed, at least in part, by L3Harris Trenchant, the trail indicates that Kryptos Logic had access to exploits developed by the hacking and surveillance tech division.

"It is unclear whether Kryptos Logic obtained access to the Primus framework as a customer of L3Harris Trenchant, or if the sharing of these capabilities occurred as part of a formal collaboration between the companies or some other sharing arrangement," Amnesty said.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
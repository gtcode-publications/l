---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-22T17:46:04.674346+00:00'
exported_at: '2026-12-22T17:46:05.985685+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/oracle-patches-797-vulnerabilities-with-december-2026-cspu
structured_data:
  about: []
  author: ''
  description: Oracle has released 305 new security patches in its December 2026 CSPU,
    addressing 797 unique CVEs across 23 products.
  headline: Oracle Patches 797 Vulnerabilities With December 2026 CSPU
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/oracle-patches-797-vulnerabilities-with-december-2026-cspu
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Oracle Patches 797 Vulnerabilities With December 2026 CSPU
updated_at: '2026-12-22T17:46:04.674346+00:00'
url_hash: f3437b1a31cc01feb1696bf45cc5891536fa48e1
---

**Oracle on Tuesday announced the release of 305 new security patches as part of its December 2026 Critical Security Patch Update (CSPU).**

*SecurityWeek*
has counted 797 unique CVEs listed throughout
[Oracle’s advisory](https://www.oracle.com/security-alerts/cspudec2026.html)
. Of these, approximately 280 appear in the products’ risk matrices. The remainder include additional vulnerabilities addressed by the patches and third-party CVEs that Oracle considers non-exploitable in its products.

More than 160 patches resolve vulnerabilities that can be exploited remotely without authentication. Oracle’s advisory also lists 40 patches that fix 36 critical-severity vulnerabilities, including CVE-2026-98432, a use-after-free issue in the Linux kernel’s IPv4 networking code.

Oracle Communications received 110 security patches, including 90 for security bugs that can be exploited remotely without authentication.

Fusion Middleware received 62 patches (36 for remote, unauthenticated flaws), E-Business Suite 27 (5), Siebel CRM 21 (12), Analytics 15 (6), Virtualization 15 (4), and PeopleSoft 13 (5).

Database Server, Autonomous Health Framework, Essbase, Autonomous Database Serverless, Application Testing Suite, Commerce, Enterprise Manager, Financial Services Applications, Hospitality Applications, Hyperion, JD Edwards, Supply Chain, Systems, and Utilities Applications received fewer than 10 patches each.

Advertisement. Scroll to continue reading.

One of the vulnerabilities that stands out is CVE-2026-127507 (CVSS score of 9.8), a critical integer underflow within the parsing of XML DB (XDB) Authorization headers in Oracle Database.

Exploitable without authentication, the security defect could lead to remote code execution (RCE) in the context of the service account. The flaw was discovered by Xint’s Taisic Yun, working with Trend Micro ZDI.

Xint dubbed the issue
[Oracle24Shell](https://xint.io/blog/oracle24shell-remote-code-execution)
because it remained hidden for 24 years in XDB’s HTTP Authorization parser (not in the Database’s usual login path). It was introduced in Database version 9.2.0.1 and persisted through Database Free version 23.26.3.

“An unauthenticated remote user who sends a malformed Authorization header triggers an out-of-bounds write, and on 23.26.3 this can be used to run commands as the
*oracle*
operating-system account without any database account or password,” Xint explains.

Xint published technical details and a demo on Oracle24Shell, but says it does not know if the bug has been exploited in the wild. Tenable
[says](https://www.tenable.com/blog/oracle24shell-cve-2026-127507-frequently-asked-questions-about-remote-code-execution#which-releases-are-affected)
an unverified third-party exploit has been published on GitHub after Oracle released patches.

**Related:**
[Max-Severity SAP NetWeaver Vulnerability Exploited in Attacks](https://www.securityweek.com/max-severity-sap-netweaver-vulnerability-exploited-in-attacks/)

**Related:**
[CISA Urges Immediate Patching of OnlyOffice Flaw Exploited as Zero-Day](https://www.securityweek.com/cisa-urges-immediate-patching-of-onlyoffice-flaw-exploited-as-zero-day/)

**Related:**
[Critical VMware vCenter Flaw Exploited in AI-Assisted Attack](https://www.securityweek.com/critical-vmware-vcenter-flaw-exploited-in-ai-assisted-attack/)

**Related:**
[Oracle Patches 950 Vulnerabilities With November 2026 CSPU](https://www.securityweek.com/oracle-patches-640-vulnerabilities-with-november-2026-cspu/)
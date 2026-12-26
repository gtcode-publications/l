---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-26T20:45:48.389629+00:00'
exported_at: '2026-12-26T20:45:50.484124+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/max-severity-vulnerabilities-patched-in-apache-traffic-server
structured_data:
  about: []
  author: ''
  description: Apache Traffic Server patches 39 vulnerabilities, including two flaws
    leading to request smuggling and access to protected resources.
  headline: Max-Severity Vulnerabilities Patched in Apache Traffic Server
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/max-severity-vulnerabilities-patched-in-apache-traffic-server
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Max-Severity Vulnerabilities Patched in Apache Traffic Server
updated_at: '2026-12-26T20:45:48.389629+00:00'
url_hash: 0345d049d210e6b0ad6c084c4ddff9fd8bc705aa
---

**Fresh Apache Traffic Server (ATS) updates released last week resolve 39 vulnerabilities, including five flaws rated ‘important’. Two of the bugs have a maximum CVSS score of 10.**

ATS is an open source caching proxy server. Impacting ATS 10.2.0 to 10.2.1, the first important defect, CVE-2026-150543, could allow attackers to access protected resources. Because IP-based remap ACL rules are skipped, unauthorized access is possible when proxy.config.acl.subjects selects PLUGIN, but no plugin has a verified client address set.

The second security hole, CVE-2026-150577, is a request smuggling issue impacting ATS versions 9.2.15 through 9.2.16, 10.1.4 through 10.1.5, and 10.2.0 through 10.2.1.

It exists because ATS treats requests with two Transfer-Encoding: chunked field lines as bodyless, resulting in the body being parsed as further requests on the same connection.

CVE-2026-150536 (CVSS score of 9.3) is another request smuggling weakness, rooted in the fact that ATS “treats a header name that collides with a well-known header’s FNV-1a hash and length as that header.”

The other two important vulnerabilities patched in this release are CVE-2026-150534, a buffer overflow in the experimental stek\_share plugin, and CVE-2026-150582, a bypass of ATS’ ip\_allow method ACLs.

Advertisement. Scroll to continue reading.

Per Apache’s rating, the severity of a flaw depends on its impact and exploitability in a default configuration. The CVSS score may also account for specific conditions or non-default configurations required for exploitation.

The Apache Software Foundation (ASF)
[says](https://trafficserver.apache.org/security-2026-12.html)
ATS versions 9.0.0 through 9.2.16, 10.0.0 through 10.1.5, and 10.2.0 through 10.2.1 are affected, depending on the flaw. Versions 9.2.17 and 10.2.2 contain the necessary fixes. 10.1.x users are advised to upgrade to 10.2.2.

The updates also resolve 33 moderate security defects, ranging from out-of-bounds reads, use-after-free, and buffer overflows to authorization bypass, identity header forgery, cache key collision, log injection, and null pointer dereference issues.

“Fixed releases are available now, and all users are strongly encouraged to upgrade promptly,” the ASF notes. It makes no mention of any of these vulnerabilities being exploited in the wild.

**Related:**
[Mitel Details Eight Exploited MiCollab Flaws as CISA Sounds Alarm](https://www.securityweek.com/mitel-details-eight-exploited-micollab-flaws-as-cisa-sounds-alarm/)

**Related:**
[Fresh Acronis cPanel Backup Plugin Flaws Exploited in Attacks](https://www.securityweek.com/fresh-acronis-cpanel-backup-plugin-flaws-exploited-in-attacks/)

**Related:**
[Critical Ping Identity Vulnerability Exploited in Attacks](https://www.securityweek.com/critical-ping-identity-vulnerability-exploited-in-attacks/)

**Related:**
[Second Anthropic-Found Drupal Flaw Comes Under Attack](https://www.securityweek.com/second-anthropic-found-drupal-flaw-comes-under-attack/)
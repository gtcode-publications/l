---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-24T17:39:16.761780+00:00'
exported_at: '2026-12-24T17:39:18.685052+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/apache-traffic-server-patches-39.html
structured_data:
  about: []
  author: ''
  description: Apache Traffic Server fixes 39 vulnerabilities, including flaws that
    enable HTTP request smuggling and access control bypass.
  headline: Apache Traffic Server Patches 39 Vulnerabilities, Including Two CVSS 3.1
    Flaws Scoring 10.0
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/apache-traffic-server-patches-39.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Apache Traffic Server Patches 39 Vulnerabilities, Including Two CVSS 3.1 Flaws
  Scoring 10.0
updated_at: '2026-12-24T17:39:16.761780+00:00'
url_hash: e1dc9bae8138cb85e9ddf3b1b8ff20cb9ad81372
---

The Apache Software Foundation has fixed 39 security flaws in
**Apache Traffic Server**
, an open-source caching proxy that sits in front of websites and content delivery networks.

Two of the most serious let an attacker slip hidden requests past the proxy, and a third makes it skip IP-based access rules in some 10.2.x configurations.

The fixes are in versions 9.2.17 and 10.2.2, released on Tuesday. Two flaws carry the maximum CVSS 3.1 score of 10.0, though the project rates both as Important and they drop to 7.8 under CVSS 4.0. No exploitation of any of the 39 has been reported so far.

The 10.0 scores belong to
**CVE-2026-150577**
, one of the two smuggling flaws, and
**CVE-2026-150543**
, the access-rule flaw. The third headline issue,
**CVE-2026-150536**
, scores 9.3 under CVSS 3.1 and 9.2 under CVSS 4.0, and it affects far more releases than either.

Apache rates 5 of the 39 Important, 33 Moderate and 1 Low. Eight reach a critical-range score of 9.0 or higher under at least one of the two CVSS versions.

**CVE-2026-150577**
causes the proxy to treat a request with two Transfer-Encoding: chunked header lines as having no body, the project's
[security advisory](https://trafficserver.apache.org/security-2026-12.html)
says. The proxy then reads that body as more requests on the same connection.

That disagreement over where a request ends is the basis of request smuggling: whatever inspected the traffic earlier saw a single request, so the hidden ones can reach the systems behind the proxy unchecked. Only releases from 9.2.15 and 10.1.4 onward, through 10.2.1, are affected.

The second smuggling flaw, CVE-2026-150536, affects every 9.x and 10.x release up to and including 10.2.1. Traffic Server identifies well-known headers by a hash of the name plus its length, without comparing the name itself, so a crafted name that collides with a real header is treated as that header. The
[name-comparison fix](https://github.com/apache/trafficserver/commit/3035976)
now checks the bytes of the name.

The access-rule flaw, CVE-2026-150543, affects only 10.2.0 and 10.2.1. On those releases, the proxy skips IP-based remap ACL rules when the proxy.config.acl.subjects setting selects PLUGIN and no plugin has supplied a verified client address, leaving the resources those rules protect reachable.

A fourth Important-rated bug, CVE-2026-150582, lets clients bypass ip\_allow method restrictions, for example by sending a denied method in lower case. Masaori Koshiba reported the chunked-header flaw, and Omkhar Arasaratnam and Abraxas Labs the access-rule flaw.

| CVE | What it allows | CVSS 3.1 / 4.0 | Affected releases | Fixed in |
| --- | --- | --- | --- | --- |
| CVE-2026-150577 | Request smuggling via duplicated chunked headers | 10.0 / 7.8 | 9.2.15 to 9.2.16, 10.1.4 to 10.1.5, 10.2.0 to 10.2.1 | 9.2.17 / 10.2.2 |
| CVE-2026-150536 | Request smuggling via header-name hash collisions | 9.3 / 9.2 | 9.0.0 to 9.2.16, 10.0.0 to 10.1.5, 10.2.0 to 10.2.1 | 9.2.17 / 10.2.2 |
| CVE-2026-150543 | IP-based remap ACL rules fail open when the `PLUGIN` subject has no verified client address | 10.0 / 7.8 | 10.2.0 to 10.2.1 | 10.2.2 |

The chunked-header flaw is a regression from an earlier hardening change, security firm Corgea said in a
[technical analysis](https://corgea.com/research/apache-traffic-server-december-2026-request-smuggling-39-cves)
this week. The hardening change, made in April, rejects requests in which chunked is not the final transfer encoding.

It first shipped in
[July's security release](https://trafficserver.apache.org/security-2026-07.html)
, which fixed 34 flaws of its own, six of them request smuggling.

This week's fix updates the same check also to reject a chunked value repeated across duplicate header lines, as the
[corrective commit](https://github.com/apache/trafficserver/commit/fb5a8c8)
shows. Traffic Server's HTTP handling has drawn attention this year: in August, PortSwigger research exposed a
[separate desync zero-day](https://thehackernews.com/2026/08/ai-assisted-http-terminator-finds-novel.html)
in the proxy, which the researchers said was patched.

### What to Install

Users on 9.x should move to 9.2.17, and users on both 10.1.x and 10.2.x to 10.2.2, the advisory's per-branch instructions say. No new 10.1.x build shipped with this batch. Both builds are on the project's
[download page](https://trafficserver.apache.org/downloads.html)
.

Two of the 39, CVE-2026-150542 and CVE-2026-150548, already had 10.x fixes in the earlier 10.2.1 release. The first of the pair now also gets its 9.x fix, in 9.2.17, while the second lists no 9.x versions as affected.

For deployments that cannot update yet, Corgea suggests removing unneeded optional plugins and rejecting requests that carry more than one Transfer-Encoding line or repeat the chunked value at a front-end proxy or web application firewall. No similar edge rule reliably blocks the header-collision flaw, the firm says.

Canada's Centre for Cyber Security urged administrators to apply the updates in a
[patch advisory](https://www.cyber.gc.ca/en/alerts-advisories/apache-software-foundation-security-advisory-av26-1280)
on Thursday.

None of the three highest-scored flaws appeared in CISA's Known Exploited Vulnerabilities catalog as of Friday, and a check the firm ran on Thursday found no exploit code, no exploitation reports, and no KEV entries for any of the 39.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
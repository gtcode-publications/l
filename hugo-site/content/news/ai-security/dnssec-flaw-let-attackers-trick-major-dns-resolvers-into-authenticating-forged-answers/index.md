---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-29T03:49:42.533008+00:00'
exported_at: '2026-12-29T03:49:43.354972+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html
structured_data:
  about: []
  author: ''
  description: In tests, a DNSSEC flaw let BIND, Knot Resolver and PowerDNS Recursor
    mark forged addresses for nonexistent parent-zone names as authenticated.
  headline: DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating
    Forged Answers
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/dnssec-flaw-let-attackers-trick-major.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: DNSSEC Flaw Let Attackers Trick Major DNS Resolvers Into Authenticating Forged
  Answers
updated_at: '2026-12-29T03:49:42.533008+00:00'
url_hash: 09d44830e4662a342dfc393cf7dd7c4e4f4c4e96
---

A flaw in
**DNSSEC**
validation allowed three widely used DNS resolvers, BIND, Knot Resolver, and PowerDNS Recursor, to return forged addresses for nonexistent names and mark the answers as authenticated.

An attacker needed only a DNSSEC-signed domain of their own to make a vulnerable resolver serve forged answers for nonexistent names in the parent zone above it, without intercepted traffic or stolen keys. All four affected projects, Unbound among them, shipped fixes on July 22.

The three resolvers set the Authenticated Data (AD) flag on the forged answers in tests by Palo Alto Networks' Unit 42 and researchers at Purdue University, the University of Texas at Dallas and the University of California, Irvine.

That flag tells client software an answer passed DNSSEC validation, so anything trusting it could have accepted an address the parent domain's operator never published.

**DNSSEC**
has a resolver check answers against signatures that each zone's owner publishes. To save queries, a resolver can also reuse a validated, cached proof that a range of names does not exist, answering later queries itself. This feature, called
**aggressive synthesis**
, is on by default in all four products, the team says, and BIND's maintainer confirms it for the product's synth-from-dnssec setting.

The failure appears where the standards meet. The researchers found it by modeling ten DNSSEC documents using formal verification tools, and their
[technical analysis](https://unit42.paloaltonetworks.com/dnssec-insights-acm-ccs-2026/)
shows how a signature from a child zone could pass a vulnerable resolver's checks as if it covered a wildcard in the parent zone.

The resolver then answered queries for nonexistent parent-zone names itself, serving the forged address with the flag set.

The demonstrated technique worked only against parent zones that are nonexistent in NSEC records, one of DNSSEC's two denial methods, and left records that already exist intact.

Unbound stopped the basic attack with an error response. One variant still produced a forged answer there, but without the authenticated flag. Two other resolvers the team tested, Technitium and Hickory DNS, returned no forged answer at all.

The team reported the flaw to the four projects in April, and all of them published fixed releases on July 22. The versions below come from each project's own advisory or release notes.

| Product | Tracking ID | Affected, per the project | First fixed | Record |
| --- | --- | --- | --- | --- |
|  |  |  |  |  |
| --- | --- | --- | --- | --- |
| BIND 9 | CVE-2026-11721 | 9.11.0 through 9.18.50, 9.20.0 through 9.20.24, 9.21.0 through 9.21.23, and the Supported Preview Edition | 9.20.26, 9.21.24 and 9.20.26-S1 | [security advisory](https://kb.isc.org/docs/cve-2026-11721) |
| Unbound | CVE-2026-44690 | 1.7.0 up to and including 1.25.1, when `aggressive-nsec` is enabled | 1.25.2, with a vendor patch for 1.25.1 | [Unbound advisory](https://nlnetlabs.nl/downloads/unbound/CVE-2026-44690.txt) |
| PowerDNS Recursor | CVE-2026-52688 | Up to and including 5.2.11, 5.3.8 and 5.4.3 | 5.2.12, 5.3.9 and 5.4.4 | [PowerDNS advisory](https://doc.powerdns.com/recursor/security-advisories/powerdns-advisory-2026-10.html) |
| Knot Resolver | None issued | No full list published. Version 6.2.0 was vulnerable in the team's tests | 5.7.7 and 6.4.1 | [release announcement](https://lists.nic.cz/hyperkitty/list/knot-resolver-announce%40lists.nic.cz/thread/UZVJOPBAR2O2G7RF73KOKAQ4I66DLBOG/) , [release notes](https://www.knot-resolver.cz/2026-07-22-knot-resolver-6.4.1.html) |

The Internet Systems Consortium (ISC), which maintains BIND, says no workaround is known, and the other projects list none. Its advisory also names no fixed release for the older 9.18 branch.

The researchers' advice is to update and keep DNSSEC validation on.

One fix is easy to miss. "The Knot Resolver fix has no CVE identifier," the team wrote, so an update process keyed to CVE alerts has nothing to match those releases against.

CZ.NIC, Knot Resolver's maintainer, documented the corrections in both the 5.x and 6.x branches, and neither announcement carries an identifier either.

Distribution packages lag in places as well. As of publication, Debian's security tracker lists the Debian 12 build of PowerDNS Recursor as vulnerable in its
[Recursor entry](https://security-tracker.debian.org/tracker/CVE-2026-52688)
, and Debian stopped updating that package. Its
[Unbound entry](https://security-tracker.debian.org/tracker/CVE-2026-44690)
lists the Debian 12 builds as vulnerable too, while Debian 13 ships fixed packages for both.

"We are not aware of any active exploits," ISC said when it disclosed the flaw on July 22, and the account the researchers published this week reports no attacks either. As of today, none of the three CVEs appears in CISA's
[KEV catalog](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
, the U.S. government's list of flaws known to be exploited.

How many unpatched resolvers remain is unknown. On May 1, before the fixes, the team found that 3,742 of the 62,618 validating open resolvers it examined, about 6%, used the caching feature the attack needs. The scan did not test whether any of them could actually be poisoned.

The parent zone has to supply the right proof too. A September 9 survey, reported in the team's
[extended paper](https://arxiv.org/pdf/2512.11431)
, found 51 of 1,438 top-level domains returning the NSEC proof the technique relies on. Another 1,309, or 91%, used NSEC3, against which the technique was not demonstrated.

PowerDNS scored the flaw 7.5 out of 10, the same severity BIND's maintainer assigned, and its advisory lists "Risk of system compromise: None."

The researchers presented the work at the DNS-OARC conference in November. They call it, to their knowledge, the first protocol-level attack that leads a validator following the rules to complete its checks and vouch for attacker-chosen data.

Their cure is a change to the standards themselves. Last week, they revised a
[proposed update](https://datatracker.ietf.org/doc/draft-zhang-dnssec-wildcard-validation/03/)
to RFC 4035 and RFC 8198 that would require a signature to authenticate only names within the zone that signed it, and maintain that boundary when cached data is reused.

The proposal remains an individual submission to the IETF, and the team says the choice between an errata fix and a full update to the standards is still under discussion.

The same analysis revealed two further flaws that can cause resolvers to suppress real answers. Those are separate findings, with their own conditions and advice.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
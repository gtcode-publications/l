---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-28T23:57:45.235929+00:00'
exported_at: '2026-12-28T23:57:47.352470+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html
structured_data:
  about: []
  author: ''
  description: W3C reset all account passwords after an attacker exploited a critical
    Nu HTML Checker flaw to steal password hashes and access staff mailboxes.
  headline: Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password
    Hashes
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/hacker-breaches-w3c-via-critical-html.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Hacker Breaches W3C via Critical HTML Validator Flaw, Steals Account Password
  Hashes
updated_at: '2026-12-28T23:57:45.235929+00:00'
url_hash: b0131a4859cc532a8cbbf6ccdc21bb2f73306569
---

The
**World Wide Web Consortium**
(W3C), the web standards organization, has reset every account password after an attacker broke into its network through its public HTML validator and copied its store of hashed account passwords, the organization said yesterday.

The attacker got in late last week and moved through internal systems for 32 hours before being cut off.

The attacker also read or copied several staff and board mailboxes, and member records, internal documents, and source code were within reach.

The flaw is in the
**Nu HTML Checker**
, the open-source software behind the validator, which organizations can also run as their own web service.

Its maintainers released a fix today and told anyone running the checker as a web service to upgrade and to look for signs that their own servers were attacked.

The flaw lets anyone who can send requests to a checker running as a web service run commands on the server, with no login or user interaction needed, the maintainers said in their
[security advisory](https://github.com/validator/validator/security/advisories/GHSA-h42g-x9f9-rgvr)
. They rate it critical, with a CVSS score of 9.8. The flaw is tracked as
**GHSA-h42g-x9f9-rgvr**
and has no CVE identifier.

The fix is in version 26.12.22. Running commands needs a Saxon build that allows its Java extension calls: the Saxon 9.1 bundled in vnu.jar, vnu.war, the npm package and the Docker image does, and so do the Saxon-PE and Saxon-EE editions. The Maven artifact comes with Saxon-HE, which refuses those calls, so an attacker there can read files on the server but not run commands.

The attacker used the flaw to run commands on the validator's servers, then moved deeper with SSH keys and system passwords found along the way, including credentials the configuration and backup systems rely on, the organization said in its
[incident report](https://www.w3.org/blog/2026/security-incident-of-19-20-december-2026/)
.

That gave the attacker read access to many of its servers, its configuration management system and its source code repositories. An alert about an access token the organization had not created led to the discovery the next day, and the attacker's access was cut off that same day.

The copied directory is the one that stores account credentials, and the organization has not said how many password hashes it held. "Passwords are not stored in plain text, but hashes can be attacked offline," the report says.

The attacker searched the stolen mail for payment, banking and cryptocurrency terms, which the organization takes as a sign of a financial motive. Some of the messages relate to invoices and bank transfers, as does ordinary business mail. The organization has found no evidence to date that this information has been misused.

Everything the attacker could read is treated as exposed: internal databases holding member and participant records; internal documents and support tickets, some of which are restricted to members and the board; source code; configuration; and the credentials that its servers use to communicate securely with each other.

The organization verified that its specifications and published documents were unchanged and found no evidence that the attacker sent email from its systems.

Every account holder now needs a new password. The organization recommends:

* Set a new password through the
  [account recovery page](https://www.w3.org/account/recover/)
  , and change it on any other service where it was reused.
* Confirm any message that appears to come from the organization and asks for an urgent payment or new bank details through a channel you already trust.
* Watch for phishing that quotes real conversations: the organization never asks for a password by email.

"The attack spread because a single compromised public service could reach too much of our internal network, and because some long-standing credentials gave broad access," the report says.

In response, every credential its systems use is being replaced, from database passwords to TLS certificates, and the affected servers have been cleaned or rebuilt. The organization plans to isolate services that process content from the internet, harden its backup and configuration systems, move secrets into a dedicated secrets manager and add alerting that catches unusual activity within minutes.

The validator and five other checking services remain offline, according to their
[service status](https://status.w3.org/incidents/rldclvrkyfxb)
pages. The validator will stay down until the fix is in place and the service runs in a more isolated environment.

### What Self-Hosted Checker Operators Should Do

The flaw that let the attacker into W3C comes down to how the checker service handled schemas, the rule files it checks documents against. The service fetched and compiled any schema a request named.

A Schematron schema could then call Java functions through the bundled Saxon component, including the function that runs system commands, and could also read files on the server, the advisory says.

Version 26.12.22 closes the route: the service now accepts only the schemas it loads at startup from its presets file and its built-in checkers, Schematron support has been removed, and Saxon is no longer bundled or declared as a dependency.

Exposure before the fix depends on how the checker runs:

| Deployment | Exposure before 26.12.22 | Action |
| --- | --- | --- |
| Web service run from `vnu.jar` , `vnu.war` , the npm `vnu-jar` package or the Docker image | Command execution and file reads by anyone who can send requests | Upgrade to 26.12.22 or later and investigate past exposure |
| Service built on the Maven artifact `nu.validator:validator` with its declared Saxon-HE | File reads remain possible, command execution is refused | Upgrade, and work out which files the service account could read |
| Command-line checker with operator-supplied input | Not affected by itself | Check for wrappers that pass untrusted schema URLs to the CLI or to `SimpleDocumentValidator` |

Operators who cannot upgrade yet should keep untrusted clients away from the service, or put a reverse proxy in front of it that rejects any request whose schema or preset parameter is not exactly a value from the presets file. The filter has to cover POST bodies as well as query strings, because the checker's own form sends both parameters as multipart form data.

"Treat a server that's been reachable this way as possibly compromised," the maintainers wrote. They advise checking access logs for schema or preset values not from the presets file, and rotating every credential that the checker's user account can read.

POST bodies do not appear in most access logs, so a clean log search does not rule out an attack. The checker also fetches whatever URL it is given by design, so it should not be able to reach internal services at all.

The fixed packages were published to npm and Maven Central today, according to registry records.

The organization has not said how many accounts, mailboxes, or records are affected, nor who was behind the intrusion. A fuller report is promised once the investigation is complete.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
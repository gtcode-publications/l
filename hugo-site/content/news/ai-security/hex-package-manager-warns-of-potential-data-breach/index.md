---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-13T23:43:49.456026+00:00'
exported_at: '2026-12-13T23:43:51.531615+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/hex-package-manager-warns-of-potential-data-breach
structured_data:
  about: []
  author: ''
  description: Hex says hackers exploited a hex.pm vulnerability to execute commands,
    potentially reading data stored in databases.
  headline: Hex Package Manager Warns of Potential Data Breach
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/hex-package-manager-warns-of-potential-data-breach
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Hex Package Manager Warns of Potential Data Breach
updated_at: '2026-12-13T23:43:49.456026+00:00'
url_hash: 3afedbc2a8fd3dcde6ed16c4a043a257bed2babf
---

**Hex, the package manager for Elixir and Erlang, fell victim to a cyberattack involving unauthorized access to its web servers.**

The incident occurred on November 23, when the attackers exploited a vulnerability in hex.pm to execute commands. The attack was immediately blocked, and the underlying security defect was addressed within 20 minutes.

Between 18:16 and 18:29 UTC, the attacker sent 69 malicious requests, affecting six web servers. At 18:30, Hex replaced all hex.pm servers with patched versions rejecting the payload, and its firewall rule fully blocked the attacker’s traffic at 18:33.

“We found no evidence of unauthorized package modifications, database changes, or that the attacker maintained access to our systems,” the package manager
[explains](https://hex.pm/blog/security-incident-on-hexpm)
.

According to Hex, potential access to database contents, such as email addresses, password hashes, API key hashes, sessions, second factor authentication secrets, and audit logs, cannot be ruled out.

While all the observed reads of private packages came from Hex servers, any read from a compromised server would appear legitimate, it says. Additionally, database and private documentation reads are not logged, hindering visibility into potential data exposure.

Advertisement. Scroll to continue reading.

“The attacker’s commands could read the credentials our servers use, so we replaced them: the storage, CDN, email and database credentials, and the keys that sign sessions and access tokens. This logged everyone out of hex.pm and Hex clients,” Hex notes.

The package manager has been working on a new registry signing system with key rotation support. Until new Hex client iterations are rolled out, users should avoid fetching packages from third-party mirrors and rely only on repo.hex.pm.

Hex also recommends that all account holders change their hex.pm passwords and reset their two-factor authentication.

“Because email addresses may have been exposed, be careful with emails that claim to come from Hex. Please double-check that the links they contain lead to hex.pm,” the package manager says.

The attackers exploited an unauthenticated deserialization of untrusted data bug (tracked as
[CVE-2026-129514](https://cna.erlef.org/cves/CVE-2026-129514.html)
, CVSS score of 10) that allowed them to execute OS commands via a crafted Erlang external term format request body and gain remote code execution (RCE).

Hex discovered that the Ash Framework was also impacted by the same class of vulnerability. Ash patched the flaw (tracked as
[CVE-2026-124283](https://cna.erlef.org/cves/CVE-2026-124283.html)
) on November 24, warning it could lead to code execution or SQL injection.

Associated security defects were also patched in two other Elixir libraries: namely db\_connection (
[CVE-2026-133555](https://cna.erlef.org/cves/CVE-2026-133555.html)
) and flop (
[CVE-2026-130411](https://cna.erlef.org/cves/CVE-2026-130411.html)
).

**Related:**
[Critical Juniper Session Smart Conductor Flaw Exploited in Attacks](https://www.securityweek.com/critical-juniper-session-smart-conductor-flaw-exploited-in-attacks/)

**Related:**
[Mitel MiCollab Zero-Days Exploited in Suspected AI-Assisted Attacks](https://www.securityweek.com/mitel-micollab-zero-days-exploited-in-suspected-ai-assisted-attacks/)

**Related:**
[Drupal Installer Patch Left a Gap Attackers Are Already Exploiting](https://www.securityweek.com/drupal-installer-patch-left-a-gap-attackers-are-already-exploiting/)

**Related:**
[Hackers Exploit Unpatched Flaw in Defunct Idunno AntiCsrf Library](https://www.securityweek.com/hackers-exploit-unpatched-flaw-in-defunct-idunno-anticsrf-library/)
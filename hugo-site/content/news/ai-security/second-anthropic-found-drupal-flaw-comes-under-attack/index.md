---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-25T18:24:27.379088+00:00'
exported_at: '2026-12-25T18:24:29.204299+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/second-anthropic-found-drupal-flaw-comes-under-attack
structured_data:
  about: []
  author: ''
  description: Drupal is warning users that CVE-2026-154269, another vulnerability
    discovered by Anthropic’s OSS Scanner, is being exploited in the wild.
  headline: Second Anthropic-Found Drupal Flaw Comes Under Attack
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/second-anthropic-found-drupal-flaw-comes-under-attack
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Second Anthropic-Found Drupal Flaw Comes Under Attack
updated_at: '2026-12-25T18:24:27.379088+00:00'
url_hash: c484d588a46103034b873e835c93d82639671ae3
---

**Drupal is warning users that another vulnerability discovered by Anthropic’s OSS Scanner is being exploited in the wild.**

The vulnerability, tracked as CVE-2026-154269, appears to have been exploited as a zero-day, with
[Drupal reporting in-the-wild exploitation](https://classic.drupal.org/sa-core-2026-020)
the same day it released patches.

Fixes have been released for Drupal 11 and 12. Drupal 10 has reached end of life and no longer receives security fixes, but developers are making an exception for CVE-2026-154269 and have released a patched version (10.6.24).

The vulnerability affects Drupal’s JSON:API module, which enables applications to access website data through web services.

Due to inadequate authorization checks, an unauthenticated attacker can retrieve information that should not be publicly accessible. Websites that do not have the module installed are not affected.

“Drupal Steward blocks some but not all known attack vectors for this vulnerability. Sites should still plan to upgrade immediately since sensitive data may be exposed even for sites with Drupal Steward,” developers noted.

Advertisement. Scroll to continue reading.

Drupal has not disclosed the scale of the attacks or who is behind them.

Anthropic’s OSS Scanner, which provides recurring AI-powered security assessments for participating open source projects at no cost, has been credited with identifying three underlying weaknesses.

The cybersecurity agency CISA added CVE-2026-154269 to its KEV catalog on Thursday, instructing federal agencies to address it by December 20.

News of CVE-2026-154269’s exploitation comes just weeks after Drupal site owners and administrators were warned about attacks targeting a flaw tracked as CVE-2026-132165 and dubbed
[Fail2Install](https://www.securityweek.com/drupal-flaw-found-by-anthropic-scanner-exploited-in-attacks/)
, which was also discovered by Anthropic’s OSS Scanner.

CVE-2026-154269 is at least the fourth Drupal core vulnerability
[exploited](https://www.securityweek.com/drupal-installer-patch-left-a-gap-attackers-are-already-exploiting/)
in 2026, or the fifth if a
[Commerce Core module vulnerability](https://www.securityweek.com/drupal-commerce-core-vulnerability-exploited-against-online-stores/)
is included.

**Related**
:
[Barracuda Warns of Third Exploited ESG Vulnerability Since November](https://www.securityweek.com/barracuda-warns-of-third-exploited-esg-vulnerability-since-november/)

**Related**
:
[Recently Patched FortiWeb Vulnerability Comes Under Attack](https://www.securityweek.com/recently-patched-fortiweb-vulnerability-comes-under-attack/)

**Related**
:
[SonicWall Fixes SMA 1000 Flaw After Suspected Attacks](https://www.securityweek.com/sonicwall-fixes-sma-1000-flaw-after-suspected-attacks/)
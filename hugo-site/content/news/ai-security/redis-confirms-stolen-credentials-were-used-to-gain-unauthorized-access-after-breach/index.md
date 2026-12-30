---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-30T00:26:12.859998+00:00'
exported_at: '2026-12-30T00:26:15.004239+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html
structured_data:
  about: []
  author: ''
  description: Redis says credentials exposed in a breach of its development systems
    were used to gain unauthorized access and attempts to use them continue.
  headline: Redis Confirms Stolen Credentials Were Used to Gain Unauthorized Access
    After Breach
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/redis-confirms-stolen-credentials-were.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Redis Confirms Stolen Credentials Were Used to Gain Unauthorized Access After
  Breach
updated_at: '2026-12-30T00:26:12.859998+00:00'
url_hash: f8548b41fbc0b125e5d389b26ac6bba8bbad9666
---

**

Swati Khandelwal
**

Dec 23, 2026

Cloud Security / Data Breach

Credentials exposed in last week's breach of Redis's development systems have been used to gain unauthorized access, the company said yesterday.

It has restricted the access it found, is still seeing attempts to use the exposed credentials, and has identified no additional affected customers.

Which systems the credentials unlocked, when the access began, and who was behind it remain undisclosed. The company has found no evidence that its published software was modified, and has not confirmed any additional exposure of customer database contents beyond the backups disclosed last week.

The company said it "identified and restricted access obtained using some of those credentials." It is verifying that the affected credentials and sessions can no longer be used.

On Monday, the company detected and blocked automated password-guessing attempts against Redis Cloud sign-in, according to the
[incident update](https://redis.io/blog/security-incident-redis-development-systems-122026/)
. Its investigation so far has found no evidence that a customer account was accessed through those attempts, and it did not link them to the intruder who breached its development systems.

The
[December breach](https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html)
began on December 13, when an attacker accessed a service the company uses to manage software test results and read stored credentials with a compromised access key.

The next day, the attacker used compromised GitHub tokens to plant malicious workflows in the company's repositories. The ones in internal repositories ran and exposed a limited number of credentials.

The attacker also retrieved 8.4 MB of backup data from 26 entry-level customer databases bought through third-party services. The owners of all affected databases have been contacted. The company found no access to the systems that run customer databases, and no production database was affected.

Redis completed its review of its software releases last week: the attacker did not modify, replace, or publish any of its software.

Its current guidance:

* If you install Redis Open Source from packages.redis.io, remove the old signing key and configure the replacement before your next install or update, following the
  [APT instructions](https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/apt/)
  or
  [RPM instructions](https://redis.io/docs/latest/operate/oss_and_stack/install/install-stack/rpm/)
  .
* For Redis Cloud accounts, enable multi-factor authentication or single sign-on (see the
  [MFA instructions](https://redis.io/docs/latest/operate/rc/security/access-control/multi-factor-authentication/)
  ) and use a password that is not used anywhere else.
* You do not need to roll back, pin, or reinstall any Redis software because of the breach. Earlier advice to pin to versions released before December 14 no longer applies.

The investigation is continuing, and the company said it will contact affected customers directly and update its advisory if it confirms any additional customer impact.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
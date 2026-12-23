---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-23T18:05:16.046938+00:00'
exported_at: '2026-12-23T18:05:17.454894+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/redis-development-systems-hacked-customer-data-exposed
structured_data:
  about: []
  author: ''
  description: Redis has disclosed a cyber incident impacting multiple GitHub accounts
    and repositories, CI/CD secrets, and backup data.
  headline: Redis Development Systems Hacked, Customer Data Exposed
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/redis-development-systems-hacked-customer-data-exposed
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Redis Development Systems Hacked, Customer Data Exposed
updated_at: '2026-12-23T18:05:16.046938+00:00'
url_hash: 94534cdb739b3ea4ded84277f3bc1ef3b30cc25b
---

**On Wednesday, Redis (Remote Dictionary Server), one of the most widely used databases, confirmed it has fallen victim to a cyberattack.**

The attack started on December 13, when a threat actor accessed a Redis service for test result management and read stored credentials.

The next day, the attacker used a compromised GitHub token for a Redis engineer’s GitHub account to push malicious workflows designed to dump CI/CD secrets from both internal and public repositories.

From the internal repos, the code exposed credentials in job output and wrote them to files in some instances. The workflows were also designed to dump credentials from nine public repositories, including Redis Search, RedisJSON, and Redis Time Series projects.

Redis says it has disabled GitHub Actions across all impacted repositories, reviewed GitHub logs, and rotated the potentially affected credentials.

“We isolated affected development and test systems, restricted automated deployments, and disabled the access key used to access backup storage. By December 15, we had confirmed that GitHub Actions was disabled across 208 repositories in our incident inventory,”
[Redis said](https://redis.io/blog/security-incident-redis-development-systems-122026/)
.

Advertisement. Scroll to continue reading.

The threat actor read files from the storage for Redis Software distribution, but did not write files or delete them.

Additionally, the attacker used a second engineer’s compromised account to access the Redis Cloud Terraform provider repository, but did not push a malicious workflow.

However, Redis Cloud Terraform provider version 2.21.0 was published on December 14, and Redis is verifying it against its source and build records. The audited logs/Docker Hub records showed no confirmed tampering of packages or container images.

According to
[StepSecurity](https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline)
, the attacker pushed 27 commits to the nine public repositories. One was a probe, while the other 26 added the secret-dumping workflows.

[Aikido](https://www.aikido.dev/blog/redis-github-accounts-compromised)
explains that each branch was deleted immediately after the push. This also applies to the Redis Cloud Terraform provider repo, where the attacker created the branch three times.

While no official Redis client library was affected, the threat actor accessed Redis Cloud data. They exfiltrated 8.4 MB of data associated with the backups of 26 customer databases on its entry-level tier for third-party services.

“We replaced three GitHub App keys used for releases in Redis JSON, Redis Time Series, and Redis Bloom. We revoked the old keys and verified that each app had only its new key registered. Our broader credential review covers cloud access keys, AI service credentials, and the crates.io publishing token for jsonpath\_rs,” Redis says.

Additionally, it replaced the previous Open Source Redis signing key, created separate signing keys for APT and RPM, and started generating signatures in AWS Key Management Service (AWS KMS) to keep the private signing keys out of GitHub Actions.

This means that users need to remove the old signing key and configure the new one before future installs or updates.

**Update:**
*On December 17, Redis said that its review of software releases did not reveal malicious modifications:*

&gt; “We have completed our review of Redis software releases. The attacker did not modify, replace, or publish any Redis software. This covers Redis Open Source, Redis Software (Redis Enterprise), Redis Cloud, Redis modules, the official Redis container images, the Redis client libraries, and the Redis Cloud Terraform provider. These are safe to use, and you do not need to roll back, pin, or reinstall any version because of this incident.”

**Related:**
[Abbott Data Breach Reportedly Impacts 14.5 Million People](https://www.securityweek.com/abbott-data-breach-reportedly-impacts-14-5-million-people/)

**Related:**
[Trend Micro Hacked via NemesIIS Vulnerability](https://www.securityweek.com/trend-micro-hacked-via-nemesiis-vulnerability/)

**Related:**
[Deloitte Notifies US Employees of Payroll Data Breach](https://www.securityweek.com/deloitte-notifies-us-employees-of-payroll-data-breach/)

**Related:**
[GitHub Confirms Customer Data Stolen in May Cyberattack](https://www.securityweek.com/github-confirms-customer-data-stolen-in-may-cyberattack/)
---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-22T00:56:32.965539+00:00'
exported_at: '2026-12-22T00:56:35.216696+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html
structured_data:
  about: []
  author: ''
  description: An attacker used two Redis engineers' GitHub accounts to target secrets
    across nine repositories, including a Linux package signing key.
  headline: Two Redis Engineers' GitHub Accounts Hijacked in Attack Targeting Linux
    Package-Signing Key
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Two Redis Engineers' GitHub Accounts Hijacked in Attack Targeting Linux Package-Signing
  Key
updated_at: '2026-12-22T00:56:32.965539+00:00'
url_hash: d0b6930b6246aa5ab1d735c5f51e270265d6a7e7
---

An attacker used two
**Redis**
engineers' GitHub accounts on Monday to push secret-dumping workflows to nine of Redis's code repositories, according to two security firms. Redis confirmed the attack on December 16.

Two of those workflows reached for the part of Redis's build system that holds the key used to sign its Linux software packages.

The attacker did obtain secrets. In a
[statement](https://redis.io/blog/security-incident-redis-development-systems-122026/)
published December 16, Redis said the malicious workflows exposed credentials in its internal repositories, and that the attacker separately retrieved backup data from 26 customer databases. No tampered software release has turned up. Redis says it has found no confirmed tampering of its packages or container images in the records reviewed so far, and that its release review continues.

Redis now traces the intrusion to December 13, the day before the pushes, when the attacker gained access to a service the company uses to manage software test results and, later that day, used a compromised access key to read stored credentials. The statement does not say how that first foothold was gained, and it attributes the repository pushes to compromised GitHub tokens rather than naming any engineer's account.

### Why a Benchmarking Tool Put the Signing Key in Reach

GitHub Actions runs a project's build jobs and hands each job the stored secrets it is allowed to see, and anyone who can write to a repository can add a new job.

StepSecurity, a security company that reconstructed the incident from GitHub's public records, traced the most serious exposure to memtier\_benchmark, a load-testing tool Redis maintains and ships through the same package servers as the Redis server itself.

That tool's December 8 release ran a signing job in an environment named Build that loaded the private key for the packages.redis.io APT indexes. The environment limited neither which code branches could use it nor who had to approve it, so a job on a throwaway branch could call it, and both of the attacker's workflows in that repository requested it.

The key is the one Redis's
[install instructions](https://redis.io/docs/latest/operate/oss_and_stack/install/archive/install-redis/install-redis-on-linux/)
tell Debian and Ubuntu users to trust, and it signs the index that tells the system a package is genuine.

Copying it alone would not let an attacker serve a fake package. That would also require write access to the storage behind the repository, and if the key left the build system, Redis would have to issue a new one for every user to import, as the researchers set out in their
[technical analysis](https://www.stepsecurity.io/blog/redis-ci-account-compromise-timeline)
.

Across the nine repositories, the attacker pushed 27 commits in about 15 minutes: one harmless probe, then 26 secret-dumping workflows. Each read every secret its job could see and either printed it to the public build log, hex-encoded so GitHub's masking did not catch it, or wrote it back into the repository. None of the payloads sent data to an outside server.

Aikido Security, the application security firm behind the
[initial disclosure](https://www.aikido.dev/blog/redis-github-accounts-compromised)
, says the secrets the workflows could read include Amazon Web Services keys, two GitHub App private keys, a publishing token for the jsonpath\_rs software library, and tokens for OpenAI and Claude Code.

A second account cycled the same branch three times in the Redis Cloud Terraform provider without pushing a workflow, and a tag push from it started that provider's version 2.21.0 release during the window. The firm reviewed that release and found its changes routine. Who pushed the tag is not known.

What actually ran is harder to pin down. The attacker's workflow survives in a single repository, with a single run that records no jobs, and the run numbers show four earlier runs that were deleted.

The firm assesses that the workflows probably ran and the attacker probably obtained the secrets, on four points, though it found no record of secrets leaving GitHub and no dump landing on any branch.

Redis's statement settles part of that. In its internal repositories, the company says, the workflows did expose credentials in job output and in some cases wrote them to files. The credentials reachable from the nine public repositories it describes as at risk, and says it has rotated.

### What Redis Users Should Do Now

Both firms say to pause automatic upgrades rather than assume tampered releases, and to pin what is already installed.

1. Pin Redis packages, container images, and the Terraform provider to versions released before December 14, and inventory anything installed since.
2. Because a version number alone will not catch a file swapped under the same name, pin package checksums or install from your own mirror, and pin images by digest.
3. If you run the official Redis 8.2, 8.4, 8.6 or 8.8 images, note that they build the Search, JSON and time-series modules from GitHub tags that are not write-protected, so a moved tag would reach them on the next rebuild. The redis:8 and 8.10 images use a checksum-pinned archive instead.
4. Watch the signing key's fingerprint for any change, and verify any replacement through a different channel than the one it replaces.

Redis's own December 16 guidance is to contact Redis Support before changing versions, naming the package, container image, Helm chart or Terraform provider in use, and to keep APT signature verification enabled. Anyone who installed or updated Redis Software on or after December 14 is asked to do the same.

The company has rotated some of what was at risk. It revoked the stolen GitHub tokens on December 14, replaced the private keys for three of its GitHub Apps, disabled the access key used against its backup storage, and rotated the credentials at risk from its public repositories, its statement says. The cloud access keys, the AI service credentials and the jsonpath\_rs publishing token remain under review, and Aikido's advice, to treat a secret as in the attacker's hands until its rotation is announced, still applies to those.

This is the third such incident at a major vendor this month. The next day, an attacker ran a near-identical workflow template in
[the bex attack](https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html)
, though a shared template does not prove a shared operator.

On December 5,
[the HashiCorp attack](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html)
used two automation accounts to push secret-stealing code to 12 repositories, after which the vendor paused its releases and told users to hold automated upgrades.

Redis's December 16 statement answers much of what only the company's own records could settle. What it does not say is whether the signing key was copied. Rotation of the key is underway, Redis says, with a replacement to be deployed and instructions for users to follow, and its release review continues.

### Update: Redis Confirms the Attack and 26 Exposed Customer Backups

On December 16, Redis published
[a statement](https://redis.io/blog/security-incident-redis-development-systems-122026/)
confirming the attack and widening its known scope. Malicious workflows also reached internal repositories, where they exposed credentials in job output and in some cases wrote them to files, and by December 15 the company had confirmed GitHub Actions was disabled across the 208 repositories in its incident inventory.

The most concrete harm Redis reports is to customers. Using a compromised access key, the attacker retrieved 8.4 MB of backup data from 26 entry-level Redis databases purchased through third-party services. Redis says it has contacted the owners of all affected databases directly and that the exposure does not extend to any other tier.

On the release that shipped during the attack window, Redis's GitHub audit confirmed that no malicious workflow was pushed to the Terraform provider repository, matching the security firms' account. Verification of version 2.21.0 against its source and build records is still pending, and the temporary branch activity is under a separate review.

Redis says several of its reviews remain in progress and that the statement will be updated as more is verified.

*(The story was updated after publication on December 17, to include Redis's December 16 statement confirming the attack.)*

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
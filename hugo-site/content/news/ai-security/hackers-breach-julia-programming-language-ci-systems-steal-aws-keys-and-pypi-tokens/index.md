---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-21T21:49:23.743576+00:00'
exported_at: '2026-12-21T21:49:24.866946+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/hackers-breach-julia-programming.html
structured_data:
  about: []
  author: ''
  description: Julia's second CI breach this year exposed AWS keys and PyPI tokens,
    with no evidence of tampered artifacts or malicious package releases.
  headline: Hackers Breach Julia Programming Language CI Systems, Steal AWS Keys and
    PyPI Tokens
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/hackers-breach-julia-programming.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Hackers Breach Julia Programming Language CI Systems, Steal AWS Keys and PyPI
  Tokens
updated_at: '2026-12-21T21:49:23.743576+00:00'
url_hash: 6d181fbae688407776d2f95e4f745b1b80b3d71f
---

Attackers stole live secrets from the continuous integration (CI) systems that build and ship the
**Julia programming language**
, including 4 AWS access keys and 2 PyPI publishing tokens, the project's maintainers disclosed this week.

The access issue has been mitigated, and the maintainers do not believe users need to take any action.

The project's own checks have turned up no tampered artifacts and no malicious releases of the Python packages those tokens could publish, but gaps in its logging mean the theft of package server access logs cannot be ruled out.

It is the second compromise of the project's CI secrets this year, and it spread because a sealing key exposed in the earlier incident was reused for ecosystem-wide secrets and leaked.

Julia is an open-source language whose project says it has been downloaded more than 100 million times.

The trouble surfaced on the day of the disclosure, when the security team at
**turbopuffer**
, a vector-search company, reported that an IAM user from the project's AWS account had tried to access the search company's systems, the
[security advisory](https://discourse.julialang.org/t/security-advisory-no-user-action-required-wide-scale-compromise-of-ci-secrets/143871)
says.

That user was used only for testing CI scripts, and the repository in question contained an accidentally checked-in copy of the key that seals its own CI secrets.

Scanning for other leaks then turned up the bigger problem. The sealing key for Julia's base CI, the same key compromised in May through an arbitrary code execution issue found by security researchers, had been reused for ecosystem-wide secrets and had leaked in the output of a SciML benchmarks repository.

The team had been "under the mistaken impression that these keys were separate," the advisory says.

That earlier compromise forced the project to halt all CI services when it was disclosed on June 11, with the maintainers saying at the time they had "no evidence of any malicious activity." All signing secrets were rotated by July 3, according to the
[June disclosure](https://discourse.julialang.org/t/psa-all-ci-services-temporarily-halted/137559)
.

These are the live secrets the attacker obtained, since revoked, and what the project's logs show about each:

* **4 AWS IAM access keys**
  : CloudTrail recorded 154 to 205 attempted API calls on each, mostly attempts to collect data or run inference on AWS Bedrock. Nearly all failed against narrowly scoped permissions.
* **2 PyPI publishing tokens**
  : live tokens for the enzyme-ad and enzyme-jax package accounts, which logs show were never used.
* **1 SSH deploy key**
  : used to create branches with GitHub Actions scripts in the SciMLBenchmarksOutput repository and to attempt privilege escalation, which the team believes failed, apart from the theft of the repository's Codecov upload token.
* **1 Cloudflare R2 access key**
  : broad enough, in theory, to overwrite artifacts served from Julia's package servers. Logs cannot show whether it was tried, a comparison with the upstream S3 store found no differences, and Julia checks every downloaded artifact against a tree hash before unpacking it.
* **The package server HLL key**
  : a secret used to hash the IP addresses in package server logs. It can confirm that a given IP address matches a stored hash, not reverse one, and the project is still deciding how to respond to its exposure.

Beyond that list, the attacker obtained a number of secrets that had already been revoked, and tried a leaked JuliaHub token that had already expired.

One of the AWS keys could also have reached the SciML documentation site, with no sign that it was used, and nothing indicates that the stolen Codecov token was used to falsify coverage reports.

The PyPI tokens could have been used to publish new releases of both Python packages. But the long-lived token had been out of use since a June
[migration pull request](https://github.com/EnzymeAD/Enzyme-JAX/pull/2516)
changed how releases are pushed, one of the packages' maintainers wrote in a follow-up, and PyPI's security logs show no suspicious activity.

Whether anyone copied the package server logs is the open question. One of the AWS keys could read their raw storage, and while the team considers theft unlikely, its logging cannot settle the point: "we cannot exclude the possibility that package server access logs may have been exfiltrated," the advisory says.

Those logs hold request IP addresses and usage statistics from the past 30 days, and no other user data. The advisory does not say when the malicious access began.

The project has also revoked a GPG signing key and asked Apple to revoke a code signing certificate, both of which were carried over from its base CI. It had moved to signing new binaries with a different certificate but had not revoked the old credentials, since the May intruder was a known, cooperating security researcher and the risk of misuse seemed small compared to the disruption to installed copies. This actor appears malicious, and that changed the calculation.

The revocations are why older versions of Julia can start failing signature checks, and some operating systems may refuse to launch them, depending on their settings.

The maintainers recommend moving to the latest supported point releases, currently 1.13.5 and 1.10.14, which are signed with unaffected keys. The new GPG key is listed in the project's
[verification instructions](https://julialang.org/downloads/manual-downloads/)
.

The attacker's apparent goal was to escalate access and eventually run AI inference on AWS Bedrock, the advisory says, working through rotating IP addresses that appear to come from compromised home routers.

The GitHub Actions scripts match an earlier, unsuccessful, AI-assisted campaign against the project's hosted CI, and the team believes the same actor, or at least a shared toolset, is behind both.

The defenders used AI as well. Claude Mythos 5.2 performed the primary investigation and mapped the full extent of the stolen credentials, while the human security team revoked them and contacted the affected projects.

The project continues to move away from long-lived API tokens and urges vendors to support OIDC workload federation or public-key authentication, or at least to offer revocation endpoints that work for whoever holds a stolen token.

### Update

Supply chain security company
**SafeDep**
said in a December 17
[technical analysis](https://safedep.io/blog/julia-sciml-ci-compromise)
that the reused sealing material reached the public through a failed Conda install step in a SciML benchmark: the error printed the job's full environment, including CI secret-sealing keys and a Buildkite token, into a published results page. Those values had been sitting in public build output and git history since August 4, 2023, and GitHub's log masking never applied because they appeared as page content rather than logs.

The advisory gave no start date for the malicious access. SafeDep's review of public repository records dates the attacker's pushes to December 7, nine days before the disclosure: 19 commits to about 10 branches under faked author names, followed by workflow runs that probed self-hosted runners for root access, Docker sockets and cloud credentials, and posted results to public ntfy.sh topics.

The same runs tried to assume cloud roles in two Julia AWS accounts and in six accounts belonging to unrelated organizations, using role names that appear in public CI configurations. Whether any attempt succeeded is not visible in public data, and only the account owners can check their logs.

The tooling matches other CI attacks this month, including last week's
[HashiCorp attack](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html)
, and the branch naming resembles the
[ARTEX framework](https://thehackernews.com/2026/12/artex-was-taken-down-but-7596-new.html)
, an AI-driven penetration testing tool, the company says. The shared tools and methods, it adds, do not prove that a single operator is behind these incidents.

The analysis includes indicators of compromise, and its first recommendation is to scrub published build output and git history for environment dumps, and to rotate any secrets found before anything else.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-27T17:35:27.595724+00:00'
exported_at: '2026-12-27T17:35:28.779231+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html
structured_data:
  about: []
  author: ''
  description: Malicious PyMilvus 3.0.6 targeted cloud and AI developer credentials
    through PyPI, but a coding error prevented data exfiltration.
  headline: Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer
    Credentials
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/hackers-abuse-pymilvus-release-pipeline.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Hackers Abuse PyMilvus Release Pipeline to Target Cloud and AI Developer Credentials
updated_at: '2026-12-27T17:35:27.595724+00:00'
url_hash: 7633dadf49bd05607f07515745dbeb077ed6bd6a
---

Cybersecurity researchers have disclosed a software supply chain attack targeting PyMilvus, the official Python SDK for Zilliz's open-source Milvus vector database.

According to reports from
[Aikido](https://www.aikido.dev/blog/pymilvus-compromised)
,
[Endor Labs](https://www.endorlabs.com/learn/pymilvus-3-0-6-a-credential-stealer-reached-pypi-through-the-projects-own-merge-bot-and-release-workflow)
,
[JFrog](https://research.jfrog.com/post/pymilvus-pypi-compromise/)
,
[OX Security](https://www.ox.security/blog/pymilvus-hijacked-official-milvus-python-sdk-ships-a-credential-stealer-via-github-pypi-3-3m-monthly-downloads-affected/)
,
[SafeDep](https://safedep.io/blog/pymilvus-pypi-compromise)
,
[Socket](https://socket.dev/blog/pymilvus-compromise)
, and
[StepSecurity](https://www.stepsecurity.io/blog/pymilvus-compromised-pypi-3-0-6-credential-stealer)
, version 3.0.6 of the PyPI package has been found to ship with a buggy credential stealer through the project's own release pipeline.

The malicious version was live on the package repository for about 30 minutes on December 22, 2026, before it was removed. The
[latest safe version](https://pypi.org/project/pymilvus/#history)
is 3.0.5. The project's workflow also uploaded version 3.1.0rc122 to TestPyPI before 3.0.6 was uploaded to PyPI.

"The stealer starts when Python code runs 'import pymilvus,'" SafeDep researcher Kunal Singh said. "The stealer has a bug. It crashes while collecting files and never reaches the code that sends them. The published version should not leak any data."

The attack has been traced back to a
[single GitHub commit](https://github.com/milvus-io/pymilvus/commit/89eb3cd11a3fa2ce9c0319c8b5fe64204f0e86be)
made by sre-ci-robot, the project's GitHub automation account, with the attacker abusing the repository's existing release workflow to publish the malicious package through PyPI's Trusted Publishing mechanism. The commit, made to "pymilvus/\_\_init\_\_.py," added over 160 lines under the guise of a "module initialization update."

The credential stealer is designed to execute automatically upon import, and is equipped to target cloud credentials, source control tokens, environment variables, and authentication material for artificial intelligence (AI) developer tools, including Claude Code, Gemini CLI, OpenCode, and OpenClaw.

While the end goal is to send the captured data over an unencrypted HTTP connection to "131.162.125[.]176:8080," an implementation error in the credential collection routine prevented the injected code from exfiltrating the data.

Socket said the attack is an example of how compromising a widely used dependency in AI infrastructure can give threat actors unauthorized access to environments containing production secrets and AI developer credentials.

Organizations using PyMilvus are advised to check their dependency manifests and installed package inventories for the affected versions, remove the compromised release, pin the package to version 3.0.5, rebuild impacted environments using clean package caches, remove malicious artifacts, revoke and rotate potentially exposed credentials, and review logs for signs of suspicious activity.

### Open Interpreter CI Attack Targets 22 Secrets

The disclosure comes as SafeDep also
[disclosed](https://safedep.io/blog/open-interpreter-ci-secret-theft)
that a GitHub account with write access to Open Interpreter pushed workflows built to dump continuous integration (CI) secrets to three of the project's repositories. The pushes originated from KillianLucas, an established contributor to the project, suggesting the account may have been compromised.

The affected repositories are listed below -

* openinterpreter/openinterpreter
* openinterpreter/interpreter-workstation
* openinterpreter/oo-editors

"The workflows named 22 different secrets, including the Apple, Azure and AWS credentials used to release its desktop app," Singh said. "All five runs succeeded in under 25 minutes, and nothing was merged or reviewed, because pushing a branch was enough to start them."

"One run reached the production release environment. It requested 13 secrets from production-release, and GitHub recorded the deployment as successful. The workflows were written to get past log masking. They print each secret as HEX, which GitHub does not recognize as the secret."

The supply chain security company noted that the branches were deleted within minutes and the run logs are no longer available, making it difficult to determine what secrets the workflows printed.

|  |
| --- |
|  |
| How an ARTEX file name is built (Credit: ReliaQuest) |

The use of short-lived branches and the associated branch names (that begin with the letter "i" followed by a number)
[match](https://www.aikido.dev/blog/redis-github-accounts-compromised)
a
[pattern](https://safedep.io/blog/redis-ci-attack)
observed in
[recent](https://safedep.io/blog/bex-ci-compromise)
incidents
[targeting](https://safedep.io/blog/julia-sciml-ci-compromise)
GitHub repositories associated with
[Redis](https://thehackernews.com/2026/12/two-redis-engineers-github-accounts.html)
,
[Julia](https://thehackernews.com/2026/12/hackers-breach-julia-programming.html)
, and
[Bex](https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html)
.

In all these cases, threat actors have been found to push secret-dumping workflows to temporary GitHub branches using compromised maintainer identities. The similarities also extend to the fact that the Redis payloads printed hex-encoded secrets to the job log to pass GitHub's literal-value redaction.

The "i" and number scheme used for the throwaway branch names (e.g., "i77892-probe") also lines up with a pattern the
[ARTEX](https://safedep.io/blog/artex-in-the-wild)
artificial intelligence (AI) penetration testing agent uses for its worker intents ("i&lt;Number&gt;"), which are nothing but actionable sub-tasks generated by a Planner agent to complete a goal.

"The commits contain no ARTEX workspace path, so the names are consistent with an agent but do not prove one was used or link the incidents to one attacker," SafeDep said. "These cases share tools and methods, but the evidence does not prove that one operator ran them."

In a report published earlier this month, ReliaQuest revealed how this "huntable naming pattern" left on target systems can be a signal for detecting ARTEX activity.

"The people reusing ARTEX's code have changed it quickly, and some now deliberately remove the identifiers that defenders search for," ReliaQuest
[said](https://reliaquest.com/threat-research/threat-report/why-ai-pen-testing-tool-artex-leaves-a-huntable-naming-pattern/)
. "Yet every fork we checked kept the instruction behind the AI's habit of naming files after an intent number. This makes the naming pattern a more reliable hunting lead than a tool name or user agent."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
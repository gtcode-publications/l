---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-19T02:32:36.247454+00:00'
exported_at: '2026-12-19T02:32:38.547962+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html
structured_data:
  about: []
  author: ''
  description: A supply chain attack on Bex abused public GitHub Actions logs to expose
    production credentials and Kubernetes secrets.
  headline: Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions
    Logs
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/bex-supply-chain-attack-dumps.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Bex Supply Chain Attack Dumps Production Secrets Into Public GitHub Actions
  Logs
updated_at: '2026-12-19T02:32:36.247454+00:00'
url_hash: 9381a719dcc652281e9962c223a5765496e6f56c
---

**

Ravie Lakshmanan
**

Dec 15, 2026

Supply Chain Security / DevSecOps

Cybersecurity researchers have identified a software supply chain attack targeting the "
[bex-co/bex](https://github.com/bex-co/bex)
" repository to exfiltrate secrets through GitHub Actions build logs.

The malicious commits made to the repository "plant credential-harvesting hooks in four continuous integration (CI) scripts and patch the repository's own log redactor to let the stolen data through — converting its public GitHub Actions build logs into an exfiltration channel that requires no outbound network connection," Socket
[said](https://socket.dev/blog/bex-compromise)
.

Bex is an open-source, self-hosted deployment platform with about 219 forks and 2,000 GitHub stars. It's advertised as an AI-native alternative to Render.

Analysis of the commits, authored under the repository maintainer's Git identity ("puncsky") and pushed directly to main without a pull request or review, shows that the attack ran in three stages over nearly two and a half hours.

Specifically, the modifications abuse the project's workflows to dump production credentials and Kubernetes Secrets into public GitHub Actions logs.

"The first sent the runner environment and the production kubeconfig to a remote server. The second made no network connection at all: it printed encoded secrets into the repository's public build logs, and patched the project's own log redactor to let them through," StepSecurity researcher Rohan Prabhu
[said](https://www.stepsecurity.io/blog/bex-co-bex-compromise)
.

"The third used the organization's GitHub App to push dedicated secret-dumping workflows on short-lived branches."

An overview of the changes is below -

* Generation 1 - Changes to "scripts/fetch-app-kubeconfig.sh" and "scripts/restore-keyvalue.sh" to send environment and kubeconfig data to "109.238.87[.]4:46001/i126."
* Generation 2 - Changes to "scripts/lib/ssh-hostkey.sh," "scripts/cluster-diagnose.sh," "scripts/restore-openbao.sh," and "scripts/lib/public\_log.py" to also run
  [kubectl get secrets](https://kubernetes.io/docs/tasks/configmap-secret/managing-secret-using-kubectl/)
  commands and drop the outbound connection in favor of printing the secrets to stdout (i.e., the public build log). It also checks whether the Hetzner Cloud API token, Kubernetes configuration, and an age backup private key are set before proceeding with the collection process.
* Generation 3 - Using the organization's GitHub App identity, bex-co[bot], to create temporary branches containing secret-dumping workflows and print the credentials through GitHub Actions logs as .HEX, .REV, and .DOT encodings.

[![](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjLSgJsGjb3I2XbyFm10SD5mG8jyuz7EaOXqOfKjvYfdZeFW-VxlmU9SAJpiF4fgiHiydZffNvMKGLoTfx51Owg62lU7NwdAJBkeV0_UMtG9JXJIc6iX_-GYUVh_aEZHEYr72FidheEU1tGDtzwE3vYtsxuC0QyMRr-YMSE0jPEW14s2CgQ0X02tW4kuWjT/s1600/app.sh.jpg)](https://blogger.googleusercontent.com/img/b/R29vZ2xl/AVvXsEjLSgJsGjb3I2XbyFm10SD5mG8jyuz7EaOXqOfKjvYfdZeFW-VxlmU9SAJpiF4fgiHiydZffNvMKGLoTfx51Owg62lU7NwdAJBkeV0_UMtG9JXJIc6iX_-GYUVh_aEZHEYr72FidheEU1tGDtzwE3vYtsxuC0QyMRr-YMSE0jPEW14s2CgQ0X02tW4kuWjT/s1600/app.sh.jpg)

"GitHub masks a registered secret when its exact value appears in output," StepSecurity said. None of the three transformations preserves the exact value, and each is trivially reversible. Printing three variants gives redundancy if one is mangled.

"The third stage probably failed. GitHub records zero runs for all eight GitHub App commits, and the project had already restricted production secrets to protected environments. The first two stages bypassed that control because they ran inside trusted workflows on main."

Every secret reachable by an affected workflow and matching the harvester's filter should be treated as exposed, Socket said, urging the broader ecosystem to search CI logs for EXFILB64:: (which appear in the build logs) and for long unexplained Base64 runs.

"Treat build logs as an egress channel in your threat model," it added. "If a repository is public, its logs are public, and encoded output defeats value-based secret masking."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
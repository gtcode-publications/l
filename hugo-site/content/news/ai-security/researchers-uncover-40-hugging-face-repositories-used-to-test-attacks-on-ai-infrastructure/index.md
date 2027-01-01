---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2027-01-01T18:12:51.504437+00:00'
exported_at: '2027-01-01T18:12:53.842291+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/researchers-uncover-40-hugging-face.html
structured_data:
  about: []
  author: ''
  description: JFrog found over 40 Hugging Face repositories with probes designed
    to reach internal services and collect sensitive environment data.
  headline: Researchers Uncover 40+ Hugging Face Repositories Used to Test Attacks
    on AI Infrastructure
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/researchers-uncover-40-hugging-face.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Researchers Uncover 40+ Hugging Face Repositories Used to Test Attacks on AI
  Infrastructure
updated_at: '2027-01-01T18:12:51.504437+00:00'
url_hash: 5d6d007f96a13f71c1af73f7d277f1a0f7bb3b28
---

**

Ravie Lakshmanan
**

Dec 24, 2026

Cloud Security / Vulnerability

Cybersecurity researchers have disclosed details of a coordinated campaign that's abusing Hugging Face repositories to devise various ways to target artificial intelligence (AI) model infrastructure.

According to
[JFrog](https://research.jfrog.com/post/hf-commit-history-exposed-an-attackers-ai-infrastructure-testing-lab/)
, the campaign involves more than 40 systematically named repositories featuring malicious pickle payloads, crafted model files, malformed SafeTensors objects, and probes for server-side request forgery (SSRF) and injection vulnerabilities.

"The campaign appears designed to target the backend infrastructure responsible for downloading and processing Hugging Face-hosted LoRA [Low-Rank Adaptation] models, with several indicators pointing to fal.ai as the intended target," security researcher Ofri Ouzan said.

"Rather than relying on a single exploitation technique, the operator published a collection of purpose-built repositories to investigate different potential weaknesses in the model ingestion pipeline, including unsafe deserialization, internal service exposure, metadata access, and file validation."

The discovered repositories span two accounts, "reyaelora7976" and "introvoyz041," with the latter having an established publishing history that stretches back to July 30, 2023. The other account was newly created and registered on December 20, 2026.

Evidence indicates the second account was specifically created to host the campaign's testing infrastructure. The account has also been found to host a Hugging Face Space named "brandkit-site" that contains browser-based reconnaissance scripts targeting internal services and cloud metadata endpoints for AWS and Google Cloud.

Both the identified accounts have been observed publishing new repositories containing artifacts directly tied to the campaign on December 20, 2026.

"The involvement of this established account is particularly interesting," JFrog said. "Rather than operating exclusively through a newly created identity, the campaign-related activity also appeared alongside years of apparently unrelated ML publishing."

The indicators that connect the two accounts include the webhook.site collector, identical model card templates, similar publishing timestamps, and matching campaign identifiers (e.g., "probe44896") in two of the repositories: "introvoyz041/fal-lora-44896-probe1" and "reyaelora7976/fal-lora-44896-p3."

The cybersecurity company said it found six different types of attack payloads in the identified repositories -

* Malicious pickle files designed to collect environment and cloud metadata reconnaissance information and transmit it to the webhook.site endpoint.
* SSRF probes capable of targeting AWS cloud metadata, Google Cloud metadata, internal localhost services on ports 3000, 6379, 8500, 9090, 4646, and 8188, Redis, Consul, Prometheus, Nomad, and ComfyUI.
* Malformed SafeTensors files designed to exercise parser validation and error handling.
* Injection test cases to determine whether model metadata and configuration fields can be used to inject content into backend processing.

"One of the more interesting findings comes from the repository's commit history," JFrog said. "The fal-lora-46089 repository contains repeated transitions in which files with .safetensors extensions alternate between legitimate tensor fixtures and malicious pickle content."

"This sequence resembles a time-of-check-to-time-of-use (TOCTOU) test. In a potential TOCTOU scenario, an ingestion service validates a legitimate model file, but the content subsequently retrieved or loaded differs from the content that was validated. If a service does not ensure that the exact same bytes are used for both validation and loading, this could create an opportunity to replace a valid SafeTensors file with a malicious pickle."

The exact goals of the campaign remain unclear. While the repository organization resembles that of a structured security testing exercise, the browser and pickle-based probes target internal network services and cloud metadata endpoints, coupled with the exfiltration of sensitive environment variables to an external location, raise security concerns, JFrog said.

"The operator explored unsafe deserialization, SSRF, injection, malformed SafeTensors parsing, browser-based internal reconnaissance, and file replacement scenarios," Ouzan noted. "Although we cannot confirm that the suspected target was successfully compromised, the recovered artifacts demonstrate concrete attempts to collect sensitive environment information and reach internal services."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
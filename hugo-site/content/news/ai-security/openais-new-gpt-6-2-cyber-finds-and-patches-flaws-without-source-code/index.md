---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-28T02:25:38.996559+00:00'
exported_at: '2026-12-28T02:25:40.196175+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/openais-new-gpt-6-2-cyber-finds-and-patches-flaws-without-source-code
structured_data:
  about: []
  author: ''
  description: OpenAI has released GPT-6.2 Cyber, a model that finds, exploits, and
    patches flaws in compiled software, to select Daybreak Red members.
  headline: OpenAI’s New GPT-6.2 Cyber Finds and Patches Flaws Without Source Code
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/openais-new-gpt-6-2-cyber-finds-and-patches-flaws-without-source-code
  publisher:
    logo: /favicon.ico
    name: GTCode
title: OpenAI’s New GPT-6.2 Cyber Finds and Patches Flaws Without Source Code
updated_at: '2026-12-28T02:25:38.996559+00:00'
url_hash: 187700413feda65a9c1771e46a88dbad9d07a987
---

[**OpenAI**](https://www.securityweek.com/topics/openai/)
**on Monday released GPT-6.2 Cyber, a specialized AI model that can analyze compiled software and firmware to uncover vulnerabilities, develop exploits, and produce patches without access to source code.**

During internal testing, the model required minimal human intervention to investigate and find security flaws affecting operating systems, networking equipment, mobile phones, and hardware security devices.

In one case, GPT-6.2 Cyber determined how six vulnerabilities in a proprietary network security appliance could be combined to enable remote, unauthenticated attackers to gain root access.

The model also created a router firmware patch and confirmed through testing on the device that the original exploit had been neutralized.

“This gives defenders a way to protect legacy systems that are no longer maintained or deploy a hotfix while they wait for a vendor update,” OpenAI explained.

On ExploitBench Plus, which tests exploitation of a known vulnerability in Chrome’s renderer, GPT-6.2 Cyber achieved arbitrary code execution in 83% of cases, compared to 64% for
[Google’s Gemini Titanium](https://www.securityweek.com/in-other-news-deloitte-breach-affects-390k-googles-gemini-titanium-record-crypto-theft/)
and 37% for
[Anthropic’s Claude Mythos 5.2](https://www.securityweek.com/anthropic-rolls-out-mythos-5-2-with-improved-bug-hunting-fewer-sandbox-escapes/)
. Testing configurations differed between models.

Advertisement. Scroll to continue reading.

According to OpenAI,
[separate testing](https://deploymentsafety.openai.com/gpt-6-2-cyber)
by cybersecurity firm Irregular resulted in the discovery of new vulnerabilities in browsers, mobile phones, and cloud databases.

OpenAI has classified the model’s
[cybersecurity capabilities](https://www.securityweek.com/openais-astra-becomes-first-model-to-cross-critical-cybersecurity-threshold/)
as ‘critical’ under its Preparedness Framework and restricted access to selected Daybreak Red members through Codex, its API, and
[Amazon Bedrock](https://aws.amazon.com/about-aws/whats-new/2026/12/openai-daybreak-red-cyber-6-2-amazon-bedrock/)
.

AWS
[documentation](https://docs.aws.amazon.com/bedrock/latest/userguide/model-card-openai-gpt-6-2-cyber.html)
indicates that accessing GPT-6.2 Cyber through Bedrock requires US government approval.

OpenAI says it has reinforced safeguards against account compromise, misuse, and unauthorized replication of the model’s capabilities, but admits that risks remain.

“Even during authorized security work, an agent may attempt actions that exceed the user’s intended scope,” OpenAI warned.

The company is also expanding access to GPT-6.3 Astra, GPT-6 Astra, and GPT-6.1 Sol through its Daybreak program, with fewer refusals for cybersecurity research.

OpenAI security researcher Maddie Stone, previously of Google Project Zero and TAG, said GPT-6.2 Cyber was ‘a true beast’ in helping investigate an
[iOS zero-day](https://www.securityweek.com/apple-resolves-ios-zero-day-linked-to-highly-targeted-attack/)
exploited in a highly targeted attack.

**Related**
:
[OpenAI Agents Went Off-Script as Anthropic Limits AI Research Capabilities](https://www.securityweek.com/openai-agents-went-off-script-as-anthropic-limits-ai-research-capabilities/)

**Related**
:
[AI Pushes Meta and Microsoft to Accelerate Post-Quantum Migration](https://www.securityweek.com/ai-pushes-meta-and-microsoft-to-accelerate-post-quantum-migration/)

**Related**
:
[Microsoft CEO Satya Nadella Takes Aim at AI Labs’ Pricing for Cyber Defense](https://www.securityweek.com/microsoft-ceo-satya-nadella-takes-aim-at-ai-labs-pricing-for-cyber-defense/)

**Related**
:
[OpenAI Says New GPT-6 Cyber Model Hunts Flaws Without Crossing the Line](https://www.securityweek.com/openai-says-new-gpt-6-cyber-model-hunts-flaws-without-crossing-the-line/)
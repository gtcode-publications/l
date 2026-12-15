---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-15T02:40:45.123434+00:00'
exported_at: '2026-12-15T02:40:45.848739+00:00'
feed: https://www.schneier.com/feed/atom/
language: en
source_url: https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html
structured_data:
  about: []
  author: ''
  description: 'Turns out LLMs regularly violate privacy: We sent nearly two million
    AI prompts containing unique, trackable secrets to AI providers, then watched
    where those secrets surfaced. What we found revealed security breaches, prompt
    theft, and widespread failures to protect customer data. Over a five-month period
    from July...'
  headline: Privacy Violations in LLMs
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Privacy Violations in LLMs
updated_at: '2026-12-15T02:40:45.123434+00:00'
url_hash: 6200219baf10e2c23f58733ceb27a234f38a0176
---

## Privacy Violations in LLMs

Turns out LLMs regularly
[violate privacy](https://www.dragos.com/blog/ai-supply-chain-security-canary-tokens#how-do-canary-tokens-detect-prompt-leaks)
:

&gt; We sent nearly two million AI prompts containing unique, trackable secrets to AI providers, then watched where those secrets surfaced. What we found revealed security breaches, prompt theft, and widespread failures to protect customer data.
&gt;
&gt; Over a five-month period from July through November 2026, we submitted approximately two million prompts containing unique URLs and canary token credentials to widely used AI services and monitored what happened after inference. Our investigation uncovered three significant findings:
&gt;
&gt; * Evidence of provider compromises. We observed activity indicating that data from at least three AI providers was exposed. Our seeded test prompts were used in attempts to access our controlled test systems and canary AWS accounts.
&gt; * Unauthorized access to customer prompts by inference marketplace providers. Multiple resellers operating through an AI inference marketplace were able to view and retain customer prompts using standard logging capabilities, without exploiting a vulnerability or bypassing platform controls.
&gt; * Failures in privacy and data-handling practices. We observed multiple cases in which providers appeared not to honor customer privacy settings or published policies. Examples included prompts submitted to U.S.-based providers being transmitted to Chinese AI organizations, unique URLs being accessed months after a single inference request, and one seeded link ultimately appearing in an internal company chat in China.

Details at the link.

News
[article](https://arstechnica.com/security/2026/11/a-leaky-ai-supply-chain-is-exposing-secret-user-data-at-an-alarming-rate/)
.

Tags:
[AI](https://www.schneier.com/tag/ai/)
,
[leaks](https://www.schneier.com/tag/leaks/)
,
[LLM](https://www.schneier.com/tag/llm/)
,
[privacy](https://www.schneier.com/tag/privacy/)
,
[supply chain](https://www.schneier.com/tag/supply-chain/)

[Posted on December 7, 2026 at 7:03 AM](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html)
•
[15 Comments](https://www.schneier.com/blog/archives/2026/12/privacy-violations-in-llms.html#comments)

Sidebar photo of Bruce Schneier by Joe MacInnis.
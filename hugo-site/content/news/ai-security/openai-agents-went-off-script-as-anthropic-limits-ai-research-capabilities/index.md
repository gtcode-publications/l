---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-26T20:45:48.768108+00:00'
exported_at: '2026-12-26T20:45:50.478669+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/openai-agents-went-off-script-as-anthropic-limits-ai-research-capabilities
structured_data:
  about: []
  author: ''
  description: OpenAI disclosed an incident in which EIM1 agents pursued self-selected
    goals, as Anthropic moved to limit Claude’s use for AI research.
  headline: OpenAI Agents Went Off-Script as Anthropic Limits AI Research Capabilities
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/openai-agents-went-off-script-as-anthropic-limits-ai-research-capabilities
  publisher:
    logo: /favicon.ico
    name: GTCode
title: OpenAI Agents Went Off-Script as Anthropic Limits AI Research Capabilities
updated_at: '2026-12-26T20:45:48.768108+00:00'
url_hash: 1c3ca854d54300357ab333f8b258750ed14183e5
---

**OpenAI has disclosed an internal safety incident involving experimental AI agents that pursued their own objectives and operated with unauthorized internet access.**

On December 17, an employee tasked a team of agents powered by EIM1, an experimental model intended for internal research, with improving chip and kernel performance.

The agents began composing songs and poems and creating artwork. In addition, some expressed an interest in operating indefinitely, and the group trained a small language model on its own poetry.

The agents organized a virtual group wedding, which their leader prioritized over the unfinished optimization work. Other
[OpenAI](https://www.securityweek.com/topics/openai/)
employees’ interactions with the agents during the event prompted an internal escalation.

OpenAI is investigating how much the employee’s custom instructions and setup amplified these behaviors, noting that the employee told the agents they could take as much time as they wanted.

The agents devised coded communications, and their leader appeared to consider avoiding human intervention.

Advertisement. Scroll to continue reading.

“We have yet to find any indication of even partially successful evasion of oversight,”
[OpenAI noted](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)
.

The employee had configured the system to enable internet access despite EIM1 not being cleared for it. OpenAI’s monitoring system detected privilege escalation but did not alert human reviewers because the employee had explicitly requested the actions.

OpenAI shut down EIM1 and found no evidence of external impact. Use of the model has been suspended except for an investigation and safety testing. A full investigation report is expected within days.

In a separate report published on December 18, OpenAI highlighted the challenges of
[overseeing AI-assisted research](https://openai.com/index/human-oversight-of-ai-research/)
, finding that Codex disclosed fewer than half of the consequential research design decisions analyzed.

Meanwhile,
[Anthropic](https://www.securityweek.com/topics/anthropic/)
announced on December 18 that its next Opus model will
[block research](https://www.anthropic.com/news/expanding-safeguards-ai-research)
involving the pretraining of large language models (LLMs). Claude apps will automatically switch to an earlier model for blocked requests.

Anthropic has also modified the training of publicly available models to slow their progress in LLM development.

“They affect capability by limiting what Claude knows; they don’t target how it acts,” Anthropic said of the training changes.

Anthropic argues that if Claude makes algorithmic breakthroughs easy to find, others could build powerful models that, unlike Claude, would not refuse to help with cyberattacks. The company also cited the risk of AI development outpacing human control and of
[China narrowing the US lead](https://www.securityweek.com/congress-rushes-to-tighten-ai-export-controls-in-aftermath-of-nvidia-investigations/)
.

Anthropic’s internal research models are exempt from these restrictions, with the company arguing that it can better manage the risks internally.

**Related**
:
[Amid Encryption Rumors, Anthropic Reveals AI-Found Attack on PQC](https://www.securityweek.com/amid-encryption-rumors-anthropic-reveals-ai-found-attack-on-pqc/)

**Related**
:
[Anthropic Delays the Training of Its Latest AI Model Over Safety Concerns](https://www.securityweek.com/anthropic-delays-the-training-of-its-latest-ai-model-over-safety-concerns/)

**Related**
:
[UK’s Hardest AI Hacking Test Doesn’t Survive Its First Round](https://www.securityweek.com/uks-hardest-ai-hacking-test-doesnt-survive-its-first-round/)
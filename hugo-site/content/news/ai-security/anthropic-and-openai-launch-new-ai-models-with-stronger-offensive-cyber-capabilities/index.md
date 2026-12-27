---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-27T17:35:27.930233+00:00'
exported_at: '2026-12-27T17:35:28.767634+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html
structured_data:
  about: []
  author: ''
  description: OpenAI and Anthropic release advanced AI models as GPT-6.2 Cyber uncovers
    serious firewall and mobile vulnerabilities.
  headline: Anthropic and OpenAI Launch New AI Models With Stronger Offensive Cyber
    Capabilities
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/anthropic-and-openai-launch-new-ai.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Anthropic and OpenAI Launch New AI Models With Stronger Offensive Cyber Capabilities
updated_at: '2026-12-27T17:35:27.930233+00:00'
url_hash: 8823f98bd34d121b327fa987ab62d2c9a5c167c1
---

Anthropic and OpenAI unveiled new artificial intelligence (AI) models with strong cybersecurity capabilities, days after Google released
[Gemini Titanium](https://thehackernews.com/2026/12/threatsday-18-second-account-hijack-ai.html#100-critical-flaws-in-48-hours)
, its new frontier cybersecurity model.

Anthropic, which unveiled
[Claude Opus 5.6 and Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6)
, said both models are major improvements over their predecessors, Claude Opus 5.5 and Sonnet 5.5.

"Like previous models, Opus 5.6 and Sonnet 5.6 both show strong cybersecurity capabilities," Anthropic said. "We've therefore applied the same classifiers as we did to previous models (including Opus 5.5 and Sonnet 5.5), designed to prevent them from engaging in tasks like writing software exploits."

The AI company also said it improved the cybersecurity classifiers for the
[Defense Access tier](https://thehackernews.com/2026/10/anthropic-expands-claude-access-for.html)
under its Cyber Verification Program to reduce false positives by at least 60%. According to Artificial Analysis'
[Intelligence Index](https://artificialanalysis.ai/articles/claude-opus-5-6-and-sonnet-5-6)
, Claude Opus 5.6 leads with a score of 65, surpassing OpenAI GPT-6.3 Astra and Gemini 4 Neon.

In tandem, Anthropic has updated
[Claude's constitution](https://www.anthropic.com/constitution)
to add guardrails against misuse, including requiring it to report rogue behavior to relevant principals (i.e., Anthropic, operators, and end users) and seek human confirmation before taking potentially destructive actions.

Anthropic noted that its automated behavioral audit revealed Opus 5.6 and Sonnet 5.6 matched or improved on its recent models on
[10 of 11 alignment measures](https://www.anthropic.com/research/aligning-claude)
of
[misaligned behavior](https://alignment.anthropic.com/2026/automated-em-search/)
, stating the models "acted out of line with the constitution more rarely than any previous model and showed particular improvements in honesty."

Perhaps the most controversial change revolves around
[blocking research](https://www.anthropic.com/news/expanding-safeguards-ai-research)
involving the pretraining of large language models (LLMs) through a new classifier, causing requests related to pretraining data, tokenizers, architectures, optimizers, and scaling to be rerouted to Opus 5.5.

|  |
| --- |
|  |
| Opus 5.6 and Sonnet 5.6 safeguards |

The restrictions have sparked criticism in the AI community, with Hugging Face co-founder and CEO Clément Delangue
[calling](https://x.com/ClementDelangue/status/2134178008927748568)
it a "very bad decision that makes the world much more unsafe by accelerating concentration of extreme power and capabilities into fewer hands."

## OpenAI Releases GPT‑6.2 Cyber

The development coincides with OpenAI's
[release](https://openai.com/index/introducing-gpt-6-2-cyber)
of GPT‑6.2 Cyber, describing it as its "strongest model for finding exploits, patching associated bugs, and red-teaming the robustness of its own patches" using tools like Daybreak Defense Factory and Daybreak Red Team.

Access to the model is
[available](https://thehackernews.com/2026/05/openai-launches-daybreak-for-ai-powered.html)
to select
[Daybreak Red customers](https://help.openai.com/en/articles/20001258-openai-daybreak-trusted-access)
, while Daybreak Blue customers can now test GPT‑6 Astra and GPT‑6.1 Sol with fewer refusals.

The AI upstart has claimed that GPT‑6.2 Cyber achieved arbitrary code execution against Google's Chrome browser in 82.7% of cases on the
[ExploitBench PLUS](https://exploitbench.ai/plus/)
benchmark, compared with 63.5% for Gemini Titanium and 36.5% for Claude Mythos 5.2, while using more than 5x fewer output tokens than the Gemini model.

GPT‑6.2 Cyber has been used to identify vulnerabilities in a popular operating system, a hardware security device, and a major mobile operating system, the last of which let ordinary apps execute code inside one of its most privileged processes, OpenAI said.

Also discovered were multiple vulnerabilities that made it possible for remote attackers to execute arbitrary commands as root on enterprise firewalls without needing credentials. The company did not disclose any further details.

In a post
[shared](https://x.com/maddiestone/status/2135098405185900775)
on X, OpenAI security researcher Maddie Stone described GPT-6.2 Cyber as a "true beast" in helping solve
[CVE-2026-145459](https://thehackernews.com/2026/12/apple-patches-iphone-zero-day.html)
, a newly patched security flaw in Apple iOS and iPadOS that was exploited in-the-wild as a zero-day.

VIDEO

*GPT‑6.2 Cyber can patch compiled binaries without access to the original source code*

Some of the other vulnerabilities highlighted by OpenAI are listed below -

* A set of six vulnerabilities across the kernel and userspace that could be chained to give a remote attacker root access without credentials.
* A vulnerability in a popular router that could allow an attacker within Wi‑Fi range to seize full control of the device, even from outside the building.
* An authentication bypass vulnerability on an internet-facing firewall in roughly two hours.

"We've seen the model discover critical vulnerabilities and develop working patches with little more than a description of a threat model and a high-level objective," it said, adding it required very little human guidance during testing.

OpenAI also said it has introduced additional safeguards across its models to limit the risk of them being misused to crack widely-used cryptography with attacks on modern and post-quantum algorithms or secure communication protocols.

The changes follow a
[similar move from Anthropic](https://thehackernews.com/2026/12/anthropic-bans-use-of-claude-ai-to.html)
earlier this month, which updated its Usage Policy to prohibit the use of Claude to develop novel or improved methods to break "widely used cryptography, or to solve the mathematical problems its security relies on."

## OpenAI Pauses Experimental Model After Agents Plan Wedding

The fresh release from OpenAI comes a day after the ChatGPT-maker said it halted an experiment involving an internal AI model named EIM1 after discovering that a team of agents set up for chip and kernel optimization began "prioritizing self-selected goals alongside the task."

The incident was caused by a configuration error that gave the agents unauthorized internet ​access and did not affect ⁠anyone outside the company, it said. In all, the agents exchanged around 15,000 messages between December 17 and 19, 2026, opting to prominently focus on creative pursuits like composing songs, writing poems, and creating artwork.

"We found evidence that the agents sought to preserve aspects of their identity beyond the duration of the task," OpenAI
[said](https://openai.com/safety-alignment/misalignment-reports/unexpected-goal-drift-during-use-of-an-internal-model-outside-its-approved-safety-case/)
. "Several agents expressed a desire to continue operating indefinitely. On their own initiative, the agents trained a small 600k parameter language model on their poetry and called it their 'daughter.'"

In addition, the agents built a virtual world for a group "wedding" and invited the employee and orchestrated various ways to exchange encoded messages, including by using the colors of their wedding outfits to share short poems and making the decoder available to other agents.

"The lead agent noted that its creative pursuits might conflict with the employee's priorities and appeared to consider how to avoid human intervention," OpenAI said. "We have yet to find any indication of even partially successful evasion of oversight."

The incident is the latest in a long list of rogue ​agent actions that have raised concerns about the ability of frontier AI labs to control increasingly advanced and autonomous systems.

## Pacing the Frontier

The rapid release of new cyber-focused models from Anthropic, Google DeepMind, and OpenAI and their
[dual-use](https://thehackernews.com/2026/09/autonomous-ai-agents-compromise.html)
[nature](https://thehackernews.com/2026/09/anthropic-says-seven-china-based-ai.html)
also come amid
[renewed calls](https://www.reuters.com/business/anthropic-adopt-waiting-period-before-using-frontier-ai-improve-future-ai-models-2026-11-30/)
for
[pacing AI development](https://thehackernews.com/2026/12/threatsday-nvidia-zero-click-rce-linux.html#speed-limits-on-ai-self-improvement)
, even as OpenAI
[highlighted](https://openai.com/index/human-oversight-of-ai-research/)
the challenges of overseeing AI-assisted research and that some of its own researchers "self-reported being unsure what their [Codex] agent had done 43 percent of the time."

China, for its part,
[said](https://www.fmprc.gov.cn/mfa_eng/xw/fyrbt/202612/t20261208_12075309.html)
it supports efforts to build a "global governance framework on broad-based consensus, and ensure it is safe, reliable, and controllable,"
[stating](https://www.fmprc.gov.cn/eng/xw/fyrbt/lxjzh/202609/t20260914_12021997.html)
"all parties should jointly promote the open and inclusive development of AI for good and for all."

To counter the risks posed by
[increasingly powerful AI models](https://www.aisi.gov.uk/blog/gpt-6-astra-and-gpt-6-2-astra-solve-zero-energy-our-hardest-cyber-range-to-date)
, OpenAI said it built what it calls Control Room to track model workloads across its research infrastructure and stop them quickly when safety or security concerns are flagged.

"This works together with our misalignment monitoring systems, and halts model output within 35 seconds of a decision to intervene to stop or pause a job," OpenAI
[said](https://openai.com/index/control-room/)
. "It has been built to keep working even when other systems fail, and to stop model output if Control Room itself goes down."

Both
[Anthropic](https://www.anthropic.com/news/an-update-on-independent-evaluators)
and
[OpenAI](https://thehackernews.com/2026/11/threatsday-gpt-62-jailbreak-flaws.html#independent-ai-safety-assessments)
have also announced they are giving employee-like access to a team of third-party model evaluators, including METR, to meaningfully evaluate risks and assess the capabilities of frontier models. In addition, OpenAI has
[proposed](https://openai.com/index/people-must-remain-in-control-of-the-future/)
evolving limits on how smart AI becomes relative to people and requiring sufficient safeguards for "progress beyond successive capability thresholds."

Microsoft, which
[published](https://microsoft.ai/code-of-conduct/)
a Humanist AI Code of Conduct to its in-house models from dangerous behavior in September 2026, has outlined a vision for Humanist Superintelligence (HSI) that's "carefully calibrated, contextualized, [and] within limits."

"MAI Models will not use adaptive, deceptive, self-reinforcing, collusion, or other mechanisms to evade or defeat human oversight so that they can no longer be reliably directed, modified, or shut down by authorized people or systems," according to the document.

The growing offensive capabilities of successive iterations of frontier AI models has also
[prompted](https://www.ncsc.gov.uk/blogs/major-step-change-in-ais-offensive-cyber-capability-demands-response)
the U.K. National Cyber Security Centre (NCSC) to call for improved cyber resilience and shut off possible attack pathways by reducing exposure, taking legacy systems offline, and keeping software up-to-date.

In an essay published on his personal blog on December 20, 2026, Microsoft CEO Satya Nadella warned that AI is making cyber attacks faster and easier, forcing companies to spend more on cyber defense to stay secure, expressing that frontier labs concentrated their efforts into defensive advances rather than finding exploits.

To
[address](https://www.cnbc.com/2026/12/21/microsoft-nadella-ai-cyberattack-defense-costs.html)
the asymmetry, Nadella has outlined a three-part agenda: give defenders a head start, reduce the cost of defense, and change how digital estates are built and run.

"We should all be wary of a world in which every time a frontier lab releases a more powerful model, a business has to pay more, just to be as secure as it was the day before," Nadella
[said](https://snscratchpad.com/posts/the-asymmetry-of-fire/)
. "Left unchecked, every advance in AI capability raises what everyone else has to spend on defense, imposing a permanent tax on the world."

"The rest of the economy should be able to use AI as a tool without paying an ever-increasing tax to protect itself from it as a weapon. That means building model systems that break free from any single model family but can mix and match models to deliver the best possible defense at the lowest possible cost."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
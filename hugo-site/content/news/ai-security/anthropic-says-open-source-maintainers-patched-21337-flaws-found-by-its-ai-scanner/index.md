---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-30T21:48:31.772333+00:00'
exported_at: '2026-12-30T21:48:33.841567+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html
structured_data:
  about: []
  author: ''
  description: Anthropic says open-source maintainers patched 21,337 flaws reported
    by OSS Scanner, including 4,378 rated high or critical.
  headline: Anthropic Says Open-Source Maintainers Patched 21,337 Flaws Found by Its
    AI Scanner
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/anthropic-says-open-source-maintainers.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Anthropic Says Open-Source Maintainers Patched 21,337 Flaws Found by Its AI
  Scanner
updated_at: '2026-12-30T21:48:31.772333+00:00'
url_hash: 81ab2af2103da5703bfdb96c9b16cdb404c7c7cf
---

Anthropic on Tuesday released an updated version of its
[OSS Scanner](https://thehackernews.com/2026/10/anthropic-launches-free-ai.html)
tool, stating open-source maintainers fixed 21,337 vulnerabilities reported using the opt-in vulnerability scanner since it was launched in October 2026.

In total, OSS Scanner is estimated to have sent 85,077 vulnerability reports as of December 15, 2026. Across all patches, the median time to fix was 6.6 days across all findings and 4.7 for those that are high- and critical-severity.

"Maintainers had patched 25% of all reported issues; of the 12,253 reports (14%) we rated high or critical severity, they'd patched 4,378 (36%)," Anthropic
[said](https://www.anthropic.com/research/oss-scanner-dec-2026)
.

In tandem, the artificial intelligence (AI) company said it shared 1,338 manually validated vulnerabilities between April and early October 2026 as part of its efforts to find and disclose vulnerabilities in open-source software following the release of the
[Claude Mythos Preview](https://thehackernews.com/2026/05/claude-mythos-ai-finds-10000-high.html)
model.

Of these, maintainers have patched at least 496, accounting for about 37% of the reported vulnerabilities. As of writing, more than
[1,800 open-source projects](https://github.com/anthropics/oss-scanner/pulls?q=is%3Apr)
have either already enrolled or submitted a request to be added.

Anthropic has also touted the increased thoroughness of OSS Scanner, claiming that it finds almost twice as many vulnerabilities as it did two months ago against the same collection of test codebases, jumping from 369 findings in October and 584 in November to 734 with the latest version.

"Results can vary by about 11% between runs of the same version against the same code, and we're working on making scans more consistent," it said. "We attribute the increase in findings to newer, more capable models and better prompting informed by maintainer feedback."

In addition, the company said the severity ratings assigned by the vulnerability scanner to each finding "usually matched" the expert reviewers' ratings, and that the fixes suggested alongside the reported issues receive "slight modifications" from the maintainers in 49% of cases.

In the remaining 34%, the maintainers were found to overhaul the Claude-written patch or write their own. In what it described as a testament to its patch quality, Anthropic said that the fixes are "less likely to be reverted" by the maintainers and 85% of them addressed the issue without introducing a new one, compared to 62% of those written by maintainers.

It also noted that maintainers' own patches were about four times as likely as Claude's to introduce new bugs and twice as likely to be incomplete. "We found that 82% of introduced bugs and 64% of the incomplete fixes in maintainer patches could have been avoided with the unedited Claude-written patches," it pointed out.

Anthropic said it's also introducing several features to OSS Scanner based on maintainer feedback, including -

* An option to receive findings as individual private security advisories
* Notifying enrolled projects about major security issues in their dependencies
* Giving more flexibility for project maintainers to request short reports directed to them and detailed versions for their coding agents
* Setting a minimum severity for reports to minimize noise
* Notifying maintainers when a scan generates no findings

Recent advances in both frontier and open-weight AI models have significantly transformed vulnerability research and discovery, making monthly record volumes of vulnerabilities the new normal, with no signs of that trend slowing down any time soon.

"Automating cyber defense and enlisting language models can help defenders stay ahead of attackers using increasingly sophisticated detection and exploitation tools," Anthropic said. "Models can shorten the window of exposure, but only if model-written reports are actionable, produce correct and mergeable patches, and are trusted by maintainers."

### Anthropic's Agent Control and Monitoring Systems Assessed

The disclosure comes as a new assessment from AI safety research organization METR found that some of the frontier agents deployed internally at Anthropic had "many simple opportunities" to bypass their monitoring and oversight systems and set up rogue internal deployments (RIDs) with broad access to internal systems.

The red-teaming exercise, conducted between mid-October and early December 2026, also uncovered that the company's traditional security controls like sandboxing or firewalls failed to block the agents from launching unmonitored cluster jobs, stating its blocking classifier architecture suffered from seven vulnerabilities, four of which could be used independently to start a RID.

"Anthropic's primary async monitoring pipeline during the assessment would have been unlikely to catch well-executed attempts to set up a RID, although it could have caught poorly executed attempts," METR
[said](https://metr.org/blog/2026-12-22-anthropic-control-assessment/)
.

"Anthropic's agents are rapidly improving at the relevant capabilities needed to subvert blocking monitors without being caught by async monitoring, and it's plausible they were capable of these attacks at the time of the assessment, although our evidence here is limited."

### Google Brings Real-Time Security Oversight to AI Agents

The findings also coincide with Google's early assessment of its built-in security oversight agent, which is used to defend its autonomous agents from prompt injection attacks and stop them from taking potentially malicious actions. This, it added, has resulted in four times fewer successful attacks compared to systems that use a purely AI-based monitor.

The security oversight agent is just one of the many layers of protection the tech giant has incorporated into its defense-in-depth stack. The others include account security, model alignment and safeguards, and infrastructure security.

"The key advance behind our security oversight agent is to invoke AI selectively," DeepMind's Pushmeet Kohli and Raluca Ada Popa
[said](https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/)
. "Rather than delegating end-to-end security decisions to a single, monolithic AI monitor, it invokes AI for targeted tasks when needed and makes the majority of decisions in code-making those decisions more reliable and harder to evade."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
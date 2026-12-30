---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-30T00:26:14.219710+00:00'
exported_at: '2026-12-30T00:26:14.985354+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/ai-assisted-campaign-targets-aerospace-and-defense-firms-in-us-europe
structured_data:
  about: []
  author: ''
  description: An AI-assisted campaign has relied on four nodes with distinct operational
    roles to target over 130 aerospace and defense organizations.
  headline: AI-Assisted Campaign Targets Aerospace and Defense Firms in US, Europe
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/ai-assisted-campaign-targets-aerospace-and-defense-firms-in-us-europe
  publisher:
    logo: /favicon.ico
    name: GTCode
title: AI-Assisted Campaign Targets Aerospace and Defense Firms in US, Europe
updated_at: '2026-12-30T00:26:14.219710+00:00'
url_hash: 6affd419b675b6bc7cd576e71d0ac072bd7beb91
---

**More than 130 organizations in the aerospace and defense sectors in the US and Europe were targeted in an AI-assisted campaign, Hunt.io reports.**

Between October and November, the cybersecurity firm identified four servers containing roughly 30,000 files that exposed the entire operation. It involved agents executing most of the workflows, and a human seeding the target lists and setting the scope.

The attackers used four nodes with distinct operational roles, including a Hermes pipeline, the Artex framework (the largest of the four), a server for probing AI assistants, and a node for intelligence aggregation.

[Hunt.io says](https://hunt.io/blog/ai-agents-targeting-aerospace-defense-suppliers)
the infrastructure points to closely related activity, likely deployed by one operator or a linked group for reconnaissance, automated exploitation, and compromised data collection. The company shared its findings with CISA and the relevant national CERTs before publishing.

On one workspace, Hunt.io found a census script referencing major aerospace/defense organizations, including Collins Aerospace, RTX, Raytheon, and UTC. A note on the server said no packets were sent to any target.

On the intelligence node, the cybersecurity firm discovered a spreadsheet containing web URLs and non-web port entries, mostly associated with US government research bodies.

Advertisement. Scroll to continue reading.

The exposed data also pointed to the AI agents testing around 320 JFrog Artifactory servers and gaining administrative access to 138 of them. They also recorded command execution on dozens of instances, including one belonging to a European aerospace manufacturer.

The Hermes AI pipeline enumerated 457 assets at a network test and measurement company. It also recorded 120 scanner results and the harvesting of 1,000 employee email addresses from public sources.

Data on the Artex node revealed 130 target organizations, including 42 tested and 26 with findings. Hunt.io first observed the framework’s use on November 26.

The node contained 22,950 items (files and directories) totaling 4.39 GB, and two claimed remote code execution (RCE) events involving PHP canary tests with a benign arithmetic result.

“Targets included major defense primes, component suppliers, weapons manufacturers, and strategic policy institutions, with additional targets prioritized for follow-up,” the company notes.

According to Hunt.io, the attackers ran Hermes on DeepSeek and Grok model backends and Artex on DeepSeek side-by-side against aerospace and defense targets.

“We recovered eleven scripts aimed at a major US defense contractor’s internal AI assistant and a recording of its sign-in screen. The recording shows the application before authentication. It contains no evidence of access to chatbot conversations,” the company says.

The attackers also identified and probed AI platforms at three US national laboratories. They discovered two exposed Open WebUI instances at one, while two other hits, including a password manager at a second laboratory, were scanner false positives.

On all four nodes, Hunt.io found Chinese-language materials embedded in operational files, including automation scripts, internal documentation, and intelligence products. While these point to a Chinese-speaking threat actor, the company has not attributed the attacks to a specific hacking group.

**Related:**
[2026: The Year Cybersecurity Changed Speed](https://www.securityweek.com/2026-the-year-cybersecurity-changed-speed/)

**Related:**
[AI Pushes Meta and Microsoft to Accelerate Post-Quantum Migration](https://www.securityweek.com/ai-pushes-meta-and-microsoft-to-accelerate-post-quantum-migration/)

**Related:**
[OpenAI Agents Went Off-Script as Anthropic Limits AI Research Capabilities](https://www.securityweek.com/openai-agents-went-off-script-as-anthropic-limits-ai-research-capabilities/)

**Related:**
[2027 Prediction: The Agentic AI Pendulum Swings Back Toward Human Control](https://www.securityweek.com/2027-prediction-the-agentic-ai-pendulum-swings-back-toward-human-control/)
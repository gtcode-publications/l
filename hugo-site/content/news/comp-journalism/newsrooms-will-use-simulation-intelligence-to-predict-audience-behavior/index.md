---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: comp-journalism
date: '2026-12-13T23:44:18.711083+00:00'
exported_at: '2026-12-13T23:44:20.334491+00:00'
feed: http://feeds.feedburner.com/NiemanJournalismLab
language: en
source_url: https://www.niemanlab.org/2026/12/newsrooms-will-use-simulation-intelligence-to-predict-audience-behavior
structured_data:
  about: []
  author: ''
  description: '"With LLMs entering the picture, we not only have the ability to measure
    group-level outcomes but also examine individual level causal explanations for…'
  headline: Newsrooms will use simulation intelligence to predict audience behavior
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.niemanlab.org/2026/12/newsrooms-will-use-simulation-intelligence-to-predict-audience-behavior
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Newsrooms will use simulation intelligence to predict audience behavior
updated_at: '2026-12-13T23:44:18.711083+00:00'
url_hash: c7847c191394a93bbfffbebd9d1d051f37ba10a6
---

Humans have had a perpetual fascination with predicting the future. From Minority Report in 2002 to Black Mirror in 2025, we’ve continued to evolve our relationship with what technology can predict about our world tomorrow. Simulation intelligence — which, by the way, predates “super intelligence” and thus should be the rightful meaning of the abbreviation “SI” — refers to a general class of methods attempting to predict responses to stimuli using digital twins of the physical world. The idea often starts simple: create a 1:1 mapping of the people and their observed traits in the real world and then see what potential outcomes the digital twin of this real world will produce. Because these digital twins have some degree of inherent stochasticity, they don’t yield the exact same results twice. So typically, to get confidence in the predictions, you run it a number of times to get narrower estimates.

The idea goes as far back as the 1950s with the
[Simulmatics Corporation](https://en.wikipedia.org/wiki/Simulmatics_Corporation)
(which is probably what my Ph.D. supervisor alluded to when he said my enthusiastic idea of exploring social simulation was “just rehashing 1950s agent-based models”). Jumping forward a few decades, we had the notorious
[Cambridge Analytica case](https://www.theguardian.com/news/2018/mar/17/cambridge-analytica-facebook-influence-us-election)
, which was arguably about controlling rather than predicting the future. In the last few years, we’ve had a litany of companies cropping up with the likes of
[Pasteur Labs](https://pasteurlabs.ai/)
,
[CulturePulse](https://www.culturepulse.ai/)
,
[Simile](https://www.simile.com/)
,
[Aaru](https://aaru.com/)
,
[Listen Labs](https://listenlabs.ai/)
,
[Artificial Societies](https://societies.ai/)
, and possibly the newest entrant into this ecosystem —
[Epochal](https://epochal.com/)
.

To get a pragmatic view of why simulation intelligence matters, it’s important to look at the people leaning on simulations in their day-to-day decisions. I was first exposed to it while working at CERN on quantum physics, where we used
[simulators](https://github.com/SwapneelM/TrackingNtuples)
to model the outcomes of large-scale particle collision experiments, then compared them with data output from real experiments and noted the similarities and discrepancies. The idea of building simulators for physics experiments came about from the problem that at a large enough scale, it becomes impossible to rerun real-world experiments, so high-fidelity simulators were evolved to mimic the particle accelerator and the sensors attempting to detect the particle collisions. Then, every so often, we would run real experiments to calibrate the simulator and confirm that the hyperparameters for it were set right. For physicists, even the simulators started getting so
*heavy*
that they developed surrogate models for the physics simulators so that they could focus on their research without getting bogged down in the intricacies of the simulation process. And eventually some started writing
[probabilistic programs](https://arxiv.org/html/1907.03382v2)
for simulation intelligence in the physics domain that got extrapolated into general scientific discovery.

Simulations create an extremely powerful ecosystem within which we can run
[economics testbeds](https://www.salesforce.com/news/stories/introducing-the-ai-economist-why-salesforce-researchers-are-applying-machine-learning-to-economics/)
, interventional testbeds, test algorithms and
[agents](https://www.salesforce.com/blog/everse/)
, and more.
[Large population models](https://www.media.mit.edu/projects/ai-lpm/overview/)
are being advanced as researchers build
[8-billion-agent](https://arxiv.org/abs/2608.04205)
-scale simulations. To ensure that there is minimal drift from real human opinions, these simulations are complemented with survey data or with interviews with real humans on the same issues that we use the LLM agents to interact with. This is the underlying technology for a lot of these startups in the digital human simulation space.

In the last decade, a big consumer of simulation intelligence technology has been the physical AI and robotics companies that are constantly on the lookout for higher quality data, new environments to run their practice sessions before they transfer the learned policies onto real data instead of the simulation. This “
[Sim2Real](https://research.google/pubs/sim-to-real-learning-agile-locomotion-for-quadruped-robots/)
” work has been fairly influential in setting up the way simulated environments are used to train real robots through reinforcement learning algorithms.

So I predict that with a new age of AI systems, newsrooms will warm up to audience response modeling using predictive simulations. With LLMs entering the picture, we not only have the ability to measure group-level outcomes but also examine individual-level causal explanations for behavior like visiting a page, reading an article, subscribing to a publication, or churning. The real challenge in trying to make predictions about the future is that you cannot make assessments assuming conditions will continue to remain the same; otherwise, it will almost certainly be wrong when conditions change. I’m committed to this as my work now involves building
[decision-making tools](https://arbiter.simppl.org)
for responding to emerging civic issues. It’s hard to explain to people that this was already the plan four years ago when we started, but that’s exactly why we named ourselves “Simulate People” (SimPPL)!

[Swapneel Mehta](https://mehtaver.se/)
is executive director and co-founder of
[SimPPL](https://www.simppl.org/)
, a nonprofit research lab focused on rebuilding digital trust.
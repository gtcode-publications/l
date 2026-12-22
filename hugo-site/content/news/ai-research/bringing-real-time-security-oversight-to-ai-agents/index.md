---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-research
date: '2026-12-22T17:46:21.911936+00:00'
exported_at: '2026-12-22T17:46:22.649034+00:00'
feed: https://deepmind.google/blog/rss.xml
language: en
source_url: https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents
structured_data:
  about: []
  author: ''
  description: "Google DeepMind shares an early assessment of its built-in security
    oversight agentâ\x80\x94combining AI reasoning, code-based rules, and Google security
    tools."
  headline: Bringing real-time security oversight to AI agents
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Bringing real-time security oversight to AI agents
updated_at: '2026-12-22T17:46:21.911936+00:00'
url_hash: 05b4320b4b5f3f7d37328aaf3fd9173bbc1412c0
---

Securing agent actions by combining AI reasoning, classic security rules, and Google security ecosystem tools

Unlike traditional chatbots, autonomous AI agents take real actionsârunning commands, reading external content, and accessing files across multi-step workflows. That creates a new attack surface: adversaries can hide malicious instructions inside ordinary content an agent encounters, such as a web page, document, or code repository, tricking it into misusing its own permissions to exfiltrate data or run unauthorized code.

Because static security rules struggle with open-ended tasks and standalone AI monitors can themselves be fooled, defending agents calls for a hybrid approachâpairing rule-based code and security tools with selective AI reasoning.

Thatâs why today weâre sharing an early assessment of Google DeepMindâs built-in security oversight agent, along with a technical white paper that describes how it defends against prompt injection attacks.

Working alongside Google DeepMindâs existing model-level and system-level safeguards, our security oversight agent is an active defense that governs what an autonomous agent does before it actsâinspecting real actions across multi-step workflows rather than just checking prompts and outputs.

Routine work passes silently, detected threats are designed to be blocked automatically, and high-stakes movesâlike sending data to an unfamiliar site or deleting unsaved workâare designed to pause for approval or stop outright.

It already protects tens of millions of live internal developer actions at Google, and weâve begun an initial rollout for individuals in Google Antigravityâs
[Auto mode](https://antigravity.google/docs/cli/modes/#automatically-evaluate-commands-with-auto-mode)
âstarting with key actions like running commands and accessing web linksâas well as for code execution in the Gemini app.

## Key results

Across live deployment, adversarial testing, and third-party evaluations, the security oversight agent cuts successful attacks while keeping workflows moving:

* **4x fewer attacks than a purely AI-based monitor:**
  When an adversarial agent targeted the system directly using an external open-source attack framework, attacks went through 4x less often than with a purely AI-based monitor.
* **Nearly 3x fewer attacks in third-party testing:**
  In
  [Gray Swan AI evaluations](https://grayswan.ai/hazards/arena/ipi-black-2026)
  on an agent using Gemini 3.8 Flash, pairing it with existing safeguards cut successful prompt injection attacks by nearly 3x compared to those safeguards alone.
* **Increased resilience to automated red-teaming attacks:**
  In tests based on
  [our recent red-teaming research](https://arxiv.org/abs/2611.11861)
  âwhere coordinated groups of AI agents collaborate to craft indirect prompt injection attacksâit cut successful attacks against an agent in half.
* **Low interruption in live workflows:**
  While helping catch attacks, the system lets nearly 99% of actions across Googleâs live internal workflows pass without interruption.

## Advancing a key component of our defense-in-depth stack

Even before introducing this security oversight agent, Google had already built a range of defense-in-depth protections for AI agents, guided by our AI Control Roadmap. Across our agentic systems, those layers include model-level safeguards, AI-based monitoring across multiple layers, isolation and sandboxing, data loss prevention policies, and identity and access controlsâtailored to each product's architecture.

This work advances one specific layer of that stack. As the results above show, it strengthens our ability to help detect and block risky agent actions while reducing unnecessary interruptionsâbringing us closer to autonomous agents people can rely on safely while keeping humans in control.

## How it works: a hybrid, execution-time defense

Fixed security rules handle well-defined risks clearly but struggle with open-ended actions; standalone AI monitors reason more flexibly, yet can still make mistakes, lose context on long tasks, or get misled by hidden instructions.

The key advance behind our security oversight agent is to invoke AI selectively. Rather than delegating end-to-end security decisions to a single, monolithic AI monitor, it invokes AI for targeted tasks when needed and makes the majority of decisions in codeâmaking those decisions more reliable and harder to evade.

As needed, our security oversight agent also calls out to constantly updated Google tools like
[Open Source Insights](https://deps.dev/)
to help block known malicious code before it runs. It can also track where files and data come from within a session to help catch multi-step attacksâand helps guard against everyday mistakes like accidentally deleting project files or running a hard-to-reverse command.

Together, these checks make up the broader security oversight agentâevaluated end to end in our testing, and rolling out gradually across select internal and external products.

## Whatâs next

No single safeguard stops every attack, and strengthening these defenses remains an active area of research. Weâll continue expanding security oversight gradually across Google Antigravity and the Gemini appâstay tuned for more to come. Read the full architecture, benchmark results, and open research questions in our white paper.

## Acknowledgements

This work was co-led by Laurent Simon, Krishnamurthy (Dj) Dvijotham, and Kamalika Chaudhuri. We acknowledge the core security oversight agent teamâNiklas Lauffer, Shuo Li, Julien Piet, Mayank Rathee, Francesco Pinto, Pramod Kaushik Mudrakarta, and Ruben Brunkâand thank Jen Ozmen, Lesly Miculicich, Long T Le, and Patrick Kon for their key contributions. We are also grateful to our product and engineering partners Michael Li, Rahul Sridhar, Nihal Balani, and Youssef Khalil for their collaboration. This project was sponsored and advised by Pushmeet Kohli, Raluca Ada Popa, and Four Flynn.
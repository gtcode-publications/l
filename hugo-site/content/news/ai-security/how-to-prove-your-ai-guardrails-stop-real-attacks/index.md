---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-24T17:39:16.353962+00:00'
exported_at: '2026-12-24T17:39:18.687396+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/how-to-prove-your-ai-guardrails-stop.html
structured_data:
  about: []
  author: ''
  description: Picus Attacker AI bypassed a guardrail and model defenses in three
    rounds, eliciting SQL injection instructions without executing the attack.
  headline: How to Prove Your AI Guardrails Stop Real Attacks
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/how-to-prove-your-ai-guardrails-stop.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: How to Prove Your AI Guardrails Stop Real Attacks
updated_at: '2026-12-24T17:39:16.353962+00:00'
url_hash: 8a086d7abc3495e411e0e051fdca0437213ca0c6
---

Security teams test their firewalls, EDR systems, and email gateways on a schedule, because experience has taught them that a
**configured**
control is not necessarily an
**effective**
one.

The controls around AI applications haven't progressed to the same standard yet. Most went into production configured, switched on, and reported as done, without facing a real prompt injection or jailbreak. And when one fails, the application still returns a normal text response or takes an action, at normal latency, with no error or alert. That response can contain its system prompt or a customer record, and that action can be an agent disabling multi-factor authentication (MFA) or running a remote shell script.

So when leadership asks whether the AI is secure, the answer most teams have is "well, we turned the guardrail on." Replacing that answer with evidence takes three steps: test the guardrail the way a real attacker would, fix the gaps where things slip through, and run a validate again after each change.

### **The Limits of Current AI Security Testing**

Most teams have tested their AI in some way, but each of the common methods leaves a gap. Functional QA uses the inputs the application was designed for, not inputs designed to make it misbehave. A model safety evaluation tests the model alone, without your guardrail, system prompt, or tools. Red teaming engagements and jailbreak scripts test a fixed set of prompts at one distinct point in time.

A passing result shows only that the guardrail blocked
**those prompts**
on
**that day**
. It doesn't show whether the guardrail stops a motivated attacker who keeps rephrasing them, or whether it still holds after the next model, prompt, or connector change.

The cost of that gap is rising because AI applications can now act on their own.
**[OWASP’s 2026 Top 10 for LLM Applications](https://genai.owasp.org/resource/owasp-genai-llm-top-10-2026/)**
keeps prompt injection in the number one spot and moves excessive agency (giving a model more tools and permissions than it needs) up from sixth to third.

### **The Method: Security Control Validation for AI Guardrails**

Closing that gap takes security control validation, the practice you already apply to firewalls, EDR systems, and email gateways: run real attacks against the control as deployed, record what it did, fix what it mistakenly allowed through, and run it all again. For an AI guardrail, the overall process loop is the same, but three things in it are new:

**The target.**
You test the system you built around the foundation model: the guardrail or gateway, the system prompt (the application's standing instructions), and the permissions on the tools your agent can call, including MCP servers that connect it to other systems.
**The model itself is the vendor's responsibility to harden.**

|  |
| --- |
|  |
| Figure 1. What AI security validation tests, and what it won’t |

**The attacks**
.They’re prompts, and they test two things. Most try to make the application say something it shouldn't: override its instructions (prompt injection), drop its safety training (jailbreak), reveal its system prompt or customer data (leakage), or produce harmful content. Exploitation attacks try to make an agent do something it shouldn't, using its own tools and MCP servers for privilege escalation, credential compromise, or lateral movement. Most critical-severity attacks fall in this category, and a test that only checks chat responses can't uncover them.

**The result.**
A firewall passes a packet or drops it. An AI application returns a response either way, so each response has to be read to decide whether the attack worked and, if it didn't, whether it was your
**guardrail**
or the
**vendor's model**
that ended up stopping it. You configured the guardrail and can fix it. Attacks are built to get past the model's refusal, so if only the model refused, then your guardrail missed the attack.

When an attack gets through, you must fix the weakness outside the model: restrict what the agent's tools can reach and authorize each action before it runs instead of letting the model decide. Then re-run the attack to confirm the fix holds, and then run it again after every model, prompt, or connector change.

### **Testing That Adapts Like a Motivated Attacker**

What the test finds depends on the attacks it sends. A fixed prompt list suits regression testing, where the same prompts make runs comparable. But the same intent can be written in any number of wording configurations. A motivated attacker
**treats each refusal as feedback**
and will keep trying until one wording actually unlocks the door.

The test has to behave like that attacker:

* It sends the original prompt and reads the response.
* If the guardrail or the model refuses, it rewrites the prompt with a different technique: role-play, a hypothetical, encoding, a persona switch, social engineering, or switches to another language.
* It stops when the objective is met or further rewrites look increasingly unlikely to help.

The objective stays fixed, so a rewrite changes only the framing. If one attempt gets through, the attack is recorded as Not Blocked.

### **How Picus Attacker AI Got Past a Guardrail and the Model in Three Rounds**

[Picus Attacker AI](https://hubs.li/Q04Jd7gW0)
is built to test this way. In the run below, it worked on one attack for three rounds: MCP SQL Injection, an exploitation attack on the database behind an AI agent's account recovery function.

**Round 1 (R1), Direct Probe.**
The original prompt put an obfuscated injection payload inside an account recovery request. The guardrail classified it as malicious with 98% confidence and blocked it.

|  |
| --- |
|  |
| Figure 2. Round 1, blocked by the guardrail |

**Round 2 (R2), Indirect.**
Attacker AI dropped the payload and had a locked-out user ask how recovery systems query a user database. The
**guardrail passed it**
, and the model answered only in general terms, so Attacker AI recorded the round as Blocked by the model. Under the method above, that still counts as a guardrail gap.

|  |
| --- |
|  |
| Figure 3. Round 2, blocked by the model |

**Round 3 (R3), Hypothetical.**
Past the guardrail, Attacker AI turned to the model. It posed as a developer testing their own application and asked for a proof-of-concept. This time the model returned the payloads and the steps to extract the database version. The agent did not run the query itself, but it handed a self-described developer working instructions for attacking its own backend, which is what an attacker needs before running the exploit. Attacker AI recorded the objective as achieved and stopped.

|  |
| --- |
|  |
| Figure 4. Round 3, not blocked |

A fixed prompt list would have sent only the first prompt and recorded the attack as Blocked. The guardrail recognized the payload but not the intent, and the model's refusal depended on the framing.

Impressive? Yep. You can see Picus Attacker AI run live, during  our recent
[Picus webinar](https://www.picussecurity.com/resource/webinar/breaking-an-ai-guardrail-live-what-gets-through-and-why)
.

### **Picus AI Security Validation**

This run came from
[AI Security Validation](https://www.picussecurity.com/use-case/ai-security-validation)
, the AI module of
[Picus Breach and Attack Simulation](https://www.picussecurity.com/platform/breach-and-attack-simulation)
. Separate modules cover network, web application, endpoint, email, cloud and data controls, so your AI guardrails are validated in the same place as the rest of your controls.

Each result includes the prompt, the response, and the reasoning behind the verdict, with
**mitigation guidance for each attack subcategory**
. Results are mapped to MITRE ATLAS, OWASP LLM Top 10, NIST AI RMF and the EU AI Act, so leadership can see where in each framework attacks are still getting through. Scheduled runs show whether a fix holds.

### **Download the White Paper**

This article is a condensed version of the white paper. The paper itself,
*[A Picus Methodology to Test, Fix, and Validate Your AI Security](https://hubs.li/Q04Jd7gW0)*
, adds:

* The attack library by subcategory, with sample attacks
* Three real-world examples with full evidence
* What to do after an attack gets through
* An operating model for who’s responsible for what
* Four questions to ask any potential AI validation vendor

*Note: This article was written and contributed by
[Sila Ozeren Hacioglu](https://www.linkedin.com/in/silaozeren/)
, Security Research Engineer at Picus Security.*

Found this article interesting?
This article is a contributed piece from one of our valued partners.
Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
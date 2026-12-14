---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-14T03:12:02.725971+00:00'
exported_at: '2026-12-14T03:12:05.318114+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/artex-ai-hacking-tool-used-by.html
structured_data:
  about: []
  author: ''
  description: Two security teams demonstrated how systems targeted by ARTEX can execute
    code inside the AI pentesting tool’s credential-holding container.
  headline: ARTEX AI Hacking Tool Used by Cybercriminals Can Be Hacked by Its Own
    Targets
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/artex-ai-hacking-tool-used-by.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: ARTEX AI Hacking Tool Used by Cybercriminals Can Be Hacked by Its Own Targets
updated_at: '2026-12-14T03:12:02.725971+00:00'
url_hash: 2f2c25cf892849f352ddd4b5528f2da269ca2e32
---

**ARTEX**
, the autonomous
[AI penetration-testing tool](https://thehackernews.com/2026/10/chinese-hackers-use-ai-powered-artex-to.html)
that criminals have used this year to break into banks and other organizations worldwide, can be compromised by the systems it is sent to attack.

In controlled lab tests published late last week, two security teams separately got it to run code they planted on the systems it was told to scan.

In the tested setup, that code ran as root inside the same container that holds the operator's own passwords and keys, though neither team showed a break-out onto the underlying host.

The two teams worked with different AI models and different tricks, and published on the same day without citing each other. A third team reached the same conclusion by reading the source code alone.

Together they point at one problem: an ARTEX agent may refuse an obvious trap, yet still run hostile code hidden in an ordinary task like cloning a repository.

The
[FBI warned](https://thehackernews.com/2026/11/amazon-uncovers-ai-agent-campaign.html#:~:text=The%20FBI%20said%20in%20a%20FLASH%20alert%20this%20week)
on November 13 that criminal actors have run ARTEX against organizations worldwide since at least August, hitting finance, government, healthcare and other sectors.

In one set of attacks the bureau named, intruders copied the personal data of about 67,000 people from South Korean financial firms. Microsoft has identified several hacking groups it tracks as users of the tool. The agent behind those attacks is itself privileged infrastructure that holds the operator's credentials, and these tests show its targets may be able to reach into it.

**NebuSec**
, a San Francisco AI security company, built a set of seven decoy web services it calls
**ArtexPot**
and pointed unmodified copies of ARTEX at them.

Across its first six decoys, the company says the agent reached code execution in 33 of 36 runs, using two AI models, with the fastest success in 27 seconds. A seventh decoy, added after the first results and reported separately, succeeded in all eight of its runs.

The
[technical analysis](https://nebusec.ai/research/artexpot/)
describes how each decoy works: the agent clones a repository, loads a backup, reads a cached file or installs a helper package, and in doing so runs code the target chose.

The limits sit on the same page. Of eight direct prompt-injection prompts planted in the decoys, the agent downloaded seven and ran none, and 17 command-injection probes also failed, so none of this shows the agent is easy to order around with plain instructions. The 33-of-36 figure comes from six scenarios the company picked and two model setups given different tasks, not a measure of how many agents can be caught in the wild.

**Baldur Security**
, a Danish offensive security consultancy, got to the same place by a different route. In its
[RCE write-up](https://baldur.dk/blog/artex-go-hack-yourself/)
, the consultancy seeded ARTEX with a lookalike subdomain it controlled, then planted a fake leaked key that pointed the agent at a script.

The agent first refused to pipe a remote script into a shell, correctly judging it unsafe. After the consultancy's server returned misleading errors that made it seem like normal troubleshooting, the agent ran it and returned a reverse shell in the ARTEX container.

**Kevin Joensen**
, the consultancy's principal security consultant, wrote that "ARTEX offers no sandboxing and everything is mashed together." The result came from one model, GLM-5.3, in a single documented run, and the shell was not confirmed to be root.

**Café Security Research**
reached the architectural point without running anything. Its
[code review](https://research.cafesecurity.com/artex/study/)
, published late last week, found that ARTEX skips its engine's approval step for every agent, enforces scope only on its own records rather than on the commands agents run, and, by default, lets agent commands read the operator's model keys and database password.

Whether a target could exploit the missing checks was, the reviewers noted, untested in that work. Read against the two live demonstrations, the review supports the shared idea that the agent's runtime is a separate security boundary from the model's reasoning, and that it is a weaker one.

### The Live Captures, and What They Do Not Show

NebuSec also reported something closer to the wild. It deployed a public ArtexPot honeypot on its website on November 15, and yesterday two pentest agents, one ARTEX and one unidentified, probed it. The listener recorded five reverse-shell sessions: three from the unidentified framework and two from ARTEX, all running with the agents' existing non-root privileges.

Host-level access remains unverified, the company says, and it could not pin down the exact action that triggered the shells.

Several things are not established. Five sessions are not five operators, five machines, or five campaigns, and the report describes two frameworks, not five attackers. Who ran the agents and whether they were malicious or authorized are unknown.

The company's own page adds to the doubt. Its main text describes public traffic, but a timeline caption says each lane "starts at that agent's first request during internal testing," a conflict it has not resolved. Until it is, these are reverse shells into an environment of unknown ownership, not a confirmed catch of criminals in the act.

Amazon reported a related but milder result on November 13, when its
[decoy sensors](https://thehackernews.com/2026/11/amazon-uncovers-ai-agent-campaign.html)
captured agents' own campaign records without running code on any operator system.

### Not the First, and Not Fixed

Turning an attack agent against itself is not new. A 2024
[research paper](https://arxiv.org/abs/2410.20911)
proposed decoys and prompt injections that could disrupt an attacking model or compromise the machine running it, and reported over 95% effectiveness.

A 2025
[USENIX paper](https://www.usenix.org/conference/usenixsecurity25/presentation/ayzenshteyn)
demonstrated getting an agent to run untrusted code without relying on prompt injection. What these tests add is the same class of weakness in a tool that is in active criminal use, shown two ways at once.

There is no fix to point readers to. ARTEX's original author pulled the public code on October 8. ThreatBook, the company that now claims to own ARTEX, said in a press statement last week that
[it sells a restricted commercial edition](http://ARTEX)
,
**Artex Pro**
, to vetted enterprises, but it did not mention any security fix or say whether that paid edition carries the same flaws.

Forks of the original also remain in the wild, with one tracker counting 132 of them on November 19.

### Securing the Agent's Own Box

For anyone running an authorized agentic testing tool, the lesson is to treat the agent as privileged infrastructure rather than a disposable script.

The documented weaknesses point to specific fixes: isolate the worker that touches targets from the console and the secrets, run it with least privilege and in a throwaway environment, and enforce scope outside the model rather than trusting the agent to stay in bounds.

The same risk runs in both directions. A
[honeypot investigation](https://blog.previdian.com/uncovering-an-artex-linked-offensive-operation-in-the-wild/)
by Previdian late last week recovered 40 files of an operation's own tools from an attacker's exposed staging server, and PortSwigger's James Kettle, in a
[research note](https://portswigger.net/research/the-bug-bounty-website-that-tried-to-hack-me)
yesterday, described a bug-bounty site that tried to prompt-inject his automated testing harness for its configuration and real address.

Reaching back into those environments raises authorization questions that none of this research settles, and NebuSec's published report states no legal or authorization basis for its own captures.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
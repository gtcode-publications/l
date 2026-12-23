---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-23T03:36:11.707424+00:00'
exported_at: '2026-12-23T03:36:13.464333+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/ai-generated-attack-on-bitcoin-and.html
structured_data:
  about: []
  author: ''
  description: An AI-generated algorithm claims subexponential time against elliptic
    curve cryptography but remains impractical for 256-bit keys.
  headline: AI-Generated Attack on Bitcoin and Ethereum Cryptography Goes Public but
    Stays Impractical
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/ai-generated-attack-on-bitcoin-and.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: AI-Generated Attack on Bitcoin and Ethereum Cryptography Goes Public but Stays
  Impractical
updated_at: '2026-12-23T03:36:11.707424+00:00'
url_hash: f585c5791cb60ecd2f126948ec9e0054ba5fe533
---

A new algorithm for breaking
**elliptic curve cryptography**
, the signature math that secures
**Bitcoin**
,
**Ethereum**
, and much else online, went public this week.

Its author says it is mostly the work of an AI, and that no human has fully checked it. By his own rough estimate, it also cannot crack a real key faster than existing attacks, which are themselves far out of reach.

Ethereum's developers are not waiting for the checking to finish. The Ethereum Foundation said last week, before the paper appeared, that it has put post-quantum security ahead of everything else on its roadmap, and test networks for the upgrade are already running.

**Kaiyi Zhang**
, a postdoctoral researcher at
**Tsinghua University**
, released the work on Tuesday. The paper claims a classical algorithm, needing no quantum computer, for the elliptic curve discrete logarithm problem, the hard math that stops anyone from computing a private key from a public one.

The claimed running time is subexponential, meaning its cost grows far more slowly than the cost of the best attacks known today as key sizes grow.

The
[research preprint](https://hexagonmath.org/2612.02490v1)
credits OpenAI Codex with much of the algorithm's design, the math, the formal proofs, and the writing. Its provenance statement says that, as of this version, "no part of the work has been both checked and understood by a human."

Zhang describes it as the first publicly disclosed classical algorithm to reach that speed bound for the general problem. The paper cites earlier work from this year on the same problem, and the ranking is his own, not an audited finding. He also says OpenAI suspended his account that Tuesday morning, before the evening release, and that the reason has not been stated publicly.

The paper landed in a month already loud with warnings. OpenAI and Anthropic said on December 5 that researchers at each company had separately found weaknesses in some of the cryptography that protects the internet,
[private disclosures](https://thehackernews.com/2026/12/openai-and-anthropic-confirm.html)
they are keeping restricted and describe as no immediate threat to the public.

The US government had acknowledged those findings three days earlier in an
[agency warning](https://thehackernews.com/2026/12/nsa-urges-immediate-post-quantum.html)
urging faster upgrades, and NIST said the next day that it remains confident in its post-quantum standards. The companies say their findings are unrelated to Anthropic's public
[lattice research](https://thehackernews.com/2026/12/anthropics-ai-discovers-new-attack-on.html)
.

Whether those private findings and Zhang's public algorithm describe the same mathematics is not established.

### What Is Checked, and What Is Not

The release comes in two parts, and they carry different weight. A
[machine-checked proof](https://github.com/kzoacn/math/releases/tag/ec-dlog-lean-v1)
in the Lean language covers the weaker claim that such an algorithm exists with an unspecified constant factor in its running time, and the release says that two external proof checkers accepted it.

The sharper bound in the headline result has no end-to-end formal proof. The
[supplementary checks](https://github.com/kzoacn/math/releases/tag/ec-dlog-sqrt12-v1)
cover parts of it, and the paper flags that gap.

Outside contributors are working on that gap in public. A
[proposed formalization](https://github.com/kzoacn/math/pull/7)
claiming a complete machine-checked proof of the sharper bound was submitted today, and as of publication, it had neither an approving review nor a reply from the author.

Another contributor built an
[independent verifier](https://github.com/kzoacn/math/issues/3)
for three of the paper's sections, found 18 bugs, and reported that all 18 were in his own code, none in the paper. He did not test the sections where the claimed bound lives, and said so.

A third effort proved the sharper bound inside a simplified cost model, while stating that the link between that model and a real machine remains unverified.

The checks so far share a caution. Several declare AI assistance; the contributor who reported the fullest rebuild also wrote today's proposed proof, and none of it has a sign-off from the author or an outside auditor.

Scott Aaronson, writing on his blog Shtetl-Optimized, described the result as a major advance, though he said he had not checked the proofs himself.

None of this makes a wallet crackable today. Zhang's own rough estimate puts the method at about 2^151 operations on a 256-bit curve, worse than the roughly 2^128 operations of the best existing attack, which is itself far beyond what any real attacker can manage.

None of the numbers are measurements from real hardware. No recovery of a real key with this method has been demonstrated, or claimed, in the material published so far.

The Ethereum Foundation has already told users of one curve to act. A
[security warning](https://blog.ethereum.org/2026/12/06/bn254-security-warning)
it published on December 6 says the BN254 curve, used by privacy applications such as Tornado Cash, RAILGUN, and Privacy Pools, should now be treated as insecure even against ordinary computers.

The advisory tells Tornado Cash users to "calmly withdraw their funds in the coming weeks," each deposit to a fresh address, without ever sharing the secret note that controls it. Ordinary wallets and Ethereum itself are not affected and need no action, it says.

The stated timeline tightened on Wednesday. Justin Drake, a researcher at the Foundation and a co-author of that advisory, said during a webinar that Tornado Cash users should withdraw within days, with more than $362 million still in the protocol, according to a
[Cointelegraph report](https://cointelegraph.com/news/justin-drake-urges-tornado-cash-users-to-exit-over-the-coming-days)
.

Drake also said a seven-person Foundation team has found a "much more devastating" attack on elliptic curve cryptography that it has not published, and advised institutions holding more than $1 billion at exposed public keys to consider moving funds. He said the Foundation is in touch with large institutions, and named Binance as one moving to "bunker mode."

A public
[webinar recording](https://www.youtube.com/watch?v=wou8PLzIN0M)
sits on the host's YouTube channel. The Hacker News reviewed its automatically generated transcript, which matches the reported remarks, the Binance comment, and the billion-dollar threshold. The host, Ethereum Institutional, is an independent nonprofit and does not speak for the Foundation.

The bigger project is to get off the old curves entirely. The Foundation said in a
[priority announcement](https://blog.ethereum.org/2026/12/08/pqai-2)
last week that it is in "war mode" until Ethereum runs post-quantum cryptography on mainnet. That announcement came two days after the BN254 warning, and a week before Zhang's paper appeared.

The work is moving. The first joint test network for the upgrade launched earlier this week, and the official
[development updates](https://pq.ethereum.org/updates/)
target a second one for December 18, if specifications and client releases are ready.

The
[migration plan](https://pq.ethereum.org/plan/)
favors the first upgrade, called Hegotá, for mainnet in the first quarter of 2027, and aims for a post-quantum Ethereum in the first half of that year. Its own diagram is labeled a review draft, and the biggest choice, between two designs for the validator layer, stays open until at least a December 22 call.

None of that moves existing accounts by itself. The protocol change only adds the option of post-quantum signatures, and wallets and account owners must adopt them, according to the project's
[migration FAQ](https://pq.ethereum.org/faq/)
. An old key keeps its authority until every path that accepts it is closed.

Exposure follows signatures. An account's public key stays hidden until others see a signature from it, and sending a transaction reveals the key for good, which is why the warnings single out addresses with exposed public keys.

### What To Do Now

Official guidance so far splits by role.

* **Tornado Cash and other BN254 app users:**
  Follow the December 6 advisory. Withdraw deliberately, use a fresh address for each deposit, never share your note, and expect scam sites offering to help.
* **Holders:**
  The official
  [user guidance](https://pq.ethereum.org/for-you/)
  says most people need to do nothing today, because no migration path is live yet. Do not give a private key or seed phrase to anything offering to make a wallet quantum-safe.
* **Custodians and institutions:**
  Map long-lived keys that control large value, prioritize high-value hot wallets, and plan around the first-half-2027 target rather than a fork date.
* **Everyone else running cryptography:**
  NIST's
  [standards assessment](https://www.nist.gov/pqc/nist-statement-implications-recent-research-cryptographic-security)
  stands. It remains confident in its post-quantum standards and advises accelerating the migration rather than rethinking it.

The open questions are narrow but real. Nobody has measured what the method costs on real hardware, the one machine-checked theorem leaves its running-time constant unspecified, and every attempt to pin down the sharper figure is partial or still unreviewed.

And whether the AI companies' private findings, the Foundation's unpublished attack, and Zhang's public result share any mathematics remains unanswered in everything published so far.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-14T03:12:04.486003+00:00'
exported_at: '2026-12-14T03:12:05.296121+00:00'
feed: https://www.schneier.com/feed/atom/
language: en
source_url: https://www.schneier.com/blog/archives/2026/11/will-ai-break-cryptography-this-week.html
structured_data:
  about: []
  author: ''
  description: Rumors are swirling about some cryptanalytic breakthrough from one
    of the AI frontier models. Meanwhile, the newly formed Cryptography Incident Review
    Group (CIRG) will review any cryptanalytic results discovered by AI systems. The
    list of names implies that the sorts of results they are expecting are more related
    t...
  headline: Will AI Break Cryptography This Week?
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.schneier.com/blog/archives/2026/11/will-ai-break-cryptography-this-week.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Will AI Break Cryptography This Week?
updated_at: '2026-12-14T03:12:04.486003+00:00'
url_hash: 979b01f6c50a4258cbac6fd7568463336a0ed883
---

## Will AI Break Cryptography This Week?

[Rumors](https://www.theguardian.com/technology/2026/nov/28/ai-artificial-intelligence-encryption-global-chaos)
[are](https://securityboulevard.com/2026/11/ai-cryptography-rumors-stir-security-concerns-as-experts-form-review-group/)
[swirling](https://www.technologyreview.com/2026/11/30/1150115/explain-ai-potential-threat-encryption/)
[about](https://science.slashdot.org/story/26/11/29/0446218/as-ai-solves-more-math-problems-experts-wonder-if-ai-labs-are-sitting-on-cryptography-related-findings)
some cryptanalytic breakthrough from one of the AI frontier models.

Meanwhile, the newly formed
[Cryptography Incident Review Group](https://cirg.org/)
(CIRG) will
[review](https://cyberscoop.com/cryptography-incident-review-group-ai-encryption-rumors/)
any cryptanalytic results discovered by AI systems. The list of names implies that the sorts of results they are expecting are more related to public-key cryptography than to symmetric cryptography.

I have no inside knowledge—annoyingly!—but here are my thoughts:

One, there is a big difference between a publishable cryptanalytic result, even one that is a bombshell to the field, and a result that breaks operational traffic. Cryptographers are very conservative algorithm designers. We assume cryptanalytic breakthroughs when we design algorithms.

Two, public-key algorithms are more vulnerable than symmetric algorithms: block and stream ciphers, hash functions. Former Bletchly Park cryptanalyst Ian Cassells once said that “cryptography is a mixture of mathematics and muddle, and without the muddle the mathematics can be used against you.” Public-key cryptography has a much higher math-to-muddle ratio—making those algorithms easier targets for superhuman mathematical research techniques.

Three: Of those, the new post-quantum lattice-based algorithms are easier targets than algorithms that have been around since the 1970s like RSA and Diffie-Hellman. The security of lattice systems is still a relatively new field of study, unlike factoring and the discrete log problem. Elliptic curve systems are somewhere in the middle.

Moxie Marlinspike has a good
[commentary](https://x.com/moxie/status/2127124315019903338?a=8Yk8Ky9sOGhXHAeOQQE&amp;s=20)
about why he thinks factoring is not suddenly about to become easy:

&gt; I think this is one of the major things that is changing with LLMs. LLMs can draw on knowledge across more specialties than any individual human, so it is possible for LLMs to connect different areas of understanding in order to yield new results. While I am very much not a mathematician, my sense is that this is a part of what is happening with new AI math results: connecting ideas across several previously-specialized areas of math to develop new constructions.
&gt;
&gt; Factoring, however, presents a different research environment. Its basic challenge (recovering the prime factors of a large composite number) is extremely simple to state and very widely understood. It has attracted attention for centuries, and its importance to cryptography has highlighted the incentive to look for shortcuts for decades. To me, this means that it may offer fewer opportunities created by neglected connections between fields, just because it is so much more likely that someone could already conclude “oh, factoring!” after an incremental advance in an unrelated specialty.

Four, we’ve been here before. I wrote
[this](https://www.schneier.com/essays/archives/2018/09/cryptography_after_t.html)
in 2018, in response to fears that quantum computing will break public-key cryptography. The point still stands:

&gt; If that happens, we will face a world without strong public-key cryptography. That would be a huge blow to security and would break a lot of stuff we currently do, but we could adapt. In the 1980s, Kerberos was an all-symmetric authentication and encryption system. More recently, the GSM cellular standard does both authentication and key distribution­at scale­with only symmetric cryptography. Yes, those systems have centralized points of trust and failure, but it’s possible to design other systems that use both secret splitting and secret sharing to minimize that risk. (Imagine that a pair of communicants get a piece of their session key from each of five different key servers.) The ubiquity of communications also makes things easier today. We can use out-of-band protocols where, for example, your phone helps you create a key for your computer. We can use in-person registration for added security, maybe at the store where you buy your smartphone or initialize your Internet service. Advances in hardware may also help to secure keys in this world. I’m not trying to design anything here, only to point out that there are many design possibilities. We know that cryptography is all about trust, and we have a lot more techniques to manage trust than we did in the early years of the Internet. Some important properties like forward secrecy will be blunted and far more complex, but as long as symmetric cryptography still works, we’ll still have security.
&gt;
&gt; […]
&gt;
&gt; While there are several mathematical theories that underpin the one-wayness we use in cryptography, proving the validity of those theories is in fact one of the great open problems in computer science. Just as it is possible for a smart cryptographer to find a new trick that makes it easier to break a particular algorithm, we might imagine aliens with sufficient mathematical theory to break all encryption algorithms. To us, today, this is ridiculous. Public-key cryptography is all number theory, and potentially vulnerable to more mathematically inclined aliens. Symmetric cryptography is so much nonlinear muddle, so easy to make more complex, and so easy to increase key length, that this future is unimaginable. Consider an AES variant with a 512-bit block and key size, and 128 rounds. Unless mathematics is fundamentally different than our current understanding, that’ll be secure until computers are made of something other than matter and occupy something other than space.
&gt;
&gt; But if the unimaginable happens, that would leave us with cryptography based solely on information theory: one-time pads and their variants. This would be a huge blow to security. One-time pads might be theoretically secure, but in practical terms they are unusable for anything other than specialized niche applications. Today, only crackpots try to build general-use systems based on one-time pads­and cryptographers laugh at them, because they replace algorithm design problems (easy) with key management and physical security problems (much, much harder). In our alien-ridden science-fiction future, we might have nothing else.
&gt;
&gt; Against these godlike aliens, cryptography will be the only technology we can be sure of. Our nukes might refuse to detonate and our fighter jets might fall out of the sky, but we will still be able to communicate securely using one-time pads. There’s an optimism in that.

EDITED TO ADD:
[This](https://cirgrgrgrgrgrg.org/)
is amusing.

EDITED TO ADD:
[More](https://x.com/kaepora/status/2127356379153211694?s=46)
:

&gt; I’ve obtained a copy of the cryptanalytic result that Anthropic plans to publish this week.
&gt;
&gt; Yes, there is a result. Yes, it’s very significant.
&gt;
&gt; […]
&gt;
&gt; But yes, there is something behind the rumors, and I truly have no idea where the process of scientific research is heading, as, from what I can see, this deeply remarkable cryptographic result seems to have been entirely discovered by prompting Claude.
&gt;
&gt; I will say that the result does not concern RSA; I think it’s okay to defuse that rumor since it was silly to begin with.

EDITED TO ADD:
[More](https://x.com/AndrewCurran_/status/2127127873802911864)
possible info, also pointing at lattice systems:

&gt; Anthropic has made a major breakthrough in theoretical cryptanalysis. The results were presented less than two weeks ago, on November 17th, at an invitation-only gathering called the Lattice Frontier Workshop – convened behind closed doors at MIT CSAIL, with NIST’s post-quantum standards specialists sitting on a Day 1 panel on ‘Responsible (Non)Disclosure.’ On Day 2 at noon, the schedule listed a thirty-minute panel titled ‘Understanding the Anthropic results.’ That line has now been scrubbed and simply reads ‘Discussion.’ I will post screenshots below.
&gt;
&gt; […]
&gt;
&gt; Yesterday, a brand-new 21-member body called the Cryptography Incident Review Group (screenshot below) went live with a single placeholder URL: ‘Forthcoming statement.’ Every single academic organizer, host, and speaker named on the MIT workshop schedule – 14 of 14 – is a founding member of this new group.

More evidence—if you can even call it that—that this is related to lattice-based cryptosystems, perhaps even the ones that are current NIST standards. This is a good thing; we need a lot more cryptanalysis of those systems.

The defense here is the same whether we’re talking about quantum computers, advanced AI mathematicians, or very smart humans: crypto agility. We need systems that are easily able to swap in new cryptographic algorithms. This requirement hasn’t changed in decades.

EDITED TO ADD:
*The Guardian*
is
[reporting](https://www.theguardian.com/technology/2026/nov/30/anthropic-to-announce-it-has-cracked-encryption-designed-to-protect-against-quantum-computers)
that Anthropic has a cryptanalytic result against ML-KEM, a lattice-based algorithm that is a NIST post-quantum encryption standard. Also, that the attack requires a quantum computer. We don’t have one of those in anything but toy versions yet.

[Posted on November 30, 2026 at 12:45 PM](https://www.schneier.com/blog/archives/2026/11/will-ai-break-cryptography-this-week.html)
•
[27 Comments](https://www.schneier.com/blog/archives/2026/11/will-ai-break-cryptography-this-week.html#comments)
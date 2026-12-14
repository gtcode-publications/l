---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-14T22:17:22.394789+00:00'
exported_at: '2026-12-14T22:17:25.783504+00:00'
feed: https://isc.sans.edu/rssfeed.xml
language: en
source_url: https://isc.sans.edu/diary/rss/33562
structured_data:
  about: []
  author: ''
  description: 'When a "significant" cryptographic weakness is not a critical cyber
    security issue, Author: Jan Kopriva'
  headline: When a "significant" cryptographic weakness is not a critical cyber security
    issue, (Tue, Dec 1st)
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://isc.sans.edu/diary/rss/33562
  publisher:
    logo: /favicon.ico
    name: GTCode
title: When a "significant" cryptographic weakness is not a critical cyber security
  issue, (Tue, Dec 1st)
updated_at: '2026-12-14T22:17:22.394789+00:00'
url_hash: 3ae6987f192e01994f57ffac3cc621a9b78e81d4
---

Over the past couple of months, we’ve seen quite a few examples of AI-assisted research yielding results, which had previously eluded human researchers – whether in the form of identification of vulnerabilities in the Linux kernel[
[1](https://www.anthropic.com/research/discovering-vulnerabilities-with-claude)
], discovery of new exploitation vectors for vulnerabilities in PHP[
[2](https://thephp.foundation/blog/2026/10/21/todays-php-security-release-and-how-were-strengthening-php-security/)
], or – somewhat outside of the realm of cyber security, though not entirely unrelated to it – the recent proof of the Riemann hypothesis[
[3](https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/)
,
[4](https://leanprover-community.github.io/blog/posts/riemann-hypothesis/)
] and the reported proof of the VP ≠ VNP conjecture[
[5](https://github.com/anthropics/formal-math/blob/main/vp-vnp/README.md)
].

There is therefore little doubt at this point that AI will be quite useful – among other things – in the context of vulnerability research. Nevertheless, given the somewhat “aggressive” marketing of most of the companies that currently develop frontier models, it might be worthwhile for us to be a little more careful when it comes to interpreting news of what these tools have managed to achieve.

A good example of why this is the case could be seen over the past few days.

Rumors about AI models “breaking” various cryptographic algorithms had been circulating online since at least November 15th[
[6](https://www.coindesk.com/tech/2026/11/29/top-cryptographers-form-review-group-as-rumors-swirl-over-ai-breakthroughs-in-encryption)
]. On November 25th, Scott Aaronson, a scientist specializing in quantum computing, mentioned having heard from multiple reliable sources about as yet unpublished breakthroughs in the area of cryptanalysis, though he was much less certain about their exact nature[
[7](https://scottaaronson.blog/?p=10379)
]. And although Aaronson explicitly cautioned against spreading unverified rumors, by November 26th, there were already posts on X suggesting that one of the frontier AI labs had managed to break RSA-2048[
[8](https://x.com/franzbruckhoff/status/2125947141730251005)
].

As we now know, Anthropic had shared the results of its research into lattice cryptography with a number of cryptographers as early as November 16th[
[9](https://cirg.org/statements/1/)
]. Since the results themselves were not publicly available, however, speculation about what Anthropic had discovered and the aforementioned rumors about RSA gradually became intertwined[
[10](https://cellcog.ai/blog/anthropic-cryptography-rumor/)
]. The latter were further fueled by – among others – Elon Musk on November 29th[
[11](https://elonmuskarchive.org/posts/2127095392907248028)
], and eventually made their way into mainstream media[
[12](https://www.ndtvprofit.com/technology/has-ai-cracked-rsa-encryption-elon-musk-says-i-have-heard-from-few-people-12394362)
].

Interestingly enough, reports of the aforementioned discovery were also among the factors contributing to an approximately 16% increase in Anthropic’s stock price on November 30th[
[13](https://www.wsj.com/livecoverage/stock-market-today-dow-sp-500-nasdaq-11-30-2026/card/anthropic-stock-hits-100-poised-for-highest-post-ipo-close-1DlhU3W1QLFYN4eiC3th)
]…

Nevertheless, some of the panic was alleviated yesterday by a post on X by a cryptographer, Nadim Kobeissi[
[14](https://x.com/kaepora/status/2127356379153211694)
], who had apparently had a chance to familiarize himself with the research results and pointed out that – although they were quite significant – they had nothing to do with RSA.

And when Anthropic finally published its findings[
[15](https://github.com/anthropics/formal-math/blob/main/lattices/README.md)
], it turned out that this was truly the case. The most noteworthy of the research findings was not RSA-breaking weakness, but “only” a new quantum algorithm for solving certain problems related to structured lattices, on which two of the current post-quantum cryptographic standards (ML-KEM and ML-DSA) are based.

The interesting aspect of the algorithm is that, although it is asymptotically faster than previously known algorithms (with respect to one of the parameters), for the parameter sets used in the aforementioned cryptographic standards, it actually requires significantly more computational resources than previously known attacks… And even those are nowhere near being feasible at this point in time. According to the initial assessment published by the Cryptography Incident Review Group, even 2^1000 quantum operations would be insufficient to carry out the new attack against ML-KEM-512 or ML-DSA-44[
[9](https://cirg.org/statements/1/)
]…

While this hardly makes the discovery any less interesting or significant from the point of view of a cryptologist, from the point of view of a cyber security specialist responsible for the security of an organization's infrastructure, its immediate significance is close to zero.

And this is a distinction which I believe we will increasingly have to make in the coming months and years. AI-assisted research will undoubtedly lead to the discovery of many more cryptographic weaknesses, and if information about these is disseminated in a similar manner as it was in this case, we might quite frequently get the impression that the sky is about to fall. We will therefore need to be careful about distinguishing between situations in which this might actually be the case and those in which we should only expect a “possibility of rain 20 years from now”…

Although cryptology and cyber security are closely related fields, what might be considered a major breakthrough in cryptanalysis need not necessarily translate into a significant increase in risk to any of the systems we currently use. There is, after all, quite a difference between the possibility of breaking a cryptographic algorithm using computational resources which we might not have at our disposal for another decade and the possibility of someone doing so tomorrow.

This is not to say that we shouldn't take the former into account when designing systems which we expect to be secure a decade from now, of course. In fact, it is worth mentioning that one of the recommendations published by the aforementioned group of cryptographers yesterday was to continue with the transition to post-quantum cryptography[9].

Nevertheless, given how many similarly significant discoveries we are likely to see over the coming years, going back to primary sources, trying to determine what has actually been discovered (and, perhaps more importantly, what hasn't) and refraining from sounding the alarm until we have done so might become an increasingly important part of our work…

[1]
&lt;https://www.anthropic.com/research/discovering-vulnerabilities-with-claude&gt;

[2]
&lt;https://thephp.foundation/blog/2026/10/21/todays-php-security-release-and-how-were-strengthening-php-security/&gt;

[3]
&lt;https://www.math.uwaterloo.ca/~mrubinst/alpoge_claude_grh/&gt;

[4]
&lt;https://leanprover-community.github.io/blog/posts/riemann-hypothesis/&gt;

[5]
&lt;https://github.com/anthropics/formal-math/blob/main/vp-vnp/README.md&gt;

[6]
&lt;https://www.coindesk.com/tech/2026/11/29/top-cryptographers-form-review-group-as-rumors-swirl-over-ai-breakthroughs-in-encryption&gt;

[7]
&lt;https://scottaaronson.blog/?p=10379&gt;

[8]
&lt;https://x.com/franzbruckhoff/status/2125947141730251005&gt;

[9]
&lt;https://cirg.org/statements/1/&gt;

[10]
&lt;https://cellcog.ai/blog/anthropic-cryptography-rumor/&gt;

[11]
&lt;https://elonmuskarchive.org/posts/2127095392907248028&gt;

[12]
&lt;https://www.ndtvprofit.com/technology/has-ai-cracked-rsa-encryption-elon-musk-says-i-have-heard-from-few-people-12394362&gt;

[13]
&lt;https://www.wsj.com/livecoverage/stock-market-today-dow-sp-500-nasdaq-11-30-2026/card/anthropic-stock-hits-100-poised-for-highest-post-ipo-close-1DlhU3W1QLFYN4eiC3th&gt;

[14]
&lt;https://x.com/kaepora/status/2127356379153211694&gt;

[15]
&lt;https://github.com/anthropics/formal-math/blob/main/lattices/README.md&gt;

-----------

Jan Kopriva

[LinkedIn](https://www.linkedin.com/in/jan-kopriva/)

[Nettles Consulting](https://www.nettles.cz/)
---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-23T18:05:15.182624+00:00'
exported_at: '2026-12-23T18:05:17.466352+00:00'
feed: https://www.schneier.com/feed/atom/
language: en
source_url: https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html
structured_data:
  about: []
  author: ''
  description: 'Eike Kiltz, a human cryptographer, just published a new cryptanalytic
    result against ECC. He improved on another cryptanalytic result, published by
    Kaiya Zhang, another human cryptographer, just a day earlier. Thomas Ptacek’s
    comments: If this holds this is a huge result. The constant factor in Zhang’s
    attack from y...'
  headline: New Cryptanalytic Results Against ECC
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: New Cryptanalytic Results Against ECC
updated_at: '2026-12-23T18:05:15.182624+00:00'
url_hash: f1f2690fdbd5b8c4ea5ecbb62e405a3ad56642ae
---

## New Cryptanalytic Results Against ECC

Eike Kiltz, a human cryptographer, just published a
[new cryptanalytic result](https://hexagonmath.org/pdf/2612.03048v1)
against ECC. He improved on
[another cryptanalytic result](https://hexagonmath.org/pdf/2612.02490v1)
, published by Kaiya Zhang, another human cryptographer, just a day earlier.

Thomas Ptacek’s
[comments](https://news.ycombinator.com/item?id=50926820)
:

&gt; If this holds this is a huge result. The constant factor in Zhang’s attack from yesterday was sqrt(12), and at that bound the crossover point for this attack (where it starts beating Pollard’s rho) was impractical and past mainstream curve strength. At c=2, rather than c=sqrt(12), we’d be in “P-256 and secp256k1 are dead” terrain. But the bounds currently hide a huge constant factor that takes the attack off the table as stated.
&gt;
&gt; Still, a drastic change in the trajectory of this line of attacks, in the span of just 12-24 hours.
&gt;
&gt; Note that the author of this work and Zhang himself are both academic cryptographer/mathematicians.

Did either of these cryptographers use AI to help them with their research? I actually don’t care. It’s a really exciting time in cryptography right now.

Related: An amusing
[obituary](https//www.int08h.com/post/p-256-obituary/)
for ECC P-256.

EDITED TO ADD: Zhang used GPT 6.3 Astra.

More
[commentary](https://scottaaronson.blog/?p=10496)
.

Tags:
[algorithms](https://www.schneier.com/tag/algorithms/)
,
[cryptanalysis](https://www.schneier.com/tag/cryptanalysis/)
,
[cryptography](https://www.schneier.com/tag/cryptography/)

[Posted on December 17, 2026 at 7:06 AM](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html)
•
[13 Comments](https://www.schneier.com/blog/archives/2026/12/new-cryptanalytic-results-against-ecc.html#comments)
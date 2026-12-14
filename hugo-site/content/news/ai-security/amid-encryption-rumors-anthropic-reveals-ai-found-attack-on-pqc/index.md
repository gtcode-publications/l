---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-14T03:17:23.405733+00:00'
exported_at: '2026-12-14T03:17:24.478975+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/amid-encryption-rumors-anthropic-reveals-ai-found-attack-on-pqc
structured_data:
  about: []
  author: ''
  description: Anthropic reveals an AI-discovered quantum attack on lattice cryptography,
    but experts say current PQC standards remain secure.
  headline: Amid Encryption Rumors, Anthropic Reveals AI-Found Attack on PQC
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/amid-encryption-rumors-anthropic-reveals-ai-found-attack-on-pqc
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Amid Encryption Rumors, Anthropic Reveals AI-Found Attack on PQC
updated_at: '2026-12-14T03:17:23.405733+00:00'
url_hash: 8fb6b5fe86c0244827403342b4ea585763cdd743
---

**After rumors of a major encryption attack, Anthropic released research on an AI-discovered quantum attack against the math behind NIST’s main post-quantum cryptography (PQC) standards. However, cryptographers who reviewed the findings said the attack is nowhere near a practical threat.**

The research came after days of
[online speculation](https://x.com/elonmusk/status/2127095392907248028)
that an AI lab had broken widely used encryption. On X, Elon Musk replied to a claim that a frontier lab had cracked 2048-bit RSA by saying he had heard it “from a few people.”


In addition, Reuters
[reported](https://www.itnews.com.au/news/anthropic-plans-announcement-around-the-security-of-post-quantum-encryption-630749)
that Anthropic had been preparing an announcement related to PQC security. The publication noted that the formation of the Cryptography Incident Review Group (CIRG), a new group of prominent cryptographers, and its teaser of a “forthcoming statement” also fueled speculation.

**[ Read:**
[Quantum and Cybersecurity – Everything You Wanted to Know](https://www.securityweek.com/quantum-and-cybersecurity-everything-you-wanted-to-know-but-were-afraid-to-ask/)
**]**

Anthropic’s research does not involve RSA. The AI giant has released
[four research papers](https://github.com/anthropics/formal-math/tree/main/lattices)
on lattice math and its use in cryptography. The results come from an internal research Claude model.

Lattice-based cryptography leverages math problems involving grids of points in hundreds of dimensions. These problems are believed to resist both classical and quantum computers, which is why NIST built its main post-quantum standards, ML-KEM and ML-DSA, on lattices.

Anthropic’s main paper describes a theoretical quantum algorithm that can solve certain lattice problems underlying ML-KEM and ML-DSA faster than previously known methods, but only when those problems are scaled in a particular way.

Advertisement. Scroll to continue reading.

The algorithm exploits the built-in structure that makes these standards efficient. In contrast, the other three papers from Anthropic strengthen the mathematical case for the security of lattice schemes that lack that structure.

The CIRG published an assessment of Anthropic’s findings on Monday. Against ML-KEM and ML-DSA, the experts said, the new attack is significantly more expensive compared to existing methods.

“Those earlier attacks are already far beyond practical reach, and the scale of the new attack is galactic,” the experts
[commented](https://cirg.org/statements/1/)
. “Moreover, the attack requires large-scale quantum computation, which is far more costly to carry out than classical computation of comparable scale.”

The CIRG did warn, however, that the attack is likely to get better.

“It is reasonable to expect that the attack will be improved in the near future. A key question is whether such improvements will actually reduce the cost of breaking the NIST standards or other practical structured-lattice systems,” the group noted.

On the other hand, Anthropic reported finding no better classical attacks on any widely used lattice system, and no better quantum attacks against schemes without the built-in structure. The CIRG sees that as a vote of confidence in the latter.

The group’s main advice is for organizations to continue migrating to
[PQC](https://www.securityweek.com/topics/PQC/)
. It also recommends using the strongest security level each application can handle, combining algorithms based on different types of math, and designing systems that can swap out a scheme quickly if one is weakened.

**Related**
:
[EU Quantum Act](https://www.securityweek.com/in-other-news-tanker-cyberattacks-eu-quantum-act-new-virustotal-capabilities/)

**Related**
:
[Enterprises Struggle to Prepare for AI and Quantum Threats](https://www.securityweek.com/enterprises-struggle-to-prepare-for-ai-and-quantum-threats-pwc-says/)

**Related**
:
[IonQ Targets Quantum Error-Correction Bottleneck With Single-CPU Decoder](https://www.securityweek.com/ionq-targets-quantum-error-correction-bottleneck-with-single-cpu-decoderionq-says-sin/)
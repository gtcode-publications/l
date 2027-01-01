---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2027-01-01T18:12:53.047531+00:00'
exported_at: '2027-01-01T18:12:53.820561+00:00'
feed: https://www.schneier.com/feed/atom/
language: en
source_url: https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html
structured_data:
  about: []
  author: ''
  description: 'Without fanfare or explanation, Anthropic created a Github repository
    with 222 cryptography research papers. Initial perusals aren’t very positive:
    Takeaway: AI-assisted theorem proving is genuinely useful for formalizing well-scoped
    mathematics, and some of the pure-math and complexity notes in this repository
    chec...'
  headline: Anthropic’s 222 Cryptography Research Results
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Anthropic’s 222 Cryptography Research Results
updated_at: '2027-01-01T18:12:53.047531+00:00'
url_hash: b72ee36511714ebed7374990efee77e46df4e920
---

## Anthropic’s 222 Cryptography Research Results

Without fanfare or explanation, Anthropic created a
[Github repository](https://github.com/anthropics/crypto-notes/tree/main/notes)
with 222 cryptography research papers.
[Initial perusals](https://symbolic.software/blog/2026-12-23-anthropic-crypto-dump/)
aren’t very positive:

&gt; Takeaway:
&gt;
&gt; AI-assisted theorem proving is genuinely useful for formalizing well-scoped mathematics, and some of the pure-math and complexity notes in this repository check out cleanly.
&gt;
&gt; What breaks down here is the gap between volume-driven headlines and engineering reality. In the theoretical notes, “public-key encryption from symmetric cryptography” repeatedly turns out to mean unrunnable constructions with 2^2^2^2^42,000-bit keys built on broken MACs or universe-wide toy ciphers. In the applied notes that touch NIST standards and shipping Rust code, the same Lean badges sit over quantum reductions slower than brute force (000007), quantum password proofs that collapse after 80,700 logins (000005), modified NIST finalists that assume away their own unforgeability (000006), constant-time proofs that leak decrypted ML-KEM secrets on Apple M2 silicon (000003), and an 88-standard specification library with an estimated 80 to 170 undocumented omissions (000014).
&gt;
&gt; Dumping 222 dense notes in one release ensures that titles and “proved in Lean” badges travel far faster than anyone can check the fine print. A formal proof only guarantees that a conclusion follows from its definitions and assumptions. Deciding whether those definitions match real hardware, whether the assumptions hold up, and whether the bounds mean anything at real sizes is still design-level cryptographic judgment.

Tags:
[AI](https://www.schneier.com/tag/ai/)
,
[cryptography](https://www.schneier.com/tag/cryptography/)

[Posted on December 24, 2026 at 7:07 AM](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html)
•
[29 Comments](https://www.schneier.com/blog/archives/2026/12/anthropics-222-cryptography-research-results.html#comments)

Sidebar photo of Bruce Schneier by Joe MacInnis.
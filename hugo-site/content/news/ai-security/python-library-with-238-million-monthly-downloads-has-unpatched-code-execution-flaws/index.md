---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-15T00:01:29.168825+00:00'
exported_at: '2026-12-15T00:01:31.191000+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html
structured_data:
  about: []
  author: ''
  description: Five unpatched orjson flaws can enable code execution, privilege escalation,
    and data leaks, prompting researchers to recommend switching libraries.
  headline: Python Library With 238 Million Monthly Downloads Has Unpatched Code Execution
    Flaws
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/python-library-with-238-million-monthly.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Python Library With 238 Million Monthly Downloads Has Unpatched Code Execution
  Flaws
updated_at: '2026-12-15T00:01:29.168825+00:00'
url_hash: 5788999d8be2ccbcec3ab9eff96f686e0b4a18f5
---

Unpatched flaws in
**orjson**
, a widely used JSON library for Python, can let attackers run their own code and change what applications read from the JSON they parse, the security firm Trail of Bits and OpenAI said today.

The attacks work when an application serializes or parses data that an attacker can influence, and both teams demonstrated them in testing. No fixed orjson release exists, and the researchers recommend moving to another JSON library.

In one demonstration, a validly signed login token (a JWT) was read as a non-administrator's token in Python's standard json module and as an administrator's token in orjson.

The attacker has to control the name of one field inside the token and hold a valid token for it. The signature is not broken or forged. The researchers traced that behavior to a cache orjson keeps for keys it has deserialized, which uses a weak hash and persists across operations.

One request can overwrite cached keys so that a later, unrelated request is misread, including a request from another user, they said. The flaw is tracked as CVE-2026-111182, and its CVE record, published today, lists orjson 2.0.10 through 3.13.0 as affected.

Three of the flaws are heap buffer overflows in the serializer: deeply nested arrays, NumPy number arrays, and lists that mix strings with numbers can each overflow an output buffer during orjson.dumps() calls, according to the teams'
[research disclosure](https://blog.trailofbits.com/2026/12/10/unpatched-critical-vulnerabilities-in-orjson/)
and the CVE records. The results range from a crash to data from an earlier request leaking into returned JSON and, with a suitable heap layout, attacker code execution.

The disclosure calls the flaws "a severe risk," and the CERT Coordination Center (CERT/CC), which covered the nested-array and NumPy overflows in a
[vulnerability note](https://kb.cert.org/vuls/id/691395)
earlier this week, said the reporter "has also demonstrated the potential for remote code execution."

A fifth issue is a use-after-free read: an application that mistakenly passes an already released memoryview to orjson.loads() can crash or leak another request's data, according to its CVE record.

orjson was downloaded more than 238 million times in the past month, according to
[download statistics](https://pypistats.org/packages/orjson)
from PyPI Stats. The figure counts download events, not installations. The researchers count about 3,000 packages that depend on orjson directly and about 17,000 that depend on it indirectly.

Every published range runs through 3.13.0, the current release from October 7. By flaw, the records and the note list:

* Parser key substitution, CVE-2026-111182: 2.0.10 through 3.13.0
* Nested-array serializer overflow: 3.10.6 through 3.13.0, plus 3.8.4 through 3.8.9 on macOS and glibc Linux, 3.8.4 through 3.8.6 on musl Linux, and 3.8.4 and 3.8.6 on Windows
* NumPy serializer overflow: described in the vulnerability note, no published version range
* Mixed-array serializer overflow, CVE-2026-111186: 3.12.0 and 3.13.0
* Memoryview use-after-free read, CVE-2026-111189: 3.5.0 through 3.13.0

Older releases may also be affected, the researchers say, and downgrading is not a workaround.

The note VU#691395 tracks the nested-array and NumPy overflows as CVE-2026-120505 and CVE-2026-120506, but the published records do not align with it. The nested-array flaw's published
[CVE record](https://osv.dev/vulnerability/CVE-2026-120506)
carries the second identifier, the note assigns that flaw the first, and the record behind the other identifier is still an empty reserved entry.

The other three records were published today through OpenAI's CVE numbering authority.

The first report went to orjson's maintainer on August 6, according to the disclosure timeline. Seth Larson of the Python Software Foundation, who helped coordinate, received the maintainer's one reply on August 26, and it did not confirm the issues. A November 17 disclosure deadline passed with no further response.

The coordination center notified the maintainer separately on October 19 and says it received no response at all. During the disclosure period, two releases shipped without fixes, 3.12.0 on August 14 and 3.13.0 on October 7. The project accepts no public issues or pull requests, its documentation says.

The researchers recommend moving JSON handling for untrusted data to Python's built-in json module or to pydantic\_core where those fit. For teams that cannot switch quickly, Trail of Bits published meteorjson, a
[temporary fork](https://github.com/trailofbits/meteorjson/)
that keeps the orjson 3.13 API and that the firm says fixes the reported flaws.

Their migration advice:

1. Find orjson in manifests, lockfiles and container images, including transitive dependencies pulled in by other packages.
2. Move parsing and serializing of untrusted data to the replacement library, and test, since return types and behavior differ.
3. Where the switch must wait, use the fork. Its optional compatibility hook redirects orjson imports, but it can fail if orjson loads first, and it does not remove the original package.

Security fixes for the fork are promised only through May 31, 2027, with no guarantee after that, and the authors advise planning a full migration before the window closes.

While migrating, the coordination center's note recommends strict validation of data passed to orjson.dumps(), keeping nesting depth under 200 levels, checking NumPy arrays before serializing them, running orjson with minimal privileges in a sandbox, and watching the project's repository for patches. Those measures target the serializer bugs.

Neither the note nor the disclosure lists an interim defense against the parsing flaw, other than changing libraries.

Neither the researchers nor CERT/CC reports attacks using the flaws. The teams said they found vulnerabilities in the GPT-5.6, GPT-6, and GPT-6 Cyber models.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
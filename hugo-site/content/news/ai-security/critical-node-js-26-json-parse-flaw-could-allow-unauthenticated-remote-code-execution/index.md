---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-23T01:52:44.596966+00:00'
exported_at: '2026-12-23T01:52:46.064072+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html
structured_data:
  about: []
  author: ''
  description: Node.js fixes CVE-2026-143945, a critical JSON.parse flaw allowing
    unauthenticated crashes and remote code execution under specific conditions.
  headline: Critical Node.js 26 JSON.parse Flaw Could Allow Unauthenticated Remote
    Code Execution
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/critical-nodejs-26-jsonparse-flaw-could.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Critical Node.js 26 JSON.parse Flaw Could Allow Unauthenticated Remote Code
  Execution
updated_at: '2026-12-23T01:52:44.596966+00:00'
url_hash: abc6c2fe5d52cfc4475a38d59a03a3307a3df3e5
---

A critical flaw in the
**JSON.parse()**
function built into
**Node.js 26**
lets a remote attacker who can send JSON to an application crash it, no login needed.

One privately reported exploit, reproduced by the Node.js project's security team, went further and ran code on the server.

The project disclosed the flaw yesterday and urges everyone on the 26 line to upgrade to version 26.15.1 and restart their services. Node.js 22 and 24 are not affected.

The flaw, tracked as
**CVE-2026-143945**
, is a memory corruption bug in V8, the engine that runs JavaScript inside Node.js. That puts it in the runtime itself, not in an npm package or in an application's own code.

The OpenJS Foundation, which assigned the CVE, scores the flaw 9.8 out of 10 in its
[CVE record](https://www.cve.org/CVERecord?id=CVE-2026-143945)
. Every 26.x release before 26.15.1 is affected, according to the
[security advisory](https://nodejs.org/en/blog/vulnerability/december-2026-json-parse-vulnerability)
.

That includes 26.15.0, which arrived in last week's
[earlier security release](https://nodejs.org/en/blog/vulnerability/december-2026-security-releases)
carrying fixes for 17 other flaws.

The lines and their first fixed releases:

* **Node.js 26 (LTS):**
  every release before 26.15.1 is affected. Upgrade to 26.15.1 or later.
* **Node.js 27 (alpha):**
  builds up to and including 27.0.0-alpha.0.3.0 are affected. Upgrade to 27.0.0-alpha.0.4.0.
* **Node.js 22 and 24 (LTS):**
  not affected by this flaw.

A failed parse is supposed to be harmless. The trigger here is certain deeply nested, malformed JSON documents. JSON.parse() rejects them with the expected SyntaxError, but the process keeps running with corrupted memory.

Catching the error does not undo the damage, and a framework's standard JSON body parser does not block it either. The parser's error paths exit without cleaning up their internal state, so memory that is still in use is freed and then reused, a class of bug known as a use-after-free.

The code-execution result rests on one demonstration. The reported exploit ran against an official 26.15.0 binary serving a minimal HTTP application, and it needed three things: an endpoint that echoes data back, that exact binary, and a direct path to the application with no reverse proxy in between.

In the security team's test, nginx in front stopped it. Where those conditions are missing, an attacker can still crash the process.

There is no public sign of attacks. The exploit was reported to the project in a private report, and as of Friday, the flaw was not in CISA's Known Exploited Vulnerabilities catalog.

To find exposed systems, run node --version where services actually run. Any v26.x below 26.15.1 needs an upgrade, followed by a restart of every Node.js process, including containers built from older base images.

Upgrading is the project's only fix, and the
[release notes](https://nodejs.org/en/blog/release/v26.15.1)
for 26.15.1 record it. The advisory offers no interim option for teams that cannot move yet. The developer who first reported the bug in public said they worked around it by checking the nesting depth of incoming data before calling JSON.parse(), a check that guards only the known trigger and that the project has not approved.

The repair existed well before yesterday. The V8 team committed the
[upstream fix](https://chromium.googlesource.com/v8/v8/+/c00d450dc6098c50b94569ec8ae8a5c0ca77cb7f)
on October 1, and 26.15.1 backports it.

The bug was in public view too. A developer's
[public bug report](https://github.com/nodejs/node/issues/67287)
from November 6 showed the damage: after a caught JSON.parse() failure on input nested about 10,000 arrays deep, later operations on the same string went wrong, and the process crashed. A maintainer has since closed the report, pointing to the fixed releases.

When the fix shipped is less clear. "The fix shipped in Node.js 26.15.1, a regular release, on December 12th," the advisory says, yet the release notes, the download index, and the GitHub release all date 26.15.1 to yesterday.

The advisory credits the report to Tyler Nighswander, working with Claude and Anthropic Research. It does not specify which part the researcher played and which the AI did.

The pairing is not new: November's Node.js security fixes included five
[previous AI-assisted findings](https://thehackernews.com/2026/11/nodejs-fixes-16-flaws-including-http2.html)
, reported by Chris Rohlf working with the same collaborators.

It is also the second flaw this quarter in code Node.js bundles that the project says could allow remote code execution. The first, a
[Brotli decoder flaw](https://thehackernews.com/2026/10/nodejs-brotli-decoder-bug-could-allow.html)
in the bundled compression code, was fixed in October and affected every supported line.

### Update: Google Cloud Services Are Affected

On December 21, Google Cloud said in a
[security bulletin](https://docs.cloud.google.com/support/bulletins#GCP-2026-101)
that the flaw affects workloads running Node.js 26 on App Engine, Cloud Run, Cloud Run functions (2nd gen), Cloud Functions for Firebase (2nd gen), and its buildpacks.

App Engine standard applications, and Cloud Run services and functions with automatic base image updates enabled, get the patched runtime automatically and need no action. App Engine flexible applications, Cloud Run jobs and worker pools, and Cloud Run deployments without automatic base image updates need a rebuild and redeploy to pick up Node.js 26.15.1.

Custom containers need a rebuild with Node.js 26.15.1 or later and a redeploy. A Node.js version pinned in package.json or in build environment variables has to be raised to 26.15.1 or later before the redeploy.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
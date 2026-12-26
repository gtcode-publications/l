---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-26T01:14:42.464683+00:00'
exported_at: '2026-12-26T01:14:44.901943+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/researcher-chains-rcs-attachment-flaw.html
structured_data:
  about: []
  author: ''
  description: Google fixes an RCS exploit chain demonstrated by a researcher that
    enabled zero-click native code execution in Google Messages on Android.
  headline: Researcher Chains RCS Attachment Flaw to Zero-Click Code Execution in
    Google Messages
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/researcher-chains-rcs-attachment-flaw.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Researcher Chains RCS Attachment Flaw to Zero-Click Code Execution in Google
  Messages
updated_at: '2026-12-26T01:14:42.464683+00:00'
url_hash: 9559a4de8ecef2636af3f38741be479f55d9514b
---

**

Swati Khandelwal
**

Dec 21, 2026

Vulnerability / Mobile Security

A flaw in
**Google Messages**
could let an attacker run code inside the app on an Android phone through RCS messages, without the phone's owner tapping or opening anything, security researcher
**Gabriele Digregorio**
has shown.

The attack begins with a bug in how the app saves incoming attachments, chains several other weaknesses, and Google has changed Google Messages in more recent versions to break it.

RCS is the messaging standard Google Messages uses in place of SMS, and the app downloads incoming RCS attachments in the background by default, before the user opens the chat.

The entry point is a path traversal, a bug that lets a filename escape its intended folder. The app saved an attachment under the name the sender supplied without removing path characters, so a name starting with ../ wrote the file outside the attachment folder.

From there, the attacker plants files elsewhere in the app's private storage, including forged copies of two internal settings files that Google Messages reads to pick the on-device components that screen messages for spam. The next time Android restarts the app, it loads the forged settings, so the spam check points at the attacker's planted files instead of the real ones.

One ordinary text message from a number the phone has not saved as a contact then starts that check, which loads the planted code. The chain runs through the app's built-in TinyScheme interpreter and a heap memory-corruption bug to load and run an attacker-supplied native program.

The result is what the researcher calls zero-click native code execution inside the Google Messages process, detailed in his
[technical analysis](https://towerofhanoi.it/writeups/google-messages-rcs-rce/)
published today.

The researcher built and tested the chain on a Pixel 9 Pro XL running a Google Messages build and says it is not fully reliable because the memory-corruption step depends on heap conditions that do not always align and on addresses specific to that build.

A failed attempt can be repeated by sending another message, and the planted files survive an app crash, functioning as a backdoor until the phone's owner clears the app's data.

The attack also needs a working RCS account. The app keeps only the last part of a filename when its own send feature is used, so the crafted attachment must be sent directly through the RCS service. The work is a research demonstration, and the post reports no real-world attacks using the technique.

### What Google Changed, and What It Did Not

Digregorio reported the chain to Google's Mobile Vulnerability Reward Program on September 2, and the program accepted it on September 23. It considered the technique novel and awarded a "$5,000.00 novelty bonus" on November 19.

| Part of the chain | Changed after disclosure |
| --- | --- |
| RCS attachment filename traversal (entry point) | Yes. Incoming filenames are cut to their last component. First behind a server flag in build 323428063, then for everyone in 328483063. |
| TinyScheme component type | Yes. Rejected before any embedded code runs, in build 329290063. |
| Old TensorFlow Lite component format | Yes. No longer accepted, in build 329290063. |
| SharedPreferences .bak recovery | No. |
| Forged MDD settings state | No. |
| Second path traversal in MDD | No. |
| Spam-classifier trigger path | No. |
| STRING\_PROJECTION memory corruption | No. |
| vtable hijack and native payload loading | No. |

His reading of later builds, which he calls a best-effort reconstruction made with help from an AI model across 47 public versions, puts the filename fix in build 328483063 and the rejection of the two abused component formats in build 329290063. Google told him it removed TinyScheme, the interpreter the chain ran code in, in response to the report.

Two of the underlying bugs are not fixed, he says: the second path traversal and the memory-corruption flaw both remain in current versions. But the attack reached them only through the entry-point bug the fix closes.

Because the fixes ship in the Google Messages app rather than in an Android security update, the only way to get them is to keep the app current through the Play Store, and phones with automatic updates enabled will already have them.

No CVE identifiers have been assigned. He asked which ones would cover the flaws but got no reply, and a search of the U.S. National Vulnerability Database today returned no record naming the chain.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
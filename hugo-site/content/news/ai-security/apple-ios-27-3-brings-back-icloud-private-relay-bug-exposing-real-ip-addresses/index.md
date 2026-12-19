---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-19T02:32:37.077892+00:00'
exported_at: '2026-12-19T02:32:38.538816+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html
structured_data:
  about: []
  author: ''
  description: Apple's iOS 27.3 reintroduces an iCloud Private Relay bug that exposes
    users' real IP addresses through WebTransport.
  headline: Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/apple-ios-273-brings-back-icloud.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Apple iOS 27.3 Brings Back iCloud Private Relay Bug Exposing Real IP Addresses
updated_at: '2026-12-19T02:32:37.077892+00:00'
url_hash: 16cdedc1bf5df620664bcdad95598e9144140932
---

**

Ravie Lakshmanan
**

Dec 15, 2026

Vulnerability / Privacy

Apple has reintroduced the
[iCloud Private Relay IP address leak bug](https://thehackernews.com/2026/08/webkit-proxy-bypasses-can-expose-real.html)
with the latest release of iOS.

The iPhone maker, on Monday,
[shipped iOS 27.3](https://www.apple.com/newsroom/2026/12/apple-expands-siri-ai-to-be-even-more-helpful-with-27-3-software-updates/)
with
[numerous security fixes](https://support.apple.com/en-us/150141)
, along with an improved Siri AI, a revamped Health app, and new features to Safari, including an Adaptive Dark Mode and a new
[Global Privacy Control option](https://support.apple.com/en-us/149195)
that allows the browser to ask websites users visit not to sell or share their personal information.

Unfortunately, the update has also brought back a bug that Apple addressed with the release of iOS 26.6.1 and macOS 26.6.2 earlier this August, and remained so until iOS 27.2.1.

Security researchers Talal Haj Bakry and Tommy Mysk have
[described](https://x.com/mysk_co/status/2132572645149270119)
the situation as a "regression" that causes iCloud Private Relay to leak a device's real IP address through WebTransport.

iCloud Private Relay is designed to limit IP address-based tracking on Apple devices. Bundled as part of the iCloud+ subscription, the feature makes use of two separate relays so that no single party, including Apple, can link a user's IP address to a website they visit.

In August, the researchers
[flagged](https://thehackernews.com/2026/08/webkit-proxy-bypasses-can-expose-real.html)
three different ways through which a user's real IP address is leaked even when iCloud Private Relay was enabled: DNS prefetching, WebAuthn Related Origin Requests, and
[WebTransport](https://developer.mozilla.org/en-US/docs/Web/API/WebTransport)
.

The WebKit information disclosure issue, assigned the CVE identifier CVE-2026-65352 (CVSS score: 4.3), was subsequently addressed by Cupertino with improved state management.

"A website may be able to determine a user's IP address with Private Relay turned on," Apple
[said](https://support.apple.com/en-us/148282)
in an update to its release notes for iOS 26.6.1 and iPadOS 26.6.1 on September 14, 2026.

The security researchers, in an X post
[published](https://x.com/mysk_co/status/2132572645149270119)
following the official release of iOS 27.3, noted major changes to WebTransport in WebKit, as part of which Apple appears to have revived the bug.

"Prior to these changes, WebTransport bypassed proxy configurations entirely and leaked the device's real IP address in iOS Tor browsers and Psylo," the researchers said.

"In iOS 27.3, WebTransport now respects the proxy configuration and will only establish a connection if a compatible HTTP/3 proxy server is available. Otherwise, the connection fails rather than bypassing the proxy."

Haj Bakry and Mysk have theorized that some of the commits that were made to address the original Private Relay leaks may not have been incorporated into the code branch that introduced these WebTransport proxy changes.

The Hacker News has contacted Apple for comment, and we will update the story if we hear back. Until an official patch is released, the primary mitigation to counter the IP address leak is to enable
[Lockdown Mode](https://support.apple.com/en-us/105120)
, which disables WebTransport entirely, thereby rendering the attack ineffective.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
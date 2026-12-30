---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-30T21:48:32.564919+00:00'
exported_at: '2026-12-30T21:48:33.835843+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html
structured_data:
  about: []
  author: ''
  description: Guardio found PartyLine’s loader on over 300 payment pages in eight
    countries and captured card-stealing code on U.S. newspaper checkouts.
  headline: Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax
    and Social Security Portals
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/hackers-plant-card-skimming-loaders-on.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Hackers Plant Card-Skimming Loaders on 300+ Payment Pages, Including Tax and
  Social Security Portals
updated_at: '2026-12-30T21:48:32.564919+00:00'
url_hash: 36b882b9de62b4d6653f8a087330c53f5d16e0fb
---

The card stealer that was
[discovered](https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html)
last month on dozens of U.S. newspaper checkout pages has been identified as a single deployment that's part of a much broader operation that spans more than 300 payment pages in eight countries.

Guardio Labs, which
[shared](https://guard.io/labs/partyline---the-card-skimming-crew-behind-papercut-on-300-payment-pages)
its findings with The Hacker News ahead of publication, said the payment pages are associated with portals for parking fines, utility bills, county property taxes, social security, prison phone credits, ticketing, and a platform behind over 220 furniture stores.

The operation has been codenamed
**PartyLine**
. Some aspects of the campaign overlap with a recent string of findings from
[Reflectiz](https://www.reflectiz.com/blog/userway-widget-compromised-webrtc-skimmer/)
,
[InfoHawk](https://www.infohawk.com/news/2026-12-17-update-skimmers)
,
[Report URI](https://blog.report-uri.com/magecart-supply-chain-attack-userway-accessibility-widget-compromised/)
,
[Source Defense](https://sourcedefense.com/resources/sd-research/card-skimmer-on-spectrums-checkout-used-webrtc-to-steal-payment-data/)
,
[Jscrambler](https://jscrambler.com/blog/card-skimming-off-the-record/)
, and Sansec over the past week.

The first wave identified so far dates back last month, when Guardio documented a campaign known as
[PaperCut](https://thehackernews.com/2026/12/weekly-recap-exchange-0-day-iphone.html#:~:text=About%2080%20U,November%2013%2C%202026.)
in which attackers modified a shared checkout form hosted by Payway, a payment processor, to serve a skimmer on about 80 U.S. newspaper websites, including the Boston Herald, the Denver Post and the New York Daily News.

Specifically, it adds a &lt;script&gt; tag pointing to a JavaScript loader hosted on GitHub that's delivered via jsDelivr. The loader is designed to retrieve a skimmer over a
[WebRTC](https://thehackernews.com/2026/03/webrtc-skimmer-bypasses-csp-to-steal.html)
data channel on UDP port 40000 and execute it.

Although the malicious line of code was removed on November 19, 2026, the operation has continued unabated, steadily expanding in scope by leveraging different methods.

In other cases, the malicious code is
[disguised](https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html)
as Vue, jQuery, and Bootstrap, or appended to
[UserWay's accessibility widget](https://sourcedefense.com/resources/sd-research/one-attacker-toolkit-four-third-party-providers-inside-a-webrtc-magecart-campaign/)
located at "cdn.userway.org/widget.js." The WebRTC-based mechanism has since been detected across other popular sites, including Lowe's and Spectrum.

"On UserWay, the code was disguised as a page-speed library and used the same name as UserWay's own script: widget.js," Source Defense
[said](https://sourcedefense.com/resources/300000-websites-trusted-one-widget-an-attacker-turned-it-into-a-card-skimmer/)
.

"It opened a WebRTC connection, the browser technology behind live chat and video calls, and bounced everything through relay servers so the browser never talked to the attacker directly. The skimmer had no web address and didn't appear as a normal web request, so web traffic tools and Content Security Policies might miss it."

Some of the other channels through which the skimmers have been propagated are follows -

* Adding malicious code to the jQuery file that
  [RenCommerce](https://sansec.io/research/rencommerce-webrtc-skimmer)
  serves to its furniture stores that loads a
  [card skimmer](https://blog.report-uri.com/one-jquery-file-285-stores-the-rencommerce-card-skimmer/)
  at checkout to steal card details when shoppers hover over the "Place order" button, even if they don't click.
* Adding malicious code to a JavaScript file ("d1a1ru1oi5ki3f.cloudfront[.]net/js/app.js") that
  [ArrowPOS](https://www.reflectiz.com/blog/arrowpos-supply-chain-skimmer/)
  serves to about 290 store ordering pages, including including Rosati's Pizza, Snappy Tomato, Guido's, Cassano's, Pizza Joe's, that loads a skimmer at checkout.

Dutch e-commerce security company Sansec, which is tracking the threat actor behind some of these attacks under the moniker QuickFetch, has revealed that the attackers have compromised third-party scripts used by DigiCert and Barnes &amp; Noble to plant a credit card skimmer. The group is assessed to be active since at least June 2026.

"A short line of code loads a script from a server that is named after the victim or imitates one of its files," Sansec
[said](https://sansec.io/research/quickfetch-supply-chain-attacks)
. "This script, the loader, checks the page address. It does nothing unless the shopper is on a checkout page of the targeted store."

Like other cases, the loader opens a WebRTC connection to the attacker's server and uses the channel to send the skimmer and send the harvested card details in encrypted form. Other software vendors, retailers, and ticket sellers that have been ensnared in the net include Fandango, Gap, UWorld, SeatEngine, Boletia, Hawaiian Bros, SeatEngine, and The Children's Place.

As recently as this week, QuickFetch has been
[observed](https://x.com/Scott_Helme/status/2134989329571205364)
being delivered via Clarip's content delivery network (CDN) and Australian retailer Supré.

"The Supré skimmer uses the same RSA public key as skimmers we found targeting Lowe's, SeatEngine, Chef Works and Kühl," Report URI researcher Scott Helme
[said](https://x.com/Scott_Helme/status/2135642930186453064)
. "It hides the real Adyen card fields, overlays fakes, then sends your card details out over WebRTC."

According to data from Report URI, 11 malicious JavaScript loaders have been identified across nine GitHub accounts. These malicious loaders have been collectively requested
[more than 1.06 million times](https://blog.report-uri.com/over-a-million-loads-the-payment-card-skimmers-hiding-on-jsdelivr/)
in the last 30 days.

Guardio's own statistics reveal more than 1.69 million requests for the PartyLine loader between November 10 and December 18, 2026.

"The loader sleeps until a card field such as #cvv appears, then dials the server, on UDP port 40000 in all but the newest build," Yuval Barkan, Vice President of Research and Innovation at Guardio, said. "The server checks the page, the IP address and the browser before it sends anything."

"On the PaperCut checkouts we captured what it sends: a 2.7 KB stealer that takes the card number, expiry and CVV, plus name, email, phone and address when the form asks for them, the moment the shopper's pointer reaches the pay button."

Barkan told The Hacker News that QuickFetch and PartyLine are two distinct threat clusters, while sharing the same playbook of distributing a card stealer over WebRTC by adding a single line of code to a file that's already trusted by the victim, typically either in a vendor's script or a cloud storage bucket.

"They share the idea, a card stealer delivered over WebRTC so it never sits in a file and slips past Content Security Policy, but not the code, the keys or the servers," Barkan said. "PartyLine's loader hard-codes its server's IP address and needs no web request at all."

"QuickFetch sets up its connection through its own domains and relay servers and encrypts the cards with a fixed RSA key. PartyLine is served from GitHub through jsDelivr and from county storage buckets. QuickFetch runs from look-alike domains it registers in batches."

Interestingly, the two operations overlap on some victims, such as Alkosto, which had the PartyLine loader run on its checkout page in November and December 2026.

"Two separate crews going after the same checkouts tells you this technique is spreading, not that it is one group," Barkan said. "For defenders the lesson is the same either way: a checkout page has no reason to open a WebRTC connection. If yours does, treat it as an incident."

In a set of analyses published over the last week, Ohey's Matt Kirkland has identified
[five distinct card-skimmer crews](https://ohey.ca/research/christmas-2026-checkout-skimmers/)
-
[KghRtc](https://ohey.ca/threats/web-skimmers/kghrtc/)
(aka QuickFetch),
[CompatSkim](https://ohey.ca/threats/web-skimmers/compatskim/)
(aka
[Payhijack](https://report-uri.com/threat-intel/payhijack-card-skimmer)
),
[ChatSDK](https://ohey.ca/threats/web-skimmers/chatsdk/)
,
[MasB](https://ohey.ca/threats/web-skimmers/masb/)
, and
[RTCGnaw](https://ohey.ca/threats/web-skimmers/rtcgnaw/)
- targeting online retail, ticketing, accessibility, and furniture platforms in December 2026, compromising hundreds of storefronts.

It's worth noting that ChatSDK is the loader behind PaperCut, RenCommerce, and PartyLine attacks. Another cluster of nine skimmer kits, including Presidk, HexMage, Skim777, VaultSkim, and BaseMessage, have accounted for 1,505 of the 2,212 infected sites detected in the past 30 days.

"KghRtc and ChatSDK smuggle stolen cards over WebRTC (the browser channel built for video calls) to stay out of standard web logs," Kirkland
[said](https://ohey.ca/research/three-holiday-checkout-skimmers-december-2026/)
. "Live captures recovered KghRtc scripts stealing both credit cards and gift cards with PINs, while ChatSDK copies cards on mouse hover even on abandoned carts."

CompatSkim, on the other hand, checks whether the captured credit card is valid, after which it encrypts and
[exfiltrates the information via HTTPS](https://thehackernews.com/2026/12/hackers-abuse-jsdelivr-and-lowes-cdns.html)
. Both KghRtc and CompatSkim have been observed running on the ticket checkout page of "atlanta.heliumcomedy[.]com," with the former also targeting the Adora POS settings files associated with a number of restaurant chains.

MasB is a
[checkout card skimmer](https://ohey.ca/research/christmas-2026-checkout-skimmers/)
loaded from rogue Google Tag Manager containers on checkout routes and serves a fake Stripe payment box layered over the real checkout form to harvest payment data. It's also assessed to be the oldest of the five crews, hitting "jimsbits.co[.]uk" as early as March 2026.

RTCGnaw functions as a
[Magecart](https://thehackernews.com/2020/04/magecart-digital-skimmer.html)
card skimmer for WooCommerce and Magento shops, whose loaders fetch the next-stage payloads from
[blockchain smart contracts](https://www.strikeready.com/blog/clickfix-blockchain-c2-windows-macos)
. The planted script interacts with the contract to retrieve a skimmer that's built for that specific shop's checkout page.

"Most copies
[read a contract](https://threatlabs.netskope.com/blog/2026/09/malware-on-the-blockchain-an-ongoing-campaigns-new-webrtc-twist)
on the BNB Smart Chain testnet," Kirkland added. "Some go through two, starting there and finishing on Ethereum's Sepolia testnet, and a checkout-only build reads
[Polygon](https://sourcedefense.com/resources/sd-research/blockchain-c2-and-fileless-execution-make-magecart-harder-to-disrupt/)
. That one stays quiet for logged-in administrators and waits for WooCommerce's payment section, so catalogue, product and cart pages never contact the blockchain."

Users who run a payment page are advised to search for the injector, check the libraries they host, monitor for WebRTC connections, review the scripts loaded across the website, pin and verify dependencies, avoid broad permissions in the content security policy (CSP), and restrict dynamic code execution.

*(The story was updated after publication to include additional insights from Guardio Labs and Ohey.)*

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
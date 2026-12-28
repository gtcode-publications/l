---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-28T23:57:45.648822+00:00'
exported_at: '2026-12-28T23:57:47.346747+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html
structured_data:
  about: []
  author: ''
  description: Demon Cookies, a newly disclosed AitM phishing kit, uses fake Adobe
    Sign requests to hijack Microsoft 365 accounts despite MFA.
  headline: New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover
    Despite MFA
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/new-demon-cookies-phishing-kit-enables.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: New Demon Cookies Phishing Kit Enables Microsoft 365 Account Takeover Despite
  MFA
updated_at: '2026-12-28T23:57:45.648822+00:00'
url_hash: 4e3d83064b28391600588e9ba82e46b76ebb7aaa
---

Cybersecurity researchers have disclosed details of a previously unreported adversary-in-the-middle (AitM) phishing kit called
**Demon Cookies**
that's used to steal access to Microsoft 365 accounts even with multi-factor authentication (MFA) enabled.

The discovery, reported by ZeroBEC, comes after it identified a phishing campaign on December 11, 2026, disguised as an Adobe Sign request lure containing a funding agreement PDF and a calendar invitation for a payment reminder.

"The recipient could open 'the document' in the PDF or select Join the meeting in the invitation," ZeroBEC
[said](https://zerobec.com/blog/demon-cookies-microsoft-365-aitm-phishing-kit)
in a report shared with The Hacker News. "Both links led to the same address on noacss[.]pk. The invitation gave the sender a second chance to reach the recipient."

The link redirects the victim to a fake Adobe sign-in page that prompts them to enter their email address, after which it displays a nine-digit verification code and instructs them to provide it in a verification pop-up window to open the purported agreement.

It's worth noting that this so-called verification is generated and validated locally on the browser, rather than being issued by Microsoft.

Unlike other phishing kits that abuse Microsoft's
[OAuth Device Authorization Grant](https://www.optiv.com/insights/source-zero/blog/microsoft-365-oauth-device-code-flow-and-phishing)
for
[device code phishing](https://thehackernews.com/2026/09/microsoft-takes-down-eviltokens-device.html)
and gain access to a victim's account without having to provide their credentials, Demon Cookies takes a different approach for generating the verification code -

* The Adobe sign-in page attempted to contact a backend endpoint named "office\_poll.php" by means of an HTTP POST request to the "noacss[.]pk" domain.
* When that request failed, JavaScript code embedded in the page invoked a client-side code generation routine to create the nine-digit code.
* The code and associated verification state were saved to browser storage in localStorage and sessionStorage.
* A separate verification window checked the code against that locally stored value.

Once the fake document challenge is complete, the browser is redirected to a Microsoft 365 lookalike login page hosted on "98oiukjq.f1maimigp[.]com" (with "av.f1maimigp[.]com" hard-coded as a fallback) to facilitate account takeover.

ZeroBEC said it identified some level of source code overlap between Demon Cookies and
[DEBULL](https://thehackernews.com/2026/07/debull-tooling-abuses-microsoft-device.html)
JavaScript, adding it identified two Microsoft 365 sign-ins for the same compromised account "almost back to back."

The second sign-in has been found to originate from a France-based IP address ("
[94.154.32[.]198](https://www.virustotal.com/gui/ip-address/94.154.32.198)
"), which also hosts Demon Cookies v3.5.9's admin panel on port 8443. Six additional panels have been identified in Turkey, Germany, the Netherlands, Romania, Spain, and Singapore.

"Built with Flask and Werkzeug, the panel had its own six-digit authenticator prompt for operators," the email security company said. "A design brief left in the panel code suggests AI [artificial intelligence]-assisted development."

The disclosure comes as ZeroBEC detailed NovaTokens, a phishing-as-a-service (PhaaS) platform with 70 active phishing control panels. The attack chain uses AI-related lures offering free AI model tokens to direct users to a fraudulent Anthropic Claude registration page with two authentication paths.

"Selecting Microsoft initiated OAuth device code phishing against Microsoft 365; selecting Google opened an Adversary-in-the-Middle (AiTM)-style Google Workspace sign-in page," the company
[said](https://zerobec.com/blog/claude-free-tokens-scam-novatokens-phishing)
, adding it "observed Microsoft Graph and Exchange reconnaissance and device registration, consistent with an attempt at persistence" following one successful sign-in.

The findings also dovetail with the discovery of a cloaked phishing kit that's capable of targeting about 40 U.K. and U.S. banks that serves its content only after the operator approves each visitor, according to
[urlscan](https://urlscan.io/blog/2026/12/15/Jugged-Vishing-Toolkit/)
. The phishing landing pages load a "Please wait..." spinner and poll the panel for a decision every three seconds.

"The phishing pages are hidden behind a proof-of-work browser check and a set of decoy pages," urlscan said. "Scans of these pages show either a CS:GO fan page, a 'Domain parked' notice, or a fictitious company website rather than phishing content."

Rejected visitors are displayed an "Access Denied" message, while those who are approved are asked to provide their username and password, mobile phone number, a six-digit one-time password (OTP), and Social Security Number (SSN), card details, and ATM PIN.

In the final stage, the victim is shown a "Confirmation Reference" (e.g., USAA-K7QF-2M9X) and asked to save it. The same code is simultaneously sent to the panel.

Infrastructure linked to the operation ("sip.refund[.]ac") has been found to stage a browser-based softphone running as a Telegram Mini App and JuggedSMS, a two-way SMS and MMS tool loaded with bank alert templates.

"A linked [JuggedP1bot] Telegram bot sells $350 access keys for automated 'fraud alert' call campaigns with live transfers to callers," urlscan said. "This indicates the pages are most likely used during live voice phishing (vishing) calls, with a caller guiding the victim through each step."

"The infrastructure links the phishing kit to a Telegram Mini App softphone with caller ID support and to the Jugged family of Telegram-sold IVR, calling, and SMS tools, including a two-way SMS tool loaded with alert templates for 12 U.S. financial institutions. Together, these tools provide each stage of a phone-based banking scam."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
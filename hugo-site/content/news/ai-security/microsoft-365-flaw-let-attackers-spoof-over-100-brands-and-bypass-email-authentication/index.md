---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-17T00:28:15.470577+00:00'
exported_at: '2026-12-17T00:28:17.483431+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html
structured_data:
  about: []
  author: ''
  description: Microsoft fixed an email authentication bypass after attackers abused
    Microsoft 365 to impersonate over 100 brands.
  headline: Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email
    Authentication
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/microsoft-365-flaw-let-attackers-spoof.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Microsoft 365 Flaw Let Attackers Spoof Over 100 Brands and Bypass Email Authentication
updated_at: '2026-12-17T00:28:15.470577+00:00'
url_hash: 9fcdb2188011bf2fff2dc147c7c504caebcf63f6
---

Attackers impersonated over 100 trusted brands, including GitHub, Cisco, Accenture, Hilton, American Airlines, and UBS, in a months-long malicious campaign that abused Microsoft 365 to bypass email authentication checks and land on users' inboxes.

The campaign, which started in October 2026, has been
[codenamed](https://guard.io/labs/softseal---microsoft-365-flaw-let-attackers-forge-emails-from-major-brands)
**SoftSeal**
by Guardio. The activity is estimated to have sent tens of millions of fully authenticated emails.

"Using a malicious Microsoft 365 tenant, the attackers found a way to make Microsoft seal their forged emails as genuine. The emails passed every security check (SPF, DMARC, and ARC), even though every impersonated brand had properly configured email authentication," Guardio security researcher Shaked Biner said in a report shared with The Hacker News.

Following responsible disclosure on November 9, 2026, Microsoft
[shipped](https://msrc.microsoft.com/update-guide/vulnerability/ADV260002)
an out-of-band fix for Microsoft Defender for Office 365 on December 6, 2026. The Windows maker said it has also taken action against the tenants used in this activity. There is no evidence of unauthorized access to customer tenants, mailboxes or data, it stressed.

At the heart of the attack lies an impersonation technique that allows an attacker who controls a Microsoft 365 tenant to exploit a quirk in Enhanced Filtering in Exchange Online Protection to send email that claims to originate from another organization's domain and is relayed through Microsoft's outbound mail infrastructure.

The technique could "allow an attacker to send email from an attacker-controlled Microsoft 365 tenant that appears to come from a domain the attacker does not own," Microsoft said, adding these messages could pass sender authentication checks such as SPF and DMARC at the receiving mail system under certain inbound connector configurations.

According to Guardio, the attack is a four-step process -

* The attacker opens a free Microsoft 365 account and links their own mail server via an
  [inbound connector](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/use-connectors-to-configure-mail-flow)
  .
* The attacker adds a forged header with an IP copied from the brand's Sender Policy Framework (SPF), causing Enhanced Filtering to mark "spf=pass."
* Microsoft cryptographically signs the bogus SPF verdict and forwards the email through its shared outbound servers.
* Because the email comes from a trusted infrastructure (i.e., Microsoft), the recipient email system, say Gmail, implicitly marks the message as safe (i.e., DMARC is passed) and sends it to their inbox.

"Microsoft built on-premises inbound connectors (-ConnectorType OnPremises) for hybrid organizations that operate their own mail servers, so Exchange treats traffic from those servers as internal to the org," Biner said. "The attacker sets up a rented VPS as one of these servers."

"Once mail enters the tenant from the VPS, Exchange stamps it with FromEntityHeader: HybridOnPrem, an internal marker indicating the message came from the organization's own server. With that stamp applied, Exchange relays the message while keeping the forged brand domain in the envelope sender (the MAIL FROM routing address), even for domains like @github.com that the attacker doesn't own."

As a result, a spoofed mail sent by the attacker can appear legitimate to recipients at other organizations. In response, Microsoft has deployed a containment rule worldwide in Microsoft Defender for Office 365 that causes messages matching this pattern to fail authentication checks.

In a FAQ document, Microsoft further
[explains](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/use-connectors-to-configure-mail-flow/inbound-connector-faq)
that inbound connectors from on-premises organizations aren't designed to relay bulk email to the internet, pointing out that doing so is a "misuse of the feature." These connectors are created as "Disabled" by default, requiring customers to contact Microsoft support with a business justification to turn it on.

"If you believe your organization has a business justification for an Inbound connector from your on-premises organization, contact Microsoft Support with your business justification," the document notes. "Our service engineers will review your information. If approved, we'll enable the Inbound connector from your on-premises organization."

However, Yuval Barkan, vice president of research and innovation at Guardio, told The Hacker News that they are not aware of such a restriction on cloud tenants and that they have reproduced the issue without encountering any limitation on free trial tenants.

SoftSeal "chained together legitimate enterprise features built over decades of SMTP edge cases, where each layer assumed the previous one had already verified ownership," Guardio said. "When foundational mail infrastructure has a blind spot like that, every company built on top of it inherits the risk — even when they did everything right."

This is not the first time such a threat has been spotted in the wild. In July 2024, Guardio also disclosed a massive scam campaign called
[EchoSpoofing](https://thehackernews.com/2024/07/proofpoint-email-routing-flaw-exploited.html)
that exploited an email routing misconfiguration in email security vendor Proofpoint's defenses to send millions of messages spoofing various popular companies like Best Buy, IBM, Nike, and Walt Disney, among others.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
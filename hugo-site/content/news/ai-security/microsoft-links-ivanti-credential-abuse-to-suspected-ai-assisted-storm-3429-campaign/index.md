---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-27T20:55:50.681958+00:00'
exported_at: '2026-12-27T20:55:51.460848+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html
structured_data:
  about: []
  author: ''
  description: Ivanti takes cloud ITSM offline after an AI-assisted attack in which
    stolen credentials were used to access a limited number of customer environments.
  headline: Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429
    Campaign
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Microsoft Links Ivanti Credential Abuse to Suspected AI-Assisted Storm-3429
  Campaign
updated_at: '2026-12-27T20:55:50.681958+00:00'
url_hash: abccb1d5f0ad87de0fa5cb3338d3747fa11352b1
---

Microsoft on Monday
[disclosed](https://x.com/MsftSecIntel/status/2135135786915807389)
details of an artificial intelligence (AI)-assisted campaign that has targeted Ivanti's service principals and application integrations created under Entra ID tenants since December 19, 2026.

The campaign is being tracked by the tech giant under the moniker
**Storm-3429**
.

"The activity involved unauthorized access and use of application credentials used to access Microsoft Graph, conduct reconnaissance, search mailboxes, and establish persistent access," Microsoft said in an X post.

The development comes as Ivanti has
[taken](https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html)
its cloud-hosted IT Service Management (ITSM) service offline in response to a
[security incident](https://status.ivanticloud.com/incidents/7s1snlgcr914)
involving suspicious login activity from Hong Kong, China, and Singapore. As part of its containment process, Ivanti has stopped VPN, BIDS, and Anonymous User service as a proactive measure.

"We are only aware of a handful of customers whose data may have been impacted, and we have been in contact with these customers," Ivanti
[said](https://hub.ivanti.com/s/article/Ivanti-IT-Service-Management-Security-Incident?language=en_US)
.

The company has also corroborated Microsoft's assessment that the attack is automated using artificial intelligence (AI)-driven tooling, including
[ARTEX](https://reliaquest.com/blog/inside-artex-what-defenders-need-to-know-about-agentic-offensive-frameworks/)
, adding there is no evidence of a zero-day vulnerability.

"What makes ARTEX significant is how quickly it can connect security gaps, such as exposed passwords, API keys, or misconfigured applications, to reach sensitive data or systems," ReliaQuest
[noted](https://reliaquest.com/blog/inside-artex-what-defenders-need-to-know-about-agentic-offensive-frameworks/)
last month, pointing out that "most users are opportunistic data-extortion groups, not ransomware groups."

"While a human operator still steers the tool, AI automates the heavy lifting. This gives threat actors the speed and scale to target more organizations at once, allowing them to focus on building new exploits or negotiating with the organizations they are extorting."

Ivanti is also recommending that customers immediately rotate credentials to reduce risk to their environment following reports that "credentials harvested during the attack have been used on a limited number of customers' environments."

These include the following -

* Microsoft Exchange (
  [OAuth](https://unit42.paloaltonetworks.com/future-of-oauth-threats/)
  client secrets, mailbox passwords)
* Gmail (Service-account private keys), IMAP / POP3 (incoming mailbox passwords)
* Microsoft Graph (Application client secrets used for email and calendar)
* Microsoft Teams / Workbot (Bot secrets, ITSM API keys, recipe credentials)
* SMTP (Outgoing mail-server passwords)
* ADFS / SAML (Certificate private keys, PFX passwords)
* Authentication principals (Account passwords, temporary authentication passwords)
* LDAP / Active Directory (Directory bind-account passwords)
* Microsoft Entra ID (Application client secrets, OAuth client secrets)
* OIDC / SSO (Identity-provider OAuth client secrets)
* Azure DevOps / Jira (Authentication tokens)
* GitHub (ITSM integration API keys)
* SAP (Integration passwords, service-account passwords, API keys)
* Salesforce (Account passwords, security tokens, ITSM API keys)
* DSM (ITSM API keys, client authentication keys, integration passwords)
* Ivanti Automation / EPM (Service-account passwords, API keys, client secrets)
* Ivanti Neurons / Bots / Patch (Application registration client secrets)
* Rapid7 InsightVM (API keys / credentials)
* CMDB / Database imports (Database passwords, connection-string credentials, connectors)
* FTP / SFTP (File-transfer account passwords)
* Agentic AI (Bot secrets, REST API keys)
* Custom AI / Translation (Third-party AI provider API keys)
* Custom integrations / Global constants (Stored passwords, API keys, tokens, and secrets)
* REST / SOAP / Webhooks (API keys, bearer tokens, service-account passwords)
* Workflow / Quick Actions (Embedded API keys, bearer tokens, authentication passwords)
* Remote Host / WinRM (Remote Windows account passwords)
* Voice / IPCM / VoIP (SIP passwords, trunk passwords, web-service passwords)
* Wi-Fi / MDI (Stored Wi-Fi passwords)
* Trusted Agent (Activation keys, SignalR API keys, LDAP passwords, signing private keys)

"If you need to sequence the work, start with Email &amp; collaboration and Identity &amp; access management," Ivanti said. "These categories are recommended as the first rotations, followed by the remaining categories in the order listed."

Microsoft said the use of an agentic offensive framework (AOF) to automate the activity underscores how threat actors can combine compromised application credentials with AI-enabled tooling to speed up reconnaissance and access to organizational resources without requiring interactive user sign-ins.

The Windows maker is urging organizations to carry out the following steps -

* Review service principal sign-ins for unusual activity, especially when originating from network ranges normally not used by Ivanti applications or from the IP addresses attributed to the activity.
* Investigate unauthorized credential additions to applications.
* Rotate potentially exposed secrets.

"These actions can help identify and contain threats that exploit trusted third-party integrations," it said.

### Update

In a clarification update shared on December 22, 2026, Ivanti
[said](https://hub.ivanti.com/s/article/Ivanti-IT-Service-Management-Security-Incident?language=en_US)
"the credentials customers have shared [...] should be considered compromised and should be rotated." This applies to all ITSM commercial customers, it added.

Ivanti also said it has identified a database that had been accessed and stored credentials shared with Ivanti ITSM. The company noted that the database may have been impacted and recommended customers to rotate credentials and secrets.

"We have received reports from hundreds of customers who have seen attempted exploitation using these compromised credentials," Ivanti said. "Inbound traffic to your network that appears to be from ITSM, particularly service principal traffic, should be considered malicious and should be prohibited."

Ivanti said it has not observed any compromise of ticket data that resides inside Ivanti ITSM for all but one unidentified customer, and that it's in contact with this customer.

### Ivanti Adds IP from South Korea

Ivanti has added more known bad IP addresses from South Korea and Singapore to list of indicators -

* 20.190.144.170
* 43.135.107.74
* 43.135.107.146
* 40.126.35.153

"We anticipate the threat actor will continue to switch to other IPs and geos," Ivanti said. "The best action customers can take is to rotate any of the secrets identified in this KB as potentially exposed."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
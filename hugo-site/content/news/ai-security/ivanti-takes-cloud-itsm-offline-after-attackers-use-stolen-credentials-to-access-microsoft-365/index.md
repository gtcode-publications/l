---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-26T00:51:22.210701+00:00'
exported_at: '2026-12-26T00:51:23.354770+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html
structured_data:
  about: []
  author: ''
  description: Ivanti suspends cloud ITSM after attackers access customer integration
    credentials, some of which were used in unauthorized Microsoft 365 sign-ins.
  headline: Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials
    to Access Microsoft 365
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/ivanti-takes-cloud-itsm-offline-after.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Ivanti Takes Cloud ITSM Offline After Attackers Use Stolen Credentials to Access
  Microsoft 365
updated_at: '2026-12-26T00:51:22.210701+00:00'
url_hash: dfc95b7439e7db3d3b284a8d57c49be921bc2c11
---

**Ivanti**
has suspended its cloud-hosted IT Service Management (ITSM) service after attackers accessed a database of credentials that customers shared with the platform, the company said in a customer advisory.

Credentials harvested in the attack have been used against a limited number of customer environments, it said, and Nomios UK, a security firm and partner of the company, saw them used in sign-ins to customers' Microsoft 365.

The company announced the suspension on its cloud status page at 03:22 UTC yesterday. "To contain a security incident, Ivanti has proactively suspended ITSM service," the notice reads, and near-hourly updates through 18:05 UTC yesterday repeated it.

There is no restoration estimate: the advisory says the company does not want to give customers "a date we cannot stand behind."

The credentials belong to integrations, the connections that tie the hosted service desk into a customer's own systems, such as email and directories. An integration signs in as an application with its own secret, so whoever holds a valid secret can authenticate without any user's password or multi-factor prompt.

Nomios said in its
[SOC advisory](https://www.nomios.co.uk/news-blog/ivanti-itsm-incident-nomios-soc-findings-guidance/)
that its monitoring detected misuse starting at about 01:38 UTC on Sunday: failed and successful sign-ins using application credentials against Microsoft Entra applications linked to Ivanti ITSM integrations.

Where the sign-ins succeeded, Microsoft Graph requests followed, asking for directory information and other resources that the integrations could access. The access went no further than the permissions each application already held.

The company says it is aware of only a handful of customers whose data may have been affected and that it has contacted them directly. It is not aware of any other customer data being affected, and whether any data was actually taken has not been established.

The suspension capped four days of trouble. Ivanti's
[disruption timeline](https://status.ivanticloud.com/incidents/25bwc1m88sl6)
opened with a global VPN outage on Friday, and at 22:19 UTC that night the company cut access to all environments in its WAZ region, saying it did so "to protect our customer environments." The advisory says the company itself stopped VPN and two other services during containment.

On Saturday, it locked environments globally, then reported a fix in production and said it believed the suspicious activity was limited to WAZ at that point. The advisory now dates the first suspicious activity to last Thursday and says it reached other environments on Sunday.

Early yesterday, four minutes after the suspension was announced, the earlier status threads were marked resolved and folded into the new
[incident notice](https://status.ivanticloud.com/incidents/7s1snlgcr914)
.

The resolved labels mean the threads were merged, not that service is back, and switching to disaster recovery infrastructure was not an option because of the nature of the attack, the advisory says.

### What Ivanti Customers Should Do Now

The advisory and the Nomios guidance set the same priorities:

1. List every integration and credential shared with the hosted service, starting with email and identity systems.
2. Rotate those application secrets, API keys and service-account credentials, and confirm the old ones no longer work.
3. Hunt for unusual application sign-ins and Microsoft Graph activity from December 17, last Thursday, onward, especially around apps holding Mail.ReadWrite, Mail.Send, User.Read.All or Directory.Read.All.
4. Cut each application's permissions to what it needs, and preserve sign-in and audit logs for the investigation.

According to the advisory, the suspicious sign-ins initially came from Hong Kong, China and Singapore and may shift to other regions. Customers can geofence those regions, and Tencent-based IP addresses can be blocked outright, because those will never be valid calls from the company's products.

The advisory lists 23 suspected malicious IP addresses, last updated at 10:15 a.m. Mountain Time yesterday and reproduced defanged below. An address match alone does not confirm a compromise, Nomios cautions, and it says it found more suspicious infrastructure that it is sharing through private channels.

* **IP**
  :
  `43[.]129[.]162[.]44`
* **IP**
  :
  `43[.]132[.]115[.]221`
* **IP**
  :
  `43[.]132[.]131[.]52`
* **IP**
  :
  `43[.]132[.]192[.]10`
* **IP**
  :
  `43[.]132[.]193[.]105`
* **IP**
  :
  `43[.]132[.]198[.]185`
* **IP**
  :
  `43[.]135[.]15[.]21`
* **IP**
  :
  `43[.]135[.]19[.]148`
* **IP**
  :
  `43[.]135[.]41[.]35`
* **IP**
  :
  `43[.]135[.]87[.]132`
* **IP**
  :
  `43[.]154[.]207[.]124`
* **IP**
  :
  `43[.]159[.]193[.]195`
* **IP**
  :
  `43[.]162[.]132[.]81`
* **IP**
  :
  `43[.]162[.]133[.]89`
* **IP**
  :
  `43[.]162[.]217[.]241`
* **IP**
  :
  `101[.]32[.]72[.]225`
* **IP**
  :
  `101[.]32[.]76[.]2`
* **IP**
  :
  `101[.]32[.]202[.]214`
* **IP**
  :
  `101[.]32[.]207[.]229`
* **IP**
  :
  `119[.]28[.]10[.]96`
* **IP**
  :
  `124[.]156[.]107[.]54`
* **IP**
  :
  `129[.]226[.]67[.]248`
* **IP**
  :
  `150[.]109[.]104[.]46`

The full
[customer advisory](https://forums.ivanti.com/s/article/Ivanti-IT-Service-Management-Security-Incident)
carries the company's rotation list, 30 credential types across mail, directory, business and infrastructure connectors, and is being updated as the investigation continues.

How the attacker got in is not established in the reporting available so far. Ivanti does not currently believe a zero-day was involved, according to the advisory, which also attributes the activity to automated, AI-driven tools, including at least one tool called ARTEX, without publishing evidence for that assessment.

The incident follows a separate ITSM scare this month. On December 8 the vendor released patches for CVE-2026-126124, a
[CVSS 10.0 flaw](https://thehackernews.com/2026/12/ivanti-sap-and-watchguard-patch.html)
that allows remote code execution without a login, and attackers aimed
[exploitation attempts](https://thehackernews.com/2026/12/attackers-target-ivanti-itsm-just-one.html)
at a decoy ITSM server a day later, according to threat intelligence firm Previdian. No evidence so far links that flaw, or any other, to this incident, and cloud ITSM instances have carried the fix since November 8.

### Update: Microsoft Tracks the Campaign as Storm-3429

Microsoft has detected the campaign against the integrations since December 19 and tracks it as Storm-3429, its threat intelligence team said on December 21 in a
[post on X](https://x.com/MsftSecIntel/status/2135135786915807389)
.

The attackers used the application credentials to reach Microsoft Graph, run reconnaissance, search mailboxes and establish persistent access.

The team assesses that the attackers used an agentic offensive framework, an AI system that automates attack steps. That is in line with the advisory's attribution of the activity to AI-driven tools.

Microsoft's guidance matches the steps above and adds one check: look for credentials added to applications without authorization.

THN's
[follow-up coverage](https://thehackernews.com/2026/12/microsoft-links-ivanti-credential-abuse.html)
has more on the campaign and on the rotation guidance.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
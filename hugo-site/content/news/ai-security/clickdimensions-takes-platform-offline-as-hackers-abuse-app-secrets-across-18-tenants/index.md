---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-28T02:25:38.049336+00:00'
exported_at: '2026-12-28T02:25:40.213717+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html
structured_data:
  about: []
  author: ''
  description: Click takes its platform offline after Huntress detects customer application
    secret abuse across 18 tenants to obtain Microsoft service tokens.
  headline: ClickDimensions Takes Platform Offline as Hackers Abuse App Secrets Across
    18 Tenants
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/clickdimensions-takes-platform-offline.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: ClickDimensions Takes Platform Offline as Hackers Abuse App Secrets Across
  18 Tenants
updated_at: '2026-12-28T02:25:38.049336+00:00'
url_hash: 42169fa881ffab7e430dc99c550640df6cb03a95
---

**

Ravie Lakshmanan
**

Dec 22, 2026

Cyber Attack / Enterprise Security

Marketing automation platform Click (formerly ClickDimensions) has taken its service offline amid reports of "unauthorized abuse" of customer application secrets.

"As a precautionary measure, we have temporarily taken our platform offline while our technical teams investigate and assess unusual activity," Click
[said](https://status.clickdimensions.com/)
in an alert.

"We are treating this matter as a high priority and are working to restore services as soon as it is safe and appropriate to do so."

Out of an abundance of caution, the company is asking customers to perform the following actions -

* **Online customers:**
  Remove the client secret (password) associated with the Click application registration in Microsoft Entra ID. Do not create or enter a replacement secret into Click until further notice.
* **On-premises customers:**
  Change the service account password associated with the Click application.

The development comes as Huntress
[said](https://x.com/HuntressLabs/status/2135095973110235579)
it observed a threat actor engaging in a "pattern of unauthorized abuse of ClickDimensions customer application secrets" across multiple organizations.

The managed security provider said it detected this unauthorized abuse across 18 Microsoft 365 or Google Workspace tenants monitored by it.

"Apps use these secrets to prove their identity to Microsoft Entra ID; therefore, if attackers obtain a secret they can authenticate as the Service Principal and get tokens with whatever permissions the app has been granted," Huntress added.

Across the impacted tenants, it observed the secret being used to obtain tokens for Dataverse, Azure Resource Manager, and Microsoft Graph. In one of the tenants, the attacker has also been found to take over the app owner's password-only identity and add six new secrets across three apps.

Huntress has since revoked the secrets on behalf of those affected customers where the activity has been detected. The following indicators have been
[identified](https://www.reddit.com/r/msp/comments/1yqg1fr/clickdimensions_secret_abuse_across_multiple/)
as associated with the secret abuse -

* IP addresses
  + 38.179.74[.]0/24
  + 149.126.93[.]0/24
  + 154.64.155[.]0/24
* User-Agent strings
  + Python-urllib/3.12
  + python-requests/2.34.2

"If you're impacted, review the affected app's sign-in activity for unrecognized accounts, permissions, or secrets; and make sure to secure the app owner account and review its access (including MFA)," Huntress said.

### Update

"As a precautionary measure, we have temporarily taken our platform offline while our technical teams investigate and assess unusual activity," Click said. "We are also attempting to remove access permissions from the service user that Click uses to access your CRM."

Click noted that customers will have to add permissions back to the service user once the service is restored.

In a follow-up update
[shared](https://status.clickdimensions.com/)
this week, Click said it has "identified that the credentials involved may extend beyond your Dynamics connection to include credentials for connectors you have set up in ClickDimensions." To that end, the company is urging customers to perform the following steps -

* Dynamics connection -
  + Dynamics 365 Online customers: Rotate the client secret for your ClickDimensions application registration in Microsoft Entra ID, including deleting the existing secret.
  + Dynamics CRM On-Premises customers: Change the service account password used by your ClickDimensions application.
* Replace or revoke the credentials used for any of the below connectors with ClickDimensions, via the provider's own settings -
  + BulkSMS
  + Cvent REST
  + Cvent SOAP (Legacy)
  + Eventbrite
  + Google Analytics
  + Google Search Console
  + MessageMedia (Sinch Engage)
  + MessageNet by Sinch
  + Microsoft Teams Meetings
  + Microsoft Teams Webinars
  + Shopify
  + Twilio
  + Webex Webinars
  + Zoom
* Review the environment from December 18, 2026, for every application registration, account, and connector credential used with ClickDimensions
* Audit logs for secrets or certificates added to any application registration, new application registrations, new owners added to an application, and suspicious permissions or consents.
* Check accounts listed as owners of the application registrations, ensure they are protected by multi-factor authentication (MFA), and reset passwords for those that have anomalous sign-ins.
* Check the provider's activity or audit log for the account or integration used with ClickDimensions, and scan for any suspicious users, integrations, keys or settings changes.
* For customers who use the below connectors, no action is required -
  + Oktopost (Social Marketing, including LinkedIn and Facebook)
  + GoToWebinar

Click also said it's proactively removing customer's Click Service User's CRM access permissions as a precautionary measure, adding it will be restored once the services are back online.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
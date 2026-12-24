---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-24T21:55:06.804668+00:00'
exported_at: '2026-12-24T21:55:07.830638+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/microsoft-security-scan-triggered-major-azure-outage
structured_data:
  about: []
  author: ''
  description: Microsoft says an internal security scan triggered a Host Agent bug
    that caused the December 13-14 Azure outage affecting 26 services.
  headline: Microsoft Security Scan Triggered Major Azure Outage
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/microsoft-security-scan-triggered-major-azure-outage
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Microsoft Security Scan Triggered Major Azure Outage
updated_at: '2026-12-24T21:55:06.804668+00:00'
url_hash: 14dba36193e890c92ba63748da2ca4cb16b35731
---

**The major outage that hit Azure on December 13-14 was triggered by an internal security scan, Microsoft revealed on Wednesday.**

The problematic scan exposed a dormant bug in the Host Agent, which monitors and manages server health. Due to its failure, Azure automatically disabled affected storage servers to protect customer data.

The disruption spanned multiple cloud regions and affected over two dozen services, including Key Vault, Kubernetes, DevOps, VMs, and databases. Customers experienced storage operation failures, performance degradation, and availability issues.

Microsoft found no evidence that the incident involved malicious activity or unauthorized access.

“Customer data durability was not at risk. The incident affected access to data, and requests retried after recovery completed successfully,” Microsoft explained in a
[preliminary incident report](https://azure.status.microsoft/en-us/status/history/?trackingId=YG6T-SK8)
.

The scan that caused issues concluded roughly one hour into the outage, with later disruption resulting from the time required to bring affected servers back online.

Advertisement. Scroll to continue reading.

According to the tech giant, more than 99.9% of the affected data became accessible again within roughly 11 hours. All customer impact was eliminated after approximately 18.5 hours.

Microsoft has not said how many customers were impacted.

The company plans on introducing new security scans in stages, including future iterations of the problematic scan. It expects to complete the rollout of a permanent software fix in April 2027.

This Azure incident comes roughly one month after a
[major Microsoft 365 outage](https://www.securityweek.com/microsoft-365-outage-disrupts-outlook-exchange-online-and-teams/)
disrupted businesses and government agencies worldwide. Microsoft
[ruled out a cyberattack](https://www.securityweek.com/microsoft-rules-out-cyberattack-in-outage-warns-of-phishing-campaign/)
in that incident, but later uncovered a phishing campaign that exploited the disruption.

**Related**
:
[Industry Reactions to Major Outages and AI Patching Debate](https://www.securityweek.com/industry-reactions-to-major-outages-and-ai-patching-questions-feedback-friday/)

**Related**
:
[Microsoft Says Azure Outage Caused by DDoS Attack Response](https://www.securityweek.com/microsoft-says-azure-outage-caused-by-ddos-attack-response/)

**Related**
:
[Microsoft Struggles to Restore Email and Other Services in a Global Outage](https://www.securityweek.com/microsoft-struggles-to-restore-email-and-other-services-in-a-global-outage/)
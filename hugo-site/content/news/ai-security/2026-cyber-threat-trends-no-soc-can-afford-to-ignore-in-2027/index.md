---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-19T02:32:37.784491+00:00'
exported_at: '2026-12-19T02:32:38.526471+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/2026-cyber-threat-trends-no-soc-can.html
structured_data:
  about: []
  author: ''
  description: ANY.RUN’s 2026 report finds loaders overtook infostealers and EvilTokens
    and Forg365 made up 38.8% of tracked Q4 phishing detections.
  headline: 2026 Cyber Threat Trends No SOC Can Afford to Ignore in 2027
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/2026-cyber-threat-trends-no-soc-can.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: 2026 Cyber Threat Trends No SOC Can Afford to Ignore in 2027
updated_at: '2026-12-19T02:32:37.784491+00:00'
url_hash: d1fe99877d8e0d23246d3f0469f78217d75d22b6
---

By Q4 2026,
**EvilTokens and Forg365 accounted for 38.8% of tracked phishing detections**
in ANY.RUN’s data. Loaders also overtook infostealers in the broader 2026 rankings. For SOC teams, both shifts make it more important to establish what happened after the first alert. Did someone grant an attacker access to a corporate account? Did the loader launch another payload?

ANY.RUN’s
**[2026 Threat Report](https://any.run/cybersecurity-blog/annual-report-2026/?utm_source=thehackernews&amp;utm_medium=article&amp;utm_campaign=2026_report&amp;utm_content=blog&amp;utm_term=151226)**
draws on
**5.9 million Sandbox analyses**
and examines activity across six industries. For security leaders setting 2027 priorities, the findings show where to review detection coverage and what evidence analysts need to act, from a reported phishing link to a suspicious AI installer.

## Phishing Kit Rankings Shifted in 2026

Tycoon’s share of tracked phishing-kit detections fell from
**52.44% in 2025**
to
**18.83% in 2026**
. Sneaky2FA was close behind at
**18.76%**
.

|  |
| --- |
|  |
| ANY.RUN’s top eight phishing kits in 2026, compared with their 2025 detection shares |

**EvilTokens, Kali365, and Forg365**
were new entries in ANY.RUN’s 2026 phishing rankings. EvilTokens and Forg365 took the top two spots in the report’s Q4 observations, making them priorities for closer monitoring in 2027.

EvilTokens shows what a static URL check can miss. The phishing page’s encrypted content appeared only after the browser rendered it. The page directed users to Microsoft’s legitimate device sign-in flow, where following the instructions could unknowingly grant an attacker access to their account. That sequence is visible in the
[EvilTokens Sandbox session](https://app.any.run/tasks/55d3ead7-c07a-4fb1-aa42-8c397d1a0f8a?utm_source=thehackernews&amp;utm_medium=article&amp;utm_campaign=2026_report&amp;utm_content=task&amp;utm_term=151226)
.

|  |
| --- |
|  |
| EvilTokens device-code phishing page in ANY.RUN Interactive Sandbox |

If your SOC relies on URL reputation or static checks, add
**behavioral analysis**
to phishing triage in 2027. In
**ANY.RUN
[Interactive Sandbox](https://any.run/features/?utm_source=thehackernews&amp;utm_medium=article&amp;utm_campaign=2026_report&amp;utm_content=features&amp;utm_term=151226)**
, analysts can follow redirects and see what a page asks users to do. That gives Tier 1 evidence to reach a verdict sooner and decide whether to investigate a Microsoft 365 account for unauthorized access.

Use behavior-based analysis to speed up triage and give your SOC more time to contain the threats that gained ground in 2026.

**[Prepare Your SOC for 2027](https://any.run/enterprise/?utm_source=thehackernews&amp;utm_medium=article&amp;utm_campaign=2026_report&amp;utm_content=enterprise&amp;utm_term=151226#contact-sales)**

## Loaders Overtook Infostealers. What Did They Launch?

Loaders rose from
**20.5% of tracked malware-type detections in 2025**
to
**41.5% in 2026**
. DonutLoader detections increased from
**85 to 2,519**
over the same period. In the report’s Q4 observations, loaders, remote access trojans (RATs), and backdoors together accounted for
**69.6%**
of tracked malware-type detections.

|  |
| --- |
|  |
| Loaders vs. infostealers chart |

A loader alert leaves responders with two questions. Did another payload run? Should the team look for the same activity on other endpoints? During triage, document what started the loader, what ran next, and which endpoint was affected. That gives responders a starting point for checking other hosts.

|  |
| --- |
|  |
| ANY.RUN’s top eight malware families in 2026, compared with their 2025 detection shares |

The overall malware-family rankings shifted too.
**AsyncRAT**
led the broader 2026 ranking, while
**Remcos**
led the Q4 observations with
**16.7%**
of tracked malware-family detections. As those rankings change, review which endpoint detections depend on known file hashes or malware signatures.

Prioritize rules that flag behavior shared across families, such as a suspicious process launching a second payload or opening an unexpected network connection. That gives analysts something to investigate even when the alert hasn’t identified the malware family yet.

## Initial Compromise and Surveillance Gained Ground

Credential theft was the leading tracked attack objective in ANY.RUN’s broader 2026 dataset at
**41.0%**
. Initial compromise more than doubled its share, from
**11.6% in 2025**
to
**24.2% in 2026**
. In the report’s Q4 observations, initial compromise and surveillance together accounted for
**roughly two-thirds**
of tracked attack-objective detections. Data theft also overtook credential theft in that period.

|  |
| --- |
|  |
| Initial compromise more than doubled its share of tracked attack-objective detections in ANY.RUN’s 2026 data |

In 2027, make it standard to review identity, endpoint, and application logs together when investigating a suspected compromise. A suspicious sign-in may be the first alert. The other logs can help the SOC establish which host was involved and whether the account reached a sensitive service. Agree in advance who can authorize containment when the affected account supports payments, production, or another critical business process.

## Root Certificate Installation More Than Doubled Its Share

In ANY.RUN’s data,
**Install Root Certificate**
rose from
**18.90%**
of tracked MITRE ATT&amp;CK sub-technique detections in 2025 to
**48.16%**
in 2026.
**PowerShell and Hidden Window**
also stood out in the report’s Q4 observations, together accounting for
**35.8%**
of detections in that category.

|  |
| --- |
|  |
| Root certificate installation more than doubled its share of tracked MITRE ATT&amp;CK sub-technique detections in ANY.RUN’s 2026 data |

A new root certificate changes what a device trusts. In 2027, make sure certificate alerts show
**which certificate was added and which process installed it**
, so Tier 1 can check the change against an approved deployment. For PowerShell or activity running in a hidden window, show
**what launched the process and what happened next**
. That gives analysts the context to decide which hosts need further investigation.

## Attackers Impersonated AI Apps and Abused AI Agents

The Claude installer was real. The download page was fake. In one ANY.RUN investigation, the genuine installer opened while a separate component set up a background process to collect browser data. To the employee, the installation could look successful even as their active sessions were at risk. ANY.RUN linked
**1,258 public Sandbox analyses**
to fake AI campaigns from April 15 to October 5, 2026.

[View the Claude installer Sandbox session](https://app.any.run/tasks/7cea2a41-1db8-40e5-bf95-d2dfb20179d0?utm_source=thehackernews&amp;utm_medium=article&amp;utm_campaign=2026_report&amp;utm_content=task&amp;utm_term=151226)

|  |
| --- |
|  |
| A genuine Claude installer runs alongside malicious background activity in ANY.RUN Interactive Sandbox |

In a separate investigation, ANY.RUN researchers documented
**Hermes Bot**
, which used an open-source AI agent after attackers had gained access.

For 2027, make approved AI apps easy to find through your company’s software portal. When someone reports a suspicious installer, check what else ran alongside it and whether any of those processes accessed browser data or connected to an unexpected destination. Signs of session theft give the SOC a reason to investigate the employee’s accounts as well as the endpoint.

## Where to Start in Your Industry

The business impact of an alert depends on what the affected account or endpoint can reach. Start with the systems and workflows your sector relies on most.

| Sector | What ANY.RUN observed | Where to look first |
| --- | --- | --- |
| Banking &amp; Finance | Financial fraud detections rose from 41 to 143 year over year. | Payment approvals or beneficiary changes after a suspicious sign-in. |
| Government | Surveillance led Q4 tracked attack-objective detections at 35.1%. | Sensitive services and records accessed by the compromised account. |
| Manufacturing | Credential theft accounted for 52.8% of tracked attack-objective detections. | Production systems accessible to engineering, support, or vendor accounts. |
| Technology | Ransom-related detections rose from 378 in October to 675 in November. | Customer-facing services that depend on the affected host. |
| Telecommunications | Initial compromise led tracked attack-objective detections at 28.4%. | Other network-management workstations showing the same activity. |
| Logistics | Loaders, RATs, and backdoors made up 70.6% of tracked malware-type detections. | Payloads launched on dispatch and shipment-tracking workstations. |

Compare your sector’s findings with what shows up in your SOC’s queue. If a threat ranks high in your industry and rarely triggers an alert in your environment, check whether your current detections would catch it.

## What SOC Teams Should Prioritize in 2027

1. **Make follow-on execution part of loader triage:**
   Loaders overtook infostealers in 2026. Use ANY.RUN’s Interactive Sandbox to check whether a loader launched another payload and document the process and network evidence for responders.
2. **Extend phishing response to the affected account:**
   The Q4 rise of EvilTokens and Forg365 makes device-code phishing worth rehearsing. Test whether Tier 1 can identify exposed accounts, review sign-ins, and request session revocation when warranted.
3. **Refresh detection coverage with recent threat intelligence:**
   As phishing kits change, use ANY.RUN’s Threat Intelligence Lookup to find recent cases relevant to your sector and trace related infrastructure. Let those findings guide which rules and playbooks you test next.
4. **Give analysts AI summaries they can verify:**
   Cases like the fake Claude installer can span several stages. ANY.RUN’s Tier 1 reports use AI to summarize Sandbox findings and suggest next steps. Have analysts verify those findings against observed behavior before acting.
5. **Measure how quickly you can establish scope:**
   With initial compromise and surveillance gaining ground, track the time from the first alert to identifying the accounts and hosts that need investigation. Use delays to decide which log sources or team handoffs to fix first.

## Prepare Your SOC for 2027

When a new campaign reaches your industry, your SOC has to investigate it alongside the alerts already in the queue. As you set your 2027 priorities, consider how much investigation capacity your team can recover and how quickly it can respond when a case needs containment.

**SOC outcomes reported by ANY.RUN:**

|  |
| --- |
|  |
| SOC outcomes reported by ANY.RUN users |

* **94% of users**
  reported faster triage, making it easier to manage alert backlogs.
* **Up to 21 minutes**
  lower MTTR per case, giving threats less time to spread.
* **Up to 20%**
  lower Tier 1 workload, freeing capacity for investigations that need human review.
* **30% fewer**
  Tier 1-to-Tier 2 escalations, leaving senior analysts more time for complex cases.

Close detection gaps around the threats that gained ground in 2026 so your SOC can contain them before they disrupt critical operations in 2027.

**[Improve Threat Detection](https://any.run/enterprise/?utm_source=thehackernews&amp;utm_medium=article&amp;utm_campaign=2026_report&amp;utm_content=enterprise&amp;utm_term=151226#contact-sales)**

Found this article interesting?
This article is a contributed piece from one of our valued partners.
Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
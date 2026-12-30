---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-30T00:26:13.301424+00:00'
exported_at: '2026-12-30T00:26:15.001775+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/why-helpdesk-verification-has-to-work.html
structured_data:
  about: []
  author: ''
  description: Attackers impersonate IT helpdesks to gain remote access and steal
    credentials, exposing the need for mutual identity verification.
  headline: Why Helpdesk Verification Has to Work Both Ways
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/why-helpdesk-verification-has-to-work.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Why Helpdesk Verification Has to Work Both Ways
updated_at: '2026-12-30T00:26:13.301424+00:00'
url_hash: 08dce0da6b43158e13c61b625520d95f88b86987
---

A Teams message arrives from "IT Service Desk." Teams marks the sender as external, but the request sounds routine. There's a problem with the employee's mailbox, and IT needs a quick remote session to fix it. Could they open Quick Assist and enter the code IT is about to send?

Add the time pressure most social engineering relies on, and it's the kind of request that can catch even a careful employee off guard. Attackers are increasingly exploiting the trust employees place in IT, betting that staff trained to cooperate with support won't stop to check.

Most organizations have spent years applying Zero Trust to accounts, but many sensitive workflows between people still largely run on implied trust. That gap runs in both directions at the helpdesk; callers aren't always verified properly, and IT is rarely verified at all.

## The Trust Problem That Runs in Two Directions

Social engineering at the helpdesk has become a key tactic for attackers in recent years. Calling the service desk posing as employees and talking agents into resetting passwords or re-enrolling MFA means attackers can bypass many of the account controls designed to keep them out.
[MGM Resorts](https://specopssoft.com/blog/mgm-resorts-service-desk-hack/?utm_source=thehackernews&amp;utm_medium=referral&amp;utm_campaign=thehackernews_referral_na&amp;utm_content=article)
and
[Marks &amp; Spencer](https://specopssoft.com/blog/marks-spencer-ransomware-active-directory/?utm_source=thehackernews&amp;utm_medium=referral&amp;utm_campaign=thehackernews_referral_na&amp;utm_content=article)
were both breached this way, causing huge disruption and financial losses.

Helpdesk impersonation reverses those tactics. Here the attacker plays the helpdesk and tricks an employee into taking actions like handing over control of their device or downloading a malicious payload. While organizations are increasingly strengthening verification at the service desk, there is a gap for helping employees confirm that IT is really IT. Most organizations rely on awareness training alone, which asks employees to spot a convincing impersonator in real time.

Only fixing one side of this issue simply means attackers will shift to the other.

## How Attackers Impersonate the Helpdesk

[Microsoft Threat Intelligence](https://www.microsoft.com/en-us/security/blog/2026/09/02/impersonating-it-support-threat-actors-turn-remote-session-into-enterprise-wide-access/?utm_source=thehackernews&amp;utm_medium=referral&amp;utm_campaign=thehackernews_referral_na&amp;utm_content=article)
described a campaign in September 2026 in which attackers, posing as IT support, reached employees through Teams external collaboration. Victims were persuaded to ignore security warnings and grant 'IT' remote access to their devices. Once in control, the attackers deployed a JavaScript-based backdoor that gave them persistent access. They then moved toward domain controllers and certificate authorities.

[Google has tracked](https://cloud.google.com/blog/topics/threat-intelligence/expansion-shinyhunters-saas-data-theft?utm_source=thehackernews&amp;utm_medium=referral&amp;utm_campaign=thehackernews_referral_na&amp;utm_content=article)
similar attacks, including ShinyHunters-linked groups using voice calls and fake sign-in pages to capture SSO credentials and MFA codes. The use of SSO was particularly worrying, extending the impact across multiple SaaS platforms and the level of access largely being determined by the permissions of the compromised account.

Much of this activity looks like routine IT work, which makes it hard to catch after the fact.

## The Risk Extends to AI Assistants

Organizations are giving chatbots and AI agents the ability to
[reset passwords](https://specopssoft.com/blog/chatbot-secure-password-reset/?utm_source=thehackernews&amp;utm_medium=referral&amp;utm_campaign=thehackernews_referral_na&amp;utm_content=article)
, unlock accounts and change MFA settings. Those systems inherit the helpdesk's verification problem, at a scale no human team can match.

In June 2026, Meta disclosed that attackers had exploited a verification flaw in its AI assistant for Instagram. Reportedly,
[attackers shared the exploit on Telegram](https://krebsonsecurity.com/2026/06/hackers-used-metas-ai-support-bot-to-seize-instagram-accounts/?utm_source=thehackernews&amp;utm_medium=referral&amp;utm_campaign=thehackernews_referral_na&amp;utm_content=article)
, detailing how using a VPN connection with an IP address near to the target's hometown could trick the chatbot into linking a new email address for the account. They could then get sent a password reset code. It's a consumer case, but the failure would look the same in an internal IT bot: the system acted on a request without adequately establishing who made it.

Names, employee IDs and plausible context don't prove identity, and an attacker can supply them to a bot as easily as to a person. Robust verification must be available for any channel to call, whether a request comes by phone, Teams, ticket or chatbot.

## What Mutual Verification Requires

* **Bind verification to enrolled authenticators:**
  Attackers can research knowledge-based questions and spoof caller ID. A number-matched push or biometric check on an enrolled device is much harder to fake.
* **Verify both parties for high-risk actions:**
  Resets, MFA enrollment, remote sessions and privilege changes should require both the requester and the person acting on the request to prove who they are.
* **Apply the same check on every channel:**
  If the phone line is strict but the chatbot isn't, attackers will use the chatbot.
* **Let policy decide, and log everything:**
  The result should trigger a proceed, reject or escalate decision, with every verification event sent to your SIEM.

## How Specops Supports Stronger Verification

The
[Specops Authentication API](https://specopssoft.com/product/specops-authentication-api/?utm_source=thehackernews&amp;utm_medium=referral&amp;utm_campaign=thehackernews_referral_na&amp;utm_content=article)
allows organizations to build that verification into sensitive business workflows. It uses the authenticators employees are already enrolled with, so there's no new app to roll out and no re-enrollment. The API runs the check, and your workflow decides whether to proceed, reject or escalate. For password resets, it can complete the reset or unlock the account once verification succeeds, and every verification event is logged.

If an employee gets an unexpected call from someone claiming to be from IT, they can ask the caller to verify. The agent authenticates with their own enrolled method, and the employee gets confirmation before sharing information or granting access. The agent can run the same check on the employee, so neither side goes ahead on trust alone.

[Specops Secure Service Desk](https://specopssoft.com/product/secure-service-desk/?utm_source=thehackernews&amp;utm_medium=referral&amp;utm_campaign=thehackernews_referral_na&amp;utm_content=article)
covers the agent's side of the call. Agents verify callers against enrolled MFA, including Duo and Okta, before taking action. You can see how it works with the interactive walkthrough. Employees can also challenge the agent through the Specops:ID app, so verification runs both ways.

## Add Verification Where You Need It

With mutual verification in place, the employee doesn't have to judge whether the request sounds legitimate. They ask IT to verify, and an impersonator without a real agent's enrolled authenticator can't complete the check. The conversation ends there.

If you're interested in seeing how Specops can support your service desk strategy with robust verification,
[book a demo](https://specopssoft.com/contact-us/?utm_source=thehackernews&amp;utm_medium=referral&amp;utm_campaign=thehackernews_referral_na&amp;utm_content=article)
today.

Found this article interesting?
This article is a contributed piece from one of our valued partners.
Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
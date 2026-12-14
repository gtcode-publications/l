---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-14T03:17:22.626742+00:00'
exported_at: '2026-12-14T03:17:24.484817+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/easydns-data-breach-impacts-customer-information
structured_data:
  about: []
  author: ''
  description: easyDNS has disclosed a data breach impacting customers’ AWS keys,
    names, contact details, and email password hashes.
  headline: easyDNS Data Breach Impacts Customer Information
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/easydns-data-breach-impacts-customer-information
  publisher:
    logo: /favicon.ico
    name: GTCode
title: easyDNS Data Breach Impacts Customer Information
updated_at: '2026-12-14T03:17:22.626742+00:00'
url_hash: 7bfef086604689dcf6bb850bceeda413f85b493b
---

**Canadian domain registrar and DNS/web hosting provider easyDNS has disclosed a data breach impacting customer AWS keys and other information.**

The incident occurred on November 25 and was discovered the next day. The attackers accessed an internal monitoring system and later exfiltrated customer database tables and accessed AWS API keys.

In an initial
[alert](https://easydns.com/blog/2026/11/26/urgent-rotate-aws-keys-stored-in-easydns-cp-immediately/)
to approximately 550 easyRoute53 users, the company said the hackers may have accessed AWS keys that customers store in their easyDNS control panel for easyRoute53 integration.

easyDNS temporarily disabled the integration, urging users to rotate their AWS keys immediately.

On November 27, the company
[revealed](https://easydns.com/blog/2026/11/27/easydns-data-breach/)
that the data breach extends beyond AWS keys, and that some customers reported unauthorized use of their BYOKs (Bring Your Own Keys) stored for the easyRoute53 integration.

Customer names, addresses, email addresses, phone/fax numbers, and limited billing data (the last 4 digits of credit cards, expiry details, postal code, and/or billing name, address, and phone number) were also exposed, along with a legacy file containing 6,413 outbound SMTP passwords for inactive accounts.

Advertisement. Scroll to continue reading.

“We have never stored customer credit cards. We use Stripe and PayPal for credit card payments, and recurring billing was handled via Stripe. To be clear: NO credit card numbers were obtained,” easyDNS founder and CEO Mark E. Jeftovic said.

For easyDNS customers with easyMail enabled, email addresses and email password hashes were also exposed. SHA256-hashed passwords for 28,941 easyMail mailboxes were compromised, but they were not salted, exposing them to cracking attempts.

Over the weekend, the company implemented SHA512-CRYPT with unique salts for easyMail passwords.

easyDNS control panel passwords and password hashes, user REST API keys and their Argon2id hashes, DYN tokens (for dynamic DNS) and their salted hashes, and customer account secret question/answer pairs and recovery codes were not exposed. However, easyDNS has triggered control panel password resets.

The company has suspended cryptocurrency payments but says the incident did not affect domain, DNS, email, SSL certificate, web forwarding, or web hosting operations.

**Related:**
[React2Keys Campaign Steals 50,000 Credentials via React2Shell Exploitation](https://www.securityweek.com/react2keys-campaign-steals-50000-credentials-via-react2shell-exploitation/)

**Related:**
[Canadian Government Detects Suspected AI-Assisted Cyberattack, Warns Some Services May Go Offline](https://www.securityweek.com/canadian-government-detects-suspected-ai-assisted-cyberattack-warns-some-services-may-go-offline/)

**Related:**
[Critical WordPress WP Rocket Vulnerability Exploited Days After Patching](https://www.securityweek.com/critical-wordpress-wp-rocket-vulnerability-exploited-days-after-patching/)

**Related:**
[Hackers Exfiltrate Data From Japanese Power Giant JERA](https://www.securityweek.com/hackers-exfiltrate-data-from-japanese-power-giant-jera/)
---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-24T17:39:17.488238+00:00'
exported_at: '2026-12-24T17:39:18.678861+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html
structured_data:
  about: []
  author: ''
  description: 1Password reveals how a fake job interview and stolen GitHub token
    enabled an attacker to bypass code review and steal customer account records.
  headline: 1Password Hack Began With a Fake Job Interview and Led to Customer Account
    Data Theft
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: 1Password Hack Began With a Fake Job Interview and Led to Customer Account
  Data Theft
updated_at: '2026-12-24T17:39:17.488238+00:00'
url_hash: 1cd8a463c6b19422f2f542f4370dfcf193f19d7e
---

An attacker used a stolen developer token to push unreviewed code to one of
**1Password**
's production services and download customer account records before responders rolled the service back, the password manager said in two reports published yesterday.

The company found no evidence that encrypted vaults or the keys that protect them were accessed or downloaded.

The company
[disclosed the theft on November 25](https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html)
and said an employee's corporate GitHub account had been compromised, but not how. The new reports supply the answer, starting with a fake job interview.

The intrusion began on LinkedIn, where a fake recruiter approached one of the company's developers about a backend job at a large European financial technology company and sent a coding exercise. The developer ran it on a personal computer on November 14, and the exercise carried malicious code.

From that computer, "our investigation indicates," the attacker crossed an existing SSH connection to the developer's corporate Linux device and took a GitHub token for the company's internal repositories, the technical report says. The Linux machine was running only part of the required security tooling.

The token was first used on November 17 to list and copy private repositories, two days before any code shipped. Fake coding tests sent by fake recruiters have been used in
[earlier campaigns](https://thehackernews.com/2026/07/north-korea-linked-hackers-hide.html)
against developers, though the company has not attributed this attack to any group.

Merging code at the company required a second person's review. Shipping it did not: tag and release rules were set repository by repository, with gaps, and the deployment pipeline assumed that any release tag pointed to approved code.

On November 19, the attacker tagged their own unreviewed commit as a release, and the pipeline built and deployed it. Five pushes produced three live deployments in 21 minutes, all to one backend service.

The first malicious version went live at 13:46:49 UTC and wrote its first export files one second later, per the timeline in the company's
[technical analysis](https://1password.com/blog/security-incident-technical-analysis-nov-2026)
. The first files were downloaded via the content delivery network at about 13:53, and responders rolled back the service at 14:11, 24 minutes after the code went live.

Revoking the stolen token did not end the intrusion because the attacker had also rewritten workflows on unprotected branches, causing CI runs to log repository secrets.

Those logs exposed three GitHub App private keys with write access to code and releases, which the attacker turned to after the revocation, the report says, trying 11 times in two minutes to unsuspend one of the Apps. No later release reached production, and the last trace of the attacker's activity is dated November 26.

The attacker has not been identified. The company says several traits of the operation, including its speed, its detailed commit messages, and user agents tied to an AI coding tool called
**OpenCode**
, make AI assistance plausible rather than proven.

### What Was Taken, and What Was Not

1Password traced the downloads to rows from two database tables, users and file\_references, in its U.S. hosting environment. Accounts hosted in its Canadian, European, and other regions were not affected, and not every user record was taken.

The user rows held names, email addresses, language settings, account identifiers, and metadata such as permissions and preferences, along with sign-in material: public keys, Secure Remote Password (SRP) parameters, the non-secret format and identifier at the start of a Secret Key, and tokens used in verification emails. The file rows connect item and vault identifiers and carry no file names or contents.

The last-sign-in timestamps in the stolen rows stopped updating in early 2023, although the company's
[November disclosure](https://thehackernews.com/2026/11/1password-hacked-customer-data-and.html)
had listed last sign-in times as among the data taken.

The SRP verifier alone cannot sign someone in or read a vault. SRP proves a user's account password and Secret Key without sending either over the network, and neither is ever stored on the company's servers, per its
[SRP documentation](https://support.1password.com/secure-remote-password/)
.

In its root cause report, the company writes: "We have concluded that encrypted vaults were not taken." The conclusion rests on its review of access logs, the attacker's activity, and the malicious code itself.

Some rows also held tokens from emailed invitation and recovery links. A token alone cannot open an account, the company says, and it has found no evidence of attempts to abuse the flows that use them.

Completing an invitation or recovery also requires a single sign-on login or a code sent to the user's email, and those codes were lengthened in November from six digits to ten letters and numbers.

A review found no tampering with the web app, the client apps, the browser extensions, the command-line tool, the SCIM Bridge, or software updates, staff wrote in
[community responses](https://www.1password.community/announcements-52/update-on-a-security-incident-involving-1password-s-backend-systems-customer-vaults-were-not-affected-and-all-vault-contents-remain-secure-26259/index2.html)
, and no production code-signing or release keys were exposed.

Users do not need to change anything in their accounts under the company's
[November guidance](https://1password.com/blog/update-on-nov-2026-security-incident)
, but should not act on any unexpected invitation or recovery emails; instead, they should open the official app or website directly.

The company finished notifying affected customers on December 1. It has not said how many users or organizations are affected.

CrowdStrike, the security firm engaged to validate the investigation, was still at work as of yesterday's reports. The company said it has found no evidence so far that contradicts its conclusions and will update the report if that changes.

The fixes, set out in the company's
[root-cause report](https://1password.com/blog/security-incident-root-cause-remediation-nov-2026)
, close each gap in turn: inbound remote access to corporate devices, already against company policy, is now blocked by a technical control, and Linux work machines must run the full security stack.

In the pipeline, only approved release automation can create release tags, every change needs pull-request approval, and publishing credentials are now issued per job, tied to reviewed code and a single repository.

For other engineering teams, the gap raises one concrete check: whether every path to production verifies that the exact commit being shipped was reviewed.

Separately, a customer, Mark De Santis, filed a proposed class action against AgileBits Inc., the Toronto company that does business as 1Password, in federal court in Texas on December 2.

The court-stamped
[class action complaint](https://www.hallattorneys.com/dockets/1password/01-complaint.pdf)
, hosted by his lawyers, alleges negligence, pleads his own exposure on information and belief, and gives no count of affected people.

In a separate development, any web page opened while a user's vault was unlocked could pull their saved name, email addresses, and the first and last four digits of stored cards from the 1Password browser extension, the security company Terra showed in
[autofill research](https://www.terra.security/blog/1leak-1password-autofill-leak)
published yesterday. The flaw, called
**1Leak**
, is unrelated to the breach.

A demo page measured the extension's hidden autofill menu as its suggestions filtered, guessing one character at a time with a trick from earlier
[clickjacking research](https://thehackernews.com/2025/08/dom-based-extension-clickjacking.html)
, and the research reports no real-world attacks.

The researchers reported the flaw through a bug bounty program in October, and the company confirmed a page could use the suggestions to infer saved information.

Card digits were fixed on December 1, name matching was removed this week in version 8.12.50.20, and email addresses still leak under default settings, the research says.

An advisory from the company, quoted in the research, says no webpage can access saved information "without interaction with the browser extension's autofill element," which the researchers dispute. The practical fix is to update the extension and turn off the setting that shows emails and usernames in autofill suggestions.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
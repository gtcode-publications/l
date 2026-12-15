---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-15T23:25:10.933477+00:00'
exported_at: '2026-12-15T23:25:12.311947+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/linux-kernel-flaw-targeted-in-llm-assisted-attacks-added-to-cisa-kev
structured_data:
  about: []
  author: ''
  description: CISA has added CVE-2026-52910, a race condition in the Linux kernel
    potentially leading to root code execution, to the KEV catalog.
  headline: Linux Kernel Flaw Targeted in LLM-Assisted Attacks Added to CISA KEV
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/linux-kernel-flaw-targeted-in-llm-assisted-attacks-added-to-cisa-kev
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Linux Kernel Flaw Targeted in LLM-Assisted Attacks Added to CISA KEV
updated_at: '2026-12-15T23:25:10.933477+00:00'
url_hash: e6ae7f1c34488a2574383270f7c94fcd99e2d4e7
---

**The US cybersecurity agency CISA has warned that threat actors have been targeting a Linux kernel vulnerability that could lead to code execution.**

Tracked as
[CVE-2026-52910](https://nvd.nist.gov/vuln/detail/cve-2026-52910)
(CVSS score of 7.8), the flaw is described as a race condition in the kernel’s Berkeley Packet Filter (BPF) reuseport mechanism.

Improper synchronization when a classic BPF (cBPF) program is detached without waiting for the Read-Copy-Update (RCU) grace period (while still being accessed by existing readers) could lead to a use-after-free and memory corruption.

A local attacker could exploit the security defect to cause a denial-of-service (DoS) condition, elevate their privileges, or potentially execute arbitrary code as root.

Security researcher Eulgyu Kim reported the security weakness alongside a working exploit reproducer. The flaw was publicly disclosed in June, and upstream fixes have been released in Linux stable kernel trees.

On Wednesday, CISA added CVE-2026-52910 to its Known Exploited Vulnerabilities (
[KEV](https://www.cisa.gov/known-exploited-vulnerabilities-catalog)
) catalog, urging federal agencies to patch it within three days, as mandated by BOD 26-04.

Advertisement. Scroll to continue reading.

Additionally, CISA said forensic triage is required, meaning that federal agencies need to assess whether their systems or networks have been affected by the observed exploitation.

CISA did not share details on the exploitation, but the NVD entry for CVE-2026-52910 references a December 7 CrowdStrike report describing
[attempts to exploit the flaw](https://www.crowdstrike.com/en-us/blog/crowdstrike-observed-llm-assisted-campaign-against-apereo-cas/)
in October. The attacks targeted Ubuntu 24.04 systems and were part of an LLM-assisted campaign against Apereo CAS deployments. According to CrowdStrike, the attempts likely failed.

While BOD 26-04 only applies to federal agencies, all organizations are advised to review CISA’s KEV list and prioritize patching based on it.

In addition to the Linux kernel flaw, CISA added five other bugs to KEV: CVE-2026-23871 (
[WhatsApp](https://www.securityweek.com/whatsapp-fixes-flaw-uncovered-while-disrupting-scam-campaign/)
), CVE-2026-131530 (
[Cisco Secure Email Gateway](https://www.securityweek.com/cisco-warns-of-another-exploited-secure-email-gateway-vulnerability/)
), CVE-2026-142748 (
[Microsoft .NET Framework](https://www.securityweek.com/microsoft-nemesiis-vulnerability-exploited-within-hours-of-disclosure/)
), and CVE-2026-144435 and CVE-2026-145717 (
[F5 AI Guardrails and Red Team and BIG-IP APM](https://www.securityweek.com/f5-patches-exploited-big-ip-apm-ai-security-vulnerabilities/)
).

**Related:**
[Fortinet Warns of Exploited FortiManager Vulnerability](https://www.securityweek.com/fortinet-warns-of-exploited-fortimanager-vulnerability/)

**Related:**
[Hackers Target Ivanti ITSM a Day After Max-Severity Flaw Comes to Light](https://www.securityweek.com/hackers-target-ivanti-itsm-a-day-after-max-severity-flaw-comes-to-light/)

**Related:**
[Chrome, Firefox Updates Patch 387 Vulnerabilities](https://www.securityweek.com/chrome-firefox-updates-patch-387-vulnerabilities/)

**Related:**
[Microsoft’s December Patches Fix 1,300 Flaws but Not the Exchange Zero-Day](https://www.securityweek.com/microsofts-december-patches-fix-1300-flaws-but-not-the-exchange-zero-day/)
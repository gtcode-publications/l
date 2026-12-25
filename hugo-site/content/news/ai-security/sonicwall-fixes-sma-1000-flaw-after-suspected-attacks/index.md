---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-25T18:24:27.982052+00:00'
exported_at: '2026-12-25T18:24:29.194998+00:00'
feed: https://feeds.feedburner.com/securityweek
language: en
source_url: https://www.securityweek.com/sonicwall-fixes-sma-1000-flaw-after-suspected-attacks
structured_data:
  about: []
  author: ''
  description: SonicWall rolled out fixes for CVE-2026-152654, a potentially exploited
    flaw in SMA 1000 appliances leading to operating system takeover.
  headline: SonicWall Fixes SMA 1000 Flaw After Suspected Attacks
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.securityweek.com/sonicwall-fixes-sma-1000-flaw-after-suspected-attacks
  publisher:
    logo: /favicon.ico
    name: GTCode
title: SonicWall Fixes SMA 1000 Flaw After Suspected Attacks
updated_at: '2026-12-25T18:24:27.982052+00:00'
url_hash: ca18edee90a8230646193cbd71787d84cf85754a
---

**SonicWall on Thursday released emergency fixes for a critical vulnerability in SMA 1000 series appliances that may have been exploited in the wild.**

The flaw affects the management console REST API of appliances running firmware version 12.4.x and could lead to operating system takeover in certain conditions.

Tracked as CVE-2026-152654 (CVSS score of 9.8), the bug is an authentication bypass that allows attackers to access device configurations.

According to SonicWall, a remote, unauthenticated attacker who can reach the management interface could exploit the security weakness to read the appliance configuration and could modify security-relevant settings.

“On appliances where SSH is reachable, the attacker may be able to take control of the underlying operating system,”
[SonicWall warns](https://psirt.global.sonicwall.com/vuln-detail/SNWLID-2026-0024)
.

The vulnerability affects SMA 1000 models 6210, 7210, and 8200v running firmware version 12.4.3-03670 (platform-hotfix) and earlier 12.4.x releases. The 12.5.x firmware branch, SMA 100 series products, and SSL-VPN functionality on SonicWall firewalls are unaffected, the company
[says](https://www.sonicwall.com/support/notices/product-notice-sma-1000-series-12-4-3-firmware-affected-by-vulnerability/kA1VN000002vTyb0AE)
.

Advertisement. Scroll to continue reading.

Patches were included in firmware version 12.4.3-04052 (platform-hotfix). Users are advised to update their appliances as soon as possible, as the security defect might have been exploited in the wild.

“SonicWall has been made aware of suspected exploitation attempts targeting this vulnerability. However, exploitation affecting customer systems remains unconfirmed,” the company warned.

To reduce exposure, SonicWall recommends that users restrict management access (TCP 8443) to trusted administrative networks, ensure the management interface is not exposed to the internet, and restrict SSH access (TCP 22) to specific administrator addresses at the upstream firewall.

Users are also advised to check their devices for potential compromises, especially if the management interface has been exposed to untrusted networks.

They should look for management API requests from suspicious addresses, unexpected configuration exports, modified SSH configurations, suspicious SSH authorized keys, unexpected SSH logins, and new or modified accounts, scheduled tasks, and startup scripts.

SonicWall has credited Vlad Stolyarov of Anthropic for reporting the vulnerability but has not shared further details on the observed exploitation attempts.

**Related:**
[PHP Security Updates Resolve Critical Code Execution Vulnerabilities](https://www.securityweek.com/php-security-updates-resolve-critical-code-execution-vulnerabilities/)

**Related:**
[Microsoft Flags In-the-Wild Exploitation of IIS2Bleed Vulnerability](https://www.securityweek.com/microsoft-flags-in-the-wild-exploitation-of-iis2bleed-vulnerability/)

**Related:**
[Code Execution Flaw in Cisco Firewalls Exploited in Attacks](https://www.securityweek.com/code-execution-flaw-in-cisco-firewalls-exploited-in-attacks/)

**Related:**
[Recently Patched FortiWeb Vulnerability Comes Under Attack](https://www.securityweek.com/recently-patched-fortiweb-vulnerability-comes-under-attack/)
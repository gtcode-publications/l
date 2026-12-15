---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-15T23:41:36.933466+00:00'
exported_at: '2026-12-15T23:41:39.653736+00:00'
feed: https://isc.sans.edu/rssfeed.xml
language: en
source_url: https://isc.sans.edu/diary/rss/33588
structured_data:
  about: []
  author: ''
  description: 'Microsoft Patch Tuesday: December 2026, Author: Johannes Ullrich'
  headline: 'Microsoft Patch Tuesday: December 2026, (Tue, Dec 8th)'
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://isc.sans.edu/diary/rss/33588
  publisher:
    logo: /favicon.ico
    name: GTCode
title: 'Microsoft Patch Tuesday: December 2026, (Tue, Dec 8th)'
updated_at: '2026-12-15T23:41:36.933466+00:00'
url_hash: 7b2ff2109bf270edc99eafb14d34223766d5984d
---

# [Microsoft Patch Tuesday: December 2026](/forums/diary/Microsoft+Patch+Tuesday+December+2026/33588/)

**Published**
: 2026-12-08.
**Last Updated**
: 2026-12-08 22:19:54 UTC

**by**
[Johannes Ullrich](https://isc.sans.edu/handler_list.html#johannes-ullrich)
(Version: 1)

[0 comment(s)](/diary/Microsoft+Patch+Tuesday+December+2026/33588/#comments)

Microsoft today published patches for 1,329 vulnerabilities. Two of these vulnerabilities are already being exploited, and two others have already been made public. 107 of the vulnerabilities are marked as critical. This continues the recent trend of large Patch Tuesday releases exceeding 1,000 vulnerabilities.

### Noteworthy Vulnerabilities

**CVE-2026-145705**
: This "iis2bleed" vulnerability appears to be trivially exploitable to obtain secrets like web.config from IIS. I would patch this one first (this week!).
&lt;https://iis2bleed.com/&gt;

**CVE-2026-145693**
: Microsoft published an advisory regarding this vulnerability this weekend, providing a workaround. This XSS vulnerability requires some user interaction and only affects Outlook Web Access.

**CVE-2026-139934**
: This Azure API Management Elevation of Privilege Vulnerability is already being exploited. The issue was fixed in November, but customers must still rotate affected keys. This is why this is not marked as "no customer action required".

**Microsoft Exchange Server Remote Code Execution Vulnerabilities**
: Several critical vulnerabilities affect Microsoft Exchange Server. These are patched in addition to the spoofing vulnerability that is already being exploited.

**various Microsoft Office Vulnerabilities**
: A large number of vulnerabilities, critical and important, affect Microsoft Office products.

**Hyper-V**
: Another focus of this update is Hyper-V, with around 30 different vulnerabilities being addressed, many of them critical. /p&gt;

But the main feature is not the criticality of the vulnerabilities or the two already-exploited vulnerabilities, but the sheer number. Do not attempt to treat them individually. Spend time patching, not discussing what may or may not need patching.

| Description | | | | | | | |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CVE | Disclosed | Exploited | Exploitability (old versions) | current version | Severity | CVSS Base (AVG) | CVSS Temporal (AVG) |
| .NET Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-128145](/vuln.html?cve=2026-128145) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133285](/vuln.html?cve=2026-133285) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133286](/vuln.html?cve=2026-133286) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-136570](/vuln.html?cve=2026-136570) | No | No | - | - | Important | 7.5 | 6.5 |
| .NET Framework Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-142748](/vuln.html?cve=2026-142748) | No | No | - | - | Critical | 9.8 | 8.5 |
| .NET Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-133287](/vuln.html?cve=2026-133287) | No | No | - | - | Important | 5.9 | 5.2 |
| .NET Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-133293](/vuln.html?cve=2026-133293) | No | No | - | - | Important | 8.1 | 7.1 |
| .NET Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-133284](/vuln.html?cve=2026-133284) | No | No | - | - | Important | 7.4 | 6.4 |
| [CVE-2026-133301](/vuln.html?cve=2026-133301) | No | No | - | - | Important | 5.9 | 5.2 |
| .NET Spoofing Vulnerability | | | | | | | |
| [CVE-2026-118738](/vuln.html?cve=2026-118738) | No | No | - | - | Important |  |  |
| ASP.NET Core Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-133288](/vuln.html?cve=2026-133288) | No | No | - | - | Important | 5.9 | 5.2 |
| [CVE-2026-133289](/vuln.html?cve=2026-133289) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133291](/vuln.html?cve=2026-133291) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-133292](/vuln.html?cve=2026-133292) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133295](/vuln.html?cve=2026-133295) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-133296](/vuln.html?cve=2026-133296) | No | No | - | - | Important | 3.7 | 3.2 |
| [CVE-2026-133298](/vuln.html?cve=2026-133298) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133299](/vuln.html?cve=2026-133299) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-133302](/vuln.html?cve=2026-133302) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-136568](/vuln.html?cve=2026-136568) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-136572](/vuln.html?cve=2026-136572) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-136580](/vuln.html?cve=2026-136580) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-136581](/vuln.html?cve=2026-136581) | No | No | - | - | Important | 6.5 | 5.7 |
| ASP.NET Core Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-133290](/vuln.html?cve=2026-133290) | No | No | - | - | Important | 7.5 | 6.5 |
| ASP.NET Core Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-133297](/vuln.html?cve=2026-133297) | No | No | - | - | Important | 5.9 | 5.2 |
| Active Directory Domain Services Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-142726](/vuln.html?cve=2026-142726) | No | No | - | - | Important | 7.0 | 6.1 |
| Application Information Services Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122898](/vuln.html?cve=2026-122898) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125502](/vuln.html?cve=2026-125502) | No | No | - | - | Important | 7.8 | 6.8 |
| Application Virtualization Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122894](/vuln.html?cve=2026-122894) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122953](/vuln.html?cve=2026-122953) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-124111](/vuln.html?cve=2026-124111) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-124117](/vuln.html?cve=2026-124117) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-124128](/vuln.html?cve=2026-124128) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142674](/vuln.html?cve=2026-142674) | No | No | - | - | Important | 7.0 | 6.1 |
| Azure API Management Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-139934](/vuln.html?cve=2026-139934) | No | Yes | - | - | Critical | 9.8 | 9.1 |
| Azure Arc SQL Server Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-126521](/vuln.html?cve=2026-126521) | No | No | - | - | Important | 7.8 | 7.0 |
| Azure CLI Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125590](/vuln.html?cve=2026-125590) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-126522](/vuln.html?cve=2026-126522) | No | No | - | - | Important | 7.8 | 6.8 |
| Azure Center for SAP Solutions Remote Code Execution Vulnerability   (no customer action required) | | | | | | | |
| [CVE-2026-133300](/vuln.html?cve=2026-133300) | No | No | - | - | Critical | 10.0 | 8.7 |
| Azure CycleCloud Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-121666](/vuln.html?cve=2026-121666) | No | No | - | - | Important | 8.1 | 7.1 |
| Azure CycleCloud Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-120781](/vuln.html?cve=2026-120781) | No | No | - | - | Important | 6.5 | 5.7 |
| Azure DevOps Server Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-130223](/vuln.html?cve=2026-130223) | No | No | - | - | Important | 8.8 | 7.7 |
| Azure Functions Spoofing Vulnerability | | | | | | | |
| [CVE-2026-124112](/vuln.html?cve=2026-124112) | No | No | - | - | Important | 5.9 | 5.2 |
| Azure SQL Database Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-134120](/vuln.html?cve=2026-134120) | No | No | - | - | Important | 5.3 | 4.6 |
| Azure SQL Database Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-134111](/vuln.html?cve=2026-134111) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-134119](/vuln.html?cve=2026-134119) | No | No | - | - | Important | 6.5 | 5.7 |
| Azure SQL Managed Instance Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-134082](/vuln.html?cve=2026-134082) | No | No | - | - | Important | 4.9 | 4.3 |
| Azure Storage Library Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-125462](/vuln.html?cve=2026-125462) | No | No | - | - | Important | 5.9 | 5.2 |
| BranchCache Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-128311](/vuln.html?cve=2026-128311) | No | No | - | - | Important | 7.8 | 6.8 |
| Client Server Run-Time Subsystem (CSRSS) Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122550](/vuln.html?cve=2026-122550) | No | No | - | - | Important | 5.5 | 4.8 |
| Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125587](/vuln.html?cve=2026-125587) | No | No | - | - | Important | 7.0 | 6.1 |
| Console Window Host Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122539](/vuln.html?cve=2026-122539) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-122632](/vuln.html?cve=2026-122632) | No | No | - | - | Important | 8.2 | 7.1 |
| [CVE-2026-129193](/vuln.html?cve=2026-129193) | No | No | - | - | Important | 8.8 | 7.7 |
| Console Window Host Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-124143](/vuln.html?cve=2026-124143) | No | No | - | - | Important | 5.5 | 4.8 |
| Content Delivery Manager Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-145703](/vuln.html?cve=2026-145703) | No | No | - | - | Important | 7.8 | 6.8 |
| Credential Security Support Provider Protocol (CredSSP) Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122622](/vuln.html?cve=2026-122622) | No | No | - | - | Important | 7.5 | 6.5 |
| Desktop Window Manager Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125530](/vuln.html?cve=2026-125530) | No | No | - | - | Important | 7.0 | 6.1 |
| DirectX Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-142731](/vuln.html?cve=2026-142731) | No | No | - | - | Critical | 7.5 | 6.5 |
| GitHub Copilot Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-132567](/vuln.html?cve=2026-132567) | No | No | - | - | Important | 7.8 | 6.8 |
| HTTP.sys Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-122507](/vuln.html?cve=2026-122507) | No | No | - | - | Important | 5.9 | 5.2 |
| HTTP.sys Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122658](/vuln.html?cve=2026-122658) | No | No | - | - | Important | 4.7 | 4.1 |
| [CVE-2026-122904](/vuln.html?cve=2026-122904) | No | No | - | - | Important | 4.7 | 4.1 |
| [CVE-2026-124161](/vuln.html?cve=2026-124161) | No | No | - | - | Important | 4.7 | 4.1 |
| [CVE-2026-125537](/vuln.html?cve=2026-125537) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-145705](/vuln.html?cve=2026-145705) | No | No | - | - | Important | 7.5 | 6.5 |
| Internet Explorer Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-127993](/vuln.html?cve=2026-127993) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-145318](/vuln.html?cve=2026-145318) | No | No | - | - | Important | 7.8 | 6.8 |
| Internet Explorer Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122597](/vuln.html?cve=2026-122597) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-122600](/vuln.html?cve=2026-122600) | No | No | - | - | Important | 8.8 | 7.7 |
| Line Printer Daemon Service (LPD) Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-129192](/vuln.html?cve=2026-129192) | No | No | - | - | Critical | 8.1 | 7.1 |
| M365 Copilot Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-131669](/vuln.html?cve=2026-131669) | No | No | - | - | Important | 7.8 | 6.8 |
| Microsoft ActiveX Installer Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122713](/vuln.html?cve=2026-122713) | No | No | - | - | Important | 7.0 | 6.1 |
| Microsoft Authentication Library (MSAL) for Node.js Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-137219](/vuln.html?cve=2026-137219) | No | No | - | - | Important | 5.9 | 5.2 |
| Microsoft Authenticator Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-130243](/vuln.html?cve=2026-130243) | No | No | - | - | Important | 6.3 | 5.5 |
| Microsoft Azure Kubernetes Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-136558](/vuln.html?cve=2026-136558) | No | No | - | - | Important | 9.9 | 8.9 |
| Microsoft Bluetooth Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122497](/vuln.html?cve=2026-122497) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122855](/vuln.html?cve=2026-122855) | No | No | - | - | Important | 7.0 | 6.1 |
| Microsoft Color Management Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125478](/vuln.html?cve=2026-125478) | No | No | - | - | Important | 7.8 | 6.8 |
| Microsoft Copilot Elevation of Privilege Vulnerability   (no customer action required) | | | | | | | |
| [CVE-2026-118743](/vuln.html?cve=2026-118743) | No | No | - | - | Critical | 9.6 | 8.3 |
| Microsoft Cryptographic Services Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-142714](/vuln.html?cve=2026-142714) | No | No | - | - | Important | 7.0 | 6.1 |
| Microsoft Defender Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-135332](/vuln.html?cve=2026-135332) | No | No | - | - | Critical | 9.8 | 8.5 |
| Microsoft Defender for Identity Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-125568](/vuln.html?cve=2026-125568) | No | No | - | - | Important | 8.6 | 7.7 |
| Microsoft Dynamics 365 On-Premises Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122195](/vuln.html?cve=2026-122195) | No | No | - | - | Important | 7.2 | 6.3 |
| [CVE-2026-134143](/vuln.html?cve=2026-134143) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134144](/vuln.html?cve=2026-134144) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft Entra Connect Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-20961](/vuln.html?cve=2026-20961) | Yes | No | - | - | Important | 7.2 | 6.3 |
| Microsoft Excel Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-145706](/vuln.html?cve=2026-145706) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft Exchange Online Remote Code Execution Vulnerability   (no customer action required) | | | | | | | |
| [CVE-2026-128173](/vuln.html?cve=2026-128173) | No | No | - | - | Critical | 9.8 | 8.5 |
| [CVE-2026-131664](/vuln.html?cve=2026-131664) | No | No | - | - | Critical | 9.8 | 8.5 |
| Microsoft Exchange Server Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-132577](/vuln.html?cve=2026-132577) | No | No | - | - | Important | 7.5 | 6.5 |
| Microsoft Exchange Server Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-118155](/vuln.html?cve=2026-118155) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-132570](/vuln.html?cve=2026-132570) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-132576](/vuln.html?cve=2026-132576) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-139917](/vuln.html?cve=2026-139917) | No | No | - | - | Important | 7.4 | 6.4 |
| [CVE-2026-139921](/vuln.html?cve=2026-139921) | No | No | - | - | Important | 5.4 | 4.7 |
| Microsoft Exchange Server Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-132571](/vuln.html?cve=2026-132571) | No | No | - | - | Important | 5.9 | 5.2 |
| Microsoft Exchange Server Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-118158](/vuln.html?cve=2026-118158) | No | No | - | - | Critical | 9.8 | 8.5 |
| [CVE-2026-132569](/vuln.html?cve=2026-132569) | No | No | - | - | Critical | 8.1 | 7.1 |
| [CVE-2026-132572](/vuln.html?cve=2026-132572) | No | No | - | - | Critical | 8.1 | 7.1 |
| [CVE-2026-132575](/vuln.html?cve=2026-132575) | No | No | - | - | Critical | 9.8 | 8.5 |
| Microsoft Exchange Server Spoofing Vulnerability | | | | | | | |
| [CVE-2026-132573](/vuln.html?cve=2026-132573) | No | No | - | - | Important | 9.3 | 8.1 |
| [CVE-2026-132578](/vuln.html?cve=2026-132578) | No | No | - | - | Important | 7.4 | 6.4 |
| [CVE-2026-145693](/vuln.html?cve=2026-145693) | No | Yes | - | - | Critical | 9.3 | 8.6 |
| Microsoft Failover Cluster Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-142712](/vuln.html?cve=2026-142712) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-142713](/vuln.html?cve=2026-142713) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft Graphics Component Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122478](/vuln.html?cve=2026-122478) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122517](/vuln.html?cve=2026-122517) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122549](/vuln.html?cve=2026-122549) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122555](/vuln.html?cve=2026-122555) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122645](/vuln.html?cve=2026-122645) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122722](/vuln.html?cve=2026-122722) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122839](/vuln.html?cve=2026-122839) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-96170](/vuln.html?cve=2026-96170) | No | No | - | - | Important | 7.0 | 6.1 |
| Microsoft Graphics Component Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122488](/vuln.html?cve=2026-122488) | No | No | - | - | Important | 5.5 | 4.8 |
| Microsoft Graphics Component Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122492](/vuln.html?cve=2026-122492) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-126516](/vuln.html?cve=2026-126516) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-128283](/vuln.html?cve=2026-128283) | No | No | - | - | Critical | 8.8 | 7.7 |
| [CVE-2026-141575](/vuln.html?cve=2026-141575) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-141576](/vuln.html?cve=2026-141576) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-141577](/vuln.html?cve=2026-141577) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-141578](/vuln.html?cve=2026-141578) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-141579](/vuln.html?cve=2026-141579) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-141580](/vuln.html?cve=2026-141580) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-141584](/vuln.html?cve=2026-141584) | No | No | - | - | Important | 7.0 | 6.1 |
| Microsoft Identity Manager (MIM) Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-44816](/vuln.html?cve=2026-44816) | No | No | - | - | Important | 9.9 | 8.6 |
| [CVE-2026-45590](/vuln.html?cve=2026-45590) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-96240](/vuln.html?cve=2026-96240) | No | No | - | - | Important | 9.9 | 8.9 |
| Microsoft Identity manager (MIM) Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-45477](/vuln.html?cve=2026-45477) | No | No | - | - | Critical | 7.2 | 6.3 |
| [CVE-2026-45493](/vuln.html?cve=2026-45493) | No | No | - | - | Important | 9.9 | 8.6 |
| Microsoft Internet Information Services Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-128254](/vuln.html?cve=2026-128254) | No | No | - | - | Important | 7.2 | 6.3 |
| Microsoft Internet Messaging API Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125486](/vuln.html?cve=2026-125486) | No | No | - | - | Important | 7.8 | 6.8 |
| Microsoft Intune Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-145700](/vuln.html?cve=2026-145700) | No | No | - | - | Critical | 9.8 | 8.5 |
| Microsoft Local Security Authority (LSA) Server Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-134150](/vuln.html?cve=2026-134150) | No | No | - | - | Important | 6.6 | 5.8 |
| Microsoft Management Infrastructure Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-139915](/vuln.html?cve=2026-139915) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft Office Access Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-130212](/vuln.html?cve=2026-130212) | No | No | - | - | Important | 6.5 | 5.7 |
| Microsoft Office Access Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-130120](/vuln.html?cve=2026-130120) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130128](/vuln.html?cve=2026-130128) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130130](/vuln.html?cve=2026-130130) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft Office Click-To-Run Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-134098](/vuln.html?cve=2026-134098) | No | No | - | - | Important | 7.8 | 6.8 |
| Microsoft Office Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122553](/vuln.html?cve=2026-122553) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-141570](/vuln.html?cve=2026-141570) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-141574](/vuln.html?cve=2026-141574) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-141651](/vuln.html?cve=2026-141651) | No | No | - | - | Important | 7.8 | 6.8 |
| Microsoft Office Excel Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122637](/vuln.html?cve=2026-122637) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-122753](/vuln.html?cve=2026-122753) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-122960](/vuln.html?cve=2026-122960) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-125150](/vuln.html?cve=2026-125150) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-126513](/vuln.html?cve=2026-126513) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-128158](/vuln.html?cve=2026-128158) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-129211](/vuln.html?cve=2026-129211) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-130099](/vuln.html?cve=2026-130099) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130115](/vuln.html?cve=2026-130115) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130118](/vuln.html?cve=2026-130118) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130126](/vuln.html?cve=2026-130126) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130138](/vuln.html?cve=2026-130138) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-130144](/vuln.html?cve=2026-130144) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130190](/vuln.html?cve=2026-130190) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130211](/vuln.html?cve=2026-130211) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130226](/vuln.html?cve=2026-130226) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130247](/vuln.html?cve=2026-130247) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130264](/vuln.html?cve=2026-130264) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-130276](/vuln.html?cve=2026-130276) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130283](/vuln.html?cve=2026-130283) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130292](/vuln.html?cve=2026-130292) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130296](/vuln.html?cve=2026-130296) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-133374](/vuln.html?cve=2026-133374) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-135334](/vuln.html?cve=2026-135334) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-135335](/vuln.html?cve=2026-135335) | No | No | - | - | Important | 6.5 | 5.7 |
| Microsoft Office Excel Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122599](/vuln.html?cve=2026-122599) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-122613](/vuln.html?cve=2026-122613) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-122618](/vuln.html?cve=2026-122618) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-122940](/vuln.html?cve=2026-122940) | No | No | - | - | Critical | 8.8 | 7.7 |
| [CVE-2026-124139](/vuln.html?cve=2026-124139) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-124208](/vuln.html?cve=2026-124208) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-125153](/vuln.html?cve=2026-125153) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-125156](/vuln.html?cve=2026-125156) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-125555](/vuln.html?cve=2026-125555) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-129208](/vuln.html?cve=2026-129208) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-129209](/vuln.html?cve=2026-129209) | No | No | - | - | Critical | 8.8 | 7.7 |
| [CVE-2026-129210](/vuln.html?cve=2026-129210) | No | No | - | - | Critical | 8.8 | 7.7 |
| [CVE-2026-129212](/vuln.html?cve=2026-129212) | No | No | - | - | Critical | 8.8 | 7.7 |
| [CVE-2026-129214](/vuln.html?cve=2026-129214) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-129216](/vuln.html?cve=2026-129216) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130096](/vuln.html?cve=2026-130096) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130102](/vuln.html?cve=2026-130102) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130116](/vuln.html?cve=2026-130116) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130119](/vuln.html?cve=2026-130119) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130122](/vuln.html?cve=2026-130122) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130123](/vuln.html?cve=2026-130123) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130124](/vuln.html?cve=2026-130124) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130125](/vuln.html?cve=2026-130125) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130129](/vuln.html?cve=2026-130129) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130137](/vuln.html?cve=2026-130137) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130146](/vuln.html?cve=2026-130146) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-130181](/vuln.html?cve=2026-130181) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130183](/vuln.html?cve=2026-130183) | No | No | - | - | Critical | 8.8 | 7.7 |
| [CVE-2026-130185](/vuln.html?cve=2026-130185) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130186](/vuln.html?cve=2026-130186) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130187](/vuln.html?cve=2026-130187) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130188](/vuln.html?cve=2026-130188) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130193](/vuln.html?cve=2026-130193) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130194](/vuln.html?cve=2026-130194) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130198](/vuln.html?cve=2026-130198) | No | No | - | - | Critical | 8.8 | 7.7 |
| [CVE-2026-130204](/vuln.html?cve=2026-130204) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130205](/vuln.html?cve=2026-130205) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130209](/vuln.html?cve=2026-130209) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130210](/vuln.html?cve=2026-130210) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-130213](/vuln.html?cve=2026-130213) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130214](/vuln.html?cve=2026-130214) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130215](/vuln.html?cve=2026-130215) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130216](/vuln.html?cve=2026-130216) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130217](/vuln.html?cve=2026-130217) | No | No | - | - | Critical | 7.8 | 6.8 |
| [CVE-2026-130219](/vuln.html?cve=2026-130219) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130220](/vuln.html?cve=2026-130220) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130224](/vuln.html?cve=2026-130224) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-130229](/vuln.html?cve=2026-130229) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130230](/vuln.html?cve=2026-130230) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130231](/vuln.html?cve=2026-130231) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-130239](/vuln.html?cve=2026-130239) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130241](/vuln.html?cve=2026-130241) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-130248](/vuln.html?cve=2026-130248) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130249](/vuln.html?cve=2026-130249) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130251](/vuln.html?cve=2026-130251) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130254](/vuln.html?cve=2026-130254) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130255](/vuln.html?cve=2026-130255) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130256](/vuln.html?cve=2026-130256) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130258](/vuln.html?cve=2026-130258) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130259](/vuln.html?cve=2026-130259) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130260](/vuln.html?cve=2026-130260) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130261](/vuln.html?cve=2026-130261) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130262](/vuln.html?cve=2026-130262) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130265](/vuln.html?cve=2026-130265) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130266](/vuln.html?cve=2026-130266) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130267](/vuln.html?cve=2026-130267) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130268](/vuln.html?cve=2026-130268) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130269](/vuln.html?cve=2026-130269) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130270](/vuln.html?cve=2026-130270) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130272](/vuln.html?cve=2026-130272) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130275](/vuln.html?cve=2026-130275) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130277](/vuln.html?cve=2026-130277) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130278](/vuln.html?cve=2026-130278) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130280](/vuln.html?cve=2026-130280) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130281](/vuln.html?cve=2026-130281) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130284](/vuln.html?cve=2026-130284) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130285](/vuln.html?cve=2026-130285) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130287](/vuln.html?cve=2026-130287) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130289](/vuln.html?cve=2026-130289) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130291](/vuln.html?cve=2026-130291) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130314](/vuln.html?cve=2026-130314) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-131661](/vuln.html?cve=2026-131661) | No | No | - | - | Important | 8.8 | 8.8 |
| [CVE-2026-131662](/vuln.html?cve=2026-131662) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-133375](/vuln.html?cve=2026-133375) | No | No | - | - | Critical | 8.8 | 7.7 |
| [CVE-2026-135336](/vuln.html?cve=2026-135336) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-135344](/vuln.html?cve=2026-135344) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141582](/vuln.html?cve=2026-141582) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141586](/vuln.html?cve=2026-141586) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141660](/vuln.html?cve=2026-141660) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft Office Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-130242](/vuln.html?cve=2026-130242) | No | No | - | - | Important | 6.5 | 5.7 |
| Microsoft Office OneNote Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-130104](/vuln.html?cve=2026-130104) | No | No | - | - | Important | 7.5 | 6.5 |
| Microsoft Office Outlook Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-141654](/vuln.html?cve=2026-141654) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-141658](/vuln.html?cve=2026-141658) | No | No | - | - | Important | 6.5 | 5.7 |
| Microsoft Office Outlook Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-130273](/vuln.html?cve=2026-130273) | No | No | - | - | Critical | 8.1 | 7.1 |
| [CVE-2026-135342](/vuln.html?cve=2026-135342) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-141581](/vuln.html?cve=2026-141581) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141583](/vuln.html?cve=2026-141583) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-141650](/vuln.html?cve=2026-141650) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141652](/vuln.html?cve=2026-141652) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141653](/vuln.html?cve=2026-141653) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141655](/vuln.html?cve=2026-141655) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-141656](/vuln.html?cve=2026-141656) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141657](/vuln.html?cve=2026-141657) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft Office Outlook Spoofing Vulnerability | | | | | | | |
| [CVE-2026-130100](/vuln.html?cve=2026-130100) | No | No | - | - | Important | 7.5 | 6.5 |
| Microsoft Office PowerPoint Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-130109](/vuln.html?cve=2026-130109) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130133](/vuln.html?cve=2026-130133) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130228](/vuln.html?cve=2026-130228) | No | No | - | - | Critical | 8.8 | 7.7 |
| [CVE-2026-130237](/vuln.html?cve=2026-130237) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-135338](/vuln.html?cve=2026-135338) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141659](/vuln.html?cve=2026-141659) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141662](/vuln.html?cve=2026-141662) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141665](/vuln.html?cve=2026-141665) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft Office Project Server Spoofing Vulnerability | | | | | | | |
| [CVE-2026-141573](/vuln.html?cve=2026-141573) | No | No | - | - | Important | 2.4 | 2.1 |
| Microsoft Office Publisher Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-131660](/vuln.html?cve=2026-131660) | No | No | - | - | Important | 7.8 | 6.8 |
| Microsoft Office Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-130112](/vuln.html?cve=2026-130112) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130135](/vuln.html?cve=2026-130135) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130140](/vuln.html?cve=2026-130140) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130250](/vuln.html?cve=2026-130250) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130288](/vuln.html?cve=2026-130288) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130293](/vuln.html?cve=2026-130293) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-133373](/vuln.html?cve=2026-133373) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141672](/vuln.html?cve=2026-141672) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft Office SharePoint Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122905](/vuln.html?cve=2026-122905) | No | No | - | - | Important | 7.1 | 6.2 |
| [CVE-2026-129204](/vuln.html?cve=2026-129204) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-129206](/vuln.html?cve=2026-129206) | No | No | - | - | Important | 5.4 | 4.7 |
| [CVE-2026-130195](/vuln.html?cve=2026-130195) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130197](/vuln.html?cve=2026-130197) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130199](/vuln.html?cve=2026-130199) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130200](/vuln.html?cve=2026-130200) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-130294](/vuln.html?cve=2026-130294) | No | No | - | - | Important | 4.3 | 3.8 |
| [CVE-2026-135333](/vuln.html?cve=2026-135333) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-141572](/vuln.html?cve=2026-141572) | No | No | - | - | Important | 8.1 | 7.1 |
| Microsoft Office SharePoint Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-125158](/vuln.html?cve=2026-125158) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-126524](/vuln.html?cve=2026-126524) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-126527](/vuln.html?cve=2026-126527) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130139](/vuln.html?cve=2026-130139) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130180](/vuln.html?cve=2026-130180) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130192](/vuln.html?cve=2026-130192) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130221](/vuln.html?cve=2026-130221) | No | No | - | - | Important | 4.3 | 3.8 |
| [CVE-2026-135337](/vuln.html?cve=2026-135337) | No | No | - | - | Important | 4.9 | 4.3 |
| Microsoft Office SharePoint Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122981](/vuln.html?cve=2026-122981) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-124101](/vuln.html?cve=2026-124101) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-124232](/vuln.html?cve=2026-124232) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-125133](/vuln.html?cve=2026-125133) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-125575](/vuln.html?cve=2026-125575) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-126528](/vuln.html?cve=2026-126528) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-129203](/vuln.html?cve=2026-129203) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130132](/vuln.html?cve=2026-130132) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-130147](/vuln.html?cve=2026-130147) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130196](/vuln.html?cve=2026-130196) | No | No | - | - | Critical | 9.8 | 8.5 |
| [CVE-2026-130203](/vuln.html?cve=2026-130203) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-133372](/vuln.html?cve=2026-133372) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-136561](/vuln.html?cve=2026-136561) | No | No | - | - | Critical | 9.8 | 8.5 |
| [CVE-2026-136562](/vuln.html?cve=2026-136562) | No | No | - | - | Critical | 9.8 | 8.5 |
| [CVE-2026-141571](/vuln.html?cve=2026-141571) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft Office SharePoint Spoofing Vulnerability | | | | | | | |
| [CVE-2026-122562](/vuln.html?cve=2026-122562) | No | No | - | - | Important | 3.5 | 3.1 |
| [CVE-2026-122617](/vuln.html?cve=2026-122617) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-126523](/vuln.html?cve=2026-126523) | No | No | - | - | Important | 2.4 | 2.1 |
| [CVE-2026-129201](/vuln.html?cve=2026-129201) | No | No | - | - | Important | 5.4 | 4.7 |
| [CVE-2026-129202](/vuln.html?cve=2026-129202) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-130141](/vuln.html?cve=2026-130141) | No | No | - | - | Important | 7.3 | 6.4 |
| [CVE-2026-130184](/vuln.html?cve=2026-130184) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130191](/vuln.html?cve=2026-130191) | No | No | - | - | Important | 7.3 | 6.4 |
| [CVE-2026-130201](/vuln.html?cve=2026-130201) | No | No | - | - | Important | 7.3 | 6.4 |
| [CVE-2026-130295](/vuln.html?cve=2026-130295) | No | No | - | - | Important | 4.6 | 4.0 |
| Microsoft Office Spoofing Vulnerability | | | | | | | |
| [CVE-2026-64918](/vuln.html?cve=2026-64918) | No | No | - | - | Important | 6.5 | 5.7 |
| Microsoft Office Visio Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-130218](/vuln.html?cve=2026-130218) | No | No | - | - | Important | 7.5 | 6.5 |
| Microsoft Office Visio Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122804](/vuln.html?cve=2026-122804) | No | No | - | - | Critical | 7.8 | 6.8 |
| [CVE-2026-129213](/vuln.html?cve=2026-129213) | No | No | - | - | Critical | 8.1 | 7.1 |
| [CVE-2026-130095](/vuln.html?cve=2026-130095) | No | No | - | - | Critical | 9.8 | 8.5 |
| [CVE-2026-130098](/vuln.html?cve=2026-130098) | No | No | - | - | Critical | 9.8 | 8.5 |
| [CVE-2026-130134](/vuln.html?cve=2026-130134) | No | No | - | - | Critical | 9.8 | 8.5 |
| [CVE-2026-141661](/vuln.html?cve=2026-141661) | No | No | - | - | Critical | 8.8 | 7.7 |
| Microsoft Office Word Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-129215](/vuln.html?cve=2026-129215) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130111](/vuln.html?cve=2026-130111) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130114](/vuln.html?cve=2026-130114) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130131](/vuln.html?cve=2026-130131) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130182](/vuln.html?cve=2026-130182) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130208](/vuln.html?cve=2026-130208) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-130282](/vuln.html?cve=2026-130282) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-135339](/vuln.html?cve=2026-135339) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-135340](/vuln.html?cve=2026-135340) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-135341](/vuln.html?cve=2026-135341) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-135343](/vuln.html?cve=2026-135343) | No | No | - | - | Important | 6.5 | 5.7 |
| Microsoft Office Word Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122945](/vuln.html?cve=2026-122945) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-129191](/vuln.html?cve=2026-129191) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-129205](/vuln.html?cve=2026-129205) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-129207](/vuln.html?cve=2026-129207) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130097](/vuln.html?cve=2026-130097) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130101](/vuln.html?cve=2026-130101) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130103](/vuln.html?cve=2026-130103) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130105](/vuln.html?cve=2026-130105) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130106](/vuln.html?cve=2026-130106) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130107](/vuln.html?cve=2026-130107) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130108](/vuln.html?cve=2026-130108) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130110](/vuln.html?cve=2026-130110) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130113](/vuln.html?cve=2026-130113) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130117](/vuln.html?cve=2026-130117) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130127](/vuln.html?cve=2026-130127) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130136](/vuln.html?cve=2026-130136) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130142](/vuln.html?cve=2026-130142) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130145](/vuln.html?cve=2026-130145) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130189](/vuln.html?cve=2026-130189) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130202](/vuln.html?cve=2026-130202) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130207](/vuln.html?cve=2026-130207) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130222](/vuln.html?cve=2026-130222) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130225](/vuln.html?cve=2026-130225) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130227](/vuln.html?cve=2026-130227) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130232](/vuln.html?cve=2026-130232) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130238](/vuln.html?cve=2026-130238) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130240](/vuln.html?cve=2026-130240) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130244](/vuln.html?cve=2026-130244) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130245](/vuln.html?cve=2026-130245) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130246](/vuln.html?cve=2026-130246) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130252](/vuln.html?cve=2026-130252) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130253](/vuln.html?cve=2026-130253) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130257](/vuln.html?cve=2026-130257) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130271](/vuln.html?cve=2026-130271) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130274](/vuln.html?cve=2026-130274) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-130279](/vuln.html?cve=2026-130279) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130286](/vuln.html?cve=2026-130286) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-130316](/vuln.html?cve=2026-130316) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-131659](/vuln.html?cve=2026-131659) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-141649](/vuln.html?cve=2026-141649) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141664](/vuln.html?cve=2026-141664) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft OneDrive Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125524](/vuln.html?cve=2026-125524) | No | No | - | - | Important | 7.8 | 6.8 |
| Microsoft OpenSSH for Windows Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125570](/vuln.html?cve=2026-125570) | No | No | - | - | Important | 9.8 | 8.5 |
| Microsoft PowerPoint Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-130143](/vuln.html?cve=2026-130143) | No | No | - | - | Critical | 7.5 | 6.5 |
| Microsoft PowerShell Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-141674](/vuln.html?cve=2026-141674) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-142657](/vuln.html?cve=2026-142657) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft Project Server Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-84002](/vuln.html?cve=2026-84002) | No | No | - | - | Important | 8.1 | 7.1 |
| Microsoft QUIC Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-145708](/vuln.html?cve=2026-145708) | No | No | - | - | Important | 5.9 | 5.2 |
| Microsoft QUIC Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-135352](/vuln.html?cve=2026-135352) | No | No | - | - | Critical | 9.8 | 8.5 |
| [CVE-2026-139922](/vuln.html?cve=2026-139922) | No | No | - | - | Critical | 8.1 | 7.1 |
| Microsoft QUIC Spoofing Vulnerability | | | | | | | |
| [CVE-2026-122185](/vuln.html?cve=2026-122185) | No | No | - | - | Important |  |  |
| [CVE-2026-122187](/vuln.html?cve=2026-122187) | No | No | - | - | Important | 7.4 | 6.4 |
| Microsoft SQL Server Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-124244](/vuln.html?cve=2026-124244) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-58648](/vuln.html?cve=2026-58648) | No | No | - | - | Important | 6.5 | 5.7 |
| Microsoft SQL Server Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124236](/vuln.html?cve=2026-124236) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-124237](/vuln.html?cve=2026-124237) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-124238](/vuln.html?cve=2026-124238) | No | No | - | - | Important | 7.2 | 6.3 |
| [CVE-2026-124241](/vuln.html?cve=2026-124241) | No | No | - | - | Important | 7.1 | 6.2 |
| [CVE-2026-124242](/vuln.html?cve=2026-124242) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-124246](/vuln.html?cve=2026-124246) | No | No | - | - | Important | 7.1 | 6.2 |
| [CVE-2026-124247](/vuln.html?cve=2026-124247) | No | No | - | - | Important | 7.2 | 6.3 |
| [CVE-2026-66823](/vuln.html?cve=2026-66823) | No | No | - | - | Important | 6.6 | 5.8 |
| Microsoft SQL Server Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-124235](/vuln.html?cve=2026-124235) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-124239](/vuln.html?cve=2026-124239) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-124245](/vuln.html?cve=2026-124245) | No | No | - | - | Important | 4.9 | 4.3 |
| [CVE-2026-134072](/vuln.html?cve=2026-134072) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-134108](/vuln.html?cve=2026-134108) | No | No | - | - | Important | 7.7 | 6.7 |
| [CVE-2026-142757](/vuln.html?cve=2026-142757) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-144355](/vuln.html?cve=2026-144355) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-144356](/vuln.html?cve=2026-144356) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-144358](/vuln.html?cve=2026-144358) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-67649](/vuln.html?cve=2026-67649) | No | No | - | - | Important | 4.9 | 4.3 |
| Microsoft SQL Server Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-124234](/vuln.html?cve=2026-124234) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-124240](/vuln.html?cve=2026-124240) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134103](/vuln.html?cve=2026-134103) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134113](/vuln.html?cve=2026-134113) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-67634](/vuln.html?cve=2026-67634) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-67640](/vuln.html?cve=2026-67640) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-67647](/vuln.html?cve=2026-67647) | No | No | - | - | Important | 7.5 | 6.5 |
| Microsoft Storage Port Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122530](/vuln.html?cve=2026-122530) | No | No | - | - | Important | 7.8 | 6.8 |
| Microsoft Teams SDK Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-139920](/vuln.html?cve=2026-139920) | No | No | - | - | Important | 8.5 | 7.4 |
| Microsoft Teams for Android Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122783](/vuln.html?cve=2026-122783) | No | No | - | - | Important | 8.0 | 7.0 |
| Microsoft Trace Data Helper Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122481](/vuln.html?cve=2026-122481) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft User Experience Virtualization (UE-V) Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125546](/vuln.html?cve=2026-125546) | No | No | - | - | Important | 7.8 | 6.8 |
| Microsoft User Experience Virtualization (UE-V) Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-124087](/vuln.html?cve=2026-124087) | No | No | - | - | Important | 4.7 | 4.1 |
| Microsoft UxTheme Library (uxtheme.dll) Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-144377](/vuln.html?cve=2026-144377) | No | No | - | - | Important | 7.0 | 6.1 |
| Microsoft Windows App Store Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-125511](/vuln.html?cve=2026-125511) | No | No | - | - | Important | 5.5 | 4.8 |
| Microsoft Windows Codecs Library Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-105019](/vuln.html?cve=2026-105019) | No | No | - | - | Important | 6.5 | 5.7 |
| Microsoft Windows Codecs Library Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122205](/vuln.html?cve=2026-122205) | No | No | - | - | Critical | 8.8 | 7.7 |
| [CVE-2026-125497](/vuln.html?cve=2026-125497) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-142730](/vuln.html?cve=2026-142730) | No | No | - | - | Critical | 8.8 | 7.7 |
| Microsoft Windows Media Foundation Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125145](/vuln.html?cve=2026-125145) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-125488](/vuln.html?cve=2026-125488) | No | No | - | - | Important | 8.8 | 7.7 |
| Microsoft Windows Search Component Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122716](/vuln.html?cve=2026-122716) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-124119](/vuln.html?cve=2026-124119) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125473](/vuln.html?cve=2026-125473) | No | No | - | - | Important | 7.8 | 6.8 |
| Microsoft Windows Search Component Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122887](/vuln.html?cve=2026-122887) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-127942](/vuln.html?cve=2026-127942) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-128192](/vuln.html?cve=2026-128192) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-135302](/vuln.html?cve=2026-135302) | No | No | - | - | Important | 4.7 | 4.1 |
| Microsoft Windows Search Component Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122899](/vuln.html?cve=2026-122899) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-124096](/vuln.html?cve=2026-124096) | No | No | - | - | Critical | 8.1 | 7.1 |
| [CVE-2026-125505](/vuln.html?cve=2026-125505) | No | No | - | - | Important | 7.0 | 6.1 |
| Microsoft Windows Storage Port Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-135315](/vuln.html?cve=2026-135315) | No | No | - | - | Important | 7.8 | 6.8 |
| NXT OS Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-122731](/vuln.html?cve=2026-122731) | No | No | - | - | Important | 6.7 | 5.8 |
| NetBIOS Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125554](/vuln.html?cve=2026-125554) | No | No | - | - | Important | 8.1 | 7.1 |
| NuGet Client Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-136567](/vuln.html?cve=2026-136567) | No | No | - | - | Important | 7.5 | 6.5 |
| PowerShell Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122687](/vuln.html?cve=2026-122687) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-142659](/vuln.html?cve=2026-142659) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-144378](/vuln.html?cve=2026-144378) | No | No | - | - | Important | 7.3 | 6.4 |
| PowerShell Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-142658](/vuln.html?cve=2026-142658) | No | No | - | - | Important | 8.8 | 7.7 |
| PowerShellGet Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-134145](/vuln.html?cve=2026-134145) | No | No | - | - | Important | 6.7 | 5.8 |
| Push message Routing Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122942](/vuln.html?cve=2026-122942) | No | No | - | - | Important | 7.0 | 6.1 |
| Quality Windows Audio/Video Experience (QWAVE) service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-131673](/vuln.html?cve=2026-131673) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-131681](/vuln.html?cve=2026-131681) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-137210](/vuln.html?cve=2026-137210) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-145285](/vuln.html?cve=2026-145285) | No | No | - | - | Important | 7.0 | 6.1 |
| RPC Runtime Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-124180](/vuln.html?cve=2026-124180) | No | No | - | - | Important | 5.5 | 4.8 |
| Remote Access API Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-145309](/vuln.html?cve=2026-145309) | No | No | - | - | Important | 7.8 | 6.8 |
| Remote Desktop Client Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-109470](/vuln.html?cve=2026-109470) | No | No | - | - | Important | 9.6 | 8.3 |
| [CVE-2026-145335](/vuln.html?cve=2026-145335) | No | No | - | - | Important | 8.8 | 7.7 |
| Remote Desktop Client Spoofing Vulnerability | | | | | | | |
| [CVE-2026-145336](/vuln.html?cve=2026-145336) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-145337](/vuln.html?cve=2026-145337) | No | No | - | - | Important |  |  |
| Remote Desktop Services Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-70002](/vuln.html?cve=2026-70002) | No | No | - | - | Important | 8.1 | 7.1 |
| Remote Procedure Call Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122843](/vuln.html?cve=2026-122843) | No | No | - | - | Important | 7.8 | 6.8 |
| Role: Windows Fax Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-127949](/vuln.html?cve=2026-127949) | No | No | - | - | Important | 7.8 | 6.8 |
| SQL Server Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-133283](/vuln.html?cve=2026-133283) | No | No | - | - | Important | 5.9 | 5.2 |
| [CVE-2026-133389](/vuln.html?cve=2026-133389) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-133393](/vuln.html?cve=2026-133393) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-133394](/vuln.html?cve=2026-133394) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133395](/vuln.html?cve=2026-133395) | No | No | - | - | Important | 6.5 | 5.7 |
| SQL Server Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124243](/vuln.html?cve=2026-124243) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133377](/vuln.html?cve=2026-133377) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133379](/vuln.html?cve=2026-133379) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133380](/vuln.html?cve=2026-133380) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-133384](/vuln.html?cve=2026-133384) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134071](/vuln.html?cve=2026-134071) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134073](/vuln.html?cve=2026-134073) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-134074](/vuln.html?cve=2026-134074) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-134075](/vuln.html?cve=2026-134075) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-134078](/vuln.html?cve=2026-134078) | No | No | - | - | Important | 7.1 | 6.2 |
| [CVE-2026-134080](/vuln.html?cve=2026-134080) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-134081](/vuln.html?cve=2026-134081) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134084](/vuln.html?cve=2026-134084) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-134085](/vuln.html?cve=2026-134085) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-134087](/vuln.html?cve=2026-134087) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-134088](/vuln.html?cve=2026-134088) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-134090](/vuln.html?cve=2026-134090) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-134091](/vuln.html?cve=2026-134091) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-134093](/vuln.html?cve=2026-134093) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-134095](/vuln.html?cve=2026-134095) | No | No | - | - | Important | 7.2 | 6.3 |
| [CVE-2026-134096](/vuln.html?cve=2026-134096) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134102](/vuln.html?cve=2026-134102) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134105](/vuln.html?cve=2026-134105) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-134109](/vuln.html?cve=2026-134109) | No | No | - | - | Important | 8.0 | 7.0 |
| [CVE-2026-134110](/vuln.html?cve=2026-134110) | No | No | - | - | Important | 7.1 | 6.2 |
| [CVE-2026-134114](/vuln.html?cve=2026-134114) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-134116](/vuln.html?cve=2026-134116) | No | No | - | - | Important | 6.4 | 5.6 |
| [CVE-2026-134139](/vuln.html?cve=2026-134139) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-134140](/vuln.html?cve=2026-134140) | No | No | - | - | Important | 7.2 | 6.3 |
| [CVE-2026-142732](/vuln.html?cve=2026-142732) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-142733](/vuln.html?cve=2026-142733) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-142755](/vuln.html?cve=2026-142755) | No | No | - | - | Important | 7.1 | 6.2 |
| [CVE-2026-142756](/vuln.html?cve=2026-142756) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-142758](/vuln.html?cve=2026-142758) | No | No | - | - | Important | 8.0 | 7.0 |
| [CVE-2026-142759](/vuln.html?cve=2026-142759) | No | No | - | - | Important | 8.0 | 7.0 |
| [CVE-2026-142761](/vuln.html?cve=2026-142761) | No | No | - | - | Important | 8.5 | 7.4 |
| [CVE-2026-142763](/vuln.html?cve=2026-142763) | No | No | - | - | Important | 8.0 | 7.0 |
| [CVE-2026-142764](/vuln.html?cve=2026-142764) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-144357](/vuln.html?cve=2026-144357) | No | No | - | - | Important | 7.1 | 6.2 |
| SQL Server Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-133385](/vuln.html?cve=2026-133385) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-133390](/vuln.html?cve=2026-133390) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-133391](/vuln.html?cve=2026-133391) | No | No | - | - | Important | 4.9 | 4.3 |
| [CVE-2026-134089](/vuln.html?cve=2026-134089) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-134092](/vuln.html?cve=2026-134092) | No | No | - | - | Important | 4.9 | 4.3 |
| [CVE-2026-134097](/vuln.html?cve=2026-134097) | No | No | - | - | Important | 5.9 | 5.2 |
| [CVE-2026-134099](/vuln.html?cve=2026-134099) | No | No | - | - | Important | 4.9 | 4.3 |
| [CVE-2026-134101](/vuln.html?cve=2026-134101) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-134104](/vuln.html?cve=2026-134104) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-134112](/vuln.html?cve=2026-134112) | No | No | - | - | Important | 5.7 | 5.0 |
| [CVE-2026-134117](/vuln.html?cve=2026-134117) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-134141](/vuln.html?cve=2026-134141) | No | No | - | - | Important | 6.5 | 5.7 |
| SQL Server ODBC driver Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-142744](/vuln.html?cve=2026-142744) | No | No | - | - | Important | 8.8 | 7.7 |
| SQL Server Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-133381](/vuln.html?cve=2026-133381) | No | No | - | - | Important | 8.5 | 7.4 |
| [CVE-2026-133382](/vuln.html?cve=2026-133382) | No | No | - | - | Important | 8.0 | 7.0 |
| [CVE-2026-133383](/vuln.html?cve=2026-133383) | No | No | - | - | Important | 8.0 | 7.0 |
| [CVE-2026-133386](/vuln.html?cve=2026-133386) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133387](/vuln.html?cve=2026-133387) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-133388](/vuln.html?cve=2026-133388) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-133392](/vuln.html?cve=2026-133392) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134076](/vuln.html?cve=2026-134076) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134077](/vuln.html?cve=2026-134077) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134079](/vuln.html?cve=2026-134079) | No | No | - | - | Important | 7.2 | 6.3 |
| [CVE-2026-134083](/vuln.html?cve=2026-134083) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-134100](/vuln.html?cve=2026-134100) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134107](/vuln.html?cve=2026-134107) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-134115](/vuln.html?cve=2026-134115) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134121](/vuln.html?cve=2026-134121) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-134137](/vuln.html?cve=2026-134137) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-142762](/vuln.html?cve=2026-142762) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-144354](/vuln.html?cve=2026-144354) | No | No | - | - | Important | 8.8 | 7.7 |
| SQL Server Tampering Vulnerability | | | | | | | |
| [CVE-2026-133378](/vuln.html?cve=2026-133378) | No | No | - | - | Important | 2.7 | 2.4 |
| [CVE-2026-134118](/vuln.html?cve=2026-134118) | No | No | - | - | Important | 5.9 | 5.2 |
| Server for NFS Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-128309](/vuln.html?cve=2026-128309) | No | No | - | - | Important | 5.9 | 5.2 |
| [CVE-2026-137209](/vuln.html?cve=2026-137209) | No | No | - | - | Important | 5.9 | 5.2 |
| Servicing Stack Updates Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122819](/vuln.html?cve=2026-122819) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122845](/vuln.html?cve=2026-122845) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-128276](/vuln.html?cve=2026-128276) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-137217](/vuln.html?cve=2026-137217) | No | No | - | - | Important | 7.8 | 6.8 |
| Skype for Business Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-132586](/vuln.html?cve=2026-132586) | No | No | - | - | Important | 7.5 | 6.5 |
| Skype for Business Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-132583](/vuln.html?cve=2026-132583) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-133278](/vuln.html?cve=2026-133278) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-133279](/vuln.html?cve=2026-133279) | No | No | - | - | Important | 7.5 | 6.5 |
| Skype for Business Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-133280](/vuln.html?cve=2026-133280) | No | No | - | - | Important | 7.2 | 6.3 |
| Skype for Business Spoofing Vulnerability | | | | | | | |
| [CVE-2026-132584](/vuln.html?cve=2026-132584) | No | No | - | - | Important | 8.1 | 7.1 |
| [CVE-2026-132585](/vuln.html?cve=2026-132585) | No | No | - | - | Important | 7.1 | 6.2 |
| [CVE-2026-132587](/vuln.html?cve=2026-132587) | No | No | - | - | Important | 7.4 | 6.4 |
| Skype for Business and Lync Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-133277](/vuln.html?cve=2026-133277) | No | No | - | - | Important | 7.5 | 6.5 |
| Storage Spaces Controller Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-128150](/vuln.html?cve=2026-128150) | No | No | - | - | Important | 4.6 | 4.0 |
| [CVE-2026-137212](/vuln.html?cve=2026-137212) | No | No | - | - | Important | 4.4 | 3.9 |
| Telnet Client Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-128184](/vuln.html?cve=2026-128184) | No | No | - | - | Important | 5.3 | 4.6 |
| Telnet Client Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122772](/vuln.html?cve=2026-122772) | No | No | - | - | Important | 7.5 | 6.5 |
| Universal Plug and Play (upnp.dll) Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-135351](/vuln.html?cve=2026-135351) | No | No | - | - | Important | 7.5 | 6.5 |
| Visual Studio Code Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-145694](/vuln.html?cve=2026-145694) | No | No | - | - | Important | 6.3 | 5.5 |
| Visual Studio Code Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122789](/vuln.html?cve=2026-122789) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-139929](/vuln.html?cve=2026-139929) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-139931](/vuln.html?cve=2026-139931) | No | No | - | - | Important | 8.8 | 7.7 |
| Visual Studio Code Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-139930](/vuln.html?cve=2026-139930) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-139932](/vuln.html?cve=2026-139932) | No | No | - | - | Important | 8.2 | 7.1 |
| Visual Studio Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-136563](/vuln.html?cve=2026-136563) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-136564](/vuln.html?cve=2026-136564) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-136565](/vuln.html?cve=2026-136565) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-136569](/vuln.html?cve=2026-136569) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-136571](/vuln.html?cve=2026-136571) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-136573](/vuln.html?cve=2026-136573) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-136574](/vuln.html?cve=2026-136574) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-136575](/vuln.html?cve=2026-136575) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-136577](/vuln.html?cve=2026-136577) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-136578](/vuln.html?cve=2026-136578) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-136579](/vuln.html?cve=2026-136579) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-139924](/vuln.html?cve=2026-139924) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-139926](/vuln.html?cve=2026-139926) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-139927](/vuln.html?cve=2026-139927) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-141565](/vuln.html?cve=2026-141565) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-141566](/vuln.html?cve=2026-141566) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-141567](/vuln.html?cve=2026-141567) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-141568](/vuln.html?cve=2026-141568) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-141569](/vuln.html?cve=2026-141569) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142749](/vuln.html?cve=2026-142749) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-142750](/vuln.html?cve=2026-142750) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142751](/vuln.html?cve=2026-142751) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142752](/vuln.html?cve=2026-142752) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142753](/vuln.html?cve=2026-142753) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142754](/vuln.html?cve=2026-142754) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142760](/vuln.html?cve=2026-142760) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-144359](/vuln.html?cve=2026-144359) | No | No | - | - | Important | 8.2 | 7.1 |
| [CVE-2026-144360](/vuln.html?cve=2026-144360) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-144361](/vuln.html?cve=2026-144361) | No | No | - | - | Important | 7.0 | 6.1 |
| Visual Studio Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-136566](/vuln.html?cve=2026-136566) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-142661](/vuln.html?cve=2026-142661) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-142743](/vuln.html?cve=2026-142743) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-145338](/vuln.html?cve=2026-145338) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-145339](/vuln.html?cve=2026-145339) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-145340](/vuln.html?cve=2026-145340) | No | No | - | - | Important | 3.3 | 2.9 |
| [CVE-2026-145341](/vuln.html?cve=2026-145341) | No | No | - | - | Important | 3.3 | 2.9 |
| [CVE-2026-145342](/vuln.html?cve=2026-145342) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-145691](/vuln.html?cve=2026-145691) | No | No | - | - | Important | 4.7 | 4.1 |
| [CVE-2026-145692](/vuln.html?cve=2026-145692) | No | No | - | - | Important | 5.5 | 4.8 |
| Visual Studio Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122732](/vuln.html?cve=2026-122732) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-136576](/vuln.html?cve=2026-136576) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-139925](/vuln.html?cve=2026-139925) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-144362](/vuln.html?cve=2026-144362) | No | No | - | - | Important | 8.1 | 7.1 |
| Web Account Manager Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124189](/vuln.html?cve=2026-124189) | No | No | - | - | Important | 8.8 | 7.7 |
| Win32k Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122761](/vuln.html?cve=2026-122761) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-70180](/vuln.html?cve=2026-70180) | No | No | - | - | Important | 5.5 | 4.8 |
| Window Virtual Filtering Platform (VFP) Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-141673](/vuln.html?cve=2026-141673) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows Active Directory Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-125528](/vuln.html?cve=2026-125528) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows Active Directory Lightweight Directory Services Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-134152](/vuln.html?cve=2026-134152) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows App Client for Windows Desktop Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-134156](/vuln.html?cve=2026-134156) | No | No | - | - | Important | 5.3 | 4.6 |
| Windows App Client for Windows Desktop Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122612](/vuln.html?cve=2026-122612) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-131676](/vuln.html?cve=2026-131676) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows App Client for Windows Desktop Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-128157](/vuln.html?cve=2026-128157) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-135317](/vuln.html?cve=2026-135317) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-144364](/vuln.html?cve=2026-144364) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows App Client for Windows Desktop Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122208](/vuln.html?cve=2026-122208) | No | No | - | - | Critical | 8.8 | 7.7 |
| [CVE-2026-122213](/vuln.html?cve=2026-122213) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-122273](/vuln.html?cve=2026-122273) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-129196](/vuln.html?cve=2026-129196) | No | No | - | - | Critical | 7.5 | 6.5 |
| Windows AppX Deployment Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122642](/vuln.html?cve=2026-122642) | No | No | - | - | Important | 7.3 | 6.4 |
| [CVE-2026-122973](/vuln.html?cve=2026-122973) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-125494](/vuln.html?cve=2026-125494) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows AppX Deployment Service Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-122744](/vuln.html?cve=2026-122744) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows Assigned Access Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122779](/vuln.html?cve=2026-122779) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-96221](/vuln.html?cve=2026-96221) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Audio Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122696](/vuln.html?cve=2026-122696) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Autopilot Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122706](/vuln.html?cve=2026-122706) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122802](/vuln.html?cve=2026-122802) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122810](/vuln.html?cve=2026-122810) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122813](/vuln.html?cve=2026-122813) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122820](/vuln.html?cve=2026-122820) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122823](/vuln.html?cve=2026-122823) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122829](/vuln.html?cve=2026-122829) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122842](/vuln.html?cve=2026-122842) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122854](/vuln.html?cve=2026-122854) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Autopilot Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-145277](/vuln.html?cve=2026-145277) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-145289](/vuln.html?cve=2026-145289) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows Background Intelligent Transfer Service (BITS) Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-137225](/vuln.html?cve=2026-137225) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Bind Filter Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-142676](/vuln.html?cve=2026-142676) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Bind Filter Driver Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-124122](/vuln.html?cve=2026-124122) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows Biometric Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122769](/vuln.html?cve=2026-122769) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122786](/vuln.html?cve=2026-122786) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122787](/vuln.html?cve=2026-122787) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122791](/vuln.html?cve=2026-122791) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122798](/vuln.html?cve=2026-122798) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122837](/vuln.html?cve=2026-122837) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122858](/vuln.html?cve=2026-122858) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122874](/vuln.html?cve=2026-122874) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122878](/vuln.html?cve=2026-122878) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122910](/vuln.html?cve=2026-122910) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122947](/vuln.html?cve=2026-122947) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122949](/vuln.html?cve=2026-122949) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122970](/vuln.html?cve=2026-122970) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122972](/vuln.html?cve=2026-122972) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-124129](/vuln.html?cve=2026-124129) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-128243](/vuln.html?cve=2026-128243) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows BitLocker Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-124157](/vuln.html?cve=2026-124157) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows Bluetooth Port Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122499](/vuln.html?cve=2026-122499) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Broadcast DVR User Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-145296](/vuln.html?cve=2026-145296) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Brokering File System Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-125465](/vuln.html?cve=2026-125465) | No | No | - | - | Important | 3.3 | 2.9 |
| Windows CD-ROM Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122487](/vuln.html?cve=2026-122487) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows CNG Key Isolation Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125586](/vuln.html?cve=2026-125586) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-129200](/vuln.html?cve=2026-129200) | No | No | - | - | Critical | 8.8 | 7.7 |
| Windows CNG Key Isolation Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-105576](/vuln.html?cve=2026-105576) | No | No | - | - | Important | 4.7 | 4.1 |
| [CVE-2026-122838](/vuln.html?cve=2026-122838) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-122841](/vuln.html?cve=2026-122841) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows COM Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125516](/vuln.html?cve=2026-125516) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows COM Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122536](/vuln.html?cve=2026-122536) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows COM+ Event System Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122936](/vuln.html?cve=2026-122936) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows COM+ Event System Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122683](/vuln.html?cve=2026-122683) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Cabinet File API Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122634](/vuln.html?cve=2026-122634) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Camera Frame Server Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124090](/vuln.html?cve=2026-124090) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-124107](/vuln.html?cve=2026-124107) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Camera Frame Server Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-124097](/vuln.html?cve=2026-124097) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows Camera Frame Server Monitor Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122882](/vuln.html?cve=2026-122882) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Client for NFS Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122512](/vuln.html?cve=2026-122512) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-137205](/vuln.html?cve=2026-137205) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows Client/Server Runtime Subsystem Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-125498](/vuln.html?cve=2026-125498) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Cloud Files Mini Filter Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124086](/vuln.html?cve=2026-124086) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-125539](/vuln.html?cve=2026-125539) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-128171](/vuln.html?cve=2026-128171) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-142721](/vuln.html?cve=2026-142721) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Cloud Files Mini Filter Driver Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122869](/vuln.html?cve=2026-122869) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows CloudStore Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122969](/vuln.html?cve=2026-122969) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-125576](/vuln.html?cve=2026-125576) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows Common Log File System Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-128303](/vuln.html?cve=2026-128303) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Compatibility Inventory Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122780](/vuln.html?cve=2026-122780) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Compatibility Inventory Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122968](/vuln.html?cve=2026-122968) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Compressed Folder Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122583](/vuln.html?cve=2026-122583) | No | No | - | - | Important | 6.7 | 5.8 |
| Windows Configuration Manager Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-128168](/vuln.html?cve=2026-128168) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Connect Now Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-124098](/vuln.html?cve=2026-124098) | No | No | - | - | Important | 5.7 | 5.0 |
| Windows Connected Devices Platform Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124127](/vuln.html?cve=2026-124127) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Connected Devices Platform Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122480](/vuln.html?cve=2026-122480) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Connected User Experiences and Telemetry Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122643](/vuln.html?cve=2026-122643) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122717](/vuln.html?cve=2026-122717) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122770](/vuln.html?cve=2026-122770) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-129195](/vuln.html?cve=2026-129195) | No | No | - | - | Important | 6.7 | 5.8 |
| [CVE-2026-129198](/vuln.html?cve=2026-129198) | No | No | - | - | Critical | 7.5 | 6.5 |
| Windows Connected User Experiences and Telemetry Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-127952](/vuln.html?cve=2026-127952) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows Console Driver Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-128293](/vuln.html?cve=2026-128293) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows CoreShell Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122742](/vuln.html?cve=2026-122742) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125152](/vuln.html?cve=2026-125152) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Credential Manager Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-131674](/vuln.html?cve=2026-131674) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Cryptographic Services Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-128179](/vuln.html?cve=2026-128179) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows Cryptographic Services Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122215](/vuln.html?cve=2026-122215) | No | No | - | - | Critical | 8.2 | 7.1 |
| Windows DHCP Client Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122771](/vuln.html?cve=2026-122771) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows DHCP Server Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-122620](/vuln.html?cve=2026-122620) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-128167](/vuln.html?cve=2026-128167) | No | No | - | - | Important | 5.9 | 5.2 |
| Windows DHCP Server Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122774](/vuln.html?cve=2026-122774) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-122777](/vuln.html?cve=2026-122777) | No | No | - | - | Important | 7.1 | 6.2 |
| [CVE-2026-122781](/vuln.html?cve=2026-122781) | No | No | - | - | Important | 8.1 | 7.1 |
| [CVE-2026-122795](/vuln.html?cve=2026-122795) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-122857](/vuln.html?cve=2026-122857) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-122892](/vuln.html?cve=2026-122892) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-122917](/vuln.html?cve=2026-122917) | No | No | - | - | Important | 8.1 | 7.1 |
| [CVE-2026-124081](/vuln.html?cve=2026-124081) | No | No | - | - | Important | 7.2 | 6.3 |
| [CVE-2026-142727](/vuln.html?cve=2026-142727) | No | No | - | - | Important | 7.5 | 6.5 |
| Windows DIAL Client Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-145284](/vuln.html?cve=2026-145284) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows DNS Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-122752](/vuln.html?cve=2026-122752) | No | No | - | - | Important | 5.9 | 5.2 |
| [CVE-2026-122967](/vuln.html?cve=2026-122967) | No | No | - | - | Important | 3.1 | 2.7 |
| [CVE-2026-128260](/vuln.html?cve=2026-128260) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows DNS Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122283](/vuln.html?cve=2026-122283) | No | No | - | - | Important | 8.1 | 7.1 |
| [CVE-2026-122516](/vuln.html?cve=2026-122516) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122625](/vuln.html?cve=2026-122625) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-122851](/vuln.html?cve=2026-122851) | No | No | - | - | Important | 9.8 | 8.5 |
| Windows DNS Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122519](/vuln.html?cve=2026-122519) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-122749](/vuln.html?cve=2026-122749) | No | No | - | - | Important | 4.1 | 3.6 |
| [CVE-2026-128279](/vuln.html?cve=2026-128279) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows DNS Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122206](/vuln.html?cve=2026-122206) | No | No | - | - | Critical | 8.1 | 7.1 |
| [CVE-2026-122207](/vuln.html?cve=2026-122207) | No | No | - | - | Important | 8.1 | 7.1 |
| [CVE-2026-122548](/vuln.html?cve=2026-122548) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-122578](/vuln.html?cve=2026-122578) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-122582](/vuln.html?cve=2026-122582) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-122586](/vuln.html?cve=2026-122586) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-122793](/vuln.html?cve=2026-122793) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-122879](/vuln.html?cve=2026-122879) | No | No | - | - | Important | 8.1 | 7.1 |
| [CVE-2026-122941](/vuln.html?cve=2026-122941) | No | No | - | - | Important | 8.1 | 7.1 |
| [CVE-2026-122975](/vuln.html?cve=2026-122975) | No | No | - | - | Important | 8.1 | 7.1 |
| [CVE-2026-142747](/vuln.html?cve=2026-142747) | No | No | - | - | Critical | 8.1 | 7.1 |
| Windows DNS Server Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122883](/vuln.html?cve=2026-122883) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-125151](/vuln.html?cve=2026-125151) | No | No | - | - | Important | 4.4 | 3.9 |
| Windows DNS Server Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125604](/vuln.html?cve=2026-125604) | No | No | - | - | Critical | 7.5 | 6.5 |
| Windows DNS Spoofing Vulnerability | | | | | | | |
| [CVE-2026-124095](/vuln.html?cve=2026-124095) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows DWM Core Library Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122636](/vuln.html?cve=2026-122636) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-142741](/vuln.html?cve=2026-142741) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Defender Application Control (WDAC) Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-122511](/vuln.html?cve=2026-122511) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Defender Firewall Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-142678](/vuln.html?cve=2026-142678) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Defender Firewall Service Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-128253](/vuln.html?cve=2026-128253) | No | No | - | - | Important | 5.9 | 5.2 |
| Windows Deployment Services Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-124137](/vuln.html?cve=2026-124137) | No | No | - | - | Important | 8.1 | 7.1 |
| Windows Device Association Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-127989](/vuln.html?cve=2026-127989) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-135326](/vuln.html?cve=2026-135326) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Device Query Broker Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124154](/vuln.html?cve=2026-124154) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Device Query Broker Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-124082](/vuln.html?cve=2026-124082) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Devices Human Interface Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122684](/vuln.html?cve=2026-122684) | No | No | - | - | Important | 6.4 | 5.6 |
| [CVE-2026-122768](/vuln.html?cve=2026-122768) | No | No | - | - | Important | 6.8 | 5.9 |
| Windows Diagnostic Execution Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125562](/vuln.html?cve=2026-125562) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Diagnostic Policy Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-123399](/vuln.html?cve=2026-123399) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-124110](/vuln.html?cve=2026-124110) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-124118](/vuln.html?cve=2026-124118) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Distributed File System (DFS) Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-128268](/vuln.html?cve=2026-128268) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-128307](/vuln.html?cve=2026-128307) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Distributed File System (DFS) Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-128305](/vuln.html?cve=2026-128305) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Distributed Transaction Coordinator Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-137207](/vuln.html?cve=2026-137207) | No | No | - | - | Important | 8.1 | 7.1 |
| Windows EAP-TTLS Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122906](/vuln.html?cve=2026-122906) | No | No | - | - | Important | 7.5 | 6.5 |
| Windows EAP-TTLS Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-125490](/vuln.html?cve=2026-125490) | No | No | - | - | Important | 4.3 | 3.8 |
| Windows EAP-TTLS Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122505](/vuln.html?cve=2026-122505) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-132564](/vuln.html?cve=2026-132564) | No | No | - | - | Important | 7.1 | 6.2 |
| Windows EAPHost Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122903](/vuln.html?cve=2026-122903) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125467](/vuln.html?cve=2026-125467) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-136557](/vuln.html?cve=2026-136557) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows EAPHost Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-128252](/vuln.html?cve=2026-128252) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Encrypting File System (EFS) Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122280](/vuln.html?cve=2026-122280) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122294](/vuln.html?cve=2026-122294) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122937](/vuln.html?cve=2026-122937) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-128163](/vuln.html?cve=2026-128163) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Encrypting File System (EFS) Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122595](/vuln.html?cve=2026-122595) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-122800](/vuln.html?cve=2026-122800) | No | No | - | - | Important | 4.6 | 4.0 |
| Windows Enhanced Storage Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-137229](/vuln.html?cve=2026-137229) | No | No | - | - | Important | 6.6 | 5.8 |
| Windows Error Reporting Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-145326](/vuln.html?cve=2026-145326) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Error Reporting Tampering Vulnerability | | | | | | | |
| [CVE-2026-128295](/vuln.html?cve=2026-128295) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows Event Collector Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-125481](/vuln.html?cve=2026-125481) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Event Logging Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122594](/vuln.html?cve=2026-122594) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-124120](/vuln.html?cve=2026-124120) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-125579](/vuln.html?cve=2026-125579) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Event Logging Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122633](/vuln.html?cve=2026-122633) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-122764](/vuln.html?cve=2026-122764) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Event Logging Service Tampering Vulnerability | | | | | | | |
| [CVE-2026-127994](/vuln.html?cve=2026-127994) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Failover Cluster Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-145332](/vuln.html?cve=2026-145332) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows Failover Cluster Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-127963](/vuln.html?cve=2026-127963) | No | No | - | - | Important | 7.4 | 6.4 |
| [CVE-2026-128314](/vuln.html?cve=2026-128314) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-128315](/vuln.html?cve=2026-128315) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-128319](/vuln.html?cve=2026-128319) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Fast FAT Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122589](/vuln.html?cve=2026-122589) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122738](/vuln.html?cve=2026-122738) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122908](/vuln.html?cve=2026-122908) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-124202](/vuln.html?cve=2026-124202) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125581](/vuln.html?cve=2026-125581) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142728](/vuln.html?cve=2026-142728) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142729](/vuln.html?cve=2026-142729) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-145329](/vuln.html?cve=2026-145329) | No | No | - | - | Important | 6.8 | 5.9 |
| Windows Fast FAT Driver Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122628](/vuln.html?cve=2026-122628) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows Fast FAT Driver Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125519](/vuln.html?cve=2026-125519) | No | No | - | - | Important | 6.4 | 5.6 |
| [CVE-2026-142673](/vuln.html?cve=2026-142673) | No | No | - | - | Important | 6.8 | 5.9 |
| Windows Fax Compose Form Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-145312](/vuln.html?cve=2026-145312) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows Fax and Scan Service Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-135309](/vuln.html?cve=2026-135309) | No | No | - | - | Important | 7.5 | 6.5 |
| Windows Fax and Scan Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-127992](/vuln.html?cve=2026-127992) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-135305](/vuln.html?cve=2026-135305) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-142663](/vuln.html?cve=2026-142663) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-145305](/vuln.html?cve=2026-145305) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Fax and Scan Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-145327](/vuln.html?cve=2026-145327) | No | No | - | - | Important | 7.5 | 6.5 |
| Windows Fax and Scan Service Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-128304](/vuln.html?cve=2026-128304) | No | No | - | - | Important | 8.1 | 7.1 |
| [CVE-2026-145709](/vuln.html?cve=2026-145709) | No | No | - | - | Important | 7.5 | 6.5 |
| Windows File Server Resource Management Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-135321](/vuln.html?cve=2026-135321) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Filtering Platform (WFP) Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-122746](/vuln.html?cve=2026-122746) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows Filtering Platform (WFP) Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122490](/vuln.html?cve=2026-122490) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Frame Server Network Camera Source Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124124](/vuln.html?cve=2026-124124) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows GDI Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122572](/vuln.html?cve=2026-122572) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122580](/vuln.html?cve=2026-122580) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows GDI+ Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122219](/vuln.html?cve=2026-122219) | No | No | - | - | Critical | 7.5 | 6.5 |
| Windows Graphics Kernel Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-145288](/vuln.html?cve=2026-145288) | No | No | - | - | Important | 5.6 | 4.9 |
| Windows Graphics Kernel Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122510](/vuln.html?cve=2026-122510) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122705](/vuln.html?cve=2026-122705) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122714](/vuln.html?cve=2026-122714) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125141](/vuln.html?cve=2026-125141) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-125608](/vuln.html?cve=2026-125608) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-131670](/vuln.html?cve=2026-131670) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-145298](/vuln.html?cve=2026-145298) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Group Policy Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122743](/vuln.html?cve=2026-122743) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Group Policy Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122912](/vuln.html?cve=2026-122912) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows Group Policy Preference Client Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125495](/vuln.html?cve=2026-125495) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows HID Telephony Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-145267](/vuln.html?cve=2026-145267) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-145292](/vuln.html?cve=2026-145292) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-145293](/vuln.html?cve=2026-145293) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-145300](/vuln.html?cve=2026-145300) | No | No | - | - | Important | 6.3 | 5.5 |
| Windows HID Telephony Driver Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-145264](/vuln.html?cve=2026-145264) | No | No | - | - | Important | 6.6 | 5.8 |
| Windows HTTP Protocol Stack Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-122825](/vuln.html?cve=2026-122825) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-142716](/vuln.html?cve=2026-142716) | No | No | - | - | Important | 5.9 | 5.2 |
| Windows HTTP Protocol Stack Tampering Vulnerability | | | | | | | |
| [CVE-2026-124162](/vuln.html?cve=2026-124162) | No | No | - | - | Important | 7.5 | 6.5 |
| Windows Hello Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-144373](/vuln.html?cve=2026-144373) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows Hello Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122554](/vuln.html?cve=2026-122554) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Hello Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-124204](/vuln.html?cve=2026-124204) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Host Guardian Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122560](/vuln.html?cve=2026-122560) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Host Guardian Service Tampering Vulnerability | | | | | | | |
| [CVE-2026-145696](/vuln.html?cve=2026-145696) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Hyper-V Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-122689](/vuln.html?cve=2026-122689) | No | No | - | - | Important | 5.6 | 4.9 |
| [CVE-2026-127945](/vuln.html?cve=2026-127945) | No | No | - | - | Important | 6.0 | 5.2 |
| [CVE-2026-127969](/vuln.html?cve=2026-127969) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-134161](/vuln.html?cve=2026-134161) | No | No | - | - | Important | 5.6 | 4.9 |
| Windows Hyper-V Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-103566](/vuln.html?cve=2026-103566) | No | No | - | - | Important | 8.2 | 7.1 |
| [CVE-2026-116713](/vuln.html?cve=2026-116713) | No | No | - | - | Critical | 7.2 | 6.3 |
| [CVE-2026-118121](/vuln.html?cve=2026-118121) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-118281](/vuln.html?cve=2026-118281) | No | No | - | - | Critical | 8.2 | 7.1 |
| [CVE-2026-122201](/vuln.html?cve=2026-122201) | No | No | - | - | Critical | 7.8 | 6.8 |
| [CVE-2026-122216](/vuln.html?cve=2026-122216) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-122217](/vuln.html?cve=2026-122217) | No | No | - | - | Critical | 8.1 | 7.1 |
| [CVE-2026-122275](/vuln.html?cve=2026-122275) | No | No | - | - | Critical | 8.1 | 7.1 |
| [CVE-2026-122278](/vuln.html?cve=2026-122278) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-122677](/vuln.html?cve=2026-122677) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122767](/vuln.html?cve=2026-122767) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-122978](/vuln.html?cve=2026-122978) | No | No | - | - | Important | 7.2 | 6.3 |
| [CVE-2026-125601](/vuln.html?cve=2026-125601) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-125610](/vuln.html?cve=2026-125610) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-125611](/vuln.html?cve=2026-125611) | No | No | - | - | Critical | 7.0 | 6.1 |
| [CVE-2026-126517](/vuln.html?cve=2026-126517) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-128272](/vuln.html?cve=2026-128272) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-128280](/vuln.html?cve=2026-128280) | No | No | - | - | Important | 7.2 | 6.3 |
| [CVE-2026-128290](/vuln.html?cve=2026-128290) | No | No | - | - | Important | 8.0 | 7.0 |
| [CVE-2026-129199](/vuln.html?cve=2026-129199) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-135327](/vuln.html?cve=2026-135327) | No | No | - | - | Critical | 7.8 | 6.8 |
| [CVE-2026-144367](/vuln.html?cve=2026-144367) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-144368](/vuln.html?cve=2026-144368) | No | No | - | - | Critical | 8.0 | 7.0 |
| [CVE-2026-144369](/vuln.html?cve=2026-144369) | No | No | - | - | Critical | 8.0 | 7.0 |
| [CVE-2026-144371](/vuln.html?cve=2026-144371) | No | No | - | - | Critical | 9.0 | 7.8 |
| [CVE-2026-145330](/vuln.html?cve=2026-145330) | No | No | - | - | Critical | 8.2 | 7.1 |
| Windows Hyper-V Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-144365](/vuln.html?cve=2026-144365) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-144366](/vuln.html?cve=2026-144366) | No | No | - | - | Important | 5.3 | 4.6 |
| Windows Hyper-V Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-116709](/vuln.html?cve=2026-116709) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-116711](/vuln.html?cve=2026-116711) | No | No | - | - | Critical | 8.2 | 7.1 |
| [CVE-2026-118284](/vuln.html?cve=2026-118284) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-119973](/vuln.html?cve=2026-119973) | No | No | - | - | Critical | 8.2 | 7.1 |
| [CVE-2026-122200](/vuln.html?cve=2026-122200) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-122203](/vuln.html?cve=2026-122203) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-122209](/vuln.html?cve=2026-122209) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-122212](/vuln.html?cve=2026-122212) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-122214](/vuln.html?cve=2026-122214) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-122218](/vuln.html?cve=2026-122218) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-122272](/vuln.html?cve=2026-122272) | No | No | - | - | Critical | 7.0 | 6.1 |
| [CVE-2026-122277](/vuln.html?cve=2026-122277) | No | No | - | - | Critical | 8.1 | 7.1 |
| [CVE-2026-122805](/vuln.html?cve=2026-122805) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125605](/vuln.html?cve=2026-125605) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-125609](/vuln.html?cve=2026-125609) | No | No | - | - | Critical | 7.2 | 6.3 |
| [CVE-2026-126507](/vuln.html?cve=2026-126507) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-126520](/vuln.html?cve=2026-126520) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-128282](/vuln.html?cve=2026-128282) | No | No | - | - | Critical | 7.7 | 6.7 |
| [CVE-2026-129197](/vuln.html?cve=2026-129197) | No | No | - | - | Critical | 7.5 | 6.5 |
| [CVE-2026-144370](/vuln.html?cve=2026-144370) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-144372](/vuln.html?cve=2026-144372) | No | No | - | - | Critical | 7.5 | 6.5 |
| Windows Hyper-V Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-124150](/vuln.html?cve=2026-124150) | No | No | - | - | Important | 4.5 | 3.9 |
| Windows IIS Tampering Vulnerability | | | | | | | |
| [CVE-2026-128183](/vuln.html?cve=2026-128183) | No | No | - | - | Important | 7.5 | 6.5 |
| Windows IKE Extension Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122289](/vuln.html?cve=2026-122289) | No | No | - | - | Important | 5.9 | 5.2 |
| Windows IP Routing Management Snapin Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-134162](/vuln.html?cve=2026-134162) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Image Acquisition Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-134157](/vuln.html?cve=2026-134157) | No | No | - | - | Important | 6.3 | 5.5 |
| Windows Imaging Component Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122573](/vuln.html?cve=2026-122573) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Imaging Component Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125499](/vuln.html?cve=2026-125499) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-126515](/vuln.html?cve=2026-126515) | No | No | - | - | Critical | 8.8 | 7.7 |
| [CVE-2026-141666](/vuln.html?cve=2026-141666) | No | No | - | - | Critical | 9.8 | 8.5 |
| [CVE-2026-141667](/vuln.html?cve=2026-141667) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141668](/vuln.html?cve=2026-141668) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-141669](/vuln.html?cve=2026-141669) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-141670](/vuln.html?cve=2026-141670) | No | No | - | - | Critical | 8.8 | 7.7 |
| Windows Input System Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-119915](/vuln.html?cve=2026-119915) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Installer Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122725](/vuln.html?cve=2026-122725) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-125557](/vuln.html?cve=2026-125557) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-136582](/vuln.html?cve=2026-136582) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-95967](/vuln.html?cve=2026-95967) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Installer Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122691](/vuln.html?cve=2026-122691) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Installer Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-122747](/vuln.html?cve=2026-122747) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows Internal System User Profile Tampering Vulnerability | | | | | | | |
| [CVE-2026-124138](/vuln.html?cve=2026-124138) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows Internet (wininet.dll) Tampering Vulnerability | | | | | | | |
| [CVE-2026-125599](/vuln.html?cve=2026-125599) | No | No | - | - | Important | 2.5 | 2.2 |
| Windows Internet Information Services Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-127973](/vuln.html?cve=2026-127973) | No | No | - | - | Important | 5.9 | 5.2 |
| [CVE-2026-128002](/vuln.html?cve=2026-128002) | No | No | - | - | Important | 5.9 | 5.2 |
| [CVE-2026-128174](/vuln.html?cve=2026-128174) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-128288](/vuln.html?cve=2026-128288) | No | No | - | - | Important | 5.9 | 5.2 |
| Windows Internet Information Services Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-145297](/vuln.html?cve=2026-145297) | No | No | - | - | Important | 5.9 | 5.2 |
| Windows Internet Information Services Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-128008](/vuln.html?cve=2026-128008) | No | No | - | - | Important | 8.1 | 7.1 |
| [CVE-2026-128142](/vuln.html?cve=2026-128142) | No | No | - | - | Important | 8.1 | 7.1 |
| [CVE-2026-128170](/vuln.html?cve=2026-128170) | No | No | - | - | Important | 8.1 | 7.1 |
| Windows Internet Key Exchange (IKE) Extension Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-122287](/vuln.html?cve=2026-122287) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-128255](/vuln.html?cve=2026-128255) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-128291](/vuln.html?cve=2026-128291) | No | No | - | - | Important | 5.3 | 4.6 |
| Windows Isolation Session Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125144](/vuln.html?cve=2026-125144) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125480](/vuln.html?cve=2026-125480) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Kerberos Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-119926](/vuln.html?cve=2026-119926) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows Kerberos Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-132566](/vuln.html?cve=2026-132566) | No | No | - | - | Critical | 9.8 | 8.5 |
| Windows Kernel Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122514](/vuln.html?cve=2026-122514) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122528](/vuln.html?cve=2026-122528) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122614](/vuln.html?cve=2026-122614) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122694](/vuln.html?cve=2026-122694) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122704](/vuln.html?cve=2026-122704) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122723](/vuln.html?cve=2026-122723) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-122754](/vuln.html?cve=2026-122754) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122756](/vuln.html?cve=2026-122756) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122849](/vuln.html?cve=2026-122849) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122897](/vuln.html?cve=2026-122897) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122920](/vuln.html?cve=2026-122920) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125509](/vuln.html?cve=2026-125509) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-127939](/vuln.html?cve=2026-127939) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-127962](/vuln.html?cve=2026-127962) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-127966](/vuln.html?cve=2026-127966) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-127971](/vuln.html?cve=2026-127971) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-127972](/vuln.html?cve=2026-127972) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-127976](/vuln.html?cve=2026-127976) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-127983](/vuln.html?cve=2026-127983) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-127990](/vuln.html?cve=2026-127990) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-127991](/vuln.html?cve=2026-127991) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-127997](/vuln.html?cve=2026-127997) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-128000](/vuln.html?cve=2026-128000) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-128188](/vuln.html?cve=2026-128188) | No | No | - | - | Important | 6.7 | 5.8 |
| [CVE-2026-128267](/vuln.html?cve=2026-128267) | No | No | - | - | Important | 6.7 | 5.8 |
| [CVE-2026-135308](/vuln.html?cve=2026-135308) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-137213](/vuln.html?cve=2026-137213) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-142675](/vuln.html?cve=2026-142675) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-144374](/vuln.html?cve=2026-144374) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-144376](/vuln.html?cve=2026-144376) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-145317](/vuln.html?cve=2026-145317) | No | No | - | - | Important | 6.4 | 5.6 |
| Windows Kernel Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-139923](/vuln.html?cve=2026-139923) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-142739](/vuln.html?cve=2026-142739) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-144379](/vuln.html?cve=2026-144379) | No | No | - | - | Important | 6.8 | 5.9 |
| Windows Kernel Transaction Manager Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-128256](/vuln.html?cve=2026-128256) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-128292](/vuln.html?cve=2026-128292) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Kernel-Mode Drivers Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-145283](/vuln.html?cve=2026-145283) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows LUA File Virtualization Filter Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122538](/vuln.html?cve=2026-122538) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Link Layer Topology Discovery Protocol Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-145325](/vuln.html?cve=2026-145325) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Link Layer Topology Discovery Protocol Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125475](/vuln.html?cve=2026-125475) | No | No | - | - | Important | 7.5 | 6.5 |
| Windows Local Security Authority (LSA) Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-122513](/vuln.html?cve=2026-122513) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Local Security Authority (LSA) Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124109](/vuln.html?cve=2026-124109) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Local Security Authority (LSA) Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122202](/vuln.html?cve=2026-122202) | No | No | - | - | Critical | 7.5 | 6.5 |
| Windows Local Security Authority Subsystem Service (LSASS) Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122901](/vuln.html?cve=2026-122901) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows MIDI Service Module Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-142662](/vuln.html?cve=2026-142662) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows MIDI Service Module Elevation of Privileges Vulnerability | | | | | | | |
| [CVE-2026-122585](/vuln.html?cve=2026-122585) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122588](/vuln.html?cve=2026-122588) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-127931](/vuln.html?cve=2026-127931) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Management Instrumentation Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122295](/vuln.html?cve=2026-122295) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122547](/vuln.html?cve=2026-122547) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122815](/vuln.html?cve=2026-122815) | No | No | - | - | Important | 6.7 | 5.8 |
| [CVE-2026-124203](/vuln.html?cve=2026-124203) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-125471](/vuln.html?cve=2026-125471) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125483](/vuln.html?cve=2026-125483) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125513](/vuln.html?cve=2026-125513) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125529](/vuln.html?cve=2026-125529) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125547](/vuln.html?cve=2026-125547) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125583](/vuln.html?cve=2026-125583) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-127986](/vuln.html?cve=2026-127986) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-142740](/vuln.html?cve=2026-142740) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Management Instrumentation Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122635](/vuln.html?cve=2026-122635) | No | No | - | - | Important | 4.7 | 4.1 |
| [CVE-2026-122952](/vuln.html?cve=2026-122952) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-124089](/vuln.html?cve=2026-124089) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-124104](/vuln.html?cve=2026-124104) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Management Instrumentation Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125593](/vuln.html?cve=2026-125593) | No | No | - | - | Important | 7.5 | 6.5 |
| Windows Maps Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-105555](/vuln.html?cve=2026-105555) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-128180](/vuln.html?cve=2026-128180) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-81970](/vuln.html?cve=2026-81970) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-85937](/vuln.html?cve=2026-85937) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-85944](/vuln.html?cve=2026-85944) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-87703](/vuln.html?cve=2026-87703) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Maps Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-105550](/vuln.html?cve=2026-105550) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows Mark of the Web Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-122773](/vuln.html?cve=2026-122773) | No | No | - | - | Important | 5.4 | 4.7 |
| [CVE-2026-125459](/vuln.html?cve=2026-125459) | No | No | - | - | Important | 5.4 | 4.7 |
| Windows Media Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122709](/vuln.html?cve=2026-122709) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows Media Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-145276](/vuln.html?cve=2026-145276) | No | No | - | - | Important | 3.8 | 3.3 |
| Windows Message Queuing Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-135313](/vuln.html?cve=2026-135313) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-88108](/vuln.html?cve=2026-88108) | No | No | - | - | Important | 5.9 | 5.2 |
| Windows Message Queuing Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-137204](/vuln.html?cve=2026-137204) | No | No | - | - | Important | 5.3 | 4.6 |
| Windows Mobile Broadband Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-128258](/vuln.html?cve=2026-128258) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-129194](/vuln.html?cve=2026-129194) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Mobile Device Management Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122506](/vuln.html?cve=2026-122506) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122520](/vuln.html?cve=2026-122520) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122541](/vuln.html?cve=2026-122541) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122926](/vuln.html?cve=2026-122926) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122931](/vuln.html?cve=2026-122931) | No | No | - | - | Important | 6.7 | 5.8 |
| Windows Mobile Device Management Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-124160](/vuln.html?cve=2026-124160) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Mobile Device Management Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-122759](/vuln.html?cve=2026-122759) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Mobile Device Management Tampering Vulnerability | | | | | | | |
| [CVE-2026-145282](/vuln.html?cve=2026-145282) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Modern Device Management (MDM) Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-142668](/vuln.html?cve=2026-142668) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows MultiPoint Services Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122563](/vuln.html?cve=2026-122563) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows NDIS Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-142719](/vuln.html?cve=2026-142719) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows NFC Class Extension Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122724](/vuln.html?cve=2026-122724) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-122856](/vuln.html?cve=2026-122856) | No | No | - | - | Important | 6.4 | 5.6 |
| [CVE-2026-122862](/vuln.html?cve=2026-122862) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-122896](/vuln.html?cve=2026-122896) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-122915](/vuln.html?cve=2026-122915) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-127980](/vuln.html?cve=2026-127980) | No | No | - | - | Important | 7.1 | 6.2 |
| [CVE-2026-128177](/vuln.html?cve=2026-128177) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-128316](/vuln.html?cve=2026-128316) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-128318](/vuln.html?cve=2026-128318) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-137216](/vuln.html?cve=2026-137216) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-142667](/vuln.html?cve=2026-142667) | No | No | - | - | Important | 6.6 | 5.8 |
| Windows NFC Class Extension Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-128306](/vuln.html?cve=2026-128306) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows NFC Class Extension Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122733](/vuln.html?cve=2026-122733) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-122763](/vuln.html?cve=2026-122763) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-122766](/vuln.html?cve=2026-122766) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-122859](/vuln.html?cve=2026-122859) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-128317](/vuln.html?cve=2026-128317) | No | No | - | - | Important | 6.8 | 5.9 |
| Windows NTFS Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122537](/vuln.html?cve=2026-122537) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122688](/vuln.html?cve=2026-122688) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122821](/vuln.html?cve=2026-122821) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122848](/vuln.html?cve=2026-122848) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-127936](/vuln.html?cve=2026-127936) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-127950](/vuln.html?cve=2026-127950) | No | No | - | - | Important | 6.7 | 5.8 |
| [CVE-2026-127954](/vuln.html?cve=2026-127954) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows NTFS Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-139914](/vuln.html?cve=2026-139914) | No | No | - | - | Important | 4.6 | 4.0 |
| Windows NTFS Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125553](/vuln.html?cve=2026-125553) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows NVMe over Fabrics Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-137227](/vuln.html?cve=2026-137227) | No | No | - | - | Important | 7.5 | 6.5 |
| Windows Named Pipe File System Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-124084](/vuln.html?cve=2026-124084) | No | No | - | - | Important | 5.6 | 4.9 |
| Windows Narrator Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122916](/vuln.html?cve=2026-122916) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-135312](/vuln.html?cve=2026-135312) | Yes | No | - | - | Important | 6.8 | 5.9 |
| Windows NetBIOS Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125458](/vuln.html?cve=2026-125458) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-125492](/vuln.html?cve=2026-125492) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-125534](/vuln.html?cve=2026-125534) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-125541](/vuln.html?cve=2026-125541) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-125550](/vuln.html?cve=2026-125550) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142672](/vuln.html?cve=2026-142672) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142718](/vuln.html?cve=2026-142718) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Network Address Translation (NAT) Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-130298](/vuln.html?cve=2026-130298) | No | No | - | - | Critical | 7.6 | 6.6 |
| Windows Network Connection Broker Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124083](/vuln.html?cve=2026-124083) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Network Connectivity Assistant Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125597](/vuln.html?cve=2026-125597) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-145701](/vuln.html?cve=2026-145701) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Network Diagnostics Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-137222](/vuln.html?cve=2026-137222) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Network File System Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-128005](/vuln.html?cve=2026-128005) | No | No | - | - | Important | 8.1 | 7.1 |
| Windows Network Setup Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122535](/vuln.html?cve=2026-122535) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-124103](/vuln.html?cve=2026-124103) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows OLE Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-135353](/vuln.html?cve=2026-135353) | No | No | - | - | Critical | 9.8 | 8.5 |
| Windows Overlay Filter Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-126532](/vuln.html?cve=2026-126532) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142664](/vuln.html?cve=2026-142664) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Overlay Filter Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122902](/vuln.html?cve=2026-122902) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-126512](/vuln.html?cve=2026-126512) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-128191](/vuln.html?cve=2026-128191) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows PCI Bus Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124121](/vuln.html?cve=2026-124121) | No | No | - | - | Important | 6.4 | 5.6 |
| Windows PCI Bus Driver Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-124092](/vuln.html?cve=2026-124092) | No | No | - | - | Important | 4.6 | 4.0 |
| Windows PKU2U Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122690](/vuln.html?cve=2026-122690) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Parental Controls Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-109458](/vuln.html?cve=2026-109458) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Performance Counters Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125464](/vuln.html?cve=2026-125464) | No | No | - | - | Important | 7.5 | 6.5 |
| Windows Performance Logs and Alerts Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124186](/vuln.html?cve=2026-124186) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Point of Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-145291](/vuln.html?cve=2026-145291) | No | No | - | - | Important | 6.3 | 5.5 |
| Windows Point of Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-125580](/vuln.html?cve=2026-125580) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-145262](/vuln.html?cve=2026-145262) | No | No | - | - | Important | 2.1 | 1.9 |
| [CVE-2026-145265](/vuln.html?cve=2026-145265) | No | No | - | - | Important | 2.4 | 2.1 |
| [CVE-2026-145278](/vuln.html?cve=2026-145278) | No | No | - | - | Important | 2.1 | 1.9 |
| [CVE-2026-145279](/vuln.html?cve=2026-145279) | No | No | - | - | Important | 2.1 | 1.9 |
| Windows Point of Service Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125548](/vuln.html?cve=2026-125548) | No | No | - | - | Important | 8.1 | 7.1 |
| Windows Portable Device File System Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122615](/vuln.html?cve=2026-122615) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Portable Device File System Driver Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-124201](/vuln.html?cve=2026-124201) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Portable Device MTP Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124199](/vuln.html?cve=2026-124199) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-145272](/vuln.html?cve=2026-145272) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-145320](/vuln.html?cve=2026-145320) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Portable Device MTP Driver Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-142677](/vuln.html?cve=2026-142677) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Portable Device MTP Driver Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-145269](/vuln.html?cve=2026-145269) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-145270](/vuln.html?cve=2026-145270) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-145271](/vuln.html?cve=2026-145271) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-145273](/vuln.html?cve=2026-145273) | No | No | - | - | Important | 6.3 | 5.5 |
| Windows PowerShell Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125558](/vuln.html?cve=2026-125558) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-125567](/vuln.html?cve=2026-125567) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-135347](/vuln.html?cve=2026-135347) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows PowerShell Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-131682](/vuln.html?cve=2026-131682) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows Print Spooler Components Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-131679](/vuln.html?cve=2026-131679) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-131683](/vuln.html?cve=2026-131683) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-142679](/vuln.html?cve=2026-142679) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-142681](/vuln.html?cve=2026-142681) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-145281](/vuln.html?cve=2026-145281) | No | No | - | - | Important | 6.4 | 5.6 |
| [CVE-2026-145286](/vuln.html?cve=2026-145286) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Private Character Editor Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-127964](/vuln.html?cve=2026-127964) | No | No | - | - | Important | 6.7 | 5.8 |
| [CVE-2026-142680](/vuln.html?cve=2026-142680) | No | No | - | - | Important | 6.7 | 5.8 |
| Windows Problem Steps Recorder Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-124108](/vuln.html?cve=2026-124108) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-124140](/vuln.html?cve=2026-124140) | No | No | - | - | Important | 6.6 | 5.8 |
| Windows Process State Manager Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-127951](/vuln.html?cve=2026-127951) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Program Compatibility Assistant Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122619](/vuln.html?cve=2026-122619) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Projected File System Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-128153](/vuln.html?cve=2026-128153) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Projected File System Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-126531](/vuln.html?cve=2026-126531) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Push Notification Core Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122479](/vuln.html?cve=2026-122479) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Push Notifications Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-145707](/vuln.html?cve=2026-145707) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows PushToInstall Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122638](/vuln.html?cve=2026-122638) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Quality of Service (QoS) Packet Scheduler Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-132563](/vuln.html?cve=2026-132563) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-145303](/vuln.html?cve=2026-145303) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-145308](/vuln.html?cve=2026-145308) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows RNDIS Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125594](/vuln.html?cve=2026-125594) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-137206](/vuln.html?cve=2026-137206) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-137215](/vuln.html?cve=2026-137215) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-145294](/vuln.html?cve=2026-145294) | No | No | - | - | Important | 6.3 | 5.5 |
| Windows RNDIS Tampering Vulnerability | | | | | | | |
| [CVE-2026-144375](/vuln.html?cve=2026-144375) | No | No | - | - | Important | 6.1 | 5.3 |
| Windows Redirected Drive Buffering Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-145323](/vuln.html?cve=2026-145323) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows Registry Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122762](/vuln.html?cve=2026-122762) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Remote Access API Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-134154](/vuln.html?cve=2026-134154) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows Remote Access Connection Manager Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-137223](/vuln.html?cve=2026-137223) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Remote Access Connection Manager Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-134146](/vuln.html?cve=2026-134146) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-134155](/vuln.html?cve=2026-134155) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-135350](/vuln.html?cve=2026-135350) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Remote Access Connection Manager Tampering Vulnerability | | | | | | | |
| [CVE-2026-137228](/vuln.html?cve=2026-137228) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Remote Assistance Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122630](/vuln.html?cve=2026-122630) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows Remote Assistance Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-122592](/vuln.html?cve=2026-122592) | No | No | - | - | Important | 5.7 | 5.0 |
| [CVE-2026-128160](/vuln.html?cve=2026-128160) | No | No | - | - | Important | 8.0 | 7.0 |
| [CVE-2026-128164](/vuln.html?cve=2026-128164) | No | No | - | - | Important | 7.1 | 6.2 |
| Windows Remote Desktop Services Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-127984](/vuln.html?cve=2026-127984) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows Remote POS Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-145287](/vuln.html?cve=2026-145287) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-145311](/vuln.html?cve=2026-145311) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-145319](/vuln.html?cve=2026-145319) | No | No | - | - | Important | 6.3 | 5.5 |
| Windows Remote POS Driver Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-145322](/vuln.html?cve=2026-145322) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Remote POS Driver Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-145324](/vuln.html?cve=2026-145324) | No | No | - | - | Important | 7.5 | 6.5 |
| Windows Resilient File System (ReFS) Deduplication Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-131672](/vuln.html?cve=2026-131672) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Resilient File System (ReFS) Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-142682](/vuln.html?cve=2026-142682) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows Resource Manager Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-128284](/vuln.html?cve=2026-128284) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Routing and Remote Access Service (RRAS) Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-137220](/vuln.html?cve=2026-137220) | No | No | - | - | Important | 5.9 | 5.2 |
| Windows Routing and Remote Access Service (RRAS) Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122929](/vuln.html?cve=2026-122929) | No | No | - | - | Important | 7.3 | 6.4 |
| [CVE-2026-127968](/vuln.html?cve=2026-127968) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-128155](/vuln.html?cve=2026-128155) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-134158](/vuln.html?cve=2026-134158) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-135322](/vuln.html?cve=2026-135322) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Routing and Remote Access Service (RRAS) Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-145280](/vuln.html?cve=2026-145280) | No | No | - | - | Important | 3.1 | 2.7 |
| Windows Routing and Remote Access Service (RRAS) Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122199](/vuln.html?cve=2026-122199) | No | No | - | - | Critical | 8.1 | 7.1 |
| [CVE-2026-125602](/vuln.html?cve=2026-125602) | No | No | - | - | Critical | 8.1 | 7.1 |
| Windows SMB Client Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-142670](/vuln.html?cve=2026-142670) | No | No | - | - | Important | 6.5 | 5.7 |
| [CVE-2026-142745](/vuln.html?cve=2026-142745) | No | No | - | - | Important | 5.3 | 4.6 |
| Windows SMB Client Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-127961](/vuln.html?cve=2026-127961) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows SMB Client Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-128007](/vuln.html?cve=2026-128007) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-128298](/vuln.html?cve=2026-128298) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-135318](/vuln.html?cve=2026-135318) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-135319](/vuln.html?cve=2026-135319) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-135323](/vuln.html?cve=2026-135323) | No | No | - | - | Important | 4.7 | 4.1 |
| [CVE-2026-135324](/vuln.html?cve=2026-135324) | No | No | - | - | Important | 4.7 | 4.1 |
| [CVE-2026-135325](/vuln.html?cve=2026-135325) | No | No | - | - | Important | 5.3 | 4.6 |
| Windows SMB Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-145290](/vuln.html?cve=2026-145290) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows SMB Server Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-128175](/vuln.html?cve=2026-128175) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-142725](/vuln.html?cve=2026-142725) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows SNMP Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124100](/vuln.html?cve=2026-124100) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows SNMP Service Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-124080](/vuln.html?cve=2026-124080) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-124085](/vuln.html?cve=2026-124085) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows Secure Kernel Mode Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-145328](/vuln.html?cve=2026-145328) | No | No | - | - | Critical | 7.5 | 6.5 |
| Windows Secure Socket Tunneling Protocol (SSTP) Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-122542](/vuln.html?cve=2026-122542) | No | No | - | - | Important | 5.9 | 5.2 |
| [CVE-2026-134151](/vuln.html?cve=2026-134151) | No | No | - | - | Important | 5.9 | 5.2 |
| [CVE-2026-134153](/vuln.html?cve=2026-134153) | No | No | - | - | Important | 5.9 | 5.2 |
| Windows Secure Socket Tunneling Protocol (SSTP) Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124197](/vuln.html?cve=2026-124197) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Security Center Tampering Vulnerability | | | | | | | |
| [CVE-2026-122508](/vuln.html?cve=2026-122508) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Sensor Data Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124169](/vuln.html?cve=2026-124169) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Server Gateway Health Monitoring Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-134149](/vuln.html?cve=2026-134149) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Server Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-135349](/vuln.html?cve=2026-135349) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Services and Controller App Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122577](/vuln.html?cve=2026-122577) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Shell Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122745](/vuln.html?cve=2026-122745) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-125526](/vuln.html?cve=2026-125526) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-125540](/vuln.html?cve=2026-125540) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-125595](/vuln.html?cve=2026-125595) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Shell Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-145299](/vuln.html?cve=2026-145299) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Shell Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122907](/vuln.html?cve=2026-122907) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows Smart Card Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-134147](/vuln.html?cve=2026-134147) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-142666](/vuln.html?cve=2026-142666) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-142669](/vuln.html?cve=2026-142669) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-145304](/vuln.html?cve=2026-145304) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Smart Card Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-126530](/vuln.html?cve=2026-126530) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-142665](/vuln.html?cve=2026-142665) | No | No | - | - | Important | 6.8 | 5.9 |
| Windows Standards-Based Storage Management Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-81965](/vuln.html?cve=2026-81965) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-81966](/vuln.html?cve=2026-81966) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-81967](/vuln.html?cve=2026-81967) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-81968](/vuln.html?cve=2026-81968) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Storage Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-137226](/vuln.html?cve=2026-137226) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-142723](/vuln.html?cve=2026-142723) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-145307](/vuln.html?cve=2026-145307) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-145702](/vuln.html?cve=2026-145702) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Storage Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-145697](/vuln.html?cve=2026-145697) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Storage Management Provider Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122943](/vuln.html?cve=2026-122943) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-128248](/vuln.html?cve=2026-128248) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Storage Port Driver Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-128271](/vuln.html?cve=2026-128271) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Storage Port Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-139916](/vuln.html?cve=2026-139916) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-145268](/vuln.html?cve=2026-145268) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-145275](/vuln.html?cve=2026-145275) | No | No | - | - | Important | 6.4 | 5.6 |
| [CVE-2026-145310](/vuln.html?cve=2026-145310) | No | No | - | - | Important | 6.8 | 5.9 |
| Windows Storage Port Driver Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-145261](/vuln.html?cve=2026-145261) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-145266](/vuln.html?cve=2026-145266) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-145274](/vuln.html?cve=2026-145274) | No | No | - | - | Important | 6.4 | 5.6 |
| Windows Storage Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-145306](/vuln.html?cve=2026-145306) | No | No | - | - | Important | 6.8 | 5.9 |
| Windows Storage Spaces Controller Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122852](/vuln.html?cve=2026-122852) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-122873](/vuln.html?cve=2026-122873) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-128247](/vuln.html?cve=2026-128247) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-134160](/vuln.html?cve=2026-134160) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-135354](/vuln.html?cve=2026-135354) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows Storage Spaces Controller Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-128149](/vuln.html?cve=2026-128149) | No | No | - | - | Important | 8.8 | 7.7 |
| [CVE-2026-135314](/vuln.html?cve=2026-135314) | No | No | - | - | Important | 8.8 | 7.7 |
| Windows Storport Miniport Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-135346](/vuln.html?cve=2026-135346) | No | No | - | - | Important | 6.6 | 5.8 |
| Windows Subsystem for Linux Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-105730](/vuln.html?cve=2026-105730) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows SymCrypt Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-128287](/vuln.html?cve=2026-128287) | No | No | - | - | Critical | 7.8 | 6.8 |
| Windows TCP/IP Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-122293](/vuln.html?cve=2026-122293) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-122814](/vuln.html?cve=2026-122814) | No | No | - | - | Important | 5.3 | 4.6 |
| [CVE-2026-122965](/vuln.html?cve=2026-122965) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows TCP/IP Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124088](/vuln.html?cve=2026-124088) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-125600](/vuln.html?cve=2026-125600) | No | No | - | - | Important | 7.5 | 6.5 |
| [CVE-2026-127956](/vuln.html?cve=2026-127956) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows TCP/IP Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-125501](/vuln.html?cve=2026-125501) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows TCP/IP Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-130297](/vuln.html?cve=2026-130297) | No | No | - | - | Critical | 7.5 | 6.5 |
| Windows TPM Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-142722](/vuln.html?cve=2026-142722) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows TPM Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-124123](/vuln.html?cve=2026-124123) | No | No | - | - | Important | 4.4 | 3.9 |
| Windows Task Scheduler Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-124193](/vuln.html?cve=2026-124193) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Telephony Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125517](/vuln.html?cve=2026-125517) | No | No | - | - | Important | 6.3 | 5.5 |
| [CVE-2026-128151](/vuln.html?cve=2026-128151) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Telephony Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-137208](/vuln.html?cve=2026-137208) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Text Shaping Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-141671](/vuln.html?cve=2026-141671) | No | No | - | - | Critical | 8.8 | 7.7 |
| Windows USB Audio Class driver (usbaudio.sys) Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-139918](/vuln.html?cve=2026-139918) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows USB Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122285](/vuln.html?cve=2026-122285) | No | No | - | - | Important | 6.8 | 5.9 |
| [CVE-2026-122616](/vuln.html?cve=2026-122616) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-131675](/vuln.html?cve=2026-131675) | No | No | - | - | Important | 6.6 | 5.8 |
| [CVE-2026-145263](/vuln.html?cve=2026-145263) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows USB Driver Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122281](/vuln.html?cve=2026-122281) | No | No | - | - | Important | 4.3 | 3.8 |
| [CVE-2026-124167](/vuln.html?cve=2026-124167) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows USB Hub Driver Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122824](/vuln.html?cve=2026-122824) | No | No | - | - | Important | 4.6 | 4.0 |
| [CVE-2026-122833](/vuln.html?cve=2026-122833) | No | No | - | - | Important | 4.6 | 4.0 |
| Windows USB Serial Driver Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-125484](/vuln.html?cve=2026-125484) | No | No | - | - | Important | 6.4 | 5.6 |
| Windows Universal Disk Format File System Driver (UDFS) Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125561](/vuln.html?cve=2026-125561) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-128185](/vuln.html?cve=2026-128185) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-142671](/vuln.html?cve=2026-142671) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Universal Disk Format File System Driver (UDFS) Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-125543](/vuln.html?cve=2026-125543) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-142717](/vuln.html?cve=2026-142717) | No | No | - | - | Important | 4.6 | 4.0 |
| Windows Universal Disk Format File System Driver (UDFS) Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-142715](/vuln.html?cve=2026-142715) | No | No | - | - | Important | 6.8 | 5.9 |
| Windows Universal Plug and Play (UPnP) Device Host Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-135303](/vuln.html?cve=2026-135303) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Universal Plug and Play (UPnP) Device Host Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-142746](/vuln.html?cve=2026-142746) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Update Stack Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-122533](/vuln.html?cve=2026-122533) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Update Stack Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122284](/vuln.html?cve=2026-122284) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122891](/vuln.html?cve=2026-122891) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-126509](/vuln.html?cve=2026-126509) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-126514](/vuln.html?cve=2026-126514) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-145698](/vuln.html?cve=2026-145698) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Update Stack Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122523](/vuln.html?cve=2026-122523) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows User Manager Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122737](/vuln.html?cve=2026-122737) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122846](/vuln.html?cve=2026-122846) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-125532](/vuln.html?cve=2026-125532) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows User Manager Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-122546](/vuln.html?cve=2026-122546) | No | No | - | - | Important | 5.5 | 4.8 |
| [CVE-2026-125577](/vuln.html?cve=2026-125577) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows User Profile Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-123397](/vuln.html?cve=2026-123397) | No | No | - | - | Important | 4.7 | 4.1 |
| Windows VBScript Engine Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-144363](/vuln.html?cve=2026-144363) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows WLAN AutoConfig Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-131677](/vuln.html?cve=2026-131677) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Web Platform Storage Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122682](/vuln.html?cve=2026-122682) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Web Threat Defense User Service Tampering Vulnerability | | | | | | | |
| [CVE-2026-126529](/vuln.html?cve=2026-126529) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Wi-Fi Direct Services Connection Manager Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-132565](/vuln.html?cve=2026-132565) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Wi-Fi Direct Services Connection Manager Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-127967](/vuln.html?cve=2026-127967) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Wi-Fi Driver Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-125596](/vuln.html?cve=2026-125596) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Win32K Denial of Service Vulnerability | | | | | | | |
| [CVE-2026-128289](/vuln.html?cve=2026-128289) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows Win32k Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122711](/vuln.html?cve=2026-122711) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122739](/vuln.html?cve=2026-122739) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122801](/vuln.html?cve=2026-122801) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122840](/vuln.html?cve=2026-122840) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-125527](/vuln.html?cve=2026-125527) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows WinHTTP Spoofing Vulnerability | | | | | | | |
| [CVE-2026-145321](/vuln.html?cve=2026-145321) | No | No | - | - | Important | 6.5 | 5.7 |
| Windows WinHTTP Tampering Vulnerability | | | | | | | |
| [CVE-2026-122834](/vuln.html?cve=2026-122834) | No | No | - | - | Important | 2.5 | 2.2 |
| Windows Wired AutoConfig Service Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-122649](/vuln.html?cve=2026-122649) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Wireless Networking Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122626](/vuln.html?cve=2026-122626) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Work Folder Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-137211](/vuln.html?cve=2026-137211) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows Work Folder Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-137214](/vuln.html?cve=2026-137214) | No | No | - | - | Important | 5.9 | 5.2 |
| Windows Work Folders Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-135307](/vuln.html?cve=2026-135307) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Workstation Service Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-126511](/vuln.html?cve=2026-126511) | No | No | - | - | Important | 7.0 | 6.1 |
| Windows Workstation Service Information Disclosure Vulnerability | | | | | | | |
| [CVE-2026-139913](/vuln.html?cve=2026-139913) | No | No | - | - | Important | 5.5 | 4.8 |
| Windows Workstation Service Security Feature Bypass Vulnerability | | | | | | | |
| [CVE-2026-142720](/vuln.html?cve=2026-142720) | No | No | - | - | Important | 3.3 | 2.9 |
| Windows exFAT File System Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122566](/vuln.html?cve=2026-122566) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122591](/vuln.html?cve=2026-122591) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-122853](/vuln.html?cve=2026-122853) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-122951](/vuln.html?cve=2026-122951) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-142724](/vuln.html?cve=2026-142724) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-145331](/vuln.html?cve=2026-145331) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows iSCSI Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-127953](/vuln.html?cve=2026-127953) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-135304](/vuln.html?cve=2026-135304) | No | No | - | - | Important | 7.8 | 6.8 |
| [CVE-2026-135306](/vuln.html?cve=2026-135306) | No | No | - | - | Important | 7.8 | 6.8 |
| Windows iSCSI Remote Code Execution Vulnerability | | | | | | | |
| [CVE-2026-70061](/vuln.html?cve=2026-70061) | No | No | - | - | Important | 8.1 | 7.1 |
| Winlogon Elevation of Privilege Vulnerability | | | | | | | |
| [CVE-2026-122590](/vuln.html?cve=2026-122590) | No | No | - | - | Important | 7.0 | 6.1 |
| [CVE-2026-145704](/vuln.html?cve=2026-145704) | No | No | - | - | Important | 7.8 | 6.8 |

--

Johannes B. Ullrich, Ph.D. , Dean of Research,
[SANS.edu](https://sans.edu)

[Twitter](https://jbu.me/164)
|

Keywords:
[microsoft patch tuesday](/tag.html?tag=microsoft patch tuesday)

[0 comment(s)](/diary/Microsoft+Patch+Tuesday+December+2026/33588/#comments)

Click
[HERE](https://www.sans.org/profiles/dr-johannes-ullrich)
to learn more about classes Johannes is teaching for SANS

* [previous](/diary/33584)
* [next](/diary/33592)

### Comments

[Login here to join the discussion.](/login)



[Top of page](#)

×

![modal content]()

[Diary Archives](/diaryarchive.html)
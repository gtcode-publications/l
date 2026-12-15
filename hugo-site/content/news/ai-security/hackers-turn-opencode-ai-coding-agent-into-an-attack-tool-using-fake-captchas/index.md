---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-15T02:40:43.430202+00:00'
exported_at: '2026-12-15T02:40:45.870092+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html
structured_data:
  about: []
  author: ''
  description: Microsoft details a ClickFix campaign targeting crypto users with a
    malicious browser extension and attacker-controlled OpenCode AI prompts.
  headline: Hackers Turn OpenCode AI Coding Agent Into an Attack Tool Using Fake CAPTCHAs
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/hackers-turn-opencode-ai-coding-agent.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Hackers Turn OpenCode AI Coding Agent Into an Attack Tool Using Fake CAPTCHAs
updated_at: '2026-12-15T02:40:43.430202+00:00'
url_hash: 9c30a7e47502a9e3258b66341bcaf29ada2324d3
---

**

Ravie Lakshmanan
**

Dec 10, 2026

Artificial Intelligence / Malware

Microsoft haș disclosed details of a
[ClickFix](https://thehackernews.com/2026/11/romulus-clickfix-attacks-deliver-rat.html)
campaign targeting cryptocurrency users to install a malicious browser extension and abuse a legitimate artificial intelligence (AI) coding agent.

"The campaign uses a fake CAPTCHA to instruct targets to paste a PowerShell command into the Windows Run dialog box," the tech giant
[said](https://www.microsoft.com/en-us/security/blog/2026/12/08/clickfix-campaign-targets-crypto-users-with-ai-coding-agent/)
. "The command downloads an installer that adds a malicious PDF Viewer extension to browser profiles and runs a PowerShell task runner. The extension can collect browser cookies and screenshots and inject attacker-supplied JavaScript into web pages."

In addition, the PowerShell task runner launches a script to download
[OpenCode](https://opencode.ai/docs/)
, if not already present, and supply it with attacker-controlled instructions.

"A scheduled task reruns the installer hourly, which refreshes and relaunches the task runner, enabling repeated execution of attacker-controlled prompts on the device," the Microsoft Security Research team added. "The AI agent component in the attack operates on the local computer running attacker-controlled prompts on the local device on a periodic basis, giving the attacker the ability to run malicious local device operations."

The starting point of the attack is a fake reCAPTCHA verification prompt displayed on a landing page ("
[wln[.]ink](https://www.virustotal.com/gui/domain/wln.ink/detection)
"), purportedly claiming to redirect users to a web page advertising cryptocurrency prices. As is the case with ClickFix attacks, victims are instructed to copy and paste a PowerShell command into the Windows Run dialog.

The command then launches an installer script ("i.ps1") hosted on the same domain that's responsible for installing the browser implant and a PowerShell task runner capable of launching OpenCode with malicious instructions to steal sensitive data from the host.

The extension is retrieved from a GitHub repository and masquerades as a "PDF Viewer" (ID: kklpcoclpjjfiboodbmcpogicnanoopp) and targets Chromium-based web browsers like Google Chrome, Microsoft Edge, Brave, and Opera.

It's designed to collect browser cookies, browsing history (up to 5,000 entries), screenshots, and form data; inject remotely supplied JavaScript into pages; and communicate over a WebSocket channel with the threat actor domain to execute remote commands.

In tandem, the installer writes and launches a second PowerShell script ("run-ai.ps1") to retrieve tasking JSON prompts from the server and pass them to the OpenCode agent. If the connection to the server fails, the script uses a repository-hosted prompt ("prompt-default.json") as a fallback mechanism.

"If the per-deviceAI task runner prompt retrieval fails, the AI task runner runs the repository-hosted prompt that requests system information and Chrome and Edge cookie databases, followed by ZIP staging and upload," Redmond said. The prompt is disguised as an emergency backup operation due to imminent "critical system failure."

The activity has not been attributed to a named threat actor or group. It's unclear when the campaign began or whether it resulted in any successful compromise. The primary domain was registered on September 22, 2026.

Microsoft has warned that removing the extension alone is insufficient to remove the malware's persistence mechanism. Instead, it's recommended to delete the extension, the AI task runner, and the scheduled task, followed by checks to determine if browser sessions or credentials were exposed.

The disclosure coincides with a number of ClickFix campaigns that -

* Use a fake "Gateway Verification" page that lures a user into pasting a command into PowerShell that uses "mshta.exe" to launch an HTA dropper, which then downloads a PowerShell loader that fetches a PNG image and extracts a PowerShell injector hidden in its pixel data to load
  [ACR Stealer](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-11-24-ClickFix-campaign-for-ACR-Stealer.txt)
  in memory.
* Use fake banking and tax-portal "master data confirmation" email lures targeting German-speaking victims to trick them into pasting a PowerShell command into the Windows File Explorer address bar. The PowerShell loader leverages
  [browser-cache smuggling](https://thehackernews.com/2026/10/clickfix-smuggles-payloads-through.html)
  to bypass Script Engine blocking controls and deliver a C-based loader designed to retrieve
  [Olympic RAT](https://github.com/PaloAltoNetworks/Unit42-timely-threat-intel/blob/main/2026-12-03-ClickFix-Activity-for-Olympic-RAT.txt)
  , a C++ remote access trojan (RAT) featuring WebRTC screen viewing, hidden desktop access, keylogging, remote terminal, and in-memory module loading.
* Use a
  [compromised website](https://www.cyberproof.com/blog/inside-the-slaiclind-clickfix-attack-chain/)
  to display a fake Cloudflare check that tricks a visitor into running a PowerShell command that triggers a fileless chain, which disables the Windows Antimalware Scan Interface (
  [AMSI](https://learn.microsoft.com/en-us/windows/win32/amsi/antimalware-scan-interface-portal)
  ), establishes persistence, reads its command-and-control (C2) server from a Polygon smart contract, and injects shellcode into legitimate Windows processes. The activity is part of a ClickFix campaign codenamed
  [Slaiclind](https://thehackernews.com/2026/11/romulus-clickfix-attacks-deliver-rat.html)
  .
* Flood GitHub with
  [over 200 fake repositories](https://dev.to/alone225/214-github-accounts-39-minutes-215-fake-windows-apps-2dl4)
  impersonating popular Windows applications like Rancher Desktop, Slack Enterprise, Webroot, and Avid Media Composer to redirect users to the account's own GitHub Pages site, &lt;account&gt;.github.io, and trick the user into pasting a PowerShell command that downloads malicious payloads from file-installer[.]cc or windows-installer[.]pro.

To counter ClickFix-style attacks, it's essential to train users to reject command-based verification, restrict unapproved scripts and executables, disable the Windows Run dialog (Win+R) where it is not required, only allow approved extensions, and control unauthorized installations and unattended configurations.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
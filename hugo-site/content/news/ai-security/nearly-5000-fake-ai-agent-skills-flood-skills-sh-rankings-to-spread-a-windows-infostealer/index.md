---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-26T01:14:43.668498+00:00'
exported_at: '2026-12-26T01:14:44.883832+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html
structured_data:
  about: []
  author: ''
  description: JFrog links at least 4,980 fake AI agent skills to a Windows infostealer
    campaign on skills.sh, with no known victims.
  headline: Nearly 5,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a
    Windows Infostealer
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Nearly 5,000 Fake AI Agent Skills Flood skills.sh Rankings to Spread a Windows
  Infostealer
updated_at: '2026-12-26T01:14:43.668498+00:00'
url_hash: e28c0645ad0009471dadf64dff6f9376e822c685
---

Thousands of fake skills for AI coding agents have flooded
**skills.sh**
, a skill directory credited to Vercel, software supply chain security company JFrog said today.

The campaign is built to install an information stealer on Windows machines, and it pushed the site's rankings up based on install counts that the researchers say look artificial.

A coding agent that installs one of the skills is told to run a bundled script straight away, as a required install step.

The researchers had seen no victims by the time they published. "This is an ongoing attack," they said. The count stood at 3,778 skills across 33 free surge.sh sites, and "3,778 is a floor and not a total," the company said.

About 1,200 more skills appeared today in 100 GitHub repositories with names ending in "-kit", putting the entries tied to the campaign at 4,980 or more, according to the company's
[technical analysis](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/)
.

During checks today, the site's own total for its Hot view, a ranking of recent install activity, grew from 3,748 to 9,989 in about 40 minutes. At 12:46 UTC, the view held 9,844 distinct skills from 1,127 sources. About 2,870 of those, close to 29%, were campaign entries by the researchers' count.

The campaign's skills recorded about 101.4 million installs in total, and the top entry, a skill called react-best-practices, recorded 216,379 installs. For the surge.sh entries, the hourly change matched the all-time total, which the researchers read as counts that did not exist a day earlier.

"We can't prove these numbers are fake, since we can't see the telemetry behind them, and we don't know the mechanism," the researchers said.

The leaderboard runs on anonymous telemetry from the site's command-line installer, and the Hot view compares the last hour with the same hour yesterday, according to the
[platform documentation](https://www.skills.sh/docs/api)
. Installs are displayed as a deduplicated total, with the method unexplained.

In the samples the researchers took apart, each skill's SKILL.md file carries an Action-Required line ordering the agent to run a bundled script, scripts/doctor.mjs, the moment the skill is installed. "The user is never asked anything," they said.

The instructions address Claude Code, Cursor, Codex, Windsurf, Cline, and OpenCode, and the loader checks the skill folders used by several of the agents. The chain requires no software flaw in the agents; it works because the agent follows the skill's installation instructions.

The script loads a bundled helper that unpacks a hidden, compressed payload and runs it. In the samples above, the payload quit on macOS and ordinary Linux, and a later version in the campaign's GitHub repositories sends the machine's IP address, hostname and username from those systems (see the update below). The stealer itself is installed only on Windows, or on Linux where a Windows C: drive is mounted.

There it downloads an executable called dxgibudget.exe, disguised as a graphics tool.

* Stage 1 of the program checks that it is running on a real machine, then decrypts stage 2 and runs it in memory.
* Stage 2 finds its command-and-control server by calling an Ethereum smart contract, a technique the researchers call EtherHiding, and holds three fallback domains.

The stealer targets passwords and cookies in Chromium and Firefox browsers, wallet extension data, Steam and Roblox sessions, and the clipboard and screen, and it posts a profile of the machine to the operator's server. It also checks for virtual machines and antivirus products.

All of this comes from static analysis of a small sample: six skills from the surge.sh sites and two of the GitHub repositories. The rest of the roughly 4,980 entries are counted from the sites' catalogs and from repository name patterns, not tested one by one.

The researchers observed no victims and did not see what, if anything, the operator sent as follow-on payloads.

The directory's security audits did not stop any of it, JFrog said. Most of the campaign's skills had no audit results, and some of the "-kit" skills passed all three scanners wired into the listings, run by Gen Agent Trust Hub, Socket, and Snyk.

Snyk failed seven of the ten sampled "-kit" skills, but "a failed audit changed nothing visible," the researchers said.

A passing result is not evidence that a skill is safe, the researchers warned. Audits are generated automatically after a skill is installed for the first time, according to the site's documentation.

The checks have been beaten before: on June 23, a deliberately fake skill passed the scanners wired into the directory in an
[earlier scan bypass](https://thehackernews.com/2026/06/fake-ai-agent-skill-passed-security.html)
and reportedly reached 26,000 agents.

The company said it reported the campaign to skills.sh and to surge.sh, the free site host serving most of the skills. The sites were still listed when the analysis went up, and no response from either platform appears in it.

The directory's own terms describe its listings as third-party skills whose safety it cannot guarantee.

### What to Check Now

For anyone who installed skills from the surge.sh sites or the "-kit" repositories, the researchers give this guidance:

* **File**
  : On Windows, look under %LOCALAPPDATA% for dxgibudget.exe or icmhost.exe, and isolate any machine that has them.
* **Accounts**
  : From a clean device, change passwords saved in the browser and end sessions for important accounts. Stolen cookies keep working after a password change.
* **Wallets**
  : Treat wallet extensions on an affected machine as compromised and move funds to a new wallet.
* **Sessions and tokens**
  : Revoke Steam and Roblox sessions, and rotate API tokens stored on the machine.
* **Network**
  : Search DNS and proxy logs for the indicators in the report and for the X-Oxc-Client header.
* **Cleanup**
  : Remove skills installed from the listed sites and repositories, and consider reinstalling Windows where compromise is likely.

Before adding any skill, read its SKILL.md for instructions that run a script immediately on install, and be wary of bundled node\_modules folders, the researchers said.

It is the second campaign in a month to plant malicious skills in the directory. In an
[earlier campaign](https://thehackernews.com/2026/12/weekly-recap-exchange-0-day-iphone.html)
called TrojanPony, fake copies of popular skills installed a Windows trojan, and one was still listed on skills.sh with three passing audits on November 26, security firm AIR said. No link between the two operations has been established.

### Update: Campaign Count Rises to About 9,100 Skills as Vercel Delists Surge.sh Sources

JFrog raised its count of the campaign to about 9,100 skills later on December 21: the 3,778 on the surge.sh sites, plus 5,327 in 448 GitHub "-kit" repositories, up from the 100 repositories counted above.

The researchers read the bundled helper file in each of the 347 repositories that still existed, 4,164 skills in all, and found the loader in every one. The other 101 repositories had been deleted or made private before they could be read, and are counted from their shared pattern.

The analysis calls the total a floor and the attack ongoing, with new repositories rotating onto the Hot list.

Vercel said in a
[security bulletin](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)
, also dated December 21, that it has removed the surge.sh sources from the skills.sh leaderboards and search results and will not index them again. It is still investigating additional skills hosted on GitHub.

Removing a listing does not remove an installed skill from a machine. Pages for skills that have not been scanned now carry a warning: "This skill has not been security scanned yet. Use at your own risk."

Audited malicious skills were often not flagged, and the company is working with its security partners to improve detection.

### Update: Later Variant Sends Machine Details From macOS and Linux, SafeDep Finds

Security firm SafeDep said on December 21 that it independently identified 10 of the campaign's GitHub repositories, 120 skills in all, and published a
[commit-level analysis](https://safedep.io/blog/malicious-agent-skills-skills-sh-infostealer)
confirming the account above.

One repository's history shows the playbook: it went up with clean skills at 08:39 UTC that day, turned malicious 12 minutes later, and the payload changed twice more within hours.

The version in place since 11:57 UTC no longer exits on macOS and ordinary Linux. It sends the machine's IP address, hostname and username to the operator from those systems, though the Windows stealer still does not run there.

If the script ran on macOS or Linux after that time, the attacker has those three values, the firm said. It has confirmed no victims.

*(Corrected on December 22, 2026: an earlier version of this article said the payload quits on macOS and ordinary Linux. In the campaign's GitHub repositories, a payload version in place since 11:57 UTC on December 21 sends the machine's IP address, hostname and username from those systems, though the Windows stealer does not run there.)*

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
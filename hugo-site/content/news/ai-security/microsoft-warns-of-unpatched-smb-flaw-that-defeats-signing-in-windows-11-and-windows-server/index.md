---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2027-01-01T18:12:52.344578+00:00'
exported_at: '2027-01-01T18:12:53.836146+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html
structured_data:
  about: []
  author: ''
  description: Microsoft warns an unpatched Windows SMB signing flaw could let attackers
    who intercept AES-GMAC sessions alter files the user can access.
  headline: Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows
    11 and Windows Server
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/microsoft-warns-of-unpatched-smb-flaw.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Microsoft Warns of Unpatched SMB Flaw That Defeats Signing in Windows 11 and
  Windows Server
updated_at: '2027-01-01T18:12:52.344578+00:00'
url_hash: 380b317eaf5559ca6f24f4aafb92ea60ff9c1e2c
---

**Windows 11**
and
**Windows Server**
carry an unpatched flaw in
**SMB**
signing, the protection meant to stop file-sharing traffic from being tampered with in transit, Microsoft warned yesterday.

An attacker who can intercept a session signed with the AES-GMAC algorithm could forge session traffic and read, change, or delete any files the signed-in user can access, without having an account on the server.

"Microsoft is developing a security update," the company said in its advisory, which lists three temporary options for administrators. Systems that run SMB over RDMA should use only one of them: requiring SMB encryption.

The reason is a second, older bug. Using any signing algorithm other than AES-GMAC on an RDMA system can crash Windows with a stop error (Bug Check 0x27), the company said, and a separate fix for that is planned.

Disabling SMB Multichannel is not an option for those systems either, because SMB Direct, the feature that carries SMB over RDMA, needs Multichannel to work.

The
[security advisory](https://msrc.microsoft.com/update-guide/vulnerability/ADV260003)
lists five Windows 11 releases, versions 23H2 through 26H2, and Windows Server 2022 and 2025, including Server Core installations, as affected. The flaw, tracked as
**CVE-2026-126983**
, is rated 7.4 on the CVSS scale and classed as spoofing.

When it published the advisory, the company said the flaw had been publicly disclosed but had not been exploited, and it rated exploitation as less likely. No reports of attacks have surfaced elsewhere either.

The weakness sits in how AES-GMAC builds the one-time value, called a nonce, that each signature depends on. The nonce is derived from the SMB message ID, and message IDs reset when a session is bound to an additional connection via SMB Multichannel, while the binding retains the session's existing signing key. The same nonce is then used twice with the same key.

Two signatures that share a key and a nonce let an interceptor recover enough key material to forge valid signatures for the rest of the session, so mandatory signing no longer protects it.

Several current editions require signing by default: Windows 11 24H2 Enterprise, Pro, and Education enforce it for both inbound and outbound connections, and Windows Server 2025 requires it for outbound connections, per the company's
[signing requirements documentation](https://learn.microsoft.com/en-us/windows-server/storage/file-server/smb-signing)
. Traffic under enforced SMB encryption stays protected against forgery, the company says.

The flaw has been public since December 10, when the Samba project shipped fixes for it in
[security releases](https://lists.samba.org/archive/samba-announce/2026/000742.html)
4.25.3, 4.24.10 and 4.23.14, 13 days before the Windows advisory. The project maintains the open-source SMB software that runs on Linux servers and storage appliances, and the flaw is present in every release from 4.15.0 up to those fixes.

The session-binding nonce reuse is a problem of the SMB 3.1.1 protocol itself, the project said in its
[technical advisory](https://www.samba.org/samba/security/CVE-2026-126983.html)
: "other implementations, including Windows, are affected as well. It was reported to Microsoft." It scores the flaw 8.1, above the company's 7.4, because its calculation counts an availability impact too.

The project's fix removes AES-GMAC entirely, since the flaw cannot be repaired without a protocol change, and falls back to AES-CMAC by default. Unpatched installations can remove AES-128-GMAC from their configured signing algorithms as a workaround. A configuration that lists it as the only algorithm is left unable to make SMB2 and SMB3 connections after the update.

Updating a Samba package does not fix Windows, so networks that run both have two fixes to track.

A proof of concept was discussed publicly during a review of SMB signing code for the Linux kernel, and the project credits researcher Ian Bridges for it, along with reports from OpenAI Security Research, James Burton, and Michail Andreas Michalopoulos.

The patches and advisory came from Stefan Metzmacher of SerNet and the Samba team, and Microsoft's acknowledgments name Metzmacher and Dave Aitel of OpenAI.

### What Administrators Can Do Now

The advisory's first step is an inventory: identify which systems negotiate AES-GMAC signing and, separately, which use SMB over RDMA, because the answers determine which of the three options is safe to apply.

* **Require SMB encryption.**
  The change takes effect immediately, and a restart is recommended to cover existing sessions. Both ends need SMB 3.0 or later, so older clients that cannot encrypt lose access to encrypted shares. This is the only option supported with SMB over RDMA.
* **Remove AES-GMAC from the signing algorithm order.**
  Connections then negotiate AES-CMAC instead. A restart is required, signing throughput drops somewhat on large transfers, and the change must stay off RDMA systems because of the crash risk above.
* **Disable SMB Multichannel.**
  The change takes effect immediately; again, a restart is recommended for existing sessions. SMB falls back to one connection per session, which costs performance on systems with several network adapters and switches SMB Direct off.

Where none of the three can be applied yet, the remaining advice is to restrict SMB traffic on TCP port 445 to trusted network segments, which makes interception harder but does not remove the flaw.

Once the update ships, the advisory says to install it and then review whether the temporary changes should stay. It gives no release date so far.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
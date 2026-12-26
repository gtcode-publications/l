---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-26T00:43:44.498664+00:00'
exported_at: '2026-12-26T00:43:46.011088+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html
structured_data:
  about: []
  author: ''
  description: Google Project Zero triggered a critical Linux TCP flaw on a modified
    kernel without MPTCP, showing that disabling MPTCP is not a complete defense.
  headline: Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath
    TCP
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/google-finds-new-way-to-trigger.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Google Finds New Way to Trigger Critical Linux Kernel Flaw Without Multipath
  TCP
updated_at: '2026-12-26T00:43:44.498664+00:00'
url_hash: a325a7c33da245ba81201847069f17c97daa544c
---

A critical flaw in the Linux kernel's TCP code has been triggered over a single ordinary TCP connection, in a lab test that
**Google Project Zero**
researcher Jann Horn published yesterday.

The result shows that a server is not out of the flaw's reach just because Multipath TCP is switched off.

A kernel fix has been available since October. Horn ran the test on a modified kernel that widened the flaw's timing window, and his report does not claim the technique is practical for real attacks.

The flaw, tracked as
**CVE-2026-98432**
, is a race in the code that sets up new IPv4 TCP connections. The kernel hands a connection request's IP options to the new socket without copying them, and a badly timed retransmission can leave one processor core reading those options after another has freed them, a bug type called a use-after-free.

The bug has been present since kernel version 4.4, which means unpatched systems going back years carry it wherever they accept inbound IPv4 TCP connections. The kernel team rates it 9.8 out of 10 on the CVSS scale.

**Multipath TCP**
, or
**MPTCP**
, is an optional feature that lets a single connection use multiple network paths at once, and until this week, it was the main publicly discussed route to the flaw.

In Anthropic's
[October demonstration](https://thehackernews.com/2026/10/anthropics-unreleased-ai-model-chains.html)
, the AI company said on October 27 that an exploit built by one of its models used the flaw to run commands as root, without a login or user action, on a server with an MPTCP listener.

A broader warning came two days later. The Go programming language's security team said in its
[October announcement](https://groups.google.com/g/golang-announce/c/PCoQcdxoScw/m/aD-MgXEvAAAJ)
that the "underlying bug is not specific to MPTCP" and that systems with no MPTCP listener may be open to similar attacks.

Red Hat says the same in stronger terms in a bulletin updated December 5: turning MPTCP off is not a complete defense, the feature is not needed to reach the bug, and Red Hat Enterprise Linux is still vulnerable even though it ships with MPTCP disabled.

Horn's
[technical analysis](https://projectzero.google/2026/12/linux-ip-concurrency.html)
shows how a single connection can end up handled by two processor cores at once, the condition the flaw needs.

Network cards spread incoming traffic across processor cores using receive-side scaling, or RSS, which normally keeps all of a connection's packets on one core by sorting them by their addresses and ports.

Fragmented packets carry no port numbers, and on the card he tested, a Broadcom model with two receive queues, they were sorted by address alone and could land on a different core.

His test program opened a connection to a server's SSH service, then sent a duplicate connection request split into IP fragments, putting two cores to work on the same connection simultaneously.

A memory-error detector called KASAN then recorded the kernel reading freed memory in its IPv4 options code, the same use-after-free the October patch fixes. The memory had been freed by an SSH server child process exiting, which had to happen inside the race window for the error to fire.

The setup was tuned to make the race easy to hit. He ran kernel 7.2.9, one release below the fixed 7.2.10, with KASAN enabled, and he patched a 200-millisecond delay into the vulnerable code to keep the race window open.

His goal was "not to explore how feasible it is to exploit this bug in practice," he wrote, and the report claims no attacks and no code execution.

### What to Do Now

The answer has not changed since October: run a kernel that contains the
[kernel fix](https://github.com/torvalds/linux/commit/e3f33b0a1d89d738e2b913dab519226eaf76e15b)
. The
[CVE record](https://raw.githubusercontent.com/CVEProject/cvelistV5/main/cves/2026/98xxx/CVE-2026-98432.json)
lists the first fixed stable releases as 5.10.272, 5.15.223, 6.1.190, 6.6.159, 6.12.113, 6.18.56, and 7.2.10, with the mainline fix in 7.3.

Distribution kernels carry the fix under their own version numbers:

* **Ubuntu:**
  5.15.0-203.213 for 22.04 LTS, 6.8.0-149.149 for 24.04 LTS, and 7.0.0-43.43 for 26.04 LTS, per the distribution's
  [package status](https://ubuntu.com/security/CVE-2026-98432)
  page and
  [update notice](https://ubuntu.com/security/notices/USN-9018-1)
  . Older LTS releases get the fix through Ubuntu Pro.
* **Debian:**
  6.1.190-1 for Debian 12 and 6.12.113-1 for Debian 13 first carried the fix, per the project's
  [security tracker](https://security-tracker.debian.org/tracker/CVE-2026-98432)
  . On Debian 12 the fixed kernel comes from the security archive, not the base release.
* **Red Hat Enterprise Linux:**
  match the installed release to its kernel update through Red Hat's
  [security bulletin](https://access.redhat.com/security/vulnerabilities/RHSB-2026-016)
  .

Installing the package is not enough on its own: the host must be rebooted into the new kernel. On Ubuntu, the fixed kernels carry a new version number, so third-party kernel modules need to be rebuilt, which a standard upgrade normally handles on its own.

A host that was marked safe because MPTCP was off, or because a scan found no MPTCP listener, is no safer than any other unpatched machine and needs the same kernel check.

Where a reboot cannot happen yet, Red Hat describes an nftables rule that drops incoming IPv4 TCP packets carrying IP header options. The rule reduces exposure without fully preventing exploitation, can break traffic that uses those options, and on OpenShift does not cover traffic between pods, so the kernel update remains the only complete fix.

What the test leaves open is how often this race fires on an unmodified kernel under real traffic, and whether an attacker could turn the route into code execution.

The kernel project, the distributors, or the researchers involved have reported no attacks using it.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
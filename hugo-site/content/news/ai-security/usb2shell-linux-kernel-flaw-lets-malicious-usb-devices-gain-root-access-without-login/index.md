---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-14T03:12:03.735917+00:00'
exported_at: '2026-12-14T03:12:05.313089+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html
structured_data:
  about: []
  author: ''
  description: Drivesec demonstrated root command execution on an unpatched Linux
    system using a crafted USB device without requiring user login.
  headline: USB2Shell Linux Kernel Flaw Lets Malicious USB Devices Gain Root Access
    Without Login
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/usb2shell-linux-kernel-flaw-lets.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: USB2Shell Linux Kernel Flaw Lets Malicious USB Devices Gain Root Access Without
  Login
updated_at: '2026-12-14T03:12:03.735917+00:00'
url_hash: a9d6daf829dcd9a00b129ba680ebf6b261416130
---

A crafted USB device can make an unpatched Linux machine run an attacker's command as root, without anyone logging in, mounting a drive, or clicking anything, researchers at
**Drivesec**
showed yesterday.

The flaw, dubbed "
**USB2Shell**
," is in the Linux kernel, which scans a USB storage device the moment it is plugged in, before anyone signs in. It was fixed in the kernel in September and published as
**CVE-2026-98232**
in October, so only machines that have not taken the update are exposed.

The researchers ran the attack on one test machine, where it did not always work, and no real-world attacks have been found.

The flaw is in the kernel's SCSI core, in a function that turns on a storage feature called Command Duration Limits. When a USB device claims to be an ATA disk that supports the feature, the kernel copies information from the device into a small buffer on its stack. It uses the length values the device itself provides and does not check them against the buffer size.

Because this happens during the automatic scan that runs the moment a device is connected, a locked screen, a logged-out session, or a rule against mounting unknown drives does not stop it. The device is already talking to privileged kernel code before any of those protections apply.

A device that lies about those lengths can read up to 64 bytes of kernel stack memory and change a single byte of it, according to the
[kernel advisory](https://kernel.googlesource.com/pub/scm/linux/security/vulns/%2B/c235e20e44289ffce76b52cadddacecf2ca610cc/cve/published/2026/CVE-2026-98232.mbox)
.

On their test machine, the researchers turned that single-byte change into the ability to write to any location in kernel memory. They defeated KASLR, which randomizes where kernel code sits so attackers cannot predict it, built fake kernel data structures, and made the device's chosen command run as root the moment it was unplugged.

The flaw was introduced in Linux 6.5 and is present in every release from 6.5 onward until the fix is applied. A system is only exposed if it has USB mass storage support, via the usb-storage or uas driver, and a USB port that someone can reach.

The researchers'
[technical write-up](https://usb2shell.com/)
describes running the attack against a Debian machine running kernel 6.12.22, with KASLR switched on, using a Cynthion, a small programmable USB tool.

There is no published success rate. "While the exploit is probabilistic, no crash is triggered on failed executions," the researchers say, meaning a failed attempt does not crash the machine, and the attacker can try again.

Those upstream numbers do not map cleanly onto what distributions ship, because distributions backport both features and fixes. Debian's standard version 12 kernel never contained the flawed code, according to its
[security tracker](https://security-tracker.debian.org/tracker/CVE-2026-98232)
, while Red Hat delivered the fix in a kernel it numbers 5.14. Check your own distribution rather than relying on the upstream number.

### What to Do

Update to a kernel that includes the fix, or backport the upstream
[fix commit](https://git.kernel.org/stable/c/3d676e458fe0c566f5a62753dc696b6a862fc412)
. If you cannot update right away:

* Stop the usb-storage and uas drivers from loading on machines that do not need to read USB storage.
* Require devices to be approved before the kernel loads a driver for them, using USB allow-listing such as USBGuard or the authorized\_default=0 setting.

The researchers offer a script to check a system, but it can miss fixes a vendor has backported, so treat its result as a hint rather than proof.

The bug was first flagged not by a person but by Sashiko, an AI code-review system Google built for the Linux kernel and gave to the Linux Foundation. Sashiko reported it on the kernel mailing list. Drivesec says it found the same flaw on its own, wrote the fix, and built the working exploit, and the AI did not write the exploit.

Google says Sashiko has been credited in 528 Linux kernel CVE fixes this year, according to a
[project retrospective](https://cloud.google.com/blog/products/application-development/lessons-from-building-sashiko-an-agentic-code-review-system)
, while cautioning that it is "too early to make strong claims" about how much credit the tool deserves.

On Android, the researchers found only a memory leak, not root. Phone kernels on version 6.6 and newer are affected and hand the device some kernel memory, but the builds the researchers checked, including Google's generic Android kernel and the kernel on a Samsung Galaxy A16, use a compiler check that blocks the memory-changing step.

No attacks using the flaw have been found, and no victims have been identified. The flaw has not been added to the U.S. government's Known Exploited Vulnerabilities catalog as of publication. A physical attack is hard to carry out across many machines, and the fix has been available since September.

The researchers point to equipment where strangers can reach a USB port as the practical concern: self-service kiosks, payment terminals, car infotainment units, EV chargers, and smart-home hubs. None has been shown compromised. They are examples of where an open port matters, not a list of affected products.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
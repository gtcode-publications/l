---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-22T00:56:33.809958+00:00'
exported_at: '2026-12-22T00:56:35.207059+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html
structured_data:
  about: []
  author: ''
  description: GitLab patches critical ExifTool flaw CVE-2026-151084 that could allow
    arbitrary code execution under certain conditions.
  headline: GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution
    via Crafted Images
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/gitlab-patches-critical-exiftool-flaw.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: GitLab Patches Critical ExifTool Flaw That Could Enable Code Execution via
  Crafted Images
updated_at: '2026-12-22T00:56:33.809958+00:00'
url_hash: bcce8936e7bfc936a7a2ef4000600f92477a55f9
---

**

Ravie Lakshmanan
**

Dec 16, 2026

Vulnerability / DevSecOps

GitLab has
[released](https://docs.gitlab.com/releases/patches/patch-release-gitlab-19-6-4-released/)
security updates for Community Edition (CE) and Enterprise Edition (EE) to address a critical flaw in the Image::ExifTool library that could be exploited to execute arbitrary Perl code.

The
[vulnerability](https://www.openwall.com/lists/oss-security/2026/12/13/3)
, tracked as CVE-2026-151084, affects
[Image::ExifTool](https://exiftool.org/ExifTool.html)
versions from 13.20 before 13.68 for Perl.

"This release addresses the security issue CVE-2026-151084, a vulnerability in ExifTool versions from 13.20 before 13.68 that evaluates Perl code from a specially crafted JSON object in image metadata when copying tags," GitLab said in an advisory.

"The fix updates the version of ExifTool bundled with GitLab. This issue has been remediated on GitLab.com, and in GitLab CE/EE versions 19.6.4, 19.5.11, and 19.4.13. In GitLab, under certain conditions, this could have resulted in code execution."

The shortcoming affects the following versions of GitLab CE/EE -

* From 18.7.0 before 19.4.13
* From 19.5 before 19.5.11
* From 19.6 before 19.6.4

GitLab is urging users of all installations running a version affected by the issue to update to the latest version as soon as possible.

For those on self-compiled GitLab installations, GitLab noted that the fix for CVE-2026-151084 updates ExifTool and hardens the ExifTool arguments that GitLab uses. The official GitLab Linux packages and container images already include the patched ExifTool.

Customers on self-compiled installations are advised to upgrade GitLab and ensure their systems use
[ExifTool 13.68 or later](https://metacpan.org/release/EXIFTOOL/Image-ExifTool-13.68/changes)
, which fixes CVE-2026-151084.

GitLab has also
[published](https://gitlab.com/gitlab-security-oss/tldr/-/blob/main/Detections/platforms/GitLab/Vulnerability%20Detections/workhorse_exiftool_strip_perl_error.md)
a threat detection to support customers with self-managed instances that monitors the "Workhorse log for an ExifTool run that failed with a Perl runtime error while Workhorse was removing metadata from an uploaded JPEG or TIFF image."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
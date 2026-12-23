---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-23T01:52:45.372372+00:00'
exported_at: '2026-12-23T01:52:46.044404+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html
structured_data:
  about: []
  author: ''
  description: PHP releases security updates for six vulnerabilities, including four
    potential remote code execution flaws and a privilege escalation bug.
  headline: PHP Patches 5 Critical Flaws, Including Decades-Old Command Execution
    Bugs in Its Apache Module
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/php-patches-four-potential-rce-flaws.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: PHP Patches 5 Critical Flaws, Including Decades-Old Command Execution Bugs
  in Its Apache Module
updated_at: '2026-12-23T01:52:45.372372+00:00'
url_hash: a82e564db209e945f641c3edc275f49c9e378bbb
---

The PHP development team has fixed 15 security flaws across all supported versions of the language, five of them rated critical. Two of the five have been part of PHP's Apache module since 2003 and 2005, according to the advisories published today.

Where a server's setup allows it, each of the two lets an attacker without an account crash a worker process, and command execution has been demonstrated through both.

The fixes are in PHP 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1. "The issues rated CRITICAL require either non-default configuration or uncommon setups," the security team said yesterday, and none of the advisories report attacks using the flaws.

These are the five critical and three high-severity vulnerabilities, along with the project's CVSS 4.0 scores and the conditions required for exploitation:

* **[CVE-2026-151070](https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph)**
  (CVSS score: 9.3) - An SQL command injection vulnerability that can allow an attacker to change the SQL statement that the application runs, and read or modify data in the database and bypass checks that are implemented in SQL. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)
* **[CVE-2026-150630](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r)**
  (CVSS score: 9.2) - A use-after-free vulnerability that can allow an attacker to leverage a reachable application path to cause memory corruption, disclose process memory, or execute arbitrary code with the Apache worker's privileges. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)
* **[CVE-2026-151113](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q)**
  (CVSS score: 9.2) - A use-after-free vulnerability that can allow an attacker to cause a denial-of-service and potentially execute arbitrary code with the worker's privileges. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)
* **[CVE-2026-150691](https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m)**
  (CVSS score: 9.2) - An incomplete cleanup vulnerability that can cause memory corruption after a process is terminated during a compilation. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)
* **[CVE-2026-128988](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp)**
  (CVSS score: 9.2) - An operating system command injection vulnerability that can allow an unauthenticated attacker to run arbitrary commands with the privileges of the PHP process. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, 8.6.1)
* **[CVE-2024-8928](https://github.com/php/php-src/security/advisories/GHSA-626f-5vcj-8h2p)**
  (CVSS score: 8.7) - An uncontrolled resource consumption vulnerability that can allow an unauthenticated remote attacker to make repeated requests that causes startup to fail and leave PHP temporary files on disk, exhausting disk space or available inodes. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)
* **[CVE-2026-150185](https://github.com/php/php-src/security/advisories/GHSA-m3cg-vcm6-v2vc)**
  (CVSS score: 8.7) - An incomplete cleanup vulnerability that can allow an unauthenticated attacker to hang every worker thread and make the application unavailable until the server is restarted. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)
* **[CVE-2026-150739](https://github.com/php/php-src/security/advisories/GHSA-2cjx-4p9f-p5vq)**
  (CVSS score: 8.2) - An allocation of resources without limits or throttling vulnerability that can allow an unauthenticated attacker to keep a PHP worker at full CPU load for a long time, or to make PHP reach the hard memory limit, causing the PHP process to terminate. (Patched in 8.2.37, 8.3.38, 8.4.29, 8.5.14, and 8.6.1)

Both Apache bugs affect only servers that run PHP within the Apache worker process, the setup known as mod\_php. PHP-FPM and PHP-CGI do not use the affected request handling.

The first,
**CVE-2026-151113**
, lets Apache start a second PHP request inside one that is still running, which frees memory the original request keeps using, the project's
[security advisory](https://github.com/php/php-src/security/advisories/GHSA-6mvj-rw88-vq2q)
says.

In the demonstrated attack, a malformed upload request causes Apache to serve an error page that PHP then handles, and commands are run with knowledge of the server's memory layout.

"A complete remote exploit is considered feasible," the advisory says, though the demonstrated approach still needs a way around address randomization, the protection that shuffles where code sits in memory. The bug was introduced in code released in 2005.

The second Apache bug,
**CVE-2026-150630**
, corrupts memory when a script pulled in through virtual() or server-side includes is cut off mid-run, for example by a fatal error or a closed connection.

Command execution was demonstrated in a controlled application with standard memory protections enabled, a
[second advisory](https://github.com/php/php-src/security/advisories/GHSA-q3c8-9r63-7m6r)
says, and the code dates to a 2003 release.

The two injection flaws sit in the escaping functions that applications use to make user input safe for a shell or a database. Where a legacy character set is in play, code that follows the documented pattern can still be attacked.

Where PHP or the system shell uses a legacy multibyte locale such as GBK, Big5, or Shift\_JIS, or Windows runs a double-byte code page, characters the shell treats as commands can hide within multibyte characters and bypass escaping, the
[shell escaping advisory](https://github.com/php/php-src/security/advisories/GHSA-8w5p-3fr7-83xp)
says. The exposed paths include escapeshellcmd() and the additional-parameters argument of mail().

An attacker who can get request data into those paths can run commands as the PHP process user. The flawed code shipped in 2008, in the fix for an earlier escaping flaw,
**CVE-2008-2051**
.

The SQL injection flaw,
**CVE-2026-151070**
, carries the set's highest score at 9.3. Bytes that are not valid
**gb18030**
can break out of strings escaped with mysqli\_real\_escape\_string(), PDO::quote(), or PDO\_MySQL's default emulated prepared statements, and the rest of the input runs as SQL, the
[SQL injection advisory](https://github.com/php/php-src/security/advisories/GHSA-2pc2-jj6q-5rph)
says.

Only connections using the gb18030 character set are affected. Server-side prepared statements and utf8mb4 connections are not, and the flaw, present since 2014, was found by code inspection rather than in an attack. A PDO\_MySQL build that uses the external MySQL client library needs that library updated as well.

The fifth critical flaw,
**CVE-2026-150691**
, leaves stale pointers in OPcache's shared memory when a PHP process is killed mid-compilation, and other workers that follow them crash until PHP restarts. The JIT is off by default; an attacker cannot directly cause the termination, and command execution was not demonstrated, the
[JIT advisory](https://github.com/php/php-src/security/advisories/GHSA-72xx-jh52-448m)
says.

The remaining ten fixes cover three high-severity bugs, including a disk-filling flaw and a shell-escaping hang that can take down every worker thread in thread-safe builds using the same legacy locales, plus seven moderate issues, among them a cross-site scripting bug in PHP-FPM's sample status page.

The upgrade does not replace a copy of that status.html page placed in a document root and must be updated by hand.

Five of the 15 reports, including those for the Apache redirect flaw and the SQL injection flaw, carry GitHub's label indicating they were submitted with AI assistance.

Administrators who cannot update yet have a narrower measure for each flaw: switch Apache error pages to built-in or static responses (ErrorDocument 400 default) instead of PHP-backed ones, avoid virtual() and server-side includes while PHP is running, keep PHP and the shell on a C or UTF-8 locale, move MySQL connections to utf8mb4 or server-side prepared statements, and leave the JIT off.

Updating remains the full fix, and the
[release announcement](https://www.php.net/archive/2026.php#2026-12-17-1)
points to downloads and the changelog for each branch. PHP 8.2 ends security support on December 31, so users should plan to migrate to a newer branch, and versions that have already ended support remain affected, with no fix from the project, per the
[support schedule](https://www.php.net/supported-versions.php)
.

This is the third month in a row with critical PHP fixes. The emergency
[PHP2Shell patches](https://thehackernews.com/2026/10/php-issues-emergency-patches-for-two.html)
on October 21 fixed two flaws that were added to CISA's Known Exploited Vulnerabilities catalog on October 26, and the
[November security release](https://thehackernews.com/2026/11/php-fixes-7-critical-flaws-including.html)
followed. None of today's five flaws appears in that catalog, whose latest update was issued yesterday.

The project flagged the release in an
[advance notice](https://thehackernews.com/2026/12/to-me-my-php-admins-get-ready-for.html)
a day ahead. PHP is the server-side language on 67.3% of websites where it is known, according to a
[usage survey](https://w3techs.com/technologies/details/pl-php)
by W3Techs, and each critical flaw's conditions narrow the practical exposure.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
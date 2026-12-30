---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-30T21:48:31.366342+00:00'
exported_at: '2026-12-30T21:48:33.848167+00:00'
feed: https://isc.sans.edu/rssfeed.xml
language: en
source_url: https://isc.sans.edu/diary/rss/33650
structured_data:
  about: []
  author: ''
  description: 'Wireshark''s Process Metadata Capture, Author: Didier Stevens'
  headline: Wireshark's Process Metadata Capture, (Wed, Dec 23rd)
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://isc.sans.edu/diary/rss/33650
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Wireshark's Process Metadata Capture, (Wed, Dec 23rd)
updated_at: '2026-12-30T21:48:31.366342+00:00'
url_hash: 148d684ced81d1e97a9e922cc60fd1ceb43f0272
---

# [Wireshark's Process Metadata Capture](/forums/diary/Wiresharks+Process+Metadata+Capture/33650/)

**Published**
: 2026-12-23.
**Last Updated**
: 2026-12-23 08:24:03 UTC

**by**
[Didier Stevens](/handler_list.html#didier-stevens)
(Version: 1)

[2 comment(s)](/diary/Wiresharks+Process+Metadata+Capture/33650/#comments)

Wireshark has a new feature: process metadata capture.

By default, on all operating systems, Wireshark includes the process ID, thread ID, process name and start time for packets that can be associated with a process.

In this example, I retrieved the page on isc.sans.edu with Curl:

![](https://isc.sans.edu/diaryimages/images/2026-12-22_12-18-08.png)

In the packet details pane, under Frame, one can find the process information.

And in the packet list pane, I added “Process name” as a column.

One can configure the amount of captured process metadata in the capture settings. There are 3 options:

![](https://isc.sans.edu/diaryimages/images/2026-12-22_12-15-13.png)

Didier Stevens

Senior handler

[blog.DidierStevens.com](http://blog.DidierStevens.com)

Keywords:

[2 comment(s)](/diary/Wiresharks+Process+Metadata+Capture/33650/#comments)

Click
HERE
to learn more about classes Didier is teaching for SANS

* [previous](/diary/33648)
* [next](/diary/33654)

### Comments

[Login here to join the discussion.](/login)



[Top of page](#)

×

![modal content]()

[Diary Archives](/diaryarchive.html)
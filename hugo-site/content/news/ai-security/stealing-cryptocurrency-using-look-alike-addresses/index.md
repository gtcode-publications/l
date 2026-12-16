---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-16T19:27:51.544959+00:00'
exported_at: '2026-12-16T19:27:54.247613+00:00'
feed: https://www.schneier.com/feed/atom/
language: en
source_url: https://www.schneier.com/blog/archives/2026/12/stealing-cryptocurrency-using-look-alike-addresses.html
structured_data:
  about: []
  author: ''
  description: One of the worst aspects of cryptocurrency is the inability to undo
    transaction mistakes. This means that if a scammer convinces you to transfer money
    to them, you have no recourse. You’ve lost the money. This scam is new to me.
    Imagine that your cryptocurrency wallet has a list of recent accounts you’ve given
    money...
  headline: Stealing Cryptocurrency Using Look-Alike Addresses
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://www.schneier.com/blog/archives/2026/12/stealing-cryptocurrency-using-look-alike-addresses.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Stealing Cryptocurrency Using Look-Alike Addresses
updated_at: '2026-12-16T19:27:51.544959+00:00'
url_hash: b4969d4266856b28a217ca6c3c65e3d4838f8b67
---

## Stealing Cryptocurrency Using Look-Alike Addresses

One of the worst aspects of cryptocurrency is the inability to undo transaction mistakes. This means that if a scammer convinces you to transfer money to them, you have no recourse. You’ve lost the money.

This scam is new to me. Imagine that your cryptocurrency wallet has a list of recent accounts you’ve given money to. If I can slip an account that looks almost identical to an account you’re used to paying, then you might accidentally pay that account instead of the account you intend to pay.

The way this works in practice is that scammers find accounts that repeatedly send payments to particular wallets—this is cryptocurrency, remember, so there is no transaction privacy, only anonymity—and send worthless transactions to potential victims from look-alike accounts, hoping that the victim will make the mistake.

This scam exploits the fact that addresses are long and unreadable, so people copy them from their own transaction history. The attacker generates an address whose first and last few characters match an address the victim paid before, then sends the victim a worthless transfer from it so the fake appears in their history.

This is happening.
[Here’s a report](https://freezecheck.org/research/poisoning-losses-en.html)
.

&gt; Key findings:
&gt;
&gt; * At least 89.0 million USDT in under three years. 3,894 payments of 10 USDT or more from 3,833 wallets went to 3,817 look-alike addresses. The counting rules are strict, so this is a lower bound: in a multi-victim TRON case reported publicly in August 2026, 10.2M in stablecoins reached the collection wallet, and the payments that pass these rules account for 1.8M of it.
&gt; * Fewer victims, the same money. 2024: 2,155 payments, 33.9M USDT. 2025: 1,247 payments, 27.6M. 2026 through November 10: 449 payments, 26.9M. About five times fewer payments than in 2024 and almost the same sum.
&gt; * A few large payments carry the total. The median loss is 3,200 USDT. 165 payments of 100,000 USDT or more make up 55.2M (62%); 9 payments of 1M or more make up 21.0M (24%).
&gt; * The largest: 4,500,000 USDT on March 22, 2024, less than a minute after a lure arrived. The same wallet had sent 5M USDT to the real address two minutes earlier.
&gt; * Three characters at the start, five at the end. In almost all cases the fake matches the real address in the first 3­4 characters after T and the last 5­7. The most common match, 3 and 5, accounts for 2,077 payments.
&gt; * Half the mistakes come within a day. Median time from the last lure to the mistaken payment is about 25 hours; 20% happen within an hour, 49% within a day.
&gt; * Many notice right away. In 1,552 cases (23.4M USDT) the victim then sent the same amount to the real address.
&gt; * Tether froze none of the 3,817 look-alike addresses that received the money,

Yet another reason to stay far, far away from cryptocurrencies.

Tags:
[cryptocurrency](https://www.schneier.com/tag/cryptocurrency/)
,
[scams](https://www.schneier.com/tag/scams/)
,
[theft](https://www.schneier.com/tag/theft/)

[Posted on December 11, 2026 at 7:04 AM](https://www.schneier.com/blog/archives/2026/12/stealing-cryptocurrency-using-look-alike-addresses.html)
•
[34 Comments](https://www.schneier.com/blog/archives/2026/12/stealing-cryptocurrency-using-look-alike-addresses.html#comments)
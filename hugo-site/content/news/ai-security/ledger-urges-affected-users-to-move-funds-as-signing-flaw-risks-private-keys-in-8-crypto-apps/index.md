---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-16T06:10:40.528742+00:00'
exported_at: '2026-12-16T06:10:41.410283+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html
structured_data:
  about: []
  author: ''
  description: Ledger says a signing flaw can expose keys for Taproot accounts that
    sent bitcoin with older apps; affected users should update and move funds.
  headline: Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private
    Keys in 8 Crypto Apps
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/ledger-urges-affected-users-to-move.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Ledger Urges Affected Users to Move Funds as Signing Flaw Risks Private Keys
  in 8 Crypto Apps
updated_at: '2026-12-16T06:10:40.528742+00:00'
url_hash: eb9f99f2e292be02958b8208b61e98ab9269dab7
---

A flaw in Ledger devices can allow an attacker to derive a private key once that key has signed enough transactions, the hardware wallet maker said yesterday.

It affects
**Taproot**
accounts that sent bitcoin using a Ledger Bitcoin app older than version 2.6.0, as well as 7 other apps that run on the devices. Updates are available, and users at risk are advised to install them and then move their funds, while their recovery phrases are unaffected.

The company said it had found about 1 BTC in transactions "consistent with potential exploitation" and that the figure could change. Two outside firms are more significant, and one says hundreds of Taproot addresses have been emptied since a researcher's public warning earlier this week.

The blockchain does not show which device signed a transaction, so their counts are based on withdrawal patterns and reports from some owners.

The cause is a randomness API in the company's software development kit (SDK), the shared code its device apps call when they sign. In addition to the Bitcoin app, the affected apps include Kaspa, Qtum, Acre, Babylon Vault, Core, Hashi, and Solar.

On Bitcoin, the risk is limited to Taproot accounts whose addresses start with bc1p and that sent funds with the older app. Native SegWit (bc1q), nested SegWit, and legacy accounts are not at risk, and neither are Taproot accounts that have only received bitcoin, according to the company.

### What Ledger Users Should Do

Ledger's
[security update](https://x.com/Ledger/status/2131432810787283039)
and its
[Taproot guidance](https://support.ledger.com/article/Ledger-security-update-Bitcoin-Taproot)
give two sets of steps. In both, the update comes first and the move second.

For a Taproot account that sent bitcoin with a Bitcoin app older than 2.6.0, on a Nano S Plus, Nano X, Nano Gen5, Flex, or Stax:

1. In Ledger Wallet, update the Bitcoin app to version 2.6.0. Install a Ledger OS update first if one is required to get that version.
2. Only then move the Taproot funds. The recommended destination is a new recovery phrase generated on the device running version 2.6.0.
3. At minimum, move the funds to a different Bitcoin account or to a bc1q address. The next address in the same Taproot account is not enough.
4. Check the destination address on the device screen.

Nano S owners get a different instruction. They should move Taproot funds now to a Native SegWit (bc1q) account, with a fee high enough to confirm quickly, and not use Taproot on the old account again.

Holders of Ordinals, inscriptions, or Runes should first move those to a new recovery phrase with a wallet that supports Ordinals, and then move the remaining bitcoin. The guidance says this prevents those assets from being permanently lost.

For the 7 other apps:

1. Install the Ledger OS update through Ledger Wallet and confirm on the device screen that it is genuine.
2. Reinstall the device apps and check that each is the latest version.
3. If you signed many transactions from the same address with one of the 7 apps, move those funds to a new account created after the update.

Updating alone does not protect an account that has already signed. Past signatures remain public on the blockchain, so a key derived from them remains at risk after the fix. Moving the funds puts them under a key those signatures do not expose.

Anyone who believes they have already lost funds is asked to contact the company's support team.

Updates should be installed only through Ledger Wallet. The company says it will never send a direct message or an update link, or ask for the 24-word recovery phrase.

### What Is Known About the Flaw and the Suspected Thefts

Some signature schemes require a secret random value used once per signature. In the SDK, those values were not spread evenly across their range.

"The bias is small but with enough signatures from the same key, it can be exploited to recover that key.," the company said.

The fault lay in how the SDK converted the output of the device's Secure Element's hardware random number generator into values within the required range. That generator itself is not the cause, according to the company.

The company gives no number for how many signatures are enough, and its move instruction for Taproot accounts applies whatever the count. It advises against reusing Bitcoin addresses because doing so puts more signatures on a single key. Galaxy Research, the research arm of digital asset firm Galaxy, said a key appears to have been exposed after roughly 55 signed inputs from a single address were observed.

Robert Clarke, co-founder of Satflow, issued a
[public warning](https://x.com/robertjfclarke/status/2131155113192329631)
on X earlier this week. He said he had spent several days helping people whose Taproot addresses had been emptied, and that in each case other balances under the same recovery phrase were untouched.

He sent his technical findings to the company's security team and plans to publish a write-up. Neither that write-up nor the technical report the company has promised has been published.

The company confirmed the Taproot issue yesterday, about 11 hours after that warning, and published the wider finding the same day.

The Bitcoin app's code had changed earlier. A
[code change](https://github.com/LedgerHQ/app-bitcoin/pull/574)
proposed in public on October 8 and merged on October 19 stopped the app from relying only on the device's random number source for Taproot signatures. It now computes the one-time value from the message and extra randomness, as recommended by the BIP-340 signature standard.

Version 2.6.0 contains that change. The
[app changelog](https://github.com/LedgerHQ/app-bitcoin/blob/2.6.0/CHANGELOG.md)
dates the version November 12 and does not mention the signing change.

In statements carried in a
[Cointelegraph report](https://cointelegraph.com/news/ledger-bitcoin-taproot-flaw-patched-november)
, the company said version 2.6.0, released in November, also closed the Taproot weakness.

"In this case, the improvement in the Bitcoin app version 2.6.0 was a general security hardening, rather than a response to any potential exploit," the company said.

It did not answer questions about when it first learned of the weakness or whether it told users in November to move their funds, the outlet reported.

A user who installed 2.6.0 in November is still covered by the move instruction if the Taproot account sent bitcoin with an older version before that.

The company's figure of about 1 BTC came in an
[interim update](https://x.com/Ledger/status/2131354207596744812)
yesterday, before the two firms' latest counts.

In its
[updated count](https://x.com/glxyresearch/status/2131439309857169701)
yesterday, Galaxy Research found 25 withdrawals that fit the pattern, worth 5.67 BTC, up from 22 and 1.1 BTC earlier in the day. They include a 1.60 BTC withdrawal on November 24 that its owner reported, and another made after the warning; none of the bitcoin has since moved.

Bitquery, a blockchain data company, found in its on-chain analysis that 22 Taproot addresses were emptied over the 10 days before the warning for 1.19 BTC. Of those, 16 were emptied in the same block as another, something the same search found in none of 5 other 10-day periods this year.

Since the warning, the analytics firm counts 422 more Taproot addresses emptied into 10 new addresses, and the count was still rising when it read the chain today. Most of the coins taken were small enough to bear inscriptions, and the bitcoin itself totaled 2.03 BTC.

By a stricter test, the figure is 310, and the same search finds 47 such addresses in 10 quiet days in November. The chain cannot prove that these were thefts or show which device signed, and no owner of the first 22 addresses has confirmed a theft to the firm.

The counts use different methods and may overlap, so they cannot be added together. Ledger has not said whether any theft involved the 7 other apps, and neither firm's count covers them.

The two firms set upper limits of 1,211 BTC and 1,646 BTC on the bitcoin at risk, counting heavily used Taproot addresses for each wallet brand.

The flaw is a different problem from the
[hardware implant](https://thehackernews.com/2026/10/ledger-finds-unauthorized-hardware.html)
the wallet maker described on October 13, which was found in a device sold by the reseller CryptoBilis. That implant was designed to read the recovery phrase from the screen during setup and did not alter transactions or signatures.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-28T23:57:40.733101+00:00'
exported_at: '2026-12-28T23:57:47.363632+00:00'
feed: https://isc.sans.edu/rssfeed.xml
language: en
source_url: https://isc.sans.edu/diary/rss/33648
structured_data:
  about: []
  author: ''
  description: '1.1.1.1 Leaves Belgium: What About Your IoT Devices?, Author: Xavier
    Mertens'
  headline: '1.1.1.1 Leaves Belgium: What About Your IoT Devices&#x3f;, (Tue, Dec
    22nd)'
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://isc.sans.edu/diary/rss/33648
  publisher:
    logo: /favicon.ico
    name: GTCode
title: '1.1.1.1 Leaves Belgium: What About Your IoT Devices&#x3f;, (Tue, Dec 22nd)'
updated_at: '2026-12-28T23:57:40.733101+00:00'
url_hash: 95d00e6606e807f44b8bb2a4546f4333dc053172
---

Being based in Belgium, I'm directly affected by the latest "belgian joke": Merely blocking a critical internet resource. From January 9, 2027, Cloudflare’s public resolver (1.1.1.1) will stop giving valid answers to Belgian IP addresses[
[1](https://blog.cloudflare.com/1111-withdrawal-from-belgium/)
]. The cutoff was first announced for January 2, then postponed by one week to give users (and sysadmins) more time to prepare, due to the Christmas break that started in Belgium. Many articles still mention the old date. On a laptop, changing the DNS server takes ten seconds. On a thermostat, it may be impossible. I live in Belgium, so I had a look at my own network and found two IoT devices that rely on 1.1.1.1.

But why such a decision to block well-known public resolvers? (Cisco OpenDNS already stopped since December, 17th 2026[
[2](https://community.cisco.com/t5/security-knowledge-base/opendns-service-unavailable-to-users-in-belgium/ta-p/5590519)
]). The French-speaking Commercial Court of Brussels ordered Cloudflare, Google and Cisco to block illegal sports streaming sites on their public resolvers. The complainants are DAZN and The 12th Player, and the penalty goes up to €100,000 per day. Note that the third-main player, Google, remains available[
[3](https://belgashare.be/newsrooms/70/press-releases/39794/google-also-appeals-problematic-dns-blocking-ruling/)
].

All three have appealed. I won’t debate the ruling here just one remark: The "problem" of illegal streaming won't be solved, that's the human behavior to find alternatives...

![](https://isc.sans.edu/diaryimages/images/isc-20261222-1.jpeg)

Let’s focus on the operational impact, which is not small: DNS Belgium estimates that about 9.4% of Belgian Internet users[
[4](https://itdaily.be/blogs/netwerk/cloudflare-opendns-belgie-dns/)
] rely on Cloudflare’s resolver. Only the public resolver is affected; WARP and Zero Trust keep working.

When I heard the news, I immediately checked my firewall logs, and... surprisingly I saw lot of traffic going to 1.1.1.1:

![](https://isc.sans.edu/diaryimages/images/isc-20261222-2.png)

My network restrict access to DNS resolvers but IoT devices, connected on a dedicated VLAN, have more freedom and may access a classic list of public resolvers (mainly the ones mentioned above). It's a pain to manage case by case the traffic to allow for such devices.

I detected two important devices: The first one is a connected light system, the second one is a home battery. I won’t disclose the brands, but support has been contacted. The good news, I received some feedback! The battery manufacturer replied that they configure a second DNS resolver and it
**should**
not affect the battery operations. I asked what was the second resolver, no news... I just cross my fingers that it's not OpenDNS! In the second case, I received the following feedback:

"
I've heard back from the team, and I can confirm that our controllers are configured to use the router's DNS server rather than a specific DNS resolver directly. This means that the Cloudflare DNS requests you're seeing are most likely coming from your router, which is forwarding DNS requests to Cloudflare.
"

The problem is that my DHCP server does
**NOT**
provide 1.1.1.1 as a resolver! And, if it was the case, ALL my IoT devices should revolve through 1.1.1.1!

The potential impact is not the same. A light that loses its cloud connection is annoying. A home battery is part of the electrical installation: if it depends on the cloud, losing DNS could affect monitoring, remote control, smart charging or firmware updates. It’s worth asking your vendor what still works when the device can’t resolve any name.

What could go wrong?

* The device ignores your settings: When the resolver is hardcoded in the firmware, changing the DHCP option has no effect. Cloudflare itself warns that some of these devices may have to be replaced.
* The fix can’t be delivered: A vendor can publish a new firmware with another resolver, but the device must first resolve the name of the update server. If 1.1.1.1 is its only resolver, it can’t. It will also miss all future security patches. A device that still “works” locally but never gets updated again is, for me, the worst scenario.
* An error is not a timeout: Cloudflare will return a DNS error, not drop the packets. Many clients try the next resolver after a timeout, but what they do with an error depends on the implementation. Some will fail over, others will accept the error as the final answer, and others will retry in a loop and flood your logs.
* "Monitoring may lie": 1.1.1.1 is also a popular target for “is the Internet up?” checks. If the address still replies to a ping while DNS fails, your dashboard remains green. The opposite is also possible: a device that tests its connectivity with a DNS query may decide that it is offline, and reboot or switch to its backup link.

Remember that "geolocation is not a border"! The decision is based on the source IP address. Cloudflare expects side effects in the north of France and the south of the Netherlands. Think also about VPN exit nodes, satellite or mobile connections, and remote sites behind a central Internet breakout. A device may be affected outside Belgium, or work perfectly inside.

Starting from January, 9th, people who lose their Internet connection will search for a quick fix and type the first IP address they find. Whoever operates your resolver sees your queries and controls the answers. We may expect rogue resolvers and fake “DNS fix” tools to take advantage of this, with a bit of social engineering.

Are you affected? Capture on the internal interface of your firewall, before NAT, to see the real source addresses:

```
tcpdump -nn -i &lt;lan-interface&gt; 'host 1.1.1.1 or host 1.0.0.1 or host 2606:4700:4700::1111 or host 2606:4700:4700::1001'
```

Let it run for at least 24 hours, because some devices only wake up once a day, and reboot your IoT devices during the capture. Don’t filter on port 53 only: DNS over TLS uses TCP/853 and DNS over HTTPS uses TCP/443. If you keep firewall or Zeek logs, search them for the same addresses. DoH clients may connect to other Cloudflare addresses, so also look for cloudflare-dns.com and one.one.one.one in DNS queries and TLS SNI.

Finally, review the forwarders of your own resolvers (BIND, Unbound, dnsmasq, Pi-hole, Active Directory). One forgotten forwarder can affect a complete network.

If you see some Cloudflare traffic, how to test what will happen in January? Don’t just block 1.1.1.1 on the firewall. Redirect the device to a test resolver that refuses everything. By example, if you use Unbound:

```
server:
    interface: 192.168.1.2
    access-control: 192.168.0.0/16 allow
    local-zone: "." always_refuse
```

How to mitigate? NAT is a win!

* If the DNS server can be changed, change it.
* If not, and if the device uses plain DNS, intercept the traffic and redirect it to your own resolver. With nftables:

```
nft add table ip iotdns
nft 'add chain ip iotdns prerouting { type nat hook prerouting priority dstnat; }'
nft 'add rule ip iotdns prerouting iifname "ens19" ip daddr { 1.1.1.1, 1.0.0.1 } meta l4proto { tcp, udp } th dport 53 dnat to 192.168.1.2'
```

The device still believes that it talks to 1.1.1.1 but the resolver must be in another subnet than the device. Otherwise, you also need source NAT, or the replies will bypass the firewall. This trick covers only IPv4 and does not fix DoH!

Today it’s Belgium and 1.1.1.1 but whose turn is it tomorrow? A public resolver is a third-party dependency, and it can disappear from a country within a few weeks. This remembers me the good old book written by another Belgian guy[
[5](https://orlybooks.com/books/everything-is-a-fscking-dns-problem)
]: "
*Everything is a Fscking DNS Problem*
".

To wrap-up this diary, I would like to thanks Dr. Johannes Ullrich. As you probably already read, Dr J will step down as Director of the Internet Storm Center in a few days. I'll always remember the good old times when I was visiting dshield.org everyday to see the new "attacks" and was thinking "
*It should be so cool to be part of this!*
"

![](https://isc.sans.edu/diaryimages/images/isc-20261222-3.png)

Thanks to Dr J, I was so happy to join the ISC in 2015, then to become a SANS Instructor. This gave me opportunities to meet in real life across the world and always enjoy good times! Interesting discussions, crazy ideas, ...

Thank you for all, Dr J and ready to meet again at Fogo in DC! ;-)

[1]
&lt;https://blog.cloudflare.com/1111-withdrawal-from-belgium/&gt;

[2]
&lt;https://community.cisco.com/t5/security-knowledge-base/opendns-service-unavailable-to-users-in-belgium/ta-p/5590519&gt;

[3]
&lt;https://belgashare.be/newsrooms/70/press-releases/39794/google-also-appeals-problematic-dns-blocking-ruling/&gt;

[4]
&lt;https://itdaily.be/blogs/netwerk/cloudflare-opendns-belgie-dns/&gt;

[5]
&lt;https://orlybooks.com/books/everything-is-a-fscking-dns-problem&gt;

Xavier Mertens (@xme)

Senior ISC Handler | SANS Principal Instructor | Freelance Consultant

[Xameco](https://xameco.be)
|
[PGP Key](https://xameco.be/pgpkey.txt)
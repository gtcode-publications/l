---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-23T20:30:51.288002+00:00'
exported_at: '2026-12-23T20:30:52.947441+00:00'
feed: https://isc.sans.edu/rssfeed.xml
language: en
source_url: https://isc.sans.edu/diary/rss/33596
structured_data:
  about: []
  author: ''
  description: 'Probing for AI Tooling: MCP Scans and AI-Named SSH Logins [Guest Diary],
    Author: Guy Bruneau'
  headline: 'Probing for AI Tooling: MCP Scans and AI-Named SSH Logins &#x5b;Guest
    Diary&#x5d;, (Thu, Dec 17th)'
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://isc.sans.edu/diary/rss/33596
  publisher:
    logo: /favicon.ico
    name: GTCode
title: 'Probing for AI Tooling: MCP Scans and AI-Named SSH Logins &#x5b;Guest Diary&#x5d;,
  (Thu, Dec 17th)'
updated_at: '2026-12-23T20:30:51.288002+00:00'
url_hash: f2212cad88c05953f60abf4c2a5c0fffb3953408
---

[This is a Guest Diary by Mishal Thomas, an ISC intern as part of the SANS.edu
[BACS](https://www.sans.edu/cyber-security-programs/bachelors-degree/)
program]

**Introduction**

In July 2026, an ISC diary described scanners looking for Model Context Protocol (MCP) servers on an ordinary web host: about 200 requests from 49 addresses in two weeks [
[1](https://isc.sans.edu/diary/33150)
] (hereafter referred to as the July diary). MCP is the protocol that lets an AI assistant call tools and read data sources, so an exposed MCP server is a menu of everything an agent can do, offered to whoever asks.

I ran two DShield honeypots [
[2](https://isc.sans.edu/tools/honeypot/)
], a Raspberry Pi on a residential connection in Qatar and a VM in Azure UAE North. Neither runs an MCP server. Between 21st of August and 11th of November 2026, they logged 2,969 MCP-related requests from 877 source addresses. That is enough data to ask four questions the July diary could not answer from one host: who is doing this, who is left once the scanners that name themselves are set aside, what do they send after the first request, and what do they get back? The same sensors also record SSH logins, where the names of AI tools turn up in a different way.

**The data**

I selected every web honeypot request whose path was an MCP endpoint or config file (
/mcp, /mcp/, /api/mcp, /sse, /mcp\_message, mcp.json
variants) or whose body was JSON-RPC. The source IP addresses split into two groups. 614 only requested paths: they sent a plain GET for an MCP-related URL and nothing else. I called these path-only. The other 263 sent a JSON-RPC body, an actual MCP message. The specification named the opening exchange initialization, and I called it a handshake in this post. I left out JSON-RPC requests aimed at other services (a MinIO console, a database-listing API and Ethereum node probes), which a search for
jsonrpc
also catches. The Azure sensor also kept daily packet captures from 11th of October, which I used to see full request and response pairs.

![](https://isc.sans.edu/diaryimages/images/Mishal_Thomas_pic1.png)

Figure 1: MCP-related requests per week on each sensor, 21 August to 11 November 2026, with the Pi's times converted to UTC. The first and last weeks are partial.

The Azure sensor logged every day except 4th of October, for which I had no web log. From 13th to 28th of September it was quiet: total web traffic was about a third of its usual level, and MCP requests fell to 8 a week.

My two sensors were a small part of a larger picture. The ISC published a URL history built from the reports of all DShield sensors, and for the path /mcp it showed a handful of isolated reports from 2022 onward and the first days with more than ten reports in June 2025. From December 2025 to April 2026 the daily count stayed mostly below about 150. It rose through June and July 2026 and was close to 1,000 a day in early November (Figure 2).

![](https://isc.sans.edu/diaryimages/images/Mishal_Thomas_pic2.png)

**Who is asking**

I checked every address attributed to a named operator with forward-confirmed reverse DNS: the address resolves to a name in the operator's domain, and that name resolves back to the same address. That confirmed 799 of the 877 source IP addresses: all 234 Reposify addresses, all 23 internet-census addresses, 472 of the 499 that sent the Infrawatch user-agent, and 70 of a further 71 that sent a bare
Mozilla/5.0
user-agent from Infrawatch's ranges. The other 28 had no matching name. Infrawatch does not publish its ranges, but all 28 falls in networks that a community-maintained scanner list attributes to it [
[10](https://github.com/OpenFilters/internet-scanners)
], and that list also contains every one of the 542 I could confirm. I count the 28 as likely, not confirmed.

I first labelled Infrawatch by user-agent alone, which left 117 sources unattributed. I checked those 117 against the 32 Infrawatch ranges in that list and against reverse DNS, and that moved 71 of them to Infrawatch: sources with a bare Mozilla/5.0 user-agent that made 88 requests between them. 61 asked for a single endpoint path, 9 for two and 1 for more. In total, Infrawatch accounted for 570 sources and 1,396 requests. The other 46 matched no known scanner, and the next section covers them.

![](https://isc.sans.edu/diaryimages/images/Mishal_Thomas_pic3.png)

All 23 addresses that sent the client’s name internet-census-mcp-scanner belong to
internet-census.org
, in a range the ISC marks as used for internet-wide research scans [
[5](https://isc.sans.edu/ipinfo/185.180.141.13)
].

The protocol version is the revision of the MCP specification a client says it speaks. Revisions are named by date, so 2025-03-26 identifies a version of the protocol and not the day of the request.

Infrawatch spreads its work across addresses. At 23:36:43 UTC on 12th of October, four hosts in
69.5.169.0/24
each asked for one of the four paths within three milliseconds. In a log sorted by source address that looks like four unrelated visitors. Sorted by time it is one probe.

Reposify's scanner was the heaviest handshake sender, and it leaned hard on one sensor: 522 of its 538 handshakes went to the Pi and 16 to Azure. On Azure they stopped after 28th of September; on the Pi they continued up to the end of the window on 11th of November.

**Sources that match no known scanner**

Of the 877 sources, 46 matched no known scanner: 43 made no MCP-related request except for client config files, and 3 asked for MCP endpoints.

The 43 config-file sources behaved like secrets scanners. They sent all 397 of the config-file requests, and no named scanner asked for a config file. All 397 received the default page. The same 43 addresses made 58,091 other web requests, led by
appsettings.json
,
credentials.json
,
.env
and its variants,
config.json
and
terraform.tfvars
. In that traffic the MCP config files looked like entries in a secrets wordlist. Three things set these 43 apart from the named scanners. They matched no scanner that publishes who it is. They asked for files that can hold access tokens, while the named scanners probed MCP endpoints and asked for no file. And the rest of their traffic was a search for other files that hold secrets.

The list of config paths they asked for grew during the window. On 23rd of August the requests were for /.cursor/mcp.json and /.mcp.json. On 7th of September five more appeared: /mcp.json, /mcp\_config.json, /.vscode/mcp.json, /.windsurf/mcp.json and /.claude/mcp.json. On 15th of October /.amazonq/mcp.json and /.junie/mcp.json followed, which made nine in all. These are first-seen dates on my sensors only: the Pi's web logs start on 21st of August and the Azure web logs on 29th of August. The ISC URL history, which counts reports from all DShield sensors, showed that six of the nine paths had first been reported in February or March 2026, so my dates for those six mark when they reached my sensors [17]. The other three were new across DShield as well: /.windsurf/mcp.json was first reported on 4th of September, /.amazonq/mcp.json on 13th of September and /.junie/mcp.json on 14th of October, which shows the lists were still being extended.

**Three groups covered all 43 sources:**

• 22 sources with forward-confirmed reverse names under googleusercontent.com. They made 295 requests from 23rd of August to 14th of September, 14 sources on the Pi and 8 on Azure, with a median of 2,235 other requests each and 197 distinct user-agents. 217 of their requests carried AI crawler or agent names in the user-agent (Claude-User, OAI-SearchBot, GPTBot, Perplexity, ChatGPT-User, Applebot, Bytespider, GrokBot, Amazonbot and ClaudeBot), rotated across 20 of the sources. No other group did this. Any client could set that header, so the names did not show who sent the requests.

• 15 sources with the user-agent WebSiphon/next-0.1. They made 34 requests from 10th to 20th of October, mostly for /.cursor/mcp.json and /.mcp.json, with a median of 651 other requests each and no reverse DNS names. Eight of them were among the eleven WebSiphon sources that followed the default page's links (see Reply observations).

• 6 sources in 45.138.12.0/24 (.18, .22, .24, .27, .65 and .179). They made 68 requests from 15th of October to 2nd of November, all on Azure, with a median of 581 other requests each and no reverse DNS names.

I looked up which network each of the 43 config-file sources belonged to, on 26th of November [18]. All 15 WebSiphon addresses were in Oracle's cloud network (AS31898) and all 22 googleusercontent.com addresses were in Google's (AS396982). So 37 of the 43 addresses were in the address space of two large cloud providers, and the six in 45.138.12.0/24 were in neither. The lookup named the provider and not the customer who used each address, so it did not show who ran these scans, and blocking those networks would have meant blocking two large clouds.

I also looked at how long the 43 config-file sources stayed on my sensors. 41 of the 43 addresses sent all their web requests on a single day. The 22 googleusercontent.com addresses were spread over 15 days between 23rd of August and 14th of September, and the 15 WebSiphon addresses over 8 days between 10th and 20th of October. Two of the six addresses in 45.138.12.0/24 sent web requests on more than one day, three days at most. No address sent web requests to both sensors, and none sent a web request after 11th of November in logs that ran to the 21st. The firewall log, which records every connection whether or not a request follows, showed a little more for the WebSiphon group. Five of the eight WebSiphon addresses in that log each made one extra connection on another day, between one and five days from their web requests, and two of those connections went to the other sensor.

The named scanners differed, most clearly in volume. Of the 499 addresses that sent the Infrawatch user-agent, 128 were seen on one day only and 225 on four or more days; 202 reached both sensors and 179 were still sending requests after 11th of November. For Reposify 166 of 234 addresses were seen on one day only, and for internet-census 9 of 23. These counts use every web request an address sent, not only its MCP requests. The named scanners also sent far fewer requests from each address. Over the whole window the median Reposify address sent 7 web requests, the median internet-census address 4 and the median Infrawatch address 3. The median address among the 43 config-file sources sent 964 web requests. That gap in volume held for all three named scanners. Coming back was different: most Infrawatch and internet-census addresses were seen on more than one day, but most Reposify addresses were not. One of the 43 config-file sources typically sent about a thousand web requests in one day and none on any other.

I also checked what else the 43 config-file sources connected to. None of them appeared in my SSH logs on any day. The firewall log held 9,593 connection attempts from 14 of the 43 addresses, and none was to an SSH or Telnet port. 9,507 of them went to ports 80, 8000, 8080 and 9000. The other 86 went mostly to ports where developer tools usually listen. The two googleusercontent.com addresses in the firewall log each tried ten further ports, among them 2375 and 2376 (Docker), 5173 (Vite) and 8888 (Jupyter), and one address in 45.138.12.0/24 made 43 connections to 27017 (MongoDB). Both logs are incomplete: the firewall log has data on only 22 days for the Pi and 24 for Azure, some of them after 11th of November, and the gaps in the SSH logs are listed in the SSH section below. So this shows what these sources did when I could see them, not everything they did.

The requests were not continuous. The googleusercontent.com group ended on 14th of September and the next config-file request came on 10th of October. For those 25 days neither sensor logged one, and the Pi's web log had data on every one of those days. A log with no such requests for 25 days therefore did not mean the activity had ended.

For a defender this means that a block list built from these addresses would have stopped very little. 41 of the 43 addresses sent no web request on any later day, and a visit was short: the firewall log showed one WebSiphon address opening 1,000 connections in 14 seconds. The paths under Indicators are therefore more use than the addresses would be.

The other 3 of the 46 asked for endpoints and not config files: one sent the ten method names described below, one sent initialize and tools/list to /mcp/ with the client name t, and one sent three GET requests for /mcp.

**What happens after the first request**

The MCP specification says a client must completely initialize before it sends anything else [
[6](https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle)
]. The three handshake senders behave differently, and only two of them follow that rule.

• Reposify sends tools/list first and initialize second, typically 0.3 to 0.5 seconds apart, once to / and once to /mcp. Its 234 addresses did this in the same order every time. A scanner that asks for the tool list before it has said hello is not waiting for a server's answer. This ordering comes from the honeypot's log timestamps; none of these handshakes fell inside my packet capture window, so I have not confirmed it at packet level.

• The internet-census scanner sends a well-formed initialize and stops. In the one exchange I have in packets (Figure 3), it received a 200 with an empty body, did not send tools/list, and 217 ms later tried GET /sse, the older transport. That is a client reading its reply and falling back.

• The Linode hosts send initialize to /mcp\_message with Connection: close and never return to the same sensor with the same client name.

![](https://isc.sans.edu/diaryimages/images/Mishal_Thomas_pic4.png)

Figure 3: The internet-census handshake and the honeypot's reply.

On 1st of September a single Azure-hosted address sent ten different method names in two seconds, among them rpc.discover, tool.help, resources/list and prompts/list. That is someone guessing at an API rather than speaking the protocol.

Across all 2,969 requests, no source sent tools/call. The addresses that spoke the protocol asked what the server offers and went no further.

**SSH logins on AI-tool account names**

Between 27th of August and 12th of November 2026 the two sensors recorded 713,294 SSH login attempts across 14,104 usernames. Both sensors have gaps in this period, listed below, so every count in this section is a minimum. Ranks and percentages are for the days I have. claude was the 14th most popular, with 1,978 attempts from 185 addresses, and openclaw the 32nd. Ten AI-tool names drew 4,579 attempts from 239 addresses in 73 /24 networks, and five /24 networks sent 94.8% of them: 109.160.32.0/24 (3,017 attempts from 110 addresses), 77.239.124.0/24 (936 from 46), 195.178.110.0/24 (212 from 1), 91.92.47.0/24 (120 from 6) and 45.148.10.0/24 (57 from 3). None of the 239 addresses was among the MCP web sources, and 209 of them had no reverse DNS name. On 13th of November the ISC listed no threat-feed entries for the nine addresses I checked in the two busiest networks and 91.92.47.0/24, which together sent 89% of these attempts, while the single address in 195.178.110.0/24 was on six feeds. The passwords were built for the names: claude2026, OpenClaw@2026 and n8n2026 for those accounts, and chatgpt tried against the user codex.

![](https://isc.sans.edu/diaryimages/images/Mishal_Thomas_pic5.png)

These counts are minimums, because both sensors have gaps. The Pi's SSH log had data on 54 of the 78 days: 27th of August to 9th of September, 12th of September to 15th of October, three hours of 17th of October, and 8th to 12th of November, which I recovered as described next. It had nothing for 10th and 11th of September or 16th of October. For 16th of October to 7th of November I recovered only partial days, about 137,000 log lines, which I kept out of the totals. The Azure sensor's SSH log had data on 37 of the 45 days from 29th of September: it had nothing for 4th, 16th, 20th to 22nd and 25th to 27th of October, and 19th of October was partial. On seven of those days neither sensor contributed. From the Azure sensor's disk I recovered about 38,000 lines dated on the eight missing days, none of them a whole day, and I kept those out of the totals too. Most accepted logins were on Azure, so the figures for what happened after a login come mostly from those 37 days. The Azure sensor's SSH figures begin on 29th of September, the day I updated its DShield software from version 100 to 101; earlier SSH logs from that sensor were not retained.

The Pi kept Cowrie logs for 7 days and nothing on it backed them up, so I recovered the five whole days from the Pi's SD card with a workaround of my own, not a DShield feature. The recovered 9th and 11th of November each contain one silence of more than an hour, so they may be incomplete. I read the raw partition over SSH, kept the printable lines that held a Cowrie event, checked on the SIEM that each line parsed as JSON, removed duplicates and compared the result with the original files, and I wrote nothing to the Pi. For 13th to 20th of November, where original files still existed, 145,052 of 145,155 recovered lines were identical (99.9%). Across 22 days with original files, 11 recovered lines matched nothing, about 1 in 19,000; they passed the format checks, and I could not explain them.

The honeypot accepted 1,707 of these logins, 1,703 of them on the Azure sensor, which accepts nearly any password. That is not a compromise. In 1,681 sessions (98.5%) the client ran one uname command and disconnected. Two credential checkers produced them. The larger ran that command in 128,577 sessions across 2,630 usernames, 90% of them from 109.160.32.0/24, and claude was its eighth most frequent username. The smaller ran 14,889 sessions across 861 usernames, three quarters from one address. The registry lists both of its networks, 195.178.110.0/24 and 45.148.10.0/24, under the same holder. Nine sessions ran nothing.

The remaining 17 delivered something. Eleven installed the "mdrfckr" SSH key, documented since 2018 [
[11](https://isc.sans.edu/diary/32986)
][
[12](https://securelist.com/outlaw-botnet/116444/)
], a routine that ran 5,887 times on 1,406 usernames in the same period. Six, from one address logging in as openclaw, checked for a graphics card and then fetched and ran a Perl script named dred. The script calls itself DDoS PBot v2.0, an IRC-controlled bot that AhnLab described in 2023 [
[13](https://asec.ahnlab.com/en/57635/)
][
[14](https://asec.ahnlab.com/en/49769/)
]. The same address ran the same command on five other usernames, including root and ubuntu. The file was first submitted to VirusTotal on 20th of September 2026 and its URL was listed on URLhaus the next day [
[15](https://www.virustotal.com/gui/file/a37649842a47b8456a763c1b4878d08ea7ecee0ea861db2d7588f99f7e180cda)
][
[16](https://urlhaus.abuse.ch/host/192.227.210.190/)
].

The key-install routine reached my sensors mainly from four SSH client fingerprints. The ISC diary that tracks it lists the first two below [
[11](https://isc.sans.edu/diary/32986)
]; the other two are not in it.

![](https://isc.sans.edu/diaryimages/images/Mishal_Thomas_pic6.png)

The eleven key-install sessions that logged in with an AI-tool name all used the first fingerprint in the table. One further session came from the partial days of 16th of October to 7th of November, which are outside the totals: on 25th of October the account codex installed the key, and it also used the first fingerprint.

No session listed, read or searched for AI-related files, keys or configuration. The AI-tool names were entries in ordinary credential lists, and what followed a successful login was the same as for any other account.

**Indicators**

• hxxp://192.227.210[.]190/dred, SHA-256 a37649842a47b8456a763c1b4878d08ea7ecee0ea861db2d7588f99f7e180cda, MD5 10e92cfb8e3bd97b7386e1a5e6f7dfb3

• IRC server 23.95.235[.]108, port 6667

• 109.122.254[.]169, SSH client fingerprint (HASSH) 92674389fa1e47a27ddd8d9b63ecd42b

• "mdrfckr" authorized\_keys file, SHA-256 a8460f446be540410004b1a8db4083773fa46f7fe76fa84219c93daa1669f8f2

• Key-install HASSH: f555226df1963d1d3c09daf865abdc9a, 03a80b21afa810682a776a7d42e5e6fb, af8223ac9914f509afdadfaf5f7ee94e, 713bd9cc935561939c02dad25af2d3de

• Credential-checker HASSH: 0a07365cc01fa9fc82608ba4019af499, 16443846184eafde36765c9bab2f4397

• Config-file paths requested by sources that matched no known scanner: /.cursor/mcp.json, /.mcp.json, /mcp.json, /mcp\_config.json, /.vscode/mcp.json, /.windsurf/mcp.json, /.claude/mcp.json, /.amazonq/mcp.json, /.junie/mcp.json

• User-agent WebSiphon/next-0.1

• Network 45.138.12[.]0/24

**Reply observations**

The honeypot picks each reply from a set of canned responses by matching the request against rules. Of the 20,390 plain-HTTP replies in four days of packet capture (11th to 14th of October), 19,663 were one page, a WordPress front page titled "TurnKey Linux"; the rest were a few other canned replies, such as a fake .git/config and a 401 UNAUTHORIZED text.

That WordPress page is by far the most common reply to all traffic, not only to MCP requests. The honeypot's own log records it as response 1, and I refer to it below as the default page. That log covered both sensors for the whole period, and it agreed with the packets: response 1 was the reply to 256,708 of 277,424 logged web requests, 92.5% (91% on the Azure sensor, 95% on the Pi). A single day, 14th of October, accounts for a third of the Azure sensor's requests; without it the overall share is about 90%. For MCP requests the share was 2,895 of 2,969, or 97.5%, on both sensors. By path, through 11th of November:

![](https://isc.sans.edu/diaryimages/images/Mishal_Thomas_pic7.png)

No MCP path returned a 404. Requests for the endpoints (/mcp, /mcp/, /api/mcp, /sse, /mcp\_message) and for assistant config files such as /.cursor/mcp.json, /.vscode/mcp.json, /.claude/mcp.json, /.windsurf/mcp.json, /.amazonq/mcp.json, /.junie/mcp.json, /.mcp.json and /mcp\_config.json received a 200, in almost every case with the default page, and all 397 config-file requests received it. The ten replies in the last column went to the one source that tried ten method names on 1st of September. The census scanner's /mcp and /sse requests were among the few that matched a different rule and got the empty reply in Figure 3.

That default page goes out with template placeholders still in it. The title reads ‘TurnKey Linux - Just another WordPress {{datetime.strftime('%Y-%m-%d')}} site’. “%%target%%” stands in for the site address on 17 lines: in nine &lt;link&gt; tags, three &lt;script&gt; tags, five page links and one form. An inline script also contains the private address 10.5.1.224. Rendered in a browser, the page shows the date placeholder as literal text in a "Recent Posts" heading (Figure 5). The other two strings are link and script addresses, so they do not appear as text on screen; they are visible in the raw reply (Figure 4). All 19,663 copies of this page in the capture contained those strings (Figure 4 shows one). I reproduced it on 11th of November with the single request shown below. A second person repeated the request from a different network on 12th of November and received the same page. A Chrome request to / on the same day matched the IIS rule instead and returned 401 UNAUTHORIZED, so which page a client sees depends on the request it sends.

$ curl -s -A "Mozilla/5.0 (X11; Linux x86\_64; rv:153.0) Gecko/20100101 Firefox/153.0" \

http://&lt;sensor&gt;:8080/favicon.ico | grep -E "%%target%%|datetime"

&lt;title&gt;TurnKey Linux &amp;#8211; Just another WordPress {{datetime.strftime('%Y-%m-%d')}} site&lt;/title&gt;

&lt;link rel="alternate" type="application/rss+xml" title="TurnKey Linux &amp;raquo; Feed" href="%%target%%" /&gt;

![](https://isc.sans.edu/diaryimages/images/Mishal_Thomas_pic8.png)

Figure 4: The default reply as it appears on the wire (request headers trimmed).

![](https://isc.sans.edu/diaryimages/images/Mishal_Thomas_pic9.png)

The page is older than the current honeypot. It appears in the DShield repository's history in February 2022 as response 1, with the same length and Server header. The agent of that time rendered each response through a template engine with a datetime variable. The current web honeypot, added in April 2025, substitutes only tags written as \*{\*name\*}\*, and its code sends response 1 whenever no rule matches a request [
[8](https://github.com/DShield-ISC/dshield)
].
%%target%%
is not that engine's syntax; rendered the old way, the page keeps all 18 copies.

Those links get followed. %%target%%/... has no leading slash, so a client resolves it against whatever path it is on, and every unknown path returns the same page. In the web logs on my SIEM, 19,203 requests from 30 sources had %%target%% in the URL, almost all on the Azure sensor, and all but 17 received the default page again. In all but 21 cases the same source had just requested the page the link was on, and the remaining 21 URLs contain lines of the page's own HTML. Two sources using curl/8.7.1 sent 13,687 of them: starting under /.git/, they followed one of the page's links into itself until the URL held the placeholder 1,985 times. The longest such URL is 65,519 characters; one more level would exceed the 65,536-byte request line that Python's built-in HTTP server, which the honeypot uses, will accept. Eleven sources identifying as WebSiphon/next-0.1 sent another 5,455. Together these requests are about 7% of all web traffic the two sensors logged. An ISC diary from August 2024 reported the same pattern in request URLs [
[9](https://isc.sans.edu/diary/31196)
].

**Detecting it**

You cannot stop a public scanner from asking. You can notice the question. If you do not run an MCP server, any JSON-RPC initialize or tools/list in a POST body is reconnaissance. I added this as a detection rule in the Elastic stack that holds my sensor logs [
[7](https://github.com/bruneaug/DShield-SIEM)
]:

http.request.body.content:\*jsonrpc\* and

(http.request.body.content:\*initialize\* or http.request.body.content:\*tools\*list\*)

Run over the same window, it raised 1,106 alerts, one per matching request, 1,033 on the Pi and 73 on Azure. The first runs stopped at the rule's limit of 100 alerts each, because I had loaded the logs in bulk and the rule picks up documents by the time they were loaded. I raised the limit to 1,000 and ran the rule again over the loading dates. Elasticsearch held 99.8% of the web requests in the window; 16 handshake requests logged by the Pi never reached it. The rule looks for two method names, so it does not match every JSON-RPC request in the path table. Grouping those alerts by user-agent put the two main handshake tools at the top, Reposify's scanner and the internet-census client, and left the rest as a tail, one group of three and eleven single alerts, 14 groups in all (Figure 6). On a production web server the same match works on any log that records request bodies, and a tools/list that arrives before an initialize is a cheap way to tell a scanner from a real client.

![](https://isc.sans.edu/diaryimages/images/Mishal_Thomas_pic10.png)

That rule mostly finds the scanners that name themselves: 1,092 of the 1,106 alerts came from the two main handshake tools. The 43 config-file sources sent no handshake, so it never sees them. The signal for them is simpler: a GET for a path that ends in mcp.json or mcp\_config.json. Nine such paths are listed under Indicators, and three of them were new across DShield in September and October 2026, so a list fixed in August would have missed them. In my logs these were 397 requests from 43 sources, and no named scanner sent one. On a real web server, the request to look for is one of those paths answered with a file.

For anyone who does run MCP servers, the July diary's checklist still applies [1]: require authentication, keep the server off the internet, and keep assistant config files out of web roots. I would add one step from this data. Before you block or report a source, resolve it. Three of the four operators here identify themselves in DNS, and two of them are security products that may be scanning on behalf of your own organisation. The SSH side needs no new rule: a login attempt for users claude, openclaw or codex on a host with no such account is the same kind of signal.

**Why it matters and who benefits**

AI tooling is now on the standard reconnaissance list, in two different ways. Over HTTP, an MCP endpoint is inventoried by services that say who they are: two hosts that offer nothing drew 2,969 MCP requests in twelve weeks, and 799 of the 877 source addresses were forward-confirmed as belonging to three scanning services. Requests for MCP client config files add a concrete risk: such files can hold API keys, and a project folder served from a web root exposes them. Sources that matched no known scanner asked for them next to .env files and credentials.json. Over SSH, the account names people give AI agents are in ordinary SSH credential lists, and claude was the 14th most popular username. Teams deploying agents can use both facts: put MCP servers behind authentication, and do not give an agent's account a guessable name and password. SOC analysts get a quick filter, a forward-confirmed DNS check, that sets aside 799 of 877 addresses and leaves the rest for triage. Honeypot operators get a reason to read what their sensor sends: about 7% of the web requests logged were clients following links in the honeypot's own default page.

**Conclusion**

On two sensors that run no AI software, 877 addresses asked about MCP in twelve weeks and none of them tried to use it. 46 of them matched no known scanner, and 43 of those, behaving like secrets scanners, made no MCP-related request except for client config files. 41 of those 43 sent all their web requests on a single day, and the median address among them sent 964 web requests, where the median address of each named scanner sent 7 or fewer. The rest were mostly three scanning services, verifiable by DNS, and one of them sends its handshake in the wrong order. On the same sensors, claude was the 14th most popular SSH username. What followed a successful login was what follows any other: almost always a single uname, and in 17 sessions an old key-install routine or a Perl DDoS bot.

**References**

[1] Someone Is Scanning for Your MCP Servers and AI Assistant Credentials, ISC diary, 13 Jul 2026 - https://isc.sans.edu/diary/33150

[2] DShield Honeypot, Internet Storm Center - https://isc.sans.edu/tools/honeypot/

[3] Infrawatch - https://infrawat.ch/

[4] CrowdStrike to Acquire Reposify (press release, 20 Sep 2022) - https://www.crowdstrike.com/en-us/press-releases/crowdstrike-to-acquire-reposify-to-bolster-visibility-and-reduce-risk-exposure-of-external-assets/

[5] ISC IP information for 185.180.141.13 - https://isc.sans.edu/ipinfo/185.180.141.13

[6] Model Context Protocol specification, lifecycle - https://modelcontextprotocol.io/specification/2025-06-18/basic/lifecycle

[7] DShield-SIEM - https://github.com/bruneaug/DShield-SIEM

[8] DShield honeypot source repository (commits 17ec227 and 5854a62; srv/web/isc\_agent) - https://github.com/DShield-ISC/dshield

[9] OpenAI Scans for Honeypots. Artificially Malicious? Action Abuse?, ISC diary, 22 Aug 2024 - https://isc.sans.edu/diary/31196

[10] OpenFilters internet-scanners, Infrawatch ranges - https://github.com/OpenFilters/internet-scanners

[11] New Malware Libraries means New Signatures, ISC guest diary, 15 May 2026 - https://isc.sans.edu/diary/32986

[12] Outlaw cybergang attacking targets worldwide, Kaspersky Securelist - https://securelist.com/outlaw-botnet/116444/

[13] ShellBot DDoS Malware Installed Through Hexadecimal Notation Addresses, AhnLab ASEC, Oct 2023 - https://asec.ahnlab.com/en/57635/

[14] ShellBot Malware Being Distributed to Linux SSH Servers, AhnLab ASEC, Mar 2023 - https://asec.ahnlab.com/en/49769/

[15] VirusTotal file report for the dred sample - https://www.virustotal.com/gui/file/a37649842a47b8456a763c1b4878d08ea7ecee0ea861db2d7588f99f7e180cda

[16] URLhaus host report - https://urlhaus.abuse.ch/host/192.227.210.190/

[17] ISC Web Application Logs - URL History, pages for the nine config-file paths, retrieved 22 November 2026 - https://isc.sans.edu/weblogs/urlhistory.html

[18] Team Cymru IP to ASN Mapping Service, queried 26 November 2026 - https://www.team-cymru.com/ip-asn-mapping

[19] https://www.sans.edu/cyber-security-programs/bachelors-degree/

**Use of AI**
: I used Claude (Anthropic) to help write the analysis scripts, check my interpretation of the results and edit this draft. The data, the sensors and the conclusions are my own, and I ran and verified every command and figure quoted here.

-----------

Guy Bruneau
[IPSS Inc.](http://www.ipss.ca/)

[My GitHub Page](https://github.com/bruneaug/)

Twitter:
[GuyBruneau](https://twitter.com/guybruneau)

gbruneau at isc dot sans dot edu
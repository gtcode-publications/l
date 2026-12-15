---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-15T23:41:33.227540+00:00'
exported_at: '2026-12-15T23:41:39.665270+00:00'
feed: https://isc.sans.edu/rssfeed.xml
language: en
source_url: https://isc.sans.edu/diary/rss/33594
structured_data:
  about: []
  author: ''
  description: 'Threat Hunting With Cloudflare''s GraphQL Analytics API, Author: Manuel
    Humberto Santander Pelaez'
  headline: Threat Hunting With Cloudflare's GraphQL Analytics API, (Wed, Dec 9th)
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://isc.sans.edu/diary/rss/33594
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Threat Hunting With Cloudflare's GraphQL Analytics API, (Wed, Dec 9th)
updated_at: '2026-12-15T23:41:33.227540+00:00'
url_hash: f3923ece83c85e9f0b379b05ddfc341e6bc07fad
---

How can you know if you are being targeted with attacks like NemesIIS if you have a CloudFlare Web Application Firewall (WAF)?

Everything in this diary assumes one thing about your setup. Your site sits behind a WAF, and the origin server only accepts requests that come through it. By origin, I mean the server that actually hosts the site. Anything that tries to reach the origin on its own IP address, on another port or by any other route around the WAF gets no answer.

If that is not the case yet, the GraphQL datasets will be missing whatever an attacker chooses to send directly. The techniques below lose most of their value in that situation, so it is worth closing that gap first. The What to Do section near the end explains how to close it and how to check it from the outside.

# Why use the GraphQL API

When performing investigations, many teams go straight to the Security Events and Security Analytics dashboards. For hunting, I find those dashboards limited because Security Events exports are capped at 500 events or unavailable depending on the plan, and there is no way to join what you see there with the logs from your own servers. The GraphQL Analytics API gets around both problems by giving you programmatic access to the same data and to many other datasets through a single endpoint.

During a client engagement, I had to work out which of those datasets are really useful for security work. This diary shares what I ended up with and three things worth knowing before you start. It also covers the requests that go straight to your origin. No query can show you those, so for that part I brought data.

# How the API is organized

Every query is sent as a POST request to
https://api.cloudflare.com/client/v4/graphql
and is authenticated with an API token. Cloudflare's setup guide gives that token the Account Analytics permission with Read access. All queries share the same shape. The root node is named viewer. Below it are zones and accounts. A zone is what Cloudflare calls a domain added to an account. Web security data lives mainly under zones, and Zero Trust data lives under accounts. A zone query can cover up to ten zones at once while an account query is limited to one account. On top of that, the default rate limit is 300 queries every five minutes.

Cloudflare's documentation calls each dataset a node, and I use both words here. The name of a dataset tells you what comes back. A name ending in Adaptive returns raw records with one object per record. A name ending in
AdaptiveGroups
returns aggregates you can group and count. Names such as
httpRequests1hGroups
return fixed rollups by minute, hour or day. Filters follow a convention as well and are written as suffixes on field names such as \_gt, \_geq, \_neq, \_in and \_like. Conditions inside one filter object are combined with AND, while OR has to be written out explicitly.

# The datasets that matter for security

The table below lists the datasets I use most in an investigation. The Scope column shows where I query each one. One of them has a second option because Cloudflare also offers firewallEventsAdaptiveGroups at account level to Enterprise accounts.

| **Dataset** | **Scope** | **What it holds** |
| --- | --- | --- |
| firewallEventsAdaptive | Zone | One record per security event with action, source, client IP, ASN, country, path, query string, user agent and Ray ID in the field rayName.   Powers Security Events. |
| firewallEventsAdaptiveGroups | Zone | The same events aggregated by any of those dimensions. Not available on Free zones. |
| httpRequestsAdaptive | Zone | Individual requests regardless of whether a security product touched them.   One of the two datasets behind Security Analytics. |
| httpRequestsAdaptiveGroups | Zone | All requests aggregated by the dimensions you choose.   Available on every plan. |
| httpRequests1mGroups, httpRequests1hGroups, httpRequests1dGroups | Zone | Fixed rollups by minute, hour and day. Useful for baselines and volume comparisons. |
| dnsAnalyticsAdaptiveGroups | Zone or account | DNS queries Cloudflare answered for your zones. It can be queried for one zone or across the whole account. |
| accessLoginRequestsAdaptiveGroups | Account | Logins through Cloudflare Access. |
| gatewayL7RequestsAdaptiveGroups | Account | HTTP requests inspected by Gateway. |
| gatewayResolverQueriesAdaptiveGroups | Account | DNS queries that went through the Gateway resolver. |

# Three things to know before you query

The first is that
firewallEventsAdaptive
only holds security events. Cloudflare describes them as requests its security products acted on or flagged, and one request can produce several events when it triggers several features. In one engagement, the first extraction from this dataset returned only blocked requests, and the first question afterward was where the allowed requests had gone. The answer is that the full population of requests lives in
httpRequestsAdaptive
and
httpRequestsAdaptiveGroups
. Security Analytics runs on those two and is included on every plan. It keeps 31 days of data on Free, Pro and Business and 90 days on Enterprise. The settings node will tell you whether your token can query the raw httpRequestsAdaptive node directly.

The second is that the adaptive datasets are sampled with what Cloudflare calls Adaptive Bit Rate sampling. Small result sets come back whole, while larger ones are sampled and their totals are extrapolated. That is why the same query run twice can return slightly different counts. Cloudflare recommends the Groups nodes over the raw adaptive datasets for more consistent results, and a Groups query can ask for confidence(level: 0.95) to get an estimate with lower and upper bounds and the sample size behind it. In practice, I use raw records as proof that something happened and the Groups nodes whenever I need a number.

The third is that your limits depend on your zone and the API will tell you what they are. Every node caps how far back you can read, how wide a time range one query can cover, how many records come back and how many fields you can ask for. I ask the settings node before anything else, and the first example in the next section shows how.

# Running the queries with curl

You can try all of this with nothing more than curl. The examples below read everything they need from five environment variables so that neither the token nor the zone ID ends up inside a script. The last two set the time window to today from midnight UTC until now. The output goes through jq only to make it readable.

```
export CF_API_TOKEN="your-analytics-token"
export CF_ZONE_TAG="your-zone-id"
export CF_HOST="www.example.com"
export CF_START=$(date -u +%Y-%m-%dT00:00:00Z)
export CF_END=$(date -u +%Y-%m-%dT%H:%M:%SZ)
```

Each request is one JSON document with the query as a string and the values in a separate variables object. The query has to travel as a single line, and that is the job of the tr command. The first example asks the
settings
node what the zone is allowed to read.

```
echo '{ "query":
  "query Limits($zoneTag: string) {
    viewer { zones(filter: { zoneTag: $zoneTag }) {
      settings { firewallEventsAdaptive {
        enabled maxDuration maxPageSize maxNumberOfFields notOlderThan
      } }
    } }
  }",
  "variables": { "zoneTag": "'"$CF_ZONE_TAG"'" }
}' | tr -d '\n' | curl --silent \
  https://api.cloudflare.com/client/v4/graphql \
  --header "Authorization: Bearer $CF_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data @- | jq .
```

In Cloudflare's documentation example, the answer for
firewallEventsAdaptive
is a three-day window per query, 10,000 records per page, 30 fields and data going back 31 days. A query that reaches past retention fails with an error like cannot request data older than 2678400s. Check the errors field of every response because a query can fail and still come back with HTTP 200.

The second example retrieves the ten most recent security events in the window.

```
echo '{ "query":
  "query GetFirewallEvents($zoneTag: string!,
      $filter: FirewallEventsAdaptiveFilter_InputObject!,
      $limit: uint64!,
      $orderBy: [FirewallEventsAdaptiveOrderBy!]) {
    viewer { zones(filter: { zoneTag: $zoneTag }) {
      firewallEventsAdaptive(
        filter: $filter
        limit: $limit
        orderBy: $orderBy
      ) {
        datetime action source clientIP clientCountryName
        clientRequestHTTPHost clientRequestPath userAgent rayName
      }
    } }
  }",
  "variables": { "zoneTag": "'"$CF_ZONE_TAG"'",
    "filter": { "datetime_geq": "'"$CF_START"'",
                "datetime_lt": "'"$CF_END"'" },
    "limit": 10, "orderBy": ["datetime_DESC"] }
}' | tr -d '\n' | curl --silent \
  https://api.cloudflare.com/client/v4/graphql \
  --header "Authorization: Bearer $CF_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data @- | jq .
```

The third example counts requests per hour for one hostname in the same window. The
*What to Do*
section explains how to compare this number with your origin logs.

```
echo '{ "query":
  "query HourlyRequests($zoneTag: string, $host: string,
      $start: Time, $end: Time) {
    viewer { zones(filter: { zoneTag: $zoneTag }) {
      httpRequestsAdaptiveGroups(
        filter: { clientRequestHTTPHost: $host,
                  datetime_geq: $start, datetime_lt: $end }
        limit: 1000
      ) {
        count
        dimensions { datetimeHour }
      }
    } }
  }",
  "variables": { "zoneTag": "'"$CF_ZONE_TAG"'",
    "host": "'"$CF_HOST"'",
    "start": "'"$CF_START"'", "end": "'"$CF_END"'" }
}' | tr -d '\n' | curl --silent \
  https://api.cloudflare.com/client/v4/graphql \
  --header "Authorization: Bearer $CF_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data @- | jq .
```

Because these datasets are sampled, every count is an estimate. The fourth example is the third one with a confidence block added at the same level as count. For each hour, Cloudflare then returns the estimate with a lower and an upper bound at 95 percent confidence and the number of records the estimate is based on.

```
echo '{ "query":
  "query HourlyRequestsWithBounds($zoneTag: string, $host: string,
      $start: Time, $end: Time) {
    viewer { zones(filter: { zoneTag: $zoneTag }) {
      httpRequestsAdaptiveGroups(
        filter: { clientRequestHTTPHost: $host,
                  datetime_geq: $start, datetime_lt: $end }
        limit: 1000
      ) {
        count
        confidence(level: 0.95) {
          count { estimate lower upper sampleSize }
        }
        dimensions { datetimeHour }
      }
    } }
  }",
  "variables": { "zoneTag": "'"$CF_ZONE_TAG"'",
    "host": "'"$CF_HOST"'",
    "start": "'"$CF_START"'", "end": "'"$CF_END"'" }
}' | tr -d '\n' | curl --silent \
  https://api.cloudflare.com/client/v4/graphql \
  --header "Authorization: Bearer $CF_API_TOKEN" \
  --header "Content-Type: application/json" \
  --data @- | jq .
```

# Requests that go straight to the origin

When a site sits behind Cloudflare, a visitor looks up its name, DNS returns a Cloudflare address, and the request passes through Cloudflare's servers before it reaches yours. That is where the WAF and the other rules act. It is also where the HTTP and security records in the GraphQL datasets are written.

The problem is that your origin server still has its own public IP address. If that address accepts connections from anyone, an attacker can talk to it directly and skip Cloudflare entirely. A request sent that way never passes through Cloudflare, so no dataset records it. Figure 1 shows the two paths.

![](https://isc.sans.edu/diaryimages/images/roads.png)

I had no way to measure how much traffic takes the second road at a site that uses Cloudflare, so I used the closest thing available. A server with nothing in front of it gives a good picture of what an exposed origin receives.

The data comes from the ModSecurity audit logs of a small Apache server that hosts a few low-traffic sites and is not behind Cloudflare. The server keeps a main audit log and one more per site, and I used all six. The window runs from 19 June to 3 July 2026. In those 15 days, 39,216 requests from 2,835 source addresses were written to those logs. Of those, 29,904 matched at least one rule of ModSecurity or the OWASP Core Rule Set, and the other 9,312 were logged because the server answered with an error status. In the rest of this diary, I call all of them logged requests. To give an idea of scale, the access logs for the same period hold 387,194 requests, so the audit logs keep about one request in ten. I have left the server address, the hostnames and the hosted sites out of this diary.

![](https://isc.sans.edu/diaryimages/images/hh.png)

Of the logged requests, 23,972 carried an IP address in the Host header, and 23,951 of them used the server's own address. They came from 1,292 sources and averaged about 1,600 a day. Another 14,677 named a hostname, and 567 had no
Host
header at all. A client that looked the site up by name would send that name, so a numeric Host is the typical signature of scanners that go through ranges of IP addresses and send requests to whatever answers.

The proportions in Figure 2 call for some caution. A Core Rule Set rule flags any request whose Host header is a numeric IP address, so ModSecurity logs those requests even when nothing else is wrong with them. A request that names a site is logged only when some other rule fires or the server answers with an error other than a 404. The audit logs therefore overstate the weight of direct-to-IP traffic. Measured against the access logs, direct-to-IP traffic comes to about 6 percent of all the requests the server received.

Keep in mind that this server is not behind Cloudflare, so these logs are a sample of the traffic any server receives when its IP address can be reached from the internet.

This matters to Cloudflare customers because Cloudflare protects a site by changing what DNS answers when someone looks up the site's name. These scanners skip the lookup and go straight to IP addresses. So if your origin still answers on its own IP, it receives this same kind of traffic even with Cloudflare in front of the site, and none of those requests will appear in
firewallEventsAdaptive
or
httpRequestsAdaptive
. This is exactly why the origin must accept traffic only from the WAF. Once it does, a scanner that goes straight to the IP address gets no answer, and the second road in Figure 1 is closed.

The situation gets worse because historical DNS records are kept. If your site was online before you moved it behind Cloudflare, the old IP address of the origin can still be found. Cloudflare's own guidance recommends changing that address.

# Forged cloudflare headers seen at the origin

What caught my attention in these logs was something I was not looking for. Cloudflare adds a header named
CF-Connecting-IP
to the requests it forwards so that the origin knows the visitor's real IP address. A total of 3,957 requests arrived at this server carrying that header. That is about 10 percent of everything logged. Since this server is not behind Cloudflare, every one of them is forged. None came from a Cloudflare address, and in none of them did the header match the real source. Of these, 2,343 had an IP address in the Host header, and the other 1,614 named a hostname. Eighty-two of them also carried a forged
Cf-Ray
header. That header holds the identifier that Cloudflare gives each request and calls the Ray ID. Another Cloudflare header named
CF-IPCountry
holds the visitor's country code. It appeared in 147 requests across the logs, and it is just as forged on a server that is not behind Cloudflare. Since the audit logs do not keep every request, the real number of forged headers may be higher.

All 82 forged Ray IDs had the correct format of 16 hexadecimal characters followed by a three-letter data center code. The code was IAD in every case. For comparison, Cloudflare's own example is 230b030023ae2822-SJC. Checking the format of the header at the origin would not have caught any of them.

The forgeries came from ten sources. One source alone accounted for 38 percent with 1,494 requests. Four of the ten were in the same /24 network, and two more shared another. The tool behind these requests also forged the headers of other providers. Ten client IP headers appeared at once in 3,697 of the forged requests, and all ten held the same spoofed address. That is 93 percent of the set, and I will call the pattern a header spray. Cloudflare can set two of those ten headers for an origin, one belongs to Fastly, and seven are generic proxy headers. My reading is that the scanner does not know which CDN sits in front of its target, so it forges all of them and lets the application pick the one it believes.

![](https://isc.sans.edu/diaryimages/images/hspray.png)

The spoofed values added up to 140 distinct addresses. Public addresses appeared in 3,449 requests, private RFC 1918 addresses in 495 and loopback in 13. The pairing of value and path tells you what the operator hoped for.

Twelve of the 13 loopback requests came from a single source on 30 June. They were POST requests with a Next-Action header sent to paths such as /\_next, /api/auth/session, /\_rsc, /\_middleware and /\_\_nextjs\_action. The body matched the structure of the detection probe that Searchlight Cyber published for React2Shell. That is the name given to the React Server Components flaw tracked as CVE-2025-55182. The body holds an empty object and a reference into it and carries no command. The published probe is meant to make a vulnerable server answer with a recognizable error. This server answered 404 to 11 of them and returned its home page for the one sent to the root path. The loopback value looks like an attempt to pass as a local request in case the application or something in front of it trusts localhost.

Of the 495 requests with private values, 340 were traversal attempts, and 270 requested files such as wp-config.php, .env and database.yml. There were 204 requests that did both. Of the traversal attempts, 284 used the /static../ style of path that targets the nginx alias misconfiguration. As for the public values, they rotated through a pool of 73 addresses. The busiest source cycled through 24 values and changed value on about half of its requests. Twenty of those values were public addresses. If the application believes the header, rotation like that gets around per-IP rate limits and fills the logs with addresses that never sent anything.

Across all the forged requests, the server answered 2,256 with 403, 1,172 with 400, 479 with 404, 4 with 500 and 46 with 200. All 200 responses were answers to requests for the home page, and some of those requests carried WordPress or WooCommerce query parameters. None of these requests was answered with an environment file, a configuration file or a credential file. ModSecurity denied 2,251 of them. The activity came in bursts on seven days. The largest were 915 requests on 19 June, 1,171 on 20 June and 1,612 on 25 June.

# Why this matters if you are behind CloudFlare

A header spray only works against an origin that believes the header, and an origin can end up believing it through an ordinary configuration choice. Web servers have modules that replace the address of the connection with an address taken from a header. Apache has mod\_remoteip and nginx has the real IP module. They exist so that a server behind a proxy can log the address of the visitor.

The two modules differ in whom they trust. In Apache, mod\_remoteip accepts the header from every client as soon as RemoteIPHeader is set, unless RemoteIPTrustedProxy or RemoteIPInternalProxy restricts it. In nginx, the module only acts for the trusted addresses defined with set\_real\_ip\_from and none are defined by default, so the risk there is a list that is too wide.

Take an origin that can be reached directly and whose module is set to read CF-Connecting-IP and trusts any sender. An attacker only has to send that header with a forged address. When the module accepts it, the client address the server works with is the one the attacker chose. Apache's documentation states that this replaced address is the one checked by Require ip and the one logged with %a. Cloudflare's own records are not affected, because these requests never reach Cloudflare. The forged address only exists in the logs of the origin.

Cloudflare's documentation is very clear about this. It says that visitor IP headers are not authentication credentials. It also says that a connection from a Cloudflare address does not prove that the request passed through your zone because every customer shares those ranges. Two other headers call for the same caution. A client can set True-Client-IP to any value unless you are on an Enterprise plan and have Cloudflare add it, and the entries a client puts in X-Forwarded-For stay untrustworthy even when the connection to the origin is authenticated.

This affects hunting as well. An origin that takes the client address from the header without restricting who can send it ends up with forged addresses in its logs for the direct requests that carry one. Those log entries cannot be matched to anything in GraphQL because the address is false and the request never passed through Cloudflare. To reconcile your logs with GraphQL, the origin also has to record the address of the machine that opened the connection.

# What to do

* Meet the prerequisite first. Everything else in this list assumes it. Allow only Cloudflare's published ranges at the origin firewall and add Authenticated Origin Pulls so that Cloudflare presents a client certificate to your origin. Use your own zone-level or per-hostname certificate and set the origin to reject any connection that does not present it. The global certificate is shared across all Cloudflare accounts, so it only tells the origin that a connection came from the Cloudflare network. Better still, publish the origin through Cloudflare Tunnel and give it no public address. If the origin IP was ever public, change it. Then test it from outside. A request sent straight to the origin IP should not get an HTTP response.
* Trust the header only from the proxy. With Apache, that means
  RemoteIPHeader

  CF-Connecting-IP
  together with one
  RemoteIPTrustedProxy
  entry for each Cloudflare range in both IPv4 and IPv6. A request from anywhere else keeps its real address, and Apache refuses private and loopback values in the header when the proxy is listed that way. Even then, do not use the header for access control until the origin connection is authenticated.
* Log both addresses. Apache can record the address mod\_remoteip computed with %a and the peer that opened the connection with %{c}a. For traffic that came through Cloudflare, the first one should match clientIP in GraphQL. The second one tells you whether the connection came from Cloudflare at all.
* Hunt for the spray. Unless you deliberately chain proxies, any request that carries a CDN header and comes from outside that CDN's ranges should be treated as forged. The same spoofed value repeated across many client IP headers is a tool signature that deserves its own alert.
* Reconcile volume. Compare hourly request counts at the origin with
  httpRequestsAdaptiveGroups
  for the same hostname and take the confidence bounds into account. Cloudflare's count includes cache hits and blocked requests that never reach you, so once you leave out traffic that does not come from visitors, such as health checks and scheduled jobs, the origin should not see more requests than Cloudflare reports. When it sees clearly more, that is a sign that something is reaching it directly.
* Query the settings node first. Before building any recurring query, check what your zone is allowed to read. It saves a lot of confusing errors.

The GraphQL Analytics API is one of the most useful hunting sources a Cloudflare customer has, and I think it is worth the time it takes to learn. Remember that it only records requests that passed through Cloudflare. Over 15 days, this origin logged close to 24,000 requests addressed directly to its IP address and almost 4,000 requests with a forged Cloudflare header. For a Cloudflare customer with an exposed origin, the requests sent straight to the IP would not appear in any GraphQL dataset. If you are seeing this kind of header spray against your own servers, we would like to hear about it.

**Manuel Humberto Santander Peláez**

**SANS Internet Storm Center - Handler**

**Twitter:**
[@manuelsantander](https://twitter.com/manuelsantander)

**Mastodon:**
[[email protected]](https://infosec.exchange/@manuelsantander)
**email:**
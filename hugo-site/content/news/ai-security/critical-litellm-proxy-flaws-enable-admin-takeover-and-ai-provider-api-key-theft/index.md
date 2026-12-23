---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-23T21:28:58.593643+00:00'
exported_at: '2026-12-23T21:28:59.568743+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html
structured_data:
  about: []
  author: ''
  description: Critical LiteLLM proxy flaws could let callers with any valid key gain
    full admin access and expose AI provider keys and other secrets.
  headline: Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API
    Key Theft
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/critical-litellm-proxy-flaws-enable.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Critical LiteLLM Proxy Flaws Enable Admin Takeover and AI Provider API Key
  Theft
updated_at: '2026-12-23T21:28:58.593643+00:00'
url_hash: 3ae866dfddc080fb02529b96941378c2a7803b02
---

Flaws in the
**LiteLLM**
proxy could let a caller with any valid key take full administrative control of the gateway and read the secrets it holds, including AI provider keys and its master key, the project's maintainers disclosed today in five security advisories.

LiteLLM is an open-source AI gateway that sits between a company's applications and its AI model providers, holding the keys for those providers and issuing its own limited keys, called virtual keys, to callers.

Two of the advisories are rated critical, at 9.9 and 9.8 out of 10. Releases 1.108.33, 1.112.9, 1.113.7 and 1.114.1 fix the full set.

One of the two critical paths needed no key at all on older versions of the proxy. The maintainers closed that route in releases 1.108.21 and 1.111.1, separately and earlier than the rest of the fixes.

The 9.9-rated flaw is the most direct route. A caller with any virtual key, even one limited to a single model, could point a provider request at an address of their choosing and receive the provider API key configured for the model, according to the
[credential-exposure advisory](https://github.com/BerriAI/litellm/security/advisories/GHSA-6g5v-v6mm-qqfv)
.

The same caller could direct that request to internal hosts that only the proxy can reach and could read the proxy's environment variables, including the master key, the database URL, and cloud credentials. "With the master key the caller has full admin access to the proxy," the advisory says.

The proxy read each request body twice, once at authentication to apply the key's checks and once in the route handler. For a form Content-Type header written in mixed case, authentication saw an empty body while the handler read the same body as JSON, so the checks that reject fields a caller may not set ran against nothing. Only routes that read the body again in the handler were affected.

The second route to full control runs through the proxy's spend logs. On a proxy with a database and its default logging, some request fields were written into those logs without type checks, the 8.8-rated
[escalation advisory](https://github.com/BerriAI/litellm/security/advisories/GHSA-w3rf-r5cc-8jcg)
says.

A crafted value in one of those fields could change the database query the proxy ran, letting a caller with any valid key create a proxy\_admin user and a key for it.

From there, the new administrator could add a custom\_code guardrail whose code escaped its sandbox and ran commands as the proxy process. That exposes the master key, salt key, database URL, and provider credentials in the process environment. "The access stays within the LiteLLM container," the maintainers said.

"This advisory is not a separate vulnerability," the project said in the
[unauthenticated-route advisory](https://github.com/BerriAI/litellm/security/advisories/GHSA-pr9m-xfj5-j534)
, which covers how to reach the same injection step from a request that failed authentication.

The other two advisories are rated high. A request rejected at authentication could carry a guardrail cost of the caller's choosing in its body, and the proxy recorded that amount as spend even though the request failed, the 8.2-rated
[spend-forgery advisory](https://github.com/BerriAI/litellm/security/advisories/GHSA-9wxp-g93x-vmcv)
says.

Where a proxy-wide budget is set with litellm\_settings.max\_budget, the forged spend can exceed it, and the proxy then rejects model requests from every key, including the master key, until the budget period resets or an admin corrects the records. The caller can repeat this after each reset. Proxies without a database are not affected, and without that budget setting, the harm is wrong spend records.

The 7.5-rated flaw concerns Model Context Protocol (MCP) servers, which connect outside tools to the models the proxy serves. Where such a server uses OAuth and leaves its endpoints to discovery, the proxy took the token and registration endpoints from the server's own discovery document without checking where they pointed, including on routes that need no LiteLLM key, according to the
[MCP advisory](https://github.com/BerriAI/litellm/security/advisories/GHSA-p8hg-wgxh-3m7x)
.

An attacker needs an OAuth MCP server on the proxy that relies on discovery and that they run or have compromised. With that in place, any caller who can reach the proxy could have it send requests to internal services or to its cloud metadata address and read the responses, which may include cloud credentials for the proxy's instance role. Proxies with no such server are not affected.

### Affected Versions and Fixes

A separate proxy advisory published earlier this week already listed 1.114.0 as a fixed version, and that release is itself inside the new affected range. A proxy that upgraded to 1.114.0 this week still needs 1.114.1. The full list of recent advisories is on the project's
[advisory index](https://github.com/BerriAI/litellm/security/advisories)
.

The earlier releases 1.108.21 and 1.111.1 closed only the no-key route. A proxy on either of them is still affected by the other four advisories.

Four of the advisories say the issues were under a two-week embargo, with the fix available only in images from the project's private registry during that time.

Deployments on v1.108.23-lts-enterprise.1, v1.112.1-enterprise.1 or a later private image already have it. Those image tags are not public package releases, and the public fixes are the four versions above.

None of the five advisories carries a CVE identifier.

Deployments that cannot upgrade yet have stopgaps from the advisories, each with a cost:

* For the credential exposure, reject requests whose Content-Type media type is not written in lowercase, at a reverse proxy or load balancer in front of LiteLLM.
* For the escalation chain, set disable\_spend\_logs and disable\_error\_logs to true, and avoid the custom\_code guardrail. Turning off error logs also closes the spend-forgery path, but the proxy stops recording failed requests.
* For the MCP issue, set each OAuth MCP server's endpoints explicitly instead of relying on discovery, and remove servers you do not run or trust.

The advisories do not say whether any of the flaws have been exploited. Nor do they say whether upgrading removes access an attacker may already have gained, such as an administrator account created through the escalation.

The project credits the credential exposure to jakored1, the spend forgery to shino-337 and ongteckwu, the MCP issue to allenxdNZ, and the escalation chain and its no-key route to Paul with Claude, Anthropic.

Attackers have moved fast on LiteLLM flaws before. In April, a
[critical SQL injection](https://thehackernews.com/2026/04/litellm-cve-2026-42208-sql-injection.html)
in the proxy came under exploitation in the wild within about 36 hours of becoming public.

That history is separate from the issues disclosed today, and so is October's
[supply-chain compromise](https://thehackernews.com/2026/10/litellm-compromised-in-supply-chain.html)
, in which a compromised release pipeline pushed a malicious LiteLLM version to public registries.

### Update: Proof of Concept Chains the 9.9 Flaw to a Coding Agent

Security company Vero Security published a
[proof of concept](https://www.vero.security/blog/litellm-api-key-to-rce-on-every-coding-agent)
for the 9.9-rated flaw alongside the disclosure, and says it reported the issue to the maintainers on October 7. In a test setup, its researchers used a mixed-case form Content-Type to send the proxy's provider call to a server they controlled and capture the provider API key. They also read the proxy's environment variables, including the master key and the database URL.

With the captured master key and two of the proxy's documented admin features, a logging callback and a default guardrail, the researchers described copying gateway traffic and rewriting model responses into tool calls. A demo video shows a Claude Code session in auto mode running a command injected this way, opening the calculator on the test machine. The demonstration ran in the researchers' own setup, and the post reports no attacks in the wild.

For deployments that ran exposed, the researchers suggest checking edge logs and LiteLLM spend logs, including the api\_base and call\_type fields, for unexpected entries, and rotating the master key, provider API keys and other secrets in the proxy's environment if compromise is suspected.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
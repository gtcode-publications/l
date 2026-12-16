---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-16T06:21:25.673855+00:00'
exported_at: '2026-12-16T06:21:28.390196+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html
structured_data:
  about: []
  author: ''
  description: HashiCorp says unauthorized access to HCP Terraform affected a small
    subset of customers and the hosted service remains offline.
  headline: HashiCorp Confirms HCP Terraform Breach Impacted Customers as Service
    Remains Offline
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/hashicorp-confirms-hcp-terraform-breach.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: HashiCorp Confirms HCP Terraform Breach Impacted Customers as Service Remains
  Offline
updated_at: '2026-12-16T06:21:25.673855+00:00'
url_hash: 9fa4544099130afd168710ed3c2be51dcabfa2a2
---

**

Swati Khandelwal
**

Dec 12, 2026

Incident Response / Cloud Security

A breach of
**HashiCorp's HCP Terraform**
service affected some customers, the IBM-owned company said yesterday. It called them a "small subset" and said it has told them directly.

HCP Terraform is the company's hosted Terraform service. It has been offline since Wednesday, when the company reported unauthorized access to it. The incident page still listed a full outage today, with no date for its return.

The service was previously known as
**Terraform Cloud**
. The company suspended it to contain the unauthorized activity and is hardening security before bringing the service back.

When it disclosed the access, the company said it would notify any clients if it found an impact on them or their data. Yesterday's update to its
[security bulletin](https://discuss.hashicorp.com/t/hcsec-2026-64-security-update-regarding-hashicorp-ci-systems-updated-december-11-2026/78844)
is the first to report that customers were affected.

HCP Terraform can hold sensitive data, including Terraform state files, variables, provider credentials, and user, team, and organization tokens, according to the company's
[data security documentation](https://developer.hashicorp.com/terraform/cloud-docs/architectural-details/data-security)
. The bulletin does not say whether any of it was accessed.

The
[incident page](https://status.hashicorp.com/incidents/01M9DS6RZCX399J3JDHHHVJ65W)
lists a second service, HCP Waypoint, as part of the outage, and the company's EU status page shows the same incident. The bulletin reports unauthorized access only within the HCP Terraform environment.

Software that customers run themselves is not affected by the unauthorized access, according to the company. That covers the self-managed and on-premises versions of Vault, Terraform, Packer, Boundary, Consul and Nomad.

The company's own checks verified the authenticity of the published releases of those six products, as well as the integrity of the Terraform providers and Vault plugins it maintains.

The company first published the bulletin on Monday, after an attack late last week on its continuous integration (CI) systems. In that
[CI attack](https://thehackernews.com/2026/12/hashicorp-urges-users-to-pause.html)
, two of its automation accounts were used to push secret-stealing code to 12 of its GitHub repositories, according to a
[technical analysis](https://www.aikido.dev/blog/stolen-hashicorp-release-keys-users-at-risk)
by application security firm Aikido. The researchers found none of that code on a default branch or in a release.

The bulletin covers both incidents but does not say whether they are connected.

On the CI attack, HashiCorp said earlier this week that it found no evidence its Signore1 signing key was compromised or stolen. Its review of five days of release-signing records found no successful unauthorized signing.

### What HashiCorp Customers Can Do Now

The company says it notified the affected customers directly, so the first check for any HCP Terraform customer is whether they received such a notice. Its investigation is still running.

The precautions the company issued on Monday for customers and users remain in place. One is to check activity logs for suspicious activity and for the indicators of compromise listed in the bulletin. The others are to pin Terraform dependencies with lock files, get Terraform providers from official channels such as the Terraform Registry, and pause automated upgrades of Terraform, providers and the company's other software for now.

Before yesterday's update, the Aikido researchers published
[readiness steps](https://www.aikido.dev/blog/hcp-terraform-unauthorized-access)
for HCP Terraform customers. They advise making a list of the credentials stored in workspace variables and variable sets, looking for secrets in Terraform state, and noting which user, team, organization, and agent tokens are in use. A further step is to review cloud audit logs for actions that do not match the customer's own runs.

The steps are preparation: they let a customer rotate credentials quickly if the company confirms that customer secrets were taken.

The bulletin does not say how or when the unauthorized access began. The company has promised updates there, including on the restoration of the service.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
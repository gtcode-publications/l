{{- $active := partial "exception/resolve-active-page.html" . -}}
{{- if ne $active.RelPermalink .RelPermalink -}}# {{ $active.Title }}

{{ partial "repos-source.html" $active.RawContent }}
{{- else -}}# {{ .LinkTitle }}

Published {{ .Date.Format "January 2, 2006" }} · Updated {{ .Lastmod.Format "January 2, 2006" }}

**{{ .Params.account_title }}**

*{{ .Params.account_description }}*

<span id="start-here"></span>

{{ partial "record/account-source.html" (dict "source" .RawContent) }}

## Supporting records and reporting

Read [The Man Who Tried to Run Me Down](/hawaii-courts/the-man-who-tried-to-run-me-down/) and [The Report Numbers](/hawaii-courts/the-report-numbers/#report-register) for the incident chronology and HPD register.

See [Before the Tax Office](/disclosures/before-the-tax-office/), [Prior Law Enforcement Contact and Civic Overlap](/disclosures/prior-law-enforcement-contact/), and the [case-file retrieval questions](/hawaii-courts/information-trail-2015-2022/) for the longer accounts and records to obtain.

{{ with site.GetPage "/homepage-notice" }}### {{ .Title }}

{{ .RawContent }}
{{ end -}}

{{ with index hugo.Data.citations .RelPermalink }}
## How to Cite

{{ .apa }}
{{ end -}}
{{ end -}}
{{ with partial "content-use-notice.txt" . }}{{ "\n\n---\n\n" }}{{ . }}{{ "\n" }}{{ end }}

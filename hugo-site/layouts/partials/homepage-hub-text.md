{{- $hub := .Params.hub -}}
{{- $rootLink := printf "](%s" ("/" | absURL) -}}
{{ range slice $hub.lead $hub.brandt $hub.hearing $hub.demand -}}
{{ replace . "](/" $rootLink }}

{{ end -}}
— {{ $hub.byline }}

{{ with site.GetPage "/record" -}}
[Read The Record]({{ .Permalink }}) · 25 entries covering 2015–2026, with open questions and dated corrections.
{{ end }}
## How to read this archive
{{ range $hub.evidence }}
- **{{ .label }}** — {{ .description }}
{{- end }}

## Featured investigations

{{ $hub.dek }}

{{ with site.GetPage "/record" -}}
[“{{ $hub.thesis }}”]({{ .Permalink }}#case-outcomes)
{{ end }}
{{ range $hub.groups -}}
### {{ .title }}
{{ range .files }}
{{- $file := . }}
{{- with site.GetPage .path }}
- [{{ $file.title }}]({{ .Permalink }}) — {{ $file.hook }}
{{- end }}
{{- end }}

{{ end -}}
[All Hawaiʻi Courts files]({{ "hawaii-courts/" | absURL }})

## Where things stand
{{ range $hub.outcomes }}
- {{ .date }} · [{{ .body }}]({{ .href | absURL }}) — {{ .result }}
{{- end }}

## Produce the records. Answer these questions.
{{ range $hub.records }}
- [{{ .title }}]({{ .href | absURL }}) — {{ .question }}
{{- end }}

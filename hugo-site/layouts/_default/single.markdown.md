{{- $page := . -}}
{{- $active := partial "exception/resolve-active-page.html" $page -}}
{{- with $active.Title }}# {{ . }}{{ "\n\n" }}{{ end -}}
{{- with $active.Params.subtitle }}## {{ . }}{{ "\n\n" }}{{ end -}}
{{- if and (eq $page.Section "hawaii-courts") (eq $active.RelPermalink $page.RelPermalink) -}}
Published {{ $page.Date.Format "January 2, 2006" }} · Updated {{ $page.Lastmod.Format "January 2, 2006" }}{{ "\n\n" }}
{{- end -}}
{{- $raw := trim (partial "repos-source.html" $active.RawContent) "\n\r\t " -}}
{{- if and (eq $active.Type "investigation") (strings.Contains $raw "{{< evidence-callout") -}}
  {{- $raw = replaceRE `\{\{< evidence-callout [^>]*label="([^"]+)" >\}\}` "**$1**" $raw -}}
  {{- $raw = replace $raw "{{< /evidence-callout >}}" "" -}}
{{- end -}}
{{- if gt (len (trim $raw "\n\r\t ")) 0 -}}
{{- $raw -}}
{{- else -}}
{{- with $active.Plain -}}
{{- . -}}
{{- end -}}
{{- end -}}
{{- if and (eq $page.Type "investigation") (eq $active.RelPermalink $page.RelPermalink) }}
{{ with index hugo.Data.citations $page.RelPermalink }}
## How to Cite

{{ .apa }}
{{ end }}
{{ end -}}
{{ with partial "content-use-notice.txt" . }}{{ "\n\n---\n\n" }}{{ . }}{{ "\n" }}{{ end }}

{{- partial "house-ads/markdown.md" . -}}

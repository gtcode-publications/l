{{- with partial "house-ads/select.html" . -}}
{{- printf "\n\n---\n\n## Featured original reporting from GTCode\n\n[%s](%s)\n\n%s\n\n" .title .absolute .description -}}
{{- end -}}

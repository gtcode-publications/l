---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-14T03:12:03.362903+00:00'
exported_at: '2026-12-14T03:12:05.315381+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/new-protopterus-windows-spyware-found.html
structured_data:
  about: []
  author: ''
  description: Spear-phishing attacks target Azerbaijani civil society with Protopterus,
    a Windows spyware capable of logging keystrokes and recording audio.
  headline: New Protopterus Windows Spyware Found Targeting Families of Azerbaijani
    Political Prisoners
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/new-protopterus-windows-spyware-found.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: New Protopterus Windows Spyware Found Targeting Families of Azerbaijani Political
  Prisoners
updated_at: '2026-12-14T03:12:03.362903+00:00'
url_hash: 73a48b4594df4cbe91645f7afacbaf3456a4a302
---

Members of Azerbaijani civil society have been the target of a campaign designed to deliver a previously undocumented Windows malware family called
**Protopterus**
.

According to a joint investigation by Access Now's
[Digital Security Helpline](http://accessnow.org/azerbaijan-malware)
, the University of Toronto's
[Citizen Lab](https://citizenlab.ca/research/surfacing-malware-targeting-azerbaijani-civil-society/)
, and Qurium's DIE Project, the malware has been distributed via spear-phishing attacks to family members and colleagues of imprisoned Azerbaijani dissidents.

Targets include spouses of political prisoners, including journalist
[Samira Gasimli](https://www.meydan.tv/en/article/wife-of-imprisoned-azerbaijani-politician-samira-gasimli-accused-in-defamation-case/)
, as well as the staff of the Khazar Research and Analysis Center (aka the
[KharCenter](https://kharcenter.com/en/page/about-us)
), a nonprofit organization that promotes democracy and government transparency in Azerbaijan, Central Asia, the Caucasus, and Eastern Europe.

Gasimli's husband and political scientist,
[Azer Gasimli](https://www.meydan.tv/en/article/azerbaijani-political-scientist-azer-gasimli-sentenced-to-12-years-in-prison/)
, was
[sentenced](https://www.eng.kavkaz-uzel.eu/articles/73584)
to 12 years in prison earlier this March by the Baku Serious Crimes Court on extortion charges, allegations that he has alleged are fabricated and politically motivated.

"The digital attack on members of Azerbaijani civil society and the exploitation of reputable humanitarian and human rights organizations to lure victims are stark reminders of the importance of strengthening civil society's digital defenses," said Mohammed Al-Maskati, Digital Security Helpline Director at Access Now.

"It also shows that spear phishing remains a relatively cheap alternative to injecting surveillance technology, compared to more sophisticated and expensive methods of device compromise, such as spyware that exploits zero-click vulnerabilities."

The attacks, observed between November 2025 and March 2026, are assessed to be the work of a suspected Azerbaijan-sponsored threat actor based on
[previously documented](https://www.qurium.org/alerts/azerbaijan/fishing-phishers-in-azerbaijan/)
cases of
[spear-phishing attacks](https://www.qurium.org/alerts/phishing-attack-against-azerbaijani-political-and-human-right-activities/)
against
[Azerbaijani](https://thehackernews.com/2023/02/armenian-entities-hit-by-new-version-of.html)
civil society organizations.

"The campaign is most likely associated with an actor that is either part of or takes at least some direction from the Azerbaijani government," the Citizen Lab said.

Once installed, the malware allows attackers to profile the system, log keystrokes, capture screenshots, harvest clipboard content, and make audio recordings, giving them access to sensitive data. It's also designed to execute files and commands sent by a remote server, and maintain a low forensic footprint to avoid raising any alerts.

In one case detected in March 2026, the attackers are said to have used a fake Proton Mail account to send a phishing email to the KharCenter, impersonating the  European Endowment for Democracy (EED) under the pretext of discussing a purported funding opportunity.

The attack is designed to trick recipients into clicking on a malicious shortened URL and downloading a RAR archive that initiates an attack chain responsible for deploying Protopterus.

"If executed, this initial file redirects to the hacked website of the Caucasus branch of CARE International, an international humanitarian organization, where additional files are then downloaded and executed for the malware to run on victims' devices," AccessNow said in a report shared with The Hacker News. "However, none of the KharCenter employees who saw the email reportedly opened the malicious attachment."

The two other cases unsuccessfully targeted the spouses of imprisoned political activists, Samira Gasimli and an anonymous individual, with the threat actor reaching out to them using a bogus Facebook profile under the name Ali Iskandarli, and claiming to be acting on behalf of Alexia Branu, who was supposedly a staff member at the Committee to Protect Journalists (CPJ). Gasimli also received a WhatsApp message from the fictitious "Alexia Branu" persona.

Once contact was established on the social media platform, the attacker sent the targets fake Proton Mail email messages that appeared to be from Alexia Branu and contained a malicious link, ultimately leading to the delivery of a ZIP file engineered to trigger the Protopterus attack chain.

[Present within the archive](http://accessnow.org/azerbaijan-malware-tech-report)
is a Visual Basic Script that serves as a payload downloader by retrieving a PowerShell script, which then delivers an executable ("previewer.exe") and runs it through "pcalua.exe," a
[legitimate Windows binary](https://thehackernews.com/2024/03/redcurl-cybercrime-group-abuses-windows.html)
associated with the Program Compatibility Assistant Service. The payloads are retrieved from "care-caucasus.org[.]ge," a real domain operated by the Caucasus branch of CARE International, a humanitarian agency delivering emergency relief.

Written in C++, Protopterus is a spyware and information stealer that communicates with an external server ("m.needtowatchthelist[.]com") for command-and-control (C2), while setting persistence by means of a Windows RunOnce registry key and scanning the system for tools like IDA Pro and Wireshark.

Once the data is exfiltrated, the malware deletes itself after 2.5 hours. It also performs the self-destruct step if analysis tools are detected on the infected host. Furthermore, Protopterus shares overlaps with a sample that was
[uploaded to VirusTotal](https://www.virustotal.com/gui/file/863281e75bea6b4651193a796f49d959cea1ab3ac9fe9316afc2045aa74572a6/details)
in late October 2024, indicating the malware has managed to avoid detection all this time.

The malware campaign
[comes](https://citizenlab.ca/research/azerbaijan/)
against the
[backdrop](https://www.amnesty.org/en/documents/eur55/1188/2026/en/)
of an
[escalating, systematic crackdown](https://www.hrw.org/news/2026/02/10/azerbaijan-expands-crackdown-on-activists-in-exile)
on
[dissent](https://spring96.org/en/news/121812)
, targeting individuals who are critical of the government, including journalists, human rights defenders, activists, and family members of government critics. According to a report
[published](https://www.eng.kavkaz-uzel.eu/articles/68931)
by Caucasian Knot in October 2025, close to 400 people have been imprisoned on politically motivated charges.

"Repressive regimes turn to surveillance as yet another form of persecuting and targeting voices that continue to do high-risk work to defend human rights and demand accountability," said Anastasiya Zhyrmont, Eastern Europe and Central Asia Policy Manager at Access Now.

"As this investigation highlights, the persistent threat of digital surveillance puts activists, their families, and their colleagues in further danger of domestic and transnational repression."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
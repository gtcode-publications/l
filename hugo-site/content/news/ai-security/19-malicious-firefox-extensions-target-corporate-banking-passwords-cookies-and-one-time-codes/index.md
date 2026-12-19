---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-19T18:31:57.342199+00:00'
exported_at: '2026-12-19T18:31:58.642724+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/19-malicious-firefox-extensions-target.html
structured_data:
  about: []
  author: ''
  description: Socket found 19 malicious Firefox extensions designed to steal Banco
    do Brasil corporate banking credentials, session cookies, and one-time codes.
  headline: 19 Malicious Firefox Extensions Target Corporate Banking Passwords, Cookies,
    and One-Time Codes
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/19-malicious-firefox-extensions-target.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: 19 Malicious Firefox Extensions Target Corporate Banking Passwords, Cookies,
  and One-Time Codes
updated_at: '2026-12-19T18:31:57.342199+00:00'
url_hash: c3ab90fb3a92f57c2c090c3f3b5cdcd8d20ddc35
---

Cybersecurity researchers have discovered a set of 19 malicious add-ons for Mozilla Firefox that's designed to steal banking credentials from Banco do Brasil corporate customers.

The add-ons, available on the official add-ons site, pose as diagnostic tools to trick users into installing them, according to Socket. Once installed, the extensions are capable of harvesting internet banking credentials, session cookies and one-time codes from corporate customers of the bank ("autoatendimento.bb.com[.]br").

The extensions were published from 19 throwaway developer accounts in 89 public versions between February 11 and December 7, 2026. The list of add-ons, which have 53 average daily users, is below -

* verificacao-chavej@chavejverificacao[.]com: Verificação Completa Chave
* chavej-verificacao-completa@chavejverificacao[.]com: Verificação
* diagnostico-usuario@chavejverificacao[.]com: Diagnostico Usuario
* diagnostico-usuarios@websessiondiagnostic[.]com: GF Diagnostico Usuarios
* cliente-usuario@chavejverificacao[.]com: Diagnostico Usuario, slug diagnostico-cliente
* empresas@diagnosticoweb[.]com: Diagnostico Empresas
* cliente@chronvera[.]com: Chronvera Diagnostico
* chronverasedan@unosedan[.]com: SedanChronvera Diagnostico
* corsasedan@corsasedan[.]com: corsasedan Diagnostico
* cliente@bb[.]com[.]br: Analistas Diagnostico
* auditoria@bb[.]com[.]br: Analista Diagnostico
* portal@bb[.]com[.]br: Cliente Juridica
* gestor@bb[.]com[.]br: Gestor Juridica
* parte@bb[.]com[.]br: Modulo Juridica
* juridica@bb[.]com[.]br: Gerenciador Juridica
* aporte@bb[.]com[.]br: Modulo Empresas
* grupo@bb[.]com[.]br: Diagnosticoseg Cliente
* seg@bb[.]com[.]br: segModulo Clientes
* portalcliente@bb[.]com[.]br: BBModulo Gerente
* diagnostico-usuario@websessiondiagnostic[.]com: Diagnostico Usuarios (Blocked by Mozilla in August 2026)

"Over nine months, the code grew from a login-request sniffer into a remote-controlled man-in-the-browser trojan," Socket security researcher Kush Pandya
[said](https://socket.dev/blog/malicious-firefox-add-ons-banco-do-brasil)
.

The timeline of the malware's evolution is as follows -

* **March 2026**
  - Inject a replica of Banco do Brasil's "Selecione uma conta e informe a senha" (meaning "Select an account and enter the password" in Portuguese) dialog on the bank's corporate self-service pages, while hiding the bank's real password box to send the branch, account, and 8-digit account password to the threat actor.
* **August 2026**
  - Capture data entered by the victim in every form field, including passwords, along with cookies, localStorage, and sessionStorage from the web browser.
* **September 2026**
  - Push full-screen HTML overlays into the victim's active tab and transmit a one-time code the victim types into it.
* **October 2026**
  - Poll for commands every 1.5 seconds from a remote server.
* **November 2026**
  - Add an "UNINSTALL\_EXTENSION" command that causes the add-on to clear its storage and remove itself from the host without a confirmation dialog.

"A threat actor who already holds the victim's cookies, storage and login traffic can display a dialog that asks for the code needed to approve an operation, and receive it while the victim's session is still open," Socket said.

According to a blog post
[published](https://blog.bb.com.br/como-as-empresas-podem-se-prevenir-de-golpes/)
by the bank, the attacks involve the criminals approaching targets via email, SMS, WhatsApp, or a phone call to get them to install malware or a browser extension by pretending to be support personnel.

"Fraudulent emails targeting corporate accounts can mimic messages from corporate servers, utilities, or banks," Banco do Brasil said. "Scammers try to make these emails as convincing as possible, using logos, headers, footers, links to official sources, and a design very similar to the original."

"Just like with emails, scammers try to replicate real websites. The domains use names similar to legitimate ones, such as 'bbsupport,' 'bbrelationship,' and 'bbcustomer service.'"

Attackers also employ scare tactics, threatening recipients with account closure or deletion within 24 hours if they fail to follow the instructions. In some instances where the threat actor impersonates the bank, the victim is instructed to provide an activation code to authorize a new device.

These codes are typically sent when a customer needs to authorize a new computer to access BB Digital PJ, the company's business internet banking and self-service platform that allows corporate clients to check balances, move funds, and manage business finances online.

The support-oriented theme also extends to the new campaign highlighted by Socket, wherein the attackers instruct users to install the Firefox add-on to address a purported problem with BB Digital PJ and then are persuaded to enter a six-digit activation code supplied by technical support to trigger the data collection process.

The activity relies on 53 rotating command-and-control (C2) domains across 89 builds. The infrastructure predates the first add-on listing by 36 days.

There is no overlap suggesting the campaign is the work of a known threat actor or group. Last year, Positive Technologies highlighted a threat cluster called
[Phantom Enigma](https://thehackernews.com/2025/06/malicious-browser-extensions-infect-722.html)
that infected hundreds of users with a malicious extension for Chromium-based web browsers to siphon user authentication data associated with Banco do Brasil.

"Portuguese code comments, personas and interface text, together with the targeting, point to a Portuguese-speaking threat actor focused on Brazil," Socket said.

The disclosure comes days after Cleafy detailed a web-inject kit called
[WalletLink](https://thehackernews.com/2026/12/hackers-use-malicious-chrome-extension.html)
that's delivered via an obfuscated dropper hosted on ClickFix phishing pages and attempts to install a Chrome extension that automatically orchestrates C2 communication, credential theft, runtime configuration decryption, and other malicious activities.

"The primary objective of the TA [threat actor] is to compromise victims' workstations and manipulate legitimate banking transfers initiated by the victims themselves," Cleafy
[said](https://www.cleafy.com/cleafy-labs/walletlink-a-malicious-browser-extension-adapted-for-fraud-operations)
. "By altering the intended beneficiary and amounts, the TA redirects funds to illegitimate bank accounts controlled either directly by the threat actor or by affiliated money mules, who are subsequently responsible for handling and laundering processes."

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
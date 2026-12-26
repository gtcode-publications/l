---
ai_commentary: []
ai_commentary_meta:
  content_digest: ''
  generated_at: ''
  model: ''
  prompt_version: ''
  provider: ''
category: ai-security
date: '2026-12-26T00:43:44.884147+00:00'
exported_at: '2026-12-26T00:43:46.003194+00:00'
feed: https://feeds.feedburner.com/TheHackersNews
language: en
source_url: https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html
structured_data:
  about: []
  author: ''
  description: Five fake Meta Muse iOS apps evade Apple’s app review and steal Facebook
    sessions, enabling account takeovers despite two-factor authentication.
  headline: Five Fake Meta Muse Apps on Apple's App Store Hijack Facebook Accounts
    Despite 2FA
  inLanguage: en
  keywords: []
  main_image: ''
  original_source: https://thehackernews.com/2026/12/five-fake-meta-muse-apps-on-apples-app.html
  publisher:
    logo: /favicon.ico
    name: GTCode
title: Five Fake Meta Muse Apps on Apple's App Store Hijack Facebook Accounts Despite
  2FA
updated_at: '2026-12-26T00:43:44.884147+00:00'
url_hash: 2bccd793874989e351b880acb8e61987e6b9c705
---

Meta is introducing a new optional feature called Interests to its Muse artificial intelligence (AI) agent that lets it share users' interests and shopping preferences with Facebook and Instagram.

"This will help personalise your experience and show you better content, including more relevant ads and shopping recommendations," the social media giant
[said](https://muse.ai/blog/muse-interests-connector)
.

The company has described Interests as a summary of a user's conversations with Muse, noting that it's rolling out the feature to work with partners and solicit user feedback. It also stressed that the content will not be used to serve personalized ads before March 31, 2027.

The fundamental idea is that information gleaned from a user's chat with Muse will be used to deliver tailored content or ads they see on Facebook or Instagram. As an example, Meta said a user might see more Reels featuring scenic trails and ads about hiking gear if they have been chatting with Muse about hiking.

In addition, Meta noted that users are in the driving seat, and that they have full visibility to edit or set rules that decide what kind of data Interests may or may not share with its other apps. Users can manage Interests by opening the connector in Settings, or disconnect it entirely to stop sharing.

"Interests files are focused on tastes and preferences, and highly personal information is excluded," Meta added. "Interests is enabled for new users by default, but all users can choose to enable or disable Interests at any time."

In a separate help document, Meta said Muse runs on an isolated cloud-based virtual machine (VM) environment for each user so that no other user's agent can access it.

"When the Interests Connector is connected, Muse compiles a summary of your interests and shopping preferences in a separate Markdown (MD) file, which is a system file that Muse can read and update," the company
[said](https://www.meta.com/help/superintelligence/1047255454427887/)
.

Like other Markdown files, users can view and edit it any time. The file, Meta added, is also shared with the accounts on other products in the same Account Center as Muse for personalization and targeted advertising.

Users who have signed up for Muse before December 22, 2026, do not have this summary, but can enable it any time. For those who signed up for Muse on or after December 22, 2026, the Interests Connector will be enabled automatically.

"Even if the Interests Connector is enabled, the summary shared will not be used to personalise ads before 31 March 2027, to allow time for you to review your Interests.md file, edit it or disable the connector if desired," Meta said. "You can connect or disconnect the Interests Connector at any time in Settings."

Meta also emphasized that if users have added multiple accounts on Meta Company Products to their Accounts Center, information from Muse will be used to personalize content and recommendations across all those accounts, regardless of whether the Interests Connector is connected.

Another aspect worth highlighting is that users who have their Muse profile in the same Accounts Center as other accounts, like that of Facebook or Instagram, may see their Muse name and avatar on these accounts when they chat with Muse.

Users who wish to separate their social network account activity combined with Muse and used across them are being urged to move Muse to a different Account Center.

The development comes as Meta has begun testing with outside users a more private version of Muse where even the company cannot access the contents of users' conversations, according to
[Axios](https://www.axios.com/2026/12/19/meta-muse-ai-ad-targeting-privacy)
.

### Fake Meta Muse Apps Steal Facebook Credentials

It also coincides with the discovery of five fake apps impersonating Meta Muse on Apple's App Store that are used to steal users' Facebook accounts, according to security researcher
[Hussein Saleh](https://husseinsaleh.com/2026/12/17/fake-meta-muse-ai-apps-steal-facebook-accounts/)
. The activity mirrors a
[prior wave](https://thehackernews.com/2026/12/commercial-iphone-spyware-ultramob-went.html)
that involved the use of iOS apps impersonating Meta's Ad Manager to steal Facebook account data.

The apps, which all
[run from the same backend](https://husseinsaleh.com/fake-meta-apps-tracker/)
, are listed below. They have all been removed from the App Store as of writing.

* Muse Agent - Advertisers (Bundle ID: com.elinorfairmont.museagentchatads)
* Agen AI – Profit Tracker (Bundle ID: com.dragon.agenprofit)
* Business Manager Pilot AI (Bundle ID: com.businesspopup.pilot)
* Muse: AI Agent - AI Assistant (Bundle ID: com.muse.companion)
* Muse Ai Prompt Helper: Agent (Bundle ID: com.nine.mice.assistant)

"Each app passes Apple's review looking like a harmless AI tool, then a server flips it into a Meta login that loads the real Facebook sign-in and keeps the session," Saleh said. "Search the App Store for 'Muse,' 'Facebook,' or 'ads manager' and the paid result at the top can be one of them, carrying Meta's real Muse logo but published by someone who is not Meta."

The fact that the Meta login is a remote configuration is why it's able to bypass Apple's app review process. Once it lands on the App Store, it switches its behavior in real-time to phone an external server ("support-url.fly.dev") and retrieve a Facebook login kit.

The login page features a "Log in to with Facebook" button that, when clicked, opens a real Facebook login page where users can enter their credentials. But because the login screen opens as a browser window within the app, the instant the user signs in, their session information is captured and sent to the operator's server.

"With that live session, the attacker is already logged into your Facebook on their own machine, without your password and without tripping two-factor again, because the session was minted after the genuine login," Saleh explained.

"From there they reach whatever the account controls: Pages, ad accounts and their budgets, and linked Instagram and WhatsApp through the Accounts Center. Two-factor does not stop this, because it is spent before the session is taken, which is also why simply changing your password may not be enough."

Evidence indicates that the activity is powered by an industrial phishing service that allows an operator to  register, add an app by bundle ID, upload a hosted screen, and turn it on in real-time from a centralized dashboard hosted at "support-url.fly.dev."

"Its own front-end, in Vietnamese, describes a product that other people can sign up for, as the control-panel pages above show: open registration, one dashboard per account, an app added by bundle id, a hosted screen per app, switched on in real time," according to Saleh.

"The admin interface is in Vietnamese, which lines up with Vietnamese seller names seen across the broader set of these apps."

The operation's possible Vietnamese origins once again highlight how
[threat actors](https://thehackernews.com/2021/07/facebook-sues-4-vietnamese-for-hacking.html)
operating in the
[region](https://thehackernews.com/2023/09/vietnamese-hackers-deploy-python-based.html)
orchestrate
[various schemes](https://thehackernews.com/2026/05/30000-facebook-accounts-hacked-via.html)
to obtain unauthorized access to victims' Facebook accounts. Users who have downloaded one of the aforementioned apps are advised to uninstall them with immediate effect, sign out of other sessions from a trusted device, and change their account passwords.

Found this article interesting? Follow us on
[Google News](https://news.google.com/publications/CAAqLQgKIidDQklTRndnTWFoTUtFWFJvWldoaFkydGxjbTVsZDNNdVkyOXRLQUFQAQ)
,
[Twitter](https://twitter.com/thehackersnews)
and
[LinkedIn](https://www.linkedin.com/company/thehackernews/)
to read more exclusive content we post.
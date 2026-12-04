NEXALORA
THINK. SOLVE. EXPLORE. — PRIVACY POLICY

Last updated: 4 December 2026
Publisher and data controller: Omar Merai
Privacy and support contact: brillarhazlo@gmail.com
Country: Spain
Android package: com.amazetest.app
Applies to: version 4.0.1 (versionCode 405) and later
Developer website: https://mrzuho.github.io/

1. Introduction
NEXALORA is a single-player arrow puzzle game published by Omar Merai. There is no account, no sign-in and no profile on a developer server. The developer operates no server that receives or stores your gameplay data. The app shows advertising through Google AdMob and manages advertising consent through Google’s User Messaging Platform (UMP).

2. What is active in version 4.0.1
Feature	Status in version 4.0.1 (versionCode 405)
Campaign progress, achievements, statistics and settings	Active — stored on your device only
Android system backup	On — the app allows Android’s device backup (section 4)
Google AdMob interstitial ads	Active — at most one after every third completed level, at least 180 seconds apart
Google User Messaging Platform consent	Active — used wherever consent is required by law
Rewarded (opt-in) ads	Prepared, not active — no rewarded ad is requested
“Remove ads” in-app purchase	Prepared, not active — no product, no price, no payment flow
First-party analytics, crash-reporting, attribution or social SDK	None bundled and none initialized
Earlier versions (versionCode 401 and lower)	No advertising or billing code at all
Sections 5, 6, 7, 9, 10 and 12 below apply from version 4.0.1 onward.

3. Game data stored on your device
The game keeps its state in the app’s private storage:

Campaign progress — how many levels are unlocked, with the stars, best score and best time of each level you have played.
A snapshot of a puzzle in progress, so you can resume the level you left.
Daily Challenge and Infinity state — today’s attempt, its result, your history, streaks, the Infinity seed and how far you have travelled.
Achievements — which trophies you have earned and the date each one was earned.
Statistics — per game mode: levels completed, points, perfect clears, arrows removed, gold and diamond clears, best score, streaks and total play time.
Settings — language, Sleep Mode, brightness, music, sound-effect and ambient volume, vibration, graphics quality, background animation, motion and effect intensity, Smart Assistance, plus tutorial, hint and message flags.
Advertising state — how many levels you have completed since the last interstitial, when one was last shown, and a local count of ads shown. This is what enforces the frequency limit in section 7.
Consent state — your advertising consent choices, stored by Google’s UMP SDK on your device.
A read-only copy of a previous profile, kept once if you upgraded from an earlier campaign, so progress from that version is never destroyed.
This data is not tied to an identity and is not sent to the developer. Clearing the app’s data or uninstalling the app removes it from the device.

4. Android Auto Backup
The app declares android:allowBackup="true". If device backup is enabled on your phone or tablet and you are signed in to a Google Account, Android may include this app’s data — including the data listed in section 3 and the advertising counters — in your Google Account device backup. Google stores and protects that backup under Google’s own terms and privacy policy. The developer cannot read, restore or delete those backups.

You can turn backup off, or delete existing backups, in your device’s Android settings (for example Settings → Google → Backup). Clearing the app’s storage or uninstalling the app deletes the data on the device; a restored backup can bring it back.

5. Advertising — Google AdMob
The app uses the Google Mobile Ads SDK (legacy Android SDK, version 25.5.0) and Google AdMob. Google AdMob is the only advertising network in the app. When — and only when — the app is permitted to request an ad (section 6), Google may collect and share with itself:

Data category	What it covers
Device or other IDs	The Android advertising ID (AAID) and the app set ID
Approximate location	Your IP address and the general location derived from it. The app never requests precise location, so precise location is never available to it
App info and performance	Device model, operating-system version, language, screen size, app version and package name
App activity	Ad and app interactions: app launch, taps, ad requests, impressions, clicks, dismissals and video views
Diagnostics and performance	Diagnostic, error and performance information about the app and the advertising SDK, such as launch time, hang rate and energy use
Consent signals (declared in the Data safety form inside Device or other IDs)	The choices you make in the consent form and in Settings → Privacy options
Google states that it uses this data for advertising, for measuring ad delivery (advertising analytics), for fraud prevention and invalid-traffic detection, and to operate the advertising service. Nothing is sold. No data goes to any advertising network other than Google.

Learn more about Google’s processing: partner sites, business data and Google’s privacy policy.

6. Consent — Google User Messaging Platform
The app checks advertising consent on every launch, through Google’s UMP SDK (version 4.0.0).

The check is itself a network request. Before you see any form, the app asks Google’s consent service whether consent is required. That request tells Google the app has started, together with standard device and app information and your IP address. It also happens on later launches after you have refused, because the app must know whether your choice still applies. No advertisement is requested by that check.
The app gates every ad request on canRequestAds(). It reads that value once the consent check settles and requests an ad only when Google’s UMP SDK reports true. When Google reports false — the usual result of choosing “Do not consent”, of closing the form without choosing, or of the check not having completed — the app requests no ad at all, including a limited ad, and the game continues without ads. The app does not compute this value itself: a consent decision stored from an earlier session, or an error that falls back to that stored decision, can legitimately be reported as true even after a different choice on that launch.
If you consent, the app initializes the Google Mobile Ads SDK and may request ads. Depending on the choices you make — including through “Manage options”, where Google requires consent to Purpose 1 (store and/or access information on a device) and to Google as an advertising vendor — Google may serve personalized ads, non-personalized ads or limited ads. Limited ads use no advertising ID and no other local identifier; Google serves them only with the transparency signals it requires (Special Purposes 1 and 2, and optionally Legitimate Interest 7).
If you refuse consent, Google’s UMP SDK normally reports that ads may not be requested, and the app then requests no ad of any kind, including a limited ad: the ads SDK is never initialized and no ad request leaves the device, while the game remains fully playable. That is the expected outcome, not a rule the app enforces against Google’s answer; if Google does report true, Google’s servers still decide what may be served from the choices you made, and the app cannot widen that.
Changing your choice. Wherever Google reports that a privacy options entry point is required, the app shows Settings → Privacy options. You can use it at any time to review or change your choices; if you then allow consent, ads may be requested on the next launch or resume. Resetting or deleting your advertising ID in Android settings also affects personalization.
Outside the EEA, the UK and Switzerland, Google’s rules usually do not require the consent form. The app still checks the consent state and requests ads as local law permits. Google states that its SDK applies the decision you made when you later use the app in a region without a consent requirement.
7. When ads appear
Interstitial ads are deliberately limited:

at most one after every third completed level;
never less than 180 seconds after the previous one;
never during active gameplay, at app launch, while a tutorial card is on screen, immediately after a failed attempt, or in Sleep Mode;
never when consent does not permit ad requests.
If no ad is available, the game continues normally. A missing ad never blocks the next level and never costs you progress.

8. Application permissions
Version 4.0.1 declares exactly these permissions:

Internet access (INTERNET) and network state (ACCESS_NETWORK_STATE) — for advertising and consent traffic;
vibration (VIBRATE) — for haptic feedback you can switch off;
the advertising ID (com.google.android.gms.permission.AD_ID) — required by the Google Mobile Ads SDK on Android 13 and later;
Android Privacy Sandbox advertising permissions (ACCESS_ADSERVICES_AD_ID, ACCESS_ADSERVICES_ATTRIBUTION, ACCESS_ADSERVICES_TOPICS) — for ad measurement and interest-based advertising;
Google Play Billing (com.android.vending.BILLING) — declared for the purchase in section 9, which is disabled and starts no payment flow.
The app does not request location, camera, microphone, contacts, calendar, phone, SMS or external storage/media permissions, and does not read your photos or files. The app contains no separate first-party analytics or crash-reporting SDK.

9. In-app purchases — disabled
Version 4.0.1 contains no active in-app purchase. A one-time “remove ads” purchase is prepared in the code but switched off: no product exists in Google Play, no price is displayed and no billing flow can start.

If it is enabled in a later version, this section will be updated before that release, and then: Google Play processes the payment and the developer never sees or receives your card details; the app receives only the purchase token, product ID and order ID, stored locally so the purchase can be restored on the same account; and a purchase is honoured only after verification and is acknowledged through Google Play.

10. Rewarded ads — disabled
Opt-in rewarded ads (watch an ad to receive a cosmetic) are prepared but inactive: no rewarded ad is requested in version 4.0.1. If they are enabled, they would only play after you choose to watch one, and the data described in section 5 would apply unchanged — no new category of data would be collected.

11. Children
NEXALORA is not directed to children and is not tagged as child-directed in AdMob. The developer does not knowingly collect personal information from children. If you believe a child has used the app, clearing the app’s data or uninstalling it removes everything the game stored locally.

12. Retention and deletion
On your device — game data, advertising counters and consent state are kept until you clear the app’s storage or uninstall the app. You can do that at any time in Android settings; no request to the developer is needed.
In Android backup — Google may keep a copy under your Google Account until you delete that backup in your Android/Google settings (section 4).
At Google — information processed by Google for advertising is retained under Google’s applicable privacy and retention policies.
Deletion requests — what they are and are not. Email brillarhazlo@gmail.com with the subject “NEXALORA data deletion” and the package name com.amazetest.app to ask what data exists about you and to request its deletion. A request starts a process; it does not by itself erase data that someone else controls.
What the developer can delete: the developer holds no gameplay data and runs no account system, so there is no developer-side store to erase. The developer will confirm that in writing and give the exact steps to delete the local data (clear the app’s storage or uninstall the app) and the Android backup.
What the developer cannot delete: information that Google processes as an advertising partner. The developer cannot access, erase or restore it. Use Google’s own privacy tools, or ask the developer to forward your request to Google; Google applies its own retention and deletion rules.
Answer time: normally within 30 days, or within the period your local law requires, stating what was done and what remains with Google.
13. Security
Advertising and consent traffic uses HTTPS/TLS. Everything the game stores lives in the app’s private storage, which other apps cannot read on a non-rooted device. Because the developer keeps no player data on a server, there is no developer-side store of your progress to breach. No method of electronic storage or transmission can guarantee absolute security.

14. Your privacy rights
Depending on your country of residence and applicable law, you may have rights relating to: access to personal information; correction and deletion; restriction of processing; objection to processing; withdrawal of consent; data portability; and complaints to a data protection authority.

You can withdraw advertising consent at any time in Settings → Privacy options (where shown), and you can contact the developer about any privacy question or request using the address in section 16. For information that Google processes independently as an advertising partner, you may also use Google’s privacy tools.

15. Changes to this policy
This policy is updated when app functionality, advertising services or legal requirements change. The “last updated” date above changes with it, and the new version is published at this same address before the build that needs it is released.

16. Contact
Publisher and data controller: Omar Merai
Privacy and support email: brillarhazlo@gmail.com
Country: Spain
Application: NEXALORA (com.amazetest.app)
Website: https://mrzuho.github.io/

# Privacy Policy

This page explains what information Panchigi processes while you play and how it is handled.

Last updated · December 26, 2026

## 01 Scope

This policy applies to the Android and iOS app "Panchigi" (Korean title: 판치기: 몽이의 골목왕 도전), operated by 배광호 (Bae Kwangho). The information needed depends on the features you use. Panchigi never asks for or stores your Google or Apple password.

## 02 Information we process and why

### Guests (anonymous accounts)

When you play while connected to our server, a Firebase anonymous account is created even if you do not sign in. Stage clears and stars, story and achievement progress, in-game currency (Pang), experience points, tickets and other progress are stored on our server under that anonymous user ID. "Anonymous" means you do not sign in with a name or email address. It does not mean that no information is sent to the server.

If you later link a Google or Apple account, you can carry your guest progress over. If the account you sign in to already has a record, the one with the higher level is kept; if the levels are equal, the one with more experience points; if both are equal, the record of the existing account. Currency and progress from the two records are not added together. The record that is not kept and a guest account that is no longer needed enter the deletion process. A record that is not kept cannot be restored. If the guest record is kept, that progress moves to the account you signed in to.

### Google and Apple sign-in

Google sign-in uses the account information Google provides, such as your Google account identifier, email address and display name, together with a Firebase user identifier and authentication data. On iOS we also support Sign in with Apple, which uses an Apple user identifier and authentication data. We do not ask Apple for your name or email address. We use this information to sign you in, verify your account and control access. The game server verifies the Firebase authentication and links it to a game account identifier. Your Google display name may be used as your display name in the game until you choose a nickname.

### Game progress and online matches

We store stage, story and achievement progress, currency, experience points and reward history, tickets, nickname, and the characters, coin designs and emotes you own or use, so that you can continue playing and so that rewards can be verified.

Online features use account, room and invitation identifiers, participation and connection status, game inputs, and match progress, results and replays. Ranked play also uses your rating, wins and losses and match history. We use this information to run matches, reconnect players, verify results, handle errors and prevent abuse. Guests can play regular online matches; Ranked requires a signed-in account.

Your opponents in a match see your display name or nickname, character, coin design, emotes, match status and result. In Ranked they also see your rating. Online matches also use a game account identifier to tell players apart. Please do not put your real name or contact details in your nickname.

### Rewarded ads

Panchigi includes rewarded ads from Google Mobile Ads (AdMob). If you choose an option such as "Watch an ad to get one", you can receive tickets for watching it. To deliver and measure ads and prevent abuse, the ads SDK may process your IP address, device and app identifiers, interactions such as ad views and clicks, and diagnostic information. This may include the Android advertising ID and app set ID and, if you allow tracking, the iOS advertising identifier (IDFA). An approximate location may be estimated from your IP address.

To verify rewards, a Panchigi game account identifier and a reward request identifier are sent to Google, and our server processes the signed confirmation from Google. Ad consent is handled with Google's consent management tool (UMP); where required, a consent form is shown before ads are requested. Where consent options can be changed, you can do so under "Ad privacy" on the ticket screen. On iOS, the system's app tracking permission is also checked where required. You can also manage identifiers in the ad and tracking settings of your device.

### Error diagnostics

Mobile versions with diagnostics enabled use Sentry to send errors and crashes, unresponsive app events, session stability, app version, OS and device model, and traces of use such as screen changes, stage starts and match results. A random identifier created for each installation may be included. The purpose is to find the causes of errors and keep the service stable. "Send diagnostics" is on by default. If you turn it off in Settings, sending stops from then on. If you turn it on again, sending resumes the next time you start the app.

The app filters error reports so that account IDs, email addresses, names, authentication tokens and IP addresses are not included, and it is set not to send screenshots, screen structure or performance traces. We cannot guarantee that filtering removes all personal information. The diagnostics service may process connection information needed for communication. Turning this setting off does not affect communication with the game server or diagnostic information processed by the ads SDK.

### Usage records

From app version 0.17.0, the app sends anonymous usage records through Google Analytics for Firebase: app starts and time in the app, tutorial completion, stage starts and results, the type and result of online matches, when features open, the steps of rewarded ads, which coin design was bought, and the app version, OS and device model, approximate region such as country, and a random identifier for each installation. We use them to fix difficult parts and improve the game, not for advertising. Usage records do not include account IDs, email addresses, nicknames or advertising identifiers.

If you turn off "Send diagnostics" in Settings, usage records stop as well. If you turn it on again, sending resumes the next time you start the app. In regions where an ad consent form is required, usage records are sent only after you consent.

### In-app purchases

When you buy Pang, we process the store's order number, product, price and currency, and the time and status of the purchase, cancellation or refund, linked to your game account identifier. We use them to deliver Pang, handle refunds and support requests, prevent fraudulent payments and keep the transaction records the law requires. Payment details such as card numbers are handled by Google or Apple; Panchigi never receives them.

### Information stored on your device

Settings, cached progress and local game records are stored in the app's storage on your device. Progress saved through the server connection is also stored on the server as described above.

### Inquiries and deletion requests

We use your email address, the content of your message and anything you attach to verify and answer your request. Do not send passwords, verification codes, sign-in tokens, identity documents or other unnecessary sensitive information.

## 03 External services

We use the following external services to the extent needed to provide the game.

- **Google / Firebase Authentication**: Google sign-in, anonymous authentication, user identification and authentication data. Sign in with Apple on iOS is also linked to Firebase Authentication.
- **Apple**: Sign in with Apple and its authentication data on iOS, and the system tracking permission.
- **Amazon Web Services (AWS)**: running the game API and online matches, storing game accounts, progress, rewards, match records and replays, and processing operation logs. Storage is set up in the Seoul region (ap-northeast-2).
- **Google AdMob / UMP**: ad delivery and measurement, consent management, and the identifiers, interactions and diagnostic information needed to verify ad rewards.
- **Sentry**: the diagnostic information above and a random identifier for each installation.
- **Google Analytics for Firebase / BigQuery**: collecting, analyzing and storing the usage records above. BigQuery storage is set up in the Seoul region; Google Analytics may process data in other countries.
- **RevenueCat** (RevenueCat, Inc., USA): confirming purchases and refund status, using your game account identifier, purchase history, app and device information such as app version, OS and language, and your country. Sent over an encrypted connection when the shop loads Pang prices or you buy, and kept and deleted under RevenueCat's own rules.
- **Google Play / Apple App Store**: payment, cancellation and refunds for Pang.

**Our game server is in South Korea, so if you play from another country, your game information is transferred to and stored in South Korea.** Information sent to external services may also be processed in other countries, depending on where those services operate and on their privacy practices. Even if you do not choose rewarded ads, turn off diagnostics, or do not sign in with Google or Apple, guest play that uses the server connection still uses Firebase anonymous authentication and server storage.

See: [Google Privacy Policy](https://policies.google.com/privacy), [Privacy and Security in Firebase](https://firebase.google.com/support/privacy), [Apple Privacy Policy](https://www.apple.com/legal/privacy/), [AWS Privacy Notice](https://aws.amazon.com/privacy/), [Sentry Privacy Policy](https://sentry.io/privacy/), [RevenueCat Privacy Policy](https://www.revenuecat.com/privacy), [How Google uses information in advertising](https://policies.google.com/technologies/ads).

## 04 Retention and deletion

A guest account enters the deletion process after 180 days without use, counted from the last use confirmed by the server. You can request deletion earlier in Settings › Account › Delete records. There is no 30-day recovery period for deleted guest records. Uninstalling the app does not delete guest data on the server.

For signed-in accounts, identification, progress, currency, tickets, nickname, equipped items and Ranked history are kept for as long as needed to maintain the account and provide the service. When you request deletion of a signed-in account, it is deactivated immediately. For 30 days you can sign in again with the same account and choose "Restore account". After 30 days, the account, its authentication link and related personal records are permanently deleted from the server step by step. Completion may take additional time depending on retries and the amount of data.

Temporary rooms and regular match states expire after 1 day. Replays expire 7 days after the current version is created, and previous versions 7 days after they are replaced. Operation logs are set to be kept for 7 days. Ad reward confirmations expire after 2 days. The time of expiry and the time of actual removal from storage may differ. These short match periods do not apply to Ranked history or account progress.

When a signed-in account is permanently deleted, match results shared with opponents may be kept for those players with the link to you removed or replaced by a random identifier. When guest records are deleted or expire, personal progress and authentication data are cleaned up, while match states and replays already shared may remain until their normal expiry. Server backups may be kept for recovery for up to 35 days and cannot be accessed from the app. Firebase states that it can take up to 180 days to remove authentication data from its live and backup systems after deletion begins. This does not mean that the deleted account can still be used during that time.

Ad and diagnostic information already sent is subject to the retention and deletion policies of each provider. Sentry diagnostics use an identifier for each installation, so they are not deleted together with your game account. Please send related deletion requests to the address below. Inquiries are processed as far as needed to verify and answer them. Local data left on your device and separate backups can be removed with your device's app data settings.

Usage records are kept in BigQuery for 60 days. Google Analytics is set to keep event records for 2 months and information tied to the installation identifier for up to 14 months after the last use. Usage records are not linked to your game account, so they are not deleted together with it.

Purchase records are kept for 5 years, as the Korean Act on Consumer Protection in Electronic Commerce requires. If you delete your account, these records are kept apart from your other information for that period and then destroyed. A guest account that still holds purchased Pang is not deleted automatically after 180 days without use.

## 05 Security

We use encrypted HTTPS/WSS for online authentication and game server communication, and limit access to data through account authentication and permission checks. Do not include passwords or tokens in emails to us. If you share your device, please sign out of the app and use a screen lock. Signing out does not delete your account, and if you then play as a guest, separate guest records may be stored on the server.

## 06 Deleting your account and data

Guests can delete their data in Settings › Account › Delete records. If you signed in with Google or Apple, you can request deletion in Settings › Account › Delete account, after reading the notice and confirming your identity. For the 30-day recovery period and permanent deletion, see "Retention and deletion" above.

If you have uninstalled the app or cannot use your device, you can also request deletion of your Panchigi account and related server data by email.

1. Send an email to the address below with the subject "[Panchigi] Account and data deletion request".
2. Tell us which provider you signed in with (Google or Apple), whether you want the whole account or only certain data deleted, and any game account information you can see. If you signed in with Google, you may include that email address. If you play as a guest, tell us the account information you can see and how you have been playing. We cannot find a guest or Apple account, or confirm its owner, from an email address alone.
3. We will review your request and explain a safe way to verify your identity and the next steps. Do not send passwords, verification codes, sign-in tokens or identity documents by email.

Email: bkh961211@gmail.com

A full deletion covers your Panchigi service account, its authentication link and the personal game records stored under it. Shared match records, backups and external diagnostic information are handled as described in "Retention and deletion". Deleting your Panchigi account does not delete your Google or Apple account. Signing out or uninstalling the app does not delete your server account. Records cannot be restored after permanent deletion.

## 07 Rights of users and legal guardians

You may ask to access, correct, delete or stop the processing of your personal information. A legal guardian may also make a request after we verify their identity and authority. If you believe that information about a child under 14 has been processed without proper consent, please contact us at the address below. We will look into it and take the necessary protection or deletion measures.

## 08 Contact

Person in charge of privacy and requests: 배광호 (Bae Kwangho)
Email: bkh961211@gmail.com

You can read this page without signing in. It has no analytics, ads or forms of its own. GitHub Pages, which hosts it, may process technical information for connections and security. See the [GitHub Privacy Statement](https://docs.github.com/en/site-policy/privacy-policies/github-general-privacy-statement).

## 09 Changes to this policy

If the app's features or the way we handle information change, we update this page and its date. Important changes are announced in the app or on this page.

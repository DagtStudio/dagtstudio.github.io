---
permalink: /privacy.html
---

# Privacy Policy — Jellush: Block Match & Blast

**Last revised** December 29, 2026

**Developer:** DAGT Studio<br>
**Privacy contact:** [info@dagtstudio.com](mailto:info@dagtstudio.com)

## Your game on your device

Jellush stores your levels, scores, stars, moves, settings and game progress on your iPhone, iPad or Android device so you can return to your game. You can play without creating a game account. You can clear game data in Android's app settings. On iPhone or iPad, deleting the app removes its local container. Offloading the app keeps documents and data. A device backup may restore some progress, depending on your backup settings.

Our general release uses Google AdMob for advertising. It does not use Firebase Analytics to send gameplay events or Firebase Crashlytics to send crash reports. The presence of test tools in earlier test builds does not mean those services are enabled for players.

## Android, iPhone and iPad from version 1.1.0

The features below apply from version 1.1.0 on each platform. Availability depends on the installed version, account, region and service status. Earlier versions keep their existing save behavior.

### Game Center and iCloud saved games on iPhone and iPad

When you open the game, Jellush can check your Game Center sign-in and use a digest of your game-specific player ID to match a save to your account. If Game Center and iCloud are available, Jellush can read and sync your progress using Apple's saved games service. **Your existing local progress may be uploaded automatically, including after an update.** Check your Game Center and iCloud accounts before opening Jellush on a shared device. Local play remains available when cloud services are unavailable.

The save can include levels, stars, scores, unfinished moves, balances, items and records of consumables already delivered. Apple processes saved games under its [Game Center privacy notice](https://www.apple.com/legal/privacy/data/en/game-center/). Check the sync status in Settings → Gameplay before switching devices. If the game finds different copies, compare them before choosing one. Deleting the app or an invitation profile does not remove a copy in iCloud. Manage stored data in your Apple Account's iCloud storage settings. Apple and Google saves are separate.

### Google Play Games and automatic saves

When you open Jellush, Google Play Games can check your sign-in status and provide your player identity. If you are signed in, Jellush can read and sync your game through Google Play Games Saved Games. **If your account has no cloud copy, the game may upload your existing progress automatically, including after an update.** You can play locally while signed out. Check the account selected for Jellush in [Play Games settings](https://support.google.com/googleplay/answer/14754238?hl=en) before opening the game on a shared device.

Jellush uses a digest of your player ID and the save revision to match progress to your account. Saves can contain completed levels, stars, scores, unfinished moves, balances and items. If you have received consumable purchases, the save can also contain the product and a delivery record to prevent duplicate grants. Device preferences, invitation gifts and verified store entitlements are excluded from the cloud copy. Google also processes game account information, usage and diagnostic data as described in its [Play Games data guide](https://developer.android.com/games/pgs/data-collection).

Check sync status in **Settings → Gameplay**. A save can wait on the device for confirmation. Before switching phones, clearing data or uninstalling, confirm that the latest progress is available on the new device. If copies conflict, you may be asked which one to keep. Clearing app data or uninstalling the game does not delete a cloud save. You can [delete game data in Google Play Games](https://support.google.com/googleplay/answer/9130646?hl=en). If your device loses its record of the account link, signing back in with local progress may create a new cloud copy. For help, contact [info@dagtstudio.com](mailto:info@dagtstudio.com). Never send passwords, recovery codes or full purchase receipts.

### Optional online profiles

Players aged 18 or older can choose to use Invite & earn. You can play locally without joining. Signing in to Play Games or Game Center for cloud saves does not enroll you in invitations.

**Sign in with Apple.** On iPhone and iPad, you can link your invitation profile using Sign in with Apple. We request no name or email scope. Our service verifies the identity token, a one-time challenge and an authorization code with Apple. We use a keyed digest of your Apple account identifier for this service to link the profile, restore access and prevent repeated rewards. We store an encrypted refresh token for revoking access. If Apple reports that you withdrew access or deleted the account, we remove that token and may require sign-in again. To delete the invitation profile itself, follow the steps below.

Invitations use a private online profile. If you already have a profile, you can continue to use it. If you link a Google account, Google may include your name and email address in the identity token sent to our service. We use the token to verify the account. We check its signature, issuer, audience, time and sign-in challenge. A keyed digest of the Google account ID helps us link the profile, recover access and prevent repeated rewards. The production profile database does not store the token, your Google name or your Google email address.

During the separate closed test, online access is limited to three approved testers until January 19, 2027 at 00:00 UTC. The test service compares a hash of a verified Gmail address against the approved list on first connection. It keeps keyed digests of the matched entry and account ID in a separate test database through test closeout, including after profile deletion, to prevent reassignment and check outstanding deletion requests. Ending test access does not delete the profile. The public service uses its own database.

### Invitations

On iPhone and iPad, open the invitation link in the installed game. If you install Jellush after receiving a link, reopen it or enter the code manually.

Share your invitation link or code only with someone you choose. Google Play may pass the code to the game when the recipient installs it. The game can keep the code on the device and apply it when an eligible player joins or is already connected. The game does not read your address book. We record which profiles are linked, verified progress and rewards. The inviter can see progress counts, without your name or contact details.

To accept a code in the updated game, you must be within seven days of creating your first online profile and have yet to complete level 10. Older builds may have a shorter window. The game sends your current campaign level to check eligibility. The service counts the first verified win on each of five distinct levels after acceptance. It uses those wins to award the inviter extra lives and track eligibility for a Plus reward. Invitation progress is private to the people involved.

### How we verify play and purchases

Our service uses Cloudflare Workers, Durable Objects and D1. Google Play Integrity helps check the app version, signature, license and device using a time-limited challenge and a digest of the request. To verify invitation progress, the game can send the level, rules version, attempt reference and moves. The service replays moves in memory and keeps verification results, a record of the last attempt and information needed to reproduce the starting board on a retry. Unsent results can wait on the device until it reconnects. Scheduled cleanup runs twice a day and can be delayed by outages or a backlog.

For eligible purchases, we may exchange a pseudonymous account reference, product ID, Google Play purchase token and purchase or subscription status with Google Play. We use these to verify benefits and prevent duplicate grants. The online profile database keeps order digests and benefit records. It does not store full receipts. Attempt-specific benefits are scheduled for cleanup seven days after expiry. For some rewarded ads, the app may supply AdMob with an attempt reference and reward type. You may receive a local reward even when a win cannot be verified for an invitation.

On iPhone and iPad, App Attest helps verify that online requests come from the game. Our service can process a device-bound app key identifier, a public key, signed proofs and a counter to detect repeated requests. For eligible purchases, the service can use a pseudonymous account reference, product and transaction identifiers and Apple's signed transaction or subscription status to check delivery, expiration and refunds. The service keeps purchase digests and benefit records. Payment card details stay with the store.

### Deleting an online profile

Use **Invite & earn → My account → Delete account** or enter your unused 64-character recovery code on the [online profile deletion page](https://jellush-rank-production.dagtstudio.workers.dev/delete). Your invitation code cannot delete a profile. For help, contact [info@dagtstudio.com](mailto:info@dagtstudio.com). Never email a recovery code. Deleting your profile does not delete your local progress or Google Play Games save, or cancel a subscription.

For Sign in with Apple, deleting your profile also removes the stored refresh token and we attempt to revoke access with Apple. If Jellush is still listed under **Settings → your name → Sign in with Apple**, remove its access there. Your profile is deleted even if Apple is unavailable. This leaves your Game Center and iCloud saves in place. To stop billing, [cancel your Apple subscription separately](https://support.apple.com/en-us/118428).

We keep profile and recovery identifiers, verified attempt scores and decisions, timestamps, invitation links and reward records while your profile exists. Sessions expire after 90 days unless renewed. Profile deletion removes the active profile and its linked gameplay and invitation records. The following safeguards continue after deletion. For closed testers, the separate access record described above also remains through test closeout.

- A session digest lets us confirm a repeated deletion request for seven days.
- A keyed digest of the linked Google or Apple account ID prevents repeat invitation rewards for 90 days after deletion. These two records are removed during cleanup after their respective periods.
- A keyed digest of the original random registration request remains indefinitely, without a profile link, to prevent an old request from recreating a deleted profile.
- We keep monthly counts of deletion operations for three full calendar years after the month ends. The counts contain no player identifiers.

### Regional age protections

Where regional protections apply, including in the United States, the game may check eligibility through Google Play Age Signals. If Firebase cannot provide a country code, a backup service on Cloudflare may use your connection's IP address to estimate your country for privacy and age protections. The lookup sends no age answer, player ID or GPS coordinates. Online requests can also expose connection information such as IP addresses to the service handling the request.

## Advertising and privacy choices

On versions that use regional advertising controls, Jellush first sends an HTTPS request to its country lookup service on Google Firebase Hosting. Hosting uses the connection's IP address to estimate the country. The game uses the country code for the current session to decide which age and advertising choices to show. The request does not include a player ID, an age answer or GPS coordinates. If the country cannot be determined, you can keep playing and the game skips ad requests.

In the European Economic Area, the United Kingdom and Switzerland, these versions ask for an age range. The game saves the answer on your device and uses it to decide whether ads are allowed and which age protections to apply. Where ads are allowed, Google's consent tool may also display a privacy message. Google states that Firebase Hosting retains IP data for a few months for abuse detection and usage analysis. [Firebase privacy and retention information](https://firebase.google.com/support/privacy).

In Brazil, supported versions use Google Play Age Signals or Apple's Declared Age Range to apply age protections. You can keep playing if you decline to share your age range. If the service is unavailable or the result does not confirm that your age range starts at 18 or above, these versions keep ads off. The game uses the result in memory on your device and does not send your age range to AdMob, Firebase or the country lookup service. Other advertising privacy choices continue to apply.

When ads are enabled and requested, the Google Mobile Ads SDK collects and shares data with Google for advertising, analytics and fraud prevention. This includes:

- The device's IP address, which can be used to estimate approximate location.
- App and ad interactions, such as app launches, taps and video views.
- Diagnostics, such as launch time, hangs and energy use.
- Device identifiers, such as the Android advertising ID when available and the app set ID.

**Tracking permission on iPhone and iPad.** Where age and regional checks allow, the game may request Apple's tracking permission. With your permission, advertising partners can use your device's advertising identifier to measure ad performance across other companies' apps and websites. If you decline, turn permission off later or your device restricts tracking, the identifier remains unavailable for tracking. You can keep playing. On supported versions, ads that do not require tracking may still appear if your other privacy choices and regional rules allow them. You can change your choice in your device's Tracking settings. [Apple's guide to tracking permissions](https://support.apple.com/en-us/102420).

On iOS, Google describes its Mobile Ads SDK as potentially processing IP addresses to estimate coarse location, app or developer-scoped device identifiers, ads seen, launches, taps, video views, performance information and SDK diagnostics. Google and participating ad partners may use this information to deliver and measure ads, improve performance and prevent fraud. A rewarded ad can give you an in-game benefit when the game receives the completion event. The iOS advertising configuration disables publisher first-party ID and publisher privacy personalization. The ad and consent SDKs may still make network requests and process data when their functions are used. See [Google's iOS SDK data disclosures](https://developers.google.com/admob/ios/privacy/data-disclosure).

Jellush may show banner, interstitial and rewarded ads. Where applicable, Google's consent tools provide advertising privacy choices. You can revisit the available choices through the game's advertising privacy settings. Android also provides system controls for your advertising ID. In the current releases Jellush disables publisher ad personalization on Android and iOS. Depending on regional permissions, age protections and your choices, ads may be non-personalized, limited or unavailable. For [programmatic limited ads](https://support.google.com/admob/answer/10105530?hl=en), Google may use cookies and local storage solely to detect invalid traffic and prevent fraud. AdMob encrypts these transmissions in transit. Google's processing and retention are described in [Google's Privacy Policy](https://policies.google.com/privacy) and [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites).

### Advertising partners and ad auctions

Android release 26 and the iOS 1.1.0 configuration include the [Unity Ads](https://unity.com/legal/game-player-and-app-user-privacy-policy) and [Mintegral](https://www.mintegral.com/en/privacy) advertising SDKs. When the Android app opens, a Mintegral component registers to observe when the app moves between the foreground and background. Advertising software can process device and app information during initialization, before an ad appears. Jellush instructs Unity Ads to use non-personalized ads and sends Mintegral a negative consent signal and a do-not-track instruction before initializing AdMob.

When your choices and the game's age and regional checks allow an ad request, AdMob can ask eligible partners to bid for the same space. The partners depend on the version, market and active ad settings. They can include the two SDK providers above, [InMobi Exchange](https://advertising.inmobi.com/privacy-policy), [PubMatic](https://pubmatic.com/legal/privacy-policy/) and [Magnite](https://www.magnite.com/legal/advertising-platform-privacy-policy/). [Index Exchange](https://www.indexexchange.com/privacy/exchange-platform-privacy-policy/) may receive bid requests if approved and enabled through AdMob. It has no separate SDK in this release.

A partner may receive a request even if its ad is never shown. The request can include the app name, ad format, device and operating system information, IP address, approximate location, privacy choices and permitted identifiers. Advertising SDKs may also process app usage times, ad views, taps, video playback and technical diagnostics. Partners use this information to operate their services, bid, deliver and measure ads, and detect fraud. Where your choices and device permissions allow, partners may use advertising identifiers to measure ads across apps.

You can review your choices in the game's advertising privacy settings and in your device settings. For partner-specific options, see [InMobi's opt-out page](https://advertising.inmobi.com/page/opt-out/), [PubMatic's privacy choices](https://pubmatic.com/legal/your-privacy-choices/) and the privacy policies linked above.

## Purchases and support

In versions that offer purchases, you can buy end-of-level ad removal, lifetime Jellush Plus or a weekly Jellush Plus subscription through the App Store or Google Play. Version 1.1.0 also offers consumable items such as lives and boosters. The game uses the store's product and price information to show offers and checks transaction and subscription status to grant or restore benefits. The store handles payment and manages your subscription.

If you test an iOS beta through TestFlight, Apple handles invitations and may share usage reports, crashes and feedback you submit with the developer. [Apple explains TestFlight privacy here](https://testflight.apple.com/).

The game uses product identifiers and store-issued transaction information to recognize purchases. Payment card details stay with the payment provider. If you email us, we receive the email address, message and any details you choose to send. We use them to respond to your request.

## Data Retention and Deletion

We retain information only as long as reasonably necessary for gameplay functionality, analytics, advertising operations, technical diagnostics, support, and applicable legal obligations.

Locally stored gameplay data generally remains until removed through available application or device controls.

Google processes advertising and related diagnostic data under its own retention and deletion policies.

### Request deletion of specific data

You can request deletion of specific data without closing your online profile. Email [info@dagtstudio.com](mailto:info@dagtstudio.com) with the subject **Jellush data deletion**. Tell us what to remove, such as a support conversation, and provide enough context to locate it, such as the date and the address you used to contact us. Never send a password, a recovery code, a Google token or a payment receipt. We may need to verify your request. We will explain if we need to keep a record for fraud prevention or to meet a legal obligation.

To manage a cloud save, use [Google Play Games data controls](https://support.google.com/googleplay/answer/9130646?hl=en) on Android or [iCloud storage settings](https://support.apple.com/en-us/108922) on iPhone and iPad. To remove the whole invitation profile, use the [profile deletion page](https://jellush-rank-production.dagtstudio.workers.dev/delete). The retention periods under **Deleting an online profile** apply.

We will review requests and take appropriate action in accordance with applicable law and available technical identification and deletion capabilities.

Some aggregated or irreversibly de-identified information may no longer be attributable to an individual user.

## Data Security

We use reasonable technical and organizational measures designed to protect information against unauthorized access, disclosure, alteration, and loss.

Google advertising services use security measures for transmitted information, including encrypted network communication.

No method of electronic transmission or storage can be guaranteed to be completely secure.

## Children's Privacy

Jellush is intended for users aged 13 and older.

We do not intentionally design the Game to solicit personal information from children under 13.

Age-related privacy requirements may vary depending on the user's country or region.

Where applicable, additional protections are applied to users who are legally considered minors.

If you believe a child has provided personal information inappropriately, please contact info@dagtstudio.com.

## International Data Processing

Information processed through our third-party service providers may be transferred to and processed in countries other than your country of residence.

Such processing is subject to applicable laws and the relevant service providers' data protection mechanisms.

## Your Privacy Rights

Depending on your location and applicable law, you may have rights to:

- Request access to information associated with you
- Request correction or deletion
- Withdraw applicable consent
- Object to or restrict certain processing activities
- Manage relevant advertising privacy preferences

To exercise applicable rights, contact us at the address below.

**info@dagtstudio.com**

We may need additional information to identify the relevant data without collecting unnecessary personal information.

## Changes to This Privacy Policy

We may update this Privacy Policy when our services, data practices, or legal obligations change.

Updates will be published on this page with a revised effective date.

## Contact Us

For privacy questions, data requests, or other inquiries:

**DAGT Studio**<br>
Email: info@dagtstudio.com<br>
Website: https://dagtstudio.github.io/

[Jellush player support](support.html) · [Türkçe oyuncu desteği](destek.html)

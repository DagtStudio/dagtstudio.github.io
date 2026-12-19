---
permalink: /privacy.html
---

# Privacy Policy — Jellush: Block Match & Blast

**Last revised:** December 20, 2026

**Developer:** DAGT Studio<br>
**Privacy contact:** [info@dagtstudio.com](mailto:info@dagtstudio.com)

## Your game on your device

Jellush stores your levels, scores, stars, moves, settings and game progress on your iPhone, iPad or Android device so you can return to your game. You can play without creating a game account. You can clear game data in Android's app settings. On iPhone or iPad, deleting the app removes its local container. Offloading the app keeps documents and data. A device backup may restore some progress, depending on your backup settings.

Our general release uses Google AdMob for advertising. It does not use Firebase Analytics to send gameplay events or Firebase Crashlytics to send crash reports. The presence of test tools in earlier test builds does not mean those services are enabled for players.

## Android 1.1.0 closed test

The following changes apply to the Android test version. They do not change how earlier versions save your game.

### Google Play Games and automatic saves

When you open the test version, Google Play Games can check your sign-in status and provide your player identity. If you are signed in, Jellush can read and sync your game through Google Play Games Saved Games. **If your account has no cloud copy, the game may upload your existing progress automatically, including after an update.** You can play locally while signed out. Check the account selected for Jellush in [Play Games settings](https://support.google.com/googleplay/answer/14754238?hl=en) before opening the game on a shared device.

Jellush uses a digest of your player ID and the save revision to match progress to your account. Saves can contain completed levels, stars, scores, unfinished moves, balances and items. If you have received consumable purchases, the save can also contain the product and a delivery record to prevent duplicate grants. Device preferences, invitation gifts and verified store entitlements are excluded from the cloud copy. Google also processes game account information, usage and diagnostic data as described in its [Play Games data guide](https://developer.android.com/games/pgs/data-collection).

Check sync status in **Settings → Gameplay**. If copies conflict, you may be asked which one to keep. Clearing app data or uninstalling the game does not delete a cloud save. You can [delete game data in Google Play Games](https://support.google.com/googleplay/answer/9130646?hl=en). If your device loses its record of the account link, signing back in with local progress may create a new cloud copy. For help, contact [info@dagtstudio.com](mailto:info@dagtstudio.com). Never send passwords, recovery codes or full purchase receipts.

### Test access, invitations and age protections

Google Play can provide an installation referral when you first launch the game. Jellush can keep a valid invitation code on your device so you can use it later. It does not read your address book. A Play Games sign-in does not enroll you in rankings or invitations. These features require separate participation, are limited to players aged 18 or older and may be unavailable during testing.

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

## Purchases and support

The first iOS TestFlight build, 1.0.0 (1), has purchases switched off. In versions that offer purchases, you can buy end-of-level ad removal, lifetime Jellush Plus or a weekly Jellush Plus subscription through the App Store or Google Play. The game uses the store's product and price information to show offers and checks transaction and subscription status to grant or restore benefits. The store handles payment and manages your subscription.

If you test an iOS beta through TestFlight, Apple handles invitations and may share usage reports, crashes and feedback you submit with the developer. [Apple explains TestFlight privacy here](https://testflight.apple.com/).

The game uses product identifiers and store-issued transaction information to recognize purchases. Payment card details stay with the payment provider. If you email us, we receive the email address, message and any details you choose to send. We use them to respond to your request.

## Data Retention and Deletion

We retain information only as long as reasonably necessary for gameplay functionality, analytics, advertising operations, technical diagnostics, support, and applicable legal obligations.

Locally stored gameplay data generally remains until removed through available application or device controls.

Google processes advertising and related diagnostic data under its own retention and deletion policies.

You may request information about the processing or deletion of data associated with your use of Jellush by contacting:

**info@dagtstudio.com**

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

To exercise applicable rights, contact:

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

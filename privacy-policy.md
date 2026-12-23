---
title: Privacy Policy
---

# Privacy Policy — BitArcade: GBA & SNES Emulator

**Effective date:** 23 December 2026
**App:** BitArcade: GBA & SNES Emulator (Android, package `com.txclabs.gba`)
**Developer:** TXC Labs ("we", "us")

This policy explains what information BitArcade handles, where it is kept, and the choices you have.
In short: **BitArcade has no accounts. The free version shows ads from Google AdMob, which uses your device's
advertising ID. The app also uses Google Analytics for Firebase to count which features are used, without
game titles, file names or anything that identifies you. BitArcade Premium removes all ads. Your games, saves
and settings stay on your device.** If you buy BitArcade Premium, the purchase is handled by Google Play.

## 1. Information we collect

We do not collect personal information ourselves. We do not run servers that receive data from the app.
The app contains Google services that collect data on their own, described below: the Google Mobile Ads
SDK (free version), Google Analytics for Firebase, Firebase Remote Config and Google Play Billing.

**BitArcade Premium (optional purchase).** Purchases are made through Google Play Billing. Google Play
handles the payment; we never receive your name, email address or payment details. The app only receives
the purchase status from Google Play on your device (which Premium product, whether it is active, and a
purchase token it uses to confirm the purchase) so it can unlock Premium. Premium is offered as weekly and
monthly subscriptions and as a one-time lifetime purchase (a yearly subscription is no longer sold, but
existing yearly subscribers keep Premium). Google's [Privacy Policy](https://policies.google.com/privacy)
applies to the payment itself.

**Advertising (Google AdMob).** The free version of the app shows ads served by Google AdMob, using the
Google Mobile Ads SDK. The ads are:

- a banner above the bottom tab bar;
- native ad cards on Home, in Explore, in the in-game pause menu, on the language screen and on the first-run
  screens;
- a full-screen ad that sometimes appears after the launch screen, when you start a game from the theme screen,
  when you leave a game or when you close the Premium screen;
- an app open ad that sometimes appears when you open or return to the app;
- optional rewarded ads that you can choose to watch to unlock extra save slots or fast-forward speed.

To show ads, measure them and prevent fraud, the SDK collects and shares with Google your device's
advertising ID (the SDK adds the Android `AD_ID` permission), your IP address, device and app
information, and how you interact with ads. The SDK also declares Android's Privacy Sandbox ad permissions
(`ACCESS_ADSERVICES_AD_ID`, `ACCESS_ADSERVICES_ATTRIBUTION` and `ACCESS_ADSERVICES_TOPICS`), so on devices
that support it Google may use Android's ad APIs (such as Topics and attribution) for ads. Where you have
consented, Google may use this to show personalised ads. We do not receive this data. Learn more:

- [Google Privacy Policy](https://policies.google.com/privacy)
- [How Google uses information from sites or apps that use its services](https://policies.google.com/technologies/partner-sites)
- [AdMob partners list](https://support.google.com/admob/answer/9012903)

**Usage statistics (Google Analytics for Firebase).** To learn which parts of the app people use and where
they stop during first-run setup, the app uses Google Analytics for Firebase. Collection is switched off when
the app is installed and starts only after the consent step described below. The app sends short events such
as: a game was started (with the console it runs on, for example "gba" or "snes"), a theme was applied (with
the theme's id), the Explore tab was opened, a game was downloaded, a game file was opened, a Premium purchase
succeeded or failed, whether a splash-screen ad was shown, and which first-run step you reached (including the
consoles you chose and whether you said you already have game files). These events never contain game
titles, file names or content, and no name or email address. Besides these events, the Firebase SDK
automatically collects a random app-installation ID, your IP address (used for approximate location such as
your country), the device model, Android version, app version, language and basic usage such as when the app
was opened. On devices where the advertising ID is available, Firebase may also use it. This data goes to
Google, which keeps it according to its own retention settings; we see it only in aggregated reports in the
Firebase console. Learn more: [Firebase privacy information](https://firebase.google.com/support/privacy)

**App configuration (Google Firebase Remote Config).** The app uses Google Firebase Remote Config to download a
small configuration from Google's Firebase servers: whether ads are on and which ad units to use. To do this,
Firebase uses a Firebase installation ID (a random identifier for this app install, not the advertising ID),
your IP address, and basic app and device information (app version, platform, language). It contains no personal
information that you type into the app.

**Consent.** In the European Economic Area, the UK, Switzerland and some US states, Google's User
Messaging Platform (UMP) consent form is shown before ads load. Ads and usage statistics start only after this
step, and only if it allows them.

**Your choices**

- Change your consent choice any time in Settings, "Ads privacy settings". This row only appears
  where consent is required.
- Reset or delete your advertising ID in Android settings (Settings, Privacy or Google, Ads).
- Manage Android's ad privacy settings (such as Topics and ad measurement) in Android settings (Privacy, Ads or Ad privacy).
- Buy BitArcade Premium, which turns all ads off.

## 2. Information stored only on your device

To work, the app keeps the following in its private storage on your phone. We cannot see or access it.

| What | Why |
|---|---|
| Your game library: game title, game code read from the ROM header, the location of the file you picked, when you added and last played it | To show and open your games |
| Sample games that come with the app, copied out of the app the first time you play them | So you can play them |
| Games you download from the in-app game list, and each game's cover image saved next to it | So you can play them and Home can show them offline |
| BIOS files you choose to import (needed by some consoles) | So those consoles can start |
| Battery saves (`.sav`), save states and the automatic save made when you leave a game | So your progress is kept |
| DIY themes you make: button positions, sizes and colors, stickers and backgrounds, including copies of the pictures you pick | To show your handhelds |
| Daily check-in progress and the skins you collected | To give you your rewards |
| Settings: language, sound volume, auto save, frame skip, FPS display, console colors and the theme you picked for each console | To remember your preferences |
| Your consent choice, and the extra save slots or speed options you unlocked with rewarded ads | To respect your choice and keep what you earned |
| Whether Premium is active (a yes/no flag, checked again with Google Play when the app starts) | To unlock Premium features offline |

When you add a game or a BIOS file from your device, you choose the file with Android's system file picker. The
app can read only the files you pick, and only to load them as games or BIOS files. It does not scan or upload
your other files.

When you use your own picture as a theme background or sticker, you choose it with Android's photo picker. The app
keeps a resized copy in its private storage. The picture is never uploaded.

## 3. Internet use

The app uses the internet only in these cases:

- **Downloading games.** When you open "Download games" (or choose free games during first-run setup), the app
  loads the list of free/homebrew games (a JSON file) and each game's cover image from the app's site on GitHub
  Pages (tangxuanchien.github.io). The game files you choose come from each game's author (their GitHub release
  or repository). Downloads are checked against a checksum and saved in the app's private storage.
- **Explore tab and first-run console pictures.** The Explore tab shows a list of games that is built into the
  app, with cover pictures that the app loads from a third-party image host (cache.downloadroms.io). The first-run
  screen where you choose your consoles loads six pictures from the same host. When you tap a game in Explore, its
  page on a third-party website opens in your browser. We do not run these hosts or websites. Like any web
  request, loading a picture gives the host your IP address and basic technical information, and their own privacy
  policies apply. We do not host or provide game files through Explore.
- **Links you tap.** Rate us, Privacy Policy, Terms of Use and the source-code links on the Open source
  licenses page open in your browser or the Google Play Store app. The "More free games on the web" card in
  Download games opens free homebrew sites (Homebrew Hub and itch.io) in your browser. We do not control
  those sites, and their own privacy policies apply.
- **Google Play.** To show Premium prices and confirm purchases, the app talks to the Google Play app on
  your device, which contacts Google's servers. Manage subscription opens Google Play.
- **Ads.** In the free version, the app sends ad requests to Google's ad servers and receives ads from them.
- **Usage statistics and settings.** The app sends the events described in section 1 to Google Analytics for
  Firebase, and checks Firebase Remote Config (Google) for the ad settings.
- **Share and feedback.** Share app opens Android's share sheet with a link to the app. Send feedback opens
  your email app addressed to us; we receive only what you choose to send.

These requests go directly to those hosts. Like any web request, they receive your IP address and basic
technical information. We do not receive this. Those hosts' own privacy policies apply, for example the
[GitHub Privacy Statement](https://docs.github.com/site-policy/privacy-policies/github-general-privacy-statement).

Playing games, saving and loading do not need the internet.

## 4. Android backup

If you have Android Backup turned on, Android may include the app's settings (including the Premium flag and the
extra save slots you unlocked with ads), the game library list and battery saves in your device backup (for example
to your Google account), so they can be restored on a new phone. This is handled by Android and your backup
provider, not by us. You can turn backup off in your device settings.

## 5. Sharing

We do not collect or sell personal information ourselves. The Google AdMob SDK in the free version shares
the data described in section 1 with Google and its ad partners, Google Analytics for Firebase and Firebase
Remote Config receive the data described in section 1, and Google Play Billing handles purchases. The image and
web hosts in section 3 receive the technical information every web request contains.

## 6. Keeping and deleting data

- Deleting a downloaded game (Delete in Download games, or removing it from Home) deletes its file and
  cover image. Your saves stay on your device.
- Turning off Auto save stops new automatic saves.
- Clearing the app's storage in Android settings, or uninstalling the app, deletes everything the app
  stored on your device.
- We do not link usage statistics to your identity: the events carry no name, email or game title. Resetting your
  advertising ID in Android settings, or uninstalling the app, stops new data from being linked to the same device.

## 7. Children

The app is not directed at children under 13, and it does not knowingly collect information from
anyone, including children. Ads are not intended for children.

## 8. Security

Your data stays in the app's private storage, which other apps cannot read. Downloads use HTTPS.

## 9. Changes to this policy

If we change this policy, we will update this page and its effective date. Material changes will also be
noted in the app's release notes.

## 10. Contact

Questions about this policy: **tangxuanchien511@gmail.com**

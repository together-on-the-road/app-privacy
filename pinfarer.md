---
title: "Pinfarer — Privacy Policy"
description: "How the Pinfarer travel log for iPhone and Android handles your data."
---

# Pinfarer — Privacy Policy

**Application:** Pinfarer (called Wanderpin until December 2026)
**Bundle ID / package:** `com.togetherontheroadteam.wanderpin`
**Platforms:** iOS, Android
**Publisher:** Together On The Road
**Effective date:** 26 December 2026
**Contact:** together.on.the.road.team@gmail.com

Pinfarer is a personal travel log: you mark the countries and cities you have been
to, keep trips with stops, notes and links to your photos, and see it all on a globe.
This policy explains what the app does with data, and what it does not.

## The short version

- Pinfarer has no accounts and no sign-in of its own, and we run no server. We never
  see your travel log.
- Everything you enter is stored on your phone. If you turn backup on, one backup file
  goes to **your own** iCloud Drive (iPhone) or **your own** Google Drive (Android), in
  a hidden app folder. It does not come to us.
- Photos stay in your phone's photo library. Pinfarer keeps only a reference to each
  photo you link, plus its date and place, so it can show it in your trip. It never
  copies or uploads your photos. "Find trips in photos" and the Google Maps Timeline
  import work on your phone; nothing they read is sent anywhere.
- The app shows ads from Google AdMob, which uses an advertising identifier. You can
  remove the ads with a one-time purchase.
- Pinfarer has no analytics and no crash reporting of its own. Google's advertising
  software collects some diagnostic data of its own; see Advertising below.

## Your travel log

Countries, cities, people you add (for example family members you travel with),
trips, stops, notes and the dates you enter are stored in a database inside the app on
your phone. We have no copy of them. Deleting the app deletes them, and Settings →
"Erase all data on this phone" deletes them without uninstalling. On Android,
Pinfarer opts out of Android's own automatic app backup and device-to-device
transfer, so the log leaves the phone only through the backup described below.

## Backup

Backup is off until you turn it on.

- **iPhone:** the backup file is written to the app's container in your iCloud Drive,
  using your Apple ID that is already signed in on the phone.
- **Android:** you choose a Google account, and Android asks you to let Pinfarer use
  only its own hidden app-data folder in that account's Google Drive (the
  `drive.appdata` permission). Pinfarer cannot see or touch any other file in your
  Drive. Pinfarer receives the access token from Google on your phone; we never get
  your account name, password or token.

The backup is one compressed file containing your travel log as described above. For
the photos you linked it holds each photo's reference, its date and the location
stored in the photo, which can be precise. The file goes only to your own cloud
account, never to us. Because it leaves the phone, the Data safety section on Google
Play lists "precise location" and "other user-generated content" as collected,
optional, for app functionality: that entry is this backup file and nothing else. It
is encrypted by Apple or Google with their own keys while it is stored and on the way
to them; Pinfarer adds no encryption of its own, so it is **not** end-to-end
encrypted. Anyone who can open your iCloud or Google account, and Apple or Google
themselves, could in principle read it. Their privacy policies apply to it:
[Apple](https://www.apple.com/legal/privacy/) and
[Google](https://policies.google.com/privacy).

Settings → Backup → "Delete the backup" deletes the file from your cloud. You can also
export the same file yourself and share it wherever you choose; where it goes then is
up to you.

## Photos

When you link photos to a trip, the app asks for access to your photo library (on
iPhone you can allow only selected photos). It reads each photo's identifier, the date
it was taken and, if the photo has one, the location stored in it, to suggest which
stop a photo belongs to. It stores only the identifier, date and location in its
database, never the image. The images never leave your phone through Pinfarer. A
backup contains the references, not the photos.

"Find trips in photos" (in the Trips menu) runs only when you start it. It goes through
your whole photo library on your phone and reads each photo's identifier, date and
stored location, and nothing else, to suggest trips you have not logged yet. The
suggestions you tick are saved as trips with references to their photos; the rest is
discarded. On Android the app asks for access to photo locations for this, because
Android removes them otherwise.

## Google Maps Timeline import

"Import Google Maps Timeline" reads a Timeline export file that you pick yourself. The
file is read on your phone to suggest trips by country, city and day; Pinfarer does
not connect to your Google account for this and does not upload the file. Only the
trips you tick are saved.

## Advertising

Pinfarer shows a banner and, at most a few times a day, a full-screen ad, both from
Google AdMob. Before any ad is requested:

- in the EEA, the UK and Switzerland (and where else the law requires it), Google's
  consent form asks whether you agree to personalised ads; you can change your choice
  at any time in Settings → Privacy options;
- in US states whose privacy laws give you this right, you can opt out of the sale or
  sharing of your data for advertising in Settings → Privacy options;
- on iPhone, iOS then asks whether Pinfarer may use the advertising identifier for
  tracking (App Tracking Transparency), unless you have already declined in the
  consent form. If you say no, the identifier is not used.

To choose and measure ads, Google may collect your device's advertising identifier,
IP address, coarse location derived from it, device and app information, how you
interact with ads and with the app while ads are shown, and diagnostic data from its
advertising software (crash logs and performance data). Google uses this for
advertising, for analytics and measurement of the ads, and to prevent fraud. Pinfarer
never sends Google anything from your travel log, your photos or your notes. How Google uses this data is described at
[How Google uses information from sites or apps that use our services](https://policies.google.com/technologies/partner-sites).
You can reset or delete your advertising identifier, or opt out of personalised ads,
in your phone's settings.

The ads are not directed at children.

## Removing ads

"Remove ads" is a one-time purchase made through the App Store or Google Play. The
store handles the payment; we never see your payment details. The app remembers on
your phone that the purchase was made, and asks the store to restore it on your other
phones. Once ads are removed, Pinfarer makes no ad or consent requests at all.

## Data we do not collect

We do not receive your name, e-mail address, contacts or precise location, and we run
no analytics, no crash reporting and no server of our own. Locations stored in your
linked photos stay on your phone and, if you turn backup on, in the backup file in
your own cloud account (see Backup). The only diagnostic data
collected in the app is what Google's advertising software collects for itself, as
described under Advertising. Pinfarer does not use
your phone's GPS; places come from the map you tap and from locations stored in your
photos.

## Children

Pinfarer is not directed at children under 13 (or the minimum age in your country)
and we do not knowingly collect personal information from children. You may add
children as people in your own travel log; that information stays on your phone and in
your own backup.

## Permissions in the installed app

| Permission | Why |
| --- | --- |
| Photo library (`NSPhotoLibraryUsageDescription`; Android `READ_MEDIA_IMAGES`, `READ_MEDIA_VISUAL_USER_SELECTED`, `READ_EXTERNAL_STORAGE` up to Android 12) | Linking your photos to trips, and finding trips in your photos. Asked only when you add photos or start "Find trips in photos". |
| `ACCESS_MEDIA_LOCATION` (Android) | Reading the location stored in a photo, to suggest its stop and to find trips. |
| Tracking (`NSUserTrackingUsageDescription`, iPhone) | The App Tracking Transparency question for ads. |
| `INTERNET`, `ACCESS_NETWORK_STATE` | Backup to your cloud, ads, and the store purchase. |
| `com.google.android.gms.permission.AD_ID`, `ACCESS_ADSERVICES_AD_ID`, `ACCESS_ADSERVICES_ATTRIBUTION`, `ACCESS_ADSERVICES_TOPICS` | Merged in by the Google Mobile Ads SDK: the advertising identifier and Android's Privacy Sandbox. |
| `com.android.vending.BILLING` | The "Remove ads" purchase through Google Play. |
| `WAKE_LOCK`, `FOREGROUND_SERVICE` | Merged in by Android's WorkManager, which the Google libraries use for background tasks. |
| `USE_BIOMETRIC`, `USE_FINGERPRINT` | Merged in by Google's sign-in library for choosing the backup account. Pinfarer never asks for your fingerprint or face. |

## Your rights

Depending on where you live, you may have the right to access, correct, delete or
export personal data about you, to object to or restrict its processing, and to
withdraw consent. Because we hold none of your travel log, you exercise most of this
directly in the app: export the backup file, edit or delete entries, erase all data,
and delete the cloud backup. For advertising data, use Privacy options in the app, your
phone's ad settings or Google's links above, or write to us and we will help.

## Changes to this policy

If this policy changes materially we will update this page and the effective date at
the top of it. The version published here is always the current one.

## Contact

together.on.the.road.team@gmail.com

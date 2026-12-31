# Privacy Policy, Wobble Cake

**Effective date: 2026-12-31**

This policy explains what Wobble Cake collects, and why. Casual Diamond Games makes this game. This
game runs on Android, published under the application ID `com.casualdiamondgames.wobblecake`.

This document describes the game as it stands today. It does not describe every service the
developer might add later.

## What the game collects, and why

The game uses outside services from Unity and Google.

### Advertising: Unity LevelPlay

The game shows interstitial and rewarded video advertisements through the Unity LevelPlay SDK.
LevelPlay is an ad mediation service: it can request advertisements from several ad networks. The
networks enabled for this game are Unity Ads and ironSource Ads.

Unity states that the LevelPlay SDK collects and shares approximate location, ad interactions, and
device or other IDs, and that it collects diagnostics. It uses them for analytics, fraud
prevention, security, compliance, and advertising. Unity states that the Unity Ads SDK also collects
and shares personal identifiers, purchase history, app usage times, and app diagnostics. The game
asks Android for the advertising ID and for the Android ad attribution and ad topics permissions.

The game does not choose what these SDKs collect. It asks you before it starts the advertising
service, as described in Consent below.

### Purchases: Unity IAP and Google Play Billing

The game sells two items through Unity IAP, talking to Google Play Billing: "Remove Ads" and a
cosmetic bundle.

A purchase is handled by Google Play. The game itself sees only which of the two items the account
already owns, so it can unlock them. The game does not see payment details, card numbers, or billing
addresses.

Unity states that its purchasing SDK collects approximate location, personal identifiers, purchase
history, crash logs, diagnostics, performance data, and device or other IDs, and that it does not
share them. The game's two consent questions do not control the purchasing SDK.

### Analytics: Unity Analytics

The game can record gameplay events through the Unity Analytics SDK. Collection is off by default
and only starts if the player agrees, as described in Consent below.

When the player agrees, the game records these events:

| Event | What it records |
|---|---|
| Run started | The random seed the run used. |
| Run ended | Floors cleared, final score, perfect placements, how the run ended, and whether a continue was bought. |
| Run abandoned | Floors cleared and the run's seed, for a run the player quit instead of finishing. |
| Rewarded offer shown | Which rewarded advertisement offer was shown. |
| Rewarded offer finished | Which offer, and whether the player watched it through. |
| Interstitial shown | That an advertisement break was shown, between runs. |

None of these events carry a player's name, email, or any other personal detail; they describe
gameplay only.

Unity states that Analytics also collects your IP address, an installation ID, and approximate
location, and keeps personal data for 13 months by default.

### Online leaderboard: Unity Gaming Services

The game has a daily challenge with an online leaderboard. The game signs the device in anonymously
(no account, no email, no name) and submits the player's score.

A submitted score carries a small text block called a "run proof": the run's seed, the timing of
the player's taps, when a continue was used, and the versions of the game rules. This lets a checker
confirm the score is real. The proof describes gameplay inputs only. It does not describe the player.

### Server-side score check: Unity Cloud Code

Casual Diamond Games runs a score check on Unity Cloud Code. The game sends the day number, the
score, and the run proof to it. The server replays the run and writes the score to the leaderboard
only if the replay matches.

## Data sent over the network

Unity states that each of its SDKs named above encrypts the data it collects in transit.

## Consent

The game asks two separate consent questions, the first time it is played. The default for both is
refuse.

**Analytics.** Analytics collection starts only after you agree. When you withdraw, the game stops
sending its events and tells the SDK to stop its own collection.

**Ads, every region.** The game starts the Unity LevelPlay advertising service only after you agree,
so it requests no advertisements before that. The settings screen has an Ads switch where you can
withdraw your answer at any time. The game then tells the SDK that consent is off and stops showing
advertisements already loaded.

## Children

This game does not target children. In the advertising services' settings it is marked as not
directed to children.

## Data retention and deletion

The game keeps two kinds of data outside the device:

- **An anonymous Unity Gaming Services player ID.** Anonymous sign-in creates it the first time the
  game uses the online leaderboard. It identifies the installation, not the person.
- **Leaderboard scores**, attached to that anonymous ID.

A settings row ("Delete My Data") deletes the anonymous player account. It asks for a second tap
first. When that succeeds, it also erases the game's data on the device and starts the game again:
progress is lost and both consent questions are asked again. Purchases stay, because Google Play
holds the record of them. If the account cannot be deleted, for example with no network, nothing is
erased. The row does not remove the leaderboard score row, which expires at the daily reset. A
player who wants their leaderboard entry removed sooner must contact the developer directly, at the
address below.

## Local data on the device

The game stores a small amount of data on the device itself (coin balance, audio settings, owned
and equipped cosmetics, daily challenge progress, consent answers, chosen language, and onboarding
progress), none of it visible or usable outside the game itself.

**Android backs this data up automatically.** The game leaves Android's auto backup on. This means a
reinstall on the same Google account can restore this saved data, including the consent answers
above, instead of starting fresh. Clearing the app's storage, or uninstalling, removes the copy on
the device. The backup copy belongs to your Google account, and you can delete it there.

## Third-party privacy pages

Each service above publishes its own data disclosure.

- Unity: **"Game Player and App User Privacy Policy"**, covering LevelPlay, ironSource,
  Authentication and Leaderboards, <https://unity.com/legal/game-player-and-app-user-privacy-policy>
- Unity: LevelPlay data disclosure,
  <https://docs.unity.com/en-us/grow/levelplay/platform/legal-resources/google-data-safety-questionnaire>
- Unity: Unity Ads data disclosure, <https://docs.unity.com/en-us/grow/ads/privacy/google-data-safety>
- Google: the Google Privacy Policy, which covers Google Play purchases,
  <https://policies.google.com/privacy>
- Unity: **"Privacy overview, Analytics"**,
  <https://docs.unity.com/en-us/analytics/privacy-and-consent/privacy-overview>
- Unity: **"Privacy overview, In-App Purchasing"**,
  <https://docs.unity.com/en-us/iap/privacy-and-consent/overview>

## Contact

Questions about this policy, or a request to delete data described above, go to:

**cdallport10@gmail.com**

## Changes to this policy

A change to this policy is published on this page with an updated effective date at the top. The
effective date is the record of the current version.

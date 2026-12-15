# NINE:theLINK update policy

Public file: **https://khueh-dev.github.io/link-app-policy.json**

NINE:theLINK reads this file once per launch, from its first version on. The game is not on Google Play yet, so the
minimum stays 0 (no version is blocked) until a version has been published.

Current value (2026-12-15, before the first release): minimum 0, recommended 0.

- `configKey` stays `android_version_policy`.
- `androidMinVersionCode`: an installed version code below this shows the update window over the game, with a button to
  the store, and play stays closed. `0` means no minimum. Raise it only to a version that is already published: a
  version still in review cannot be downloaded by anyone.
- `androidRecommendedVersionCode`: never below the minimum (a file with a smaller value is ignored). The app does not
  show a separate recommendation yet.
- `androidStoreUrl`: must be exactly `https://play.google.com/store/apps/details?id=com.studionine.ninethelink` (or
  `market://details?id=com.studionine.ninethelink`); any other value makes the app ignore the file.
- `forceUpdateTitleKo`, `forceUpdateMessageKo`: the update window's text when the app is in Korean.
  `forceUpdateTitleEn`, `forceUpdateMessageEn`: when it is in English. Japanese and Chinese always use the app's own
  text. Without these fields the app uses its own text in every language.
- `androidMinVersionName`: the minimum version's name, for people reading the file.

Version codes are JSON numbers. Keep the file a flat object of strings and numbers, under 8 KB. A file the app cannot read,
or no network, never stops play: only a file that was read and names a newer minimum does. GitHub Pages can take a few
minutes to serve a change.

# NINE:theMOVE update policy

Public file: **https://khueh-dev.github.io/move-app-policy.json**

NINE:theMOVE reads this file when the intro screen opens and checks it when START is pressed (from 1.0.52, versionCode 52). Older versions do
not read it.

- `configKey` stays `android_version_policy`.
- `androidMinVersionCode`: an installed version code below this shows the update screen and START stays closed. `0` means no minimum.
- `androidRecommendedVersionCode`: never below the minimum (a file with a smaller value is ignored).
- `androidStoreUrl`: must be exactly `https://play.google.com/store/apps/details?id=com.studionine.ninethemove`; any other value makes the app ignore the file.
- `forceUpdateTitleKo`, `forceUpdateMessageKo`, `forceUpdateTitleEn`, `forceUpdateMessageEn`: kept for people reading the file; the app shows its own text in five languages.
- `androidMinVersionName`: the minimum version's name, for people reading the file.

Version codes are JSON numbers. Keep the file a flat object of strings and numbers, under 8 KB. A file the app cannot read,
or no network, never stops play: only a file that was read and names a newer minimum does. GitHub Pages can take a few
minutes to serve a change.

# NINE:theCUBE update policy

Public file: **https://khueh-dev.github.io/cube-app-policy.json**

NINE:theCUBE 0.6.20 (26) and later read this file once per launch (0.6.19 was never published). Earlier versions do not read it.

Current value (2026-12-02, after 0.6.20 was published): minimum 26, recommended 26 (0.6.20).

- `configKey` stays `android_version_policy`.
- `androidMinVersionCode`: an installed version code below this shows the update screen and START stays closed. `0` means no minimum.
- `androidRecommendedVersionCode`: never below the minimum (a file with a smaller value is ignored). The app does not show a separate recommendation yet.
- `androidStoreUrl`: must be exactly `https://play.google.com/store/apps/details?id=com.studionine.ninethecube`; any other value makes the app ignore the file.
- `forceUpdateTitleKo`, `forceUpdateMessageKo`: the update screen's text when the app is in Korean. `forceUpdateTitleEn`, `forceUpdateMessageEn`: in every other language.
- `androidMinVersionName`: the minimum version's name, for people reading the file.

Version codes are JSON numbers. Keep the file a flat object of strings and numbers, under 8 KB. A file the app cannot read,
or no network, never stops play: only a file that was read and names a newer minimum does. GitHub Pages can take a few
minutes to serve a change.

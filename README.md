# chetance99.github.io

Root GitHub Pages site for the `chetance99.github.io` origin. The LifeLog app itself lives in the
[LifeLog repository](https://github.com/chetance99/LifeLog) at
<https://chetance99.github.io/LifeLog/>.

This root site exists so that `https://chetance99.github.io/.well-known/assetlinks.json` is served
at the origin root. Android's Trusted Web Activity (the LifeLog APK built with PWABuilder) verifies
its domain against that file; without it the APK falls back to a Custom Tab with a browser address
bar at the top instead of opening full-screen.

- `site/.well-known/assetlinks.json` — Digital Asset Links statement for the LifeLog Android app
  (`io.github.chetance99.twa`) and its signing certificate SHA-256 fingerprint.
- `site/index.html` — sends visitors at the root to `/LifeLog/`.

When the Android app is re-signed with a different key (for example a new Play Console upload key),
replace the fingerprint in `site/.well-known/assetlinks.json` with the new SHA-256 fingerprint and
push to `main`.

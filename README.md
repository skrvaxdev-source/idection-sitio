# idection.com

This repository publishes **idection.com**, the site of the IDection apps, with
GitHub Pages (custom domain in `CNAME`). Google Play, the App Store and the app
verifications of Google, Dropbox and Microsoft require the pages below at public,
stable URLs.

- **https://idection.com/** — IDection: the apps (`index.html`).
- **https://idection.com/audio/** — IDection Audio, with its privacy policy
  (`audio/privacy.html`) and support page (`audio/support.html`).
- **https://idection.com/files/** — IDection Files, with its privacy policy
  (`files/privacy.html`) and support page (`files/support.html`).
- `privacy.html` and `support.html` at the root only redirect to the IDection
  Audio pages (they were its addresses until October 28, 2026).
- `.well-known/` — the app-site association for Apple and the publisher domain
  verification for Microsoft.

The former addresses `skrvaxdev-source.github.io/idection-files-privacidad/` and
`skrvaxdev-source.github.io/idection-player-privacidad/` redirect to the policies
here. Contact for all apps: support@idection.com.

The `lgpl-ffmpeg-8.1.2` release of this repository holds the exact FFmpeg and
FFmpegKit source code used by IDection Audio (see §11 of its policy).

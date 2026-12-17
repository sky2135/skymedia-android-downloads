# skymedia-android-downloads

Download page for the SKYtv Player Android TV app.

`index.html` is a single static page. It reads the app's public update feed
(`https://raw.githubusercontent.com/sky2135/skytv-updates/main/latest.json`)
and offers the APK that feed points to, with its size and SHA-256. If the feed
cannot be read, the button falls back to the releases page.

Serve it with GitHub Pages from the `main` branch root.

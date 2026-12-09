BBR CONSOLE — WEBSITE FILES
===========================

Upload EVERY file in this folder to the top level of your GitHub repository named
<your-github-username>.github.io  (Step 2 of the launch checklist).

  index.html              the BBR Console app itself
  manifest.webmanifest    name, colors and icons, so phones can install it
  sw.js                   lets it open offline and show alerts
  privacy.html            your privacy policy (Google Play needs its link)
  _config.yml             makes GitHub publish the .well-known folder the Android app needs
  icon-*.png, apple-touch-icon.png, favicon-32.png   app icons

Before uploading: open privacy.html in a text editor and change bbrconsole@gmail.com if your app email
is different (it appears twice).

After uploading, your app is at  https://<your-github-username>.github.io/
and your privacy policy is at   https://<your-github-username>.github.io/privacy.html

Later, when Play Console gives you the Digital Asset Links file (Step 3), add it in GitHub as
.well-known/assetlinks.json  (type that whole name, folder included, in "Add file -> Create new file").

Updating the app later: upload the new index.html, and in sw.js change VERSION (for example to
'bbr-console-1.0.1') so phones fetch the new version.

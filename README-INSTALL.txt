FOR YOL — PWA SETUP FOR GITHUB PAGES
====================================

This package adds installable-app support to your existing GitHub Pages site:
https://glenditorayadis.github.io/untuk-yolayoli/

IMPORTANT: Keep your existing index.html and both existing photos. Do not replace
index.html with an older copy. Upload the files in this package into the ROOT of
the same repository, preserving the icons/ folder.

FILES TO ADD
------------
manifest.webmanifest
service-worker.js
icons/icon-192.png
icons/icon-512.png
icons/apple-touch-icon.png

ONE-TIME EDIT TO YOUR EXISTING index.html
-----------------------------------------
1. Open index.html in GitHub and click the pencil (Edit).
2. Inside <head>, just before </head>, add these lines:

<link rel="manifest" href="./manifest.webmanifest">
<meta name="theme-color" content="#172b25">
<meta name="apple-mobile-web-app-capable" content="yes">
<meta name="apple-mobile-web-app-status-bar-style" content="black-translucent">
<meta name="apple-mobile-web-app-title" content="For Yol">
<link rel="apple-touch-icon" href="./icons/apple-touch-icon.png">

3. Just before </body>, add this script:

<script>
  if ('serviceWorker' in navigator) {
    window.addEventListener('load', () => {
      navigator.serviceWorker.register('./service-worker.js', { scope: './' })
        .catch((error) => console.error('PWA service worker registration failed:', error));
    });
  }
</script>

4. Save the changes with Commit changes. GitHub Pages will publish the update.

INSTALL ON ANDROID
------------------
Open the website in Chrome. Use the browser menu and choose “Install app” or
“Add to Home screen”. The wording can vary by device/browser.

INSTALL ON IPHONE
-----------------
Open the website in Safari. Tap Share, choose “Add to Home Screen”, then enable
“Open as Web App” if that option appears. Tap Add.

NOTES
-----
- The website must be opened online once so the service worker can cache its files.
- The archive page and the two local photos can then be available offline after
  a successful first visit and cache installation.
- YouTube playback, Google Fonts, and other third-party content still need internet.
- If you update the site later, change CACHE_NAME in service-worker.js from v1 to v2
  so browsers refresh the offline cache.
- GitHub Pages uses HTTPS, which is required for service workers.

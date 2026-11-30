CIRCLE HISAB PWA FILES

Upload these files to the ROOT of your GitHub repository:
- manifest.json
- service-worker.js
- icon-192.png
- icon-512.png

Then edit index.html:
1. Add the contents of index-html-snippet.txt inside <head> / just before </body> as indicated.
2. Change the page title to Circle Hisab if desired.

Important:
- The repository is published at https://mrboyin20-beep.github.io/Hisab/
- The paths in manifest.json and service-worker.js are configured for the /Hisab/ GitHub Pages subpath.
- GitHub Pages must be enabled and the site must load over HTTPS.
- After deployment, open the site in Chrome, refresh once, then use the three-dot menu > Install app (or Add to Home screen).
- Existing app features and Firebase login code should remain unchanged.

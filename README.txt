QA Productivity Dashboard — installable PWA package

The app must be hosted on HTTPS (or localhost) to install as a web app. Opening index.html directly from a file manager will not enable PWA installation/service worker.

EASIEST FREE HOSTING: GitHub Pages
1. Create/sign into GitHub and create a new repository (e.g. qa-tracker).
2. Upload all files/folders from this package (index.html, manifest.json, sw.js, icons folder) to the repository root.
3. Repository Settings > Pages > Deploy from branch > main > /(root) > Save.
4. Wait for the published HTTPS URL (usually https://USERNAME.github.io/REPOSITORY/).
5. Open that URL in Chrome on Android. Chrome menu > Install app (or Add to Home screen) > Install.

DATA: Entries and employee names are stored locally in browser storage for that installed origin/device. Export CSV regularly. This package does not synchronize data between phones/computers. Clearing browser/app storage can erase data. Previously entered data from a file:// version may not automatically transfer to the hosted version; export CSV from the old version first if possible.

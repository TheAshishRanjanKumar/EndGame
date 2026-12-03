END GAME — INSTALLABLE WEB APP

Deploy all files in this folder together to any HTTPS static host. For GitHub Pages, upload the files to your repository root, enable Pages from the branch, and open its HTTPS URL.
Android: Chrome > menu > Install app or Add to Home screen (or use the in-app Install button when offered).
iPhone: Safari > Share > Add to Home Screen.
Open once online and allow the service worker to finish caching before using offline.
Progress is local to the browser/site. Export a backup from the old tracker and import it in Backup & settings on the new app.
For local desktop testing: python -m http.server 8000 in this folder; open http://localhost:8000. A file:// URL cannot install the PWA.

VERDANT V6.4 — UI & update refresh

Back up your diary first. Upload index.html, app.js, sw.js and README.txt to the root of verdant-app (main branch), replacing old files. Keep manifest, icons and .nojekyll. Check the Pages deployment in Actions. Verify Settings shows 6.4. If Safari shows 6.4 but the installed app still shows an older version, try closing and reopening; the optional native App.swift patch forces a fresh URL on cold launch while retaining WKWebView local storage. Do not delete the installed app or clear website data without a backup. The native patch needs rebuilding and signing the IPA.

Settings > Check for updates forces a fresh navigation and requests a service worker update. The new cache is versioned; only Verdant cache files are removed, not diary storage. Cache and hosting issues can still prevent an update.

Scanner: central scan button, camera frame (tap to launch native scanner), full-height scanner home, separate history and bookmarks, name/barcode search and photo label entry; colour-coded analysis, all score factors, ingredient explanations, nutrition estimates, share and save. The score is ingredient preference compatibility, not a medical safety score. Missing nutrients remain unknown unless comparable food data supports estimation; no changes to the V6 estimation algorithm. Startup animation on document load (not every return from background); respects reduced motion. Existing storage key retained.

The optional App.swift is based on the V6.1 networking fix. Native compilation and physical-device camera/OCR/network testing still required.

VERDANT. | VERSION 1.0
Free, local-first nutrition tracker for iPhone and desktop.

INSTALL ON IPHONE (FREE HOSTING)
1. Create a free GitHub account at https://github.com if needed.
2. Create a new PUBLIC repository named verdant-app. Do not upload personal backups or API keys.
3. Extract the ZIP. Upload all the extracted files directly into the repository root using Add file > Upload files, then Commit changes.
4. Open repository Settings > Pages. Under Build and deployment choose Deploy from a branch, main, / (root), then Save.
5. When GitHub Pages displays the live website link, open it in Safari on your iPhone. Use Share > Add to Home Screen (enable Open as Web App if offered).
6. Launch Verdant from the home screen. Open Settings to edit nutritional targets. For full online search, obtain a free personal USDA API key at https://fdc.nal.usda.gov/api-guide/ and paste it into Settings. DEMO_KEY is limited.

TRY ON A COMPUTER
Open index.html in a modern browser for a basic test, or run `python -m http.server 8000` in the extracted folder and visit http://localhost:8000. Offline service worker requires HTTPS or localhost. Direct file mode may restrict storage and online lookups.

FEATURES
- 30 tracked nutrients including energy, macros, fibre, vitamins, minerals and choline.
- Gram-based food logging, meal categories, date navigation, edit/delete, saved and custom food entries.
- Online USDA Foundation/SR Legacy food search and Open Food Facts barcode number lookup.
- 15 approximate starter foods for offline use. They are NOT verified full nutrient profiles.
- Daily and 7-day analysis, editable targets, JSON backup and restore, no cloud database.

LIMITATIONS
The app has not been tested on a physical iPhone or with live API responses in this environment. A hosted HTTPS URL is required for installation and offline caching. A barcode can be typed, not camera-scanned. No AI, recipe builder, Apple Health integration, or automatic nutrient gap food recommendations yet. Nutrient database coverage varies: missing data is kept unknown, not assumed zero. Nutrition estimates are not medical advice. Reference targets are illustrative adult male US DRI values and example energy/macros; they are editable. Saved data is local, not synced or encrypted, and can be lost when browser data is removed. Export regular backups. Search terms and the USDA key go directly to USDA; barcodes go to Open Food Facts. The API key is excluded from backup exports. API limits and availability may change.

SOURCES
USDA FoodData Central (public-domain data): https://fdc.nal.usda.gov/api-guide/
Open Food Facts (ODbL): https://world.openfoodfacts.org/terms-of-use
GitHub Pages: https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site

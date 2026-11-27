VERDANT 2.0 – UPDATE

Before updating, open Verdant > Settings > Export backup and save the JSON somewhere private (not GitHub). The original localStorage key is unchanged, so existing diary entries and targets should remain on the same origin and browser.

1. Extract the ZIP. Open your existing verdant-app repository on GitHub.
2. Add file > Upload files. Upload app.js, index.html, sw.js and README.txt directly to the repository root, replacing the older versions. The ZIP also includes the unchanged icons, manifest and .nojekyll for a complete install.
3. Commit changes, check Actions for a successful Pages deployment and reopen the same app URL. If needed, close and reopen the iPhone app and refresh Safari. Do not clear browser data unless you have a backup.

NEW FEATURES
- Camera scanner via ZXing Browser 0.1.5 (downloaded from jsDelivr on demand). Requires internet on first scanner use, HTTPS and camera permission. Manual barcode lookup remains available. Camera frames stay on the device; the barcode is sent to Open Food Facts.
- UK and Poland product searches via Open Food Facts legacy keyword search, with UK/Poland/world filters, up to 50 results per selected database and deduplication. Generic USDA search remains available. Some services may rate limit or block requests; use a free personal USDA key if needed. No paid service is required. Search results are not exhaustive.
- Food portions: eggs by size/count, fruit by piece, bread by slice, selected foods by cup/spoon, products by serving or pack if supplied in grams. Grams always available. Generic portion weights are approximate edible weights; use measured grams for precision.
- Partial nutrient coverage is explicitly shown. Product labels may omit most vitamins and minerals. No missing nutrient is treated as a measured zero.

DATA SOURCES
Open Food Facts (ODbL): https://world.openfoodfacts.org/ and https://world.openfoodfacts.org/data
USDA FoodData Central: https://fdc.nal.usda.gov/
ZXing browser (MIT): https://github.com/zxing-js/browser
Starter foods are rounded estimates, not complete lab profiles.

TESTING: JavaScript syntax and local calculations tested; live camera, browser permissions, cross-origin database responses and physical iPhone operation not tested in this environment.

V3 update: Recipes tab, saved meals from diary, recent foods, ingredient builder, serving-based recipe logging and recorded nutrient-gap suggestions. Upload index.html, app.js, sw.js and README.txt to repository root, replacing existing files. Export a diary backup before updating. Keep manifest and icons from V2; existing local storage key is unchanged. Recommendations use known nutrient values from your local library; missing data is not zero intake. Native wrapper source is a separate download.

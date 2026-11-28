VERDANT V4.1 — database diagnostics

Back up from Settings, then upload index.html, app.js, sw.js and README.txt to the root of verdant-app. No native rebuild required for this patch.

Polish search tries the world endpoint with an explicit Poland country filter if the Polish host fails (except rate limit errors). Results on fallback must have the Poland country tag. All search errors display host and reason when available, without API keys. Search interval is now 20 seconds to reduce requests; no automatic retry on HTTP 429. USDA personal keys must be entered independently in Safari and the installed app.

V4 features and localStorage keys unchanged. Full live iPhone network testing not performed. If network errors persist, a native networking bridge may be needed.

VERDANT V4.0 — SMART NUTRITION & APPEARANCE

UPDATE (existing iPhone app and website)
1. Export a backup from Settings in the installed app; keep it private.
2. Extract this ZIP and upload all four files directly into the root of your existing verdant-app repository, replacing their V3 versions. Keep the existing icons, manifest and .nojekyll. Do NOT upload to verdant-ios or upload the ZIP itself.
3. Commit changes. Check GitHub Actions for a successful Pages deployment. Fully close and reopen the iPhone app. Visit https://jglis.github.io/verdant-app/ in Safari to confirm the new version is served. If necessary refresh Safari, but do not clear saved app data.
4. Check Settings for Version 4.0 and Appearance. Your localStorage key is unchanged. The native wrapper loads the hosted page; no new IPA is needed. Its native safe-area background may remain light.

APPEARANCE
Light, Dark and System modes; setting is stored locally. The energy card has a responsive grid, separated units, smaller ring on narrow devices, responsive macro text and flexible spacing. The native system bars are not controlled by this web update.

ESTIMATES
Barcode 4335619241879 (orange and kiwi juice) uses an unconfirmed 80:20 mass ratio of raw orange juice and raw whole green kiwi as a proxy; it is LOW confidence. Adjust the ratio in the food sheet if known. Processing, storage and filtration can change the nutrient profile. Not a measured product profile. Missing fibre, iodine, biotin and other unverified values are not invented. A small set of simple foods can be matched automatically when name and reported macros agree. For other branded products, use Smart nutrient estimates > Find a comparable food (USDA); select a genuinely similar reference. Warning appears for substantial macro mismatches. No paid AI needed. Use a free USDA API key if the demo key hits its rate limit.

Reported values are preserved when estimating. Estimated values are marked ~ or Est. and stored with a reference, method and confidence label. Enter verified label values/correct estimates in the food sheet. A correction applies to the food being logged and is cached by barcode; newly reported Open Food Facts values take precedence on future lookups. Estimates can be removed or excluded from totals in Settings. Previously logged entries remain unchanged unless edited individually. Estimates are cached locally, not uploaded to a remote database. Unknown values remain unknown. Generic starter values are still approximate. Daily targets are not medical advice.

REFERENCES
USDA FoodData Central orange juice raw, FDC 169098, and green kiwi raw, FDC 168153 (SR Legacy), rounded reference amounts per 100 g. https://fdc.nal.usda.gov/
Open Food Facts (ODbL): https://world.openfoodfacts.org/
FAO/INFOODS food matching guidance: https://www.fao.org/infoods/infoods/standards-guidelines/en/

TESTING
JavaScript syntax and 13 automated logic assertions passed (label precedence, mix, unknown values, simple match, totals, estimate toggle, theme state, persistence). Browser rendering was blocked by the test environment. Physical iPhone appearance, camera and live API requests are not verified. Back up before updating.

V5.0 — FOOD CHECK SCANNER
Update the existing verdant-app repository by replacing index.html, app.js, sw.js and README.txt. Keep your manifest, icons and .nojekyll. Export a diary backup before updating. This does not require a new IPA: the native scanner callback now routes to the Scanner tab if that tab is active.

Scanner > Scan product barcode (or enter barcode): Open Food Facts lookup with regional fallback on connection errors. Review the provisional result. Photograph front, ingredient list and nutrition panel to fill missing information. Photo extraction uses Tesseract.js 5.1.1 loaded from jsDelivr and English/Polish language models downloaded on demand. No paid API or image upload to a recognition server; processing is local on the device. Requires internet for first library/model download, browser support and camera/photo permissions. Front photo reads packaging text, not visual product identification. Photo extraction is imperfect; verify the per-100 column and units. Manual entry remains available.

Score: custom UK traffic-light-inspired label balance score, 40 points sugars, 30 saturates, 30 salt. Low earns full points; medium earns 25–75% of points; high earns zero. Requires all 3 amounts; no score if missing. Food and drink thresholds differ. This is not a validated overall health score or Yuka's score. Compare like-for-like products. Ingredient flags are a separate rule-based explanation (English/Polish, limited coverage); unidentified ingredients are not assessed. Seed oils are a preference flag, not a medical warning. Never use as an allergen checker. Source: https://www.nhs.uk/live-well/eat-well/food-guidelines-and-food-labels/how-to-read-food-labels/ and https://www.gov.scot/publications/supporting-healthier-choices-framework-voluntary-action/pages/13/ (UK threshold guidance).

Save reviewed products locally in scan history (max 150). History is included in exported backups; no photos are saved. Food labels per 100 g can be logged; drink labels per 100 ml are not converted to grams without density. Existing diary storage key is unchanged. Syntax and 15 mocked logic checks passed; live network, OCR and iPhone camera behavior not verified in this environment.

V5.1 — Saladino-inspired ingredient fit
Default Scanner rating is a custom dietary compatibility score; use Rating mode to switch to label balance. Both scores remain visible. Seed oils (-40), soy (-35), HFCS (-20), artificial sweeteners (-15), selected gums/emulsifiers and artificial colours/flavours (-12 each), refined sugar, grains, other legumes, nuts/seeds, selected greens (-10 each), partially hydrogenated fats (-30). One deduction per category, clamped to 0; unknown ingredients receive no score. A 100 is not a health or allergen safety guarantee. These weights are our own. See in-app source links. Existing diary and scanner history use the same local storage key. No native rebuild required.

V6.0 — SIMPLIFIED INTERFACE & FOOD SCANNER (supersedes V5.1 scoring and navigation)
Replace index.html, app.js, sw.js and README.txt in the existing verdant-app repository. Keep icons, manifest and .nojekyll. Export a backup first. The storage key remains verdant-v1. No native rebuild is required for the hosted interface.
Five primary tabs: Today, Food, Food Scanner, Insights, Settings. Saved meals/recipes remain accessible from Today and Food. The diary is now above the detailed nutrient breakdown. Light/Dark/System appearances remain available. Food Scanner has one score: ingredient preference compatibility, with the V5.1 deductions (seed oils -40, soy -35). No rating mode switch or second label score. Label nutrition remains separately visible; the single score is not a validated health or safety score. Unknown ingredients are not assessed. Photo OCR and manual label entry remain available.
Automatic nutrient estimates use simple English/Polish food names, ingredient exclusions and matching reported energy/macros to reference base foods (e.g. milk, cottage cheese, yoghurt, eggs, butter, cheddar, mozzarella, bananas, apples, oats, olive oil and orange juice). Some clear single-food names permit estimates without reported macros. Offline reference matching happens immediately; USDA searches on opened products or barcode checks add missing amounts where a suitable match exists. USDA availability depends on network and API key limits. Estimates retain per-nutrient source and low-confidence designation. Existing reported values are not overwritten. Unmatched/complex foods remain incomplete; manual reference selection remains available. The previous orange-kiwi recipe estimate remains supported. Drink estimates remain per 100 g and are not directly logged from the scanner as per 100 ml without density.
Testing: JavaScript syntax, mobile-width Chromium DOM test (inline scripts with mocked localStorage; server navigation blocked), five-tab navigation, scanner manual form, 25/100 example, single score, edit/save/history, dark mode and nine ingredient/base-match assertions. No live API, full hosted deployment, persistent browser storage, iPhone camera or OCR test performed here.

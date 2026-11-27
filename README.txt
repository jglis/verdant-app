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

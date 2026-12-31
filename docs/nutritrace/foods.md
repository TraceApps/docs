# Foods, meals & recipes

![NutriTrace Foods library with source filter chips and thumbnails](../assets/img/nutritrace/02-foods.png)


The **Foods** page is the library. Three tabs across the top: **Foods**, **Meals**, **Recipes**. A search field, source filter chips, and (per your sort setting) either favorites-first or an alphabetical / recently-used / most-used list. Everything the Diary picker touches lives here first.

## Personal food database

Each food row carries a name, brand, categories (as many as you pick; `category` holds the first, for the API and older apps), custom labels, photo, barcode, notes, per-serving nutrition, and optional per-100g nutrition (or per-100ml for liquids). Storage is the `foods` table (`server/db.js:27-40`). Foods you create are private by default; visibility can be raised to Everyone or Specific users (see **Sharing** below).

**Favorites** are a per-user star. Sort behavior for each tab is independent (`foodsSort`, `mealsSort`, `recipesSort`) and covers:

- **Favorites first**: starred rows at the top, everything else alphabetical.
- **Alphabetical**: flat A-Z.
- **Recently used**: most recent `POST /api/foods/:id/used` timestamp first.
- **Most used**: highest usage count first.

Search is fuzzy: edit distance 1 for words of four or more characters (`src/lib/food-search-match.js`). Typos are forgiven; short words are matched exactly to avoid noise. Accents don't matter either way: `champinon` finds Champiñón, and `Jalapeño` finds jalapeno.

### Serving size and the link toggle

In the food editor, the nutrients are for the serving size shown under Basic Info, and the Nutrition card says so: **Values for 100 g**, **Values for 60 g** and so on, following the serving size and unit as you change them. When you copy numbers from a package, check the label's column matches: a European label's "per 100 g" column belongs with a 100 g serving.

The link button next to the unit scales every nutrient with the serving size. With it on (the default when you edit a food you saved), changing the serving from 100 g to 200 g doubles every value, including any you typed or corrected after opening the editor. With it off (the default for a new food), the serving size and the values change independently, so typing 60 g keeps the numbers you entered and they become the values for 60 g.

When the editor opens while you're adding to the diary (**Edit** on a food in the picker, or a food from Open Food Facts, USDA or Mealie), the serving size you type is the amount you ate. The diary gets that amount, and the food keeps its own serving in your foods, with the values you see converted to it. Change a saved food's own serving from **Foods** instead. A food you type in from scratch, or a serving in a unit that can't be converted (1 piece with no grams for a piece, or milliliters for a food kept in grams with no density), is saved as you typed it.

Logging a food you haven't saved yet (from Open Food Facts, USDA or a CookTrace pantry search) also adds it to your foods, at the serving it came with; the diary gets the amount you typed, so the next time you log it, it starts from its own serving rather than from that day's amount.

## Source filter chips

Across the top of the picker: **Local / OFF (Open Food Facts) / USDA / Mealie / From Others**. Single-tap scopes to one source; long-press combines. A per-row source badge marks the origin in the combined view.

**Per-source tier filters** narrow further:

- **OFF completeness bucket**: full / partial / stub.
- **USDA data type**: Foundation / SR Legacy / Survey / Branded / Experimental.

Both are client-side filters (no extra API calls) and were added in 1.0.3. Every OFF result carries an **origin-country flag** and a **completeness dot**; every USDA result carries a **data-type badge**. See [Food data quality signals](../reference/food-data-quality.md) for what each signal means and when to trust each tier.

**Searching by brand.** From 1.5.0, you can name the brand together with the product ("silk unsweetened almond milk", "great value whole milk"). Open Food Facts keeps the brand apart from the product name, so NutriTrace looks for both, and a USDA search that names a brand lists that brand's products first. Smart Log, Trace and MCP agents search the same way.

**Open Food Facts result order.** OFF results keep Open Food Facts' own relevance order, so the product that best matches your search stays at the top even when it has no photo and little data (common for products from regions OFF contributors photograph less). Where several results match about equally well (relevance scores within 10% of each other, such as a dozen identical "Nutella" entries), they are sorted so entries with a photo come first, then the more complete ones, then those with a Nutri-Score. Results from a [local OFF mirror](off.md) carry no relevance score and are sorted by completeness and Nutri-Score instead, since curated mirror entries usually have no photos.

## Barcode scanner

Camera-based scanner that looks products up in Open Food Facts: native `@capacitor-mlkit/barcode-scanning` on Android, ZXing in the browser (html5-qrcode and Quagga2 are in the scanner's engine picker). Toggles: `barcodeBeep` (audio confirmation), `barcodeFlashlight` (device-only, per-device pref, does not sync).

**Unknown barcodes** open the food editor prefilled with the barcode field so you can enter the food manually and contribute back. If you have OFF account credentials set (Settings → Food Sources → Open Food Facts), the food editor's **Share to Open Food Facts** button uploads your entry (with photo) to the OFF community database. The button flips to "View on OFF" when the product already exists, opening the OFF wiki page where edits properly track history and moderation.

## Scan Label (AI OCR)

When AI Assistant is enabled and configured with a vision-capable model, a **Scan Label** button appears on the Nutrition card in the food editor. Tap it, then take a photo of the actual nutrition label or pick one you already have (Nutrition Facts panel or its regional equivalent), and the whole panel is sent to your configured AI provider. Every field it extracts (calories, macros, micros, serving size) is filled in one tap.

Photo goes over the AI chat pipe as base64 (12 MB body limit, `server/index.js:76`). Works with Claude, OpenAI, Gemini, and any OpenAI-compatible endpoint that supports vision (Ollama with a multimodal model, vLLM, and so on). See [Trace in NutriTrace](trace.md).

## Meal and recipe builder

Meals and recipes share the same table (`is_recipe=1` for recipes, `server/db.js:42-55`). The builder is a drag-to-reorder list of ingredients. Each ingredient carries its quantity, unit, and optional notes; nutrition scales proportionally when you edit the serving size.

**Recipe yields** split a saved recipe into N servings. Each child food is automatically scaled to one portion, so logging "one serving of chili" pulls the right macros regardless of whether the recipe was built at 4 servings or 6.

Copy, share, and favorite behavior mirrors foods exactly.

## Add to Diary from the Foods page

Opening a food on the Foods page (or a meal or recipe in the wide desktop layout) shows **Add to Diary**. It asks which meal and which day: the day starts on the one the Diary is showing, with **Yesterday**, **Today** and **Tomorrow** buttons and a date field for any other day, so logging last night's dinner is one tap more than logging today's. With **Settings → Diary → Ask For Quantity When Adding** on (the default), the quantity sheet then says where it's going ("Adding to yesterday's Dinner"). You stay on the Foods page, and the message names the day and meal. Adding from the Diary's **+ Add** already knows its day and meal, and asks neither.

## Nutrition Facts label

Opening a food (or a meal or recipe in the wide desktop layout) shows its nutrition as a Nutrition Facts label, and Trace's food cards use the same label. The right-hand column is set in **Settings → Foods → Nutrition Facts Label → Right Column**, and follows you to every device:

- **% Daily Value** (default): the standard label.
- **Per 100 g**: each nutrient in 100 g of the food, so foods with different serving sizes can be compared side by side. Foods measured by volume read **Per 100 ml**. A small line under Calories gives the energy per 100 g too.

One column shows at a time. Per 100 g is worked out from the serving size: grams and milliliters, the other mass and volume units (oz, lb, cup, tbsp and so on), and a food's own serving units with a weight (1 slice = 35 g) all work, with Density bridging grams and milliliters when the food has one (1 ml counts as 1 g without it). A food labeled per 100 ml, such as a drink from Open Food Facts, reads Per 100 ml. A recipe uses the serving weight saved with it; a meal adds up its ingredients. When the serving has no weight (1 piece with no grams for a piece, or a meal whose ingredients can't all be weighed), the column stays blank and the label says so.

## Configurable nutrient order

**Settings → Nutrients** is a drag-to-reorder list of everything the app tracks: the macros, the standard micros, and any custom nutrients you add. The order applies everywhere nutrition is displayed (food editor, meal editor, Nutrition Summary sheet, Statistics chip row). Hidden nutrients drop off the display but stay in the DB so historical data does not disappear.

Custom nutrients live under `customNutriments` in your user settings.

### Built-in nutrients

The built-in list is the nutrients on a real Nutrition Facts label, in the order they appear on one. The US label (21 CFR 101.9) comes first. A nutrient the US label does not have follows the EU label instead, which is why Starch sits under Carbs.

- **Macros:** Calories, Fat (Saturated, Trans, Polyunsaturated, Monounsaturated), Cholesterol, Sodium, Carbs (Fiber, Sugars, Added Sugars, Starch), Protein. Salt and Kilojoules are also available.
- **Required vitamins and minerals:** Vitamin D, Calcium, Iron, Potassium.
- **Voluntary vitamins and minerals:** Vitamin A, C, E, K, B1, B2, B3, B6, Folate (B9), B12, Pantothenic Acid (B5), Phosphorus, Iodine, Magnesium, Zinc, Selenium, Copper, Manganese, Choline.
- **Other:** Caffeine, Alcohol.

Only the rows you turn on show up in the food editor. Open Food Facts and USDA fill in every built-in they have a value for, including Starch, Selenium, Copper, Manganese, Iodine, Choline and Pantothenic Acid. Anything that is not on a label, such as Omega-3, is a custom nutrient.

If you already made a custom nutrient with one of these names, such as Copper, it keeps its values and stays separate from the new built-in. Delete the custom one when you no longer need it.

## Import from Open Food Facts / USDA / Mealie / Tandoor

Each source is a per-user toggle under **Settings → Food Sources**:

- **Open Food Facts**: no key, on by default. Barcode and name lookups; per-serving vs per-100g preference when both are published; optional OFF account credentials for the Share-to-OFF button and per-user language / country biasing. See [Open Food Facts](off.md) for the local-mirror setup.
- **USDA FoodData Central**: free API key required (`usdaEnabled`, `usdaApiKey`). Per-source data-type badge on results.
- **Mealie**: self-hosted recipe manager integration. `mealieEnabled`, `mealieBaseUrl`, `mealieApiToken`. Server proxies via `POST /api/mealie/proxy`; the token never touches the browser.
- **Tandoor** (from 1.6.0): self-hosted recipe manager. Its recipes are on the **Recipes** tab and come in with their ingredients. See [Tandoor](usda-mealie.md#tandoor).

Import from any source puts the food in your Local catalog with a `source` tag preserved for provenance.

## Mass-aware unit conversion

Switching g ↔ oz ↔ lb, ml ↔ cup, tsp ↔ tbsp, or any custom unit you define **converts the macros**, not just the label. Container density (for volume ↔ mass) is inferred from the food where available and falls back to standard tables. Custom units live under `customUnits` in your user settings and are user-scoped, so household members can define their own.

The `warnOnUnitMismatch` toggle surfaces a warning when a logged unit does not match the source food's original unit (for example, logging a per-100g food in cups without density set). Turn it off if you know what you are doing and the warnings are noisy.

## Bulk import (JSON / CSV)

**Settings → Import & Export → Bulk Import** takes a JSON or CSV of custom foods and inserts them into your Local catalog. The endpoint is `server/routes/nutrition-import.js` and the format is documented inline in the Import panel with a downloadable template.

For importing past **days** (not foods), the same panel has the MFP / Lose It / Cronometer / generic-CSV import flow. Preview endpoint returns what would be committed; commit takes a per-date conflict policy (`overwrite`, `merge`, `skip`) before writing.

## Sharing foods between users

Any food or meal you create can be shared **private / everyone / specific users**. Row-level grants live in `food_shares` / `meal_shares`. Recipients see the food under the **From Others** source chip and can either add it to a diary directly or **copy** it into their own catalog (`POST /api/foods/:id/copy`), which decouples the copy from the original owner.

The `defaultFoodVisibility` per-user setting sets what happens by default when you create a new food. Bulk share and bulk unshare live under **Settings → Sharing**.

Wellness data is never shared; it stays strictly per-user.

## Related

- [Diary & meal logging](diary.md)
- [Open Food Facts](off.md)
- [USDA & Mealie integration](usda-mealie.md)
- [Barcode & Scan Label](scan.md)
- [Trace in NutriTrace + Smart Log](trace.md)

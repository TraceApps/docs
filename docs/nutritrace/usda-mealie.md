# USDA, Mealie and Tandoor integration

Optional per-user sources that live alongside Open Food Facts (OFF) in the Foods picker. **USDA FoodData Central** gives you the US government's own nutrition database (better than OFF for US foods, narrower coverage). **Mealie** pulls your self-hosted recipes into the picker so you can log them the same way you log any other meal.

**Tandoor** and **CookTrace** bring in recipes with their ingredients.

All are free and configured per-user under **Settings → Food Sources**. None requires anything at the container level unless you want to env-lock the setting.

## USDA FoodData Central

FoodData Central is the USDA's public nutrition database: Foundation Foods, SR Legacy, Survey (FNDDS), Branded Foods, and Experimental. Coverage is deep for US grocery products and generic ingredients; thin for anything outside the US.

### Get an API key

1. Open [api.data.gov/signup](https://api.data.gov/signup/).
2. Enter your name and email. No account, no payment.
3. The key arrives by email in seconds. It is a plain string, no expiration under normal use.
4. Rate limit is 1000 requests per hour per key. Well beyond what a household instance will ever hit.

### Configure NutriTrace

**Settings → Food Sources → USDA FoodData Central**:

1. Toggle **Enable** (`usdaEnabled`).
2. Paste the API key (`usdaApiKey`).
3. Save.

A **USDA** source chip appears at the top of the Foods picker. Tap it to scope search to USDA, or long-press to combine with other sources (Local / OFF / Mealie / From Others). Each result row carries a **data-type badge** (Foundation / SR Legacy / Survey / Branded / Experimental) so you can prefer higher-quality entries. A **USDA data type** tier filter narrows the list further; entirely client-side, no extra API calls. See [Food data quality signals](../reference/food-data-quality.md) for what each data type actually means and when to prefer which.

### Values per 100 g

A food added from USDA is saved per 100 g (100 ml for drinks), the way USDA gives every value; the label's serving size isn't used to scale them. To bring a food you added from USDA up to date, open it in the food editor and tap **Refresh from USDA**, under the barcode. It works like Refresh from OFF: it updates the nutrition values USDA has, converted to the food's portion, keeps your name and brand, and nothing is saved until you tap Save. It needs your USDA key and a connection.

Earlier versions saved a food added from USDA with a serving size other than 100 g with wrong values ([#290](https://github.com/TraceApps/nutritrace/issues/290)). Refresh from USDA, or adding the food again, fixes it. Diary entries already logged keep their values, and a saved meal or recipe that uses the food keeps the old ones until you add the food to it again.

### Household units

From 1.5.0, a generic USDA food (Foundation, SR Legacy or Survey) comes with the household sizes FoodData Central lists for it, such as 1 large or 1 cup, each with its weight in grams, so you can log it by the piece or cup instead of by weight. They're added to the food's units when you add it from the Foods picker. For a food you already saved, **Refresh from USDA** adds the units it doesn't have yet; a unit it already has keeps its weight, in case you corrected it ([#313](https://github.com/TraceApps/nutritrace/pull/313)).

### Calories

USDA gives a food's calories in up to four ways, and NutriTrace takes the first one the food has: **Energy** (kcal), then **Energy (Atwater Specific Factors)**, then **Energy (Atwater General Factors)**, then **Energy** in kJ divided by 4.184. The specific factors are worked out for that food, and are how USDA's older SR Legacy entries got their calories, so a Foundation food reads close to its SR Legacy counterpart.

Many newer Foundation foods give only one or both of the Atwater figures. Earlier versions read only Energy, so those foods showed and saved 0 kcal. To fix one you already saved, open it, tap **Refresh from USDA**, then Save. Diary entries already logged keep their values, and a saved meal or recipe that uses the food keeps 0 kcal until you add the food to it again.

### When USDA beats OFF

- **Generic ingredients** ("chicken breast, raw", "oatmeal, dry", "olive oil"): USDA's Foundation and SR Legacy entries are peer-reviewed with full micronutrient coverage. OFF's generics tend to be thinner.
- **US brand-name packaged foods**: Branded Foods in USDA is fed directly by manufacturers under FDA labeling. Reliable macros, though brand coverage is not exhaustive.
- **Micronutrients**: USDA carries a much wider set of tracked nutrients out of the box.

### When OFF beats USDA

- **Non-US products**: OFF is global; USDA is US-only.
- **Barcodes**: OFF is barcode-native; USDA's Branded Foods have GTINs but not with the same UI-first design.
- **Community contributions**: OFF is a wiki, so obscure or seasonal items show up there first.

Run both. The chip filter lets you pick per-search.

## Mealie

[Mealie](https://mealie.io/) is a self-hosted recipe manager (Vue/FastAPI). If you keep your recipes there, NutriTrace can list them in the Foods picker and log them like any other meal, with the ingredients auto-mapped to NutriTrace foods where possible.

### Prerequisite: a running Mealie instance

Mealie needs to be reachable from your NutriTrace server (not from the browser). If both are in Docker on the same host, use the internal container name (`http://mealie:9000`); if Mealie is elsewhere, use its full HTTPS URL. Grab a **personal API token** from Mealie's user settings.

### Configure NutriTrace

**Settings → Food Sources → Mealie**:

1. Toggle **Enable** (`mealieEnabled`).
2. **Base URL** (`mealieBaseUrl`): the URL Mealie is served at (`https://mealie.example.com` or `http://mealie:9000`).
3. **API token** (`mealieApiToken`): the personal token from Mealie.
4. Save.

The NutriTrace server proxies Mealie requests via `POST /api/mealie/proxy`, so the token never touches the browser. A **Mealie** source chip appears in the Foods picker.

### How Mealie recipes are imported

When you pick a Mealie recipe from the picker, NutriTrace opens it in the Food editor as one food, ready to save:

- **Name and photo**: from the recipe. The brand is the site the recipe came from, when Mealie has one.
- **Nutrition**: Mealie's per-serving values (calories, protein, carbs, fat, saturated fat, fiber, sugars, sodium, cholesterol, trans fat), with a serving as the unit, so the quantity you log is the number of servings.

Saved, it's a food in your NutriTrace Foods like any other. It isn't kept in sync with Mealie: if you change the recipe there, pick it again to get its current values. Picking it again always opens it with what Mealie has now; anything you changed in the editor and didn't save comes back on top of that for up to 4 hours.

## Tandoor

From 1.6.0. [Tandoor](https://tandoor.dev/) is a self-hosted recipe manager. If you keep your recipes there, NutriTrace can search them on the Foods screen's **Recipes** tab and bring one in with its ingredients, each with its own nutrition.

### Prerequisite: a running Tandoor instance with a token

Tandoor needs to be reachable from your NutriTrace server (not from the browser). In Tandoor, open **Settings**, then **API**, and make a token. Read access is enough.

### Configure NutriTrace

**Settings, Food Sources, Tandoor**:

1. Toggle **Enable Tandoor** (`tandoorEnabled`).
2. **Base URL** (`tandoorBaseUrl`): the URL Tandoor is served at, such as `https://tandoor.example.com`. An internal container name works too, but **Open original** and the picture shown before you save only work with an address your browser can open.
3. **API Token** (`tandoorApiToken`): the token from Tandoor.

NutriTrace tests the connection when you leave the field. The server sends the requests to Tandoor (`POST /api/tandoor/proxy`), and only for recipes. The Android app needs a NutriTrace server for this.

### How Tandoor recipes are imported

Search on the Recipes tab under **Tandoor** or **All** and pick a recipe. The Recipe editor opens with:

- **Name, servings and picture** from Tandoor. Saving keeps a copy of the picture on your NutriTrace server.
- **Ingredients**, each with the nutrition of its own amount, worked out from the properties its food has in Tandoor.
- **Totals** the way Tandoor's own recipe page shows them: from the foods, or the values typed onto the recipe when a food is missing one.

If Tandoor has no calories for an ingredient, a note names it, because the total doesn't include it. Add the values to that food in Tandoor and pick the recipe again, or edit the ingredient in NutriTrace.

A saved recipe shows **From Tandoor** with a link to the original. Picking it on the Foods screen and saving again updates the same recipe. Picked after tapping **+** on a meal in the Diary, a recipe is saved and logged right away; one you've imported before is logged as your own copy.

NutriTrace reads Tandoor's nutrients by their FoodData Central id, or by their English name when they have none. Any it can't match are left out.

## CookTrace

[CookTrace](https://cooktrace-media.github.io/cooktrace/) is the recipes sibling in the TraceApps family. If you keep recipes there, NutriTrace can pull them into the Foods picker's **Recipes** tab as a source chip, mirroring the Mealie flow: pick, open in NT's Recipe editor pre-filled, save into your NT recipes catalog. Picked from the Diary's **+**, a recipe is logged right away instead (from 1.5.0).

### Prerequisite: a running CookTrace instance with a token

CookTrace needs to be reachable from your NutriTrace server (not from the browser). Mint a **personal API token** in CookTrace: Settings, API Tokens, New Token, tick `read:recipes`, save. Copy the raw `ct_pat_...` value on the confirmation screen; CT only stores the hash after you close it.

### Configure NutriTrace

**Settings, Food Sources, CookTrace**:

1. Toggle **Enable** (`cooktraceEnabled`).
2. **Base URL** (`cooktraceBaseUrl`): the URL CookTrace is served at (`https://cooktrace.example.com` or `http://cooktrace:3003`).
3. **API Token** (`cooktraceApiToken`): the `ct_pat_...` value.
4. Save. NutriTrace hits CookTrace's `/api/v1/me` server-side and reports the CookTrace username on success, or a specific failure (URL wrong, token invalid, `read:recipes` scope missing).

The NutriTrace server proxies CookTrace requests via `POST /api/cooktrace/proxy`, so the token never touches the browser. A **CookTrace** source chip appears on the Foods screen, Recipes tab.

### How CookTrace recipes are imported

When you pick a CookTrace recipe on the Foods screen, NutriTrace opens the Recipe editor with:

- **Name, servings, image** copied from CT.
- **Ingredients** as one editor row per CT ingredient, with the per-ingredient nutrition snapshot CookTrace stores when the ingredient is linked to a pantry item. Ingredients without a pantry link come in as loose rows for you to link on the NT side.

    From 1.5.0, with an updated CookTrace, each ingredient comes with the values for its amount in the recipe (250 g of flour counts as 250 g, not as its 100 g pantry serving). A pinch or a dash is converted too when the item has a density in CookTrace. An amount CookTrace can't convert, such as a pinch of an item with no density, comes in at its pantry serving with a note: **CookTrace couldn't convert a pinch. Edit the amount.** Editing the amount clears the note. A recipe imported before this shows **CookTrace has newer content** when you open it; tap **Refresh** to correct its values. An older CookTrace imports as before.
- **Rollup totals** from CT's most recent Recompute. The recipe keeps them while its ingredients are the ones CookTrace worked them out for; change an amount, or add, remove or swap an ingredient, and it counts its own ingredients instead. A recipe never Recomputed on CookTrace comes without totals and counts its ingredients from the start.

Save the recipe and it appears in NT's Recipes catalog with a **From CookTrace** badge and a back-link to the original recipe on CookTrace. Re-pulling and saving again updates the same row rather than duplicating, so edits on CookTrace flow through with one pick + save. In the Android app that works from 1.5.0; before, it made a second copy.

**Adding one to the diary.** From 1.5.0, picking a CookTrace recipe after tapping **+** on a meal in the Diary logs it, without opening the editor. If you've imported it before, your own copy is logged as it is, with any changes you made; if not, it's saved to your recipes first. A search in **All** lists a recipe you've imported once, as your copy. To bring newer content over from CookTrace, open your copy and tap **Refresh**.

See [Pull a CookTrace recipe into NutriTrace](../cooktrace/nt-federation.md#pull-a-cooktrace-recipe-into-nutritrace-ct-is-the-server) for the CookTrace-side setup and the full field-by-field wire contract.

## USER_PREFS vs DEVICE_PREFS

`usdaEnabled`, `usdaApiKey`, `mealieEnabled`, `mealieBaseUrl`, `mealieApiToken`, `tandoorEnabled`, `tandoorBaseUrl`, `tandoorApiToken`, `cooktraceEnabled`, `cooktraceBaseUrl`, and `cooktraceApiToken` are all `USER_PREFS`: they sync with the user across devices. The Mealie, Tandoor and CookTrace requests are made by your server (the browser posts to `/api/mealie/proxy`, `/api/tandoor/proxy` and `/api/cooktrace/proxy`; only the server sees the outbound Bearer header).

## Related

- [Foods, meals and recipes](foods.md)
- [Open Food Facts](off.md)
- [Barcode and Scan Label](scan.md)

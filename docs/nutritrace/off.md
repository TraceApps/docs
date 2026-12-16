# Open Food Facts

Open Food Facts (OFF) is the primary source of ready-made barcode and food lookups in NutriTrace. It requires no API key, no account, and no configuration to use in the default cloud mode. For air-gapped setups or households with flaky connectivity, NutriTrace also supports a **local Parquet mirror** that pulls the whole OFF product database down to disk and serves lookups from there.

## Cloud usage (default)

Nothing to set up. Open Food Facts is enabled out of the box under **Settings → Food Sources → Open Food Facts**. Barcode scans read `world.openfoodfacts.org` and name searches go to OFF's search service, `search.openfoodfacts.org`. Each user can set a **Search Language** and **Search Country** (`offSearchLanguage`, `offSearchCountry`), and an import preference (`offImportPortion`) picks per-serving vs per-100g when OFF publishes both.

**Search Language** matches product names in that language. Any language other than English also matches English names, so a product named only in English still shows up. From the next release the list includes Ukrainian, and the Search Country and Upload Country lists include Ukraine.

**Search Country** keeps name search to products sold in that country. If Open Food Facts ever refuses the country filter (it renamed the field once, [#355](https://github.com/TraceApps/nutritrace/issues/355)), the search runs again without it and a line above the results says they're from every country. A search Open Food Facts doesn't answer says it couldn't search, rather than showing no results; on the Foods page's **All** source, the line under the results names any source that couldn't be searched.

!!! note "Recently added products may not be found by name"
    As of November 2026, OFF's search service has not taken in products added or changed after mid-December 2024 ([search-a-licious#469](https://github.com/openfoodfacts/search-a-licious/issues/469)), so a newer product can be missing from name search in any language. Scanning or typing its barcode still finds it, because barcode lookups read the product directly. OFF has said a coming release rebuilds the index.

**Sharing needs your own Open Food Facts account.** The **Share to Open Food Facts** button in the food editor sends a product that isn't in OFF yet, with its photo, under your name. An account is free: create one at [openfoodfacts.org](https://world.openfoodfacts.org/), then enter its username (not your email) and password under **Settings → Food Sources → Open Food Facts**. Without them, or with a wrong username or password, Share to OFF asks for them right there in the food editor, then shares. The product goes through your NutriTrace server (the Android app with no server sends it to Open Food Facts itself), and a product OFF refuses or OFF being unreachable each get a plain message. When the product already exists, the button flips to **View on OFF** and opens the wiki page so you can suggest edits through OFF's own moderation and history workflow. Credentials live under `offUsername` / `offPassword`, are user-scoped, and are refused entirely when the instance is in air-gap mode (see below).

## Local mirror (Parquet or DuckDB)

For air-gapped hosts, laggy WAN, or just faster lookups, NutriTrace can point at a local snapshot of the OFF database.

**Enable it** by setting one environment variable at the container level:

```env
OFF_LOCAL_DB=/data/off-mirror/off.parquet
```

The path is inside the container. Point it at a bind-mounted directory that survives restarts. The default docker-compose file mounts `${OFF_LOCAL_DB_HOST_PATH:-./off-mirror}` at `/data/off-mirror`, so the value above works out of the box.

**File format.** The mirror is either a **Parquet file** (the current shape, downloaded from Hugging Face) or a **DuckDB native file** (the older shape). NutriTrace detects the shape from the file itself: Parquet is opened as an in-memory DuckDB view over the file; native `.duckdb` files are opened directly in read-only mode. Existing installs with a pre-rc.39 `.duckdb` file continue to work; new installs default to Parquet.

**Auto-download.** If `OFF_LOCAL_DB` points at a path that does not yet exist, NutriTrace kicks a background download at startup. The default download source is:

```
https://huggingface.co/datasets/openfoodfacts/product-database/resolve/main/food.parquet?download=true
```

Override with `OFF_LOCAL_URL` if you host your own snapshot or need a specific mirror. The download is ~7-8 GB; give it time on a first boot. The lookup path falls through to the public OFF API during the download unless air-gap mode is set.

**Search Country.** From the next release, name search on the mirror keeps to each person's Search Country (or the instance default) using the countries the snapshot lists for each product, and for the United States and Canada, among equally good matches puts the country's own packaging first (by the barcode's GS1 prefix), on the mirror and on the public Open Food Facts search alike. Other countries keep the usual order, since a barcode prefix doesn't prove where a product is sold. A mirror file without a `countries_tags` column searches every country, and the app says so above the results ([#363](https://github.com/TraceApps/nutritrace/issues/363)). Also from the next release, foods from the mirror show their Nutri-Score and NOVA group, as foods from the public service do. CookTrace has the same mirror for its Pantry: see [CookTrace's local mirror](../cooktrace/off-mirror.md).

**Regional mirror.** From the next release, `OFF_LOCAL_COUNTRIES` (for example `United States`, or `en:united-states,en:canada`) keeps only the products sold in those countries each time the mirror downloads. For one country the file is roughly a tenth of the size, and searches and scans are much faster. A refresh needs room for the mirror you have, the full download and the filtered copy at once. A barcode from another country falls through to the public Open Food Facts API, or isn't found in air-gap mode. A country name that matches nothing fails the refresh and keeps the mirror you had. Settings > Food Sources > Open Food Facts shows the countries the mirror holds now and the ones waiting for the next refresh. A scheduled refresh that fails waits a day before trying again (**Refresh Now** tries right away). Filtering uses at most 2 GB of memory (`OFF_LOCAL_FILTER_MEMORY` changes it) and spills the rest to a temporary folder beside the mirror.

**Refresh.** The mirror is a snapshot, not a live view. **Settings → Food Sources → Open Food Facts → Auto-Refresh** (admin-only) lets you set how often to re-download. **Refresh Now** kicks a refresh on demand. Refresh writes to a `.new` sibling file and atomic-renames on completion, so a failed download never leaves you with a half-written mirror.

!!! warning "Bind-mount must be a directory, not the file"
    If `OFF_LOCAL_DB` points at a path that Docker created as a file bind-mount (as opposed to a directory bind-mount), Docker's auto-mount behavior creates a directory at the mount point and refresh breaks with `EISDIR`. Mount the parent directory (`/data/off-mirror`) as a directory bind-mount and let NutriTrace manage the file inside it.

## Air-gap mode

Set `OFF_LOCAL_ONLY=1` and NutriTrace refuses to fall back to the public OFF API for anything. Barcode misses and name-search misses return "not found" rather than round-tripping to the internet. The proxy endpoint that normally passes OFF lookups through to the public API refuses with `503` and a message about the air-gap policy (`server/routes/proxy.js`).

The MCP tools `search_external_foods` and `log_external_food` follow the same rules: local copy first, and nothing outside the server in air-gap mode, USDA included (from the next release; see [MCP](mcp.md#foods-from-open-food-facts-and-usda)).

Air-gap mode also refuses Share to OFF, which has to reach `world.openfoodfacts.org`; it says so when you try. From the next release air-gap holds while the mirror is still downloading, if it can't be opened, or if `OFF_LOCAL_DB` is missing (before, those cases asked the public service), and `OFF_LOCAL_ONLY` set to `0`, `false`, `no` or `off` counts as off. A mirror file that won't open shows in Settings > Food Sources > Open Food Facts with the reason; **Retry** downloads a fresh copy, or copy a good file over it, with no restart. Product photos still load from `images.openfoodfacts.org`; block it at your firewall if nothing may leave.

The full local-mode env-var summary:

| Var | Purpose |
|---|---|
| `OFF_LOCAL_DB` | In-container path to the Parquet or DuckDB file. Presence enables the mirror. |
| `OFF_LOCAL_ONLY` | `1` (or `true`) to refuse the public OFF API entirely (air-gap). Empty, `0`, `false`, `no` or `off` is off. |
| `OFF_LOCAL_URL` | Override the download source. Defaults to the Hugging Face `food.parquet`. |
| `OFF_LOCAL_COUNTRIES` | From the next release. Keep only the products sold in these countries when the mirror downloads (a regional mirror): Open Food Facts country names or tags, comma-separated, such as `United States` or `en:united-states,en:canada`. For one country the file is about a tenth of the size and searches are much faster. Empty keeps the whole world. |
| `OFF_LOCAL_FILTER_MEMORY` | From the next release. Memory cap for the regional filter step, such as `1GB`. Default `2GB`; the rest spills to disk beside the mirror. |
| `OFF_LOCAL_DB_HOST_PATH` | Compose-only var used as the host side of the bind-mount default. |

## Fallback matrix

| State | Barcode lookup | Name search | Share-to-OFF |
|---|---|---|---|
| Cloud only (default) | OFF cloud | OFF cloud | Available if creds set |
| Mirror configured | Local first, cloud on miss | Local first, cloud on miss | Available if creds set |
| Mirror + `OFF_LOCAL_ONLY=1` | Local only | Local only | Refused |

## Not backed up

The OFF mirror is **excluded from full backups** (`DEPLOY.md:218`). On a fresh restore the file re-downloads on the configured schedule; if you want an off-site snapshot of the mirror itself, use rsync, restic, or borg against the host bind-mount path. Excluding it from backups is deliberate: 7-8 GB of publicly-mirrorable data does not need to sit inside every nightly ZIP. Keep the mirror outside the uploads folder, which backups include.

## Licensing

!!! warning "ODbL, the Open Database License"
    Open Food Facts data is released under the **Open Database License (ODbL)**, not AGPL. If you run a multi-user NutriTrace instance with the OFF local mirror enabled, an ODbL disclosure banner surfaces in the admin UI (new in 1.0.3, per `LICENSES.md`). Bulk redistribution of the mirror or of OFF-sourced data beyond your own users has to comply with ODbL's share-alike terms. Personal and internal use is unrestricted.

The ODbL banner shows only in the admin view; end users don't see it. It is a one-time reminder rather than a nag.

## Related

- [Foods, meals & recipes](foods.md)
- [USDA & Mealie integration](usda-mealie.md)
- [Barcode & Scan Label](scan.md)
- [Environment reference](../self-hosting/env-vars.md)

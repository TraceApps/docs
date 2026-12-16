# Local Open Food Facts mirror

From the next release. The Pantry's barcode scans and Open Food Facts searches can come from a copy of Open Food Facts on your own server: for a strict-egress or air-gapped network, or to keep working when Open Food Facts is down. It's the same mirror [NutriTrace has](../nutritrace/off.md#local-mirror-parquet-or-duckdb), and it's off unless you set `OFF_LOCAL_DB`.

## Setup

1. In `docker-compose.yml`, uncomment the mirror's mount. Mount the parent folder, not the file: Docker turns a missing single-file mount into a folder, and the refresh swaps the file in place.
   ```yaml
   - ${OFF_LOCAL_DB_HOST_PATH:-./off-mirror}:/data/off-mirror
   ```
2. In `.env`:
   ```bash
   OFF_LOCAL_DB_HOST_PATH=/path/on/host/off-mirror
   OFF_LOCAL_DB=/data/off-mirror/off.parquet
   ```
3. `docker compose up -d`. On first start CookTrace downloads Open Food Facts' own snapshot from Hugging Face (about 7-8 GB) in the background. Until it's done, lookups go to the public service as before (air-gapped, they fail). **Settings > Food Sources > Open Food Facts** shows the progress.

The image needs nothing extra: the mirror runs on DuckDB inside the server. From the same release the image is based on Debian (`node:24-slim`) instead of Alpine, because DuckDB has no Alpine build.

## What it does

- **Barcode scans and Pantry searches** try the mirror first. A product it doesn't have (one added to Open Food Facts since the last refresh, say) is asked of the public service, unless `OFF_LOCAL_ONLY=1`.
- **Search Country** works as with the public search: the snapshot lists the countries each product is sold in. For the United States and Canada, among equally good matches the country's own barcodes (by GS1 prefix) come first, so a US search shows the US listing before European packaging also tagged as sold in the US. Other countries keep the usual order, since a barcode prefix doesn't prove where a product is sold. A custom mirror file without `countries_tags` searches every country, and the Pantry says so.
- **Allergens, traces and the origin flag** come from the mirror too. **Refresh from OFF** in a pantry item still asks Open Food Facts itself, for an edit made there since the last snapshot.
- **Air-gapped** (`OFF_LOCAL_ONLY=1`, or `true`; empty, `0`, `false`, `no` or `off` is off): nothing is asked of Open Food Facts, even while the mirror is still downloading or if it can't be opened, or if `OFF_LOCAL_DB` is missing, so until the mirror is ready searches and scans fail. USDA searches are refused the same way. Product photos still load from Open Food Facts' image server; block `images.openfoodfacts.org` at your firewall if nothing may leave.
- **A mirror file that won't open** (a damaged download, say) shows in **Settings > Food Sources > Open Food Facts** with the reason. **Retry** downloads a fresh copy, or copy a good file over it; neither needs a restart. Until then lookups go to the public service, or, air-gapped, fail.
- **Share to OFF** still goes to the public service. With `OFF_LOCAL_ONLY=1` CookTrace refuses it and says why.
- **Android:** a phone connected to your server goes through the server, so it uses the mirror. A phone used without a server asks Open Food Facts directly.

## A regional mirror

`OFF_LOCAL_COUNTRIES` (for example `United States`, or `en:united-states,en:canada`) keeps only the products sold in those countries each time the mirror downloads. For one country the file shrinks to well under 1 GB, and searches and scans get much faster.

- A refresh needs room for the mirror you have, the full download and the filtered copy at once.
- A name that matches no product (a misspelling) fails the refresh and keeps the mirror you had.
- A barcode from another country isn't in a regional mirror: it goes to the public service, or with `OFF_LOCAL_ONLY=1` it isn't found.
- Settings shows the countries the mirror holds now, and the ones the next refresh will keep. **Refresh Now** applies a change right away.
- Filtering uses at most 2 GB of memory and spills the rest to a temporary folder beside the mirror; `OFF_LOCAL_FILTER_MEMORY` changes the cap (for example `1GB` on a small host).

## Refreshing

The mirror is a snapshot, so it refreshes itself. **Settings > Food Sources > Open Food Facts > Auto-Refresh** (admins): `Off`, `Daily`, `Weekly` (default) or `Monthly`. Each refresh downloads the whole snapshot again (Open Food Facts publishes no partial updates), checks that it opens, and swaps it in, with no restart; the old mirror keeps answering until then. **Refresh Now** starts one right away. A scheduled refresh that fails waits a day before the next try.

## Env vars

| Env var | Default | Purpose |
| --- | --- | --- |
| `OFF_LOCAL_DB` | (unset) | The mirror file's path inside the container, such as `/data/off-mirror/off.parquet`. Setting it turns the mirror on. |
| `OFF_LOCAL_ONLY` | (unset) | `1` (or `true`) = never ask the public Open Food Facts (air-gap). A product the mirror lacks is not found, and USDA searches and Share to OFF are refused. Empty, `0`, `false`, `no` or `off` is off. Holds even without `OFF_LOCAL_DB`. |
| `OFF_LOCAL_COUNTRIES` | (unset) | Keep only the products sold in these countries: names or tags, comma-separated, such as `United States`. Empty keeps the whole world. |
| `OFF_LOCAL_URL` | Hugging Face `food.parquet` | Where the snapshot downloads from. |
| `OFF_LOCAL_FILTER_MEMORY` | `2GB` | Memory cap for the `OFF_LOCAL_COUNTRIES` filter step. |
| `OFF_LOCAL_DB_HOST_PATH` | `./off-mirror` | Compose only: the host folder mounted at `/data/off-mirror`. |

## Backups and license

The mirror file is not in CookTrace's backups: it's a public, reproducible download, and the next refresh brings it back. Keep the mirror outside the uploads folder (`/data/uploads`), which backups include. Open Food Facts data is under the [Open Database License (ODbL)](https://opendatacommons.org/licenses/odbl/1-0/); if you serve other people from an instance with the mirror on, the share-alike terms apply to you. See [LICENSES.md](https://github.com/TraceApps/cooktrace/blob/main/LICENSES.md).

## Related

- [Pantry](pantry.md#open-food-facts)
- [Env vars (app-specific)](env-vars.md)

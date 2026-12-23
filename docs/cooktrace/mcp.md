# Model Context Protocol (MCP)

CookTrace speaks the [Model Context Protocol](https://modelcontextprotocol.io) so any MCP-compatible AI client (Claude Desktop, Cursor, Codex, VS Code, custom agents) can read your recipes, pantry, shopping list, and cook diary directly from your self-hosted instance.

This is different from **Trace AI** (which runs inside the app). MCP lets an external agent, running on your own machine, ask questions of your CookTrace server without any of your data going through CookTrace's own AI provider settings.

Off by default. Opt in with one env var + one API token.

## Available tools

Twenty-seven tools across three tiers. Setup for each tier below; full arg/return reference in the [MCP tool catalog](../reference/mcp-tools.md).

### Read

Eight read-only tools: `search_recipes`, `get_recipe`, `recent_recipes`, `list_pantry`, `list_shopping_list`, `list_cook_diary`, `list_recipe_categories`, `list_cookbooks`. `search_recipes`, `list_pantry` and `list_cook_diary` page through every match (`offset`, `total`, `next_offset`, `complete`), so an agent can go through the whole library. Available whenever MCP is on, to a token that holds `mcp:read`. A token minted with only `mcp:write` or `mcp:destroy` gets that tier's tools and no read tools.

### Write (Phase 2)

Fourteen tools: `log_cook`, `add_shopping_item`, `check_shopping_item`, `update_pantry_stock`, `update_pantry_item`, `update_recipe`, `set_recipe_image`, `plan_cook`, `update_plan`, `add_recipe_to_cookbook`, `remove_recipe_from_cookbook`, `update_cookbook`, `add_recipe_to_shopping_list` and `add_plan_to_shopping_list`. Everything they write shows up as normal entries in the app's UI, editable and deletable through the app like anything else. `update_recipe` changes only the fields you send (ingredients and steps replace the whole list; nutrition merges), and saves the way the app's own edit does: the copy it replaces is kept as an earlier version and a change to what you cook is a new version in the recipe's History, so an agent's edit can always be undone. It also sets the recipe's category (by id or name, from `list_recipe_categories`), favorite and rating. `set_recipe_image` takes a public image address, which the server downloads through the same address guard as URL import, or the image itself as base64. Off by default; turn on with `MCP_WRITE_ENABLED=1` AND a token that holds `mcp:write`. Either missing and the write tools simply don't appear in `tools/list`.

`add_recipe_to_shopping_list` and `add_plan_to_shopping_list` do what the Shopping screen's add recipe and build from plan do (from the next release): a recipe's ingredients, scaled to `servings` when given, or every planned cook of a date range (default the next 7 days) at its planned servings. Amounts of one ingredient add up, in-stock pantry items are skipped unless `only_missing` is false, and building the same week again replaces its share instead of doubling it. Only your own recipes and ones shared with you count.

`add_recipe_to_cookbook` and `remove_recipe_from_cookbook` change which recipes a cookbook holds, several at a time, by the ids from `list_cookbooks` and `search_recipes`. They follow the app's rules: your own cookbooks, and one shared with you through a kitchen where you're Sous Chef. A smart cookbook fills itself from its filter, so it's refused. `get_recipe` lists the cookbooks a recipe is in.

`update_cookbook` renames a cookbook or changes its description (from the next release), under the same rules. A smart cookbook can be renamed too; its filter stays as it is. Making and deleting cookbooks are [destructive tools](#destructive-phase-3).

`plan_cook` and `update_plan` plan meals the way the app's Plan a Cook does: a planned cook shows in the diary's week view and is used when the shopping list is built from the plan, but never counts as cooked. Servings stay empty unless the agent sends them (the list then uses the recipe's own), `any_day` plans a recipe for some day of a week, and when the list already holds a planned cook's ingredients it follows a change to that cook. List plans with `list_cook_diary` (`kind: planned`) and remove one with `delete_cook_diary_entry`.

### Destructive (Phase 3)

Eight destructive tools: `create_recipe` (with an optional per-serving `nutrition`, for a source that states its macros), `import_recipe_from_url` (the app's URL import, with its Standard, Enhanced and Smart tiers), `add_pantry_item`, `delete_cook_diary_entry`, `remove_shopping_item`, `delete_recipe`, `create_cookbook` and `delete_cookbook` (the last two from the next release). `delete_recipe` deletes only your own recipes, keeps their logged cooks in the diary, and is refused while the recipe is still planned for today or later. `create_cookbook` makes an empty regular cookbook, to fill with `add_recipe_to_cookbook`; smart cookbooks are made in the app. `delete_cookbook` deletes only your own cookbooks, and the recipes in it stay in your library. Off by default. Three gates ALL required:

1. `MCP_DESTROY_ENABLED=1` on the server.
2. Token holds `mcp:destroy` (mint separately; a `mcp:write` token does NOT unlock destroy).
3. Every call includes `confirm: true` in the arguments. Belt-and-suspenders: your MCP client already prompts per action, but the tool refuses without the arg so a hallucinated call from a client that skips prompts still gets rejected.

## Enable it

Add one env var to your `docker-compose.yml`:

```yaml
services:
  cooktrace:
    environment:
      - MCP_ENABLED=1
```

Redeploy. The endpoint at `/api/mcp` starts responding to authenticated MCP clients. Everything else remains untouched; existing users see no change.

## Mint an MCP token

Sign in on a **multi-user** instance (API tokens need a real account to own them, and single-user mode doesn't have one, so this section is hidden there). From the next release, any signed-in user makes their own tokens; earlier versions show the section to admins only. Then:

1. Open **Settings → API Tokens**
2. **New token** → name it (e.g. "claude-desktop")
3. Check the `mcp:read` scope, and pick when it expires
4. Create, and confirm with your password (and two-step code, when that's on)

Creating a token takes a fresh check from the next release: see [API tokens](../auth/sessions.md#api-tokens). The raw token (`ct_pat_...`) is shown once. Copy it now; the server only keeps a SHA-256 hash after this.

## Wire up Claude Desktop

Claude Desktop reads MCP servers from a JSON config file:

- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`
- **Linux**: `~/.config/Claude/claude_desktop_config.json`

Add a `mcpServers` entry:

```json
{
  "mcpServers": {
    "cooktrace": {
      "url": "https://cooktrace.example.com/api/mcp",
      "headers": {
        "Authorization": "Bearer ct_pat_your_token_here"
      }
    }
  }
}
```

Restart Claude Desktop. In a new chat, ask "What can I cook with what's in my pantry?" or "Add milk and eggs to my shopping list" and Claude will call the CookTrace tools directly.

## Wire up other clients

The transport is standard MCP Streamable HTTP (single POST endpoint). Any client that accepts a base URL + bearer header works:

- **Cursor**: Settings → MCP → Add server with the same URL and Authorization header.
- **Codex / OpenAI Assistants**: Point at the URL; pass the bearer as a header.
- **Custom** (Node / Python): Use the official `@modelcontextprotocol/sdk` client. The endpoint speaks JSON-RPC 2.0 framed over Streamable HTTP.

## Security model

- **Off by default.** Nothing exposed without `MCP_ENABLED=1`.
- **Scoped tokens.** `mcp:read` is a distinct scope from `mcp:write` / `mcp:destroy`.
- **Rate-limited per token.** Overspend returns 429.
- **Per-user isolation.** Every tool query is scoped to the token owner's data; no cross-user leakage is possible, even for admins. `log_cook` is the one intentional exception: it can log a cook against a recipe someone else shared with your Kitchen, exactly like the app's own "I cooked this" button already allows. `plan_cook` can likewise plan a recipe shared with you, as the app's planner can.
- **Origin gating (DNS-rebinding defense).** Server-to-server clients (Claude Desktop, Cursor, etc.) send no Origin header and pass. Browser-based MCP inspectors need to be listed in `ALLOWED_ORIGINS` explicitly. This is the [MCP spec's recommended](https://modelcontextprotocol.io/specification/basic/authorization) defense against DNS rebinding attacks and CookTrace does not soften it with a "trust the Host header" fallback.
- **Bearer over HTTPS only.** Never send the token over plain HTTP; it's equivalent to a user password for the tools it grants.
- **Recipe creation fans out to your Kitchen the same way the app does.** `create_recipe` calls the same auto-share hook `POST /api/recipes` uses, so an MCP-created recipe reaches Kitchen members identically to one created in the app.
- **Recipe edits go through the app's own save.** `update_recipe` and `set_recipe_image` only touch the token owner's own recipes, keep the replaced copy, and reach phones on their next sync like any edit.
- **Image and recipe addresses are checked.** `set_recipe_image` and `import_recipe_from_url` refuse addresses on your server's own network (loopback, private ranges, cloud metadata), re-checked on every redirect, unless `ALLOW_PRIVATE_RECIPE_URLS` is set. That holds for an admin's token too: in the app an admin picks the link, but an agent can be steered by what a page tells it. An image must be one by its bytes, at most 12 MB.

## Env vars

| Variable | Default | Description |
|---|---|---|
| `MCP_ENABLED` | `0` | Set to `1` to expose `/api/mcp`. |
| `MCP_WRITE_ENABLED` | `0` | Set to `1` to allow write tools (`log_cook`, `add_shopping_item`, `check_shopping_item`, `update_pantry_stock`, `update_pantry_item`, `update_recipe`, `set_recipe_image`, `plan_cook`, `update_plan`, `add_recipe_to_cookbook`, `remove_recipe_from_cookbook`, `update_cookbook`, `add_recipe_to_shopping_list`, `add_plan_to_shopping_list`) to be registered. Also requires the calling token to hold `mcp:write`. |
| `MCP_DESTROY_ENABLED` | `0` | Set to `1` to allow the destructive tools (`create_recipe`, `import_recipe_from_url`, `add_pantry_item`, `delete_cook_diary_entry`, `remove_shopping_item`, `delete_recipe`, `create_cookbook`, `delete_cookbook`) to be registered. Also requires the calling token to hold `mcp:destroy` AND every call to include `confirm: true`. |
| `ALLOWED_ORIGINS` | (empty) | Comma-separated list of origins that browser-based MCP clients may use. Server-to-server clients (no Origin header) always pass. Leave empty unless you're specifically using the MCP Inspector in a browser. |

## Verifying

A smoke-test script lives at `scripts/mcp-smoke.mjs` in the [CookTrace repo](https://github.com/traceapps/cooktrace):

```bash
git clone https://github.com/traceapps/cooktrace && cd cooktrace
node scripts/mcp-smoke.mjs https://cooktrace.example.com ct_pat_your_token_here
```

Add `--writes` to also exercise the write tools (needs `mcp:write` + `MCP_WRITE_ENABLED=1`); the script looks up a real recipe from your own library via `search_recipes` before calling `log_cook`, so it never guesses an id. Add `--destroy` on top to verify the destructive tools' gate-refusal path (needs `mcp:destroy` + `MCP_DESTROY_ENABLED=1`; the smoke script never actually deletes or creates anything destructive, it only checks that a call without `confirm: true` is rejected).

## Troubleshooting

**`{"error":"MCP not enabled on this server"}` (404).** `MCP_ENABLED=1` isn't set in the container env. Redeploy after adding it.

**`{"error":"auth_missing"}` (401).** No `Authorization: Bearer ct_pat_...` header.

**`{"error":"auth_scope"}` (403).** The token holds none of the `mcp:*` scopes. Revoke it and create a new one with `mcp:read` checked (plus `mcp:write` / `mcp:destroy` for those tiers).

**Connected, but the read tools are missing.** The token has `mcp:write` or `mcp:destroy` but not `mcp:read`. Each tier needs its own scope; create a token with `mcp:read` checked too.

**`{"error":"Origin not allowed"}` (403).** A browser-based client is sending an `Origin` header that isn't in `ALLOWED_ORIGINS`. Server-to-server clients (Claude Desktop, Cursor CLI) don't send Origin and are unaffected.

**429 rate_limited.** Backoff per the `Retry-After` header.

**Settings → API Tokens isn't there.** The section only appears on a multi-user instance, to someone signed in (to admins only before the next release): a token needs a real account to own it, and single-user mode has none. Enable user management first.

## Roadmap

**Later**: MCP prompts capability (guided workflows), and tools for kitchens as demand justifies them.

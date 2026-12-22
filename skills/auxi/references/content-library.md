# Finding and inserting content: slides, assets, bios, tombstones, icons

Read this when the user wants something from the firm's libraries: an existing slide, a snippet or logo, people, deals, an icon.

## Slides

Two tools can find a slide. `super_search` takes a description in natural language and searches the org-wide precedent slide library; `search_assets` searches the firm's own saved library (slides, snippets, sections and full templates) by name, so it needs words that match the asset's name. If the user describes the slide ("a market sizing slide with a funnel"), use `super_search`: it is the better tool where it is set up, but not every firm has it, so when it fails or says it is unavailable, try `search_assets` and tell the user you did. If they name a saved slide, snippet or template, go straight to `search_assets`. If you cannot tell which they mean, ask. `insert_supersearch_slide` inserts a result; it can shortcut with just a `query`.

## Snippets, shapes, headshots and logos

`search_assets` with the snippets asset type, and `insert_asset` to insert. Try this before `search_icons`. `get_asset_folders` shows the folder structure when you are unsure; folder paths start with `/` and must be copied exactly. `search_assets` is the first choice for snippets and the second choice for slides.

## Tombstones and deals

Trigger this workflow whenever the user says "deal", "deals", "tombstone" or "tombstones".

1. `get_tombstone_filters` for the valid filter values. Both `from_year` and `to_year` must be non-zero for year filtering; for a single year set both to it.
2. `search_tombstones(filters=...)`, repeated as needed to collect the refs you want.
3. `search_tombstones(selection=[refs])` to commit the curated set to the panel. This is required: never end the workflow without it.
4. `insert_tombstones(refs=[...])`.

If a search returns nothing, fall back to `search_assets` for snippets with the query "tombstone".

## Bios and teams

Trigger whenever the user says "bio", "bios", "team" or "people".

1. `get_bio_filters` for the valid filter values.
2. `search_bios(filters=...)`, repeated per role or office. The name search is for names only; put roles, industries and offices in the dedicated filter fields.
3. `search_bios(team=[refs])` to commit the curated team. This is required.
4. `insert_bios(refs=[...])`.

**Example: tombstones.** "Add our healthcare deals from 2022 and 2023."

1. `get_tombstone_filters()`; find the exact deal type string that means healthcare. Do not guess it.
2. `search_tombstones(filters={"deal_type": "<exact value>", "from_year": 2022, "to_year": 2023})`. Each result has a `ref`. Search again with other filters if the user wants more.
3. Choose the deals to keep, then `search_tombstones(selection=["<ref>", "<ref>"])`. This commits them to the panel and is required.
4. `insert_tombstones(refs=["<ref>", "<ref>"])`. Tell the user how many were inserted.

**Example: bios.** "Add the London healthcare team."

1. `get_bio_filters()` for the exact sector and office strings.
2. `search_bios(filters={"sector": "<exact value>", "office": "London"})`. Roles and offices go in their own filter fields, never in the name search.
3. Choose the people, then `search_bios(team=["<ref>", "<ref>"])`. Required.
4. `insert_bios(refs=["<ref>", "<ref>"])`.

## Refs: never rebuild them

Bios and tombstones work by `ref`. Each search result carries a `ref` string. Commit your curated refs to the panel, then pass the same refs to the insert tool. Never rebuild or edit the records yourself: the server rehydrates them from the refs. Icons work the same way: `search_icons` returns an opaque `ref` to pass to `insert_icon`; do not construct or relay SVG URLs.

## Icons

`search_icons` opens the Icons panel in the add-in with the results as pictures (you get names), then `insert_icon` with the returned `ref`. With nothing else given the icon goes on the slide on screen, 75 pt wide, centred. To place it, give `slide_index` (1-based), `x` and `y` (where its centre sits, each a fraction of the slide from 0 to 1), `size` (its width as a fraction of the slide's width, 0.08 is small and 0.2 large) and `color` (six hex digits; use one of the deck's own colours to match the brand, from `get_presentation_colors`). To put several icons down at once, each in its own place, pass `icons` instead of `ref` to the same `insert_icon` (a list of up to 12, each with its own `ref` and placement; one undo step; an icon that fails is reported on its own). An icon that would run off the slide is moved back onto it. The icon is inserted selected, and it remembers the other icons on its search page: the Change Icons button (`btnChangeIcons`, through `invoke_feature`) swaps the selected icon for the next one and cycles on each press. It only works on icons inserted this way or from the auxi Icons pane. Some firms have their own icon library, sorted into categories: `search_icons` with `library="company"` and no keyword lists their `categories` (an account without one says so), and with `library="company"` searches it, or with a `category` and no keyword browses one category (a keyword searches the whole company library, as in the Icons pane). Company icons insert the same way, but Change Icons does not cycle them.

# Inspecting the deck

Read this when you need facts about shapes or slides, or the shape indices that `select_shapes` needs.

`query_objects` reads the real deck and returns exact values; `query_schema` tells you the exact property names to ask for. Use them instead of screenshots and instead of asking the user what is on a slide: a screenshot cannot give you a font name, a hex value, a shape index or whether a fill is theme-linked, and a description from the user is a summary of the deck, not the deck.

## The two-step habit

1. **Unsure of a property name? Look it up first.** `query_schema` answers instantly, with no add-in involved. Start from a root object (`"Shape"`, `"Slide"`, `"Presentation"`) and follow the return types: if a property returns `FillFormat`, call `query_schema("FillFormat")`. Filter with `search=` (`query_schema("Shape", search="fill")`) and ask for `detail="description"` or `detail="full"` when you need more. Names are VBA/COM names, not Office.js or OOXML names, and guessing them from memory is how queries return nothing.
2. **Then query.** `query_objects(type, filter_doc, select, scope)`:
   - `type`: `"shapes"`, `"slides"` or `"presentation"`.
   - `filter_doc`: which rows to return, MongoDB-style (`$eq`, `$ne`, `$gt`, `$lt`, `$in`, `$contains`, `$regex`, `$exists`, `$and`, `$or`, `$not`). `{}` returns everything in scope.
   - `select`: which properties to return for each row. Keep it lean.
   - `scope`: `"slide"` (the active slide, the default), `"deck"`, `"selected"` (the shapes the user has selected; shapes only), or `"slide:N"` for slide N.

## Rules that save a failed query

- Boolean-like properties are strings: `"msoTrue"` and `"msoFalse"`, never true or false. `HasText` is not on `Shape`; use `"HasTextFrame": "msoTrue"`. `HasChart` and `HasTable` are on `Shape`.
- Filter by `Type` before reaching into type-specific sub-objects (`PictureFormat`, `PlaceholderFormat`, `ChartFormat`).
- Enum properties come back as names. Match part of one with `$contains`: `{"AutoShapeType": {"$contains": "Rounded"}}`.
- Every row carries `_slide`, `_index` and `_type` automatically. Do not select them and do not filter on them (filtering on them matches nothing). To filter by slide position use `SlideNumber`.
- Test whether something is set with `$exists`, not with `$ne: ""`: an unset property is null, not an empty string.
- Prefer a filter to a wide scan. Filtering runs on the server and returns only matches. A result with `truncated` true has more rows: continue with `next_offset`, or narrow the filter.

## Recipes

What is on slide 4:

`query_objects(type="shapes", filter_doc={}, select=["Name", "Type", "Left", "Top", "Width", "Height"], scope="slide:4")`

What the user has selected right now:

`query_objects(type="shapes", filter_doc={}, select=["Name", "Left", "Width"], scope="selected")`

Every rounded rectangle in the deck:

`query_objects(type="shapes", filter_doc={"AutoShapeType": {"$contains": "Rounded"}}, select=["Name"], scope="deck")`

Every text box with text smaller than 10 pt:

`query_objects(type="shapes", filter_doc={"HasTextFrame": "msoTrue", "TextFrame.TextRange.Font.Size": {"$lt": 10}}, select=["Name", "TextFrame.TextRange.Font.Size"], scope="deck")`

## From a query to a selection

The `_index` and `_slide` of a row are exactly what `select_shapes` takes: `select_shapes(shape_indices=[row._index], slide_index=row._slide)`. List several indices to select several shapes, with the anchor first (see `features.md`). That is how a finding becomes an action: query to find the shapes, select them, then invoke the feature.

## After a change

Read back what you changed before you report it done. A ribbon feature that returns success has only been pressed; the shapes tell you whether it worked.

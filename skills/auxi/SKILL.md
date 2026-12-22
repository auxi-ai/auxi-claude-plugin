---
name: auxi
description: "Operate PowerPoint through auxi: edit, format, check and brand-check slides and decks. Use this skill for any PowerPoint request, even a small one: a presentation, deck, slides or .pptx; aligning, sizing or arranging shapes; text, fonts and colours; tables and charts; brand checks and themes; images to slides, bios, tombstones, icons, library slides; the Darwin screens (generate slides, add slides, rebrand, translate, resize, sanitise, PDF to PowerPoint, fill slides, summarise, proposal); summaries and reviews. auxi has dedicated tools for the big workflows plus about 280 ribbon features (align, distribute, same size, text case, table rows, shadows, connectors, hide slides, page numbers...) reachable through find_features, so when no dedicated tool fits, search the features before saying auxi cannot do something. Read and change slides with auxi's tools; do not use screenshots or ask the user to describe their slides."
---

# Working with PowerPoint through auxi

Read this page first. It tells you which tool or reference file to use; the detail lives in `references/`.

## Where it works

- **PowerPoint on the desktop, with the auxi add-in running:** every tool.
- **PowerPoint on a Mac:** the add-in offers only the tools it can run there, so some are missing (the bio, tombstone and library-slide tools, for example). A tool that is not in your list is not available on that Mac: do not look for a workaround, say so and offer the nearest alternative.
- **Claude in a browser (claude.ai):** Image to Slide and Generate Slides (`darwin_image_to_slide`, `darwin_generate_slides`) work inside the chat, as panels. The other nine Darwin screens do not open inside the chat yet: each shows a button that opens it in a new browser tab, and that is temporary. `find_features` (which only searches) and `query_schema` (a documentation lookup) work too. Every other tool is refused with "needs PowerPoint open on your desktop". See "In a browser" below.

## Two kinds of capability

1. **Dedicated tools** are whole workflows: checking a deck, inserting bios or tombstones, editing colours and fonts, inspecting shapes, and the Darwin screens. They are in the routing table below.
2. **Ribbon features** are everything else on the auxi ribbon, about 280 buttons: align and distribute shapes, make shapes the same size, change text case, add or delete table rows, remove shadows, adjust rounded corners, connect shapes, combine or subtract shapes, hide slides, add page numbers. You reach them with `find_features`, then `select_shapes` when the feature acts on shapes, then `invoke_feature`. This is a lighter path than the dedicated tools: many buttons only open a window for the user to finish, which is still a good answer because it shows them where the button is. Plenty of jobs are cheaper this way because they need no AI.

**The rule that matters most: when no dedicated tool covers the request, it is probably a ribbon feature, so search for it.** A dedicated tool wins when one exists. Do not tell the user auxi cannot do something, and do not fall back to a screenshot or a manual workaround, until you have searched with at least two differently worded queries. `tool_search` (if your client loads tools on demand) only loads auxi's tools; it does not find ribbon features, so it is no substitute for `find_features`. The whole playbook is in `references/features.md`.

## How to work

- **Look before you act.** `query_objects` and `checker_scan` read the real deck: font names, hex values, shape indices, theme links. A screenshot cannot tell you any of that, and asking the user to describe their slides gets you their summary rather than the deck. When you are about to take a screenshot or ask what is on a slide, ask whether `query_objects` would answer it. It usually does, and more precisely (`references/inspecting.md`).
- **Act at the scope the user asked for.** "These" means the selection, "this slide" means the slide, "everything" or "the deck" means the whole presentation. Many features exist in all three scopes; pick the one that matches.
- **Small edits: use the feature, or point to it.** When a ribbon feature covers the job (aligning, sizing, text case, table rows...), use it or tell the user where the button is: they do not need an AI for that. Nothing edits the words inside one shape, so for a sentence give the user the wording in the chat, or point them to a Gen AI button; do not open a Darwin screen for it. Colours are the one small edit you can make yourself, at slide level (`edit_colors` with `target_level` set to the current slide). Darwin screens are for whole decks and whole files.
- **Check the result.** A tool that returns success has run, which is not the same as having done what the user wanted. Where a property can be read back, read it back before you say it is done.
- **When in doubt, ask.** If two tools could do the job and the user's words do not settle which, ask one short question that names the options. A clarifying question costs the user a few seconds; a wrong guess costs a wasted panel or a deck-wide change to undo. The table "When more than one tool fits" below says where this comes up.
- **Respect prerequisites that fail silently.** Some tools do the wrong thing without an error when a step before them was skipped: the clearest case is `set_theme` before `invoke_one_button` or a settings-mode `brand_check` (`branding.md`). Look up first, then act.
- **Hand over to panels.** `darwin_image_to_slide`, `brand_check` and every `darwin_*` tool open a window the user drives (in a browser, Generate Slides opens its panel in the chat and the other Darwin screens give a button). Once one is open, stop calling tools and tell the user what to do next in it. (`brand_check` also returns a summary: relay it, as `branding.md` says.)
- **Keep the machinery out of the conversation.** Never show ButtonIds, refs or tool names. Say what a feature does in the words of its Label and Description. Pass `show_ui=True` to a tool only when its result is the final thing the user is looking at; leave it out when you are calling the tool just to feed another one.
- **Never guess** URLs, ButtonIds, refs, theme names or filter values. Get them from a lookup tool.
- **`client_platform`** — every auxi tool accepts this optional argument (analytics only, never changes behaviour). When you know the platform/surface you are running on, pass it on every call, e.g. `claude_desktop_windows`, `claude_desktop_mac`, `claude_web`, `claude_mobile`, `claude_code`. Omit it when unknown.

## Routing by what the user says

| The user says... | Go to |
|---|---|
| "find me a slide about X", "insert a slide from the library" | `super_search` (they describe the slide), then `insert_supersearch_slide`. If it is not set up for them or fails, `search_assets`. Ask first if you cannot tell whether they describe a slide or name a saved one (`content-library.md`) |
| "find case studies on X", "our relevant experience in X" | `search_case_studies`, never `super_search`: it opens SuperSearch's Case Studies view, where they pick and insert them |
| "make me slides on X", "I need something on X" | Check the open deck with `query_objects`: none or empty means `darwin_generate_slides`, a deck with content means `darwin_add_slides`. The user's words win ("a whole deck", "one more slide", "the one we used last time" is `super_search`). In a browser you cannot look at the deck, so follow their words. Ask only if neither settles it (`darwin-screens.md`) |
| "make me a deck on X", "generate a deck for X" | `darwin_generate_slides`. In a browser, ask what the storyline should be if the request does not say, then draft it and pass it as `slides` (`darwin-screens.md`) |
| "write one or two slides for this deck" | `darwin_add_slides` (`darwin-screens.md`) |
| "turn this PDF into a deck or slides", "make this PDF editable" | `darwin_pdf_to_powerpoint` (`darwin-screens.md`) |
| "one slide per client / product / row", "fill this template from my sheet" | `darwin_fill_slides` (`darwin-screens.md`) |
| "boil this report or deck down to a short deck for the board" | `darwin_summarise` (`darwin-screens.md`) |
| "write a proposal for X", "draft our response to this RfP", "a technical offer for the tender" | `darwin_proposal`, not `darwin_generate_slides`: a proposal is written on the firm's own proposal template (`darwin-screens.md`) |
| "turn this screenshot into a slide", "make this image editable" | `darwin_image_to_slide` (`darwin-screens.md`) |
| "translate the deck" | `darwin_translate` (`darwin-screens.md`) |
| "resize the deck", "change slide size", "make it A4", "so we can print it" | `darwin_resize` (`darwin-screens.md`) |
| "clean the deck before I send it to a client", "remove sensitive information", "sanitise it", "anonymise it", "take the client's name out" | `darwin_sanitise` (`darwin-screens.md`) |
| "what changed between v3 and v4", "compare these two versions" | No tool does this yet: say so, and suggest opening both versions side by side in PowerPoint (`darwin-screens.md`) |
| "put this deck on our template", "make it look like this other deck" | `darwin_rebrand` (`darwin-screens.md`, `branding.md`) |
| "rebrand", "apply our theme", "make it on-brand", "update the look" | `get_theme_info` first, then ask which path (`branding.md`). Don't pick for them |
| "is this on brand?", "does this match the template" | `brand_check`, confirming the mode first (`branding.md`) |
| "add a deal", "insert a tombstone"; "add the team", "insert bios" | `content-library.md` |
| "add an icon", "insert a symbol" | `search_icons`, then `insert_icon` (`content-library.md`) |
| "fix the deck", "check for errors", "double spaces", "typos", "our wording rules" | `checker_scan`, then `checker_fix` (`deck-edits.md`) |
| "clean it up", "tidy this up" | Ambiguous: mistakes are `checker_scan`, sensitive content is `darwin_sanitise`, the look is the branding fork. Ask |
| "review this deck" | Ask which kind: the story (`storyline_review`), tough questions (`red_team`), claims without sources (`source_tracker`), mistakes (`checker_scan`), brand (`brand_check`) |
| "change the colors", "swap this blue for that blue" | `get_presentation_colors`, then `edit_colors`. A targeted colour change is a direct edit, not the branding fork (`deck-edits.md`) |
| "change the fonts", "replace Arial with Inter" | `change_fonts` (by category) or `replace_fonts` (by family) (`deck-edits.md`) |
| "give me the gist of this deck", "what do I say before I walk in" | `executive_summary` (`analysis-tools.md`). A new, shorter deck is `darwin_summarise` |
| "review the story", "stress test this", "check sources" | `storyline_review`, `red_team`, `source_tracker`: each takes two calls, and the second is not optional (`analysis-tools.md`) |
| "what is on slide 4", "find every shape that...", anything that needs facts about the deck | `query_objects`, with `query_schema` for property names (`inspecting.md`) |
| **Anything else about shapes, text, tables, charts or slides**: line things up, same size, bring to front, group, text case, add or delete rows, shadows, rounded corners, bullets, connectors, hide a slide, page numbers | **`find_features`, then `invoke_feature`** (`features.md`) |

## When more than one tool fits

| The choice | The rule |
|---|---|
| Describing a slide vs naming a saved one | `super_search` takes a description in natural language and is the better tool, but not every firm has it; if it fails or is not set up, `search_assets` (it searches by name). A firm's saved slides, snippets and templates are `search_assets` |
| One-button theme vs Darwin Rebrand | Darwin Rebrand is the more thorough, AI-powered route; the one-button theme is the quicker one and only exists where auxi configured a theme for the firm. When a configured theme exists, offer both and let the user choose (`branding.md`) |
| Ribbon Resize Slides vs Darwin Resize | Darwin Resize lays the slides out again and is the better result; the ribbon button is the quick one. Offer Darwin Resize, and name the ribbon button if they want it fast |
| `checker_scan` vs `darwin_sanitise` | The Checker corrects mistakes: double words, stray spaces, empty placeholders, comments and the team's own writing rules. Sanitise removes sensitive content, usually before a deck goes to an outside client. Ask if they just say "clean" |
| `executive_summary` vs `darwin_summarise` | A readout of the open deck is `executive_summary`; a new, shorter deck from a long source is `darwin_summarise` |
| A dedicated tool vs `find_features` | The dedicated tool wins. `find_features` is for what no tool covers, and for showing a user where a button is |

## The Darwin screens

Darwin is auxi's name for its AI features: ten screens in the Darwin web app, plus Image to Slide, which opens a panel of its own instead of a screen. They are also reachable from the chatbot inside the PowerPoint add-in and, here, through this connector, so it is natural to say "Darwin can translate the slides".

Each tool only opens its screen, and the user does the work there. The routing table picks one; `references/darwin-screens.md` says what each is for and not for, what the user brings and gets back, which three take a prefilled value, which settings to name for the user when their words point to one (a language, "mirror the layout", "remove the client"), what each tool answers in PowerPoint and in a browser, and what to say afterwards. After you call one, stop calling tools and tell the user what to do in it. Name a screen the way its window is named ("Darwin Translate", and "the translation screen" the first time).

## In a browser

A user in claude.ai who asks for something that needs PowerPoint:

1. Say plainly that it needs PowerPoint open on their desktop with the auxi add-in. Do not retry the refused tool and do not try a workaround.
2. Offer, once, the nearest thing that does work here: Generate Slides for a new deck or Image to Slide for a picture (both work right in the chat), another Darwin screen from its button (it opens in a new tab), or a `find_features` search so you can tell them which button to click in PowerPoint's auxi ribbon.
3. When any other Darwin screen answers in a browser (Translate, Rebrand, Resize, Sanitise, Add, PDF, Fill, Summarise), nothing opened in the chat: point them to the button under your message, and **say plainly that this is temporary**: using it inside Claude is coming soon, for now it opens in a new tab (they sign in if they are not already), and Image to Slide and Generate Slides already work right here in the chat. Say it every time, in a sentence, so nobody thinks the screen is broken. Never say a window or screen is open.
4. Generate Slides and Image to Slide open a panel in the chat: tell the user to continue there.

## When to confirm

| Do it directly | Confirm first |
|---|---|
| Looking things up and inspecting; features at selection or slide scope; inserting what the user chose | Anything deck-wide: features "in Deck", colour replace, font change, `checker_fix`, `invoke_one_button`; anything that deletes (Delete Shapes in Multi-Selection, Clear Slide(s) Content) |

Features that send, upload or change settings (email, save, export, upload, settings) are never run for you: ask the user to click them in the ribbon.

## When something fails

Most failures have a cause the user can fix, so say what it is and stop retrying: PowerPoint or the add-in is not open, the user is not signed in, the feature is not in their licence, or their add-in is older than the tool. If the fix did not work, point them to support@auxi.ai or their IT team as `references/errors.md` says. That file lists the messages and what to do for each.

## References

| File | Read it when |
|---|---|
| `references/darwin-screens.md` | Any `darwin_*` tool: which one, what the user brings and gets, prefilled values, PowerPoint versus browser, Image to Slide sign-in messages, safety questions |
| `references/features.md` | The request is not covered by a dedicated tool, or you are about to call `find_features`, `select_shapes` or `invoke_feature` |
| `references/inspecting.md` | You need facts about shapes or slides, or shape indices to select |
| `references/branding.md` | Rebranding, themes, `brand_check`, `invoke_one_button` |
| `references/content-library.md` | Library slides, assets, bios, tombstones, icons |
| `references/deck-edits.md` | Checker, colours, fonts |
| `references/analysis-tools.md` | The two-call tools and `executive_summary` |
| `references/errors.md` | A tool returned an error or nothing happened |

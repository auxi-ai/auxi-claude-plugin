# Branding: themes, rebranding and brand checking

Read this for any request about making a deck on-brand, applying a theme, copying another deck's design, or checking whether a deck matches a brand.

## Two different machines

Almost every confused branding conversation comes from not knowing which of two machines is in play. They are unrelated in how they work, and only one of them exists for any given user at any given moment.

**1. Preconfigured themes.** auxi's own team sets these up for client firms in advance: the fonts, the palette, the shadow style, the corner radius, the table formats. A preconfigured theme is a finished, authoritative definition of that firm's brand. The tools that format or check a deck *against a brand* read the active theme: `invoke_one_button`, and `brand_check` in `settings` mode. This is the normal path for a client whose brand auxi has set up.

**2. Darwin Rebrand.** `darwin_rebrand` ignores themes entirely: it is the Darwin screen for restyling a deck onto a brand the user picks on the screen, a slide master they have added to Darwin (see below). It is AI-powered and the more thorough of the two; the one-button theme is the quicker one.

### Start by finding out what exists

Open any branding request with `get_theme_info`. It returns the available themes and which one is active. **A theme is only configured if it carries a version number.** A name with no version is not a usable brand, and treating it as one produces confident nonsense. Theme names are case-sensitive; use them exactly as returned.

- **No configured theme anywhere:** the theme path is closed. `invoke_one_button` does nothing useful without one, and `brand_check` in `settings` mode has nothing to check against. Do not offer either. `brand_check` in `mode="deck"` is still available for a diagnosis, and `darwin_rebrand` is the Darwin screen for a brand without a theme.
- **One or more configured themes:** both paths are open, so present the real theme names and let the user pick.

### A configured theme does not settle it

A user whose firm has a configured theme may still want to match a different brand: they are doing something on the fly, or working for a client who is not one of the set clients. So finding a configured theme is not permission to assume it is the right one. When a request could mean either machine ("rebrand this", "make it on-brand", "apply our theme", "fix the look"), ask, with the actual options in hand:

> "I can see [theme names] set up here. Do you want me to format the deck against one of those, or are you matching a different deck's brand?"

Then commit to a path:

- **Both are open:** say what each gives them (Darwin Rebrand is the more thorough result, the one-button theme is quicker and follows the firm's own settings) and let them choose. Do not decide for them.
- **Theme path:** `set_theme` to the chosen theme first (mandatory, and silent if skipped), then `invoke_one_button`. Confirm before running it and warn that it reformats the whole deck and takes some time.
- **Another brand:** `darwin_rebrand`, below.
- **Neither, they just want to know:** `brand_check`. Offer it whenever the request sounds diagnostic ("is this on brand?") rather than corrective; it is much cheaper than either rebuild.

## The theme tools

- **`get_theme_info`**: call before `set_theme` to learn the valid theme names.
- **`set_theme`**: switches the active brand theme. Use the exact name from `get_theme_info`.
- **`invoke_one_button`**: the full one-button deck formatter. It reformats the deck in place against the active preconfigured theme. Never offer it before `get_theme_info` confirms a configured theme, always `set_theme` to the intended one first, and never invoke it automatically: tell the user it reformats the entire deck and takes some time, and wait for an explicit yes.
- **`set_theme` is a hard prerequisite** for `invoke_one_button` and for `brand_check` in `settings` mode. Both read the *currently active* theme, and neither errors when the wrong one is loaded; they quietly do the wrong thing. Confirm the active theme with `get_theme_info` before either.

## Rebranding to another brand

`darwin_rebrand` opens the Darwin Rebrand screen, where the user restyles the deck to another brand. It takes no arguments and the user does the work on the screen; it needs the presentation open in PowerPoint and a brand added to Darwin. In PowerPoint, `success=true` means the screen is open: tell the user to continue there. In a browser it cannot open in the chat yet: tell them to use the button under your message and that opening it in the chat is coming soon (`darwin-screens.md`). `success=false` means nothing opened: relay the reason and do not retry. Do not approximate it with `replace_fonts` or `edit_colors` unless the user asks for that specific change.

## Brand checking

`brand_check` answers "is this deck on brand?" without changing anything. It is **one call**: it opens the Brand Checker panel, scans, and returns tallies plus a summary. The panel shows the full per-issue breakdown and offers the fixes. Relay the summary; do not call it a second time to "analyse", and do not invent issues beyond what it reports.

Two modes, measured against different yardsticks:

- **`mode="deck"`**: checks the deck against its own slide master: are the fonts and colours used on the slides consistent with what the master defines? Needs no configuration and is always accurate. Safe to infer when the user says "internal consistency" or "check against my slide master". It is also the only mode available to a user with no configured theme.
- **`mode="settings"`**: checks the deck against a preconfigured theme, which adds what a master cannot express: specific brand fonts, the brand template's palette, shadow style, corner radius, workzone bounds. Richer, but it depends entirely on the right theme being active.

Confirm the mode before calling:

> "Would you like to check against the deck's own slide master, or against your auxi brand settings?"

For `settings` mode the ordering matters and there is no safety net. Call `get_theme_info`, verify the active theme is the one the user means, and `set_theme` if it is not. If the theme they name has no version number it is not configured: fall back to `mode="deck"` and explain why. **A settings-mode check against the wrong theme does not error. It returns a full, plausible, entirely wrong report**, which is worse than no check at all, so never run it on an assumption about which theme is loaded.

Pass `slide_index` to check a single slide; omit it for the whole deck.

# Analysis tools: the two-call pattern and the executive summary

Read this before calling `storyline_review`, `red_team`, `source_tracker` or `executive_summary`.

## The two-call pattern

The first three need two calls (`executive_summary` is below). The first call (without `analysis`) fetches the data; you do the thinking; the second call passes your completed `analysis` to push it to the panel. **The second call is not optional**: without it the panel sits empty and the user sees nothing. Do not reply to the user between the two calls.

`brand_check` is **not** one of these: it is a single call (`branding.md`).

## The tools

- **`storyline_review`**: reviews narrative flow and title quality. Use it for "review the story" and "check the narrative". `scope="deck"` returns the titles end to end, which is also useful for getting context before generating slides.
- **`red_team`**: simulates hostile questions. Use it for "stress test this" and "what questions will they ask".
- **`source_tracker`**: flags claims that need citations. Do not call it just to have something to feed another tool.
- **`executive_summary`**: `scope="deck"` (the default) or `"slide"`. See below. It reads out the open deck; a new, shorter deck from a long source is `darwin_summarise`.

"Review this deck" does not say which review. Ask: the story, the hostile questions, the claims without sources, or mistakes (`checker_scan`)? Terminology and wording are the Checker's team rules, which auxi configures for each client: run `checker_scan` and read `teamRules`. If it returns none, no such rules are set up for this client; you can still read the text with `query_objects` and tell the user what you see.

## Writing the executive summary

Produce three things:

1. **A title** that is an action sentence under 20 words, leading with a verb or a number. Never a topic label like "M&A Overview".
2. **3 to 10 bullets**, each specific and data-backed, leading with a number where there is one, ordered situation, then problem, then solution, then financials, then the ask.
3. **A readout of about 75 words** in present tense and first person: the words an executive would actually say walking into the room, not a list read aloud.

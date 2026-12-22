# When something fails

Read this when a tool returns an error, returns nothing useful, or the user says nothing happened.

Most failures have a cause only the user can fix. Say what it is in plain words, give the one thing to do, and stop. Retrying an unchanged call after one of these does not help and burns the user's time.

| What you see | What it means | What to do |
|---|---|---|
| "This tool needs PowerPoint with the auxi add-in open" (with `requires` set to `powerpoint`) | There is no PowerPoint with the auxi add-in attached for this user | Ask them to open PowerPoint with a presentation and check the auxi ribbon is there, then try again once |
| "This tool needs PowerPoint open on your desktop; it isn't available from Claude in a browser" | The user is in a browser. Only Image to Slide and Generate Slides (panels in the chat), the other Darwin screens (a button that opens a new tab, for now), `find_features` and `query_schema` work there | Say it needs PowerPoint on their desktop, then offer once what does work: Generate Slides or Image to Slide right in the chat, another Darwin screen from its button, or a feature search to tell them which ribbon button to click. Do not retry |
| "auxi could not confirm your sign-in for Image to Slide. Update the auxi add-in, sign in to it again" | The panel in PowerPoint got no sign-in from the add-in: it is older, or its own sign-in lapsed and the sign-in window was closed | Ask them to sign in from the auxi ribbon, and to update the add-in if no sign-in window appeared, then try again (`darwin-screens.md`) |
| "auxi could not confirm your sign-in for Image to Slide. Disconnect and reconnect the auxi connector in Claude" (or "...so nothing was opened") | In a browser, the user has no stored Claude sign-in for Image to Slide | Ask them to disconnect and reconnect the auxi connector in Claude once, then try again |
| "Image to Slide is not available yet" | The conversion service is not set up for this deployment | Tell them it is coming. Do not retry |
| A Darwin screen is greyed out, or says the user has no seat | Their plan or seat does not include that screen | Do not retry. Tell them to ask their auxi administrator |
| "Add-in did not respond in time. Ensure PowerPoint with auxi is open." | The add-in was reached but did not answer, usually because PowerPoint is busy or showing a dialog | Ask them to look at PowerPoint for an open dialog or a frozen window, then try once more |
| "Not authorized." | The user is not signed in to auxi, or the ribbon has not loaded yet | Ask them to sign in from the auxi ribbon, then try again |
| "Feature not available" or "Feature not found" (and a hint) | The feature is not in this user's setup or licence | Do not retry. Tell them it is unavailable for them, or search for a different feature |
| "Unknown tool: ..." | Their add-in is older than the tool you called | Do not retry. Tell them this needs a newer add-in; use another route if there is one |
| "That feature sends, uploads or changes settings outside the open presentation" | The feature is one that is never run for the user | Tell them which button to click in the auxi ribbon |
| "Unknown feature. Call find_features and pass a ButtonId it returned." | The ButtonId was not from a search | Search first, and pass the id exactly as returned |
| "Slide N does not exist" | The slide number is past the end of the deck | Check the slide count with `query_objects` and use a real number |
| "Could not determine the active slide" | PowerPoint is not in Normal view | Ask the user to switch to Normal view |

## When to point the user to support or their IT team

Give the one fix in the table first. Send the user on only when it did not work, or when the table says so. Say it once, in plain words, and do not retry.

| Failure | Who to point to |
|---|---|
| The auxi add-in is not installed in PowerPoint, will not install, or is older than the tool ("Unknown tool") | Their IT team, who install and update the add-in |
| The auxi connector is missing from Claude, cannot be added, or the sign-in page will not open | Their IT team, who control which connectors are allowed and what the network lets through |
| "Not authorized." or a sign-in message that still appears after they signed in again | support@auxi.ai |
| "Add-in did not respond in time" that happens again after they closed any dialog and restarted PowerPoint | support@auxi.ai |
| A tool keeps failing with an error not listed here, or a change to the deck did not do what was asked | support@auxi.ai |

A greyed-out Darwin screen or a missing seat stays with their auxi administrator, as above. When you send someone to support, tell them to include what they asked for and what they saw, in their own words.

## When nothing seems to have happened

- A ribbon feature returned `success`, but the deck looks unchanged: the button was pressed, nothing more. Check with `query_objects`. If the feature opens a dialog, one may be waiting in PowerPoint; ask the user to look.
- A panel tool (`darwin_image_to_slide`, `brand_check`) reports the panel is ready: the user drives it from there. Do not call it again.
- A `darwin_*` Darwin screen answers `success=true` in PowerPoint: its screen is open in PowerPoint and the user works there. Do not call it again.
- A `darwin_*` Darwin screen other than Generate Slides answers `success=true` in a browser with an address and a note: nothing is open in the chat. The user continues from the button under your message, and you tell them that opening it in the chat is coming soon and that Image to Slide and Generate Slides already work there (`darwin-screens.md`). Do not call it again, and do not say a window is open.
- `darwin_generate_slides` in a browser answers `success=true` with `surface: "mcp-app"`: the Generate Slides panel is open in the chat, so tell them to continue there. If it answers `success=false` about their sign-in, they disconnect and reconnect the auxi connector in Claude once; if it says it is not available yet, say so and do not retry.
- A `darwin_*` tool answers `success=false`: nothing opened. Read its error to the user: their auxi licence does not include that screen, their add-in is too old or has not loaded its screens yet (a restart of PowerPoint loads them), PowerPoint is not open, or (for `darwin_image_to_slide` only) its service is not set up yet. Do not retry.
- A search found nothing: this is not a failure of the tool. Reword and search again (see `features.md`), then tell the user plainly if auxi has nothing for the request.

## What to tell the user

Say what happened and what to do in one or two sentences, without tool names or error text. For example: "I couldn't reach PowerPoint. Could you open your presentation with the auxi ribbon showing, and I'll try again?"

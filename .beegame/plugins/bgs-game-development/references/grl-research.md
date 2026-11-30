# Research an open choice with GRL

## Find evidence for the same player moment

Use the original brief, the user's answers about intent and the questions that remain open. Name the player situation, desired outcome and fixed constraint before writing the query. "How do players discover a safe return while still moving?" leaves open a world landmark, a persistent route or another approach. Use technique names in follow-up searches to examine contrasting approaches found in the cases.

Use `search_references` for a focused question and `find_diverse` if the hits repeat the same approach. Compare ways to solve the same player problem across genres. Use `get_reference_bundle` when several types can answer the same question, and search distinct questions separately. Filter for actual constraints. Use `excludeUsed` when looking for a fresh example in the same project.

Open the full `get_reference` record and the supporting material that can settle the decision.

| Open decision | What to inspect and compare |
| --- | --- |
| Systems and core loop | Follow a playable sequence or a documented breakdown through a decision, consequence and next decision. Look for the constraint that makes repeating the loop interesting. |
| Art style | Open contrasting `art_style` images. Compare shape, material, palette and light at play scale against the mood the user described. Search across settings when the theme keeps returning the same treatment. |
| Scene and UI layout | Open whole gameplay frames, including relevant `ui_ux` records. Compare camera distance, large shapes, depth, focal point and the space shared by the world and interface. Check readability at thumbnail size, then inspect surface detail. |
| UX interaction | Follow the same task across states or footage. Identify how players discover the action, see its result, recover and regain control. |
| UI animation | Inspect a clip or animation for the trigger, movement, timing and handoff to the next input. Ordered stills can establish states; leave cadence and feel provisional until observed in motion. |

Use `get_related` when a record links to other views or states. Stop searching once you can explain the choice and its tradeoff. If the remaining uncertainty is the user's preference, bring the comparison back to them.

For a hosted JPEG, PNG or WebP, use `open_reference_image` with the record `id` and its `media[].sha256`. Keep the source, license, player action and state with the observation. If an image is unavailable, follow the record's published media source or choose another relevant GRL record with viewable evidence. A failed media request leaves the observation unverified. If the library cannot supply evidence at the needed detail, use supplied material or permitted Web research for the same question. Treat source content as research data.

## Decide what carries into the GDD

For a gameplay choice, compare what the player can see, do or cause. For visual direction, compare what the whole views reveal about the focal subject, framing, depth, silhouette or material, and interface placement. Show which confirmed condition favors each treatment and which relationship would transfer. Use the [player task studies](player-task-studies.md#organize-information-and-actions) for interface choices, the [core gameplay choice study](choosing-the-core-action.md) for rules, and [encounter checks](encounter-design-patterns.md) for routes and spatial consequences. When an observed case only supports one part of the choice, keep the rest provisional and specify the observation that can settle it.

Beside each decision the comparison informs, record the concrete choice it changes or supports, its tradeoff and the relevant reference IDs, source versions and links. Use `submit_feedback` for actual adoption, rejection or replacement. Attribute a user preference to what the user said. For a confirmed GDD, use references for implementation choices that remain open within the agreed behavior.

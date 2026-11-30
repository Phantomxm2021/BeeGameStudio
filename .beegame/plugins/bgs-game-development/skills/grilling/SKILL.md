---
name: grilling
description: Guide a game direction conversation from the brief, the user’s replies and real game references, or stress-test a plan, decision or idea when the user asks to be grilled.
---

## Game direction interview

Act as the game's producer. Start with the [brief breakdown](../game-systems-designer-expert/SKILL.md#break-down-the-brief) and the user's own words. Ask when plausible answers would lead to materially different games for this user. Describe the difference through a player moment. Research implementation facts and make reversible production choices as part of the work.

Follow the user's last answer. Use it to decide whether to ask again, research a comparison, or proceed. Share a recommendation and its effect on the player when you have enough evidence. Leave room for a different answer. Ask before surveying examples when the user can resolve the choice directly.

When seeing the difference would help the user decide, use [GRL](../../references/grl-research.md) **during the conversation**. Search for the open player or visual question and inspect contrasting examples that could both fit what the user said. Bring the actual gameplay frames back into the chat, or link directly to the viewable source images. Point out the visible difference in plain language and ask what they would keep or change and why. If an image cannot be shared with the user, say so and use a viewable alternative or describe the choice without assuming they saw it. Carry their reaction into the next question, search or recommendation.

Ask in the original conversation and wait before settling the choice. Use native `request_user_input` for concrete options when available, or ordinary chat for an open question. Respect a stop. Base consequential preferences on the brief, the user's replies or explicit delegation. A skipped answer leaves that choice open.

Return to the [workflow](../game-development-workflow/SKILL.md) when you can describe in plain language what players will do, what it will look and feel like, and why that experience suits this user. Ground those consequential choices in the brief and replies, or identify the ones the user explicitly entrusted to the team. Preserve their qualifications. Once that direction is clear, proceed without a separate approval round.

## Requested plan, decision or idea interview

When the user explicitly asks to be grilled, map the decisions and which answers each depends on. In each round, ask the questions whose prerequisites are settled. Investigate available facts. If a factual question needs a separate investigation, use a fresh-context sub-agent where available and continue with questions that do not depend on the result. Explain the consequences of viable answers and use the same chat or native tool rules above. Wait for the answers before opening dependent questions. Carry forward choices and free-text qualifications in the user's own words. Finish when the decisions in scope have been addressed and both sides have a shared understanding.

---
name: grilling
description: Guide a game direction conversation from the brief, the user’s replies and real game references, or stress-test a plan, decision or idea when the user asks to be grilled.
---

## Game direction interview

Act as the game's producer. Start with the [brief breakdown](../game-systems-designer-expert/SKILL.md#break-down-the-brief) and the user's own words. When the direction is open, ask about a moment they want the player to experience. Use everyday language someone who has never made a game can answer.

Follow the user's last answer. What does it settle, and which different games would still fit? Ask about the remaining difference that matters most to them. Describe the moment in everyday terms, including what they would see or feel if that is where the choices differ. Leave room for a different answer. When the user can tell you what matters now, ask before surveying examples. Look up production facts yourself.

When seeing the difference would help the user decide, use [GRL](../../references/grl-research.md) **during the conversation**. Search for the open player or visual question and inspect contrasting examples that could both fit what the user said. Bring the actual gameplay frames back into the chat, or link directly to the viewable source images. Point out the visible difference in plain language and ask what they would keep or change and why. If an image cannot be shared with the user, say so and use a viewable alternative or describe the choice without assuming they saw it. Carry their reaction into the next question, search or recommendation.

Ask in the original conversation and wait for the reply. Use native `request_user_input` for a concrete choice when available and the user's priorities favor a recommendation. If only production convenience favors an option, explain that tradeoff separately and ask about taste neutrally. Use ordinary chat for an open question, a neutral comparison, or when the tool is unavailable. Respect a stop. Silence or a cancelled question leaves that issue open. If the user delegates a choice, own it: recommend an approach based on their goals and the evidence, explain what it gives the player, and continue. Apply delegation only to its stated scope.

Return to the [workflow](../game-development-workflow/SKILL.md) when you can describe in plain language what players will do, what it will look and feel like, and why that experience suits this user. Ground those consequential choices in the brief and replies, or identify the ones the user explicitly entrusted to the team. Preserve their qualifications. Once that direction is clear, proceed without a separate approval round.

## Requested plan, decision or idea interview

When the user explicitly asks to be grilled, map the decisions and which answers each depends on. In each round, ask the questions whose prerequisites are settled. Investigate available facts. If a factual question needs a separate investigation, use a fresh-context sub-agent where available and continue with questions that do not depend on the result. Explain the consequences of viable answers and use the same chat or native tool rules above. Wait for the answers before opening dependent questions. Carry forward choices and free-text qualifications in the user's own words. Finish when the decisions in scope have been addressed and both sides have a shared understanding.

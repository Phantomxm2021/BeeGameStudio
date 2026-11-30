# Choosing what a repeated action is for

In Mini Metro, drawing a line can serve two very different intentions. In normal play, new stations appear and passenger demand grows. Assigning scarce trains to one line leaves less capacity elsewhere, and an overloaded network can end the run. Creative mode gives the player control of station placement and demand, unlocks the lines and supplies unlimited locomotives. A player can redraw a network simply to see their own arrangement run. [Dinosaur Polo Club’s game description](https://dinopoloclub.com/games/mini-metro/) · [Normal play and crowding](https://store.steampowered.com/app/287980/Mini_Metro/) · [Developer’s Creative mode notes](https://dinopoloclub.com/2018/11/20/1254/)

## Decide what survives the first build

Consider a brief for a ferry game. The following are possible project decisions derived from that contrast.

| If the player wants to… | A decision that belongs in the GDD | What to build and try |
| --- | --- | --- |
| Rescue a service during rush hour | Two docks need the same spare boat. The player can see both queues, choose which dock to serve and live with the delay at the other. | Give both docks real arrivals and departures. Move the one available boat during play. If both queues improve equally whatever the assignment, the supposed tradeoff has disappeared. |
| Lay out a harbor of their own | The player places a dock, draws a service, watches the crossing and can move the dock and try again. The ability to revise the layout carries the experience. | Connect placement and route editing to the running ferry. Move a dock after the first crossing and check that the next trip serves the new layout. A forced loss during editing would interrupt the promised activity. |

If the request only says “a ferry game,” both readings remain plausible. For a delegated choice, pick the one best supported by the request or existing project and keep its rationale beside the playable passage. A request to reproduce a home harbor favors editing. A request about choosing whom to leave waiting favors scarcity. Either question can be explored in one passage without building a mode selector.

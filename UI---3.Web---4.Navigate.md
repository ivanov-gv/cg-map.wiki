# Navigate

As someone ready to travel, I want to see my live position against the selected route and understand my progress, so
I can follow the path, recognize when I need to recover, and reach the intended destination.

**Not designed yet.** See the placeholder
at [Penpot](https://design.penpot.app/?screen=workspace&team-id=110d30a4-9d92-80de-8008-f42c17065a4c&file-id=7b7d55f9-965b-8000-8008-f754733b081b&page-id=189df1a5-e745-8045-8008-f7650a252374).
The requirements below come from the repo, where this journey is called "Travel": `docs/ui-ux/user-stories/travel.md`.

# What the person must be able to do

- Start following the route on purpose, with the mode, destination and known limitations kept from Plan.
- See their position updated from the device, with honest accuracy, age and "unavailable" states.
- Keep the position and the route visible together. Look around the map, then return to following without losing the
  trip.
- See the current part of the route, what is left and the next action, without made-up precision.
- Tell uncertainty apart from really leaving the route, then go back to Plan or ask for a new route on purpose.
- Lost GPS, lost connection or an interrupted app has a visible effect. Old data never pretends movement is still being
  tracked.
- Recognise arrival, confirm it or stop early.

Tracking means live position in the current session only: nothing is recorded, saved, uploaded or shared. Voice
guidance, background navigation and automatic rerouting are not part of this first version.

# Devices

Desktop, Mobile and Flip: to be designed.

# Understand

As someone looking at the map, I want to click an object or point and inspect its available details, so I can
understand what I saw and how it relates to its surroundings.

See the design
at [Penpot](https://design.penpot.app/?screen=workspace&team-id=110d30a4-9d92-80de-8008-f42c17065a4c&file-id=7b7d55f9-965b-8000-8008-f754733b081b&page-id=189df1a5-e745-8045-8008-f7650a208d35).
Components are described in [UI 1.General 1.Components](UI---1.General---1.Components).

# Common rules

- One click or tap opens the details directly. No preview, no "More details" step.
- What is tapped is what is visible: a marker selects the place, a bare building outline selects the building.
- Pan, pinch and double-tap zoom never select anything.
- The picked object is highlighted in red. Picking another object replaces the highlight; highlights never pile up.
- × (or Escape) clears the highlight and keeps everything else as it was: search, category, their result highlights,
  planned route.

# 1. Picked a POI

- The place gets a red ring.
- The card shows: name and category, the address and the building it is in, coordinates, opening hours, contacts and
  website, the source with its date.

## Mobile

Shown in Full. Pulled out to Fullscreen, swipe down closes it. No Peek here.

# 2. Picked an object

The person taps a map object, here a building, and sees its outline, addresses, entrances and the places inside.

- A tap on a bare building outline selects the building, not a place inside it.
- Recorded entrances are marked on the outline, numbered according to their addresses.
- Other objects (road, bridge, park, water, stop, a bare point, transport stops, etc.) use the same card, with details that fit them.

# 3. Search result → place card

The person chooses a search result and gets the same details as a map selection, with the results kept.
Search itself is described in [UI 2.Web 1.Discover](UI---3.Web---1.Discover).

- A result opens the same card as tapping that place on the map.
- The chosen result is highlighted on the map and in the list.
- The list keeps its order, so another result is one action away.
- Closing the card keeps the query, the category and the results.

## Desktop

- The Search panel stays open with the chosen row highlighted. The card opens beside it.
- × closes the card and returns focus to the row.

## Mobile

```
┌───────────────────────────┐   ┌───────────────────────────┐   ┌───────────====────────────┐
│ = │ ⌕ kafa                │   │ = │ ⌕ kafa                │   │ * PLACE NAME *            │
├───────────────────────────┤   ├───────────────────────────┤   │                           │
│ *results bubble*          │   │ All - kafa  Show results ⌄│   │ *details*                 │
│                           │   ├───────────────────────────┤   │                           │
├───────────────────────────┤   │           *map*           │   │                           │
│        *map*              │   ├───────────====────────────┤   │                           │
├──────────====─────────────┤   │ * PLACE NAME *            │   │                           │
│ * PLACE NAME * (Peek)     │   │ *details*                 │   │                           │
└───────────────────────────┘   └───────────────────────────┘   └───────────────────────────┘
         Peek                         Full + Results Strip                Fullscreen
```

- A tap on a result keeps the Search Bubble and shows the card in Peek. A second tap on the same result opens its card
  into Full, like a pull-up: the bubble shrinks to the Results Strip. A tap on another result shows that one in Peek.
- Pull up: the card goes Full and the bubble shrinks to the Results Strip. A tap on the strip brings the list back.
- Pull up again: Fullscreen, hiding search and map.
- Swipe down steps back the same way; from Peek it closes the card.

## Flip

- Not a separate flow: search lives in the dock (see Flow 4).

# 4. Dock open → place card

The person picks a place from the open dock and reads its details.

- Works the same for nearby places and for search results in the dock.
- The chosen row is highlighted; × closes the card and keeps the list.
- A click on any map object swaps the card to that object.

## Desktop

The dock and its list stay open. The card opens beside the dock.

## Mobile

The full-screen dock switches to the compact view: the Search Bubble with the same category and query, and the card in
Peek. From here it behaves like Flow 3. The menu button brings back the same dock, with the query and category kept.

## Flip

Choosing a place closes the dock, shows the card in Peek and turns Icon Button into ×. × brings back dock with the query
and list unchanged.

A tap on the Peek card opens it in Fullscreen. × when Fullscreen brings back to the Peek. 
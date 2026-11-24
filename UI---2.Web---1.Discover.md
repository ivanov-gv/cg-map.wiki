# Discover

Intention: As someone opening the map, I want to see my surroundings and position immediately, so I can discover where I
am, what is around me, and which ways lead through the area.

See the design
at [Penpot](https://design.penpot.app/?screen=workspace&team-id=110d30a4-9d92-80de-8008-f42c17065a4c&file-id=7b7d55f9-965b-8000-8008-f754733b081b&page-id=189df1a5-e745-8045-8008-f7651b68ec21).
Components are described in [UI 1.General 1.Components](UI---1.General---1.Components).

# 1. Opening view

Components:

- Map (see [UI 3.Core](UI---3.Core).)
- Search Bar
- Locate Button
- Scale Bar

## Desktop

```
┌─────┬──────────────────────┐
│  =  │ ⌕  Search places...  │
└─────┴──────────────────────┘
(All) (Category 1) (Category 2) ...


                  *map*

                                         ┌───┐
 100m                                    │ ⌽ │
└─────┘                                  └───┘
```

## Mobile

```
┌─────┬──────────────────────────┐
│  =  │ ⌕  Search places...      │
└─────┴──────────────────────────┘


             *map*

                           ┌───┐
 100m                      │ ⌽ │
└─────┘                    └───┘
```

No categories on the main screen: they appear in search and in the dock. No other controls: keep one large free map
area.

## Flip

```
┌───┐
│ ☰ │
└───┘
        *map*
               ┌───┐
 100m          │ ⌽ │
└────┘         └───┘
```

Icon Button with no search field, no categories. The Icon Button has three states, one per screen: ☰ Menu (opens the
dock) → ◇ Modes (dock open, opens the modes
menu) → × Close (back to the map).

# 2. Open the dock

The person opens the menu to reach categories, nearby places, map modes and offline download.

- The menu button opens the [Left Dock](UI---1.General---1.Components#left-dock).
- The Search Bar doesn't move: it becomes part of the dock. Query, category and focus survive opening and closing.

## Desktop

The floating categories row turns into the dock's own row seamlessly, saving the scroll state and active category.

## Mobile

While the keyboard is open, the bottom options hide to give the results room.

## Flip

The flow has three steps: the results list, the modes panel and closing. A user presses Icon Button and here goes the first one.

1. Results list. Shows search results only. If there are none, it shows "No results". It never shows map modes, the download button or the licence line. Icon Button turned into ◇ Modes state.
2. Modes panel - the second one. It replaces the list and shows the map modes, the download button and the licence line, all visible without scrolling. Icon Button turned into × Close.
3. Closing. × Close returns to the map and resets Icon Button to its default state.

# 3. Search places

The person searches for a place or browses a category without losing the map.

Choosing a result opens its place card (see [UI 2.Web 2.Understand](UI---2.Web---2.Understand)). The map moves only if
the chosen place is outside the focus zone: the inner 75% of the map area that no panel covers. If zoomed out too far,
it also zooms in. The result list keeps its order while a place card is open.

Every result visible in the current map view is highlighted. This holds at every zoom: a matching place is drawn and ringed even where the map would hide places at that zoom. Results outside the view are not drawn, and the camera
doesn't move to show them. Results are listed nearest first. 

A query never hides places. Every place stays on the map, and the query only highlights its results. Only a category (other than All) filters the places on the map. Closing the list (×, Back, a map tap) with the query kept in the bar leaves the places and the highlights as they are.

When any of the Category (other than All) is used or Search has a non-empty query, Highlights stay. They clear only when the query is empty and the category is All.

- Place: a ring around its marker.
- Entrance with its own address: an arrow to the entrance.
- Building: its whole outline and arrows to its entrances.
- Street, or any linear object: its line.
- Municipality, city, park, or any area: itt outline .

For example:
1. The building is a result, nothing inside is - Outline only
2. Both a building and places inside of it are results - outline on the building and a ring on each matching place.
3. Place only - ring only. The building keeps its normal look.

Search highlights are green. A picked object is red: choosing a result turns its highlight into the red selection.
The row icon shows the kind of result: place, building, address, street, etc.

## Desktop

- A Search panel opens under the Search Bar, joined to it as one card.
- With the dock open, search stays in the dock.

## Mobile

- A Search Bubble opens under the header, down to the middle of the visible screen.
- The map stays live under it, with visible results highlighted.
- Choosing a result keeps the results and shows the place card in Peek.

## Flip

- Search lives in the dock: open it with ☰. The results replace the nearby list.

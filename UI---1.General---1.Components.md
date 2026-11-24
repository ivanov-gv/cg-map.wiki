# Components

A list of components used in the apps. See the design
at [Penpot](https://design.penpot.app/?screen=workspace&team-id=110d30a4-9d92-80de-8008-f42c17065a4c&file-id=7b7d55f9-965b-8000-8008-f754733b081b&page-id=eab15485-9478-80fe-8008-f7544a91e419).

# Controls

## Scale Bar

```
   100m
└─────────────┘
 OpenStreetMap
```

A standard scale bar with an 'OpenStreetMap' license required line right under the scale bar, with the same background
as the bar, consistent font and color. Height is half the height of the scale bar. It is part of the map and stays in
the bottom-left corner on every screen and never moves. Any components may cover it.

## Icon Button

```
┌─────┐ 
│  =  │
└─────┘
```

A button that can appear as Menu (☰) / Modes (◇) / Close (×), and more, if the design requires.

## Locate Button

```
┌─────┐ 
│  ⌽  │
└─────┘
```

Used to show the location service status, and to turn on location following. Shows the location state by its icon. A tap
starts following, a second tap stops it or any camera move by the user

# Search parts

## Category chip

```
┌───────┐
│ Shops │
└───────┘
```

## Active category chip

```
┌─────────┐
│ Shops × │
└─────────┘
```

A green chip with the active category and ×. × returns to All and keeps the query; a tap on the chip opens the search
with that category. Never shown for All.

When search and the dock are closed, the map alone does not say why other places are gone, so the active category stays
visible.

## Search Bar

One bar with the Icon Button.

States:

- Empty - placeholder only. The map has no search open.
- Open - placeholder and a × on the right. Results are shown with no query. × closes the results and the place card, and
  returns to the map.
- Filled - the query and a × on the right. × clears the query and keeps the results open (the bar becomes Open).

```
┌─────┬─────────────────────────────────┐
│  =  │ ⌕  Search places...             │   Empty
└─────┴─────────────────────────────────┘
┌─────┬─────────────────────────────────┐
│  =  │ ⌕  Search places...          ×  │   Open
└─────┴─────────────────────────────────┘
┌─────┬─────────────────────────────────┐
│  =  │ ⌕  kafa                      ×  │   Filled
└─────┴─────────────────────────────────┘
```

### Desktop

```
┌─────┬─────────────────────────────────────────┐
│  =  │ ⌕  Search places...                     │
└─────┴─────────────────────────────────────────┘
(All) (Category 1) (Category 2) (Category 3) (Ca) ... *scrollable*
```

- Icon Button
- Search field
- Row of categories to filter results

### Mobile

```
┌─────┬─────────────────────────────────┐
│  =  │ ()  Search places...            │
└─────┴─────────────────────────────────┘
```

- Icon Button
- Search field

### Flip

Default state:

```
┌─────┐
│  =  │
└─────┘
```

- Icon Button

If Category and/or Search query is used:

```
┌─────┐ ┌──────────┐ ┌────────────┐
│  =  │ │See & do ×│ │“Museum”   ×│
└─────┘ └──────────┘ └────────────┘
```

- Active Category chip next to Icon Button - if a Category is used
- Query chip - is Search query is not empty

The query chip looks like a category chip, shows the query in quotes and is cut with an ellipsis. Each × clears only its
own filter; a tap on a chip opens the dock. Both hide while the dock or a card is open.

## Search panels

```
┌────────────────────────────────────────┐
│(All)(Category 1)(Category 2)(Category..│ *scrollable*
├────────────────────────────────────────┤
│                                        │
│  Search result 1                       │
│  ───────────────────────────────────   │
│  Search result 2                       │
│  ───────────────────────────────────   │
│  Search result 3                       │
│  ───────────────────────────────────   │
│  Search result 4                       │
│  ───────────────────────────────────   │
│  Search result 5                       │
│                                        │
│             ↕ *Scrollable*             │
│                                        │
└────────────────────────────────────────┘
```

### Desktop

Joined under the desktop search bar as one card, running to the bottom of the screen.

### Mobile

#### Search Bubble

Fills down to the middle of the visible screen

#### Results Strip

```
┌─────────────────────────────────────────────────────┐
│ *Picked Category* - *Search query*   Show results ⌄ │
└─────────────────────────────────────────────────────┘
```

What the bubble shrinks to when a place card is pulled up.

# Place

## Place card

Peek:

```
┌────────────────────====─────────────────────┐
│  *place type*                               │
│     * PLACE NAME *                          │
└─────────────────────────────────────────────┘
```

Pulled out:

```
┌────────────────────====─────────────────────┐
│  *place type*                               │
│     * PLACE NAME *                          │
│  *buttons for navigation to/from the place* │
│                                             │
│  *other info*                               │

...

└─────────────────────────────────────────────┘
```

### Desktop

```
┌─────────────────────────────────────────────────────────────────┐
│                                                                 │
│                        *map*                                    │
│                                                                 │
├──────────────────────┬────────────────────┬─────────────────────┤
│ *type*               │ *location*         │ *opening hours*  (x)│
│ * NAME *             │ *contacts*         │ *nearby places*     │
│ (From) (To)          │                    │                     │
└──────────────────────┴────────────────────┴─────────────────────┘
```

Along the bottom of the screen, centred in the map area. Screen-wide when the Left Dock is closed. If the Search panel's
results are covering a card - then they must end right above the card, without covering it; otherwise the results use the
whole height. Has a visible (x) button that closes it.

### Mobile

Screen-wide. Pulled out from Peek -> Full -> Fullscreen: the card follows the finger through every step, and a flick
moves one step. Swipe down steps back and closes.

Peek and Full do not scroll, a pull on them moves the card. Only Fullscreen scrolls its content, and a pull down starts
there once the content is at the top. Fullscreen -> Full slides back down from the top. No visible close button, keep
one for screen readers.

### Flip

Peek shows the header only, so the picked object stays in view. A tap opens Fullscreen, and the Icon Button turns into × and steps back on tap (Buttons first approach). Pulls are a second way to do the same: pull up opens Fullscreen, pull down steps back (Fullscreen -> Peek -> closed). A handle shows the card can be pulled.

# Dock

## Left Dock

```
┌─────┬────────────────────────────────────┐
│  =  │ ⌕  Search places...                │
├─────┴────────────────────────────────────┤
│(All)(Category 1)(Category 2)(Category... │ *scrollable*
├──────────────────────────────────────────┤
│                                          │
│  Search result 1                         │
│  ───────────────────────────────────     │
│  Search result 2                         │
│  ───────────────────────────────────     │
│  Search result 3                         │
│  ───────────────────────────────────     │
│  Search result 4                         │
│  ───────────────────────────────────     │
│  Search result 5                         │
│                                          │
│             ↕ *scrollable*               │
│                                          │
├──────────────────────────────────────────┤
│  ┌────────────────┐   ┌───────────────┐  │
│  │   Satellite    │   │   Transport   │  │
│  └────────────────┘   └───────────────┘  │
│  ┌────────────────────────────────────┐  │
│  │       Download for offline use     │  │
│  └────────────────────────────────────┘  │
│*app version and licence info in one line*│
└──────────────────────────────────────────┘
```

- Search bar
- A list of places
    - The closest ones to the current area of the map. Distance shown only from the current GPS location, if available.
    - ... filtered by the chosen category, if clicked
    - ... filtered by the search query, if searched
- Layer picker
- 'Download for offline use' button
- One line at the bottom with license attributions
- Tapping the active category again shows all places and keeps the query
- Map modes (Satellite, Transport) show their on/off state and start off.
- Download for offline use shows real states: progress, cancel, saved, unavailable, error.

### Desktop

Full height, map visible beside it

### Mobile

Fullscreen

### Flip

Fullscreen with the full search field. Footer with buttons and the license line replaces the search list on an Icon
Button click.

First:

```
┌─────┬────────────────────────────────────┐
│  *  │ ⌕  Search places...                │
├─────┴────────────────────────────────────┤
│(All)(Category 1)(Category 2)(Category... │ *scrollable*
├──────────────────────────────────────────┤
│  Search result 1                         │
│  ───────────────────────────────────     │
│  Search result 2                         │
│  ───────────────────────────────────     │
│  Search result 3                         │
│  ───────────────────────────────────     │
│             ↕ *scrollable*               │
└──────────────────────────────────────────┘
```

On an Icon Button click:

```
┌─────┬────────────────────────────────────┐
│  x  │ ⌕  Search places...                │
├─────┴────────────────────────────────────┤
│(All)(Category 1)(Category 2)(Category... │ *scrollable*
├──────────────────────────────────────────┤
│  ┌────────────────┐   ┌───────────────┐  │
│  │   Satellite    │   │   Transport   │  │
│  └────────────────┘   └───────────────┘  │
│  ┌────────────────────────────────────┐  │
│  │       Download for offline use     │  │
│  └────────────────────────────────────┘  │
│*app version and licence info in one line*│
└──────────────────────────────────────────┘
```

Click on x closes Left Dock.

# Map Landmarks

Symbols of the city, shown larger than an ordinary POI. Each has its own drawing, close to how the object really looks,
placed on the object. Mostly transparent: light fills and thin outlines, with no
circle, badge or background behind the icon. Other places and street labels give way to landmarks when they overlap.

See the Penpot design.

Special landmarks:

- Millennium bridge
- Hotel Podgorica

# Map Primitives

See the Penpot design.

- Building
- POI marker
- Entrance
- Street · major
- Footpath - small, drawn quietly: a dotted line, not dashes
- Steps
- Bridge: deck over the canyon and water, dark deck edges
- Park
- Water
- Meadow (area of interest)
- Contour line (isoline) with its height label on the line.
- Summit: dark triangle with name and height.

Each has 3 states:

- Default
- Highlighted - when picked on Web app
- Editable - when becomes editable in Editor

## Footpaths

```
· · · · · · · · · ·
```

## Canyons and Cliffs

A band on each bank, from the water up to the canyon rim, filled with one smooth gradient: darkest at the water,
lightest at the rim. The rim is a thin line, almost the colour of the upper wall: it reads as an edge, not a border. The
band is as wide as the canyon is deep. Where a bank is flat, it tapers to nothing.

## Contour lines

Thin and light. Every line has its height written on it with the number only. The line and its height are one unit,
never apart. The digits follow the line, top facing uphill, with a small gap cut in the line under them. 





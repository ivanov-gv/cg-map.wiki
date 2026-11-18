# Devices to support

- Desktop
- Mobile
- Flip - a small cover screen of a flip phone, e.g. Samsung Flip series.

# Components

[![Flip — main screen](images/flip-main.png)](https://www.figma.com/design/0miE9bYCUHcmoBFDfbK5r2?node-id=1-96)

## Map

A map containing all elements required by the Discovery user journey (see [[Web app]]).

```
   100m
└─────────┴───
 OpenStreetMap
```

Has:
- a standard scale bar in the bottom-left corner
- an 'OpenStreetMap' line right under the scale bar, with the same background as the bar, consistent font and color. Height is half the height of the scale bar. 

Shown on all device types, fills the screen entirely. 

## Search bar and left dock menu button

A hamburger menu button for opening the left doc, followed by a horizontal search bar. Located in the top-left corner of the screen. The search bar has a hint 'Search places...' with a magnifying glass icon. Under the bar there is a row of floating buttons for filtering by category.

With no search result:

```
┌─────┬─────────────────────────────────────────┐
│  =  │ ⌕  Search places...                     │
└─────┴─────────────────────────────────────────┘
(Category 1) (Category 2) (Category 3) (Cate) ... *scrollable*
```

With a search results:

```
┌─────┬──────────────────────────────────┐
│  =  │ ⌕  *Search query*           ( x )│
├─────┴──────────────────────────────────┤
│(Category 1)(Category 2)(Category 1)(C..│ *scrollable*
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

Shown as explained. 

### Mobile

```
┌─────┬─────────────────────────────────┐
│  =  │ ()  Search places...            │
└─────┴─────────────────────────────────┘
```

The row of button is hidden for saving space. The bar spans the full width of the screen.

### Flip

```
┌───┐
│ = │
└───┘
```

Shown only as the button for saving space.

## GPS position button

Bottom-right corner. On a click moves the map to the current GPS location and activates following the location, until clicked again or the map movement. 

Has:
- GPS location icon
- Location-following status shown by its color
- GPS availability status shown by its icon 

Does not have:
- Zoom buttons

Shown on every device type. Part of the Discovery user journey - must be visible on the main screen, but can be hidden behind other elements of other user journeys.

## Left dock

Shows additional functionality, hidden to save space on the main screen.

```
┌─────┬──────────────────────────────────┐
│  =  │ ⌕  Search places...              │
├─────┴──────────────────────────────────┤
│(Category 1)(Category 2)(Category 1)(C..│ *scrollable*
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
│             ↕ *scrollable*             │
│                                        │
├────────────────────────────────────────┤
│  ┌────────────────┐ ┌───────────────┐  │
│  │   Satellite    │ │   Transport   │  │
│  └────────────────┘ └───────────────┘  │
│  ┌──────────────────────────────────┐  │
│  │      Download for offline use    │  │
│  └──────────────────────────────────┘  │
│  *licence info in one line*            │
└────────────────────────────────────────┘
```

Has:
- Search bar (see 'Search bar and left dock menu button')
- A list of places 
  - The closest ones to the current area of the map 
  - ... filtered by the chosen category, if clicked
  - ... filtered by the search query, if searched 
- Layer picker
- 'Download for offline use' button
- One line at the bottom with license attributions

### On Mobile

Fills the whole screen. 

### Flip

Fills the whole screen. Footer is minimized to save space, but can be opened up. 

When minimized, there is a room for at least 3 search results. 

```
┌─────┬──────────────────────────────────┐
│  =  │ ⌕  Search places...              │
├─────┴──────────────────────────────────┤
│(Category 1)(Category 2)(Category 1)(C..│ *scrollable*
├────────────────────────────────────────┤
│                                        │
│  Search result 1                       │
│  ───────────────────────────────────   │
│  Search result 2                       │
│  ───────────────────────────────────   │
│  Search result 3                       │
│  ───────────────────────────────────   │
│             ↕ *scrollable*             │
├────────────────────────────────────────┤
│                    ─                   │ *footer minimized*
└────────────────────────────────────────┘
```

When opened, no scroll needed to see its whole content.

```
┌─────┬──────────────────────────────────┐
│  =  │ ⌕  Search places...              │
├─────┴──────────────────────────────────┤
├────────────────────────────────────────┤
│                    ─                   │ *footer opened*
│  ┌────────────────┐ ┌───────────────┐  │
│  │   Satellite    │ │   Transport   │  │
│  └────────────────┘ └───────────────┘  │
│  ┌──────────────────────────────────┐  │
│  │      Download for offline use    │  │
│  └──────────────────────────────────┘  │
│  *licence info in one line*            │
└────────────────────────────────────────┘
```

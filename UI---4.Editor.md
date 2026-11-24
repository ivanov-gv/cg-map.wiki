# Editor

As a map editor, I want to fix what I see in the field and finish it at my desk, so the map stays true to the city.

See the design
at [Penpot](https://design.penpot.app/?screen=workspace&team-id=110d30a4-9d92-80de-8008-f42c17065a4c&file-id=7b7d55f9-965b-8000-8008-f754733b081b&page-id=189df1a5-e745-8045-8008-f7765fdd51ca).

Desktop and Mobile only, no Flip. Desktop does everything. Mobile is for the field: quick fixes, sketches and notes;
precise work is finished at the desk.

Everything that is on the map is editable. Read-only data is a gap in the data, not a state in the UI.

# Workspace

## Desktop

```
┌─────────────────────────────┐                             ┌──────────────────┐
│ ◈ Layers   Tools   Changes  │                             │ □ Buildings    ⌄ │
└─────────────────────────────┘                             └──────────────────┘
┌──────────────┐                                            ┌──────────────────┐
│ Layers       │                                            │ *kind*           │
│ *panel*      │              *map*                         │ * OBJECT NAME *  │
│              │                                            │ *inspector*      │
│              │                                            │                  │
│              │                                            ├──────────────────┤
│              │                                            │ (Cancel) (Apply) │
└──────────────┘                                            └──────────────────┘
```

- Toolbar top-left: Layers, Tools, Changes. Each opens a panel on the left.
- Current layer top-right ("Browse" when none).
- The picked object opens the inspector on the right, with Cancel / Apply pinned at the bottom.

## Mobile

```
┌───────────────────────────┐
│             □ Buildings ⌄ │
│                           │
│          *map*            │
├───────────────────────────┤
│ *bottom sheet*            │
│ (Cancel) (Apply)          │
├───────────────────────────┤
│ Layers   Tools   Changes  │
└───────────────────────────┘
```

- Current layer top-right. Layers, Tools and Changes in the bottom bar.
- Panels and inspectors are bottom sheets, one at a time. The picked object stays visible above the sheet.

# Layers

Exactly one layer is active. The others stay visible as context. Changing layers keeps the map position and zoom.

- Map: Buildings and Entrances · Addresses · Places & points · Roads & paths · Parks & green · Water · Relief ·
  Settlements & borders
- Transport: Stops · Routes
- View: Satellite (to finish field sketches)

# Object states

On top of the map primitive states (see [UI 1.General 1.Components](UI---1.General---1.Components#Map-Primitives)):

- Editable: every object of the active layer, green outline.
- Highlighted: the picked object, red.
- Applied: a local change not exported yet, amber.
- Sketch: drawn in the field, dashed purple.
- To delete: red dashed outline with a cross.
- Missing data: e.g. a building without a house number, dashed amber.

# Common rules

- Nothing is recorded until Apply. Cancel drops the edit.
- After Apply the map shows the result at once, Changes counts it, a toast offers Undo.
- Changes travel as files: exported from one device, imported on another.
- Move, Edit corners / points and Draw are modes. While in a mode, the inspector shrinks to one control with Done,
  and the original shape stays as a thin dashed ghost until Apply.
- Drawing shows a hint bar: what to do, Undo, Cancel. The first corner closes a shape.
- On mobile, drawing uses a fixed cross in the centre: move the map under it, then Add corner / Add point. The finger
  never covers the point.
- Removing: on desktop, a confirmation dialog. On mobile, Mark for deletion; the desk confirms it.
- Attributes come from the layer rules: no free-form attributes. A note can be left on anything.

# 1. Pick a layer

- Layers lists all layers with a short "what is in it" line.
- Choosing a layer gives every object in it the Editable state.

# 2. Buildings · shape and attributes

- Tapping a building opens its inspector: entrances, address, levels, material, year built, energy class, entrances,
  places
  inside, source and notes.
- Move and Edit corners: drag a corner, add one on a side, remove one.
- Mobile: drags are relative, so a corner never jumps under the finger.

# 3. Buildings · draw and remove

- Draw: corners one by one, with the side length, area and a right-angle guide shown live.
- A new building opens its inspector at once and is marked NEW until Apply. With no address, it offers Add address.
- Remove: asks what happens to the places inside (move them to another building, or delete them too). The address
  goes with the building.

# 4. Buildings · entrances and places inside

- Add entrance: tap the outline where the door is. It snaps to the outline and gets the next number.
- Entrance fields: address, type, level, what it opens onto, step-free.
- Add place: name, type, then the fields of that type, opening hours, contacts, floor.

# 5. Addresses

- An address is a house number + a street, and belongs to exactly one building or entrance.
- The street is picked from the Roads layer, never typed. Mobile lists the nearest streets first.
- "bb", "?", "na" and similar are not house numbers. The building gets "Building has no number" instead.
- Display number: optional, shown on the map instead of the house number.
- Fill the gaps: a filter shows only buildings without a number. Save and next jumps to the nearest next one.

# 6. Places and points

- A place sits inside a building (shop, café, office). A point stands on its own (monument, viewpoint, gate).
- Fields: name, name in English, category, kind, from which zoom it shows (sights can be landmarks), address,
  contacts, opening hours.
- Opening hours: presets (every day, weekdays + weekend, 24/7, closed), day groups, breaks, public holidays. Stored in
  the OpenStreetMap format.
- Add: drop the pin. Move: drag; the target building is highlighted and named.

# 7. Roads and paths

- All road kinds, grouped: streets, links (ramps), walking and cycling. Each kind is shown with its own map style.
- Draw: a click on another road joins it there. Reshape: add, move and remove points; split a road; join two roads.
- Fields: name, kind, who may use it (cars, pedestrians, bicycles), speed limit, parking.
- Road graph (desktop): direction, a level at each end (roads join only on the same level), junction turns, U-turn,
  traffic light. A road link is about 200–500 m long.
- Mobile: kind, name, points, delete, and a new path walked with the fixed cross.

# 8. Parks and green areas

- Types: park, meadow, garden, woods, sports ground, cemetery.
- Move, Edit corners, Cut a hole (for a building or a plaza inside a park). Draw a new area.
- The inspector shows the area and how much a change adds or removes.
- Paths inside a park belong to Roads & paths and don't move with the outline.

# 9. Water

- Water areas: lake, river area, reservoir, pond. Islands are holes.
- Rivers as lines: river, stream, canal, ditch. Arrows point downstream; Reverse flow turns them. Where a river
  touches another river or a water area, the join is kept when either moves.
- The coastline: the sea is everything beyond it. Move the line and the sea follows.

# 10. Relief

- Contour lines: height and shape. Lines never cross: a dragged point stops at the next line.
- Summits: name, height. A summit must be higher than the contours around it.
- The ridge: the line over the summit that splits the sunlit side from the shaded side (see [UI 3.Core](UI---3.Core)).
  Moving it recolours both sides.
- Mobile: summit and contour fields; "Use my height" only where the map has none, since phone height is ±10 m.

# 11. Settlements and borders

- Towns: name, name in English, rank (capital, city, town, village), from which zoom it shows, position.
- Municipality borders are shared: moving one changes both sides at once, so there are never gaps or overlaps.
- The country border meets the sea at the coastline. Neighbour countries are context: only their names are edited.
- Mobile: towns only. Borders need a big screen.

# 12. Stops

- Fields: name, name in English, stop ID (from the transport import), side of the road, the lines that stop here.
- Add: on a road; the stop snaps to the side clicked. Move: along the road.
- Mobile: check a stop, move it, add one where the sign is.

# 13. Routes

- A line: number, name, network (bus, intercity), colour, and stops in order for each direction.
- Reorder stops by dragging. A turn point (not a stop) forces the route along a street.
- Copy from the other direction gives a reversed stop list to start from.
- New line: click stops in order on the map.
- Mobile: view only, with "Leave a note for the desk".

# 14. Sketch now, finish at the desk

- In the field: a rough outline with "what is it" and a note, a note on any object, or Mark for deletion.
- At the desk: field items arrive in Changes under "From the field". Each opens over satellite imagery; the final
  object is drawn over the sketch and applied with "Apply and resolve".

# Data

- Every object has a stable ID: the OpenStreetMap ID where it comes from OSM, a local ID for objects added in the
  editor. Every object has a stable ID, so any object can be added or deleted, not only places and roads. Example: Park
  Gorica
  is drawn as one new park around the separate woods pieces OpenStreetMap has there; the woods stay inside it and keep
  matching later OpenStreetMap refreshes.
- Buildings carry levels, material, year built, entrances and the places inside.
- Roads carry the graph: end nodes and levels, traffic lights, turn restrictions, access and speed.
- Towns and municipality borders are in the data; borders are shared edges, stored once.
- Stops know their lines and side of the road; routes have ordered stops for each direction.
- Not in the data yet: sketches and field notes (they are editor changes, not source data), energy class, display
  numbers.
- Keep compatible with OSM for future imports from it. Changes from the Editor have priority, no merge from OSM
  overrides them.

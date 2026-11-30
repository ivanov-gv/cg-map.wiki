# Core

How the map itself looks: the basemap style shared by the Web app and the Editor.

See the design
at [Penpot](https://design.penpot.app/?screen=workspace&team-id=110d30a4-9d92-80de-8008-f42c17065a4c&file-id=7b7d55f9-965b-8000-8008-f754733b081b&page-id=189df1a5-e745-8045-8008-f776526ce701):
two drafts, "Podgorica centre — canyon" and "Park Gorica" with its legend. Exact colours and sizes are there.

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
- Bridge: deck over the canyon and water
- Park
- Water
- Meadow (area of interest)
- Contour line (isoline) with its height label on the line.
- Summit: dark triangle with name and height.

## Footpaths

```
· · · · · · · · · ·
```

## Contour lines

Thin and light. Every line has its height written on it with the number only. The line and its height are one unit,
never apart. The digits follow the line, top facing uphill, with a small gap cut in the line under them.

# Canyons and Cliffs

A band on each bank, from the water up to the canyon rim, filled with one smooth gradient: darkest at the water,
lightest at the rim. The rim is a thin line, almost the colour of the upper wall: it reads as an edge, not a border. The
band has 2 parameters: width (for band's width) and height (deeper -> sharper contrast, darker colours).
Where a bank is flat, it tapers to nothing.

Show it without pulling attention away from streets and places. Bridges cross over the canyon and the water, with a dark
deck edge.

Example: The Morača and the Ribnica run in a deep canyon below street level.

# Hills and parks

## Sunlit and shaded slopes

```
        ▒▒▒▒▒▒▒▒╱░░░░
      ▒▒▒▒▒▒▒▒▒╱░░░░░░
     ▒▒ shade ▒╱░ sun ░░░
      ▒▒▒▒▒▒▒╱░░░░░░░░
         ▒▒▒╱░░░░░░░
            ridge
```

A hill's volume is shown with two flat tones of park green, split along the ridge. The sun comes from the south: slopes
facing south (anywhere between east and west through south) are lit, all others are in shade. Flat ground counts as lit.

The split runs along the ridge: up from the foot of the hill, near the summit, down the other side. One clean edge. Only
in green areas. Built-up areas stay flat. The two tones mean volume only, not two kinds of forest.

Summit is marked with a dark triangle with its name and height.

## Contour lines

Every 20 m. The heights of one hill go in one column down the sunlit slope, clear of paths and names.

## Meadows

Mark POIs, clearings people go to, e.g. a summit, a training area, and lawns, not every grassy patch.

## Paths in parks

Main and secondary walking routes must be cleary distinguishable:

- Main routes - a light path with a casing. Clearly walkable, quieter than streets.
- Trails - a dotted line.

## Names and points

Each park has a name, shown along the long side of the hill.

## Drawing order (bottom → top)

land → water → buildings → shaded slope → sunlit slope → meadows → contour lines → streets → trails → main routes →
stairways → labels → points of interest

In some corner cases this order might need to be overridden. E.g. stacked bridges with roads and railways.

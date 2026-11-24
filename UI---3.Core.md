# Core

How the map itself looks: the basemap style shared by the Web app and the Editor. Status: draft.

See the design
at [Penpot](https://design.penpot.app/?screen=workspace&team-id=110d30a4-9d92-80de-8008-f42c17065a4c&file-id=7b7d55f9-965b-8000-8008-f754733b081b&page-id=189df1a5-e745-8045-8008-f776526ce701):
two drafts, "Podgorica centre — canyon" and "Park Gorica" with its legend. Exact colours and sizes are there.
Map primitives and their states are in [UI 1.General 1.Components](UI---1.General---1.Components#map-primitives).

# Canyons and Cliffs

Show it without pulling attention away from streets and places. Bridges cross over the canyon and the water, with a dark deck edge.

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

A hill's volume is shown with two flat tones of park green, split along the ridge. The sun comes from the south: slopes facing south (anywhere between east and west through south) are lit, all others are in shade. Flat ground counts as lit. 

The split runs along the ridge: up from the foot of the hill, over the summit, down the other side. One clean edge. Only in green areas. Built-up areas stay flat. The two tones mean volume only, not two kinds of forest.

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

In some corner cases this order might need to be overridden. 

# Data
- Terrain: the Copernicus DEM GLO-30 (30 m), licensed by ESA with attribution. Contour lines every 20 m, sunlit and shaded slopes and ridges are derived from it in the city of Podgorica.
- Summits: OpenStreetMap peaks with name and height, checked against the terrain. A mismatch is reported, not fixed silently.
- Canyon rims: one line for each bank, from OpenStreetMap cliffs where they exist, from the terrain elsewhere.
- Green areas carry a kind (park, meadow, garden, woods, sports ground, cemetery, etc.); paths carry a class (main route or trail); bridges carry their level.

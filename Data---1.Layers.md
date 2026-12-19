# Data

Sources:

- OpenStreetMap
- Copernicus DEM GLO-30
    - Terrain data from Copernicus DEM GLO-30 (30 m), licensed by ESA with attribution. Contour lines at 20 m intervals,
      sunlit and shaded slopes, and ridges are extracted from the terrain in the city of Podgorica.
- Natural Earth
- ePodgorica for public transport in Podgorica: the only source there. OpenStreetMap lines and stops are used only
  where ePodgorica has no network.

Coverage:

- Montenegro - general information
- Podgorica - in all details

Guidelines:

1. Format
    1. Data must be stored in a format that allows future updates from data sources, as well as exports, e.g. to OSM.
       The format must remain compatible with OSM for future imports from it. Every object has a stable ID, so any
       object
       can be added or deleted.
    2. Repeated imports from data sources don't create duplicates. Imports must check objects' IDs.
    3. Creating patches or changesets and applying them must be part of the data design.
    4. Definitions are stored in packages/contracts.
    5. Data structures must be close to how they appear on the map.
       For example, municipalities must be represented as polygons (because they are drawn as polygons), not
       borderlines.
    6. Each object must have an OSM-compatible ID for imports and exports: the OpenStreetMap ID for objects imported
       from
       OSM, or a local ID for objects added in the editor. Objects without an OSM ID receive a stable ID, preserved
       across
       repeated imports.
    7. An object may have several linked OSM IDs when objects are joined together.
    8. Merging two changes to the same fact about the same object must be flagged as a conflict.
    9. Local changes from the Editor always win over changes from external sources. This situation does not result in a
       conflict, but in a non-blocking warning. Changes from the Editor have priority; no merge from OSM
       overrides them.
    10. No derivations, no duplicate representations, and no data computed from the current data: for example, a
        building
        that is also a Business (e.g. a hotel) is a building in buildings.json with business features.
2. Structure
    1. Data is divided into files.
    2. Each file has a schema, its own linter, and consistency tests.
    3. Files are loosely connected. Only ID references of any type are allowed between files.
    4. If each separate data file is consistent, then all files are consistent. If not, the structure needs review.
    5. If two data objects share the same information and would share an info card on the map, they must be merged into
       one object.
    6. Do not repeat data across files or objects. Use ID references.
3. Consistency
    1. Cross-file consistency checks only ensure correctness of ID references. Any other checks review exactly one file.
    2. Checks must be implemented once, without duplicates in other languages.
    3. The data format itself may allow inconsistencies for the sake of simplicity or simpler rendering. The Editor
       prevents inconsistencies by design, and additional checks run on release.

## Earth surface

- Land cover
- Water areas, rivers, coastlines
- Elevation contours
- Summits, slope shading, canyon rims

Things to check:

- Land and water cover the entire surface without holes or overlaps
- Slope shade is a polygon lying inside its green area, sharing common border parts
- Every body of water owns its water areas. Clicking on a water area must show information about its body of water, and
  vise
  versa.

## Administrative division

- Country itself, borders, neighbours
- Municipalities, settlements, cities, towns, districts

Things to check:

- Countries don't overlap
- Municipality polygons must not overlap. They follow the reviewed administrative boundaries and need not cover the
  entire country. Some areas, e.g. Skadarsko Jezero, belong to no municipality. Preserve these unassigned
  areas; do not extend municipality boundaries to fill them.

## Constructions

- Buildings, entrances, their addresses
    - Buildings carry levels, material, year built, entrances and the places inside.
- Bridges
- Car parks
  - Public car parks are places. Each ePodgorica car park is linked to its place, for its live number of free spots.

## Green areas

- Parks with labels, playgrounds, grass, etc.
- Protected areas with labels

## Road graph

- Roads, paths and cycleways
    - Roads carry the graph: end nodes and levels, traffic lights, turn restrictions, access and speed.
- Crossings and traffic signals

## Transport

- Railways, platforms, stations
- Bus stops, routes
    - A bus stop is a place, stored once with the other places. Stops know which lines and directions serve them.
      Routes have ordered stops for each direction.

## Points

- Businesses: food, sights, shops, accommodation, essentials
- Building and entrance address labels
- Libraries, theatres, hotels

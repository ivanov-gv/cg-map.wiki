# Core

Map render for Web and Editor

# Web - User Journeys

1. Discover - see what's nearby
2. Understand - get every detail about a place
3. Plan - plan your journey
4. Navigate - start your journey and navigate using the map

## Discover

A user opens the map and sees:
- Roads - street names, bridges with names, pavements, and paths. Every way to go or travel.
- Buildings - addresses, shapes, and building types must be visible by colour.
- Topography - any height change of 20+ metres must be clearly visible. If a road or a bridge is far above the ground, it must also be visible.
- Points of interest - businesses, landmarks, attractions, etc. Must not overcomplicate the map. A local cafe must not be visible on a country-wide scale.
- Current position with an accuracy ring

Success: a clear overview of the area, informative and not cluttered.

## Understand

A user finds something in the Discover step and wants to learn more by:
- Click on a building - show its detailed info: contour, entrances, additional info about POIs inside, address, etc.
- Click on a point on the map - location, nearest address, available info.
- Click on a POI, e.g. a business - name, opening hours, category, etc.

Success: the needed address/business/point has been found, ready to plan the route to the destination.

## Plan

The question to answer here is: "How to get to the destination?"
- Change the view from the default map to Transport or Satellite. In the future, the following might be added: street panoramas, precise topological maps, intercity transport maps, etc.
- After picking 'from' and 'to' points, build a route: on foot, by public transport, or by car.

Success: the most relevant path has been found, ready to navigate.

## Navigate

The screen follows the pointer indicating the current GPS position.
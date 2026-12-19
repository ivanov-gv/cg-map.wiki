# Plan

As someone who knows where I want to go, I want to choose my starting point, inspect useful map views, and compare
ways to travel, so I can select the most relevant available path and be ready to navigate.

The Transport view is designed: see Penpot, page Web - Plan, flows 1-4. Routes and navigation are not designed
yet. [Penpot](https://design.penpot.app/?screen=workspace&team-id=110d30a4-9d92-80de-8008-f42c17065a4c&file-id=7b7d55f9-965b-8000-8008-f754733b081b&page-id=189df1a5-e745-8045-8008-f7650a22dd72).
The requirements below come from the repo: `docs/ui-ux/user-stories/plan.md`.

# What the person must be able to do

- Start planning on purpose. Looking at a place never starts a trip by itself.
- Switch the map view (default, Transport, Satellite) without losing the From / To points or the chosen route.
- Set and change From and To separately: a place, a picked point on the map, or a building entrance.
- If a user sets To before setting From - departure point is taken from their current location
- Build a route on foot, by public transport or by car. Show the calculating, result and failure states.
- Compare the options by how hard the trip is, how the endpoints are reached and what is known to be missing, then
  pick one.
- Know the chosen path, mode, first step and destination before starting to navigate.
- Change their mind, recover from a failed calculation, or go back to the map without losing the endpoints.

"Available" means supported by real data. The app never implies that it knows every route, departure or condition.

Transport shows live buses and bus stops over the map. It starts off.

- A live bus is a circle in its line's colour with the line number, and a triangle for its direction when it is
  known. It moves between reports and disappears when its data is old. No status text.
- Bus stops show from zoom 13. Outside Transport the same stops show as places from zoom 16.
- A stop opens its stop card wherever it is found: its Transport marker, its place symbol or search. The card lists
  the lines that pass the stop, each as a chip in the line's colour with its number of buses now. It names where the
  stop comes from and never shows arrival times.
- A line chip selects that line: the map shows only its route, stops and buses. The stop and its card stay, and the
  camera doesn't move. One line at a time; the selected chip again shows all the lines.
- A tapped bus gets a red ring and its line is drawn in the line's colour. Other buses and stops dim but stay
  tappable. The card shows the line, its directions and where this bus is heading.
- A drawn route carries its line number along it, in the chip's design. Lines that share a road run side by side, and
  their numbers never cover each other.
- A car park with a live number of free spots shows it next to its P, in a green or red pill, at every zoom. Its card
  shows the free spots.
- With Transport off, a selected stop or bus still shows its lines and their live buses, with line numbers. Nothing
  else from Transport shows.
- Live buses need a connection. Offline they are gone, and nothing live is saved for offline use.

# Devices

Desktop, Mobile and Flip: to be designed.

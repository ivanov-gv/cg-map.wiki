# Backend

The backend delivers the Web app and the map, and serves live data about the city: where the buses are and how many
parking spots are free. It does all the work on live data itself and gives out only what a person can trust. The app
only draws it.

Everything a person has already seen is saved on their device, so the map keeps working when the backend is down.

# The whole

```mermaid
flowchart LR
    Release[Map data release] --> Backend
    City[ePodgorica] -->|bus positions, free parking spots| Backend
    Backend -->|app, map, live data| Web[Web app]
    Web <-->|everything already seen| Saved[Saved on the device]
```

The backend has three jobs:

1. App and map - gives the app, the map in small pieces, and what changed since a release. It comes from the map data
   release.
2. Live buses - gives the line, the position for every second and the direction. It comes from ePodgorica and the bus
   routes.
3. Car parks - gives the number of free spots. It comes from ePodgorica.

# Rules for all jobs

## Works without the backend

- The app, the map, search and place details work from what is saved on the device. It makes no difference whether the
  backend is down or the person is offline.
- Only live data disappears: buses and free parking spots.
- The offline status is the only notice. Streets, buildings and places are never marked as old.
- An area the person has never opened stays empty until the connection is back, unless they used "Download for offline
  use".

Things to check:

- Open the map, look around the centre, turn the connection off and open the app again: the same area, its places and
  search work.
- Turn the connection on again: the offline status goes away and missing areas appear without a reload.

## Only data a person can trust

- The backend never gives out old data with a warning. Data is either good enough to trust, or it is not given out.
- Every kind of live data has a limit. When ePodgorica has been silent for longer than that, the backend stops giving
  the data out. When ePodgorica answers again, the data is back by itself.
- When ePodgorica itself says that its data is old, the backend stops giving it out at once.
- The backend makes nothing up. It gives out what ePodgorica reported, and the movement between two reported positions.

The limits:

- Bus positions - 60 seconds
- Free parking spots - 60 seconds

## One backend asks, everyone gets the answer

- The backend asks ePodgorica every 13 seconds, as often as ePodgorica's own map does. It asks once for everyone, no
  matter how many people watch.
- It asks all day and night, even when nobody has the map open. So the first person gets complete data at once.
- The app never asks ePodgorica and calculates nothing. Everyone gets the same buses in the same places.
- Live data is a stream. The app connects once (WebSocket), and the backend sends every change by itself.
- The stream is open only while the app shows live data on the screen. When the person comes back, or the connection
  returns, the app connects again and gets the current data at once.

# 1. App and map

The person opens the link and sees the map of the place they look at.

- On a phone with mobile internet, the map appears within 3 seconds.
- The map arrives in small pieces, only for the area and zoom on the screen. Nobody downloads the whole country to look
  at one street.
- The backend delivers the map exactly as it was released. It never changes or adds map data. What is on the map is
  described in [Layers](Data---1.Layers).

Success: the map looks the same from the backend and from the device.

## Saved on the device

- Every piece of the map the person has seen is saved by itself, without a button.
- The app saves up to 100 MB this way. When it is full, the areas not opened for the longest time are deleted first.
- "Download for offline use" saves the whole map, including the areas the person has never opened.
- Both are the same saved map. The button only fills in what is missing. What it saved is never deleted to free space.
- What is saved and up to date is never downloaded again.

Limit: Safari deletes everything a site has saved after 7 days without a visit. An app added to the Home Screen keeps
it.

## Updates

The person always gets the newest map of the area they look at, and never waits for it. The saved map opens at once, and
the update happens behind it. Areas the person doesn't open are not updated.

1. **Ask.** The app tells the backend which release it has. If it is the newest one, nothing is downloaded.
2. **Compare.** If there is a newer release, the app gets a list of what changed.
3. **Download.** The app downloads only the changed pieces of the area on the screen. The person keeps using the old
   map.
4. **Switch.** When these pieces are ready, everything on the screen switches to the new release at once. The position,
   the zoom, the open card, the search and the route stay as they were.

```mermaid
flowchart LR
    Old[Saved area, release 1] -->|the person keeps using it| Switch
    Old -.->|in background| Ask
    Ask --> Compare --> Download --> Switch
    Switch --> New[Saved area, release 2]
```

- The app asks when it opens, when the connection comes back, and every 15 minutes while the map is open.
- Every other saved area is updated when the person opens it. Until then it stays as it was saved.
- When the person moves from a new area to an old one, the old one is shown at once and replaced as soon as its new
  pieces arrive. Until then the two may not match at the edge. Offline, this lasts until the connection is back.
- Search covers the whole map, so its list of places and addresses is updated as a whole. It is about 1 MB.
- A map saved with "Download for offline use" is updated as a whole too.
- If the download breaks off, the old map stays. The next try continues from the same place.
- The device never goes back to an older release. To undo a bad release, publish a new one.

How each change reaches the person:

- Streets, buildings, places, stops, any map data - change in place, while the map is open.
- The app itself: buttons, panels, how the map looks - downloaded in the background, used at the next opening.
- Map data that only the new app can show - waits and switches together with the new app.

Things to check:

- Rename a street and publish a release while the map is open: the new name appears without a reload, and the open card
  stays open.
- Publish a release that changes two areas and open only one of them: only that one is downloaded.
- Turn the connection off in the middle of an update: the old map works in full.

# 2. Live buses

The backend knows where every bus in Podgorica is, works out how it moves, and gives everyone the same ready positions.

ePodgorica reports only a line number and a position, once in a while. The backend adds the rest:

1. **Recognise.** ePodgorica doesn't say which bus is which. The backend finds the same bus in the previous and the
   latest report by its line and the distance it could have driven.
2. **Put on the route.** A bus within 10 m of its route is placed on the route. A bus farther away is not on its route
   and stays exactly where ePodgorica reported it.
3. **Move.** The backend works out the positions between the previous report and the latest one, at least one for every
   second. On the route, the bus follows the streets. Off the route, it moves in a straight line.
4. **Direction.** It comes from the movement. A standing bus keeps its last direction.

Routes come from the map data: the stops of each line and the turn points between them. See [Layers](Data---1.Layers).

Exceptions:

- A bus that has just appeared has no previous position. It is given out without a direction until its first move.
- A bus with a line that the map data doesn't know moves in a straight line.

The only delay comes from ePodgorica. A bus needs the next report to move towards it, so it is one report behind, about
13 seconds. Neither the backend nor the app adds a wait of its own.

Things to check:

- Follow a bus on the map for 5 minutes: it moves smoothly and stays on its streets.
- Open the map on two devices side by side: the same buses are in the same places.
- Stand at a bus stop: the bus arrives on the map about 13 seconds after the real one, plus the time ePodgorica itself
  needs to report it.
- Cut the backend off from ePodgorica: after 60 seconds there are no buses. Connect it again: they are back.

# 3. Car parks

The backend knows how many spots are free in the public car parks of Podgorica.

- ePodgorica reports 8 car parks (December 2026). The backend gives out the number of free spots for each of them.
- 0 means that the car park is full. A number that ePodgorica doesn't know is not given out.
- The car park itself, with its name, address and place, is map data. It stays on the map when its number is not
  available. See [Layers](Data---1.Layers).
- ePodgorica doesn't report the total number of spots, so the backend doesn't have it.

Things to check:

- Compare with ePodgorica's own map: the numbers are the same, at most 13 seconds apart.
- Cut the backend off from ePodgorica: after 60 seconds the car parks are still there, without numbers.

# Where it runs

Everything must cost 0 € a month.

```mermaid
flowchart LR
    Pages[GitHub Pages] -->|app, map| Web[Web app]
    City[ePodgorica] --> Home[Home server]
    Home -->|live data, every 13 seconds| Encore[Encore]
    Encore -->|live data, as a stream| Web
    City -.->|when the home server is silent| Encore
```

- **GitHub Pages** delivers the app and the map. It is free up to about 100 GB a month. The whole map is 41 MB.
- **The home server** watches the buses and the car parks all the time, and sends what it sees to Encore. It only sends,
  so nothing at home is open to the internet.
- **Encore** keeps the latest live data and answers the Web app. If the home server is silent, it asks ePodgorica
  itself.
    - The data is saved: a restart doesn't lose it.
    - The data is consistent: everyone gets the same buses and the same numbers.
    - How it is stored and cached is decided in the implementation, as long as it stays within the free limits.

Limit: Encore's free plan allows 100,000 requests a day and never sends a bill. The home server uses about 7% of it. A
stream is expected to count as one request, no matter how long it is open. Encore's docs don't say so, and don't say how
many streams can be open at once. Both must be tested before the rest is built.

Things to check:

- Turn the home server off: buses and car parks are still there. After a quiet time, the buses may have no direction for
  about 13 seconds.
- Restart Encore's part: the app connects again by itself, and the buses and their directions are still there.
- Keep 10 streams open for an hour: Encore counts about 10 requests, not 36,000.
- Turn Encore off: the map works, only live data is gone.

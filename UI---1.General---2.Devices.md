# Devices to support

- Desktop
- Mobile
- Flip - a small cover screen of a flip phone, e.g. Samsung Flip series.

## Mobile

Support Mobile gestures.

The keyboard's Search key runs the search and hides the keyboard; the results stay.
Back steps toward the Opening view, one visible step at a time: Fullscreen -> Full -> Peek -> card closed -> results ->
search closed -> dock closed. Only Back from the Opening view leaves the app.

A tap on the map while results are open compacts them to the Results Strip.

## Flip

Buttons first. Every action has a visible button; pulls only repeat what a button does. No back gesture.

## Switch between modes

A flip phone switches between Mobile (open) and Flip (folded). Bigger foldables may switch from Mobile to Desktop and
back. Android allows to split screen for several applications, which also triggers switch between modes. This behaviour
must be supported.

The layout follows the screen live, with no reload, in both directions and any number of times. Every component is
mapped to its corresponding mode, from Flip to Mobile to Desktop and back. Nothing from the previous layout stays on
screen.

# Web

All 3 device types.

# Editor

Desktop-first, Mobile has limited functionality.

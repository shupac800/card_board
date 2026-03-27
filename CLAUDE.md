# Card Board PCB

KiCad 9 project. A PCB card that plugs into the EDAC 305-012 card edge connector on the backplane (../backplane).

## Components
- **J1**: Card edge pad array (CEP_012_156) — 12 fingers (6 per side), 3.96mm pitch, for 1.57mm board thickness. 5 of 12 fingers are wired.
- **J2–J5**: 5x3 dual pad arrays — generic connection points on the card body.

## Board
- ~38mm x 85mm, 2-layer, card edge fingers at one end
- Rounded corners with 0.7mm radius

## Companion project
- The **backplane** project (../backplane) holds the mating EDAC connector and wire pads.
- Pin naming conventions differ between the card edge pad footprint and the EDAC connector footprint — verify mating visually in KiCad's 3D viewer rather than by comparing net names.

## edaFactory library
- Custom footprints (card edge pads, dual pad arrays) live in ~/edaFactory

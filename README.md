# Track Show/Hide

A LUNA Add On for showing and hiding tracks, buses and folders in the Timeline and Mixer.

Needs LUNA 3.1.2 or newer.

## Install

Download `Track-Show-Hide-<version>.lunaaddon` from the latest
[release](../../releases/latest) and double-click it. Open it from LUNA's Add Ons menu; it opens
as a floating window. LUNA may need a relaunch before a newly installed Add On shows in the menu.

## Use

- Click a track to show or hide it. Shift-click another track to do the same to every track
  in between. Drag across tracks to show or hide them all at once. From the keyboard, Up and
  Down move through the list, Enter shows or hides, and Shift+Enter does the range.
- Show All, Hide All and Invert act on the whole list. At the bottom, Show Only and Hide act
  on the tracks selected in LUNA.
- Type in the filter box to narrow the list by name or type. Show, Hide and Show Only then act
  on the tracks that match.
- Presets: the built-in ones show one type of track (Audio, Instrument, MIDI, Buses,
  Folders). Click "+ Save" to save the tracks shown now, or the tracks selected in LUNA, as
  your own preset. Click a preset to show only its tracks; Shift-click to add them to what is
  shown. Your presets are saved with the session. Click Edit to rename, update or delete them.

## License

`vendor/luna.global.js` is the LUNA Builder SDK by Universal Audio, Inc., under the Apache
License 2.0 (see `vendor/LICENSE` and `vendor/NOTICE`). `vendor/luna-ui-kit/tokens.css` is
from the LUNA ui-kit by Universal Audio, Inc., under the Apache License 2.0 (see
`vendor/luna-ui-kit/LICENSE` and `vendor/luna-ui-kit/NOTICE`).

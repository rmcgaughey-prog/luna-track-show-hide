# Track Show/Hide

Too many tracks to see what you're working on? Press 1 for drums, 2 for vocals, 0 for everything. Track Show/Hide hides tracks, buses and folders in LUNA's Timeline and Mixer with one click or one key, and brings them back just as fast. Nothing is deleted or muted.

![All 27 tracks of a mix, with the 0 key on All and saved presets on keys 1, 2 and 3](docs/all.jpg) ![After pressing 1: only the 12 drum tracks are shown in LUNA](docs/drums-on-key-1.jpg)

**Why you'll keep it open**

- **Mix by section.** Jump between drums, vocals, guitars and buses without scrolling the
  Mixer.
- **Edit without the clutter.** Hide everything you're not touching, so the Timeline fits on
  screen.
- **Your views, on your keys.** Save any set of tracks as a preset and put it on 1-9. Presets
  are saved with the session, so they're there next time you open it.

Opens as a floating window from LUNA's Add Ons menu. Needs LUNA 3.1.2 or newer.

## Get started in a minute

1. **Install.** Download `Track-Show-Hide-<version>.lunaaddon` from the latest
   [release](../../releases/latest) and double-click it. If it isn't in LUNA's Add Ons menu
   yet, relaunch LUNA.
2. **Open it** from the Add Ons menu. The window floats over LUNA; put it beside the Mixer or
   Timeline.
3. **Save your first preset.** Select the drum tracks in LUNA, click **+ Save**, choose
   "Selected in LUNA", type "Drums" and save. It's now a button with a **1** on it.
4. **Use it.** Click inside the window (the **KEYS** label lights up), then press **1** for
   drums and **0** to show every track again.

Do the same for vocals, guitars, keys or buses, and you can move around the whole mix from
the number keys.

## Everyday use

| To | Do this |
| --- | --- |
| Show only a preset's tracks | Click it, or press its number |
| Add a preset to what's shown | Shift-click it, or press Shift + its number |
| Show every track | Click **All**, or press **0** |
| Show or hide one track | Click its eye, or its row |
| Show or hide a run of tracks | Click one, then Shift-click another, or drag down the list |
| Work on what you selected in LUNA | **Show Only** or **Hide** at the bottom |
| Find tracks by name or type | Type in the filter box, then Show, Hide or Show Only the matches |
| Swap shown and hidden | **Invert** |

Built-in presets show one type of track: Audio, Instrument, MIDI, Buses and Folders. They
need no setup.

![The Edit panel: each saved preset has a name, a key menu, Update and Delete](docs/edit-keys.jpg)

**Edit** lets you rename a preset, pick its key (1-9, or Auto for the next free number),
**Update** it to the tracks shown now, or **Delete** it.

## Get the most out of it

- **Keep the same keys everywhere.** Drums on 1, bass on 2, guitars on 3, keys on 4, vocals
  on 5, buses on 6. Your hands learn it after a song or two.
- **Build up with Shift.** Press 1 for drums, then Shift+2 to add bass while you work on the
  rhythm section.
- **Keep it open.** Leave the window beside the Mixer while you mix. If a number key does
  something in LUNA instead, KEYS is dim: click inside the window once and the keys are
  yours again.
- **Hiding is only what you see.** Use it to focus, not to mute.

## Keys

Keys work while the Track Show/Hide window has the keyboard, shown by the lit **KEYS** label.
Click anywhere inside the window to give it the keyboard. Everywhere else, LUNA's own
shortcuts work as usual.

| Key | Does |
| --- | --- |
| 1-9 | Show only the preset on that key |
| Shift + 1-9 | Add that preset to what's shown |
| 0 | Show every track |
| Up / Down, Enter | Move through the list, show or hide a track |
| Shift + Enter | Do the same to every track since the last one you changed |

## License

`vendor/luna.global.js` is the LUNA Builder SDK by Universal Audio, Inc., under the Apache
License 2.0 (see `vendor/LICENSE` and `vendor/NOTICE`). `vendor/luna-ui-kit/tokens.css` is
from the LUNA ui-kit by Universal Audio, Inc., under the Apache License 2.0 (see
`vendor/luna-ui-kit/LICENSE` and `vendor/luna-ui-kit/NOTICE`).

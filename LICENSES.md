# CT72.A7.Eyes — sources and licences

Updated 2026-11-30. Back to the [context file](CT72.A7.Eyes.html) · [the app](index.html) · [open issues](ISSUES.html)

© 2026 Michael Wahrman. All rights reserved.

Everything the app uses is in this folder; nothing is fetched from the internet at run time.

| Source | Where | Licence | Restrictions on the project | How the project complies |
|---|---|---|---|---|
| three.js r186 | `CT72.A7.Eyes_lib/three.r186.min.js` | MIT | Keep the copyright and licence notice with copies | `CT72.A7.Eyes_lib/three.LICENSE.txt` is kept beside it |
| mp4-muxer 5.2.1 (Vanilagy) | `CT72.A7.Eyes_lib/mp4-muxer.5.2.1.js` | MIT | Keep the copyright and licence notice with copies | `CT72.A7.Eyes_lib/mp4-muxer.LICENSE.txt` is kept beside it |
| CT45 MIDI layer (`ct45midi.js`, `ct45.profiles.js`) | `CT72.A7.Eyes_lib/` | Michael Wahrman's own (CT45) | None | — |
| The ride, rooms, recorder, synth (CT61 / CT55 / CT58 / CT72 code) | the `.js` files | Michael Wahrman's own | None | — |
| All sound (rumble, knocks, drips, the spider eye's voice) | made by the synth at run time | Michael Wahrman's own | None | No sound files are used |
| The eyeball pictures | `images\eyeballs` (Michael's folder), inside `CT72.A7.Eyes_assets.js` | **Unknown** | Unknown | Open issue ([ISSUES](ISSUES.html)) |
| The window and dark-ride pictures (carried in the asset files, not shown in CT72) | `images\windows`, `images\darkride`, inside `CT72.A7.Eyes_assets*.js` | **Unknown** | Unknown | Open issue ([ISSUES](ISSUES.html)) |
| `tools/serve_dev.js` (local preview server, from CT81) | `tools/` | Michael Wahrman's own | None | — |
| `tools/md2html.py` uses Python-Markdown (not bundled; a tool, not part of the app) | — | BSD 3-clause | Keep its notice if redistributed | Not redistributed |

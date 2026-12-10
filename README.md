# Face Puppet

**Live → [hubarahman2001-lab.github.io/face-puppet](https://hubarahman2001-lab.github.io/face-puppet/)**

More of my work → [hubarahman2001-lab.github.io/portfolio](https://hubarahman2001-lab.github.io/portfolio/)

A little cartoon puppet that copies your face. Allow the camera and it follows your head, eyes, brows, blinks, smile and open mouth in real time. Four original puppets (Bean, Pip, Bolt, Boo) on five stages, including a green screen for streaming.

| Control | What it does |
| --- | --- |
| Puppet buttons (or keys 1 to 4) | Pick Bean, Pip, Bolt or Boo |
| Round swatches | Curtain, Mint, Night, Sunset or Green screen (key it out in OBS or CapCut) |
| Person button | Show your own camera in a small box |
| Target button | Centre yourself: look at the camera, then press |
| Camera button | Save a picture (PNG) |
| Record | Record the stage as a video clip (MP4 or WebM, depending on the browser) |

No camera? Mouse mode: move to look, hold the button to talk, right-click to smile.

Privacy: face tracking runs on your device with Google MediaPipe. Nothing is recorded or uploaded unless you press Record, and then the file stays on your device.

## Copyright
© 2026 Huba Rahman. All rights reserved. Do not copy, reuse or sell.

## Design resources used
Built and restyled from the shared tool book (claude-shared TOOLS.md and inspiration/): the motion rulebook (ease-out `cubic-bezier(.32,.72,0,1)` where animated, press scale 0.97, never animate from scale 0, reduced motion respected), self-hosted fonts instead of Google Fonts, hand-drawn SVG icons instead of emoji, and the house rules in RULEBOOK.md (own look per app, 44px tap targets, visible focus rings).

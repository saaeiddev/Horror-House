# HORROR HOUSE
### A first-person survival horror game by Amir Saeid Dehghan

Enter an abandoned mansion, recover three ancient sigils, and unlock the exit before the thing in the corridors finds you.

## Play
**GitHub Pages:** https://saaeiddev.github.io/Horror-House/

To publish the game the first time, open **Settings → Pages** in this repository. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/(root)**, then press **Save**. GitHub will publish the site at the link above.

## Features
- First-person 3D exploration built with Three.js
- A dark mansion with a central corridor and eight branching rooms
- A stalking creature that switches from wandering to pursuit
- Three glowing sigils to collect before the exit can be opened
- Flashlight, atmospheric fog, flickering lights, dust and environmental details
- Original procedural horror ambience, music layers and sound effects generated with the Web Audio API
- Footsteps, pickup chimes, door creaks, heartbeat cues and a jumpscare
- Desktop keyboard/mouse controls and mobile touch controls

## Controls
| Action | Desktop |
|---|---|
| Move | W / A / S / D |
| Look | Mouse |
| Sprint | Shift |
| Flashlight | F |
| Interact / collect | E |
| Pause | Esc |

On phones and tablets, use the on-screen movement pad, drag the right side of the screen to look, and use the touch action buttons.

## Run locally
This is a static browser game. Because it uses JavaScript modules, run it from a local web server rather than opening `index.html` directly:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Audio
The score and sound design are synthesised in real time in the browser. No external audio files are required. Click **ENTER THE HOUSE** to initialise audio; headphones are recommended.

## Technology
HTML · CSS · JavaScript · Three.js · Web Audio API

---
Created by **Amir Saeid Dehghan**

# GarageLocationCreator - Hotkey Reference

All keys are rebindable in Mod Settings under "Garage Location Creator". Defaults listed here.

---

## Activating GLC

| Action | Default |
|--------|---------|
| Hold modifier, press toggle | Hold `Ctrl` + press `Mouse4` |

`Mouse4` is the side button on most mice. Both the modifier and toggle keys are configurable separately.

---

## Shared (all modes)

| Key | Action |
|-----|--------|
| `Tab` | Cycle modes: Location, Point Cloud, Paths, Audio |
| `L` | Cycle guideline overlay: Off / Crosshair / Thirds / Cinematic |
| `Ctrl` (hold) | Precision - slows movement and reduces scroll step size |
| `Enter` | Open export popup |
| `Esc` | Close export popup (if open) |

---

## Location Mode

### Vehicle

| Key / Action | Behavior |
|---|---|
| `G` (hold, then release) | Aim at a vehicle, release to select it |
| Middle click `G` slot | Clear vehicle selection |
| `M` | Toggle move mode - attaches vehicle to camera. Press again to release it |
| Scroll (while moving) | Rotate vehicle yaw (5 deg/tick; fast key = 15; Ctrl = 0.5) |
| Middle click (while moving) | Reset yaw to the orientation it had when you started moving |
| `R` (hold + scroll) | Adjust camera-to-vehicle distance. Only active when no static surface is detected |
| Middle click `R` | Reset distance |
| `F` | Toggle bounding box and spawn marker visualization |
| `H` | Toggle highlight on the selected vehicle (cyan, see-through) |

### Door

| Key / Action | Behavior |
|---|---|
| `T` (hold, then release) | Aim at a door entity, release to capture its hash |
| Middle click `T` | Clear captured door hash |

### Player Spawn

| Key / Action | Behavior |
|---|---|
| `P` (hold, then release) | Aim at the floor, release to set the spawn point |
| Scroll while holding `P` | Rotate spawn facing direction (yaw) |
| Middle click `P` | Clear spawn point |

### Space Detection

| Key / Action | Behavior |
|---|---|
| `B` (release) | Fire a raycast grid from the vehicle's bounding box to measure garage clearance |
| Scroll on `B` | Cycle detection mode: Symmetrical / Full |
| Middle click `B` | Reset space detection |
| `X` (hold + scroll) | Fine-adjust detected width |
| `Y` (hold + scroll) | Fine-adjust detected depth |
| `Z` (hold + scroll) | Fine-adjust detected height |

### Proximity Radii

| Key / Action | Behavior |
|---|---|
| `I` (hold + scroll) | Adjust enter radius (minimum 1m, step 0.5m) |
| `O` (hold + scroll) | Adjust exit radius (minimum 1m, step 0.5m) |

### Camera

| Action | Behavior |
|--------|---------|
| Scroll (nothing held, not moving vehicle) | Adjust camera fly speed |
| Middle click (not moving vehicle) | Reset camera speed to 10 |

---

## Point Cloud Mode

| Key / Action | Behavior |
|---|---|
| `X` (hold, then release) | Capture camera position for current slot. Fires a raycast to find a lookAt point - yellow sphere shows the target |
| Scroll while holding `X` | Adjust raycast distance manually (if auto-aim missed) |
| `E` | Next slot |
| `Q` | Previous slot |
| `T` | Fly camera to the stored position for the current slot |
| `R` (hold + scroll) | Adjust camera roll |
| Middle click `R` | Reset roll |
| `F` (hold + scroll) | Adjust FOV |
| Middle click `F` | Reset FOV |
| Scroll (nothing held) | Adjust camera fly speed |
| Middle click (default) | Reset camera speed to 10 |

---

## Paths Mode

| Key / Action | Behavior |
|---|---|
| `X` (release) | Record a keyframe at the current camera position, orientation, roll, and FOV |
| `E` | Finalize current path and start a new one. Advances to next if already past path 1 |
| `Q` | Go to previous path |
| `T` (press) | Toggle preview playback |
| Middle click `T` | Mark this path as the title path |
| `Delete` | Delete the active path |
| `O` (hold + scroll) | Adjust playback duration (1-120 seconds) |
| Middle click `O` | Reset duration to 6s |
| `I` | Cycle interpolation: Linear / Cubic / Hermite |
| `U` | Toggle easing on/off |
| `V` | Toggle adaptive duration on/off |
| `J` | Toggle scope: Garage / Vehicle |
| `K` | Open naming popup |
| `Z` (hold, then release) | Set focal point - green sphere shows where DOF will focus. Release to commit |
| Scroll while holding `Z` | Adjust focal distance manually |
| Middle click `Z` | Clear focal point |
| `R` (hold + scroll) | Adjust camera roll |
| Middle click `R` | Reset roll |
| `F` (hold + scroll) | Adjust FOV |
| Middle click `F` | Reset FOV |
| Scroll (nothing held) | Adjust camera fly speed |
| Middle click (default) | Reset camera speed to 10 |

---

## Audio Mode

| Key / Action | Behavior |
|---|---|
| `G` (hold, then release) | Aim at a surface, release to place the audio emitter there |
| `I` (hold + scroll) | Adjust min distance (inner audible radius) |
| `O` (hold + scroll) | Adjust max distance (outer falloff radius) |
| `Delete` | Clear the audio emitter override entirely |

Distances move 1 m per scroll tick and start at 1.5 m and 80 m. Place the emitter first, or the distance keys just tell you to. See [audioEmitter](GLC-JSON-Reference.md#audioemitter) for what ends up in the JSON.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GLC-Paths.md"><b>Location Creator: Paths Mode</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GLC-JSON-Reference.md"><b>Location Creator: JSON Reference</b></a></td>
</tr></table>

<!-- page-nav:end -->

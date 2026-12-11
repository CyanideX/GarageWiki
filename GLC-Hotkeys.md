# Garage Location Creator: Hotkeys

Defaults below. Every key except undo, redo and flying can be rebound in Mod Settings under **Garage Location Creator**, and the hint panels on screen always show the keys you've actually bound. The Mod Settings column is the name to look for.

How to read the tables:

- **Hold, let go**: hold the key, aim, and the action happens when you release.
- **Hold + scroll**: keep the key down and use the mouse wheel.
- **Hold + middle-click**: keep the key down and click the wheel. Usually resets or clears.

---

## Starting and stopping

| Action | Default | Mod Settings |
|--------|---------|--------------|
| Start or stop GLC | Hold `Ctrl`, click `Mouse4` | **Activation Modifier (Hold)** + **Toggle Camera** |

`Mouse4` is the side button on most mice. The modifier can be Ctrl, Shift, Alt or None. It fires when you let go of the button.

---

## Every mode

| Key | Action | Mod Settings |
|-----|--------|--------------|
| `Tab` | Next mode: Location, Parts (only with a car selected), Paths, Audio, Door Card (once there's a deck) | **Mode Switch** |
| `L` | Gridlines: Off, Crosshair, Thirds, Cinematic | **Toggle Gridlines** |
| `Ctrl` (hold) | Precision: slows the camera, and gives finer steps when you turn the car, roll, zoom or push a focus point | **Precision (Hold)** |
| `Enter` | Open the save screen | **Save** |
| `Ctrl` + `Z` | Undo | Not rebindable |
| `Ctrl` + `Y` | Redo | Not rebindable |
| Scroll, nothing held | Camera speed | |
| Middle-click, nothing held | Reset camera speed | |

Flying is `W` `A` `S` `D`, `Space` up, `C` down and `Shift` for speed. Those follow the game's own movement, jump and sprint bindings, except down, which is always `C`. In Location mode, scroll and middle-click turn the car instead while you're carrying it.

---

## Location mode

Under **Key Bindings** in Mod Settings.

### Car

| Key | Action | Mod Settings |
|---|---|---|
| `G` (hold, let go) | Select the car under the crosshair | **Grab Vehicle** |
| Hold `G` + middle-click | Let go of the car (the deck stays) | |
| `M` | Pick the car up / put it down | **Move Vehicle** |
| Scroll (carrying) | Turn the car: 5 degrees, 0.5 with `Ctrl`, 15 with `Shift` | |
| Middle-click (carrying) | Undo the turn | |
| Hold `R` + scroll | Car distance, 1 m per notch. Only when there's no floor under the crosshair | **Range (Hold+Scroll)** |
| Hold `R` + middle-click | Reset car distance | |
| `F` | Car box. After space detection, the space box and its markers too | **Toggle Visualization** |
| `H` | Cyan see-through highlight on the car | **Toggle Highlight** |

### Door

| Key | Action | Mod Settings |
|---|---|---|
| `T` (hold, let go) | Capture the door under the crosshair | **Door Ping (Hold)** |
| Hold `T` + middle-click | Clear the door | |

### Player spawn

| Key | Action | Mod Settings |
|---|---|---|
| `P` (hold, let go) | Set the spawn where you're aiming | **Player Spawn (Hold)** |
| Hold `P` + scroll | Turn the spawn, 15 degrees per notch | |
| Hold `P` + middle-click | Clear the spawn | |

### Space detection

| Key | Action | Mod Settings |
|---|---|---|
| `B` (tap) | Measure the space around the car | **Detect Space** |
| Hold `B` + scroll | Switch Symmetrical / Full | |
| Hold `B` + middle-click | Throw the detection away (removes the size limits) | |
| Hold `X` + scroll | Width, 0.5 m per notch | **Space Width (Hold+Scroll)** |
| Hold `Y` + scroll | Length, 0.5 m per notch | **Space Depth (Hold+Scroll)** |
| Hold `Z` + scroll | Height, 0.25 m per notch | **Space Height (Hold+Scroll)** |

### Radii

| Key | Action | Mod Settings |
|---|---|---|
| Hold `I` + scroll | Enter radius, 0.5 m per notch, minimum 1 m | **Enter Radius (Hold+Scroll)** |
| Hold `O` + scroll | Exit radius, 0.5 m per notch, minimum 1 m | **Exit Radius (Hold+Scroll)** |

---

## Parts mode

Under **Parts Mode Keys**.

| Key | Action | Mod Settings |
|---|---|---|
| `X` (hold, let go) | Capture this slot. A yellow ball shows the focus point while you hold | **Capture** |
| Hold `X` + scroll | Push or pull the focus point | |
| Hold `X` + middle-click | Put the focus point back on the crosshair | |
| `E` | Next slot | **Next Camera** |
| `Q` | Previous slot | **Previous Camera** |
| `T` | Jump the camera to this slot's stored shot | **Apply Position** |
| Hold `R` + scroll | Roll | **Roll (Hold+Scroll)** |
| Hold `R` + middle-click | Reset roll | |
| Hold `F` + scroll | FOV | **FOV (Hold+Scroll)** |
| Hold `F` + middle-click | Reset FOV | |

---

## Paths mode

Under **Path Mode Keys**, except the ones marked Parts, which are shared with Parts mode.

| Key | Action | Mod Settings |
|---|---|---|
| `X` (press, let go) | Capture a keyframe | **Capture** (Parts) |
| `E` | Next path, or finish the last one and start a new one | **Next Camera** (Parts) |
| `Q` | Previous path | **Previous Camera** (Parts) |
| `T` | Preview on / off | **Apply Position** (Parts) |
| Hold `T` + middle-click | Make this the title path | |
| Hold `R` + scroll | Roll | **Roll (Hold+Scroll)** (Parts) |
| Hold `R` + middle-click | Reset roll | |
| Hold `F` + scroll | FOV | **FOV (Hold+Scroll)** (Parts) |
| Hold `F` + middle-click | Reset FOV | |
| Hold `O` + scroll | Duration, 1 s per notch, 1 to 120 s | **Duration (Hold+Scroll)** |
| Hold `O` + middle-click | Reset duration to 6 s | |
| `I` | Interpolation: Linear, Cubic, Hermite | **Interpolation (Press)** |
| `U` | Easing on / off | **Easing (Press)** |
| `V` | Adaptive on / off | **Toggle Adaptive (Press)** |
| `Z` (hold, let go) | Set the focus point | **Path LookAt (Hold+Scroll, Middle=Clear)** |
| Hold `Z` + scroll | Push or pull the focus point | |
| Hold `Z` + middle-click | Clear the focus point | |
| `Delete` | Delete this path | **Delete Path (Press)** |
| `J` | Scope: Garage / Vehicle | **Scope Toggle (Press)** |
| `K` | Name this path | **Name Path (Press)** |

---

## Audio mode

Under **Audio Mode Keys**.

| Key | Action | Mod Settings |
|---|---|---|
| `G` (hold, let go) | Place the emitter where you're aiming | **Place Emitter** |
| Hold `G` + scroll | Float the point along your view instead (up to 100 m) | |
| Hold `G` + middle-click | Call off the placing | |
| `T` | Test track on / off (needs AudioXL) | **Test Playback (Press)** |
| Hold `I` + scroll | Sound type (`auto` follows Garage's music setting) | **Emitter Type (Hold+Scroll)** |
| Hold `O` + scroll | Reverb | **Reverb (Hold+Scroll)** |
| Hold `P` + scroll | Reverb size | **Reverb Size (Hold+Scroll)** |
| Hold `U` + scroll | Reverb level, 0.05 per notch | **Reverb Level (Hold+Scroll)** |
| Hold `K` + scroll | EQ: Off, Warm, Muffled, Wall, Small Speaker, Thin | **EQ (Hold+Scroll)** |
| Hold `J` + scroll | Occlusion: Off, Subtle, Light, Normal, Heavy | **Occlusion (Hold+Scroll)** |
| Hold `H` + scroll | Gain, 0.1 to 1.0, 0.05 per notch | **Gain (Hold+Scroll)** |
| Hold any of the above + middle-click | Reset that setting | |
| `Delete` | Clear every setting and put the emitter back on the deck | **Clear Override (Press)** |

---

## Door Card mode

Under **Card Mode Keys**. What each one does is on the [Guide](GLC-Guide.md#door-card-mode).

| Key | Action | Mod Settings |
|---|---|---|
| `G` (hold, let go) | Place the card where you're aiming, facing you | **Place Card (Hold)** |
| Hold `G` + scroll | Float the point along your view instead (up to 100 m) | |
| Hold `G` + middle-click | Call off the placing | |
| `T` | Snap the card to the door you picked in Location | **Snap to Door (Press)** |
| Hold `R` + scroll | Facing, 5 degrees per notch | **Card Facing (Hold+Scroll)** |
| Hold `R` + middle-click | Face the camera | |
| Hold `Z` + scroll | Height, 5 cm per notch | **Card Height (Hold+Scroll)** |
| Hold `Z` + middle-click | Back to 1.6 m above the deck | |
| Hold `X` + scroll | Width, 10 cm per notch, 0.5 m at least | **Card Width (Hold+Scroll)** |
| Hold `X` + middle-click | Auto width | |
| Hold `I` + scroll | Lines: the next set | **Card Lines (Hold+Scroll)** |
| Hold `I` + middle-click | Garage's default lines | |
| `H` | Show or hide the card | **Show Card (Press)** |
| `Delete` | Take the card off the garage | **Clear Card (Press)** |

---

## Rebinding gotchas

- Capture, Next, Previous, Apply, Roll and FOV live under **Parts Mode Keys**, but Paths mode uses the same bindings. Rebind one and both modes change.
- **Mode Switch** and **Toggle Gridlines** are under Parts Mode Keys too, and they work in every mode.
- Keys only clash inside a mode. `R` is Range in Location mode, Roll in Parts and Paths and Facing in Door Card, and that's fine. Two bindings on the same key in the same mode isn't.
- A rebind takes effect straight away, even with GLC running.

---

## Other settings

Mod Settings, **Garage Location Creator**, **Behavior**:

| Setting | Default | What it does |
|---------|---------|--------------|
| Raycast Range | 15 m (1 to 50) | How far GLC looks for a floor when you carry the car, set the spawn, or place the emitter or door card. Also the furthest space detection measures |
| Show 2D Radius Indicator | Off | Draws a disc on the ground while you scroll a radius |
| Experimental Mode | Off | The car sticks to walls and ceilings while you carry it |
| Guideline Thickness | 2.0 (0.5 to 5.0) | Gridline thickness |
| Guideline Opacity | 0.75 (0.1 to 1.0) | Gridline opacity |
| Global Movement | Off | WASD moves along the world's axes instead of following where you look |
| Max Hints Per Column | 8 (4 to 24) | Hint rows before a hint panel wraps to another column |
| HUD Scale | 1.0 (0.3 to 1.0) | Size of the panels. Already adjusted for resolution |

**Debug Logging** (under Debug) adds verbose lines to GLC's log when you're chasing a problem.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GLC-Paths.md"><b>Location Creator: Paths Mode</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GLC-JSON-Reference.md"><b>Location Creator: JSON Reference</b></a></td>
</tr></table>

<!-- page-nav:end -->

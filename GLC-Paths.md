# Garage Location Creator: Paths Mode

Idle paths are the slow camera moves that play while the car sits on the deck. You record them here as keyframes: fly to a spot, capture, fly to the next, capture. Garage glides between them.

Paths come in two scopes. **Garage** paths belong to the garage and play for any car. **Vehicle** paths belong to one car and travel with it to every garage.

The banner calls this mode `Path Capture`.

---

## How Garage plays them

Worth knowing before you spend an evening on a 40-second masterpiece:

- **Each path gets 6 seconds.** Duration sets how fast the camera moves, but Garage cuts every idle path at 6 s by default and moves on. A 12-second path plays its first half. Keep durations at 6 or under.
- **The title path plays first**, then the rest.
- **Static garage paths always play.** A car with its own paths swaps out the garage's adaptive ones (an adaptive title stays), see [Adaptive](#adaptive).
- **Names have to be unique.** When a car path has the same name as one of the garage's, Garage plays the garage's and drops the car's. Give car paths their own names, or you'll wonder why one never plays.

The full rules are on [Garage Data](GC-Data.md#paths).

---

## The panel

| Row | What it shows |
|-------|--------------|
| Path | `[current/total]` |
| Name | The path's name, or `unnamed` |
| Keyframes | How many positions are captured |
| Duration | Playback time in seconds |
| Interpolation | Linear, Cubic or Hermite |
| Easing | On / Off |
| Title | On / Off |
| Adaptive | On / Off |
| Scope | Garage / Vehicle |
| Playback | Stopped / Playing |
| Target | Distance to the focus point, `[live]` while you hold `Z`, `Per key (N)` for a loaded path that focuses per keyframe, or `--` |

The camera's own rows (speed, FOV, roll and so on) show above it.

---

## Capturing keyframes

1. Fly to where the move should start.
2. **Press and release `X`.** You get `Captured position #1`.
3. Fly to the next spot, press `X` again. Repeat.

Each keyframe stores the camera position, yaw, pitch, roll and FOV. The first capture creates the path. A path needs at least 2 keyframes to preview or save.

There's no deleting a single keyframe, but `Ctrl` + `Z` takes the last one back.

### What's already there

Entering Paths mode loads what exists: the garage's paths when you're editing a saved garage, and your selected car's paths as Vehicle scope (your own saved copy, else what its mod ships). You land on the last of them. Capture now and the keyframes go on the end of that path, so press `E` first if you want a new one.

---

## Moving between paths

**`E`: next, or finish this one.** On the last path, `E` finishes it and starts a new empty path with the same scope. You get `Finalized: <name>`. It needs 2 or more keyframes to finish, so on a shorter one nothing happens. On any other path it moves to the next one.

Finishing an unnamed path names it `path_01`, `path_02` and so on. A path you named keeps its name.

**`Q`: previous path.** Wraps around to the last one.

---

## Path settings

All of these apply to the path you're on.

| Key | Setting | Default | Notes |
|-----|---------|---------|-------|
| Hold `O` + scroll | Duration | 6 s | 1 s per notch, 1 to 120. Hold `O` + middle-click resets to 6 |
| `I` | Interpolation | Linear | Cycles Linear, Cubic, Hermite |
| `U` | Easing | Off | Eases in at the start and out at the end, see below |
| `V` | Adaptive | Off | Garage paths only, see below |
| Hold `T` + middle-click | Title | Off | Makes this the title path |
| `J` | Scope | Garage | Garage or Vehicle, see [Scope](#scope) |
| `K` | Name | | Opens the name box |

### Interpolation

- **Linear** goes straight from keyframe to keyframe at a steady speed, so you see a change of direction at each one.
- **Cubic** takes the same straight lines but slows into and out of every keyframe.
- **Hermite** curves smoothly through the keyframes.

Preview them and keep whichever looks better. For an orbit around the car, Hermite almost always wins.

### Easing

Easing starts the whole move from a standstill and slows it to a stop at the end. Cubic does that at every keyframe, easing only at the two ends of the path. It's saved with the path and Garage plays it the same way.

It only works if the whole path fits in the 6 seconds. Past that, Garage cuts the path off before it slows down.

### Adaptive

This one is about how Garage places a **garage** path:

- **Off (static):** the path plays exactly where you recorded it, whatever car is on the deck. Right for most garages: you framed it in that room, you want it in that room.
- **On:** Garage treats the path as relative to the car, moves and scales it to fit whatever's on the deck, and drops it when that car brings its own paths.

Vehicle paths ignore this setting, even if the panel says On. They always move with the car.

### Title

The title path is the opening shot. Only one path in a set can be the title, so marking a new one unmarks the old (`Title: <name>`). Save without one and the first path gets it.

---

## Focus point

**Hold `Z`, aim at what should be in focus, let go.**

A yellow ball shows the point while you hold, on whatever's under the crosshair (up to 50 m, or 3 m ahead if there's nothing there). Scroll while holding `Z` to push or pull it along your view instead. When you let go it stays as a small yellow marker for that path, and the panel's Target shows the distance. Hold `Z` and middle-click to clear it.

You need a keyframe first, since there's no path to hang it on before that. If the path already has a point, holding `Z` starts the ball at the same distance.

### Why bother

With **Depth of Field** on, Garage keeps the focus on this point for the whole path. Without one it uses autofocus, which hunts, drifts and loves the wall behind the car. Put it on the body, a wheel, whatever the shot is about.

A path loaded from a file can focus per keyframe instead (the panel says `Per key`). Setting a point here replaces those.

---

## Scope

**Press `J`** to switch the current path between Garage and Vehicle. Vehicle scope needs a selected car that's registered with VehicleCore. Without one you get `No vehicle captured -- cannot set Vehicle scope`.

| Scope | Plays for |
|-------|-----------|
| Garage | Any car at this garage |
| Vehicle | This car, at every garage |

You can mix them in one session. A new path takes the scope of the one you just finished.

Garage paths are for garage authors: shots that show off the room. Vehicle paths are for car authors: shots built around one car's shape.

Garage moves a vehicle path to other garages by where the car was when you captured the first keyframe. So don't move the car in the middle of one. If you do, GLC warns you with `The car's moved since key 1, so Garage will play this path off the car`.

---

## Naming a path

**Press `K`**, type a name, click **CONFIRM**. The name shows in the panel, and it's the path's file name when it's saved.

A path still unnamed at save gets `garage_path_01` or `<vehicleId>_path_01` and so on. Anything in a name that isn't a letter, digit, `_`, `.` or `-` turns into `_`, and if two paths in a set end up with the same name, the second gets `_2`.

---

## Preview

**Press `T`** to play the current path with its duration, interpolation and easing. It loops until you press `T` again, and the camera goes back to the first keyframe.

With Garage's **Depth of Field** on, the preview uses the garage's lens and the path's focus point, so it looks like it will in the garage.

The preview plays the whole duration, even past 6 s. The garage won't.

Duration and easing change live while it plays. Capturing a keyframe, changing the interpolation, switching paths or deleting one stops it.

---

## Deleting a path

**Press `Delete`** to remove the current path and all its keyframes (`Deleted: <name>`). No confirmation, but `Ctrl` + `Z` brings it back.

The next path moves into its place (or the previous one, if you deleted the last).

---

## Roll and FOV

Roll and FOV are recorded with each keyframe, so set them before you capture. Switching to Location, Audio or Door Card levels the camera and puts the FOV back, so set them again when you come back.

| Key | Action |
|-----|--------|
| Hold `R` + scroll | Roll |
| Hold `R` + middle-click | Reset roll |
| Hold `F` + scroll | FOV |
| Hold `F` + middle-click | Reset FOV |

---

## Saving

Press `Enter`. The Path Capture line on the save screen counts the garage and car paths with 2 or more keyframes and names the title. **Save** writes them through Garage, one file per path:

- **Garage paths:** `red4ext/plugins/XUtils/data/Garage/garages/paths/<garage id>/<name>.json`
- **Vehicle paths:** `red4ext/plugins/XUtils/data/Garage/vehicles/<vehicleId>/paths/<name>.json`

Paths with fewer than 2 keyframes are left out.

Each set is saved whole: the folder ends up holding exactly the paths you have, so a path you deleted gets its file deleted too (backed up first as `.bak1`). Only sets you changed are written, and paths you didn't touch go back exactly as they were.

A new garage that lands within 10 m of an existing one takes that garage over, and its paths join yours instead of being wiped.

Vehicle paths in your user folder win over the ones your car mod ships. To ship them, use **Pack for Release** and copy `r6/scripts/<YourCarFolder>/data/paths/` out of the release folder ([For car authors](GLC-Guide.md#for-car-authors)).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GLC-Point-Cloud.md"><b>Location Creator: Point Cloud Mode</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GLC-Hotkeys.md"><b>Location Creator: Hotkeys</b></a></td>
</tr></table>

<!-- page-nav:end -->

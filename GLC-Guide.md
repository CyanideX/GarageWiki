# Garage Location Creator: Guide

Garage Location Creator (GLC) is how you make a garage without typing coordinates by hand. You fly a free camera around the spot, park a car where the service deck should be, point at a few things, and save. GLC hands it all to Garage, which picks the garage up straight away.

Everything happens in game. There's a panel with live values and hint panels with the keys for whatever mode you're in, so once you've done it once you can mostly leave this wiki closed.

**What you need:** Garage (and what it needs: XUtils, VehicleCore, Codeware, Mod Settings). AudioXL for the test track in Audio mode, which Garage uses for its music anyway. Shots and paths for a specific car also need that car to be registered with VehicleCore.

**Installing:** like any other mod. Vortex or MO2 handle it, or unzip it into the game folder by hand. It lands in `r6/scripts/GLC/` and `red4ext/plugins/AudioXL/sounds/GarageLocationCreator/`. Still got GLC 1.x installed? Do the steps in [Coming from the old GLC](#coming-from-the-old-glc) first.

---

## Your first garage in five minutes

A garage only needs a position and a name. Cameras, paths and audio are polish for later.

1. Drive a car to the spot and get out.
2. Hold `Ctrl` and click `Mouse4` (the side button on most mice). The free camera starts in Location mode.
3. Hold `G`, aim at the car, let go. The banner says `Selected: <car>`, and the car's position and heading are now the garage's.
4. Not parked quite right? Press `M` and the car follows your crosshair, sitting on whatever floor it's over. Scroll to turn it. Press `M` again to drop it.
5. Hold `P`, aim at the floor where V should stand, scroll to turn the marker, let go.
6. Press `Enter`, type a name, click **Save**.

You get `Saved <name>`, and that's it. Garage reloads the garage on the spot, so the map pin, the zones and the music are live without a restart.

That garage has no door, no size limits, default radii and default music. The rest of this wiki is about doing better than that.

---

## Starting and stopping

Hold `Ctrl` and click `Mouse4`. It starts when you let go of the button, so the click doesn't land in the camera. Do it again to stop, and the camera goes back to V. If another mod's free camera is already up, the combo does nothing until you close that one.

While GLC is on, V can't be hurt, nobody sees V, the cops leave you alone, the HUD is hidden and saving the game is locked. All of it goes back when you stop.

### Flying

`W` `A` `S` `D` to fly, `Space` up, `C` down, `Shift` for speed, and hold `Ctrl` for precision (slower movement and look, and finer steps when you turn the car, roll, zoom or push a focus point). Scroll with nothing held to change the camera speed, middle-click to reset it. **Global Movement** in Mod Settings makes WASD follow the world's axes instead of where you're looking.

Down is on `C` rather than `Ctrl` because `Ctrl` is precision, and sinking every time you wanted to be careful got old fast.

### Your work sticks around

Stopping doesn't throw anything away. Start again near the same spot and the car, door, spawn, shots and paths are all still there, for as long as the game's running. Loading a save keeps them too, but the car has to be picked again. Start more than 50 m away and you get `Previous location cleared (>50m away). Starting fresh.`

It only lives in memory, though. There's no autosave, so a crash or quitting the game loses anything you haven't saved. Save as you go. Saving again costs nothing.

### Editing an existing garage

Stand inside a garage's enter radius and start GLC. It loads that garage, says `Loaded: <name>`, and the save screen will update that garage instead of making a new one. Standing inside two at once, the nearest deck wins. Height doesn't count, so a garage a floor above or below still loads.

The car isn't picked for you. Hold `G` on a car if you want to move the deck, measure the space or capture shots.

If you were halfway through a new garage that you never saved and you start inside a different one, GLC keeps yours when you're nearer it. Otherwise it loads the saved garage and yours is gone: the banner says `Loaded: <name>. The unsaved garage you had was dropped`, and undo can't bring it back. Save before you wander into another garage's radius.

To switch one of your own garages off without deleting it, use the **Garages** tab in Garage's XOS window. Without XOS, delete its file from `red4ext/plugins/XUtils/data/Garage/garages/locations/`.

---

## What's on screen

- **Top left:** the Creator panel. It shows the current mode's values, plus the camera's (speed, FOV, roll and so on) in Parts and Paths mode.
- **Bottom left:** this mode's keys, under the mode's name.
- **Bottom right:** the camera and shared keys.

`Max Hints Per Column` and `HUD Scale` in Mod Settings change how they're laid out.

---

## Modes

Press `Tab` to switch. A banner tells you where you landed.

| Mode | Banner | What you do there |
|------|--------|-------------------|
| [Location](GLC-Location-Mode.md) | Location | Pick the car, park it, door, player spawn, size limits, radii |
| [Parts](GLC-Point-Cloud.md) | Parts Capture | One camera shot per part, for the parts menu |
| [Paths](GLC-Paths.md) | Path Capture | Idle camera paths that play while the car sits on the deck |
| [Audio](#audio-mode) | Audio Emitter | Where the garage music comes from and how it sounds |
| [Door Card](#door-card-mode) | Door Card | The sign with the garage's name that rises at the door |

The order is Location, Parts, Paths, Audio, Door Card, then back round. Parts only shows up with a car selected, and Door Card once the garage has a deck, from a picked car or a loaded garage.

Some keys work in every mode: `Enter` opens the save screen, `L` cycles the gridlines (Off, Crosshair, Thirds, Cinematic), `Ctrl` + `Z` undoes and `Ctrl` + `Y` redoes. The full list is on [Hotkeys](GLC-Hotkeys.md).

Location, Audio and Door Card have no roll or FOV keys, so switching to one of them levels the camera and puts the FOV back.

---

## Audio mode

Audio doesn't get its own page because there isn't much to it. Until you place it, the music plays from the deck with Garage's default sound, so skip this mode unless that sounds wrong.

1. Hold `G`, aim at where the speaker should be, let go. It lands on the surface you're aiming at, within the Raycast Range (`No target found` if there's nothing there). Scroll while holding `G` to float the point along your view instead (up to 100 m), or middle-click to call it off.
2. Press `T` to play GLC's test track from that spot. It loops until you press `T` again. Without AudioXL you get `AudioXL not installed`.
3. Hold a setting key and scroll to change it while the track plays. Hold the key and middle-click to put it back to Garage's default.

| Hold + scroll | Setting | Options |
|---------------|---------|---------|
| `I` | Type | `auto` (follows Garage's **Follow Game Music Volume**) or one of AudioXL's sound types |
| `O` | Reverb | Factory Medium by default. Room, Interior, Elevator, Factory, Megabuilding Corridor, Metro Station, Boomy, Exterior and a few more, or None |
| `P` | Reverb size | Small, Medium, Large. Some reverbs only come in one size |
| `U` | Reverb level | 0 to 1, in 0.05 steps |
| `K` | EQ | Off, Warm, Muffled, Wall, Small Speaker, Thin |
| `J` | Occlusion | Off, Subtle, Light, Normal, Heavy. How much walls muffle it |
| `H` | Gain | 0.1 to 1.0, in 0.05 steps. It can only turn the music down |

`Delete` throws the whole lot away: every setting back to default and the emitter back on the deck.

The test track plays the way Garage would: at **Garage Music Volume** times your gain, with **Reverb Amount**, **Wall Occlusion** and **Garage EQ** from Garage's music settings applied. So what you hear is close to what players get, as long as your settings are close to theirs.

The spheres show how far it carries: the small one is the emitter, the 2 m one pulses with the test track, cyan is where the music starts to fade (about 50 m) and magenta is where it's gone (about 60 m). Lines behind walls or under the floor turn red and dashed.

---

## Door Card mode

A door card is the sign Garage puts up at a garage: the garage's name in big letters, with its tier, its status and a cash bar under it. It rises out of the ground as the player crosses the enter radius, sinks when they walk off, and stays down once they've gone in, until the next approach. It only shows from the front, so nobody has to read it backwards. Players can switch cards off with **Door Cards** under **Mod Settings > Garage > General**.

A garage without one is fine. Garage only puts a card up where the file says where it goes.

Everything here shows live. While you're in the mode Garage draws the card where it'll stand, already up, and hides the garage's real one. The preview shows even with Door Cards switched off.

1. Put the card somewhere, one of two ways:
   - **Snap it to the door.** Pick the door in [Location mode](GLC-Location-Mode.md#targeting-the-door) first, then press `T` here. The card goes 0.6 m out from the door on the outside, 1.6 m above the deck, square to the door and 90% of its width. A door that isn't streamed in gets `The door isn't loaded yet, fly closer`.
   - **Place it by hand.** Hold `G`, aim, let go. The bottom middle of the card lands where you aim, 10 cm back off the wall, facing you. Scroll while holding `G` to float it along your view instead (up to 100 m), or middle-click to call it off.
2. Hold a key and scroll to adjust it. Hold the key and middle-click to put that one back.
3. Save as usual. The save screen shows `Door card:` and where it stands.

| Hold + scroll | Setting | Per notch | Middle-click |
|---------------|---------|-----------|--------------|
| `R` | Facing | 5 degrees | Turns it to face the camera |
| `Z` | Height | 5 cm | Back to 1.6 m above the deck |
| `X` | Width | 10 cm, down to 0.5 m | Auto |
| `I` | Lines | The next set below | Garage's default |

Width is the widest the card gets. Past that the whole card scales down, title included. Auto means no limit. Scrolling up from Auto starts at the width the preview has, so the card has to be showing first.

The lines go under the name, top to bottom:

| Set | What's on it |
|-----|--------------|
| Tier, status, cash | Garage's default. The tier with the status beside it, then the cash bar |
| Tier, status | Just the top line |
| Tier, status, cash, takes | The default plus a bottom line with the district and the highest car tier it takes (`Takes: Any car` with no limit) |
| Region, takes, cash | The district and the highest car tier it takes, then the cash bar |
| Cash | Just the cash bar |

The status is blank most of the time. It says `Sale pending` while the player has a car listed there, and goes red with `Locked` or `Cooldown` and the time left when the garage's shut. Lines written into the file by hand show as `From the file` until you scroll.

`H` shows or hides the card, and `Delete` takes it off the garage altogether.

---

## Saving

Press `Enter` in any mode. The save screen shows:

- **Garage name**, with `Saves as <id>` under it. The id is the name in lowercase, spaces and dashes turned into underscores, anything else that isn't a letter or digit dropped. `Joe's Garage 2` saves as `joes_garage_2`.
- **Location:** district, deck position, radii, and whether there's a door, a spawn and size limits.
- A line for each mode with something to save: shots per car, how many garage and car paths and which is the title, a placed audio emitter, a door card.

Then three buttons:

| Button | What it does |
|--------|--------------|
| **Save** | Writes the garage through Garage. It's live at once |
| **Pack for Release** | Writes the files a mod would ship to a separate folder. Garage's copy doesn't change. See [below](#pack-for-release) |
| **Cancel** | Closes the screen. A name you typed but didn't save goes with it |

A few things worth knowing:

- **A loaded garage keeps its id.** Rename it all you like, it still saves to the same file, so its paths and shots stay attached.
- **Two garages can't share an id.** Type a name another garage already has and the save screen says so, and Save refuses until you pick another.
- **Two garages can't sit within 10 m of each other.** A new garage whose deck lands within 10 m (flat) of an existing one saves over that one, under its id. The save screen warns you first with `Within 10 m of <name>, so saving updates that garage`.
- **Saving at a shipped garage makes your own copy.** Load one of Garage's garages and save, and your copy wins over Garage's from then on, updates included. Delete your file from `red4ext/plugins/XUtils/data/Garage/garages/locations/` to go back.
- **Only what changed gets written.** Shots and paths you didn't touch stay as they are, so a car mod's cameras don't get frozen into your folder just because you saved near one.

Save won't go without a position (`Nothing to save yet: pick or place a car first`) or a name (`The garage needs a name`). If a mode's files fail to save after the location did, you get `Saved the location, but ...` with what went wrong.

Where everything ends up, and what's in it, is on the [JSON reference](GLC-JSON-Reference.md).

### Pack for Release

Save writes to your own data folder, which is right for playing but no good for sharing. **Pack for Release** writes the same garage the way a mod ships it, into `red4ext/plugins/XUtils/data/GarageLocationCreator/release/<id>/`:

```
release/<id>/r6/scripts/Garage/data/garages/locations/<id>.json
release/<id>/r6/scripts/Garage/data/garages/paths/<id>/<path>.json
release/<id>/r6/scripts/Garage/data/garages/clouds/<id>.json
release/<id>/r6/scripts/<YourCarFolder>/data/cloud.json
release/<id>/r6/scripts/<YourCarFolder>/data/paths/<path>.json
```

Each line only shows up if there's something for it. Zip the `r6` folder and that's your mod. Packing again writes over the same files but never deletes any, so clear the folder first if you removed a path.

Unlike Save, Pack writes everything GLC has, changed or not: every captured shot and every path with 2 or more keyframes, including the ones it loaded from the car's mod.

Pack doesn't save anything to Garage. If you want to play the garage yourself as well, Save too.

---

## Undo and redo

`Ctrl` + `Z` undoes the last change and `Ctrl` + `Y` redoes it, up to 200 steps. The banner says what it undid. That covers everything you do to the garage: the car you picked and where it sits, the door, spawn, radii and space, every shot, every keyframe and path setting, deleted paths, audio and the door card. Saving doesn't wipe it, but loading another garage starts it fresh.

---

## The full workflow

1. **Location mode:** park the car on the deck. `G` to select, `M` to move, scroll to turn.
2. Hold `T` and aim at the door to capture it (skip if there's no door).
3. Hold `P` to set the player spawn.
4. Tap `B` to measure the space around the car and set size limits.
5. Hold `I` / `O` and scroll to size the radii.
6. **Parts mode:** `E` / `Q` to pick a slot, frame the shot, hold and release `X` to capture.
7. **Paths mode:** release `X` at each keyframe, `E` to finish a path and start the next.
8. **Audio mode** if the music needs work.
9. **Door Card mode:** `T` to snap the card to the door, or hold `G` to place it.
10. `Enter`, name it, **Save**.

---

## For car authors

Shots and car paths belong to your car, not the garage. Save puts them in the player's folder (`red4ext/plugins/XUtils/data/Garage/vehicles/<vehicleId>/`), which wins over what your mod ships, so it's fine for testing but not where they should end up.

The easy way to get them into your mod:

1. Start GLC inside any garage, so you're editing that one instead of making a new one.
2. Pick your car with `G` and capture the shots and the Vehicle scope paths.
3. Open the save screen and click **Pack for Release**.
4. Take `release/<garage id>/r6/scripts/<YourCarFolder>/` and copy its `data` folder into your mod. Ignore the garage's files next to it.

`<YourCarFolder>` is whatever your car passes to `.Data("...")`, see [Advanced Vehicle](Example-Advanced-Vehicle.md). If you used Save while testing, delete your car's folder under `vehicles/` afterwards, or you'll keep seeing your test copy instead of what you ship.

Two things to watch:

- **Picking your car moves that garage's deck onto it.** Only GLC's copy, and Pack leaves Garage alone, so that's harmless. Hit Save as well and the garage moves for real, so park on the deck first if you're going to.
- **Some garages have shots of their own**, and Parts mode fills your empty slots from them. The banner tells you (`Loaded 20 positions (6 from this garage)`), and those go out with your car unless you capture over them. Start at a garage without its own shots if you'd rather not.

---

## Coming from the old GLC

GLC 2.0 isn't a CET mod any more, and it saves through Garage instead of writing its own export files.

It's a different mod under the hood, and a manual install doesn't take 1.x out. Vortex and MO2 do that for you when you update. If you installed by hand:

1. Copy `bin/x64/plugins/cyber_engine_tweaks/mods/GarageLocationCreator/data` into `red4ext/plugins/XUtils/data/Garage/import/` first, so Garage can bring your old garages, paths and shots over. Same for `GarageCore/data` if you still have it.
2. Delete `bin/x64/plugins/cyber_engine_tweaks/mods/GarageLocationCreator/`.
3. Delete `r6/scripts/GarageLocationCreator/`.
4. Delete `r6/input/garageLocationCreator.xml`.

Leave them in and 1.x's scripts break the script compile against 2.0, and the old CET mod keeps loading too.

What's different:

- **Same keys.** The settings kept their names, so your rebinds carry over.
- **No username, no EXPORT ALL.** One garage per file, named after its id, and Save writes everything that changed.
- **No restart after saving.** Garage reloads the garage straight away.
- **No more autosave files or `_1`, `_2` exports.** Undo took their place, so save as you go.
- **Old exports and location files** don't load as they are. Garage converts them, see [Converting old files](GC-Data.md#converting-old-files).

---

See each mode's page for the details:
- [Location mode](GLC-Location-Mode.md)
- [Parts mode](GLC-Point-Cloud.md)
- [Paths mode](GLC-Paths.md)
- [Hotkey reference](GLC-Hotkeys.md)
- [JSON reference](GLC-JSON-Reference.md)

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GC-Data.md"><b>Garage: Data</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GLC-Location-Mode.md"><b>Location Creator: Location Mode</b></a></td>
</tr></table>

<!-- page-nav:end -->

# Garage Data

Everything Garage knows about its garages comes from JSON files: where each garage is, where the camera goes, and which paths it flies while the player browses. This page covers where those files live, who wins when two say different things, and what goes in them.

In short: one garage per file, keyed by its `id`. Cameras and paths are XUtils 2 v3 files with Garage's extras tucked under `app.garage`. Files from GarageCore 1.x get converted when you drop them in an import folder, see [Converting old files](#converting-old-files).

---

## Where files live

| Root | Path | Who puts files there |
|------|------|----------------------|
| Shipped | `r6/scripts/Garage/data/` | Garage itself, and garage packs that drop their files in |
| User | `red4ext/plugins/XUtils/data/Garage/` | The player, and anything saving through Garage, like [Garage Location Creator](GLC-Guide.md) |
| Car mods | `r6/scripts/<Folder>/data/` | A car's own cameras. `<Folder>` is whatever the car's schema passes to `.Data("...")` |

Shipped and user share one layout:

```
garages/locations/<id>.json          one garage
garages/clouds/<id>.json             that garage's camera positions (optional)
garages/paths/<id>/<name>.json       that garage's idle paths (optional)
defaults/cloud.json                  camera positions for a garage with none of its own
defaults/paths/<name>.json           idle paths for a garage and car with none of their own
defaults/bbox.json                   hand-measured car sizes
paint/banned_looks.json              looks Swap never offers
paint/colors.json                    swatch colors for paints a car's schema gives none
addons/prices.json                   the economy's rates and the tiers
vehicles/<vehicleId>/cloud.json      user root only: overrides a car mod's cloud
vehicles/<vehicleId>/paths/*.json    user root only: overrides a car mod's paths
garages/switches.json                user root only: garage packs the player switched off
```

A car mod ships `data/cloud.json` and `data/paths/<name>.json` in its own folder, same formats.

### Who wins

| What | Rule |
|------|------|
| Locations | Matched by `id`, not file name. The user's file replaces a shipped one with the same id, and the log says so. Two shipped files with the same id: the later file name wins, with a warning |
| A garage's cloud | The user's `garages/clouds/<id>.json`, else the shipped one |
| A garage's paths | If the user's `garages/paths/<id>/` has any files, those are the garage's paths and the shipped ones are skipped. They don't mix |
| A car's cloud and paths | The user's `vehicles/<vehicleId>/`, else the car mod's own `data/` |
| `addons/prices.json`, `paint/banned_looks.json`, `paint/colors.json` | They stack: the shipped file, then drop-ins, then the user's. See below |
| `defaults/*`, `bbox.json` | Shipped only |

A garage pack is just files in the shipped root. Give them names nobody else uses: two packs with the same file name overwrite each other on disk, whatever the ids say.

### Switching garages off

Players can take any garage out of the game. An off garage has no map pin, rings, door, door card or music. A switch flipped while a garage is open waits until it closes. Where the switch lives depends on whose garage it is:

| Garage | Its switch |
|--------|------------|
| Garage's own | **Mod Settings > Garage Locations**, one row each. Also in the **Garages** tab of Garage's XOS window |
| The player's own (user root) | The Garages tab in XOS, which saves `"enabled": false` into the garage's file |
| A garage pack's | The Garages tab in XOS, which keeps a list of them in the user root's `garages/switches.json` |

Leave `enabled` out of a pack's files. It's checked before any switch, so a pack garage shipped with `"enabled": false` can't be switched back on.

### Prices, tiers and paint stack

These three don't get replaced whole. Garage reads its own file, then every drop-in in the folder named like it (in file name order), then the user's copy, each on top of the last:

| File | Drop-ins | User's |
|------|----------|--------|
| `data/addons/prices.json` | `data/addons/prices/*.json` | `addons/prices.json` |
| `data/paint/banned_looks.json` | `data/paint/banned_looks/*.json` | `paint/banned_looks.json` |
| `data/paint/colors.json` | `data/paint/colors/*.json` | `paint/colors.json` |

Drop-ins go in Garage's own folder (`r6/scripts/Garage/data/...`), so a mod ships them there. A layer only needs what it changes:

- Objects merge key by key.
- A list of entries that each have a `name`, `tier`, `tag` or `match` merges by that: an entry with the same one changes the earlier entry, a new one is added on the end. The tiers, price rules and colors work like that.
- Anything else replaces what was under it.

So a user file that only makes Hyper labor pricier is:

```json
{ "tiers": [ { "name": "Hyper", "feeMultiplier": 2.0 } ] }
```

A new tier only needs a `name` and what's different from Standard. It takes the rest from Standard. Every number is range-checked after the layers merge, and one that's out of range is dropped with a warning in the log, so the default stands.

`banned_looks.json` hides looks from Swap. `looks` names whole looks, `contains` bans any look with that text in its name (`"damage"`, `"burnt"` and the wreck stages), and `"rules": { "quests": true }` bans looks with a quest label like `q101` or `sq011` in them. Each entry is a switch, so a layer can set one `false` to lift what a layer under it banned:

```json
{ "contains": { "junk": false } }
```

### When they're read

Locations, `prices.json`, `banned_looks.json` and `colors.json` are read at every save load. The shipped copies and drop-ins are read once per game, since they can't change while it's running, so only the user's copies pick up an edit on a load. Clouds and paths are read the first time a garage or car needs them, and forgotten at the next load. So after editing a user file by hand, load a save to see it. Anything saved through `GarageData` reloads straight away.

### Broken files

A location file that doesn't parse or is missing a required field is skipped, with one line in Garage's log saying which file and why (`skipping my_garage.json: it has no deck.yaw`). Same for a `format` that isn't `garage.location`, or a `version` from a newer Garage. Everything else carries on.

A cloud or path that isn't a valid v3 file is refused by XUtils and left out. A garage or car left with no usable cloud falls back to the next one in line. A car mod still shipping the old `data/pointCloud.json` gets the generic camera, and Garage's log names the mod.

Logs are in `red4ext/plugins/XUtils/logs/Garage.log`.

---

## The location file

One garage, `garages/locations/<id>.json`. Here's a whole one, from the shipped Sunset Auto:

```json
{
    "format": "garage.location",
    "version": 1,
    "id": "sunset_auto",
    "name": "Sunset Auto",
    "region": "Red Peaks",
    "deck": { "x": 1714.6, "y": -753.86, "z": 50.09, "yaw": 104.4 },
    "zone": { "enter": 28, "exit": 11.5, "service": 9.2, "arrival": 2, "events": true },
    "door": { "nodeRef": "", "entityHash": "8637817427283168016" },
    "limits": { "width": 2.76, "length": 6.22, "height": 1.9 },
    "playerSpawn": { "x": 1716.604, "y": -755.504, "z": 49.792, "yaw": 44.723 },
    "audio": { "x": 1714.512, "y": -757.447, "z": 51.316, "type": "auto", "gain": 1,
               "reverb": "revb_interior_factory_medium__medium", "reverbLevel": 0.35, "lowPass": 0, "highPass": 0,
               "occlusion": true, "occlusionHz": 1200, "occlusionLevel": 0.9, "playlist": "pool" },
    "economy": { "tier": "Standard", "serviceMultiplier": 1, "maxVehicleTier": "", "maxPool": 0,
                 "cooldownMultiplier": 1, "saleDelay": { "min": 0, "max": 0, "multiplier": 1 },
                 "region": "Badlands" },
    "camera": { "idleShake": "breathe", "partViewShake": "drift", "maxIdleSeconds": 6 },
    "card": { "at": { "x": 1706.93, "y": -755.8, "z": 50.51, "yaw": -75.89 }, "width": 3.2 },
    "app": {}
}
```

Only `id`, `name`, `region` and `deck` (with all four of x, y, z and yaw) are required. Leave anything else out and it takes the default below.

### Top level

| Field | What it does |
|-------|--------------|
| `format`, `version` | `"garage.location"` and `1` |
| `id` | The garage's id. Its cloud is `garages/clouds/<id>.json` and its paths are in `garages/paths/<id>/`, so keep them matching. Use it as the file name too |
| `name` | Shown on the map and in messages. Two garages can share a name, the id is what counts |
| `region` | Shown after the name ("Your nearest CYX Garage is Sunset Auto in Red Peaks (40 m)"). Just text. The economy's district is `economy.region` |
| `enabled` | `true`. `false` takes the garage out of the game. On the player's own garages it's what their off switch saves, see [Switching garages off](#switching-garages-off) |
| `app` | Yours. Garage doesn't read it, and keeps it when it saves the file. So does any other section it doesn't know |

### deck and playerSpawn

`deck` is where the car parks: `x`, `y`, `z` and `yaw` in degrees. The rings below are measured from it, flat, so height doesn't count.

`playerSpawn` is where V stands while the garage's open. It needs all four fields, half of one counts as none. Without it, V goes beside the car on whichever side they were nearer.

### zone

| Field | Default | What it does |
|-------|---------|--------------|
| `enter` | 30 | Outer ring. A garage with a door starts opening it here, and the door card rises |
| `exit` | 15 | Inside it V's at the garage: the hold prompt shows and works from anywhere in it. Past it, V counts as gone |
| `service` | 80% of `exit` | Garage looks for the car inside this. Never under 2 m |
| `arrival` | 2 | How close the car has to be to the deck to get in |
| `events` | `true` | `false` leaves the garage out of proximity altogether: no rings, no prompt, no door, no card. The map pin and the music stay |

The rings have to nest, `enter` > `exit` > `service` > `arrival`. Garage fixes ones that don't and logs it: a `service` at or past `exit` comes in to 1 m inside it, and with a door, an `exit` at or past `enter` does the same.

### door

| Field | What it does |
|-------|--------------|
| `nodeRef` | The door's world node path from WolvenKit (starts with `$/`) |
| `entityHash` | The door entity's hash, **as a string**. It's too big for a JSON number, which would quietly lose digits |

Either one makes it a door garage. Leave both empty for none.

The door opens as V crosses the enter ring and closes once V's back out past the exit ring. A garage that's banned V seals its door until the ban's lifted. The seal lives in the save, so before uninstalling Garage run `Game.GarageUnsealAllDoors()` in CET's console. A door that isn't streamed in can't be reached: the log says how many are left, so go nearer and run it again.

A mod that ships its own door, with its own quest logic in an archive, registers it from code instead. Call it from your system's `OnAttach`:

```swift
DoorController.Get().RegisterDoor(n"my_garage", "$/path/to/door", n"my_garage_door");
```

It's in `Garage.World`. It wins over the file's door and follows the same rings, so the garage needs `zone.events` on. Garage sets your quest fact before it moves the door, so your archive sees it even while the door isn't streamed in: 3 open, 4 closed, 1 sealed, 0 unsealed.

### limits

`width`, `length` and `height` in meters. 0 or missing means no limit. A car that's too big gets turned away with its sizes listed, unless the player turned off **Enforce Garage Size Limits** in XOS. `height` is ceiling height above the car's origin, and Garage works out the car's own floor from there.

### audio

The music emitter. Without AudioXL none of it does anything. The music starts when V gets within 80 m of it and stops past 95 m, whatever the garage's rings are.

| Field | Default | What it does |
|-------|---------|--------------|
| `x`, `y`, `z` | the deck | Where the music comes from |
| `type` | `"auto"` | AudioXL routing type. `auto` is `axl_music_3d` with the player's **Follow Game Music Volume** on, `mod_sfx_occlusion` with it off |
| `gain` | 1 | Only turns this garage down: anything over 1 counts as 1, and so does 0 or less |
| `reverb` / `reverbLevel` | `revb_interior_factory_medium__medium` / 0.35 | AudioXL reverb bus and how much of it. `""` or `"None"` for no reverb |
| `lowPass` / `highPass` | 0 / 0 | This garage's EQ, 0 for off |
| `occlusion`, `occlusionHz`, `occlusionLevel` | true, 1200, 0.9 | Muffling through walls |
| `playlist` | `"pool"` | `pool` draws from every installed music pack. A pack's playlist name plays only that pack, and falls back to the pool while that pack isn't installed |

### camera

| Field | Default | What it does |
|-------|---------|--------------|
| `idleShake` | `"breathe"` | Shake preset while the idle paths play. Empty for none |
| `partViewShake` | `"drift"` | Shake preset while looking at a part. Empty for none |
| `maxIdleSeconds` | 6 | Longest one idle path plays before the next. The player's Idle Shot Length in XOS (6 unless they changed it) caps it, whichever's lower wins |

### economy

How the garage does business. Every field is optional.

| Field | Default | What it does |
|-------|---------|--------------|
| `tier` | `"Standard"` | A row of `prices.json`'s `tiers`. It sets the garage's markup on everything V buys there, its loyalty discount cap, the cash it starts with, how long its buyers take, the shop it runs day to day, and what share of a list price it pays for Sell Now |
| `region` | `"Heywood"` | A row of `prices.json`'s `regions`: how many customers the shop gets, how much they spend, and which car tiers sell well there. An unknown name warns once and gets Heywood's |
| `serviceMultiplier` | 1 | Times the labor fees and repair prices here. 0 to 100 |
| `maxVehicleTier` | `""` | Turns away cars ranked above this tier (`Standard`, `Classic`, `Sport`, `Premium`, `Exotic`, `Hyper`, lowest first, with `Muscle` level with `Sport`). Empty takes anything. The ranks are in `prices.json`'s `tiers` |
| `maxPool` | 0 | The shop's float: its cash starts here and the days earn and spend around it. 0 rolls one between the tier's `minFloat` and `maxFloat`. It's only rolled again when `tier` or `maxPool` changes, and the cash stays where it was |
| `cooldownMultiplier` | 1 | Times the Cooldown a claim or stolen sale starts here. 0 to 10, and 0 counts as 1. The Quick lockdown doesn't use it |
| `saleDelay` | | How long a listing waits for a buyer, in game seconds. With `min` and `max` both over 0, the wait is rolled between them. Otherwise it's the garage tier's `baseSaleDelay` times the car tier's `saleDelayPct`, give or take a bit, times `multiplier` |

Whichever way the wait starts, demand for that car here and how busy the shop is move it, then it's kept between `saleDelayMin` and `saleDelayMax` from `prices.json` (an hour to four days), then the player's Street Economy and Instant Buyers have their say. The roll is fixed for the day, so reopening the Sell screen doesn't fish up a shorter wait.

A field that's out of range is dropped with a warning in the log, so its default stands.

### card

The door card: the garage's name in big letters with a line or two under it, standing in the world at the door. It rises out of the ground as V crosses the enter ring and sinks when V leaves. Once V goes in it stays down until V's left the enter ring and comes back. It only shows from the front, so nobody reads it backwards from inside. Players can turn every card off with **Door Cards** in Mod Settings.

| Field | Default | What it does |
|-------|---------|--------------|
| `at` | none | `{ "x", "y", "z", "yaw" }`: the bottom middle of the card. `yaw` is the way V faces while reading it, so usually into the garage |
| `onDoor` | `false` | With no `at`, stands the card 0.6 m off the door, 1.6 m above the deck, square to it. Only set it once you've seen it looks right on that door |
| `width` | 0 | The widest the card gets, in meters. Anything wider scales the whole card down. 0 means 90% of the door with `onDoor`, otherwise no limit |
| `lines` | tier and status, then cash | The rows under the name, top first |
| `show` | `true` | `false` for no card here |

No `at` and no `onDoor` means no card. The card also needs the garage's rings, so `zone.events` has to be on.

Each row in `lines` is `{ "left": "...", "right": "..." }`, and each side is one of these:

| Key | Shows |
|-----|-------|
| `tier` | The garage's tier, "Tier: Standard" |
| `status` | Locked or Cooldown with the time left, or Sale pending. Nothing while the garage's open for business |
| `cash` | The shop's cash against its float, with a bar. It takes the whole row |
| `region` | The file's `region` text |
| `loyalty` | V's loyalty discount here |
| `cred` | V's Street Cred |
| `takes` | "Takes: Any car", or the `maxVehicleTier` |

A row with nothing to show on either side is left out. The default is:

```json
"lines": [ { "left": "tier", "right": "status" }, { "left": "cash" } ]
```

---

## Clouds and paths

Both are XUtils 2 v3 files, exactly as XUtils writes them (`"version": 3`). XUtils' API docs, section 13, have every field. Garage keeps its own extras under `app.garage`, which XUtils never reads and always writes back. A position can be written `[x, y, z]` or `{ "x": 0, "y": 0, "z": 0 }`, XUtils reads both.

### Clouds

A cloud is the named camera positions used while the player browses parts: `default`, `checkout`, `explode`, and one per slot like `hood` or `bumper_front`. Case doesn't matter, Garage lowercases the names.

| `app.garage` field | What it does |
|--------------------|--------------|
| `frame` | `{ "center": [x, y, z], "yaw": 90, "halfHeight": 0.7 }`: where it was captured, so Garage can move it onto the car on the deck. Without one it uses the cloud's own `center` and `box` |
| `slots` | `[{ "id": "hood", "maps": ["hood", "hood_vents"] }]`: which categories look at which position. Mostly for a garage or default cloud, a car's slots belong in its schema, which wins |

`center` is the middle of the car's box where it was captured, not the floor under it: its z is the floor plus `halfHeight`. For a car's own cloud, Garage puts that point `halfHeight` above the floor on the deck, so a wrong one lifts or sinks every shot. Garage Location Creator writes it for you.

Which cloud a visit gets: the car's own, else the garage's, else `defaults/cloud.json`. A car's own cloud moves rigidly with the car. A garage or default cloud also gets scaled to the car's size and pushed clear of its body. Either way, a shot that would end up in a wall gets pulled in, and nothing goes under the floor.

A cloud doesn't need every position. A missing one falls back to a related one where Garage knows one, then to `default`, so always have a `default`. `explode` falls back to `checkout`, and so does `doors`, the camera for a car's door styles. [Garage camera](VC-Getting-Started.md#garage-camera) has how a category picks its position.

### Paths

Idle paths are what the camera flies while nobody's touching anything. One path per file. The file name, minus `.json`, is the path's name, and it's what a service's [`TimelinePreset`](GC-Services.md#garageservice) asks for.

| `app.garage` field | Type | What it does |
|--------------------|------|--------------|
| `name` | String | The file name without `.json`. Garage fills it in on load and writes the file under it on save |
| `title` | Bool | Plays first. See [the title path](#the-title-path) |
| `adaptive` | Bool | Garage paths only. An adaptive path is moved and scaled onto the car. A static one plays exactly where it was recorded |
| `shake` | `{ "intensity": 1, "frequency": 1 }` | Scales the garage's `idleShake` for this path |
| `focus` | `{ "point": [x, y, z] }` or `{ "keys": { "<key id>": [x, y, z] } }` | Where depth of field stays sharp. It never aims the camera, the path's own rotations do that |
| `frame` | `{ "center": [x, y, z], "yaw": 90, "halfHeight": 0.7 }` | Where it was recorded, for paths that get moved. Without one it takes the cloud's |

Which paths a visit gets:
1. The garage's static paths, always.
2. The garage's adaptive paths flagged `title`, always.
3. Plus the car's own paths if it has any.
4. Otherwise the garage's other adaptive paths.
5. Otherwise `defaults/paths/`.

A car's paths always move with the car, `adaptive` or not. If two paths share a name, only the first one in that order plays.

### The title path

A path with `"title": true` plays first on every visit, then the rest shuffle (or play in order if the player turned off **Shuffle Idle Paths**). It doesn't come back round when the camera returns to idle during the same visit.

Only one title plays. With several flagged, the first one in line gets it and the others join the shuffle.

With none flagged, the first path in line opens the visit the same way. That's the garage's first static path by file name, if it has any. A visit with only one path just loops it, since a title with nothing after it would play once and stop.

---

## defaults/bbox.json

Hand-measured sizes for cars the measuring gets wrong, in meters:

```json
{
    "Vehicle.v_delamain_taxi": { "half": [1.158, 2.88, 0.715], "offset": [0, -0.139, 0.345] },
    "model:Vehicle.Type66": { "half": [1.221, 2.655, 0.769], "offset": [0, 0, 0.3506] }
}
```

- `half` is half the width, length and height. `offset` is the box's middle from the car's origin.
- A key is a vehicle record, or `model:` plus a model record, which every variant of that model shares. The car's own record beats its model.
- Garage can't match on part of a record's name anymore: without CET a record id can't be turned back into text. That's what `model:` is for.

A size here wins over the car schema's `.Box(...)`, which wins over measuring. It's used for camera placement and for the size limits. Shipped only, so this one's for Garage's own list.

---

## From code

`GarageData` (`Store/GarageData.reds`, module `Garage.Data`) is the same API Garage uses itself. Get it with `GarageData.Get()`, which is null until Garage's service is up.

| Function | What it does |
|----------|--------------|
| `GetLocations()` / `GetLocation(id)` | Every garage, or one by id. Null if there's none |
| `FindNearest(pos, opt maxDistance)` | The garage whose deck is closest, within `maxDistance` if you give one |
| `Section(id, key)` | A part of the file Garage has no class for, like `app` |
| `IsUser(id)` | True when the garage came from the user root |
| `SaveLocation(location, opt source)` | Writes to the user root and reloads that garage. A new id within 10 m (flat) of an existing garage takes that garage's id, so a re-export replaces it. Sends `Garage.LocationImported` with your `source` |
| `TakeoverId(deck)` | The garage a new save with its deck here would replace, `n""` for none. For warning someone before they save |
| `LocationJson(location)` | The JSON `SaveLocation` would write. Sections Garage has no class for come from the file the garage was read from, but a field you set to null (`door`, `limits`, `playerSpawn`, `card`) stays cleared |
| `SaveId(location)` | The id `SaveLocation` would save it under |
| `GetGarageCloud(id)` / `GetDefaultCloud()` / `GetVehicleCloud(vehicleId)` | Clouds, picked as above |
| `GetGaragePaths(id)` / `GetDefaultPaths()` / `GetVehiclePaths(vehicleId)` | Paths, picked as above |
| `SaveGarageCloud(id, cloud)` / `SaveVehicleCloud(vehicleId, cloud)` | Write to the user root |
| `SaveGaragePaths(id, paths)` / `SaveVehiclePaths(vehicleId, paths)` | Write the whole set to the user root, one file per path under its `app.garage.name`. Files the set doesn't have are deleted, so an empty set clears the folder. If one write fails, the ones before it are put back |
| `WriteUser(path, json)` | Any file in the user root, backed up first. No reload, so call `InvalidateCache` after |
| `InvalidateCache(opt id)` | Forgets cached clouds and paths for one garage or car, or all of them |
| `GetBox(record)` | A car's `bbox.json` entry, or null |
| `GetLensRequest()` | Garage's depth of field, for a tool showing a garage camera outside a visit. Null with **Depth of Field** off. `End()` it when you're done |

Every save returns a `GarageSaveResult`: `ok`, `path`, `error`, plus `id` and `replaced` for a location. Saves keep the last three versions as `.bak1` to `.bak3`, deleted path files included.

Adding a garage from code takes a name, a region and a deck. Everything you leave unset takes its default when Garage reads it back:

```swift
let location: ref<GarageLocation> = new GarageLocation();
location.id = n"my_garage";
location.name = "My Garage";
location.region = "Watson";
let deck: ref<GarageSpot> = new GarageSpot();
deck.x = 1200.5;
deck.y = -450.3;
deck.z = 12.0;
deck.yaw = 90.0;
location.deck = deck;
let result: ref<GarageSaveResult> = GarageData.Get().SaveLocation(location, "my-addon");
// result.id is the id it went under, result.replaced the garage it took over, if any
```

It lands in the player's own folder and stays there after your mod's gone, which is right for a tool like Garage Location Creator. To ship garages with a mod, ship the files in the shipped root as a garage pack.

---

## Converting old files

GarageCore 1.x kept your garages in CET's folder, and Garage 2.0 only reads its own. Garage converts them for you, you just have to hand them over:

1. Copy `bin/x64/plugins/cyber_engine_tweaks/mods/GarageCore/data` and, if you used GLC, `bin/x64/plugins/cyber_engine_tweaks/mods/GarageLocationCreator/data` into `red4ext/plugins/XUtils/data/Garage/import/`. Do it before you remove CET or the old mods, since they take those folders with them.
2. Load a save. A banner says how many garages, paths and camera sets came in.
3. Read `import/report.txt` if anything looks off. It lists every file and what happened to it.

How it decides:

- Files are recognized by what's in them, so the folder layout doesn't matter. Loose files work too.
- Locations, garage paths, garage cameras and GLC's car cameras and paths come in. Box overrides and paint don't.
- Files GarageCore and its location packs shipped are skipped, since Garage ships newer versions. A pack's paths file GLC saved over (there's a `.json.bak` next to it) is yours, so it comes in.
- GLC named car files after the car's record. Garage files them under the car's id, so the car mod has to be installed. Files for a car or garage that isn't there stay in `import/` and get another go next time you load.
- Everything else moves to `import/done/`. Your own garage files are backed up before an import writes over them.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GC-Services.md"><b>Garage: Services</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GLC-Guide.md"><b>Location Creator: Guide</b></a></td>
</tr></table>

<!-- page-nav:end -->

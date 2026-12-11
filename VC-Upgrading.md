# VehicleCore: Upgrading to 2.0

VehicleCore 2.0 replaces the 1.x API. The meshconfig, the Lua or `.reds` schema, the audio file and the override all become one `VehicleCar` file. `VehicleSchemaRegistrar`, `VehicleAudioSource`, `VehicleRefresh`, `VehicleSchemas`, `VehicleEntityWatcher` and the 1.x `VC_` helpers like `VC_ApplyLetterMesh` are gone, and `VehicleToggleState` and `VehicleAirBrakeState` are VehicleCore's own now. `VehicleRegistrar`, `VehicleMeshConfig`, `VehicleOverride`, `VehicleRuntimeData` and `DoorConfig` are still there, but only as empty shells.

This page covers cars from both 1.x releases. A 1.0 car usually imports `VehicleCore.*` with no gate and ships its own popup, roof or sound scripts. A 1.1.0 car gates on `VehicleCore.Features`, uses `AddToggle` and has an audio file. Same steps for both, with an extra one for the 1.0 scripts.

**This one isn't optional.** A 1.x car does nothing on VehicleCore 2.0. The shells keep the usual one compiling (a registrar and a meshconfig, with toggles, air brakes and `AddFeature` on it), so it doesn't take anyone else's scripts down, but it builds nothing: no parts, no keys, no garage menu. The player gets an on-screen line naming it after its registrar class: `VehicleCore: <car> was made for VehicleCore 1.x and needs a 2.0 update from its author.` `Dump()` lists it too.

What else the old car has decides how bad it gets:

| Your 1.x car has | On VehicleCore 2.0 |
|---|---|
| A registrar and a meshconfig, with toggles, air brakes or `AddFeature` | Compiles, builds nothing, gets the on-screen line |
| An override (`VehicleEntityWatcher`, `VC_ApplyLetterMesh` and friends) | Breaks the script compile |
| A 1.1.0 audio file (`VehicleAudioSource`), or a `.reds` schema from a 2.0 test build | Breaks the script compile |
| A feature that reads `VehicleToggleState` | Breaks the script compile |
| A 1.0 popup, roof or air script, or a sound service of its own | Keeps running, it never used VehicleCore |
| A CET `init.lua` | Finds no VehicleCore (2.0 has no CET part), prints its "missing" warning and stops |

"Breaks the script compile" means every script mod the player has. `VehicleCore`, `VehicleCore.Features` and `VehicleCore.Schema` all still exist in 2.0, so the old gate lets the file through (or there's no gate at all) and it hits a class that's gone. Either way, ship your 2.0 car file before or with VehicleCore 2.0.

The other way round is fine: a 2.0 car on VehicleCore 1.x compiles out and loads plain, see [Without VehicleCore](VC-Standalone.md).

---

## What a 2.0 car looks like

```
YourCar/
  archive/pc/mod/
    yourcar.archive
    yourcar.xl
  r6/scripts/YourCar/
    yourcar.reds               the whole car
    yourcar_German.reds        one per language, only if you have translations
    data/cloud.json
    data/paths/*.json
  r6/tweaks/YourCar/
    yourcar.yaml
```

No `bin` folder, no CET. Every SDH0 car is laid out like this, so any of them works as a reference. Translations can also sit in one `yourcar_loc.reds` with every language in it, which is what `lua2schema.js` writes and what the SDH0 Camaro ships. Both work, [Translating](Translating.md#cars) has the one-file-per-language version.

---

## Players keep their builds

Saved choices and owned parts live under your car's id, category ids and choice ids, and VehicleCore 2.0 reads 1.x saves as they are. Keep every one of those ids the same and players get their car back exactly as they left it. The converters below keep them for you. Rename one by hand and that part of every player's build is gone.

---

## 1. Convert the car

Two tools in the VehicleCore repository's `tools` folder write the car file for you. Both need node. Back up or commit first: they delete the old files once the new one checks out.

### A 1.x car with a Lua schema: lua2schema.js

The usual case: a meshconfig `.reds` plus an `init.lua` schema in a CET folder. `lua2schema.js` needs fengari, once:

```
cd tools
npm i --no-save fengari@0.1.4
cd ..
```

Then point it at your car:

```
node tools/lua2schema.js --check <car root>   # dry run, writes nothing
node tools/lua2schema.js <car root>
```

The car root is the folder holding both `bin/x64/plugins/cyber_engine_tweaks/mods/<Car>/init.lua` and `r6/scripts/<Car>/*_meshconfig.reds`. You can pass several. A mod with several cars converts in one go, each CET folder paired with the meshconfig of the same vehicle id. It runs your Lua for real with copies of the old `P()` / `C()` helpers and palettes, so ranges, prices, labels and palette lists come out exactly as they were. The bits of CET an old `init.lua` leans on (`json`, `io`, `dir`, `Observe`, `Override`) are stubbed out and the version check always passes, so a 1.0 script and a 1.1.0 one go through the same way. It writes the schema as an in-between `<prefix>_schema.reds`, checks it against the Lua, then runs `convert_car.js` below on it. Any difference is a `FAIL`. Your meshconfig stays until the whole conversion passes, and the in-between file is left there for you to look at when it doesn't.

If your CET folder has a `lang` folder, you also get `<prefix>_loc.reds`, one Codeware language class per `lang/<code>.json`, gated like the car file. Korean comes out as `kr-kr`, the game's name for it.

It also moves your Garage camera files across, see [Camera data](#4-camera-data-and-the-cet-folder) below.

What doesn't come across:

- `virtualGroups` and `autoGroups = false`. Add them back by hand: `this.Group(...)` for your own, `this.DropGroup(id)` to drop a built-in one, `this.NoAutoGroups()` to keep only yours.
- Anything else your `init.lua` did besides building the schema. That was CET code, and 2.0 cars don't use CET.

When it stops early:

- **`no meshconfig with vehicleId ...`**: the Lua `id` and the meshconfig's `vehicleId` differ, so it can't pair them. Fix whichever is wrong.
- **`the car never called RegisterAndInit`**: the script didn't register a schema when it ran, so there's nothing to convert.
- **`no Codeware language for ...`**: a file in `lang` has a name it doesn't know. It takes `en_us`, `de_de`, `ko_kr`, `fr_fr`, `es_es`, `it_it`, `pl_pl`, `pt_br`, `ru_ru`, `zh_cn` and `jp_jp`.
- **`the conversion failed`**: the Lua side was fine and `convert_car.js` said no. Its message follows, see [When convert_car.js says no](#when-convert_carjs-says-no).

### A car with a .reds schema: convert_car.js

If your car already had its schema in a `.reds` file (a `VehicleSchemaRegistrar` from the 2.0 test builds, like the SDH0 cars had), go straight to `convert_car.js`:

```
node tools/convert_car.js --check <car mod dir>   # dry run
node tools/convert_car.js <car mod dir>
```

A car mod dir is any folder with a `*_meshconfig.reds` under `r6/scripts`, or a folder of them.

It writes `<prefix>.reds` next to the old files (`yourcar_meshconfig.reds` becomes `yourcar.reds`), with the class named after your old registrar. Then it reads both versions back and fails unless they hold the same identity, categories, prices, defaults, constraints, mappings in the same order, features and sound. Only then does it delete the meshconfig, schema and audio files and the override files. A file in the same module with one of your `VehicleFeature` classes in it moves into the car file whole, under the new gate, and goes too.

On the way it also:

- moves every `SetDefault` onto its category as `.Default()`. A meshconfig default with no schema category becomes a `.Hidden()` category, so its meshes keep a default
- marks livery-style parts `.Consumable()` and light colors `.Reusable()`. Check those fit
- adds `.Baked()` when the mod has a `_project` folder from `bake_defaults.js`
- leaves `.Doors()` and `.Picker()` out when they match the defaults

### When convert_car.js says no

- **`no function returning ref<VehicleMeshConfig>`**: it looks for the function that builds your config, either a `static func` like SDH0's or your registrar's own `CreateConfig()`, whichever one has `new VehicleMeshConfig()` in it. This means neither does, so check the meshconfig file is the one you think it is.
- **`no schema with id ...`**: the schema's id and the meshconfig's `vehicleId` differ. That was a bug in 1.x already, fix whichever is wrong.
- **`sound records ...`**: your audio file pointed several records at one sound. The converter only knows the car's own record. Give each car its own `Sound()` by hand.

### Your own features

`convert_car.js` copies your `VehicleFeature` classes as they are. Most of them compile on 2.0 untouched: the hooks, `ctx`, `VehicleBinding` and `VehicleFeatureProvider` didn't change. What did:

- `VehicleToggleState` and `VehicleAirBrakeState` aren't yours to use anymore. The 1.1.0 docs suggested borrowing `VehicleToggleState` for its `on` field, and a feature that still does breaks the compile. For one on/off, use `ctx.GetFlag` / `ctx.SetFlag`. For more, a state class of your own ([Rule one](VC-Features.md#rule-one-features-are-shared)).
- A settings class that calls `VehicleFeatureSystem.Get().Rebind()` for a custom key still compiles, but that call isn't API in 2.0. Leave it out and a changed key works from the next time the player gets in.

The GT500's throttle flap, before and after:

```swift
// 1.1.0
let state = ctx.GetState(n"sdh0_gt500_throttle") as VehicleToggleState;
if !IsDefined(state) {
    state = new VehicleToggleState();
    ctx.SetState(n"sdh0_gt500_throttle", state);
}
let open = input.throttle > 0.8;
if NotEquals(open, state.on) {
    state.on = open;
    ctx.PlayAnimation(n"seat_back_right_window", open ? 1 : 3, 0.3);
}

// 2.0
let open = input.throttle > 0.8;
if NotEquals(open, ctx.GetFlag(n"sdh0_gt500_throttle")) {
    ctx.SetFlag(n"sdh0_gt500_throttle", open);
    ctx.PlayAnimation(n"seat_back_right_window", open ? 1 : 3, 0.3);
}
```

### 1.0-era scripts

Neither tool touches per-car control scripts (`*_popup.reds`, `*_roof.reds`, `*_air.reds`, `*_airbrake.reds`) or a sound `ScriptableService`. They don't need VehicleCore, so they'd keep running on 2.0 next to your new toggles, both reacting to the key and fighting over the animation. Delete them and add the matching line to `Build()`:

```swift
// popups (F40)
this.AddToggle(n"popup", n"seat_back_left_window", 1.0, 0.5);
this.AddToggle(n"popup", n"seat_back_right_window", 1.0, 0.5);

// roof with a fast version on hold (458 Spider)
this.AddToggle(n"roof", n"seat_back_left_window", 5.0, 5.0).Fast(2.5, 2.5);
this.AddToggle(n"roof", n"seat_back_right_window", 2.5, 1.0).Fast(1.5, 1.0);

// air brake (Huayra BC)
this.SetAirBrake(n"seat_back_left", n"seat_back_left_window", n"seat_back_right_window");

// sound
this.Sound(n"v_car_quadra_sport_r7").Horn(n"v_car_quadra_type_66_horn", n"v_car_quadra_type_66_horn_stop", n"v_car_quadra_type_66_horn_traffic");
```

Copy the slot names, states and durations from your old script. If it sent 1 for open and 3 for closed, add `.States(1, 3)`. If the popups followed the high beams, add `.FollowHeadlights()`. Anything that isn't a plain open/close becomes a `VehicleFeature`, see [Features](VC-Features.md). `car_check.js` fails a car that still has any of those scripts.

Players' keys move too. A 1.0 script usually had its own Mod Settings page per car, and those settings don't carry over. The shared keys live under Mod Settings > Vehicle Core > Vehicle Controls, so say so in your update notes.

The sound service turns into a `Sound()` chain line by line:

| The old service set | `Sound()` |
|---|---|
| The two vanilla names it matched (`Equals(vehicleAudio.name, n"...")`) | `this.Sound(source, trafficSource)`. Leave the second out when it's the first plus `_traffic` |
| `generalData.hornOnEvent` and `hornOffEvent`, plus the traffic branch's `hornOnEvent` | `.Horn(on, off, trafficOn)` |
| `generalData.ignitionStartEvent` and `ignitionEndEvent` | `.Ignition(start, end)` |
| `mechanicalData.gearUpBeginEvent` and `gearDownBeginEvent` | `.Gears(up, down)` |
| `vehicleDoorsSettings.door` open and close events | `.Doors(open, close)` |
| `vehicleDoorsSettings.hood` open and close events | `.Hood(open, close)` |
| `vehicleDoorsSettings.trunk` open and close events | `.Trunk(open, close)` |

Your old profile names go away, see [step 3](#3-sound-and-yaml).

---

## 2. Port the override by hand

An override is code, so no tool converts it. `convert_car.js` drops it, deletes its file and says `NOT converted: port it by hand` (keep a copy). Most overrides turn into one-line rules:

| The override did | 2.0 |
|---|---|
| Clamp letters (options A to R all load the `a` mesh) | `.Letters("A-R:a")` on the mapping |
| Reshape a component by another category | A mapping on that category, with `AddPaintedPart` if it also takes a color |
| Show, hide or swap a group of components as one | One mapping each on the same category, with `Letters()` where they differ |
| Pose popups with a headlight option | `Pose(category, choices, slots, on, off)` |
| Anything else | `Override(ctx)` |

All nine SDH0 overrides became rules. The Camaro's engine bay, for one:

```swift
// 1.x: an override that sent hoods A to D to the "a" engine
// 2.0:
this.AddPaintedPart(n"engine_paint", n"hood", "engine_paint_00", n"car_secpaint").Letters("A-D:a");
this.AddPart(n"engine_t_part_01", n"hood", "engine_t_part_00").Letters("A-D:a");
this.AddPart(n"engine_t_part_02", n"hood", "engine_t_part_01").Letters("A-D:a");
```

If you do need `Override(ctx)`, the old helpers map across like this:

| 1.x | 2.0 |
|---|---|
| `class YourOverride extends VehicleOverride` and `config.overrides = new YourOverride()` | `public func Override(ctx: ref<VehicleOverrideContext>) -> Void` on the car class |
| `VehicleEntityWatcher.Get()` then `watcher.GetSettingForMapping(system, config, n"hood")` | `ctx.Choice(n"hood")` |
| `VC_CNameToLetter(choice)` | `ctx.Letter(n"hood")` |
| `VC_ApplyLetterMesh(vehData, comp, base, letter, "mesh", paint)` | `ctx.Mesh(comp, base, letter, n"car_paint")` |
| the same with `"shadow"` | `ctx.Shadow(comp, base, letter)` |
| `mesh.meshAppearance = VC_CNameToAppearance(paint)` | `ctx.Appearance(comp, n"car_paint")` |
| `mesh.TemporaryHide(hide)` | `ctx.Show(comp, !hide)`. It's flipped |

The appearance argument changed: 1.x took the color choice, 2.0 takes the category to read it from. `ctx.Letter` takes a category too, not a choice. [Overrides](VC-Overrides.md) has the rules and the full context.

One behavior to watch: a mapping with `OptionNone` hides its component. Some 1.x overrides returned early on `OptionNone` and left the last mesh showing. The rule version hides it, which is usually what you wanted anyway.

---

## 3. Sound and yaml

`Sound()` names its profiles `vc_<id>` and `vc_<id>_traffic`, so your old custom profile names go away. Nothing to do about that, VehicleCore points the record at the new ones.

Your yaml should name the **vanilla** source profiles, the same ones `Sound()` copies. If it still names your old custom profile, `car_check.js` fails it, and without VehicleCore the car would be silent. [Sound](VC-Sound.md#the-yaml-names-the-vanilla-profile) has the why.

While you're in the yaml: if several of your cars share one manufacturer record with different icons, the last car loaded wins the logo for all of them. Give each car its own, like SDH0 does:

```yaml
Vehicle.your_car_manufacturer:
  $type: VehicleManufacturer_Record
  enumName: your_car_icon
```

and point the record's `manufacturer:` at it.

If your car borrows the back window slots for a roof or popups, add the `garageBackSlots` flat so Garage's exploded view moves them right, see [Toggles and Garage's exploded view](VC-Features.md#toggles-and-garages-exploded-view).

---

## 4. Camera data and the CET folder

Your point cloud and idle paths move from the CET folder to `r6/scripts/<Car>/data`, in the v3 format: `pointCloud.json` becomes `cloud.json`, and each path in `idlePaths.json` becomes its own file in `paths/`.

`lua2schema.js` does this for you. It also takes the box height from your `Box()`, because GLC wrote bogus heights into some old clouds and Garage shifts the paths by any difference. For a car that went through `convert_car.js` instead, run the same converter by hand:

```
node tools/car_cameras.js <old data folder> <car root>/r6/scripts/<Car>/data [halfHeight]
```

The old data folder is the one holding `pointCloud.json` and `idlePaths.json`. Pass your `Box()`'s half height as the third argument if the car has one. Paths are framed on the cloud, so without a cloud they're left out.

`.Data()` in your car file names the `r6/scripts` folder Garage looks in. `lua2schema.js` sets it to your folder name, `convert_car.js` keeps whatever your old schema had, so add it if it's missing. Without camera files the car still works, it just gets Garage's generic camera.

Then remove `bin/x64/plugins/cyber_engine_tweaks/mods/<Car>` from your mod. Neither tool deletes it, and `car_check.js` fails any car that still has an `init.lua` there. Tell players to delete it too when they update by hand. Left behind, it can't find VehicleCore (2.0 has no CET part) and prints its old "VehicleCore is missing" warning in the CET console, which sends people hunting for a problem that isn't there.

---

## 5. Requirements

VehicleCore 2.0 needs redscript, RED4ext, Codeware and TweakXL. CET isn't one of them. Mod Settings stays optional, it makes the popup, roof and air keys rebindable.

Your car needs whatever its own files use on top: TweakXL for the yaml, ArchiveXL for the `.xl`. Put VehicleCore 2.0 in your mod page's requirements, since your old files won't load against it.

---

## Check your work

```
node tools/car_check.js <your car mod folder>
```

It flags anything left of the old format (meshconfig, schema, audio, override, `init.lua`, control scripts), a missing or old gate, every id that doesn't line up, audio yaml that names the custom profile, and meshes or components your file asks for that your archive doesn't have. Every rule is on [Checking your car](VC-Standalone.md#checking-your-car).

Then load a game and run `Game["VehicleCore.VehicleCoreBridge::Dump;"]()` in the CET console. Your car should say `registered` with no problems under it ([When something's off](VC-Getting-Started.md#when-somethings-off) says where the output lands). Click through every category in a garage, especially the parts your override used to drive, and try the car's keys from the driver's seat.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-Standalone.md"><b>VehicleCore: Without VehicleCore</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-API.md"><b>VehicleCore: API and compatibility</b></a></td>
</tr></table>

<!-- page-nav:end -->

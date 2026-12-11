# VehicleCore: Without VehicleCore

Some players will install your car without VehicleCore, or with an old one. That has to be boring: the car loads as a plain car, looks like its default build, has engine sound, and nothing else in their game breaks.

One gate and a baked `.app` get you there, or a plain entity of its own for a car that can't bake. The audio yaml keeps the engine running. And `car_check.js` tells you whether you got all of it right.

---

## The gate rule (redscript)

Redscript compiles every installed mod together. If one file names a VehicleCore class that doesn't exist, the whole compile fails and every script mod the player has goes down with it. They'll blame the last mod they installed, which might be yours. So every declaration that touches VehicleCore sits behind an `@if`, and a missing or older VehicleCore compiles your file out instead.

```swift
module yourmod.yourcar

@if(ModuleExists("VehicleCore.Internal"))
import VehicleCore.Schema.*

@if(ModuleExists("VehicleCore.Internal"))
import VehicleCore.Features.*

@if(ModuleExists("VehicleCore.Internal"))
public class YourCar extends VehicleCar {
    // ...
}
```

Both imports gated, and the same line above every top-level `class` or `func` in the file: your `VehicleCar`, any `VehicleFeature` classes, any helper. A translation file gates the same way, `import Codeware.Localization.*` and its classes included.

**Why `VehicleCore.Internal`:** it's the one module that only exists from 2.0. A 2.0 car can't compile against VehicleCore 1.x, so it has to switch itself off there. `VehicleCore.Features` was already in 1.1.0, so a car gated on it compiles on a 1.1.0 install and takes the whole script compile down. `VehicleCore.Schema` showed up in the 2.0 test builds, before `VehicleCar` did, so it's no better. Don't gate on `ModuleExists("VehicleCore")` either, that's true on every version.

Methods inside a gated class can have their own `@if` too, like Mod Settings listener functions gated on `ModSettingsModule`.

There's no version check to write. The gate is the version check. If you ever need the version at runtime, `VehicleCoreApi.Version()` returns it as a string (`"2.0.0"`), and `VehicleCoreApi.AtLeast("2.1")` saves you comparing it yourself.

---

## The default look

VehicleCore applies your `Default()` choices at runtime. Without it, nobody does, and every component shows whatever the `.app` says. That's rarely the build you had in mind: wrong colors, and every optional part showing at once. Bake your defaults into the `.app` instead, and the car looks right on its own.

With VehicleCore installed the bake matters less for looks: it paints your mapped parts while the game builds the car, so the first frame already shows the player's build. Show/hide parts and anything your `Override()` sets still wait for the first apply a moment later, and the `.app` is what shows until then.

Two tools in the VehicleCore repository's `tools` folder do it. Both read your car file and set every mapped component in your base appearance to its default mesh and appearance, `Letters()` maps included.

- Parts whose default is `OptionNone` get an empty mesh, so they don't show. VehicleCore sets the real mesh back when a player picks one.
- `AddVisiblePart` parts are the exception: they're left alone. VehicleCore only shows and hides those, so emptying the mesh would leave nothing to show.
- An `Override()` is code the tools can't read. They warn you, and you set those components by hand.

### bake_defaults.js: patch and repack in one go

```
node tools/bake_defaults.js <car dir> [--car <id>] [--cli <WolvenKit.CLI.exe>]
```

Needs node and WolvenKit.CLI, found via `--cli`, the `WOLVENKIT_CLI` environment variable, or its default install folder (`%LOCALAPPDATA%\Programs\WolvenKit CLI\WolvenKit.CLI.exe`). It expects `<car>/archive/pc/mod/*.archive` and a car file under `<car>/r6/scripts`. `--car` picks one when the mod has several cars.

It finds the `.app` holding your base appearance, patches it, repacks the archive and writes:

| File | What it is |
|---|---|
| `archive/pc/mod/<archive>.archive` | Repacked. Only the `.app` differs |
| `_project/<modelPrefix>/source/archive/...` | The patched `.app`, to drop into your WolvenKit project |
| `_project/<modelPrefix>/source/raw/....app.json` | The same file as WolvenKit JSON, for review |
| `_project/<modelPrefix>/DEFAULTS.md` | What changed on each component and why |

It refuses to replace your archive unless the rebuilt `.app` round-trips exactly, nothing outside your base appearance changed, and every other file in the archive is byte-identical. Meshes your car file can load that no archive has get listed at the end. They don't stop the bake, they were missing before it too.

Copy the `_project` files into your WolvenKit project afterwards, or your next pack from WolvenKit undoes the bake.

### vehicle_defaults.js: a WolvenKit script

For when you'd rather do it inside WolvenKit:

```
node tools/vehicle_defaults.js path/to/yourcar.reds "yourmod\cars\your_car\your_car.app" > ApplyDefaults_your_car.wscript
```

The second argument is the `.app`'s path inside your WolvenKit project. Copy the generated script into WolvenKit's Scripts folder, open the car's project, back up the `.app`, run the script from the Scripts menu and pack. It logs how many components it patched, and lists any it couldn't find in the appearance. Those are usually set in the `.ent`, or a typo in the car file.

It also has a `--patch <car.app.json>` mode that edits a `.app.json` from WolvenKit.CLI (`convert serialize`) in place, if you'd rather script the whole thing.

### Then mark it Baked()

Once the `.app` holds the defaults, add `.Baked()` to the `Car()` chain:

```swift
this.Car(n"your_car", "Your Car", t"Vehicle.your_car_base", n"your_car_base")
    .Meshes("yourmod\\cars\\your_car", "your_car")
    .Baked();
```

On a fresh spawn on the base appearance, VehicleCore then skips every mapping whose category is still on its default, since the `.app` already looks like that. It still applies `Letters()` mappings, show/hide parts and poses every time.

`car_check.js` holds you to it: a `Baked()` car fails unless the `.app` in your archive is the one in `_project` and sits at the defaults. A car that's baked but not marked gets a warning saying it can be.

---

## An entity only for VehicleCore

Baking works when one `.app` can look right both ways. Sometimes it can't. Your VehicleCore build might use an entity with every optional part patched in, or a rig that carries two sets of doors, and only VehicleCore hides the ones the player didn't pick. Without VehicleCore, that car shows all of it at once.

So give players without VehicleCore a different entity. The yaml keeps the record on the plain car, and a `ScriptableTweak` behind the gate moves it onto the full one:

```swift
@if(ModuleExists("VehicleCore.Internal"))
public class YourCarEntityTweak extends ScriptableTweak {
    protected cb func OnApply() -> Void {
        if TweakDBManager.SetFlat(t"Vehicle.your_car_base.entityTemplatePath", r"yourmod\\cars\\your_car\\your_car_full.ent") {
            TweakDBManager.UpdateRecord(t"Vehicle.your_car_base");
        }
    }
}
```

TweakXL loads every yaml first and runs scriptable tweaks after, so the tweak wins. It only exists when the gate's open: with VehicleCore 2.x the record moves to the full entity, without it (or on 1.x) the player gets the plain one.

- Don't point `entityTemplatePath` at the full entity in your yaml as well. The yaml is what players without VehicleCore get.
- The gate is on you here. `car_check.js` only checks gates on code that names VehicleCore, and a `ScriptableTweak` doesn't. Leave the `@if` off and everyone gets the full entity.
- The plain car still needs your default look. ArchiveXL patches in your `.xl` apply with or without VehicleCore, so patch the default parts (a livery, a wing) into the plain `.app` too.
- The same trick works for any flat that should only change when VehicleCore is there.

---

## Sound without VehicleCore

Your car file is gated, so without VehicleCore the `vc_` sound profile never exists. That's why your yaml names the vanilla source profile, not the custom one: the car falls back to the stock sound you copied from instead of no sound at all. Details on [Sound](VC-Sound.md#the-yaml-names-the-vanilla-profile).

---

## What players get

| | VehicleCore 2.0 | VehicleCore 1.x | No VehicleCore |
|---|---|---|---|
| Car loads and drives | Yes | Yes | Yes |
| Looks | Their saved build | Your baked defaults | Your baked defaults |
| Parts in the garage | Yes | No | No |
| Popups, roof, features | Yes | No | No |
| Sound | Your custom profile | The vanilla source profile | The vanilla source profile |
| Hood/trunk/window timing | Your `Doors()`, or VehicleCore's defaults | Vanilla | Vanilla |
| Other script mods | Fine | Fine, thanks to the gate | Fine, thanks to the gate |

A 2.0 car on VehicleCore 1.x is the same as no VehicleCore: the whole car file compiles out. Nobody gets a message about any of this, the car just stays plain.

The other way round, a 1.x car on VehicleCore 2.0, is on [Upgrading to 2.0](VC-Upgrading.md).

---

## Checking your car

`tools/car_check.js` checks a car mod against the current standard:

```
node tools/car_check.js <car mod dir>
node tools/car_check.js <folder of car mods>
node tools/car_check.js --cli <WolvenKit.CLI.exe> <car mod dir>
```

A car mod is any folder with a `VehicleCar` somewhere under `r6/scripts` (or a 1.x `VehicleRegistrar`, so it can tell you what's left to convert). It prints `ok` or `FAIL` per mod with the reasons and any warnings, then how many passed, and exits 1 if anything failed, so it can sit in a build script.

It reads every `.reds` under the mod's `r6/scripts`, not just the car file. A helper script you ship in the same mod that wraps a game method fails `hooks` too.

It needs node. The `comps` and `baked` rules also need WolvenKit.CLI to read your `.app` and `.ent` (via `--cli`, `WOLVENKIT_CLI` or its default install folder). Without it those two get skipped with a warning. Everything else, the mesh check included, works without it.

| Rule | Checks |
|---|---|
| `gate` | Every declaration that uses VehicleCore, imports included, sits right behind `@if(ModuleExists("VehicleCore.Internal"))`, and nothing gates on an older module |
| `hooks` | The car's scripts don't wrap or replace game methods, define a `ScriptableService`, listen to keys themselves, or ship per-car `_popup` / `_roof` / `_air` / `_airbrake` scripts. Those belong in [features](VC-Features.md) |
| `format` | One `VehicleCar` per car, nothing left of the 1.x meshconfig, schema, audio or override files, no CET `init.lua`, and no call the tools don't know |
| `keys` | Every category has a `Default()` that's one of its choices, and every mapping, `Letters()`, `Pose()`, `When()`, `Block()` and `Slot()` names categories the car has and choices they offer. Ids are unique |
| `yaml` | No key twice in one mapping. TweakXL keeps one of them without a word |
| `audio` | A car with `Sound()` has its record in your yaml, naming the vanilla `Sound()` sources |
| `meshes` | Every mesh any choice can load, group sources included, is in your archives. Read from the archive index, no extracting |
| `comps` | Every mapped component is in the `.app` appearance or the `.ent`, and some `.app` has your base appearance |
| `baked` | A `Baked()` car's archive ships the `_project` `.app`, and it holds the car's defaults |

Warnings don't fail the run:

- a `Tier()` that the car's `dealerPrice` doesn't land on in Garage's tier table (either can be right, it's your call)
- a popup or roof toggle on the back window slots without a matching `garageBackSlots` flat, or roof times Garage won't play (see [Toggles and Garage's exploded view](VC-Features.md#toggles-and-garages-exploded-view))
- a livery or decal that isn't `Consumable()`, or a light color that isn't `Reusable()`
- a car whose `.app` is already at its defaults but isn't marked `Baked()`

`--against <git ref or old scripts folder>` also lists what moved since the old split files at that ref (a `_meshconfig.reds` next to a `.reds` schema): identity, colors, doors, picker, defaults and mappings. Handy right after `convert_car.js`. It can't read a Lua schema, so a car converted from `init.lua` has nothing to compare against.

Every rule is there because the bug it catches shipped at least once, or came close.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-Sound.md"><b>VehicleCore: Sound</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-Upgrading.md"><b>VehicleCore: Upgrading to 2.0</b></a></td>
</tr></table>

<!-- page-nav:end -->

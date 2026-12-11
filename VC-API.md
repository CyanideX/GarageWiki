# VehicleCore: API and compatibility

What your mod can rely on, and the promise that keeps it working.

---

## The promise

VehicleCore 2.0.0 is the baseline. Everything public in 2.0.0 stays in every 2.x: nothing removed, no signature changed. New stuff gets added, old stuff stays put. A car built for 2.0.0 compiles and works on every 2.x.

This isn't politeness. Redscript compiles every installed mod together, so if VehicleCore removed one function your car calls, the whole script compile fails and takes every other script mod down with it. One car breaking the game for everyone is how mod pages fill up with angry comments.

What can change in a 2.x release:
- New classes, functions, fields and enum values.
- A new optional (`opt`) parameter at the end of a function. Your old calls still compile.
- A new hook on `VehicleFeature` or `VehicleCar`. Hooks always have an empty default, so your subclass doesn't have to know it exists.
- Anything in `VehicleCore.Internal`, and anything else that isn't listed below.

What won't:
- Removing or renaming anything public, fields included.
- Changing a parameter or return type.
- Flipping a function between `public`, `private`, `final` or `static`.
- Adding an abstract method to a class you subclass.

2.0 itself is a clean break from 1.x. One `VehicleCar` file per car replaces the meshconfig, schema, audio and override files, and the Lua side is gone. `VehicleRegistrar`, `VehicleMeshConfig`, `VehicleOverride`, `VehicleRuntimeData` and `DoorConfig` are still declared, as empty shells that let an old car compile and do nothing. They're not API, don't build on them. [Upgrading to 2.0](VC-Upgrading.md) covers moving a car over.

## Requirements

| Mod | Needs |
|---|---|
| VehicleCore | redscript, RED4ext, Codeware, TweakXL. Mod Settings is optional (it makes the popup, roof and air keys rebindable). No CET |
| Garage | XUtils 2.0.0+ and VehicleCore 2.0.0+, plus its own list on the [Home](README.md) page |
| Your car | VehicleCore 2.0.0+. Without it, or on 1.x, the car still loads, just plain |

Garage's scripts import VehicleCore directly, so a missing VehicleCore stops the script compile. An older 2.x gets caught at the garage door instead: Garage refuses to open and says which mod is too old, `Garage needs VehicleCore <version> or newer (installed: <version>).`

## Modules

| Module | What's in it |
|---|---|
| `VehicleCore` | `VehicleCoreApi` for other mods, the CET bridge, the saved data, the 1.x shells |
| `VehicleCore.Schema` | `VehicleCar` and everything a car file calls, the schema classes Garage reads, palettes |
| `VehicleCore.Features` | Features, toggles, air brakes, key bindings, feature providers |
| `VehicleCore.Localization` | VehicleCore's own text. A translation extends `VehicleCoreTranslation`, see [Translating](Translating.md). Not in the lock file below |
| `VehicleCore.Internal` | Not API. Can change in any release |

Car files gate on `@if(ModuleExists("VehicleCore.Internal"))` and import `VehicleCore.Schema.*` and `VehicleCore.Features.*`. The module's contents aren't API, but it's the one module that's new in 2.0, so it's what tells a 2.x install apart from 1.x. See [The gate rule](VC-Standalone.md#the-gate-rule-redscript).

## What's public, by who uses it

### Car authors

Everything you call in `Build()` is on [Mapping Reference](VC-Mapping-Reference.md): `Car()` and its identity calls, `Part()` / `Color()` and the category calls, `Slot`, `Camera`, `When().Block()`, `Group`, `DropGroup`, `NoAutoGroups`, the `Add*` mesh calls, `Letters()`, `Pose()`, `AddToggle`, `SetAirBrake`, `AddFeature` and `Sound()`.

Plus:
- `Override(ctx)` and `VehicleOverrideContext`: `Choice`, `Letter`, `Mesh`, `Shadow`, `FixedMesh`, `Show`, `Appearance` ([Overrides](VC-Overrides.md))
- `VehiclePalette.Paint()`, `Seat()`, `Wheel()`, `Brake()`, `WindowTint()`, `PaintPrice(color)`, `ColorName(color)` ([Color Palettes](VC-Color-Palettes.md))
- `VehicleCategoryType.Part` / `.Color` for `Group()`

### Feature authors

All on [Features](VC-Features.md): `VehicleFeature`, `VehicleFeatureContext` (`Vehicle`, `Now`, `PlayAnimation`, `GetState` / `SetState`, `GetFlag` / `SetFlag`), `VehicleFeatureProvider`, `VehicleBinding`, `EVehicleKeyEvent`, `EVehicleWeapon`, `VehicleDriveInput`, and the built-ins `VehicleToggle`, `VehiclePartToggle`, `VehicleAirBrake`.

`VehicleFeatureSystem` and `VehicleControlsSettings` are public because the game hooks need them, but they aren't API.

### Mods that read or change a car

Everything goes through `VehicleCoreApi`, in the `VehicleCore` module:

```swift
import VehicleCore.*
import VehicleCore.Schema.*

let schema = VehicleCoreApi.SchemaOf(vehicle);
if IsDefined(schema) {
    VehicleCoreApi.SetPreview(schema.id, n"wing", n"OptionB");
    VehicleCoreApi.Refresh(vehicle, [n"wing"]);
}
```

Gate it like a car file if VehicleCore is optional for your mod.

Choices are `CName`s: `OptionA` to `OptionZ` and `OptionNone` for parts, color ids for colors. A setting is the saved choice, or the category's `Default()` when nothing's saved.

**Schemas**

| Call | Returns |
|---|---|
| `Schemas()` | Every registered car's `VehicleSchema` |
| `Schema(vehicleId)` | One car's, or `null` |
| `SchemaOf(vehicle)` | The setup a spawned car is on right now, or `null`. The usual way in from a spawned car |
| `SchemaFor(record)` | The car with that TweakDB record, or `null` |
| `SchemaForLook(record, appearance)` | What `SchemaOf` would say for a car that isn't spawned: its record and the appearance it'd be on |

`SchemaOf` and `SchemaFor` only differ when two cars share an `.ent`. Switch a coupe to the roadster's base appearance and `SchemaOf` gives the roadster's setup, `SchemaFor` still the coupe's.

On a `VehicleSchema`: fields `id`, `name`, `recordId`, `tier`, `dataFolder`, `hasBox` / `boxHalf` / `boxOffset`, `categories`, `slots`, `constraints`, and `GetName()`, `GetCategory(id)`, `GetSlot(id)`, `GetSlotFor(category)`, `GetCameraPoint(category)`, `GetGroups()`. On a `VehicleCategory`: fields `id`, `type`, `section`, `choices`, `hidden`, `defaultChoice`, and `GetName()`, `GetDescription()`, `GetChoice(id)`, `HasChoice(id)`, `GetPrice(id)`, `GetChoiceName(id)`, `GetChoiceDescription(id)`, `IsColor()`, `IsConsumable()`. A `VehicleChoice` has `id`, `name`, `description`, `price` and `swatch` (`"#RRGGBB"` or empty).

Use the `Get...Name()` and `Get...Description()` calls rather than the `name` and `description` fields. The calls apply the player's language and fall back to the car's English, the fields are only the English. `GetGroups()` hands back the built-in, automatic and car's own groups in one list.

**Settings**

| Call | What it does |
|---|---|
| `GetSetting(vehicleId, category)` | Saved, else the default. `n""` for a category the car doesn't have |
| `SetSetting(vehicleId, category, choice)` | Saves it. Doesn't touch spawned cars, call `Refresh` |
| `GetSaved(vehicleId, category)` | Saved only, `n""` when the player never picked anything |
| `GetCurrent(vehicleId, category)` | What the car shows right now: the preview, else saved, else the default |
| `GetDefault(vehicleId, category)` | The category's `Default()` |
| `IsConsumable(vehicleId, category)` | Used up when fitted (paint, wraps, liveries), so a garage shouldn't keep it as an owned part |
| `IsStock(vehicleId, category, choice)` | Whether that choice is the category's default. Never reads translated text |

**Previews**

A preview is what a car shows instead of its saved choice, until it's cleared or the session ends. Previews are never saved.

| Call | What it does |
|---|---|
| `GetPreview(vehicleId, category)` | The preview, or `n""` |
| `SetPreview(vehicleId, category, choice)` | Sets one. `n""` clears it, same as `ClearPreview` with a category |
| `ClearPreview(vehicleId, opt category)` | Clears one category, or every preview on the car when you leave it out. Returns the categories it cleared, ready to pass to `Refresh` |
| `PreviewedCategories(vehicleId)` | Categories with a preview on them right now |
| `Revision(vehicleId)` | Goes up on every saved or preview change to the car, so your mod can tell whether to look again |

**Owned parts**

`OwnsPart`, `AddOwnedPart`, `RemoveOwnedPart` (each takes `vehicleId, category, choice`) and `GetOwnedParts(vehicleId, category)`. These are saved with the player's game.

**Refresh**

| Call | What it does |
|---|---|
| `Refresh(vehicle, opt changed)` | Puts the current choices on one spawned car. `changed` limits it to what follows those categories, leave it out for everything. `false` when it isn't a VehicleCore car or isn't ready yet |
| `RefreshCar(vehicleId, opt changed)` | The same for every spawned copy of a car. Returns how many it refreshed |
| `RefreshAll()` | Every spawned VehicleCore car, everything on it. Returns how many it refreshed |
| `RefreshLookAt()` | `Refresh` on whatever car the player's looking at, everything on it |
| `SpawnedCars()` | The ids of cars with at least one spawned copy ready to refresh, each once |
| `IsCustomizable(vehicle)` | Not destroyed and has a `VehicleComponent`, so customizing it is safe |

Saving or previewing a choice never touches a spawned car on its own. Call one of these after.

**Diagnostics**

| Call | What it does |
|---|---|
| `Dump()` | Every car's registration, problems, missing meshes and components, and the cars VehicleCore is tracking. Written to the log and returned as text |
| `Version()` | `"2.0.0"`, as a string. Static, so you don't need anything spawned to call it |
| `AtLeast(version)` | This VehicleCore is that version or newer. Takes `"2"`, `"2.1"` or `"2.1.3"`, and says `false` to anything else |

### CET mods

VehicleCore has no Lua API, but a CET mod can still reach it through the bridge, strings in and strings out:

```lua
local raw = Game["VehicleCore.VehicleCoreBridge::GetAllSettings;String"](vehicleId)
Game["VehicleCore.VehicleCoreBridge::ApplySettingByName;StringStringString"](vehicleId, "exhaust", "OptionB")
Game["VehicleCore.VehicleCoreBridge::RefreshAllTracked;"]()
Game["VehicleCore.VehicleCoreBridge::Dump;"]()
```

| Read | Write | Refresh |
|---|---|---|
| `GetAllSettings` | `ApplySettingByName` | `RefreshAllTracked` |
| `GetDefaultByName` | `ApplyPreviewByName` | `RefreshLookAtVehicle` |
| `GetEffectiveSettings` | `ClearPreview` | |
| `GetTrackedVehicleIds` | `SetVerbose` | |
| `Dump` | | |

Settings strings look like `category:choice|category:choice`, with `\` in front of any `:`, `|` or `\` inside an id. `GetEffectiveSettings` is the saved settings with previews on top, no defaults. `SetVerbose(true)` logs one line per refresh, for bug reports. Redscript mods use `VehicleCoreApi`, never the bridge.

## Version checks

In redscript, `@if(ModuleExists("VehicleCore.Internal"))` means 2.0.0 or newer. At runtime, `VehicleCoreApi.Version()` returns the version as a string, like `"2.0.0"`, and goes up when the API changes. For "is it new enough", use `VehicleCoreApi.AtLeast("2.1")` rather than comparing strings yourself.

## Coming from 1.x

For mods that called VehicleCore 1.x. Cars are on [Upgrading to 2.0](VC-Upgrading.md).

Everything on the left is gone in 2.0. A redscript mod that still names one of them breaks the script compile for every mod the player has, gate or no gate, since `VehicleCore` and `VehicleCore.Features` both still exist.

| 1.x | 2.0 |
|---|---|
| `VehicleRefresh.Vehicle(vehicle)` | `VehicleCoreApi.Refresh(vehicle)` |
| `VehicleRefresh.Parts(vehicle, "exhaust\|splitter_f")` | `VehicleCoreApi.Refresh(vehicle, [n"exhaust", n"splitter_f"])` |
| `VCSystem.GetSettingOrDefault(id, category)` | `VehicleCoreApi.GetSetting(id, category)` |
| `VehicleEntityWatcher.GetSettingForMapping(...)` | `VehicleCoreApi.GetCurrent(id, category)`, previews included |
| `VehicleSchemas.Get().GetSchema(id)`, `GetSchemaByRecord(record)`, `GetSchemas()` (2.0 test builds) | `VehicleCoreApi.Schema(id)`, `SchemaFor(record)`, `Schemas()` |
| `VehicleSchemas.Version()` (2.0 test builds) | `VehicleCoreApi.Version()`, or `AtLeast()` |

`VCSystem` is still there, it holds the saves, but it isn't API.

On the CET side, `GetMod("VehicleCore")` is `nil` on 2.0, so the whole Lua API went with it (`RegisterAndInit`, `GetSchema`, `Helpers`, `Palettes` and the rest). The bridge kept the calls listed under [CET mods](#cet-mods) with the same signatures. These went: `GetAllDefaults`, `ApplyAllSettingsByName`, `ApplyAllPreviews`, `RegisterVehicleByName`, `GetRetryDelay`, `SetRetryDelay`, `RefreshVehicleByName`, `RefreshPartialByName`, `ForceRefreshByName` and `ForceRefreshAllTracked`. A Lua call to one of those doesn't break anyone's compile, it just fails when it runs. For a refresh, `RefreshLookAtVehicle` or `RefreshAllTracked` does the job.

## For VehicleCore contributors

The promise is checked by a script, not by memory. `docs/api.lock` in the VehicleCore repository lists every public declaration in `VehicleCore`, `VehicleCore.Schema` and `VehicleCore.Features`, one per line, minus the save classes and the feature plumbing the game hooks call (`VCSystem`, `VehicleFeatureSystem`, `VehicleControlsSettings`, the three built-in bindings). `docs/save.lock` lists every class with a persistent field, since saves find them by module, class and field name.

```
node tools/api_snapshot.js check                 # fails if anything in either lock is gone or changed
node tools/api_snapshot.js write [api|save]      # after adding API on purpose, lock it in
node tools/api_snapshot.js compare <root>        # against another build, like an unzipped release
```

Run `write` only in the commit that adds the API, so the diff shows exactly what was promised. A new `opt` parameter at the end doesn't count as a change. Never rename anything in `save.lock`: every player's settings go with it.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-Upgrading.md"><b>VehicleCore: Upgrading to 2.0</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GC-Overview.md"><b>Garage: Overview</b></a></td>
</tr></table>

<!-- page-nav:end -->

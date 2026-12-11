<img alt="Garage-Header" src="images/garage-header.png" />

# Garage Wiki

Garage puts working garages around Night City. Pull in, get out, hold a key, and you can fit parts, repaint, repair, claim a car you "found", or sell one. Every garage runs its own little business, so prices, cash and how fast a car sells change from shop to shop and day to day.

Two mods do the work. **VehicleCore** lives on the car: it swaps meshes, saves your choices, and runs the shared keys, air brakes and custom sound. **Garage** is the garage itself: the locations, the screens, the services and the economy.

The first half of this page is for players. Car and mod authors, skip to [Building for Garage](#building-for-garage).

Still on GarageCore 1.0.4? Its docs are kept on the [1.0.4 branch](https://github.com/CyanideX/GarageWiki/tree/1.0.4).

## Requirements

Game version 2.5, which is what XUtils 2 is built for, plus:

- RED4ext 1.31+, redscript, [Codeware](https://www.nexusmods.com/cyberpunk2077/mods/7087) 1.21+, TweakXL, Input Loader
- XUtils 2.0.0+ (with its `xutils.archive`) and VehicleCore 2.0.0+

The RED4ext and Codeware versions are what XUtils 2 needs.

Recommended: [Mod Settings](https://www.nexusmods.com/cyberpunk2077/mods/4885). Without it everything works, but every setting stays on its default and you can't rebind the enter key.

Optional:
- **AudioXL** for the garage music and the install and paint sounds. No AudioXL, no music, everything else works. Garage ships no tracks of its own, the music comes from music packs.
- **XOS** for Garage's own settings window: camera and lens tuning, where purchase messages show up, the advanced economy sliders, switches for your own garages and garage packs, and an Unban All Garages button.
- **Focus** draws the garage's depth of field with its own shaders. Without it the game's depth of field does the job, softer and with less to tune.

Not needed anymore: Cyber Engine Tweaks. Some of your cars might still want ArchiveXL, that's on the car.

## Installing

1. Install the requirements, and the requirements of the requirements.
2. Install Garage, VehicleCore and XUtils from the same release. Mixing releases is the number one way to break things.
3. Load a save. Garages show on the map under the **Garages** filter.
4. Drive onto a garage's service deck. A distance readout counts you in and says **Exit Vehicle** once you're close enough.
5. Get out and hold **G** (left stick click on a controller). Anywhere inside the garage works, you don't have to stand by the car.

Your first visit after loading a save opens a short guide. **Don't Show Again** turns it off, and **Show the Guide** under **Mod Settings > Garage > General** brings it back.

## Coming from GarageCore 1.x

Do it in this order, or you lose your own garages.

1. **Save your own garage files first.** If you made locations, cameras or paths with GarageLocationCreator 1.x, or installed location packs, copy `bin/x64/plugins/cyber_engine_tweaks/mods/GarageCore/data` (and `.../mods/GarageLocationCreator/data` if you have it) into `red4ext/plugins/XUtils/data/Garage/import/`. Garage converts them on your next load. [Converting old files](GC-Data.md#converting-old-files) has the details.
2. **Take out GarageCore and its five addons**: the `GarageCore`, `GarageAftermarket`, `GarageChopShop`, `GarageQuick`, `GarageRepair` and `GarageSwap` folders, both in CET's `mods` folder and in `r6/scripts`, plus `r6/tweaks/garagecore_map_filter.yaml`, `r6/input/GarageCore.xml` and `archive/pc/mod/GarageCore.archive`. Its old sounds go too, `r6/audioware/GarageCore` or `red4ext/plugins/AudioXL/sounds/GarageCore`, whichever you have. Old music packs (`r6/scripts/GarageCore-MusicPack-*`) go as well, they need their Garage update.
3. **Take out XUtils 1.x completely.** XUtils 2 stays off while any of it is installed. Its own page lists the files.
4. Install Garage 2.0 as above.

What carries over and what doesn't:
- **Your cars' builds carry over.** That's VehicleCore's save data, and VehicleCore 2.0 reads 1.x saves as they are.
- **Garage's side starts fresh**: each garage's cash and history, door states, saved Swap looks, and your Garage settings in Mod Settings. Set your settings again and carry on.
- **Service mods built on GarageCore's Lua SDK stop working** until they're ported. [Garage Services](GC-Services.md) has the new way.

## What a garage does

The hub has a button per service. A grayed button still clicks, so it can tell you why there's nothing to do.

| Button | What it does |
|--------|--------------|
| **Claim** | Puts a car you don't own on your title, so it's yours to summon like any other. The garage then won't touch another hot car for a while |
| **Parts** | Body parts, wheels, paint, interior, tint and the rest, on cars built for VehicleCore. Live previews, a cart, and rules that stop combinations that don't fit |
| **Quick** | One or two stars? A fast new look for the car on the deck. Drive it 15 m off the lot within 15 seconds and the cops lose you. The garage shuts for a game day after, either way |
| **Repair** | Quick Repair gets the car's health back. Full Repair does the dents and scratches too |
| **Sell** | List it and wait for a buyer, or take the shop's cash offer now |
| **Swap** | Every other look that car comes in, from its own files |

**Mod Settings > Garage > Services** switches them off: Aftermarket is Parts, Chop Shop is Claim and Sell, and the rest go by their own names. Switched off means no button and nothing running.

Don't want one of the garages? **Mod Settings > Garage Locations** has a switch for every garage that comes with Garage. Your own garages and garage packs switch on the Garages tab of Garage's XOS window. An off garage loses its map pin, rings, door and music. If you're in it when you flip the switch, it goes once you leave.

Some garages put a card up at the door as you drive in: the garage's name and tier, any lockdown, cooldown or sale it's sitting on, and how much cash it has. **Door Cards** under **Mod Settings > Garage > General** turns them off.

## The economy, short version

Every garage has a tier, its own cash and its own district. Prices go up with the tier, Street Cred buys you a loyalty discount, and each garage has busy days and quiet ones and wants some kinds of car more than others. Claiming or selling a stolen car puts that garage on a cooldown for hot cars, and driving off in a car you've just sold gets you banned from it for good.

The [FAQ](FAQ.md#the-economy) has the long version.

## Settings

**Mod Settings > Garage**

| Page | Setting | Default | What it does |
|------|---------|---------|--------------|
| General | Enter Garage Key / Enter Garage Key (Controller) | G / left stick click | Hold it inside the garage to go in |
| General | Block Parts When Damaged | On | Parts won't go on a badly damaged car until it's repaired. Every other service still takes it |
| General | Show the Guide | On | The guide on your first visit after each load. **Don't Show Again** on the guide turns this off |
| General | Door Cards | On | The card at the door with the garage's name, tier, status and cash |
| General | Switch Camera on Hover | Off | Hovering a part type moves the camera to it |
| Services | Aftermarket, Chop Shop, Quick Service, Repair, Swap | On | One switch per service |
| Camera | Blend Camera | Off | Fly in and out of the garage. Off fades to black on the way in and cuts on the way out |
| Camera | Cinematic Bars, Shuffle Idle Paths, Hold Previous Camera Position, Camera Shake, Depth of Field | On | What they say |
| Camera | Aperture | 2.0 | f-stop, 1.4 to 16. Lower blurs more |
| Camera | DOF Intensity | 1.0 | How strong the blur is, 0 to 3 |
| Economy | Street Economy | Standard | Relaxed: 25% cheaper, sales pay 20% more, waits and cooldowns halved. Hardcore: 35% pricier, sales pay 15% less, waits and cooldowns 50% longer |
| Economy | Living Garages | On | Busy days, quiet days, cash and demand per garage. Off makes every day an average day |
| Economy | Instant Buyers | Off | A listed car sells within an hour of game time |
| Economy | Garage Cash as a Bar, Garage Cash on One Line, Show Loyalty, Show Street Cred | Off | How the garage's cash panel looks |
| Debug | Debug Logging | Off | More in `Garage.log`, for bug reports |

**Mod Settings > Garage Music**: Enable Garage Music (on), Garage Music Volume (45, 1 to 100) and Follow Game Music Volume (on). The Acoustics page has Reverb Amount (100, 0 to 150, where 0 turns reverb off), Wall Occlusion and Garage EQ (both on). Music packs add their own switch and a Mix slider (how often that pack comes up against the others) on a Music Packs page.

**Mod Settings > Garage Locations**: one switch per garage that comes with Garage, all on.

With XOS installed, Garage gets its own window in XOS. Its tabs are General and Music (the same as the Mod Settings pages), Lens, Camera, Messages, Economy, Garages and Cheats. That's where Cooldown Multiplier, Enforce Garage Size Limits, the price multipliers, the switches for your own garages and garage packs, and Unban All Garages live.

Something not working? [Troubleshooting](Troubleshooting.md) goes symptom by symptom.

<img alt="Header-Tail" src="images/header-tail.png" />

## Building for Garage

You never register a car with Garage. Garage reads the categories your car file gives VehicleCore and builds the parts menu from them, so once VehicleCore has your car, the garage does too.

Your car still works without VehicleCore. It just loads as a plain car. See [Cars without VehicleCore](VC-Standalone.md).

### What you build

| File | Where | What it's for |
|------|-------|---------------|
| `yourcar.reds` | `r6/scripts/YourMod/` | The whole car: categories, names and prices the garage shows, which components swap and how, keys and sound |
| `yourcar_German.reds` | `r6/scripts/YourMod/` | Optional. One file per language, see [Language files](VC-Getting-Started.md#language-files) |
| `.ent` / `.app` | your archive | The components the car file points at |
| `data/cloud.json`, `data/paths/` | `r6/scripts/YourMod/` | Optional. Your car's own garage cameras, see [Garage data](GC-Data.md#where-files-live) |
| `yourcar.yaml` | `r6/tweaks/YourMod/` | The vehicle record, naming the vanilla sound profile, plus any [Garage flats](GC-Overview.md#your-cars-record) like `garageSwappable` |

### Quick start

1. Subclass `VehicleCar` and fill in `Build()`: `this.Car(...)` first, then your categories with a `.Default()` each, then the `Add*` calls that map components to them. VehicleCore finds the class by itself, nothing to call.
2. Gate every declaration in the file, imports included, with `@if(ModuleExists("VehicleCore.Internal"))`, so it compiles out cleanly when VehicleCore is missing or older than 2.0.
3. Make the appearance in `Car()` and the component names match your `.app`, character for character.
4. Run `node tools/car_check.js <your mod folder>` from the VehicleCore repository. It finds the typos the compiler can't.

That's it for Garage. Moving a car from VehicleCore 1.x? [Upgrading](VC-Upgrading.md) has the checklist.

### Guides

| | |
|--|--|
| **VehicleCore** | [Getting Started](VC-Getting-Started.md) · [Components](VC-ENT-Components.md) · [Mapping Reference](VC-Mapping-Reference.md) · [Overrides](VC-Overrides.md) · [Color Palettes](VC-Color-Palettes.md) |
| **VehicleCore extras** | [Features](VC-Features.md) · [Sound](VC-Sound.md) · [Without VehicleCore](VC-Standalone.md) · [Upgrading](VC-Upgrading.md) · [API and compatibility](VC-API.md) |
| **Garage** | [Overview](GC-Overview.md) · [Services](GC-Services.md) · [Data](GC-Data.md) |
| **Garage Location Creator** | [Guide](GLC-Guide.md) · [Location Mode](GLC-Location-Mode.md) · [Point Cloud Mode](GLC-Point-Cloud.md) · [Paths Mode](GLC-Paths.md) · [Hotkeys](GLC-Hotkeys.md) · [JSON Reference](GLC-JSON-Reference.md) |
| **Examples** | [Starter Template](Starter-Template.md) · [Complete Vehicle](Complete-Vehicle.md) · [Advanced Vehicle](Example-Advanced-Vehicle.md) |
| **Help** | [Translating](Translating.md) · [Troubleshooting](Troubleshooting.md) · [FAQ](FAQ.md) · [Reference](Reference.md) |

<img alt="Header-Dev" src="images/header-dev.png" />

### The usual suspects

**VehicleCore ignores my car.**
Nine times out of ten it's the appearance in `Car()`. VehicleCore only watches entities with that exact appearance name from your `.app`. Check case and spelling. [More checks](Troubleshooting.md#my-car-isnt-customizing-mod-authors).

**VehicleCore says a car "won't work right".**
Something in that car file didn't line up: a category with no `Default()`, a mapping on a category that doesn't exist, a sound source that isn't vanilla. Run `Game["VehicleCore.VehicleCoreBridge::Dump;"]()` in the CET console, it lists every problem. [What each one means](Troubleshooting.md#reading-vehiclecores-messages-mod-authors).

**My color change does nothing.**
The mesh needs an appearance for every color ID, in lowercase. `Metallic_red` looks for `metallic_red`.

**Everything broke after updating.**
You probably updated one of Garage, VehicleCore or XUtils and not the others. Update all three.

[Full FAQ](FAQ.md) · [Troubleshooting](Troubleshooting.md)

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Download</sub><br><a href="https://www.nexusmods.com/cyberpunk2077/mods/30297"><b>Garage on Nexus Mods</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-Getting-Started.md"><b>VehicleCore: Getting Started</b></a></td>
</tr></table>

<!-- page-nav:end -->

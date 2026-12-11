
<img alt="Garage-Header" src="images/garage-header.png" />

# Garage Wiki

> **These are the docs for GarageCore 1.0.4**, the last 1.x release on Nexus, with VehicleCore 1.0.0, XUtils 1.0.3 and GarageLocationCreator 1.0.0. Garage 2.0's docs are in the [wiki](https://github.com/CyanideX/GarageWiki/wiki).

Documentation for vehicle mod authors adding GarageCore/VehicleCore customization support.

Both mods are required. **VehicleCore** handles mesh swaps and persistent settings. **GarageCore** reads from it and drives the in-game UI.

**Also needed:** Cyber Engine Tweaks, Codeware 1.1.4+, XUtils 1.x (1.0.3 is the last one) and Mod Settings. Audioware is optional, for garage music and sounds.

<img alt="Header-Tail" src="images/header-tail.png" />

## What players get

- Full paint palette (solid, metallic, matte)
- Body part swaps (bumpers, hoods, wings, exhausts, etc.)
- Wheel designs and colors
- Window tint, brake calipers, interior colors
- All choices saved persistently per save file

## What you build

| File | Location | Purpose |
|------|---------|---------|
| `meshconfig.reds` | `r6/scripts/YourMod/` | Declares which components to swap and how |
| `init.lua` | `bin/…/mods/YourMod/` | Defines categories and options shown in the UI |
| `.ent` / `.app` | your vehicle archive | The actual mesh components the code operates on |

## Quick start

1. Create a `VehicleRegistrar` subclass in Redscript - the game engine instantiates it automatically
2. Call `VehicleCore.RegisterAndInit(vehicleConfig)` from `onInit` in Lua
3. Make sure component names in your `.ent` match what you declared in Redscript

GarageCore detects registered vehicles automatically. No extra plumbing required.

## Guides

| | |
|--|--|
| **VehicleCore** | [Getting Started](VC-Getting-Started.md) · [Components](VC-ENT-Components.md) · [Mapping Reference](VC-Mapping-Reference.md) · [Overrides](VC-Overrides.md) · [Color Palettes](VC-Color-Palettes.md) |
| **GarageCore** | [Overview](GC-Overview.md) · [Services](GC-Services.md) |
| **GarageLocationCreator** | [Guide](GLC-Guide.md) · [Location Mode](GLC-Location-Mode.md) · [Point Cloud Mode](GLC-Point-Cloud.md) · [Paths Mode](GLC-Paths.md) · [JSON Reference](GLC-JSON-Reference.md) |
| **Examples** | [Starter Template](Starter-Template.md) · [Complete Vehicle](Complete-Vehicle.md) · [Advanced Vehicle](Example-Advanced-Vehicle.md) · [FAQ](FAQ.md) · [Reference](Reference.md) |
| **Help** | [Troubleshooting](Troubleshooting.md) · [FAQ](FAQ.md) |

<img alt="Header-Dev" src="images/header-dev.png" />

## FAQ

**Why isn't VehicleCore applying changes to my vehicle?**
`baseAppearance` doesn't match the appearance name in your `.app` file. VehicleCore filters entity attach events by that name - a mismatch means your vehicle never triggers customization.

**Parts flash invisible for a moment after spawning - is that normal?**
Yes. VehicleCore runs a deferred apply 0.1s after spawn. Assign the default mesh in the `.ent` to fill the gap.

**Do I need to call anything from Lua to make the Redscript registrar work?**
No. `VehicleRegistrar` extends `ScriptableSystem` - the game instantiates it automatically when scripts load. You only need `VehicleCore.RegisterAndInit(vehicleConfig)` in Lua `onInit`.

**Can multiple components share the same subcategory ID?**
Yes. Declare the subcategory once in Lua, then reference it in as many `AddPart`, `AddAppearance`, etc. calls as needed. All linked components update together.

**What tier value should I use?**
It's a free string matched against per-garage tier filters. Common values: `"Sport"`, `"Hyper"`, `"Exotic"`, `"Classic"`, `"Premium"`, `"Muscle"`. If a garage has no tier restriction it accepts all values.

**My color change isn't working - the mesh just shows the default appearance.**
The mesh's material library needs an appearance entry for every color ID, in lowercase. `Metallic_red` maps to `metallic_red`. Missing entries fall back to `default`.

[Full FAQ](FAQ.md) · [Troubleshooting](Troubleshooting.md)

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Download</sub><br><a href="https://www.nexusmods.com/cyberpunk2077/mods/30297"><b>Garage on Nexus Mods</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-Getting-Started.md"><b>VehicleCore: Getting Started</b></a></td>
</tr></table>

<!-- page-nav:end -->

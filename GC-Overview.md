# GarageCore Overview

GarageCore is the garage UI. It reads your VehicleCore schema and drives the **PARTS** button in the service hub.

## What GarageCore reads from your schema

| Field | Used for |
|-------|---------|
| `id` | Matching to VehicleCore's registered vehicle |
| `displayName` | Vehicle name shown in the UI |
| `vehicleRecord` | Linking to the correct TweakDB record |
| `tier` | Tier check against garage unlock level |
| `categories` | Building the parts browser: sections, subcategories, choices |
| `categories[id].section` | Tab grouping (paint, body, wheels, interior, misc) |
| `categories[id].type` | `"part"` = discrete options / `"color"` = palette picker |
| `categories[id].choicePrices` | Price displayed per option |
| `constraints` | Checked live while browsing to prevent conflicting combinations |
| `virtualGroups` | Combined entries like "Rims (All)" |
| `pointCloudSlots` | Maps subcategory IDs to 3D color picker camera positions |
| `idlePaths` | Vehicle-specific cinematic paths for the garage idle view |
| `pointCloud` | Baseline camera positions for the 3D color picker |

## Sections (tabs)

| `section` value | Tab |
|-----------------|-----|
| `"paint"` | Paint |
| `"body"` | Body |
| `"wheels"` | Wheels |
| `"interior"` | Interior |
| `"misc"` | Misc |

Those five are the only tabs. A category with any other `section` never shows up.

## PARTS flow

1. GarageCore checks if the vehicle near the garage is registered with VehicleCore
2. If it is, the PARTS button becomes active
3. The PARTS screen reads `vehicleConfig.categories` to build sections and options
4. Prices come from your `P()` and `C()` definitions
5. Hovering an option fires a live preview via VehicleCore's preview layer (non-persistent). Any parts your constraints drag along show in the preview too
6. Picking an option checks it against what's installed plus what's already in the cart. If it changes other parts, the player gets a "this also changes..." popup, and those parts go in the cart with it
7. Checking out (or Buy Now on a single part) writes the purchase to VehicleCore's persistent layer

The preview, the warning icons, the popup and the cart all work from the same answer, so what the player sees is what they pay for. See [Constraints](VC-Getting-Started.md#constraints) for how the rules behave.

For unregistered vehicles the PARTS button routes to an "unavailable" screen.

## SWAP button

SWAP shows appearance variants from your `.app` file. It works for all vehicles - not just VehicleCore-registered ones. It reads game-native appearance data, not your schema. If your vehicle has only one base appearance, SWAP routes to an "unavailable" screen.

## Ownership

GarageCore tracks which parts a player has purchased per vehicle. Purchased parts can be re-applied for free. Ownership is stored in VehicleCore's persistent system (`VCSystem`) and persists across saves.

## Service fees

Each subcategory can carry a service fee on top of the part price (default 250 eddies). GarageCore reads the fee through a bridge override - no action needed on your end.

## Services

The hub screen's buttons — Repair, Sell, Quick, etc. — are each a separate service module. GarageCore ships with six first-party services and exposes the same framework to third-party mods.

Each service consists of:
- A Redscript `ServiceModuleRegistrar` that creates screens and returns a `ServiceDescriptor`
- A `ServiceClickHandler` that routes navigation when the button is clicked
- An optional `GarageScreen` subclass for a confirm/info UI
- A Lua bridge wired through `GC.registerModuleRegistrar()`

For how to build a new service, see [GarageCore Services](GC-Services.md).

---

To create a garage location for your vehicle, see [GarageLocationCreator](GLC-Guide.md).

Garage won't open, or a player says it won't? See [Troubleshooting](Troubleshooting.md).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-Color-Palettes.md"><b>VehicleCore: Color Palettes</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GC-Services.md"><b>GarageCore: Services</b></a></td>
</tr></table>

<!-- page-nav:end -->

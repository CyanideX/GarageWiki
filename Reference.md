# Reference

Quick answers for "what is X and when do I need it?" Terms are grouped by topic.

---

## Vehicle identity

**`vehicleId`**
Short internal ID for the vehicle (e.g. `n"s30"`). Must be unique across all installed mods. Used as the key in VCSystem's persistent storage, in pointCloud filenames, and to match your Lua schema to the Redscript config. Must be lowercase letters, numbers, and underscores only.

**`recordId`**
The TweakDB spawn record (e.g. `t"Vehicle.s30_base"`). VehicleCore uses this to track entity spawns - if it's wrong, customization never fires.

**`baseAppearance`**
The appearance name in your `.app` file that VehicleCore's `Entity/Attach` callback filters by (e.g. `n"s30_base"`). Must match exactly. **This is the most common setup mistake.** A mismatch means your vehicle spawns but never triggers customization. Not the same as mesh-level material appearances like `metallic_blue` - those are entries in your `.mesh` file, set separately via `meshAppearance`.

**`colorPickerPath`**
Path to the Crystal Coat inkwidget for this vehicle. Convention: `{pathPrefix}\\colorpicker\\vehicle_visual_customization.inkwidget`. Leave empty to use the system default. Each SDH0 vehicle has its own copy.

**`skipSecondaryColor`**
Set `true` to hide the secondary color swatch in Crystal Coat. Use when your vehicle has no `car_secpaint` subcategory, or when `car_secpaint` is repurposed for something like interior accents.

**`tier`**
A free string (e.g. `"Sport"`, `"Hyper"`, `"Exotic"`, `"Classic"`, `"Premium"`, `"Muscle"`) matched against per-garage tier filters. Garages can be configured to block or price-adjust certain tiers. If no garage filters by tier, the value doesn't matter - set whatever makes sense for the vehicle.

**`pathPrefix`**
Archive path to your mesh folder (e.g. `"sdh0\\nissan\\s30"`). Use `\\` as separator. VehicleCore prepends this to every constructed mesh path.

**`modelPrefix`**
Filename prefix prepended to every mesh VehicleCore constructs (e.g. `"s30"`). In practice this is usually the same short name as `vehicleId`.

---

## Mesh paths and options

**meshBase**
The middle portion of a mesh filename, passed to `AddPart` and related methods (e.g. `"hood_00"`). VehicleCore appends `_{letter}.mesh` and prepends `{pathPrefix}\mesh\{modelPrefix}_` to build the full archive path.

**Option letter**
VehicleCore derives a single-character letter from the choice name: `OptionA` = `a`, `OptionB` = `b`, etc. This letter is the suffix on your mesh files. Only the `_a` (first) variant needs to be registered in the `.app` - VehicleCore constructs and loads all others at runtime.

**`OptionNone`**
Special choice value that hides the component entirely (`TemporaryHide(true)`) instead of loading a mesh. No mesh file is needed. Use it for parts that can be fully removed (spoilers, mirrors, accessories). Always call `SetDefault(n"subcatId", n"OptionNone")` for parts that should be hidden by default.

**Mesh naming convention**
`{vehicleName}_{partName}_{letter}.mesh` - vehicle name at the start, part name in the middle, letter at the end. Example: `s30_hood_00_a.mesh`, `s30_hood_00_b.mesh`.

---

## Mapping methods

**`AddPart`**
Swaps a mesh by option letter. Use for parts with physically different variants (different shapes). Hides the component on `OptionNone`.

**`AddAppearance`**
Changes only the material appearance - no mesh swap. Use when the mesh never changes and you only want a color change (body panels, windows, calipers).

**`AddVisiblePart`**
Shows or hides a component. No mesh swap, no appearance change. Use for binary accessories (antenna, roof panel, bobble head) - mesh is in the `.app`, you just show or hide it.

**`AddPaintedPart`**
Swaps the mesh by option letter AND sets a material appearance from a color subcategory. Use for parts that have multiple shape variants AND take a paint color (bumper paint layer, hood paint panel, sticker layer).

**`AddPartWithShadow`**
Registers a mesh part and its shadow in one call - both swap together. Use any time a swappable body part has a corresponding shadow mesh.

**`AddWheelPair`**
Sets up face + rim components for one axle (left + right sides, 4 mappings total). Use for wheel design changes on front or rear axle.

**`AddQuad`**
Four components (FL/FR/BL/BR) sharing one subcategory. Use for tires where all four corners use the same mesh.

**`AddQuadAppearance`**
Four components, appearance-only, same subcategory. Use for brake calipers - same color on all four corners.

**`AddFixedShadow`**
A shadow that is always visible, no letter suffix. Use for a persistent shadow that doesn't need variants.

**`SetDefault`**
Sets the choice VehicleCore falls back to when no saved value exists for a subcategory (first load, fresh save). **Without a default, parts may be invisible on first spawn.** Set a default for every subcategory that should have a visible part by default.

**`DoorConfig`**
Animation durations for hood, trunk, and window open/close in the garage view. Only needed if your vehicle has animated doors GarageCore should trigger. Leave null to skip.

---

## Appearance types

Passed to `AddAppearance`, `AddPaintedPart`, etc. as the `appType` argument. GarageCore uses this for UI grouping. Pick the one that matches the component's role.

| Type | Use for |
|------|---------|
| `n"paint"` | Body panels and exterior parts that take body color |
| `n"seat"` | Seat upholstery |
| `n"interior"` | Door panels, dashboard, non-seat interior trim |
| `n"wheel"` | Wheel faces and rims |
| `n"brake"` | Brake calipers |
| `n"tint"` | Window glass |
| `n"option"` | Livery/sticker layers, other custom colors |

`n"seat"` and `n"interior"` use the same `SEAT_COLORS` palette but tell GarageCore which UI section they belong to.

---

## Lua schema fields

**`P()` - part category builder**
`P(displayName, section, description, choices)` - builds a discrete-choice category. Each choice is `{id, name, description, price}`. Use for anything with named variants (hood styles, bumper designs, wheel designs, accessories). Choice IDs must be `OptionA`, `OptionB`, `OptionNone`, etc.

**`C()` - color category builder**
`C(displayName, section, description, colors, priceFunc)` - builds a palette picker. `colors` is an array of color ID strings (they're also the mesh appearance names); `priceFunc` is called per color to determine the price. Use for paint, rims, brakes, window tint, interior colors - anything that uses a color swatch picker rather than named options.

The key difference: `P()` shows named choices in a list; `C()` shows a color palette grid.

**subcategory** (also called "group name")
The ID that connects a Lua category to a Redscript mapping (e.g. `"hood"`, `"car_paint"`). Defined once in Lua, referenced in every `AddPart` / `AddAppearance` / etc. call that should respond to it. Multiple components can share one subcategory - they all update together.

**section**
The tab a category appears under in the PARTS screen. Values: `"paint"`, `"body"`, `"wheels"`, `"interior"`, `"misc"`. Those are the only five, and a category with any other string never shows up.

**constraints**
Prevent incompatible part combinations. GarageCore checks them live while the player browses, against what's installed plus what's in the cart. Use when two or more parts physically can't coexist (e.g. a wide fender requires a different bumper; a popup headlight requires a specific trunk). One rule covers both ends of the same clash; add a rule from the other side when you want to pick where the other part lands, or when it's a separate requirement. Works on colors too. See [Getting Started - Constraints](VC-Getting-Started.md#constraints).

**virtualGroups**
A UI-only grouping that lets one entry control multiple subcategories at once ("Rims (All)" sets both front and rear rim color). VehicleCore auto-detects groups when subcategories in the same section share the same choice list. The built-in `wheel_all` / `wheel_all_color` switch on whenever both subcategories exist, so turn them off if your front and rear don't actually match. Add custom ones or suppress defaults via `vehicleConfig.virtualGroups`. See [Getting Started](VC-Getting-Started.md#virtual-groups).

**pointCloudSlots**
Maps subcategory IDs to 3D color picker camera positions. One slot per part area. When a player opens a subcategory in the PARTS screen (or hovers it, with **Switch Camera on Hover** on), GarageCore moves the camera to the matching slot. Omit if you don't use the 3D color picker. Camera positions are captured with GLC - see [Point Cloud mode](GLC-Point-Cloud.md).

**idlePaths**
Vehicle-specific cinematic camera paths GarageCore plays as idle animations in the garage view. Load from `data/idlePaths.json` (captured with GLC Paths mode, Vehicle scope). If not set, the garage plays its own generic paths for that vehicle.

**bboxOverride**
Manual bounding box dimensions for the vehicle. The auto-measured values are wrong for vehicles that ride very low (the geometric center ends up below the ground plane). The `centerOffset.z` field shifts the center up. Only needed when the color picker camera orbit or GLC point cloud capture behaves oddly.

**langFiles**
Provides translated display names and descriptions. Load with `loadLocalLangDir("lang")`, place JSON files in `mods/YourMod/lang/de_de.json` etc. (lowercase, underscore). VehicleCore picks the file for the active game language; if there isn't one, the names from `init.lua` show. Optional - most mods don't use it. See [Language files](VC-Getting-Started.md#language-files).

---

## Architecture concepts

**VehicleRegistrar**
The base class to extend for registering a vehicle. Extends `ScriptableSystem` - the game engine instantiates it automatically when scripts load and calls `RegisterVehicleConfig`. You never need to call registration manually from Lua.

**VehicleOverride**
Escape hatch for logic that can't be expressed as mappings. Extend it and set `config.overrides`. `ApplyCustomOverrides` runs after all regular mappings on every apply pass. Use when: a component's mesh letter is clamped across a range, one subcategory affects a component also controlled by another, or multiple components must update atomically. See [Overrides](VC-Overrides.md).

**Vehicle Resources**
SDH0's shared material archive (`color_pack.ent`). Provides the mesh appearances backing `Palettes.PAINT_COLORS`, `SEAT_COLORS`, etc. If you use the shared palettes, either depend on Vehicle Resources or implement the same appearance names (`metallic_red`, `chrome`, etc.) in your own archive. See [Color Palettes](VC-Color-Palettes.md).

**VCSystem**
VehicleCore's persistent settings store. Holds all player choices (current + preview) per vehicle per save file. You never access it directly in normal use - VehicleCore handles reads and writes. Comes up when writing a `VehicleOverride` - you need to read current values via `watcher.GetSettingForMapping`.

---

## GLC terms

**slot** (Point Cloud)
A named camera position in the 3D color picker. Each slot has an `id` (e.g. `"hood"`) and a `maps` list of subcategory IDs that share that camera position. Captured with GLC and stored in `data/pointCloud.json`. See [Point Cloud mode](GLC-Point-Cloud.md).

**lookAt**
A world-space point used as the depth-of-field focus during idle camera paths and point cloud positions. The camera moves along its path while the DOF focus stays locked to this point. Optional on both path keyframes and point cloud positions.

**orbitCenter**
The world-space center of the vehicle's bounding box, stored in `pointCloud.json`. GarageCore uses it as the default orbit target for the color picker camera when no specific slot is active.

**idlePaths.json**
Exported camera path data from GLC Paths mode (Vehicle scope). An array of path objects, each with keyframes, duration, and interpolation settings. GarageCore plays these as cinematic idle animations when your vehicle is on the garage service deck. Don't hand-author this - use GLC to capture keyframes.

**pointCloud.json**
Exported camera position data from GLC Point Cloud mode. One position per slot, plus four fixed entries (`default`, `checkout`, `showcase`, `stock`). Don't hand-author this - use GLC to capture positions.

**garage location**
The JSON record that makes a garage appear on the map and activates when the player approaches. Contains the world position, vehicle size limits, door entity, player spawn, and audio emitter. Created and exported with GLC Location mode. See [JSON Reference](GLC-JSON-Reference.md).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="Troubleshooting.md"><b>Help: Troubleshooting</b></a></td>

</tr></table>

<!-- page-nav:end -->

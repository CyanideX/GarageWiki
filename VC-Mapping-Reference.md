# VehicleCore - Mapping Reference

All builder methods on `VehicleMeshConfig`. Every method returns `ref<VehicleMeshConfig>` for chaining.

---

## VehicleMeshConfig fields

| Field | Type | Required | Description |
|-------|------|----------|-------------|
| `vehicleId` | `CName` | Yes | Unique vehicle ID. Must match Lua `id`. |
| `recordId` | `TweakDBID` | Yes | TweakDB record. Must be valid for entity tracking. |
| `pathPrefix` | `String` | Yes | Path to mesh folder in archive. Use `\\` as separator. |
| `modelPrefix` | `String` | Yes | Filename prefix prepended to every constructed mesh path. |
| `baseAppearance` | `CName` | Yes | Must match an appearance name in your `.app` file. |
| `colorPickerPath` | `String` | No | Path to the Crystal Coat (color picker) inkwidget for this vehicle. Convention: `{pathPrefix}\\colorpicker\\vehicle_visual_customization.inkwidget`. Leave empty for the system default. |
| `skipSecondaryColor` | `Bool` | No | When `true`, skips the secondary color mode in the game's color picker (Crystal Coat). Set for vehicles without a `car_secpaint` subcategory. Default `false`. |
| `doorConfig` | `ref<DoorConfig>` | No | Hood, trunk and window animation durations. Null keeps the game's own. |
| `overrides` | `ref<VehicleOverride>` | No | Custom logic hook. Null for most vehicles. |

---

## Mesh mapping methods

### AddPart

Swaps a mesh by option letter. Hides the component when the choice is `OptionNone`.

```swift
config.AddPart(comp: CName, subcat: CName, meshBase: String);
```

Path: `{pathPrefix}\mesh\{modelPrefix}_{meshBase}_{letter}.mesh`

### AddShadow

Same as `AddPart` but uses the `shadow` folder.

```swift
config.AddShadow(comp: CName, subcat: CName, meshBase: String);
```

Path: `{pathPrefix}\shadow\{modelPrefix}_{meshBase}_{letter}.mesh`

### AddPartWithShadow

Registers a mesh part and its shadow in one call. Both swap together.

```swift
config.AddPartWithShadow(
    comp: CName, shadowComp: CName,
    subcat: CName,
    meshBase: String, shadowMesh: String
);
```

### AddPaintedPart

Swaps a mesh AND sets a material appearance from a color subcategory.

```swift
config.AddPaintedPart(
    comp: CName,        // component
    subcat: CName,      // shape subcategory (drives mesh letter)
    meshBase: String,
    colorSubcat: CName, // color subcategory (drives meshAppearance)
    colorType: CName    // appearance type: n"paint", n"seat", n"interior", etc.
);
```

### AddPaintedPartWithShadow

Painted piece + structural piece + shadow, all sharing one subcategory.

```swift
config.AddPaintedPartWithShadow(
    paintComp: CName, partComp: CName, shadowComp: CName,
    subcat: CName,
    paintMesh: String, partMesh: String, shadowMesh: String,
    colorSubcat: CName, colorType: CName
);
```

### AddAppearance

Changes only the material appearance. No mesh swap.

```swift
config.AddAppearance(comp: CName, subcat: CName, appType: CName);
```

The choice value is lowercased and set as `meshAppearance`.

### AddVisiblePart

Show or hide a component. No mesh swap, no appearance change. Mesh assigned in `.ent`.

```swift
config.AddVisiblePart(comp: CName, subcat: CName);
// OptionNone -> hidden, any other choice -> visible
```

### AddWheelPair

Two face + two rim components (left and right). Mesh + appearance on all four.

```swift
config.AddWheelPair(
    faceL: CName, faceR: CName,
    rimL: CName,  rimR: CName,
    subcat: CName,
    faceMesh: String, rimMesh: String,
    faceColor: CName, rimColor: CName
);
```

Creates four mappings. Face components get `faceColor`; rim components get `rimColor`.

### AddQuad

Four components (FL, FR, BL, BR) sharing one subcategory. Front pair uses `frontMesh`, rear pair uses `rearMesh`.

```swift
config.AddQuad(
    fl: CName, fr: CName, bl: CName, br: CName,
    subcat: CName,
    frontMesh: String, rearMesh: String
);
```

### AddQuadAppearance

Four components, appearance-only, same subcategory and type for all four.

```swift
config.AddQuadAppearance(
    fl: CName, fr: CName, bl: CName, br: CName,
    subcat: CName, appType: CName
);
```

### AddFixedShadow

A shadow that is always visible regardless of variant. No letter suffix in the path.

```swift
config.AddFixedShadow(comp: CName, subcat: CName, meshBase: String);
```

Path: `{pathPrefix}\shadow\{modelPrefix}_{meshBase}.mesh`

---

## SetDefault

```swift
config.SetDefault(subcatId: CName, choiceId: CName) -> ref<VehicleMeshConfig>
```

Sets the default choice when no saved value exists. Returns `this` for chaining.

```swift
config.SetDefault(n"car_paint",   n"Metallic_red")
     .SetDefault(n"hood",         n"OptionA")
     .SetDefault(n"rear_wing",    n"OptionNone");
```

---

## DoorConfig

```swift
DoorConfig.Create(
    hoodOpen: Float,   hoodClose: Float,
    trunkOpen: Float,  trunkClose: Float,
    windowOpen: Float, windowClose: Float,
    windowFast: Float  // fast close duration for windows
) -> ref<DoorConfig>
```

All values in seconds. Leave `config.doorConfig` null to keep the game's own timings.

---

## VehicleOverride

Escape hatch for logic that can't be expressed as mappings. Extend this class and set `config.overrides`:

```swift
public class MyCarOverride extends VehicleOverride {
    public func ApplyCustomOverrides(
        vehicle: ref<VehicleObject>,
        vehData: ref<VehicleRuntimeData>,
        config: ref<VehicleMeshConfig>,
        system: ref<VCSystem>
    ) -> Void {
        // read subcategory values and call VC_ApplyLetterMesh directly
    }
}

// In your config function:
config.overrides = new MyCarOverride();
```

`ApplyCustomOverrides` runs at the end of every `ApplyAllCustomizations` pass, after all regular mappings. See [Overrides](VC-Overrides.md) for examples.

---

## VehicleRegistrar

Every vehicle mod needs a registrar. Extend `VehicleRegistrar` and implement `CreateConfig`:

```swift
public class MyCarRegistrar extends VehicleRegistrar {
    public func CreateConfig() -> ref<VehicleMeshConfig> {
        return MyCar_CreateConfig();
    }
}
```

`VehicleRegistrar` extends `ScriptableSystem`. The game engine instantiates it automatically on script attach and calls `RegisterVehicleConfig`. No explicit registration step is needed in Lua. The class name must be globally unique across all installed mods.

---

## Appearance type values

| Value | Use for |
|-------|---------|
| `n"paint"` | Body panels, exterior parts that take body color |
| `n"seat"` | Seat upholstery |
| `n"interior"` | Door panels, dashboard, non-seat interior trim |
| `n"wheel"` | Wheel faces and rims |
| `n"brake"` | Brake calipers |
| `n"tint"` | Window glass |
| `n"option"` | Livery/sticker layers, other custom colors |

---

## Mapping type summary

| Method | Mesh swap | Appearance | Shadow |
|--------|-----------|------------|--------|
| `AddPart` | Yes | No | No |
| `AddShadow` | Yes | No | shadow folder |
| `AddPartWithShadow` | Yes | No | Yes |
| `AddPaintedPart` | Yes | Yes | No |
| `AddPaintedPartWithShadow` | Yes | Yes | Yes |
| `AddAppearance` | No | Yes | No |
| `AddVisiblePart` | No | No | No |
| `AddWheelPair` | Yes | Yes (per color subcat) | No |
| `AddQuad` | Yes | No | No |
| `AddQuadAppearance` | No | Yes | No |
| `AddFixedShadow` | Yes (fixed) | No | shadow folder |

---

## Mesh path formula

```
Part mesh:    {pathPrefix}\mesh\{modelPrefix}_{meshBase}_{letter}.mesh
Shadow:       {pathPrefix}\shadow\{modelPrefix}_{meshBase}_{letter}.mesh
Fixed shadow: {pathPrefix}\shadow\{modelPrefix}_{meshBase}.mesh
```

`letter` derivation:
- `OptionA` = `a`, `OptionB` = `b`, ...
- `OptionNone` = component hidden, no path constructed
- Custom: anything after stripping `Option` prefix, lowercased

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-ENT-Components.md"><b>VehicleCore: Components</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-Overrides.md"><b>VehicleCore: Overrides</b></a></td>
</tr></table>

<!-- page-nav:end -->

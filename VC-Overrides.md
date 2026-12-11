# VehicleCore - Overrides

Overrides handle logic that can't be expressed as mappings. If you need one, you'll know.

## When you need an override

- A component's mesh letter is clamped across a range (e.g. options A-R all use mesh `a`)
- One subcategory affects a component also controlled by a second subcategory
- Multiple components must show/hide atomically when a single subcategory changes
- A mesh depends on a combination of two subcategory values

---

## Setup

```swift
import VehicleCore.*

public class MyCarOverride extends VehicleOverride {
    public func ApplyCustomOverrides(
        vehicle: ref<VehicleObject>,
        vehData: ref<VehicleRuntimeData>,
        config: ref<VehicleMeshConfig>,
        system: ref<VCSystem>
    ) -> Void {
        let watcher = VehicleEntityWatcher.Get();
        if !IsDefined(watcher) { return; }

        let hood  = watcher.GetSettingForMapping(system, config, n"hood");
        let paint = watcher.GetSettingForMapping(system, config, n"car_paint");

        this.ApplyHoodComplex(vehData, hood, paint);
    }
}

// In your config function:
config.overrides = new MyCarOverride();
```

`ApplyCustomOverrides` runs after all regular mappings in every `ApplyAllCustomizations` pass.

---

## Core utility: VC_ApplyLetterMesh

```swift
VC_ApplyLetterMesh(
    vehData:    ref<VehicleRuntimeData>,
    compName:   CName,   // component name from .ent
    meshBase:   String,  // filename base, no letter or .mesh suffix
    letter:     String,  // "a", "b", etc. -- "" hides the component
    folder:     String,  // "mesh" or "shadow"
    appearance: CName    // n"" = don't touch; non-empty sets meshAppearance first
) -> Void
```

Pass `""` for `letter` to hide the component (same behavior as `OptionNone`).

---

## Reading current values

Always read through the watcher, not `VCSystem` directly. The watcher applies the priority chain (preview > saved > config default > system default):

```swift
let watcher = VehicleEntityWatcher.Get();
let value = watcher.GetSettingForMapping(system, config, n"subcategory_id");

// Convert a CName choice to its letter string:
let letter = VC_CNameToLetter(choice); // n"OptionA" -> "a", n"OptionNone" -> ""
```

---

## Example 1: Letter clamping (F40 wing)

Options A-R share a single mesh (letter `a`). Options S+ each get their own mesh.

```swift
private func GetWing02Letter(wingChoice: CName) -> String {
    // A through R all use the same base mesh
    if Equals(wingChoice, n"OptionA") || Equals(wingChoice, n"OptionB")
        || /* ... through */ Equals(wingChoice, n"OptionR") {
        return "a";
    }
    return VC_CNameToLetter(wingChoice);
}

private func ApplyWing02(vehData: ref<VehicleRuntimeData>, compName: CName, wingChoice: CName, appearance: CName) -> Void {
    VC_ApplyLetterMesh(vehData, compName, "wing_02", this.GetWing02Letter(wingChoice), "mesh", appearance);
}
```

---

## Example 2: Cross-subcategory coupling (F40 hood/window)

The rear window mesh changes based on the hood choice. It can't be a normal mapping because the `window_b` component is also controlled by `window_tint`.

```swift
private func ApplyHoodWindow(vehData: ref<VehicleRuntimeData>, hoodChoice: CName, tint: CName) -> Void {
    let mesh = vehData.GetMesh(n"window_b");
    if !IsDefined(mesh) { return; }
    mesh.TemporaryHide(false);

    // Several hood options use the same window shape
    let letter: String;
    if Equals(hoodChoice, n"OptionA") || Equals(hoodChoice, n"OptionD")
        || Equals(hoodChoice, n"OptionE") || Equals(hoodChoice, n"OptionF") {
        letter = "a";
    } else {
        letter = VC_CNameToLetter(hoodChoice);
    }

    // Set appearance before mesh swap, then call LoadAppearance once
    mesh.meshAppearance = VC_CNameToAppearance(tint);
    let path = ResRef.FromString(s"\(vehData.pathPrefix)\\mesh\\\(vehData.modelPrefix)_window_b_01_\(letter).mesh");
    if VC_ValidateMeshCached(vehData, path, VC_PairKey(VC_CNameKey(n"window_b"), VC_CNameKey(StringToName(letter)))) {
        vehData.StoreToken(n"window_b", path);
        mesh.mesh *= path;
    }
    mesh.LoadAppearance();
}
```

Key rules:
- Call `vehData.GetMesh(n"component_name")` to get the live component
- Set `meshAppearance` before `mesh.mesh *=` and before `LoadAppearance()`, never after
- Call `vehData.StoreToken(compName, path)` before `mesh.mesh *=` to prevent GC dropping the resource
- `VC_ValidateMeshCached` checks the file exists and caches the result

---

## Example 3: Multi-component unit (Countach wing)

13 components that all show/hide together, with different clamping rules per group.

```swift
private func ApplyWing(vehData: ref<VehicleRuntimeData>, choice: CName, paint: CName, secpaint: CName, livery: CName) -> Void {
    if Equals(choice, n"OptionNone") {
        this.HideMesh(vehData, n"wing_00");
        this.HideMesh(vehData, n"wing_01");
        // ... all wing components
        return;
    }

    // Options I-S remap to letter "h" for the wing_00 group
    let usesHSuffix = this.IsOptionI_S(choice);
    let letter00 = usesHSuffix ? "h" : VC_CNameToLetter(choice);

    VC_ApplyLetterMesh(vehData, n"wing_00",          "wing_00",        letter00,                  "mesh",   n"");
    VC_ApplyLetterMesh(vehData, n"wing_00_secpaint",  "wing_paint_00",  letter00,                  "mesh",   secpaint);
    VC_ApplyLetterMesh(vehData, n"wing_st_00",        "wing_st_00",     letter00,                  "mesh",   livery);
    VC_ApplyLetterMesh(vehData, n"wing_00_shadow",    "wing_00_shadow", VC_CNameToLetter(choice),  "shadow", n"");
}

private func HideMesh(vehData: ref<VehicleRuntimeData>, compName: CName) -> Void {
    let mesh = vehData.GetMesh(compName);
    if IsDefined(mesh) { mesh.TemporaryHide(true); }
}
```

---

## Example 4: Two-subcategory trunk (Countach)

The trunk mesh is determined by both the exhaust choice and the bumper choice.

```swift
private func ApplyTrunk(vehData: ref<VehicleRuntimeData>, exhaust: CName, bumperBack: CName, paint: CName, livery: CName) -> Void {
    let exhaustLetter = VC_CNameToLetter(exhaust);
    let bumperLetter  = VC_CNameToLetter(bumperBack);

    // Trunk panels driven by exhaust
    VC_ApplyLetterMesh(vehData, n"trunk_00",       "trunk_00",       exhaustLetter, "mesh", n"");
    VC_ApplyLetterMesh(vehData, n"trunk_00_paint", "trunk_00_paint", exhaustLetter, "mesh", paint);
    VC_ApplyLetterMesh(vehData, n"trunk_00_st",    "trunk_00_st",    exhaustLetter, "mesh", livery);

    // Rear bumper trunk section driven by bumper
    VC_ApplyLetterMesh(vehData, n"bumper_back_trunk", "bumper_back_tunk_00", bumperLetter, "mesh", n"");
}
```

---

## Livery

Livery is a color subcategory for sticker/decal layers. Every painted body component that supports livery gets a parallel `_st` component.

In Redscript, use `n"livery"` as the color subcategory and `n"option"` as the appearance type:

```swift
config.AddPaintedPart(n"hood_st", n"hood", "hood_st_00", n"livery", n"option");
```

Livery can be **color-based** (`C()` - one design, multiple colors) or **design-based** (`P()` - multiple distinct graphics). See [Color Palettes](VC-Color-Palettes.md) for both patterns.

---

## Popup headlights (F40 pattern)

Popup headlights require a player-mounted hotkey to animate. This is independent of VehicleCore - it uses a vehicle-specific `ScriptableSystem` plus `@wrapMethod` on `VehicleComponent`.

```swift
public class YourCarSystem extends ScriptableSystem {
    private let m_hotkeysRegistered: Bool = false;
    private let m_isOpen: Bool = false;

    public func RegisterHotkey() {
        if !this.m_hotkeysRegistered {
            GameInstance.GetCallbackSystem()
                .RegisterCallback(n"Input/Key", this, n"OnKeyInput")
                .AddTarget(InputTarget.Key(EInputKey.IK_V));
            this.m_hotkeysRegistered = true;
        }
    }

    public func UnregisterHotkey() {
        if this.m_hotkeysRegistered {
            GameInstance.GetCallbackSystem().UnregisterCallback(n"Input/Key", this, n"OnKeyInput");
            this.m_hotkeysRegistered = false;
        }
    }

    private cb func OnKeyInput(evt: ref<KeyInputEvent>) {
        if Equals(evt.GetAction(), EInputAction.IACT_Release) {
            this.TogglePopup();
        }
    }

    public func TogglePopup() -> Void {
        let animFeature = new AnimFeature_PartData();
        animFeature.state    = this.m_isOpen ? 1 : 3;
        animFeature.duration = this.m_isOpen ? 0.5 : 1.0;
        AnimationControllerComponent.ApplyFeatureToReplicate(
            GetPlayer(GetGameInstance()).GetMountedVehicle(),
            n"seat_back_left_window",  // animation slot name for your popup rig
            animFeature
        );
        this.m_isOpen = !this.m_isOpen;
    }
}

@wrapMethod(VehicleComponent)
protected cb func OnMountingEvent(evt: ref<MountingEvent>) -> Bool {
    let result = wrappedMethod(evt);
    let child = GameInstance.FindEntityByID(GetGameInstance(), evt.request.lowLevelMountingInfo.childId) as GameObject;
    if child.IsPlayer() {
        let vehicleRecord: ref<Vehicle_Record>;
        VehicleComponent.GetVehicleRecord(this.GetVehicle(), vehicleRecord);
        if IsDefined(vehicleRecord) && Equals(vehicleRecord.GetID(), t"Vehicle.your_car_base") {
            let system = GameInstance.GetScriptableSystemsContainer(GetGameInstance())
                .Get(n"YourMod.YourCarSystem") as YourCarSystem;
            if IsDefined(system) { system.RegisterHotkey(); }
        }
    }
    return result;
}

@wrapMethod(VehicleComponent)
protected cb func OnUnmountingEvent(evt: ref<UnmountingEvent>) -> Bool {
    let result = wrappedMethod(evt);
    // same check, call system.UnregisterHotkey()
    return result;
}
```

- Replace `n"seat_back_left_window"` with the animation slot name for your popup mechanism
- `animFeature.state` values and durations must match your `.ent` animation rig
- Replace the TweakDB record check with your vehicle's record ID

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-Mapping-Reference.md"><b>VehicleCore: Mapping Reference</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-Color-Palettes.md"><b>VehicleCore: Color Palettes</b></a></td>
</tr></table>

<!-- page-nav:end -->

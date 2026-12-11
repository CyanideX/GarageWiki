# VehicleCore: Features

A feature is anything a car does beyond its parts: popup headlights, a folding roof, an air brake, a flap that opens under throttle. VehicleCore ships the common ones as one-liners in your car's `Build()`. Anything else is a small `VehicleFeature` class in the same file, and VehicleCore does the plumbing for it (keys, tap and hold, headlights, drive input, per-car state).

Everything here is in the `VehicleCore.Features` module. A car file already imports it, behind the same gate as everything else:

```swift
@if(ModuleExists("VehicleCore.Internal"))
import VehicleCore.Schema.*

@if(ModuleExists("VehicleCore.Internal"))
import VehicleCore.Features.*
```

A feature class gets the same `@if` above it, like every other declaration in the file.

---

## Shared toggles: AddToggle

An animated part on a shared key. There are three built-in keys:

| Binding | Default key | Mod Settings name | For |
|---|---|---|---|
| `n"popup"` | V | Popup Headlights | Popup headlights |
| `n"roof"` | O | Roof | Convertible roofs |
| `n"air"` | U | Air | Air (suspension, vents, flaps, whatever your rig calls air) |

Every car with popups uses the same popup key, every convertible the same roof key. Players rebind them under Mod Settings > Vehicle Core > Vehicle Controls (Mod Settings is optional, without it the defaults apply). The key only listens while the player sits in a car that uses it, so V does nothing special in a car without popups.

One line per animation slot. Slots on the same binding move together:

```swift
this.AddToggle(n"roof", n"seat_back_left_window", 5.0, 5.0).Fast(2.5, 2.5);
this.AddToggle(n"roof", n"seat_back_right_window", 2.5, 1.0).Fast(1.5, 1.0);
//             binding  animation slot             on   off   (seconds)
```

That's the Ferrari 458 Spider's roof. Each press flips every slot on that binding between on and off, and the key is ignored until the longest animation has finished (plus half a second), so mashing it won't tangle the rig.

The slot is an animation slot in your car's anim graph, not a component name. VehicleCore sends it an `AnimFeature_PartData` with a state and a duration, the same thing door and window animations get.

### .Fast(on, off)

A second set of durations, played when the player holds the key (0.3 s or longer). A tap plays the normal ones. Without `.Fast()` anywhere on the binding, the toggle fires when the key is released.

One `.Fast()` switches the whole binding to tap and hold. A slot without its own `.Fast()` plays its normal times on a hold too. The 911 Targa's roof does that: only its left slot has fast times.

### .States(on, off)

The state numbers sent for on and off. The default is 3 for on and 1 for off. Some rigs are built the other way round:

```swift
this.AddToggle(n"popup", n"seat_back_left_window", 1.0, 2.5).States(1, 3).FollowHeadlights();
this.AddToggle(n"popup", n"seat_back_right_window", 1.0, 2.5).States(1, 3).FollowHeadlights();
```

### .FollowHeadlights()

No key. The slot goes on with high beams and off when the lights are switched off. Low beams leave it where it is. That's the Countach above: its popups come up with the high beams.

It goes by the switch: the slot moves when the player changes the lights, not when they get in.

The key skips slots that follow headlights, and a binding where every slot follows headlights doesn't listen to the key at all.

Popups that come up with a headlight *part* the player picks in the garage, rather than a key or the high beams, are a `Pose()`. See [Overrides](VC-Overrides.md#pose).

### Toggles and Garage's exploded view

Garage's exploded view opens the two back window slots (`seat_back_left_window`, `seat_back_right_window`). Lots of cars borrow those for a roof or popups, so tell Garage what they are with a flat on your record:

```yaml
# The back window slots are the pop-up headlights
Vehicle.your_car_base.garageBackSlots: "popup"
```

`"popup"` raises them like popups (state 1 over 1.0 s, back down with state 3 over 0.5 s). `"roof"` opens them like a roof, state 1 to open and 3 to close, over the times in `garageRoofTimes`: open left, open right, close left, close right. Without that flat Garage uses `[4.0, 2.5, 4.0, 1.0]`, the 911 Targa's fast roof. Garage sends those states itself, it doesn't read your toggle's `.States()`.

```yaml
Vehicle.your_car_base.garageBackSlots: "roof"
# Open left, open right, close left, close right, same as the fast roof toggle
Vehicle.your_car_base.garageRoofTimes:
  $type: array:Float
  $value: [2.5, 1.5, 2.5, 1.0]
```

No flat means they're plain back windows. `car_check.js` warns when a `popup` or `roof` toggle sits on those slots and the flat is missing or says something else, and when a roof toggle's times (the `.Fast()` ones if it has them) don't match what Garage will play.

---

## Air brake: SetAirBrake

```swift
this.SetAirBrake(n"seat_back_left", n"seat_back_left_window", n"seat_back_right_window");
//               brake slot         left flap                 right flap
```

From the Pagani Huayra BC. Above 60 km/h the brake slot opens while the player brakes, and a side flap opens while they steer that way. It all closes again below the speed or when they let go.

`SetAirBrake` returns the feature, so you can tune it:

| Field | Default | What it does |
|---|---|---|
| `speedKmh` | 60.0 | Minimum speed |
| `brakeThreshold` | 0.1 | Brake input (0 to 1) that opens the brake slot |
| `steerThreshold` | 0.2 | Steering input (0 to 1, either side) that opens a flap |
| `openState` | 1 | State sent to open |
| `closeState` | 3 | State sent to close |
| `duration` | 0.3 | Animation time in seconds |

```swift
let brake = this.SetAirBrake(n"seat_back_left", n"seat_back_left_window", n"seat_back_right_window");
brake.speedKmh = 80.0;
brake.duration = 0.5;
```

Watch the states: the air brake opens with 1 and closes with 3, the reverse of the toggle default, because that's how the rigs it was built for work. If yours flaps the wrong way, swap them.

---

## Writing your own

For anything the built-ins don't cover. A feature is usually 20 to 40 lines.

### The pieces

| Type | What it is |
|---|---|
| `VehicleFeature` | Your behavior. Override only the hooks you need |
| `VehicleFeatureContext` | Handed to every hook: the car, the clock, animations, per-car state |
| `VehicleBinding` | A rebindable key with an id. Subclass it to add your own |
| `EVehicleKeyEvent` | `Press`, `Release`, `Tap`, `Hold` |
| `VehicleDriveInput` | This frame's `deltaTime`, `speedKmh`, `throttle`, `brake`, `steer`, `handbrake` |
| `EVehicleWeapon` | `None`, `Ranged`, `Melee`: what the driver has out |
| `VehicleFeatureProvider` | Adds features to cars you don't own |

**Hooks on `VehicleFeature`** (all empty by default):

```swift
public func Bindings() -> array<CName>      // key ids to listen to while the player sits in the car
public func WantsDrive() -> Bool            // true to get OnDrive every frame while driving
public func OnMounted(ctx: ref<VehicleFeatureContext>) -> Void
public func OnUnmounted(ctx: ref<VehicleFeatureContext>) -> Void
public func OnKey(ctx: ref<VehicleFeatureContext>, binding: CName, event: EVehicleKeyEvent) -> Void
public func OnHeadlights(ctx: ref<VehicleFeatureContext>, mode: vehicleELightMode) -> Void
public func OnDrive(ctx: ref<VehicleFeatureContext>, input: ref<VehicleDriveInput>) -> Void
public func OnWeapon(ctx: ref<VehicleFeatureContext>, weapon: EVehicleWeapon) -> Void
```

Every hook only fires while the player is in that car.

**`VehicleFeatureContext`:**

```swift
ctx.Vehicle() -> wref<VehicleObject>
ctx.Now() -> Float                                    // engine time, seconds
ctx.PlayAnimation(slot: CName, state: Int32, duration: Float)
ctx.GetState(key: CName) -> ref<IScriptable>
ctx.SetState(key: CName, state: ref<IScriptable>)
ctx.GetFlag(key: CName) -> Bool                       // false until set
ctx.SetFlag(key: CName, on: Bool)
```

Add it to your car in `Build()`:

```swift
this.AddFeature(new MyFeature());
```

### Rule one: features are shared

`Build()` runs once per game launch, so one feature instance serves every copy of that car in the world. Never keep per-car data in fields. Keep it in the context:

```swift
@if(ModuleExists("VehicleCore.Internal"))
public class MyFlapState extends IScriptable {
    public let open: Bool;
}

// in a hook:
let state = ctx.GetState(n"mymod_flap") as MyFlapState;
if !IsDefined(state) {
    state = new MyFlapState();
    ctx.SetState(n"mymod_flap", state);
}
```

If all you need is one on/off, skip the class: `ctx.GetFlag(n"mymod_flap")` and `ctx.SetFlag(n"mymod_flap", true)` keep a per-car `Bool` in the same place.

State belongs to that one car and is dropped when it streams out, at the same moment its animations reset. So fresh state always matches a car in its default pose.

Fields are fine for settings that are the same for every copy (slots, speeds, thresholds). Prefix state keys and binding ids with your mod name: two features on one car share the same state map. The built-ins are already in there, toggles under their binding id (`popup`, `roof`, `air`) and the air brake under `airbrake`.

### Reacting to driving: OnDrive

Return `true` from `WantsDrive()` and `OnDrive` runs every frame while the player drives. The Shelby GT500's flap opens at full throttle:

```swift
@if(ModuleExists("VehicleCore.Internal"))
public class FordShelbyGT500ThrottleFlap extends VehicleFeature {
    public func WantsDrive() -> Bool { return true; }

    public func OnDrive(ctx: ref<VehicleFeatureContext>, input: ref<VehicleDriveInput>) -> Void {
        let open = input.throttle > 0.8;
        if NotEquals(open, ctx.GetFlag(n"sdh0_gt500_throttle")) {
            ctx.SetFlag(n"sdh0_gt500_throttle", open);
            ctx.PlayAnimation(n"seat_back_right_window", open ? 1 : 3, 0.3);
        }
    }
}
```

The GT500's file declares this class above its `VehicleCar` and adds it with `this.AddFeature(new FordShelbyGT500ThrottleFlap());`.

| Field | Range |
|---|---|
| `deltaTime` | Seconds since the last frame |
| `speedKmh` | 0 and up, either direction |
| `throttle` | 0 to 1 |
| `brake` | 0 to 1 |
| `steer` | -1 to 1, the raw steering input |
| `handbrake` | Held or not |

`input` is reused every frame. Read it, don't keep it. And compare with your state before calling `PlayAnimation`, like above, so you only send an animation when something changes.

### Reacting to weapons: OnWeapon

Runs when the driver draws or holsters. The armed Singer 911 drops a window for whichever side the player shoots from:

```swift
@if(ModuleExists("VehicleCore.Internal"))
public class PorscheSinger911ArmedWeaponWindows extends VehicleFeature {
    public func OnWeapon(ctx: ref<VehicleFeatureContext>, weapon: EVehicleWeapon) -> Void {
        switch weapon {
            case EVehicleWeapon.Melee:
                ctx.PlayAnimation(n"seat_front_left_window", 1, 1.0);
                break;
            case EVehicleWeapon.Ranged:
                ctx.PlayAnimation(n"seat_front_right_window", 1, 1.0);
                break;
            default:
                ctx.PlayAnimation(n"seat_front_left_window", 3, 1.5);
                ctx.PlayAnimation(n"seat_front_right_window", 3, 1.5);
                break;
        }
    }
}
```

### Headlights: OnHeadlights

Runs when the light mode changes. `vehicleELightMode.HighBeams` and `.Off` are the useful ones. For a slot that just follows high beams, `AddToggle(...).FollowHeadlights()` already does it.

### Keys: OnKey, tap and hold

Return binding ids from `Bindings()` and `OnKey` gets every event for them. Reuse `n"popup"`, `n"roof"` or `n"air"` and players use the key they already know:

```swift
@if(ModuleExists("VehicleCore.Internal"))
public class MyWingFeature extends VehicleFeature {
    public func Bindings() -> array<CName> {
        return [n"roof"];
    }

    public func OnKey(ctx: ref<VehicleFeatureContext>, binding: CName, event: EVehicleKeyEvent) -> Void {
        if NotEquals(event, EVehicleKeyEvent.Release) { return; }
        let open = !ctx.GetFlag(n"mymod_wing");
        ctx.SetFlag(n"mymod_wing", open);
        ctx.PlayAnimation(n"trunk_a", open ? 3 : 1, 1.5);
    }
}
```

(For a plain open/close part you don't need a class: `this.AddToggle(n"roof", n"trunk_a", 1.5, 1.5)` does the same and adds the key lock.)

Every key sends `Press` and `Release`. In between you get `Hold` if it's still down at 0.3 s. Let go before that and `Tap` comes right after `Release`. Use `Release` for a simple toggle. Use `Tap` and `Hold` when they should do different things. `Hold` fires while the key is still down, so the player sees it react without letting go.

### Your own key: VehicleBinding

Subclass `VehicleBinding`. VehicleCore finds every subclass when the game starts, no registration call:

```swift
@if(ModuleExists("VehicleCore.Internal"))
public class MyCarSpoilerBinding extends VehicleBinding {
    public func Id() -> CName { return n"mymod_spoiler"; }
    public func Key() -> EInputKey { return EInputKey.IK_J; }
}
```

Then return `[n"mymod_spoiler"]` from `Bindings()`, or use it with a toggle: `this.AddToggle(n"mymod_spoiler", n"trunk_a", 1.5, 1.5)`.

To let players change it, have `Key()` read a field from your own Mod Settings class, the same way VehicleCore's own three keys do. In a file with `module mymod.mycar`:

```swift
@if(ModuleExists("VehicleCore.Internal"))
public class MyCarSettings extends ScriptableSystem {
    @runtimeProperty("ModSettings.mod", "My Car")
    @runtimeProperty("ModSettings.category", "Controls")
    @runtimeProperty("ModSettings.displayName", "Spoiler")
    @runtimeProperty("ModSettings.description", "Raise and lower the spoiler.")
    public let spoilerKey: EInputKey = EInputKey.IK_J;

    @if(ModuleExists("ModSettingsModule"))
    private func OnAttach() -> Void { ModSettings.RegisterListenerToClass(this); }

    @if(ModuleExists("ModSettingsModule"))
    private func OnDetach() -> Void { ModSettings.UnregisterListenerToClass(this); }
}

@if(ModuleExists("VehicleCore.Internal"))
public class MyCarSpoilerBinding extends VehicleBinding {
    public func Id() -> CName { return n"mymod_spoiler"; }
    public func Key() -> EInputKey {
        let s = GameInstance.GetScriptableSystemsContainer(GetGameInstance()).Get(n"mymod.mycar.MyCarSettings") as MyCarSettings;
        return IsDefined(s) ? s.spoilerKey : EInputKey.IK_J;
    }
}
```

The name in `Get()` is your `module` line plus the class name. The `ModSettingsModule` gates keep Mod Settings optional, and the VehicleCore gate on the settings class means players without VehicleCore don't get a key that does nothing.

VehicleCore reads `Key()` when the player gets in, so a changed key works from the next time they get in the car. VehicleCore's own keys switch over right away through `VehicleFeatureSystem.Get().Rebind()`, but that system isn't part of the [public API](VC-API.md), so don't build on it.

Ids must be unique across every installed mod. A second binding with the same id is ignored and logged as `Duplicate key binding <id> from <class>, ignored`. Two cars using the same key is fine: keys only listen while the player sits in a car that uses them.

### Cars you don't own: VehicleFeatureProvider

A mod that isn't a car (a spoiler pack, a light bar for every Quadra) can't touch anyone's car file. Subclass `VehicleFeatureProvider` instead, gated and imported the same way as a car file. VehicleCore finds it on its own and asks it for features every time the player gets in a car, vanilla ones included:

```swift
@if(ModuleExists("VehicleCore.Internal"))
public class MyWingProvider extends VehicleFeatureProvider {
    private let m_wing: ref<MyWingFeature>;

    public func Features(vehicle: ref<VehicleObject>) -> array<ref<VehicleFeature>> {
        let features: array<ref<VehicleFeature>>;
        if Equals(vehicle.GetRecordID(), t"Vehicle.v_sport1_quadra_turbo_r_player") {
            if !IsDefined(this.m_wing) { this.m_wing = new MyWingFeature(); }
            ArrayPush(features, this.m_wing);
        }
        return features;
    }
}
```

Same rules: hand back the same instance every time (state lives in `ctx`), and keep the check cheap since it runs on every mount. A car's own features and every provider's run side by side.

---

## Keep it cheap

VehicleCore costs nothing on foot or in cars without features. Keep it that way:

- **`OnDrive` is per frame.** Compare with your state and only call `PlayAnimation` on a change. No allocations, string building, logging or TweakDB lookups in there.
- **Only return `true` from `WantsDrive()` if you use `OnDrive`.** One drive feature turns the per-frame call on for that car.
- **No timers or callbacks of your own for animations.** Track time with `ctx.Now()` in your state.
- **Hold `wref`s to vehicles and components, not `ref`s.** A strong ref keeps a streamed-out car alive.
- **Keep `Bindings()` trivial.** It runs on mount, on rebind and on every key press. Return a literal array.

Don't wrap game methods, start services or listen to keys yourself in a car script. That's what features are for, and [car_check](VC-Standalone.md#checking-your-car) flags it.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-Color-Palettes.md"><b>VehicleCore: Color Palettes</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="VC-Sound.md"><b>VehicleCore: Sound</b></a></td>
</tr></table>

<!-- page-nav:end -->

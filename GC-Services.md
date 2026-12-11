# GarageCore Services

The garage hub screen shows service buttons - Parts, Repair, Sell, etc. Each button is a **service module**: a registrar, a click handler, an optional confirm screen, and a small Lua bridge. Third-party mods can add their own buttons using the same framework the first-party services use.

---

## Architecture

The service system has two layers:

**Redscript layer** owns the UI, screen navigation, and button rendering:
- `ServiceModuleRegistrar` - subclassed by each service; registers screens and returns descriptors
- `ServiceDescriptor` - data object describing one hub button
- `ServiceClickHandler` - executed when a button is clicked
- `GarageScreen` - base class for all service UI screens
- `ServiceRegistry` - collects all descriptors in priority order

**Lua layer** owns lifecycle hooks and wires the Redscript registrar in:
- `SDK.registerModuleRegistrar(className)` - connects a Redscript registrar to the bridge
- `SDK.registerService(descriptor)` - optional; subscribe to garage lifecycle events (session start, garage open/close)

### Registration flow

1. Your CET mod calls `GC.registerModuleRegistrar("MyMod.MyRegistrar")` from `init.lua`
2. GarageCore overrides `LuaBridge.RegisterAllModules` to add your registrar class
3. When the garage popup opens, GarageCore calls `registrar.Register(screenManager, frame)` - your screens are created and attached to the frame
4. GarageCore calls `registrar.GetDescriptors()` - your `ServiceDescriptor`(s) are inserted in priority order
5. The hub screen calls `ServiceRegistry.GetServicesForContext(context)` - visibility conditions are checked, passing buttons are rendered
6. Player clicks a button - `descriptor.clickHandler.OnClick(screenManager, context)` fires

---

## Hub layout

Buttons render in a 2-column grid, up to **8 buttons** total. Priority controls position (ascending - lower numbers appear first, left to right, top to bottom). First-party priorities:

| Service | Priority |
|---------|---------|
| Claim   | 10 |
| Parts   | 20 |
| Quick   | 30 |
| Repair  | 40 |
| Sell    | 50 |
| Swap    | 60 |

Use a priority between or above these to control where your button lands. Equal priorities preserve insertion order.

First-party modules that are not installed show as dim placeholder buttons with a warning triangle. Third-party modules have no placeholder - they're either there or absent.

---

## Type reference

### ServiceDescriptor

One hub button. All fields are public; only `id`, `label`, `priority`, and `clickHandler` are required.

| Field | Type | Description |
|-------|------|-------------|
| `id` | `CName` | Unique button ID. Must not collide with first-party IDs (`n"aftermarket"` for Parts, `n"repair"`, `n"quick"`, `n"claim"`, `n"sell"`, `n"swap"`). |
| `label` | `String` | Button text shown on the hub. |
| `priority` | `Int32` | Display order (ascending). |
| `clickHandler` | `ref<ServiceClickHandler>` | Required. What happens when the button is clicked. |
| `visibilityConditions` | `ref<VisibilityConditions>` | Optional filter. Null means always visible. |
| `cameraPosition` | `String` | Camera preset name to activate on click. Leave empty to skip. |
| `timelinePreset` | `String` | Timeline animation preset when navigating to the associated screen. Leave empty to skip. |
| `icon` | `CName` | Reserved; not rendered by the current hub layout. |

### VisibilityConditions

Controls whether a button appears for the current vehicle and location. All populated fields are checked; any failing check hides the button.

| Field | Type | Description |
|-------|------|-------------|
| `requireOwned` | `Bool` | Only show when the player owns the vehicle. |
| `requireStolen` | `Bool` | Only show when the player does not own the vehicle. |
| `minTier` | `Int32` | Minimum garage tier (0 = no restriction). |
| `maxTier` | `Int32` | Maximum garage tier (0 = no restriction). |

Subclass `VisibilityConditions` and override `IsMet(context)` for logic not covered by these fields.

### GarageContext

Read-only snapshot passed to `VisibilityConditions.IsMet()` and `ServiceClickHandler.OnClick()`.

| Field | Type | Description |
|-------|------|-------------|
| `vehicle` | `wref<VehicleObject>` | The vehicle entity in the garage. |
| `vehicleRecordId` | `String` | TweakDB record ID as a string (e.g. `"Vehicle.my_car_base"`). |
| `vehicleDisplayName` | `String` | Human-readable vehicle name. |
| `locationName` | `String` | The garage location's display name. |
| `garageTier` | `Int32` | Tier of the current garage. |
| `isOwned` | `Bool` | Whether the player owns this vehicle. |
| `isSDH0Vehicle` | `Bool` | Whether VehicleCore has a customization schema for this vehicle. |

### GarageScreen

Abstract base class for all service UI screens. Inherit from it and override `OnCreate()` to build your widget tree.

Key inherited methods and helpers:

| Member | Description |
|--------|-------------|
| `GetGameInstance()` | Game instance, available in any screen method. |
| `Show()` / `Hide()` | Called by `ScreenManager` on navigation. Override to populate data when the screen becomes visible. |
| `CreateBackButton(root)` | Adds a standard `<` back button. Requires `cb func OnBackClick(widget: wref<inkWidget>) -> Bool` on your screen. |
| `CreateTitle(root, text, marginTop)` | Adds a standard blue title label. |
| `CreateStandardButton(name, text, width, parent, callbackName)` | Creates and reparents a styled button. Requires a matching `cb func` by name. |
| `NextPage()` / `PrevPage()` | Override to support DPad Up/Down scrolling. |
| `FormatPrice(price)` | Formats an integer with commas: `12000` -> `"12,000"`. Free function, call directly. |
| `Trigger(n"OnClosePopup")` | Closes the entire garage popup. Call this after a successful transaction. |

`GarageSettings.GetInstance(GetGameInstance()).sellVehicleDisplayName` holds the current vehicle's display name. The `sell` prefix is a naming artifact - this is used by all services, not just the sell flow.

### ScreenManager

Passed to your registrar and click handler.

| Method | Description |
|--------|-------------|
| `ShowScreen(name)` | Navigate to a registered screen. Pushes history. |
| `GoBack()` | Navigate to the previous screen. |
| `GetScreen(name)` | Look up a screen by name. Returns null if not found. |
| `RegisterScreen(name, screen)` | Called by your registrar inside `Register()`. |

---

## Adding a service

Three Redscript files and a few lines of Lua. The example below adds a "Detailing" service - the player pays a fixed fee while the vehicle is in the garage.

### File 1 - Bridge stubs (`DetailingBridge.reds`)

Redscript can't call Lua directly. The bridge is an `abstract class` with static stubs that CET's `Override` replaces at runtime.

```
// DetailingBridge.reds
// Stubs overridden at runtime by init.lua.

module MyDetailingMod

public abstract class DetailingBridge {
    // Overridden by Lua.
    public static func GetDetailingCost() -> Int32 {
        return 0;
    }

    // Returns true on success. Overridden by Lua.
    public static func ConfirmDetailing(vehicleRecordId: String) -> Bool {
        return false;
    }
}
```

### File 2 - Registrar and click handler (`DetailingRegistrar.reds`)

```
// DetailingRegistrar.reds
module MyDetailingMod

import GarageCore.Services.*
import GarageCore.Screens.*
import GarageCore.UI.*

public class DetailingRegistrar extends ServiceModuleRegistrar {
    public func Register(screenManager: ref<ScreenManager>, frame: ref<GarageFrame>) -> Void {
        let screen = new DetailingConfirmScreen();
        screen.CreateInstance();
        screen.SetScreenManager(screenManager);
        frame.AddScreen(screen);
        // Screen names are global - prefix with your mod name to avoid conflicts
        screenManager.RegisterScreen(n"detailing_confirm", screen);
    }

    public func GetDescriptors() -> array<ref<ServiceDescriptor>> {
        let descriptors: array<ref<ServiceDescriptor>>;

        let desc = new ServiceDescriptor();
        desc.id = n"detailing";
        desc.label = "DETAILING";
        desc.priority = 35;  // slots between Quick (30) and Repair (40)

        // Only show for owned vehicles - no point detailing something you don't own
        let cond = new VisibilityConditions();
        cond.requireOwned = true;
        desc.visibilityConditions = cond;

        desc.clickHandler = new DetailingClickHandler();
        ArrayPush(descriptors, desc);
        return descriptors;
    }
}

public class DetailingClickHandler extends ServiceClickHandler {
    public func OnClick(screenManager: ref<ScreenManager>, context: ref<GarageContext>) -> Void {
        screenManager.ShowScreen(n"detailing_confirm");
    }
}
```

### File 3 - Confirm screen (`DetailingConfirmScreen.reds`)

Build the widget tree in `OnCreate()`. `Show()` fires every time the screen becomes visible - populate live data there, not in `OnCreate()`.

```
// DetailingConfirmScreen.reds
module MyDetailingMod

import GarageCore.*
import GarageCore.Bridge.*
import GarageCore.Screens.*
import GarageCore.UI.*
import Codeware.UI.*

public class DetailingConfirmScreen extends GarageScreen {
    private let m_screenManager: wref<ScreenManager>;
    private let m_root: wref<inkCanvas>;
    private let m_vehicleNameText: wref<inkText>;
    private let m_costText: wref<inkText>;
    private let m_balanceText: wref<inkText>;
    private let m_confirmBtn: ref<SimpleButton>;
    private let m_cost: Int32;

    public func SetScreenManager(manager: ref<ScreenManager>) -> Void {
        this.m_screenManager = manager;
    }

    protected cb func OnCreate() {
        let root = new inkCanvas();
        root.SetName(n"detailingScreen");
        root.SetAnchor(inkEAnchor.Fill);
        root.SetVisible(false);

        // CreateBackButton registers OnBackClick by name - the method must exist below
        this.CreateBackButton(root);
        this.CreateTitle(root, "DETAILING", 60.0);

        let panel = new inkVerticalPanel();
        panel.SetName(n"content");
        panel.SetAnchor(inkEAnchor.Centered);
        panel.SetAnchorPoint(new Vector2(0.5, 0.5));
        panel.SetChildMargin(new inkMargin(0.0, 20.0, 0.0, 20.0));
        panel.Reparent(root);

        let vehText = new inkText();
        vehText.SetName(n"vehicleName");
        vehText.SetText("");
        vehText.SetFontFamily("base\\gameplay\\gui\\fonts\\raj\\raj.inkfontfamily");
        vehText.SetFontStyle(n"Bold");
        vehText.SetFontSize(52);
        vehText.SetTintColor(GarageColors.AccentBlue());
        vehText.SetHorizontalAlignment(textHorizontalAlignment.Center);
        vehText.Reparent(panel);
        this.m_vehicleNameText = vehText;

        let costText = new inkText();
        costText.SetName(n"cost");
        costText.SetText("");
        costText.SetFontFamily("base\\gameplay\\gui\\fonts\\raj\\raj.inkfontfamily");
        costText.SetFontStyle(n"Regular");
        costText.SetFontSize(40);
        costText.SetTintColor(new HDRColor(1.0, 0.81, 0.06, 1.0));
        costText.SetHorizontalAlignment(textHorizontalAlignment.Center);
        costText.Reparent(panel);
        this.m_costText = costText;

        let balText = new inkText();
        balText.SetName(n"balance");
        balText.SetText("");
        balText.SetFontFamily("base\\gameplay\\gui\\fonts\\raj\\raj.inkfontfamily");
        balText.SetFontStyle(n"Regular");
        balText.SetFontSize(32);
        balText.SetTintColor(GarageColors.AccentBlue());
        balText.SetHorizontalAlignment(textHorizontalAlignment.Center);
        balText.Reparent(panel);
        this.m_balanceText = balText;

        let btnRow = new inkHorizontalPanel();
        btnRow.SetName(n"buttons");
        btnRow.SetAnchor(inkEAnchor.BottomCenter);
        btnRow.SetAnchorPoint(new Vector2(0.5, 1.0));
        btnRow.SetMargin(new inkMargin(0.0, 0.0, 0.0, 60.0));
        btnRow.SetChildMargin(new inkMargin(20.0, 0.0, 20.0, 0.0));
        btnRow.Reparent(root);

        this.CreateStandardButton(n"cancelBtn", "CANCEL", 300.0, btnRow, n"OnCancelClick");
        this.m_confirmBtn = this.CreateStandardButton(n"confirmBtn", "CONFIRM", 300.0, btnRow, n"OnConfirmClick");

        this.m_root = root;
        this.SetRootWidget(root);
    }

    public func Show() -> Void {
        this.m_isVisible = true;
        this.m_root.SetVisible(true);

        // GarageSettings.sellVehicleDisplayName holds the current vehicle name for all services,
        // not just sell - the field name is a historical artifact
        let settings = GarageSettings.GetInstance(this.GetGameInstance());
        if IsDefined(settings) {
            this.m_vehicleNameText.SetText(settings.sellVehicleDisplayName);
        }

        this.m_cost = DetailingBridge.GetDetailingCost();
        this.m_costText.SetText(FormatPrice(this.m_cost) + " eddies");

        let balance = LuaBridge.GetPlayerMoney();
        this.m_balanceText.SetText("Balance: " + FormatPrice(balance));

        let canAfford = balance >= this.m_cost && this.m_cost > 0;
        this.m_confirmBtn.SetDisabled(!canAfford);
        let btnRoot = this.m_confirmBtn.GetRootWidget();
        if IsDefined(btnRoot) {
            btnRoot.SetOpacity(canAfford ? 1.0 : 0.35);
        }
    }

    public func Hide() -> Void {
        this.m_isVisible = false;
        this.m_root.SetVisible(false);
    }

    // Registered by CreateBackButton
    protected cb func OnBackClick(widget: wref<inkWidget>) -> Bool {
        if IsDefined(this.m_screenManager) {
            this.m_screenManager.GoBack();
        }
        return false;
    }

    // Registered by CreateStandardButton
    protected cb func OnCancelClick(widget: wref<inkWidget>) -> Bool {
        if IsDefined(this.m_screenManager) {
            this.m_screenManager.GoBack();
        }
        return false;
    }

    // Registered by CreateStandardButton
    protected cb func OnConfirmClick(widget: wref<inkWidget>) -> Bool {
        let settings = GarageSettings.GetInstance(this.GetGameInstance());
        if !IsDefined(settings) || !IsDefined(settings.garageVehicle) { return false; }

        let recordId = TDBID.ToStringDEBUG(settings.garageVehicle.GetRecordID());
        let success = DetailingBridge.ConfirmDetailing(recordId);

        if success {
            // Trigger(n"OnClosePopup") closes the entire garage popup
            this.Trigger(n"OnClosePopup");
        }
        return false;
    }
}
```

### Lua init (`init.lua`)

```lua
local GC = GetMod("GarageCore")
if not GC then
    print("[MyDetailingMod] GarageCore not found - mod disabled")
    return
end

local DETAILING_COST = 1500

-- The string is the fully-qualified Redscript class name: "Module.ClassName"
GC.registerModuleRegistrar("MyDetailingMod.DetailingRegistrar")

-- Override bridge stubs so Redscript can call back into Lua.
-- wrapped is the original stub (safe to ignore for pure replacements like these).
Override("MyDetailingMod.DetailingBridge", "GetDetailingCost;", function(wrapped)
    return DETAILING_COST
end)

Override("MyDetailingMod.DetailingBridge", "ConfirmDetailing;String", function(wrapped, vehicleRecordId)
    local balance = Game["GarageCore.Bridge.LuaBridge::GetPlayerMoney;"]()
    if balance < DETAILING_COST then
        return false
    end
    Game["GarageCore.Bridge.LuaBridge::DeductMoney;Int32"](DETAILING_COST)
    -- apply service effects here
    return true
end)
```

`DeductMoney` only touches the player's wallet. If you want the garage to get the money too, add it to that garage's cash pool with `GC.getEconomy().addToPool(filename, amount)`. `GC.getSharedState().currentGarageLocation.filename` is the garage you're in.

---

## Common patterns

### Routing to the unavailable screen

When the service can't proceed, use GarageCore's built-in unavailable screen. Set the title and message on `GarageSettings` first.

```
public func OnClick(screenManager: ref<ScreenManager>, context: ref<GarageContext>) -> Void {
    if SomeConditionFailed(context) {
        let settings = GarageSettings.GetInstance(GetGameInstance());
        if IsDefined(settings) {
            settings.unavailableTitle = "My Service";
            settings.unavailableMessage = "This vehicle is not eligible.";
        }
        screenManager.ShowScreen(n"unavailable");
        return;
    }
    screenManager.ShowScreen(n"myservice_confirm");
}
```

### Subclassing VisibilityConditions

When the built-in fields aren't enough, override `IsMet` directly. Call `super.IsMet(context)` first to keep tier and ownership checks working.

```
public class MyVisibilityConditions extends VisibilityConditions {
    public func IsMet(context: ref<GarageContext>) -> Bool {
        if !super.IsMet(context) { return false; }
        return context.isSDH0Vehicle;
    }
}
```

### EventBus lifecycle hooks (Lua)

Subscribe via `GC.on` to run code when the garage opens or closes. This is separate from the Redscript registrar.

```lua
GC.on("garageOpen", function(context)
    -- refresh pricing, etc.
end)

GC.on("garageClose", function(context)
    -- clean up transient state
end)
```

Supported events:

| Event | When |
|-------|------|
| `sessionStart` / `sessionEnd` | Save loaded / unloaded |
| `garageOpen` / `garageClose` | Garage popup opens / closes |
| `proximityEnter` / `proximityLeave` | Player walks into / out of a garage's range |
| `entityResolved` | The car on the deck has been found |
| `healthQueryable` | The car's health can be read |
| `economyRefresh` | A garage's cash pool changed |
| `saleCompleted` / `saleFailure` | Chop shop sale went through / fell through |
| `saleExitDistance` | Player left the garage's range after starting a sale |
| `lockdownExpired` | A pending sale's timer ran out and the garage opens again |
| `garageBanned` / `garageUnbanned` | Player banned from / let back into a garage |
| `locationImported` | A garage location was added through `GC.importLocation` |

You can subscribe to `saleFailure` and `garageUnbanned`, but GarageCore 1.0.4 never fires them.

### Registering multiple buttons from one module

`GetDescriptors()` returns an array - one module can produce multiple hub buttons. This is how ChopShop exposes both Claim and Sell from one registrar. Each descriptor needs its own unique `id` and `clickHandler`.

---

## Helpers GarageCore gives you

These are what the first-party services use. Grab them off `GC` (`local GC = GetMod("GarageCore")`) instead of rolling your own, and your service behaves like the built-in ones.

| Helper | What it's for |
|--------|---------------|
| `GC.getEconomy()` | A garage's cash pool, tier, reputation, bans and locks: `getPool(filename)`, `addToPool(filename, amount)`, `deductFromPool(filename, amount)`, `isLocked(filename)` and the rest |
| `GC.PurchaseSystem` | The player's wallet: `getPlayerMoney()` and `deductMoney(amount)` |
| `GC.Notify` | `banner(message, msgType, duration)` for a quick message |
| `GC.Utils` | `getVehicleEntity()` and `getVehicleHealthNormalized()` (0 to 1) for the car in the garage |
| `GC.Cron` | Timers |
| `GC.getLog(name)` | A logger that writes to GarageCore's log |
| `GC.override(class, method, fn)` | Same as CET's `Override`, but an error in your function gets logged instead of breaking the session |
| `GC.getSharedState()` | Live garage state. `currentGarageLocation.filename` is the garage you're in |

### Locking a garage

`GC.getEconomy().lockGarage(filename, duration, reason)` locks a garage for a while. `duration` is in game-time seconds. `reason` is the text the player sees when they try to get in (`"Cooldown"`, `"Lockdown"` and so on).

---

Before shipping: verify your `id` is unique, your screen name is namespaced (`n"mymod_screen"`), `GC.registerModuleRegistrar("Module.ClassName")` is called, and your bridge stubs are wired via `Override`.

---

## Real-world reference

[Nitrous Addon (Garage)](https://www.nexusmods.com/cyberpunk2077/mods/34377) is the first published third-party garage service mod. It adds a Nitrous service to the hub. If the example above isn't clicking, a working mod to read through is usually the fastest way to figure it all out.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GC-Overview.md"><b>GarageCore: Overview</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GLC-Guide.md"><b>Location Creator: Guide</b></a></td>
</tr></table>

<!-- page-nav:end -->

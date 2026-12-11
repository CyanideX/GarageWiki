# Garage Services

Every button on the garage hub (Parts, Repair, Sell and the rest) is a **service**, and every service comes from an **addon**. Garage finds addons by itself: subclass `GarageAddon` and that's your registration, there's no call to make. The five built-in addons are built exactly the way yours will be, so if you get stuck, `r6/scripts/Garage/Addons/` is fair game.

Everything here is redscript. The base classes live in `r6/scripts/Garage/Services/GarageService.reds`, and the calls other mods should use live on `GarageApi` (`Core/GarageApi.reds`).

> **Coming from GarageCore 1.x?** The Lua SDK is gone. `GetMod("GarageCore")`, `GC.registerModuleRegistrar`, `GC.override`, bridge stubs, `ServiceModuleRegistrar` and `ServiceDescriptor` don't exist anymore, so a service built on them won't work on Garage. That includes [Nitrous Addon (Garage)](https://www.nexusmods.com/cyberpunk2077/mods/34377): it was built on the Lua SDK and needs a port before it runs on this version. [Porting a 1.x service](#porting-a-1x-service) maps the old calls to the new ones.

---

## How it fits together

| Class | Module | What it is |
|-------|--------|------------|
| `GarageApi` | `Garage` | The calls other mods use: is the garage open, the car, the camera, money, the done message. The one part of Garage that won't change under you |
| `GarageAddon` | `Garage.Services` | Your mod's part of the garage. One per mod, and the thing that gets switched on and off |
| `GarageService` | `Garage.Services` | One hub button |
| `GarageContext` | `Garage.Services` | The car and the garage, handed to every service call |
| `GaragePendingWork` / `GarageHubAction` | `Garage.Services` | What an addon hands back for the leave warning and the hub's bottom button |
| `ScreenManager` | `Garage.UI` | Which screen's showing, and the way back |
| `GarageScreen` | `Garage.UI` | Base class for a screen |
| `GarageConfirmScreen` | `Garage.UI` | A ready-made "here's the price, confirm?" screen. Repair, Quick, Swap and ChopShop all use it |

Built-in addons still reach into `GarageSystem` and friends. You can too, but those can change in any release. `GarageApi` can't.

### When Garage calls what

**Once, when Garage starts:** it makes one of every non-abstract `GarageAddon` subclass it can find. If a class has been subclassed, only the subclass gets made. An addon whose `Id()` another addon names in `Replaces()` is dropped. Two left with the same `Id()` and only the first one runs, with a warning in the log.

**Each session:**
1. V's ready after a load. Every addon whose `IsEnabled(settings)` says yes gets `Start(garage)`.
2. `IsEnabled` is asked again every time Garage's settings change. A yes starts the addon, a no gets `Stop()`. The session ending stops everything.
3. Whenever any addon starts or stops, Garage asks every running addon for `Services()` again and sorts the lot by `Priority()`. So you get asked more than once: don't keep state in a service, keep it on the addon.

**Each visit:**
1. The popup's built. Every running addon gets `RegisterScreens(screens, frame)`, then `AddOverlays(root, screens)`. The visit doesn't exist yet at this point, so `GarageApi.IsOpen()` is false and `GarageApi.Context()` is null.
2. The `GarageOpen` event goes out, then every running addon gets `OnVisitStart(ctx)`. Then the hub shows, with Garage's guide on top of it on the first visit of a session, unless the player turned the guide off.
3. Each time the hub draws, it asks every service `IsVisible(ctx)`, then `IsMuted(ctx)` and `IsHighlighted(ctx)` for the look. It also asks each running addon for `HubAction(ctx)` until one offers something.
4. The player clicks a button. `TimelinePreset()` starts if you gave one, then your `Open(ctx)` runs.
5. Leaving, or going back from some screens, asks every running addon for `PendingWork(ctx)` and warns if there's any. See [Pending work](#pending-work).
6. The garage closes, whatever the reason. The car's own state (lights, doors, view) goes back first, then every running addon gets `OnVisitEnd(ctx)`, then the `GarageClose` event.

A toggle flipped while the garage's open waits until it closes. The screens are already built by then, and anything running still needs its `OnVisitEnd`.

If the session ends with the garage open, `OnVisitEnd` still runs, `GarageClose` goes out with `sessionEnd` set, and then every addon gets `Stop()`. Nothing on the car is put back in that case, because the world's going anyway.

---

## GarageApi

`module Garage`. Static calls, nothing to get or keep.

| Call | What it does |
|------|--------------|
| `Level() -> Int32` | Which of these exist. It's 1 in Garage 2.0, and it only ever goes up |
| `Version() -> String` | The Garage release, like `"2.0.0"`. For bug reports and your mod page. Gate on `Level()`, not this |
| `IsOpen() -> Bool` | True from the garage UI opening until its close event |
| `GarageId() -> CName` | The open garage's location id, `n""` with none open |
| `Context() -> ref<GarageContext>` | The open visit's car and garage, null with none open. It's Garage's own object, so read it and leave it be |
| `GoTo(point: String)` | Moves the camera to a point in the visit's camera cloud (the car's own if it has one), or `default` if the cloud hasn't got it. Does nothing with no garage open |
| `Close()` | Shuts the garage now, no leave warning |
| `RefreshHub()` | Redraws the hub if it's showing, for when your service's state changed under it |
| `On(event: CName, target, fn: CName) -> Uint64` | Listens for one of the `GarageEvents` ids. `fn` takes a `ref<XUtilsEvent>`. Keep the id for `Off`. Safe from your own `OnInitialize`, before Garage is up |
| `Off(id: Uint64)` | Stops listening |
| `Balance() -> Int32` | V's eddies |
| `Quote(listPrice: Int32) -> Int32` | What this garage actually asks for a list price: the garage tier's rate, the player's Street Economy setting and V's loyalty discount. The list price itself with no garage open |
| `QuoteLines(separator: String) -> String` | What `Quote` added, as text for under a price: the garage rate, market and loyalty lines. `""` when it added nothing |
| `Charge(amount: Int32, source: CName) -> ref<GarageReceipt>` | Takes the money from V and pays it into the open garage's cash. On a failure V gets told why and you get null. `source` is your addon's `Id()`, it rides along on the transaction event. With no garage open it still takes the money, there's just no shop to pay |
| `Refund(receipt) -> Bool` | Gives a `Charge` back. False if it's already been refunded or wasn't a charge |
| `ReloadAddons()` | Asks every addon's `IsEnabled` again and starts or stops them to match. Call it when your own on/off setting changes |
| `Notify(title: String, opt detail: String, opt amount: Int32)` | The "service done" message. `title` is already localized, `detail` goes after it, and an `amount` above 0 shows as what was paid. It goes where the player sends purchase messages: the game's activity log unless they picked banners or both in XOS |

A word on `Level()`: redscript checks every call when it compiles, so calling `Charge` on a Garage too old to have it breaks the compile whatever `Level()` says. It's mostly there for CET mods, which get the same number from `GarageBridge.ApiLevel()`. For redscript, list the Garage version you need on your mod page.

---

## Hub layout

Two columns, **8 buttons** a page, and past that the hub pages (arrows or scroll). Lower priority goes first, left to right, top to bottom.

| Button | Service id | Addon id | Priority |
|--------|-----------|----------|----------|
| Claim | `n"claim"` | `n"chopshop"` | 10 |
| Parts | `n"aftermarket"` | `n"aftermarket"` | 20 |
| Quick | `n"quick"` | `n"quick"` | 30 |
| Repair | `n"repair"` | `n"repair"` | 40 |
| Sell | `n"sell"` | `n"chopshop"` | 50 |
| Swap | `n"swap"` | `n"swap"` | 60 |

Pick a number between these to land where you want. Two services on the same number go in the order Garage found their addons, which you don't control, so use a free one. Don't reuse any of those ids.

A built-in addon that's switched off in Mod Settings leaves no button at all.

Two looks are yours to use:
- **Muted** (`IsMuted` true): dimmed, with no frame. It still clicks, so your screen can say why there's nothing to do. It's muted whenever `RefusalKey(ctx)` gives a key, unless you override it. Repair mutes on a car at full health.
- **Highlighted** (`IsHighlighted` true): a gold pulse, for when it's urgent. Muted wins, so a muted button never pulses. Quick's is always true, so it pulses whenever it isn't muted.

---

## GarageAddon

| Method | Default | What it's for |
|--------|---------|---------------|
| `Id() -> CName` | `n""` | Your addon's id. Prefix it (`n"mymod_detailing"`) |
| `Replaces() -> CName` | `n""` | Another addon's id to take over. That one doesn't run, yours does |
| `IsEnabled(settings: ref<GarageSettings>) -> Bool` | `true` | Asked at every load and every settings change. See [the toggle](#the-mod-settings-toggle) |
| `Start(garage: ref<GarageSystem>) -> Void` | nothing | Start timers and listeners here |
| `Stop() -> Void` | nothing | Stop everything `Start` started, so an addon that's off costs nothing |
| `Services() -> array<ref<GarageService>>` | empty | Your hub buttons. One addon can have several, ChopShop gives you Claim and Sell |
| `RegisterScreens(screens: ref<ScreenManager>, frame: ref<GarageFrame>) -> Void` | nothing | Runs each time the garage opens, not once a session, so keep it cheap. Make your screens here |
| `AddOverlays(root: ref<inkCompoundWidget>, screens: ref<ScreenManager>) -> Void` | nothing | Right after `RegisterScreens`, for a widget that sits over every screen. Aftermarket's cart lives here. The leave warning still goes over it |
| `OnVisitStart(ctx: ref<GarageContext>) -> Void` | nothing | The garage just opened and your screens exist. `ctx.screens` is the screen manager |
| `OnVisitEnd(ctx: ref<GarageContext>) -> Void` | nothing | The garage's closing, however it's closing. Put previews back and forget the visit here. `ctx.vehicle` can already be gone |
| `PendingWork(ctx) -> ref<GaragePendingWork>` | null | What leaving now would throw away. See [Pending work](#pending-work) |
| `DiscardPending(ctx) -> Void` | nothing | The player said yes to throwing it away |
| `HubAction(ctx) -> ref<GarageHubAction>` | null | The wide button along the bottom of the hub. The first running addon that offers one gets it |
| `ClaimsFirst() -> Bool` | `false` | True makes every service treat a stolen car as off limits until it's claimed. ChopShop's is true |

Adding a screen is the same four lines everywhere:

```swift
let screen: ref<DetailingScreen> = new DetailingScreen();
screen.CreateInstance();
frame.AddScreen(screen);
screens.RegisterScreen(n"mymod_detailing", screen);
```

### Replacing a built-in addon

Two ways. Subclass it (`public class MyRepair extends RepairAddon`) and only yours gets made. It keeps the parent's `Id()` and toggle unless you override them, and the log says the parent was skipped. Or write your own addon from scratch and return the other one's id from `Replaces()`, like `return n"repair";`.

To check on another addon from your code, `GarageSystem.Get().IsAddonUp(n"aftermarket")` says if it's running.

## GarageService

| Method | Default | What it's for |
|--------|---------|---------------|
| `Id() -> CName` | `n""` | Unique id. Prefix it too |
| `Label() -> String` | `""` | Button text, already localized |
| `Priority() -> Int32` | `0` | Position on the hub, ascending |
| `TimelinePreset() -> String` | `""` | One of the visit's idle paths, by its file name without `.json`. It loops from the click until V's back on the hub. A name this visit doesn't have logs a warning and the camera stays on its usual paths |
| `IsVisible(ctx) -> Bool` | `true` | False leaves the button off the hub. See [Your own visibility rule](#your-own-visibility-rule) |
| `RefusalKey(ctx) -> CName` | `n""` | Why it can't go ahead for this car, as a localization key. `n""` when it can. This is the one to override. Ask it from your screen's `Fill()` and again in `OnConfirmed()` before you charge, so the hub, the screen and the confirm can't disagree |
| `RefusalText(ctx, key) -> String` | the key's text | The words for one of your keys. Override it for text that takes values, like ChopShop's cooldown with its time left |
| `Refusal(ctx) -> String` | `RefusalKey` in words | `""` when it can go ahead. Don't override this one, `IsMuted` doesn't look at it |
| `IsMuted(ctx) -> Bool` | a `RefusalKey` | Dimmed, still clickable |
| `IsHighlighted(ctx) -> Bool` | `false` | Gold pulse |
| `Open(ctx) -> Void` | nothing | The click. Usually `ctx.screens.ShowScreen(n"your_screen")` |

Which idle paths a visit has depends on the garage and the car (see [Paths](GC-Data.md#paths)), so a `TimelinePreset` only works where that path ships. A car mod's own path is a safe bet for that car. A garage path only plays at that garage.

To move the camera to a point instead, call `GarageApi.GoTo("hood")` from your `Open`.

### GarageContext

What every service call gets. It's one object for the whole visit. Outside a service call, `GarageApi.Context()` gives you the same one, or null with no garage open.

| Member | Type | What it is |
|--------|------|------------|
| `vehicle` | `wref<VehicleObject>` | The car on the deck |
| `vehicleRecord` | `TweakDBID` | Its record |
| `claimRecord` | `TweakDBID` | The record a claim, a sale's price and ownership go by. Usually `vehicleRecord`. A pursuit cop car the game won't hand over gets the listed record built from the same `.ent` |
| `vehicleDisplayName` | `String` | The car's VehicleCore name if it has one, the game's otherwise |
| `garageId` | `CName` | The garage's id, the same as `GarageApi.GarageId()` |
| `garageName` | `String` | The garage's name |
| `tier` | `CName` | The garage's tier from `prices.json`, like `n"Premium"` |
| `isOwned` | `Bool` | V owns the car: its model's in V's garage, whichever copy of it is on the deck |
| `ownedRecord` | `TweakDBID` | The record V owns it under, sometimes a look-named one instead of `vehicleRecord`. None for a stolen car |
| `hasSchema` | `Bool` | VehicleCore has a setup for the car in the look it came in |
| `schemaId` | `CName` | That setup's id, `n""` without one |
| `arrivalLook` | `CName` | The look the car came in with. Previews change the car, not this |
| `screens` | `wref<ScreenManager>` | What `Open` pushes your screen on |
| `MustClaimFirst()` | `Bool` | A stolen car, with an addon running whose `ClaimsFirst()` is true (ChopShop), so it has to be claimed before anyone works on it |
| `HoldsLook()` | `Bool` | False when the owned record can't keep a look through a respawn |
| `CanRestyle()` | `Bool` | False for a car tagged `unique` or `fixed_look`, whose look stays the way the game gave it |
| `LookRefusal()` | `CName` | Why V's car can't take a new look, as a localization key. `n""` when it can |
| `OtherLooks(out loading: Bool)` | `array<CName>` | The looks Swap could change it to, the one it came in left out. `loading` is true while its `.ent`'s still being read, which isn't the same as none |
| `ReadOwner(look)` | | Reads ownership again. Only needed after something changed it, like a claim |

### ScreenManager

| Method | What it does |
|--------|--------------|
| `RegisterScreen(name, screen) -> Bool` | Call it in `RegisterScreens`. A name that's taken is refused and logged |
| `ShowScreen(name)` | Go to a screen, with history. A name nobody registered is logged and ignored |
| `ShowUnavailable(title, message)` | Garage's shared "can't do that here" screen. Both strings already localized |
| `Back()` | What Esc and every `<` do: the pending work check, the screen's `OnBack`, then one screen back, or leave at the hub |
| `GoBack()` | One screen back, no questions |
| `ResetToHub()` | Straight to the hub with no history left, the screen you're on included |
| `ConfirmDiscard(opt addon: CName)` | Asks before throwing away pending work and stays on this screen. See [Pending work](#pending-work) |
| `GetScreen(name)` / `GetCurrentScreen()` | Look one up (null if it doesn't exist), or the name of the one that's showing |

Screen names are shared by every addon, so prefix yours (`n"mymod_confirm"`). `hub`, `unavailable` and `guide` are Garage's.

### GarageConfirmScreen

The quickest way to a working screen. Subclass it, fill it in `Fill()` and do the work in `OnConfirmed()`. `Fill()` runs every time the screen shows and every time you call `Refresh()`, and `Refresh()` blanks the status, option and refusal and turns Confirm back on first.

| Method | What it does |
|--------|--------------|
| `SetTitle(text)` / `SetCar(name)` | Title and car name |
| `SetStatus(text, tint)` | The line under the car's name. Empty hides it. `SetStatusPulsing(true)` throbs it |
| `SetOption(name, description)` | An option above the price. To have several, keep your own index and override `NextPage` / `PrevPage` to move it and `Refresh()` |
| `SetPrice(label, amount, breakdown)` | The price. `breakdown` is one line of the sum per `\n` |
| `SetPriceNote(text, tint)` | Words in place of the price, like "Already fitted". `Refresh()` puts the price's own look back |
| `SetBalance(label, amount, ok)` | V's eddies. `ok` false turns it red |
| `SetCanConfirm(can)` / `SetConfirmText(text)` | The Confirm button |
| `Refuse(reason, opt info)` | Swaps the price for a reason why not, and turns Confirm off. `info` true shows it in cyan, for "nothing to do here" rather than a no |
| `RefuseKeepingPrice(reason)` | The same, with the price left up |
| `OnSecondary()` | The left button. Goes back unless you override it |
| `SetBusy(text)` | The money's gone and the work's started, so the buttons, scrolling and Esc do nothing until the popup closes |
| `Charge(location, amount, kind, source, opt meta)` | Takes the money like `GarageApi.Charge`, but with any `kind`, and redraws on a failure. It isn't on `GarageApi`, so stick to `GarageApi.Charge` unless you need the `kind` |

If you'd rather build from scratch, subclass `GarageScreen`. In your `OnCreate`, `BuildChrome(root, back, title, subtitle, rows)` lays out the header, body and button rows every Garage screen shares. Put your content in `Body()` or a `BodyColumn(name)`, and your buttons in `FooterRow(level)` (0 is the lowest) with `CreateStandardButton(name, text, width, parent, callbackName)`. `SetTitle`, `SetSubtitle` and `CreatePagination(row, itemsPerPage)` are there too. The hooks:

| Hook | What it's for |
|------|---------------|
| `Show()` / `Hide()` | Call `super` first |
| `NextPage()` / `PrevPage()` | Scroll and the pager arrows |
| `OnBack() -> Bool` | Esc or `<` on this screen. Return true if you dealt with it, like putting a preview back first |
| `WarnsOnBack() -> Bool` | True to warn before going back while there's pending work |
| `PendingOwner() -> CName` | Whose pending work that warning counts and throws away: your addon's `Id()`. Leave it `n""` and it's every addon's |
| `RefreshAfterPendingChange()` | Runs on the showing screen whenever pending work changes: added to, checked out or thrown away |
| `OnLooksLoaded()` | Runs on the showing screen once a car's `.ent` has been read, for a screen that was waiting on `OtherLooks` |
| `UsesCheckoutCamera() -> Bool` | True to move the camera to `checkout` while this screen shows, and back after |

---

## Pending work

Pending work is anything the player has set up but not paid for, which leaving would throw away. Aftermarket's cart is the built-in one. If your addon has something like it, tell Garage and it'll warn the player for you. When yours changes, call `TriggerPendingChanged()` on the `GarageFrame` you got in `RegisterScreens`, so the screen that's showing hears about it.

```swift
public func PendingWork(ctx: ref<GarageContext>) -> ref<GaragePendingWork> {
  return this.m_booked > 0 ? GaragePendingWork.Make(1, this.m_booked) : null;
}

public func DiscardPending(ctx: ref<GarageContext>) -> Void { this.m_booked = 0; }
```

`GaragePendingWork.Make(count, value)`: how many things and what they'd cost. Garage adds up every running addon's and the warning shows the total. Null, or a count of 0, means nothing to warn about.

When Garage asks, and what Yes does:

| The player... | Counted | Yes on the warning |
|---------------|---------|--------------------|
| presses Esc or `<` on the hub, or holds Esc to leave | every addon's | Closes the garage. `DiscardPending` isn't called |
| presses Esc or `<` on a screen whose `WarnsOnBack()` is true | the screen's `PendingOwner()`, or every addon's if it's `n""` | `DiscardPending` on the same addons, then straight to the hub |
| hits something of yours that calls `ConfirmDiscard(n"mymod_detailing")` | only yours | `DiscardPending` on yours only, and the screen stays |
| hits something that calls `ConfirmDiscard()` with no id | every addon's | `DiscardPending` on every addon, and the screen stays |

No on any of them just shuts the warning. `GarageApi.Close()`, the car going missing and the session ending don't warn at all.

So the rule is: **`DiscardPending` is for "clear it and carry on", `OnVisitEnd` is for "the visit's over"**. Always drop leftover work in `OnVisitEnd`, because leaving through the warning never calls `DiscardPending`.

Aftermarket's cart Clear button is `ConfirmDiscard(n"aftermarket")`, which is why clearing the cart doesn't touch anyone else's work. Its parts screens say `PendingOwner()` is `n"aftermarket"`, so backing out of Parts only ever throws away the cart.

### The hub's bottom button

`HubAction` puts one wide button under the hub's grid, like Aftermarket's checkout. Hand back `GarageHubAction.Make(label, screen)` and clicking it shows that screen.

```swift
public func HubAction(ctx: ref<GarageContext>) -> ref<GarageHubAction> {
  if this.m_booked == 0 { return null; }
  return GarageHubAction.Make(GetLocalizedTextByKey(n"MyDetailing-PayNow"), n"mymod_detailing");
}
```

There's only one. Garage asks the running addons in the order it found them and the first that answers gets it, so with Aftermarket's cart full, yours won't show. Return null whenever you've got nothing to offer, so you don't sit on it. The hub asks again every time it draws, and `GarageApi.RefreshHub()` makes it draw now.

---

## Adding a service

The example adds a **Detailing** button: a flat 1,500 list price, marked up by whatever garage it's in, only for a car V owns. It's one file, shaped like `RepairAddon.reds` cut right down.

```swift
module MyDetailing

import Codeware.Localization.*
import Garage.*
import Garage.Economy.*
import Garage.Services.*
import Garage.UI.*

public class DetailingAddon extends GarageAddon {
  public func Id() -> CName { return n"mymod_detailing"; }

  public func Services() -> array<ref<GarageService>> {
    let list: array<ref<GarageService>>;
    ArrayPush(list, new DetailingService());
    return list;
  }

  public func RegisterScreens(screens: ref<ScreenManager>, frame: ref<GarageFrame>) -> Void {
    let screen: ref<DetailingScreen> = new DetailingScreen();
    screen.CreateInstance();
    frame.AddScreen(screen);
    screens.RegisterScreen(n"mymod_detailing", screen);
  }
}

public class DetailingService extends GarageService {
  public func Id() -> CName { return n"mymod_detailing"; }
  public func Label() -> String { return GetLocalizedTextByKey(n"MyDetailing-Button"); }
  public func Priority() -> Int32 { return 35; } // between Quick and Repair

  public func RefusalKey(ctx: ref<GarageContext>) -> CName { return DetailingService.Why(ctx); }

  public func Open(ctx: ref<GarageContext>) -> Void { ctx.screens.ShowScreen(n"mymod_detailing"); }

  public static func Why(ctx: ref<GarageContext>) -> CName {
    if !ctx.isOwned { return n"MyDetailing-NotYours"; }
    return n"";
  }
}

public class DetailingScreen extends GarageConfirmScreen {
  private static func ListPrice() -> Int32 { return 1500; }

  protected func Fill() -> Void {
    let ctx: ref<GarageContext> = GarageApi.Context();
    if !IsDefined(ctx) { return; }
    this.SetTitle(GetLocalizedTextByKey(n"MyDetailing-Title"));
    this.SetCar(ctx.vehicleDisplayName);
    let why: CName = DetailingService.Why(ctx);
    if IsNameValid(why) {
      this.Refuse(GetLocalizedTextByKey(why));
      return;
    }
    let price: Int32 = GarageApi.Quote(DetailingScreen.ListPrice());
    let balance: Int32 = GarageApi.Balance();
    this.SetPrice(GetLocalizedTextByKey(n"MyDetailing-Price"), price, GarageApi.QuoteLines("\n"));
    this.SetBalance(GetLocalizedTextByKey(n"MyDetailing-Balance"), balance, balance >= price);
    this.SetCanConfirm(balance >= price);
  }

  protected func OnConfirmed() -> Void {
    let ctx: ref<GarageContext> = GarageApi.Context();
    if !IsDefined(ctx) || IsNameValid(DetailingService.Why(ctx)) {
      this.Refresh();
      return;
    }
    let receipt: ref<GarageReceipt> = GarageApi.Charge(GarageApi.Quote(DetailingScreen.ListPrice()), n"mymod_detailing");
    if !IsDefined(receipt) {
      this.Refresh();
      return;
    }
    // The actual detailing goes here. If it fails, GarageApi.Refund(receipt) and skip the Notify
    GarageApi.Close();
    GarageApi.Notify(GetLocalizedTextByKey(n"MyDetailing-Done"), "", receipt.amount);
  }
}

public class DetailingLocalization extends ModLocalizationProvider {
  public func GetPackage(language: CName) -> ref<ModLocalizationPackage> {
    switch language {
      case n"en-us":
        return new DetailingEnglish();
      default:
        return null;
    }
  }

  public func GetFallback() -> CName { return n"en-us"; }
}

public class DetailingEnglish extends ModLocalizationPackage {
  protected func DefineTexts() -> Void {
    this.Text("MyDetailing-Button", "DETAILING");
    this.Text("MyDetailing-Title", "DETAILING");
    this.Text("MyDetailing-Price", "DETAILING PRICE:");
    this.Text("MyDetailing-Balance", "YOUR EDDIES:");
    this.Text("MyDetailing-NotYours", "We only detail cars you own.");
    this.Text("MyDetailing-Done", "Detailing done");
  }
}
```

What each part is doing:

- **The addon** is found because it extends `GarageAddon`. It has to be a plain, non-abstract class. With no `IsEnabled` it's always on. Add [the toggle](#the-mod-settings-toggle) if players should be able to switch it off.
- **The service** keeps its rule in one static `Why` that hands back a localization key, and both `RefusalKey` and the screen call it. That's what keeps the hub's muted look, the screen's refusal and the confirm in step. A stolen car gets a muted button, and clicking it shows the screen with the reason where the price would be.
- **`Fill`** reads the visit with `GarageApi.Context()`. `Quote` turns your list price into this garage's price, and `QuoteLines("\n")` gives the breakdown lines that go under it.
- **`OnConfirmed`** checks the rule again, since things can change between drawing and clicking. `Charge` takes the money out of V's wallet, pays it into that garage's cash and sends `Garage.Transaction`, so other mods see it. On a failure V's already been told why, so all you do is redraw. Keep the receipt: `Refund(receipt)` gives it back, once.
- **`Close`** shuts the popup, cart or no cart. Leave it out if the player should stay in the garage.
- **`Notify`** tells the player it's done, with the amount paid, wherever they've set purchase messages to go. The garage's exit summary only counts parts, so services report themselves. Post it once the work's actually done.
- **Localization** is a Codeware `ModLocalizationProvider` with one `ModLocalizationPackage` per language. Codeware finds the provider by itself. Add a `case n"de-de":` and a second package for German, and so on. Anything missing falls back to `GetFallback()`. Garage's own `Localization/` folder is the same thing, bigger.

### The Mod Settings toggle

The built-in addons each read a Bool on `GarageSettings` (`Core/GarageSettings.reds`), all on the **Services** page of Garage's Mod Settings: `aftermarketEnabled`, `chopShopEnabled`, `quickEnabled`, `repairEnabled`, `swapEnabled`. Their `IsEnabled` is one line, like `return settings.repairEnabled;`.

`GarageSettings` is Garage's page, so your toggle goes on a settings class of your own, with its own Mod Settings page. Same shape as Garage's `GarageMusicSettings`:

```swift
public class DetailingSettings extends ScriptableService {
  @runtimeProperty("ModSettings.mod", "Detailing")
  @runtimeProperty("ModSettings.category", "General")
  @runtimeProperty("ModSettings.displayName", "Detailing")
  @runtimeProperty("ModSettings.description", "A Detailing button on the garage hub.\nWhen off, it costs nothing.")
  public let enabled: Bool = true;

  public static func Get() -> ref<DetailingSettings> {
    return GameInstance.GetScriptableServiceContainer().GetService(n"MyDetailing.DetailingSettings") as DetailingSettings;
  }

  private cb func OnInitialize() {
    XUtilsModSettings.Pull(this, n"Detailing");
    this.Listen();
  }

  @if(ModuleExists("ModSettingsModule"))
  private func Listen() -> Void {
    ModSettings.RegisterListenerToClass(this);
    ModSettings.RegisterListenerToModifications(this);
  }

  @if(!ModuleExists("ModSettingsModule"))
  private func Listen() -> Void {}

  public cb func OnModSettingsChange() -> Void {
    GarageApi.ReloadAddons();
  }
}
```

And in the addon:

```swift
public func IsEnabled(settings: ref<GarageSettings>) -> Bool {
  let mine: ref<DetailingSettings> = DetailingSettings.Get();
  return !IsDefined(mine) || mine.enabled;
}
```

How it plays out:
- Garage asks `IsEnabled` at every load, and again whenever `GarageApi.ReloadAddons()` runs. Calling it from your own `OnModSettingsChange` is what makes your switch take effect right away.
- Off means `Stop()` runs and your services leave the hub. On means `Start()` and they're back.
- With the garage open, the change waits until it closes.
- Without Mod Settings installed, `Listen()` compiles to nothing and the toggle stays on its default.

### Compiling without Garage

Your file imports Garage, so with Garage missing it breaks the redscript compile, and that takes every script mod down with it. If your mod does more than the garage button, gate the Garage parts the way Garage gates AudioXL: `@if(ModuleExists("Garage.Services"))` on each import and each class that touches Garage.

---

## More from the built-ins

### Your own visibility rule

Override `IsVisible`. This one only shows for cars VehicleCore knows, at one garage:

```swift
public func IsVisible(ctx: ref<GarageContext>) -> Bool {
  return ctx.hasSchema && Equals(ctx.garageId, n"sunset_auto");
}
```

`ctx.tier` works the same way if you only want your button at fancy garages.

### The Unavailable screen

When there's nothing your service can do for this car, send the player there with a reason:

```swift
public func Open(ctx: ref<GarageContext>) -> Void {
  if !ctx.CanRestyle() {
    ctx.screens.ShowUnavailable(GetLocalizedTextByKey(n"MyDetailing-Title"), GetLocalizedTextByKey(n"MyDetailing-OneOff"));
    return;
  }
  ctx.screens.ShowScreen(n"mymod_detailing");
}
```

### Work behind a fade

Repair and Swap black the screen out, swap the car for a fresh copy and fade back in once it's landed. That's `GarageSystem.Get().Swap().BehindFade(GarageEntitySwap.FadeOptions(minHold), record, appearance, spot, old, listener)` with your own `GarageSwapListener` subclass (`Garage.Vehicle`). Its hooks, in order:

- `OnBlack()`: the screen's just gone black. Close the popup here.
- `InPlace() -> CName`: only when you passed an invalid record, so there's no respawn. Do the work right there and return a reason if it failed.
- `OnResult(reason, car)`: still black. `reason` is `n""` when it worked, `car` is the fresh one.
- `OnClear(reason, timedOut)`: the screen's back. Banners go here.

Check `GarageSystem.Get().Swap().CanStart()` before you charge, since refusing up front beats refunding after. `RepairJob` in `Addons/Repair/RepairAddon.reds` is the one to copy. None of this is on `GarageApi`, so expect it to move.

### Inside Garage

What the built-ins use that isn't on `GarageApi`. It works today, but nothing promises it'll stay put.

| Helper | What it's for |
|--------|---------------|
| `GarageSystem.Get().IsAddonUp(id)` / `Addon(id)` | Whether another addon's running, or the addon itself |
| `GarageSystem.Get().Pending(opt addon)` | The pending work added up, everyone's or one addon's. Never null |
| `GarageTransactions.Charge(garageId, amount, kind, source, opt meta)` | A charge that doesn't tell V anything when it fails. Check `ok`, and `error` says why not: `insufficient_funds`, `invalid_amount`, `no_player` or `remove_failed` |
| `GarageTransactions.Payout(garageId, amount, kind, source, opt meta)` | The garage pays V. A buyer's paying, so the shop's cash isn't touched |
| `EconomyEngine.Get().ApplyCooldown(garageId, seconds, reason)` | Locks a garage, scaled by the player's settings like Garage's own locks. `GarageLockReason.Cooldown()` only stops claims and stolen sales there, and the garage's `cooldownMultiplier` applies too. `GarageLockReason.Lockdown()` shuts the whole garage at the door |
| `EconomyEngine.Get().LockGarage(garageId, seconds, reason)` | The same lock with no scaling. 0 seconds clears it |
| `EconomyEngine.Get().BanGarage(id)` / `UnbanGarage(id)` | Bans V from a garage, sealing its door, or lifts it. Both send their event |
| `GarageSystem.Get().Pricing().FindTier(n"Sport")` | A tier's row from `prices.json`, `rank` and all. Null for a tier it doesn't have |
| `GarageText.Price(12345)` | `"12,345"`, with the language's own separator |

---

## Events

Garage tells other mods what's going on through XUtils custom events. Listen with `GarageApi.On` and a method that takes `ref<XUtilsEvent>`, then read `e.data`:

```swift
module MyMod

import Garage.*
import Garage.World.*

public class MyGarageWatcher extends ScriptableService {
  private cb func OnInitialize() {
    GarageApi.On(GarageEvents.GarageOpen(), this, n"OnGarageOpen");
  }

  public func OnGarageOpen(e: ref<XUtilsEvent>) -> Void {
    let visit: ref<GarageVisitData> = e.data as GarageVisitData;
    if !IsDefined(visit) { return; }
    // visit.garageId, visit.vehicleRecord, visit.hasSchema...
  }
}
```

The names are static functions on `GarageEvents` (`World/GarageEvents.reds`), so a typo is a compile error instead of a listener that never fires.

| Event | When | `e.data` |
|-------|------|----------|
| `ProximityEnter()` | V came near: the enter ring, or the exit ring at a garage with no door | `GarageEventData` |
| `ProximityLeave()` | V left. Every Enter gets one, a session ending included | `GarageLeaveData` |
| `GarageOpen()` | The garage UI opened | `GarageVisitData` |
| `GarageClose()` | The garage UI closed, however it closed | `GarageCloseData` |
| `LocationImported()` | A location was saved through `GarageData.SaveLocation`, or came in from 1.x files. Switching one of the player's own garages on or off in XOS saves it too, with `source` `"xos"` | `GarageImportData` |
| `Transaction()` | Money moved through `GarageTransactions` (which `GarageApi.Charge` and `Refund` go through) | `GarageTransactionData` |
| `SaleWaiting()` | V walked off from a listing, so its wait started and the car's off V's list | `GarageEventData` |
| `SaleCompleted()` | Paid, and the car's gone. A Sell Now sends this too, with no `SaleWaiting` first | `GarageEventData` |
| `SaleFailure()` | Never sent, a buyer always pays. It's still there so mods listening for it compile | `GarageEventData` |
| `SaleCanceled()` | Called off mid-wait, by a tool or a payout that failed, and V got the car back | `GarageEventData` |
| `GarageBanned()` / `GarageUnbanned()` | V got banned from a garage, or let back in | `GarageEventData` |

| Data class | Fields |
|------------|--------|
| `GarageEventData` | `garageId: CName`, `garageName: String` |
| `GarageLeaveData` / `GarageCloseData` | `garageId`, `garageName`, plus `sessionEnd: Bool`: the session ended, so V didn't really walk off and nothing was put back |
| `GarageVisitData` | `garageId`, `garageName`, plus `vehicle`, `vehicleRecord`, `vehicleDisplayName`, `tier: CName` (the garage's), `hasSchema` |
| `GarageImportData` | `garageId`, `garageName`, plus `source: String` (what the saver passed, `"1.x import"` for converted files) and `isUpdate: Bool` |
| `GarageTransactionData` | `garageId`, `garageName`, plus `amount`, `kind: EGarageTxKind`, `refundOf`, `source: CName`, `meta: ref<IScriptable>` |

Every `SaleWaiting` ends in exactly one of `SaleCompleted` or `SaleCanceled`, or in `GarageBanned` when V drives off in the car.

`kind` is one of `Service`, `Parts`, `Claim`, `Sale`, `Refund`, `Rush`, `Job`, `Admin`. `GarageApi.Charge` always sends `Service`. On a `Refund`, `refundOf` says what got undone.

Garage doesn't send session start or end. Use XUtils' own `SessionStart`, `PlayerReady` and `SessionEnd`.

---

## Music packs

A music pack is a tiny addon of a different kind: it hands Garage a playlist and Garage plays it at garages through AudioXL. `GarageMusicSystem` (`Audio/GarageMusic.reds`, module `Garage.Audio`) is always there, with or without AudioXL, so a pack only gates on `@if(ModuleExists("Garage.Audio"))`.

| Call | What it does |
|------|--------------|
| `GarageMusicSystem.Get().RegisterPlaylist(n"mypack", 12)` | Adds the playlist (or changes its track count). A quiet garage V's already near starts on it by itself |
| `UnregisterPlaylist(n"mypack")` | Takes it out. Garages playing it fade and pick again |
| `SetPlaylistWeight(n"mypack", 0.5)` | How often the pool picks it against other packs. 1 by default, 0 leaves it out |
| `GetTrackCount(n"mypack")` | 0 when it isn't registered |

Tracks are named `{playlist}_01` and up, and each needs an AudioXL row `garage_{playlist}_{XX}_{type}` per routing type, with `axl_music_3d` or `mod_sfx_occlusion` as the fallback.

Playlists stay registered until the game closes, so register once. Do it on XUtils' `PlayerReady` and again when your own setting changes, not from your `OnInitialize`, where Garage's music service may not be up yet. A garage whose location file names your playlist plays only yours (see [audio](GC-Data.md#audio)), and a garage on `pool` mixes yours in with every other pack.

The two packs in Garage's repo (`_packs/GarageMusic-GodsGarage`, `_packs/GarageMusic-NFSU2`) are complete examples with a Mod Settings on/off and mix slider.

For a tool that previews a garage's music, like Garage Location Creator's audio screen, these are the rules Garage plays by: `GarageMusicSystem.RoutingType(audio)`, `Volume()`, `Gain(audio)` and `ApplyAudio(emitter, audio)`, which puts a location's reverb, EQ and occlusion on an AudioXL emitter. They're statics, and `audio` is a location's `GarageAudio`. `GarageAudioXL` wraps the AudioXL calls themselves, so they compile with or without AudioXL.

Packs made for GarageCore 1.x need a few changes. The sound files carry over as they are:
- The rows in your AudioXL `sounds.json` start with `garage_`, where 1.x used `garagecore_`. So `garagecore_nfsu2_01_axl_music_3d` becomes `garage_nfsu2_01_axl_music_3d`. Miss this and Garage finds no row and logs it.
- `import GarageCore.Audio.*` is `import Garage.Audio.*`, and the gate is `@if(ModuleExists("Garage.Audio"))` instead of AudioXL.
- `GarageMusicSystem.GetInstance(game)` is `GarageMusicSystem.Get()`.
- Register once, as above, instead of in every session's `OnAttach`.
- `RequestMusicRestart`, `StartAllGarageMusic`, `StartGarageMusic`, `StopGarageMusic`, `PlayNextTrack` and the other per-garage calls are gone. Registering starts the music by itself, so delete the call. To switch your pack off, `UnregisterPlaylist` it.

---

## CET mods

There's no Lua API. A CET mod that needs Garage gets a static struct instead, `Garage.GarageBridge` (`Core/GarageBridge.reds`), so it can call in with no instance:

```lua
local level = Game["Garage.GarageBridge::ApiLevel;"]()
```

| Function | Returns |
|----------|---------|
| `ApiLevel()` | The same number as `GarageApi.Level()`. If the call works at all, Garage is installed |
| `RefreshGarageVehicle()` | Re-applies VehicleCore's parts on the car in the garage. False with no garage open |
| `TakeGarageVisited()` | True once after a visit, then false until the next one: reading it clears it |

GarageManager is what it's there for. Anything more than this, write in redscript.

---

## Porting a 1.x service

A GarageCore 1.x service was a registrar, a click handler, bridge stubs and Lua. On Garage it's one or two redscript classes and no Lua at all. Here's where each 1.x piece went:

| GarageCore 1.x | Garage |
|----------------|--------|
| `ServiceModuleRegistrar` and `GC.registerModuleRegistrar(...)` | A `GarageAddon` subclass. Garage finds it, there's no call |
| `Register(screenManager, frame)` | `RegisterScreens(screens, frame)` |
| `GetDescriptors()` handing back `ServiceDescriptor`s | `Services()` handing back `GarageService` subclasses |
| `desc.id`, `label`, `priority`, `timelinePreset` | `Id()`, `Label()`, `Priority()`, `TimelinePreset()` |
| `desc.cameraPosition` | `GarageApi.GoTo("hood")` in your `Open` |
| `clickHandler.OnClick(screenManager, context)` | `Open(ctx)`, with the screen manager in `ctx.screens` |
| `VisibilityConditions` | `IsVisible(ctx)` to hide it, or `RefusalKey(ctx)` to mute it with a reason |
| `context.vehicleRecordId` (a String) | `ctx.vehicleRecord` (a TweakDBID) |
| `context.isSDH0Vehicle` | `ctx.hasSchema` |
| `context.locationName` | `ctx.garageName`, and `ctx.garageId` for the id |
| `settings.unavailableTitle` and `ShowScreen(n"unavailable")` | `ctx.screens.ShowUnavailable(title, message)` |
| `GarageSettings.GetInstance(gi).sellVehicleDisplayName` | `ctx.vehicleDisplayName` |
| `Trigger(n"OnClosePopup")` | `GarageApi.Close()` |
| `LuaBridge.GetPlayerMoney()` | `GarageApi.Balance()` |
| `FormatPrice(12000)` | `GarageText.Price(12000)` |
| Bridge stubs and `GC.override` | Gone. The logic goes straight in your redscript |
| `GC.Payment.charge` / `refund` | `GarageApi.Charge(amount, source)` / `Refund(receipt)` |
| `GC.Payment.payout` | `GarageTransactions.Payout(...)` |
| `GC.Notify.service({ title, detail, receipt })` | `GarageApi.Notify(title, detail, receipt.amount)` |
| `GC.Fade.run` with `GC.EntitySwap` | `Swap().BehindFade(...)`, see [Work behind a fade](#work-behind-a-fade) |
| `GC.VehicleHealth.isFull()` | `GarageVehicles.IsFullHealth(ctx.vehicle)` |
| `GC.getEconomy().lockGarage(...)` | `EconomyEngine.Get().ApplyCooldown(...)` |
| `GC.importLocation(entry, source)` | `GarageData.Get().SaveLocation(location, source)`, see [From code](GC-Data.md#from-code) |
| `GC.getLog("MyMod")` | `XUtils.Mod("MyMod").Log()`, which writes `red4ext/plugins/XUtils/logs/MyMod.log` |
| `GC.on(...)` | `GarageApi.On(GarageEvents.GarageOpen(), this, n"OnGarageOpen")` |

The events kept their meaning but not their names:

| 1.x event | Garage |
|-----------|--------|
| `garageOpen` / `garageClose` | `GarageOpen()` / `GarageClose()` |
| `proximityEnter` / `proximityLeave` | `ProximityEnter()` / `ProximityLeave()` |
| `transaction`, `saleCompleted` | `Transaction()`, `SaleCompleted()` |
| `saleExitDistance` | `SaleWaiting()` |
| `garageBanned` / `garageUnbanned` | `GarageBanned()` / `GarageUnbanned()` |
| `locationImported` | `LocationImported()` |
| `sessionStart` / `sessionEnd` | XUtils' own `PlayerReady` and `SessionEnd` |
| `lockdownExpired`, `entityResolved`, `healthQueryable`, `economyRefresh` | Gone. Read the state when you need it instead |

The hub ids and priorities didn't change, so your button lands where it did. Start from [Adding a service](#adding-a-service), it's the 1.x Detailing example rebuilt.

---

## Before you ship

- Your addon, service and screen ids are prefixed and don't clash with the built-in ones.
- `Services()` hands back services with no state of their own. State lives on the addon.
- `Stop()` undoes everything `Start()` did: timers, listeners, watchers.
- `OnVisitEnd` puts back anything you previewed on the car and drops any pending work.
- You charge through `GarageApi.Charge`, not by taking eddies off V yourself, or the garage never sees the money.
- Your `RefusalKey` is asked in the screen too, so the hub never mutes something your screen would happily sell.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GC-Overview.md"><b>Garage: Overview</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GC-Data.md"><b>Garage: Data</b></a></td>
</tr></table>

<!-- page-nav:end -->

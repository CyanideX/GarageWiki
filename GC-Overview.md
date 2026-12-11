# Garage Overview

Garage is the garage: the locations, the hub screen, the economy and the services. For a car author, the part that matters is **PARTS**, which builds its whole menu from the schema your car gives VehicleCore. You don't register anything with Garage. If VehicleCore knows your car, the garage does too.

It's one redscript mod on XUtils 2, with its five services built in and each one switchable under **Mod Settings > Garage > Services**.

> **Coming from GarageCore 1.x?** That was a CET mod with five addon mods beside it. Those addons are all inside Garage, and a car's schema moved from Lua to a redscript `VehicleCar`, see [VehicleCore: Upgrading](VC-Upgrading.md).

## What Garage reads from your schema

Your car is one `VehicleCar` subclass, set up in its `Build()`. Here's what the garage does with each part of it:

| Call | What the garage does with it |
|-------------|------------------------------|
| `this.Car(id, name, record, appearance)` | `record` is how Garage finds your car's schema for the car on the deck, so it has to be the car's TweakDB record. `id` is the car's VehicleCore id. `name` is the car's name in the garage |
| `.Tier(n"Sport")` | The car's class in the economy: labor fees, repair cost, what a sale and a claim pay, and whether a garage with a `maxVehicleTier` lets it in |
| `.Data("MyCarFolder")` | The `r6/scripts` folder holding your car's own `data/cloud.json` and `data/paths/`. See [Garage data](GC-Data.md#where-files-live) |
| `.Box(halfWidth, halfDepth, halfHeight, offset)` | A hand-measured size, for cars the auto-measure gets wrong. Used for camera placement and garage size limits |
| `.Part(...)` / `.Color(...)` | The parts menu: which section, which choices, what they cost |
| `.Slot(id, name, maps)` | Which camera position in your cloud each category looks at. The slot's `id` is the position's name |
| `.Camera(category, point)` | Sends one category's camera somewhere other than its slot |
| `.When(...).Block(...)` | Rules that stop broken combinations, checked live while the player browses |
| `.Group(...)` / `.DropGroup(...)` / `.NoAutoGroups()` | Combined entries like "Wheels (All)" |

## Sections

The PARTS screen has up to eight section buttons, plus **Restore**, **Explode** and **Checkout**:

| `section` | Button |
|-----------|--------|
| `n"body"` | Body |
| `n"interior"` | Interior |
| `n"paint"` | Paint |
| `n"wheels"` | Wheels |
| `n"misc"` | Misc |

A button only shows when your car has something in that section that isn't `.Hidden()`. These five come first, in this order, and get translated names. Any other section id still gets a button after them, labeled with the id exactly as you wrote it, so `n"lights"` shows as "lights". Past eight sections, the rest don't show.

## How a purchase works

1. The car on the deck has a schema, so PARTS opens the section screen. No schema, and PARTS is muted and says there are no parts for it. With Chop Shop on, a stolen car has to be claimed first, and with **Block Parts When Damaged** on, a badly damaged one has to be repaired first.
2. Each choice costs its price from the schema plus a labor fee (see below).
3. Picking a choice opens its confirm screen and previews it on the car through VehicleCore's preview layer. Nothing is saved yet. Parts your rules would drag along show in the preview too. A few categories open the car first so the part's in view, like the hood for `engine` or both front doors for `doors`, see [Parts that open the car](Complete-Vehicle.md#parts-that-open-the-car). In `doors`, picking another style shuts the doors, swaps the style and opens them again, so each style plays its own animation.
4. The pick is checked against what's installed plus what's already in the cart. If it changes other parts, **Add to Cart** or **Buy Now** first shows a "Cart update required" popup listing them, and those parts go in with it.
5. **Buy Now** on a single part, or checking out the cart, writes the choice to VehicleCore's saved settings.

The preview, the warning icons, the popup and the cart all work from the same answer, so what the player sees is what they pay for. [Constraints](VC-Getting-Started.md#constraints) covers how the rules behave.

## Labor fees

Every part change has a labor fee on top of the part price. It's set per category id in `serviceFees` in Garage's `addons/prices.json`, as `{ "match": "hood", "value": 1375 }`. `car_paint` and `exhaust` cost more than a mirror, and an id the list doesn't have gets `defaultServiceFee`, 250. The fee is then scaled by your car's tier, by the garage's `serviceMultiplier`, and by the garage's markup (its tier's rate, the player's Street Economy setting and their loyalty discount).

| `.Tier(...)` | Fee multiplier |
|--------------|----------------|
| `n"Standard"` | 1.00 |
| `n"Classic"` | 0.80 |
| `n"Sport"` | 0.90 |
| `n"Muscle"` | 1.00 |
| `n"Premium"` | 1.15 |
| `n"Exotic"` | 1.35 |
| `n"Hyper"` | 1.60 |

Those are the `feeMultiplier`s in `prices.json`'s `tiers`, and each row has the car's sale, claim and repair numbers next to it. A garage's `maxVehicleTier` compares each tier's `rank`: `Standard`, `Classic`, `Sport`, `Premium`, `Exotic`, `Hyper`, lowest first, with `Muscle` level with `Sport`. A tier `prices.json` doesn't have is priced as Standard and never turned away, and the log says so once. Leave `.Tier()` out and Garage uses your record's `garageTier`, else the highest tier whose `minValue` the car's worth reaches, else Standard. Players change the numbers in their own `prices.json`, see [Garage data](GC-Data.md#prices-tiers-and-paint-stack).

## Owned parts

Bought parts are remembered per car, in VehicleCore's save data. Switching back to one you own (or to stock) skips the part price. The labor fee still applies, because somebody still has to bolt it on.

Colors are used up, so they're paid for every time. A color category marked `.Reusable()` is kept like a part, and a part category marked `.Consumable()` is used up like a color. See [What players keep](VC-Getting-Started.md#what-players-keep-consumable-and-reusable).

## SWAP

SWAP changes which look the car is wearing. It reads the looks straight from the car's own `.ent`, drops any its `.app` doesn't have, and hides wrecks, damage stages and quest looks through `paint/banned_looks.json`. It never reads your schema, but on a VehicleCore car the swapped look gets whatever setup VehicleCore has for that look.

A car only gets SWAP if its record says so with `garageSwappable`. Every vanilla car has it from Garage's own yaml, a modded car sets it itself (see below). Without it, or with only one look, SWAP is muted and says there's nothing to swap to.

On a car with looks, SWAP always opens so the player can browse, but only a car V owns can buy one. A stolen car has to be claimed first, and a car tagged `unique` or `fixed_look` keeps the look the game gave it.

## Your car's record

Garage reads a few optional flats off your car's TweakDB record. Set them in your car's yaml:

```yaml
Vehicle.my_car:
  garageSwappable: true
  garageSwapPrice: 8000
  garageTier: "Sport"
  garageTags:
    $type: array:String
    $value: [v_sport1]
```

| Flat | Type | What it does |
|------|------|--------------|
| `garageSwappable` | Bool | Lets SWAP offer this car's looks |
| `garageSwapPrice` | Int | A flat price for a swap on this car, marked up like any service, instead of one worked out from the looks' values |
| `dealerPrice` | Int | What the car's worth. A car with one never sells for more than this, parts aside, or buying it and selling it back would pay |
| `garagePriceAssignment` | String | A price record whose `overrideValue` is what the car's worth, the way the game prices its own cars |
| `garageBasePrice` | Int | What the car's worth when it has neither of those. Unset, it's `defaultBasePrice` in `prices.json` |
| `garageTier` | String | The tier when the schema has no `.Tier()` |
| `garageTags` | array:String | Pricing tags (`v_sport1` and friends match `typeMultipliers` in `prices.json`), plus `no_claim`, `no_sell`, `unique` (no sale, no new look), `unique_likely` (counts as `unique` while `prices.json`'s `blockLikelyUnique` is on, which it is by default) and `fixed_look` (no new look) |
| `garageBackSlots` / `garageRoofTimes` | String / array:Float | For the exploded view, see [Features](VC-Features.md#toggles-and-garages-exploded-view) |

## The hub

The hub's buttons come from five built-in addons:

| Button | Addon | Does |
|--------|-------|------|
| Claim | ChopShop | Puts a car V doesn't own on V's title. The garage then takes no claims or stolen sales for a while (the Cooldown) |
| Parts | Aftermarket | The parts menu above |
| Quick | Quick | A quick new look for a wanted car. Get it 15 m away within 15 seconds and the heat's gone. The garage locks for a day either way |
| Repair | Repair | Quick Repair or Full Repair, priced by the car's tier and how bad the damage is |
| Sell | ChopShop | List for Sale and wait for a buyer, or Sell Now out of the shop's cash |
| Swap | Swap | Look swaps, as above |

Each one has a switch under **Mod Settings > Garage > Services**. One that's off leaves no button and costs nothing.

Other mods can add their own buttons the same way, and talk to the garage through `GarageApi`. See [Garage Services](GC-Services.md).

---

Want your car to bring its own garage cameras, or ship a garage of your own? [Garage data](GC-Data.md).

Garage won't let you in? [Troubleshooting](Troubleshooting.md#the-garage-wont-let-me-in) has every message and what it means.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="VC-API.md"><b>VehicleCore: API and compatibility</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GC-Services.md"><b>Garage: Services</b></a></td>
</tr></table>

<!-- page-nav:end -->

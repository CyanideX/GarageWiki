# FAQ

Something broken right now? [Troubleshooting](Troubleshooting.md) goes symptom by symptom, including every "the garage won't let me in" message.

---

## Players

**Do I need VehicleCore even if I only bring vanilla cars to the garage?**
Yes. Garage's scripts import VehicleCore and XUtils, so without them Garage doesn't compile at all. Garage needs VehicleCore 2.0.0+ and XUtils 2.0.0+.

**Do I still need Cyber Engine Tweaks?**
Not for Garage. It's all redscript now. Other mods you run might still want CET.

**How do I open the garage?**
Drive onto the service deck, get out and hold **G** (left stick click on a controller). The prompt shows anywhere inside the garage, so you don't have to walk back to the car. Both keys rebind under **Mod Settings > Garage > General**.

**What's the guide that popped up?**
A five-page rundown of how the garages work. It opens on your first visit after each load. **Don't Show Again** turns it off, and **Show the Guide** under **Mod Settings > Garage > General** turns it back on.

**Can I get rid of a garage I don't use?**
Yes. **Mod Settings > Garage Locations** has a switch for every garage that comes with Garage. Your own garages and garage packs aren't on that page, they're on the Garages tab of Garage's XOS window. Without XOS, take the file or the pack out. An off garage loses its map pin, rings, door and music. Flip it while you're inside and it goes once you leave.

**What's the sign that comes up at the door?**
A door card: the garage's name and tier, any lockdown, cooldown or sale it's sitting on, and its cash. It rises out of the ground as you pull up and sinks when you drive off. Once you've been inside it stays down until you leave and pull up again. Only garages with a spot for one have it (Dakota's Garage, El Cap's Garage, Sunset Auto and The Glen). **Door Cards** under **Mod Settings > Garage > General** turns them off.

**I updated from GarageCore and my garage money, doors and settings are gone.**
That's expected. Every part of the mod got a new name, so a save from GarageCore 1.x starts Garage's side over: the garages' cash, door states, saved Swap looks and your Garage settings in Mod Settings. Your cars' parts and paint are VehicleCore's, and those carry over. Set your settings again and carry on.

**I made my own garages in 1.x. Are they gone?**
No, Garage converts them. Copy your old `GarageCore/data` (and `GarageLocationCreator/data`) folders from CET's `mods` folder into `red4ext/plugins/XUtils/data/Garage/import/` and load a save. Do it before you delete CET or the old mods, they take those folders with them. [Converting old files](GC-Data.md#converting-old-files).

**Does Garage Location Creator work with the new Garage?**
Yes, Garage Location Creator 2.0 is built on Garage and saves straight into Garage's own folder. Files from GLC 1.x come in through the import folder above. See the [GLC Guide](GLC-Guide.md).

**Do I need Garage to drive a VehicleCore car?**
No. The car's keys, air brakes, sound and saved look all come from VehicleCore. Garage is where you go to change parts.

**Can I switch off a service I don't use?**
Yes. **Mod Settings > Garage > Services** has a switch for Aftermarket, Chop Shop, Quick Service, Repair and Swap. Off means no button and nothing running in the background. A switch flipped while you're in a garage kicks in once you leave.

**Why is Parts grayed out?**
Either the car isn't built for VehicleCore (only those get parts), it's stolen and has to be claimed first (while Chop Shop is on), or it's too beaten up. That last one is **Block Parts When Damaged**: repair the car, or turn the setting off.

**Why is Swap grayed out?**
Swap only offers looks a car's own files have, and only on cars that opt in. Every vanilla car does. A modded car needs its author to switch it on, so until then it has nothing to swap to. On a car with looks, Swap still opens on a stolen car so you can browse, it just won't sell you one until the car's yours.

**I bought something and didn't get a message.**
Purchases, sales and repairs go to the game's activity log by default, not a banner. With XOS installed you can switch them to banners, or both, on the Messages tab of Garage's XOS window. Warnings like heat and lockouts are always banners.

**The popup / roof key does nothing.**
The shared keys (popups V, roof O, air U by default) only listen while you sit in a car that uses them. You can rebind them under **Mod Settings > Vehicle Core**. More in [Features](VC-Features.md).

---

## The economy

**What's a garage's tier?**
Its class of shop, from Standard up to Premium and beyond. The tier sets how much it marks up what you buy there (the "Garage rate" line under a price), how much cash it keeps on hand, its biggest loyalty discount, how fast its buyers turn up and how much of a car's price it pays for Sell Now. A garage can also be set to turn away cars above a certain class.

**What's loyalty?**
A discount on services that grows with your Street Cred and tops out at 50. How far it goes depends on the garage's tier: 15% at a Standard garage, 20% at a Premium one, 25% at the top tiers. Show it in the garage's cash panel with **Show Loyalty**. Street Cred also takes up to a tenth off cooldowns.

**What does Living Garages do?**
Every garage runs its own shop. It gets customers, earns and spends its own cash, has busy days and quiet days, and wants some kinds of car more than others depending on the district. Badlands shops love a muscle car, downtown pays up for something exotic. That moves what a sale pays (the "Demand here" line), how long a listing waits, and how much cash the shop has for Sell Now. It all catches up when you come back, so a week away is a week of business (up to 60 days of it). Switch it off and every day is an average day.

**What's Street Economy?**
How the city treats your wallet. Relaxed: everything costs 25% less, sales pay 20% more, and buyers and cooldowns take half the time. Hardcore: everything costs 35% more, sales pay 15% less, and buyers and cooldowns take 50% longer. Standard is the middle. A change shows from your next garage visit.

**List for Sale or Sell Now?**
The Sell screen has both, flip between them with the arrows.
- **List for Sale** pays the full price, but a buyer has to turn up first. The screen shows the wait. Confirm, walk away on foot, and the car comes off your list. When the wait's up, the money's wired to you. A garage takes one listing at a time.
- **Sell Now** is the shop buying the car outright, out of its own cash, for a cut of the list price. No wait, but the shop has to have the money. If it's short, it tells you how much it's got. Confirm, walk away, and you're paid once you're clear and the car's gone.

Either way, parts you bought for your own car add to the price and go with it, and damage comes off it. A car the game sells at a dealer never sells for more than the dealer asks.

**I listed a car and drove off in it.**
That's the one thing garages don't forgive. The sale's canceled, you keep the car, and that garage bans you for good. With XOS you can lift it: **Unban All Garages** on the Cheats tab of Garage's XOS window. Sell Now is different: drive off in that car, or load a save before walking away, and there's just no sale, nothing paid and no ban.

**How do claims work?**
Bring in a car you don't own and **Claim** puts it on your title, so it's on your list and you can summon it like any other. The price goes by what the car's worth plus scrubbing its VIN, and cop cars cost a lot more to scrub. Some cars can't be claimed: quest cars, and anything the game won't put on your list. A claimed car keeps the look and damage it came in with.

**What can I do with a stolen car before I claim it?**
While Chop Shop is on, the garage won't fit parts, swap its look or do a Full Repair on a car that isn't yours. Quick won't repaint a stolen car built for VehicleCore either, since VehicleCore paints every copy of that model at once. Quick Repair and Sell still work, and so does Quick on any other car. A stolen car sells for what it would fetch as yours minus the claim you skipped, so stealing to sell nets the same as claiming then selling. Police, MaxTac, militia, cargo and coach looks are the exception: stolen, they go for a third of their price. Turn Chop Shop off and stolen cars get parts, Quick and Full Repair where they stand. Swap still only restyles cars you own.

**What's the cooldown?**
Claiming a car, or selling a stolen one, puts that garage on a cooldown for a game day: no more claims and no more stolen sales there until it's over. Everything else at that garage stays open, and so does every other garage. Street Economy and Street Cred change how long it lasts. The map pin and the cash panel show the time left.

**And a lockdown?**
That's the whole garage shut, for a game day. You get one after a Quick job: Quick paints the car you're wanted in and you've got 15 seconds to drive it 15 m off the deck. Make it and the cops lose you, miss it and the heat stays. The garage locks either way, it's not keen on seeing that car again. Street Economy changes how long it lasts, Street Cred doesn't.

**Why won't the garage let me in with the cops on me?**
At three stars or more no garage will touch you: *Heat level too high. You're on your own!* Lose them first. At one or two stars you can get in, and Quick is there for exactly that, but Full Repair waits until you're clean.

**Can I change cooldowns, prices or the size limits?**
Street Economy covers most of it. Past that, Garage's XOS window has an Economy tab with Cooldown Multiplier (0 turns cooldowns and lockdowns off), Claim Price, Repair Price, Sale Payout, Sale Delay Multiplier, Enforce Garage Size Limits and Block Chop Shop With Any Heat. Without XOS those stay on their defaults. Cooldown Multiplier and Sale Delay Multiplier only change the next cooldown or sale, not one that's already running.

---

## Registration

**Do I have to call anything to make my car register?**
No. Subclass `VehicleCar` and fill in `Build()`. VehicleCore finds every subclass by itself when the game starts and runs its `Build()` once. No `ScriptableSystem`, no Lua side.

**Does my class name matter?**
Only if it collides. Give each car file its own `module` line (`module mybrand.mycar`) and the class lives in that namespace. Two scripts declaring the same class in the same module, or with no module at all, clash and break the script compile. The id in `Car()` is a different matter: that one has to be unique across every installed car, and so does the record. A second car with the same id or record is ignored.

**What happens if VehicleCore isn't installed, or is too old?**
If you followed the guide, nothing bad. Every declaration in your car file is gated with `@if(ModuleExists("VehicleCore.Internal"))`, so on no VehicleCore or a 1.x one it compiles out and the car loads as a plain car. To make it look right in that case too, bake your defaults into the `.app`: see [Cars without VehicleCore](VC-Standalone.md).

**Why `VehicleCore.Internal` and not `VehicleCore.Schema`?**
`VehicleCore.Internal` came in with the `VehicleCar` format, so it's only there when your car's classes are. `VehicleCore.Schema` showed up earlier, in 2.0 test builds that read cars a different way, so a car gated on it can compile against one of those, hit a class that isn't there, and fail the whole compile.

**I have a 1.x car with a meshconfig and a Lua schema. What do I change?**
Everything goes into one `VehicleCar` file. VehicleCore's `tools/lua2schema.js` writes it from your old `init.lua` and meshconfig, and `tools/convert_car.js` does the same for a car with a `.reds` schema. Overrides you port by hand, usually to a one-line `Letters()` or `Pose()`. [Upgrading](VC-Upgrading.md) walks through the rest. Every SDH0 car is a finished example.

**Do players lose their builds when I move to 2.0?**
No, as long as the car's id, category ids and choice ids stay the same. VehicleCore 2.0 reads 1.x saves as they are, and the converters keep every id.

---

## Customization not working

Short answers here. The full checklist is in [Troubleshooting](Troubleshooting.md#my-car-isnt-customizing-mod-authors).

**VehicleCore doesn't touch my car at all.**
Almost always the appearance in `Car()`. VehicleCore only watches entities with that exact appearance name from your `.app`, so a typo means it never notices your car spawned. It's the `.app` appearance (`n"your_car_base"`), not a paint color like `metallic_blue`, which lives in the `.mesh`. See [Components](VC-ENT-Components.md).

**The UI shows an option but nothing changes.**
A mapping and its category are spelled differently, or the component name doesn't match the `.app`. VehicleCore checks the ids when it registers the car and puts anything wrong in the car's status. Run `Game["VehicleCore.VehicleCoreBridge::Dump;"]()` in the CET console to see it, or `node tools/car_check.js <your mod folder>` from the VehicleCore repo before you launch. See [Troubleshooting](Troubleshooting.md#reading-vehiclecores-messages-mod-authors).

**I got a "won't work right" message in game.**
VehicleCore shows that once per session, about 10 seconds after you spawn, for any car with a registration problem. The Dump above says what it is.

**My color change does nothing.**
The mesh needs an appearance for every color in the palette, named in lowercase. `Metallic_red` looks for `metallic_red`. If it isn't there, the game falls back to the mesh's default appearance and says nothing.

**Parts are invisible for a moment after spawning. Normal?**
Yes. VehicleCore applies your setup about 0.1 s after the car attaches. Give each component its default mesh in the `.app` and nobody sees the gap. [Cars without VehicleCore](VC-Standalone.md#the-default-look) has a tool that does this for you, and `Baked()` then lets VehicleCore skip the work.

**VehicleCore can't find my component.**
Component names are case-sensitive. The `CName` in `AddPart` / `AddAppearance` / etc. has to match the `.app` component character for character. The log says `no component <name> on the car` when it doesn't, and `car_check.js` catches it before you launch.

---

## Mesh and appearance

**AddPart, AddAppearance or AddVisiblePart?**

| Call | Swaps the mesh | Changes the appearance |
|--------|----------------|------------------------|
| `AddPart` | Yes, by option letter | No |
| `AddAppearance` | No | Yes |
| `AddVisiblePart` | No | No, show/hide only |

`AddAppearance` when the shape never changes and only the color does. `AddVisiblePart` when a part just appears or disappears (mesh set in the `.app`) and has no variants.

**How are mesh paths built?**
```
{pathPrefix}\mesh\{modelPrefix}_{meshBase}_{letter}.mesh
```
The letter comes from the choice id: `OptionA` is `a`, `OptionB` is `b`, `OptionNone` hides the component. Shadows use `shadow` instead of `mesh`. `.Letters()` on a mapping changes which letter a choice loads.

**Several options share one mesh file. Do I need code for that?**
No. `.Letters("A-R:a")` on the mapping sends A to R to the `a` file. See [Overrides](VC-Overrides.md#letters).

**Can several components share one category?**
Yes. Declare it once, map it in as many calls as you like. They all update together: `this.AddAppearance(n"car_paint", [n"body_paint", n"bumper_paint"])`.

**Can players Swap my car's looks?**
Only if you say so. Set the Bool flat `garageSwappable: true` on your car's record in its yaml, and Swap offers every look in the car's `.ent` that its `.app` actually has, minus wreck and quest looks. On a VehicleCore car, each look gets its own setup if you've made one. `garageSwapPrice` sets your own price for it. See [Your car's record](GC-Overview.md#your-cars-record).

---

## Defaults

**Does every category need a Default()?**
Yes, and it has to be one of the category's choices (or one a group of yours can set it to). It's what the car wears until the player picks something, and what the garage calls stock. A category without one is a registration problem, and the player gets told.

**Does Default() change things for players who already picked something?**
No. Defaults only apply when there's no saved choice. Existing choices stay.

---

## Car file calls

**What does `Picker()` do?**
It swaps the game's own Crystal Coat color picker (the one you open from inside the car) for your car's inkwidget. Leave it out and VehicleCore uses `<pathPrefix>\colorpicker\vehicle_visual_customization.inkwidget` if your archive has it, else the normal one. It has nothing to do with the garage's parts menu.

**What does `NoSecondaryColor()` do?**
It skips the secondary color step in that same Crystal Coat picker. Use it when your car has no secondary paint.

**What tier should I use?**
One of `n"Standard"`, `n"Classic"`, `n"Sport"`, `n"Muscle"`, `n"Premium"`, `n"Exotic"`, `n"Hyper"` in `.Tier(...)`. It's your car's class in the economy: the labor fee multiplier, what a repair costs, what a sale and a claim pay, how long it takes to sell, and whether a garage with a `maxVehicleTier` lets it in. A name `prices.json` doesn't have is priced as Standard and never turned away. Leave `.Tier()` out and Garage works it out from your record's `garageTier`, or from what the car's worth. See [Labor fees](GC-Overview.md#labor-fees).

**Paint is charged every time, but my LED color should be bought once.**
Mark that color category `.Reusable()`. Colors are used up by default, parts are kept by default, and `.Consumable()` turns a part (a livery, a decal) into one that's paid for every time. See [What players keep](VC-Getting-Started.md#what-players-keep-consumable-and-reusable).

---

## Advanced

**When do I need Override()?**
Rarely. Try these first:
- A mesh letter is clamped (options A-R all use mesh `a`): `.Letters()`
- One category reshapes a component: map it on that category, with `AddPaintedPart` if it also takes a color
- Popups pose with a headlight option: `Pose()`

`Override(ctx)` is for what's left, like a mesh that depends on two categories at once. See [Overrides](VC-Overrides.md).

**How do constraints work?**
Each rule watches one category: `this.When(n"bumper_back", "A").Block(n"exhaust", "D-F", n"OptionA")` means while the rear bumper's on A, exhausts D to F are off and the exhaust falls back to A. The garage checks rules live while the player browses (preview, warning icons, popup and cart). VehicleCore doesn't check them when it applies parts. See [Constraints](VC-Getting-Started.md#constraints).

**Do I have to write every constraint twice?**
No. One rule covers both ends of a clash: pick the blocked part and the other one moves out of the way, to its default or the first choice that's allowed. Write the reverse rule when you want to choose where it lands, or when the reverse is a different requirement ("headlight F needs trunk C" isn't the same fact as "trunk C needs headlight F").

**Can a constraint gate a color on a part?**
Yes, rules work the same on colors. Block the LED colors on wheels A-D and force `cc_off`, and picking an LED color on a stock wheel switches the wheel for you. Example in [Constraints](VC-Getting-Started.md#constraints).

**Can I keep a category out of the menu?**
Yes, add `.Hidden()` to it. It's still saved and applied, and groups and constraints still set it. Handy for a color only offered through a group, or a part only your rules should touch. See [Hidden categories](VC-Getting-Started.md#hidden-categories).

**Wheels (All) shows up on my car and it's wrong.**
The built-in `wheel_all` and `wheel_all_color` groups switch on whenever both of their categories exist, whatever they actually are on your car. Drop one with `this.DropGroup(n"wheel_all")`, or every automatic group with `this.NoAutoGroups()`. See [Virtual groups](VC-Getting-Started.md#virtual-groups).

**My custom colors show up as raw IDs like `color_dark_blue`.**
The garage only has names for the shared palette. Name your own with `.Label(n"color_dark_blue", "Dark Blue")` on the color category. See [Giving your colors proper names](VC-Color-Palettes.md#giving-your-colors-proper-names).

**How do I translate my car's names?**
One Codeware file per language next to your car file, gated like the car file. The keys are `VehicleCore-<vehicleId>-Name`, `VehicleCore-<vehicleId>-<category>-Name` and `-Desc`, and `VehicleCore-<vehicleId>-<category>-<choice>-Name` and `-Desc`. VehicleCore already translates a lot of common part names, so a category called "Front Bumper" shows in German and Korean without a file. Anything nobody translates shows the English from your car file. See [Language files](VC-Getting-Started.md#language-files).

**How do I give my car custom sound or a popup key?**
One line each in `Build()`: [Sound](VC-Sound.md) and [Features](VC-Features.md).

**Can my car bring its own garage cameras?**
Yes. Put `data/cloud.json` and `data/paths/*.json` in your car's script folder and name that folder with `.Data("YourFolder")` on `Car()`. They're XUtils 2 v3 files, and Garage Location Creator records them for you. See [Garage data](GC-Data.md).

**Does Garage Location Creator work with any car?**
Yes. Its point cloud mode takes the part list from the car's VehicleCore setup. A car without one gets a default part list, and what you capture is saved as that garage's cloud instead of the car's. See [Point Cloud Mode](GLC-Point-Cloud.md).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="Translating.md"><b>Help: Translating</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="Troubleshooting.md"><b>Help: Troubleshooting</b></a></td>
</tr></table>

<!-- page-nav:end -->

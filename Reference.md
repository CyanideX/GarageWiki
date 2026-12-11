# Reference

Short answers to "what is X and do I need it?", grouped by topic. The guides have the long versions.

---

## The car file

**`VehicleCar`**
What you subclass to add a car. Fill in `Build()` with `this.` calls and VehicleCore finds the class by itself when the game starts. One class per car, one file per car. See [Getting Started](VC-Getting-Started.md).

**The gate**
`@if(ModuleExists("VehicleCore.Internal"))` above every declaration in a car file, imports included. It compiles the file out when VehicleCore is missing or older than 2.0, instead of failing every script mod's compile. See [Cars without VehicleCore](VC-Standalone.md#the-gate-rule-redscript).

---

## Vehicle identity

**`Car(id, name, record, appearance)`**
The first call in `Build()`. Everything below chains off it.

**id**
Your car's internal id (`n"s30"`). Has to be unique across every installed mod. Saved settings are stored under it too, so don't rename it after release unless you enjoy bug reports about lost paint jobs.

**record**
The TweakDB record (`t"Vehicle.s30_base"`). VehicleCore finds a spawned car by its record, and Garage finds its categories the same way. Also unique per car.

**appearance**
The appearance name in your `.app` (`n"s30_base"`). VehicleCore only watches entities with this appearance. **The most common setup mistake there is**: get it wrong and the car spawns fine and is never customized. Not the same thing as mesh appearances like `metallic_blue`, which live in your `.mesh` files.

**`.Meshes(pathPrefix, modelPrefix)`**
The archive folder for your meshes (`"sdh0\\nissan\\s30"`, with `\\` as the separator) and the file name prefix for every mesh VehicleCore builds (`"s30"`). The prefix is usually the same short name as the id.

**`.Tier(n"Sport")`**
One of `n"Standard"`, `n"Classic"`, `n"Sport"`, `n"Muscle"`, `n"Premium"`, `n"Exotic"`, `n"Hyper"`. The car's class in Garage's economy: the labor fee multiplier (0.80 to 1.60), repair cost, what a sale and a claim pay, and whether a garage's `maxVehicleTier` lets it in. A name `prices.json` doesn't have is priced as Standard and never turned away. Left out, Garage works it out from the record or the car's value. See [Labor fees](GC-Overview.md#labor-fees).

**`.Data("MyCarFolder")`**
The folder under `r6/scripts` that holds your car's garage cameras, `data/cloud.json` and `data/paths/`. Skip it and the car uses the garage's cameras. See [Garage data](GC-Data.md).

**`.Box(halfWidth, halfDepth, halfHeight, offset)`**
A hand-measured size. The auto-measure gets very low cars wrong (the center ends up under the floor). Used for camera placement and for garage size limits, so only add it when either goes odd.

**`.Picker(path)`**
Swaps the game's own Crystal Coat color picker (the one opened from inside the car) for your car's inkwidget. Unset, VehicleCore uses `<pathPrefix>\colorpicker\vehicle_visual_customization.inkwidget` if it's in your archive. Nothing to do with the garage.

**`.NoSecondaryColor()`**
Skips the secondary color step in that Crystal Coat picker. For cars without a secondary paint.

**`.Doors(...)`**
Hood, trunk and window animation times in seconds, used whenever the game opens or closes them. Unset: 0.97, 0.9, 0.97, 0.9, 0.7, 0.6, 0.2. Not the same thing as a `doors` category, see [Parts that open the car](Complete-Vehicle.md#parts-that-open-the-car).

**`.Baked()`**
Says your `.app` already holds the defaults (`tools/bake_defaults.js` does that), so VehicleCore skips those parts on a fresh spawn. See [The default look](VC-Standalone.md#the-default-look).

---

## Mesh paths and options

**meshBase**
The middle of a mesh file name, passed to `AddPart` and friends (`"hood_00"`). The full path is `{pathPrefix}\mesh\{modelPrefix}_{meshBase}_{letter}.mesh`.

**Option letter**
Taken from the choice id: `OptionA` is `a`, `OptionB` is `b`. Part choices have to be named `OptionA`, `OptionB`... for this to work. Your `.app` component points at one mesh, and VehicleCore swaps the path at runtime.

**`OptionNone`**
Hides the component instead of loading a mesh. No file needed. For parts that can come off entirely (spoilers, mirrors, accessories). Use `.Default(n"OptionNone")` for parts that start hidden.

**Mesh naming**
`{modelPrefix}_{meshBase}_{letter}.mesh`: car first, part in the middle, letter last. `s30_hood_00_a.mesh`, `s30_hood_00_b.mesh`. Don't use `"none"` as a meshBase. That makes VehicleCore look for `s30_none_a.mesh`, which doesn't exist.

---

## Mapping calls

**`AddPart`**
Swaps the mesh by option letter. For parts that come in different shapes. `OptionNone` hides it.

**`AddShadow`**
Same as `AddPart`, but looks in the `shadow` folder. One shadow file per option.

**`AddFixedShadow`**
One shadow for every option. No letter, always shown. Use this instead of `AddShadow` when you only have one shadow file, or you'll get a missing mesh for every other option.

**`AddPartWithShadow`**
A part and its shadow in one call. They swap together.

**`AddPaintedPart`** / **`AddPaintedPartWithShadow`**
Swaps the mesh by option letter and takes its color from another category. For parts that change shape and take paint, or a livery.

**`AddAppearance(category, [components])`**
Color only, no mesh swap. Body panels, windows, seats, calipers.

**`AddVisiblePart`**
Show or hide, nothing else. The mesh is set in the `.app`. `OptionNone` hides it, any other choice shows it.

**`AddWheelPair`**
One axle: face left and right, rim left and right, four components, with separate face and rim colors.

**`AddQuad`**
Four corners (FL, FR, BL, BR) on one category, with separate front and rear meshes. Tires, for example.

**`.Letters(map)`**
On any mapping call: which letter each choice loads, like `"A-R:a"` or `"B-C:a; *:b"`. See [Overrides](VC-Overrides.md#letters).

**`Pose(category, choices, slots, on, off)`**
Animation slots that sit open while a category is on one of the choices. See [Overrides](VC-Overrides.md#pose).

**`Override(ctx)`**
A method your car class can override for what mappings and rules can't say. It runs after every apply. See [Overrides](VC-Overrides.md#overridectx).

---

## Categories

**`Part(id, name, section, description)`**
A list of named choices, each added with `.Choice(id, name, description, price)`. Part choice ids must be `n"OptionA"`, `n"OptionB"`, `n"OptionNone"` and so on.

**`Color(id, name, section, description, colors)`**
A color picker. `colors` is a list of color ids, which are also the mesh appearance names. The shared palettes are `VehiclePalette.Paint()`, `Seat()`, `Wheel()`, `Brake()` and `WindowTint()`. Price them with `.Price(600)` for one price, `.PaintPrice()` to price by finish, or `.PriceOf(id, price)` for one color.

**`.Default(id)`**
The choice used when the player hasn't picked one, and what the garage calls stock. **Every category needs one**, and it has to be one of its choices. It never overrides a saved choice.

**`.Hidden()`**
Keeps a category out of the garage menu. It's still saved and applied, and groups and constraints still set it.

**`.Label(id, name, opt swatch)`**
Names a color the shared palette doesn't know. Labeling one it does know stops it translating. See [Giving your colors proper names](VC-Color-Palettes.md#giving-your-colors-proper-names).

**`.Consumable()`** / **`.Reusable()`**
Whether Garage keeps a bought choice as an owned part. Colors are used up every time unless `Reusable()` (LED colors, tire lettering). Parts are kept unless `Consumable()` (liveries, decals). See [What players keep](VC-Getting-Started.md#what-players-keep-consumable-and-reusable).

**category id**
The id joining a category to its mappings and rules (`n"hood"`, `n"car_paint"`). Several components can share one, and they all update together.

**section**
Which PARTS button the category sits under: `n"body"`, `n"interior"`, `n"paint"`, `n"wheels"` or `n"misc"`. Any other id gets a button labeled with the id as written. There's room for eight buttons, a ninth section never shows.

**`When(category, choices).Block(category, choices, fallback)`**
A rule that stops parts that can't coexist (a wide fender that needs a different bumper). `choices` is text like `"A"`, `"A-C"`, `"None"`, `"A-C,E,None"`, or choice ids such as colors (`"Chrome,Gold"`). While the first category is on one of its choices, the blocked ones are off and the other category falls back. The garage checks rules live, against what's installed plus what's in the cart. One rule covers both ends of a clash. Works on colors too. See [Constraints](VC-Getting-Started.md#constraints).

**Groups**
One entry that sets several categories at once ("Wheels (All)"). Two are built in: `wheel_all` (`front_wheel` + `rear_wheel`) and `wheel_all_color` (`wheel_f_color` + `wheel_b_color`). Both switch on whenever both categories exist. VehicleCore also groups color categories in the same section that share an identical color list (not in `paint` or `wheels`). Add your own with `Group(...)`, drop one with `DropGroup(id)`, or keep only yours with `NoAutoGroups()`. See [Virtual groups](VC-Getting-Started.md#virtual-groups).

**`Slot(id, name, maps)`**
A camera position for the parts view. `id` is the position's name in your car's cloud, and `maps` lists the categories that look at it, so hovering "Hood" moves the camera to the hood.

**`Camera(category, point)`**
Sends one category's camera to a position other than its slot's.

**Translations**
One Codeware file per language, with keys like `VehicleCore-<vehicleId>-Name` and `VehicleCore-<vehicleId>-<category>-<choice>-Name`, gated like the car file. VehicleCore translates common English part names by itself. Anything else untranslated shows the English from the car file. See [Language files](VC-Getting-Started.md#language-files).

---

## Features and sound

**`AddToggle`**
An animated part on a shared key: `n"popup"`, `n"roof"` or `n"air"` (V, O, U by default), or a binding of your own. Slots on the same key move together. See [Features](VC-Features.md).

**`SetAirBrake`**
An air brake: above 60 km/h the brake slot opens while braking, and a side flap while steering. See [Features](VC-Features.md).

**`AddFeature`**
Your own `VehicleFeature`, for anything the built-ins don't cover. Declared in the same car file. See [Features](VC-Features.md).

**`Sound(source, opt trafficSource)`**
Custom sound. VehicleCore copies a vanilla sound profile for your car as `vc_<id>` and swaps the events you name. Traffic copies use `trafficSource`, which defaults to the source's `_traffic` profile. Your yaml keeps naming the vanilla one. See [Sound](VC-Sound.md).

**`garageBackSlots`** / **`garageRoofTimes`**
Flats on your record that tell Garage's exploded view the back window slots are popups or a roof. See [Features](VC-Features.md#toggles-and-garages-exploded-view).

---

## VehicleCore for other mods

**`VehicleCoreApi`**
Everything another mod can call: schemas, saved settings, previews, owned parts, refreshes, whether a car can be customized, and the Dump. Everything else in VehicleCore can change in any release. See [API and compatibility](VC-API.md).

**Previews**
What a car shows instead of its saved choice while the player browses. Session only, never saved.

**`VehicleCoreApi.Dump()`**
Every car's registration status and problems, its missing meshes and components, and the cars VehicleCore is tracking. Written to the log and handed back as text. From CET: `Game["VehicleCore.VehicleCoreBridge::Dump;"]()`. See [Reading VehicleCore's messages](Troubleshooting.md#reading-vehiclecores-messages-mod-authors).

**`car_check.js`**
VehicleCore's offline checker, in the repository's `tools` folder: gate, ids, yaml, sound fields, meshes and components in your archive, the bake. See [Checking your car](VC-Standalone.md#checking-your-car).

**Vehicle Resources**
SDH0's shared material mod, which supplies the mesh appearances behind the shared palettes. Depend on it, or ship the same appearance names yourself. See [Color Palettes](VC-Color-Palettes.md).

---

## Garage

**`GarageAddon`** / **`GarageService`**
How another mod adds a button to the garage hub. Subclass `GarageAddon` and Garage finds it, there's no registration call. Each button is a `GarageService` your addon hands out from `Services()`. See [Garage Services](GC-Services.md).

**`GarageApi`**
The calls other mods use: is the garage open, the car in it, the camera, quoting and charging, the "service done" message, and listening for events. It's the part of Garage that won't change between releases, and `GarageApi.Level()` says which calls you've got. See [GarageApi](GC-Services.md#garageapi).

**pending work**
What the player would lose by leaving, like Aftermarket's cart. An addon reports it with `PendingWork` and Garage warns before it goes. See [Pending work](GC-Services.md#pending-work).

**`GarageEvents`**
What Garage tells other mods: garage opened, closed, money moved and so on, as XUtils custom events. Listen with `GarageApi.On`. See [Events](GC-Services.md#events).

**`GarageBridge`**
The one thing a CET mod can call: is Garage installed, its API level, refresh the garage's car, was a garage visited. See [CET mods](GC-Services.md#cet-mods).

**`GarageMusicSystem`**
Where music packs register their playlists. See [Music packs](GC-Services.md#music-packs).

**`GarageData`**
Garage's data API: locations, clouds and paths, for reading and saving. See [From code](GC-Data.md#from-code).

**`garageSwappable`**
A Bool flat on a car's record that lets Swap offer its looks. Every vanilla car has it, a modded car sets it in its yaml. Garage reads a few more flats off the record, see [Your car's record](GC-Overview.md#your-cars-record).

**`Garage.log`**
Garage's log, in `red4ext/plugins/XUtils/logs/`. Turn on **Debug Logging** in Garage's settings for more of it.

**Garage Locations**
The Mod Settings page with an on and off switch for each garage that comes with Garage. An off garage has no pin, rings, door or music. Your own garages and garage packs switch on the Garages tab of Garage's XOS window.

**door card**
The card at some garages' doors with the garage's name, tier, status and cash. It rises as V pulls up. **Door Cards** in Mod Settings turns them off.

**the guide**
Five short pages on how the garages work, on the first visit after each load. **Show the Guide** in Mod Settings brings it back after a Don't Show Again.

---

## Garage economy terms

**tier (a garage's)**
Its class of shop, a row of `prices.json`'s `tiers`. It sets the markup on what V buys there, the loyalty cap, the cash it keeps, how fast its buyers come and its Sell Now share. The same rows price cars by their own tier.

**region**
A garage's district in the economy, a row of `prices.json`'s `regions`: how busy it is, how much its customers spend, and which car tiers sell well there. Set by `economy.region` in the location file.

**cash / float**
Each garage's own money. The float is where it starts and what the days earn and spend around. Sell Now comes out of it, a listing doesn't.

**markup**
What a garage adds to a list price: its tier's rate, the player's Street Economy, and V's loyalty discount. `GarageApi.Quote` applies it.

**loyalty**
A discount on services that grows with Street Cred, up to the garage tier's `maxDiscount` at Street Cred 50 (15% at a Standard garage). Sales and claims never get it.

**Living Garages**
Every garage running its own days: customers, cash, busy days and demand for each car tier. Worked out from the garage's id and the day, so nothing ticks in the background.

**List for Sale / Sell Now**
The two ways to sell. A listing pays full price after a wait, and the buyer pays. Sell Now pays a cut straight from the shop's cash. Both only go through once V walks away.

**claim**
Buying a car V doesn't own onto V's title.

**Cooldown**
A garage refusing claims and stolen sales for a game day after one. Everything else there stays open.

**Lockdown**
The whole garage shut for a game day after a Quick job.

**ban**
For good, for driving off in a car V sold there. Unban All Garages on the Cheats tab of Garage's XOS window lifts every ban.

**`banned_looks.json`**
The looks Swap never offers: wrecks, damage stages and quest looks. Layered like `prices.json`. See [Prices, tiers and paint stack](GC-Data.md#prices-tiers-and-paint-stack).

---

## Garage data terms

**shipped root / user root**
`r6/scripts/Garage/data/` is what ships with Garage and packs. `red4ext/plugins/XUtils/data/Garage/` is the player's. Same layout, and the user's wins by id. See [Garage data](GC-Data.md#where-files-live).

**garage location**
One JSON file that puts a garage on the map: position, rings, door, size limits, player spawn, audio. See [The location file](GC-Data.md#the-location-file).

**rings**
Four circles around a garage's deck, from its location file's `zone`. Crossing `enter` opens the door and brings up the door card. Inside `exit` is where V can go in from and the prompt shows. `service` is how far out Garage looks for the car, and `arrival` is how close to the deck it has to be parked. See [zone](GC-Data.md#zone).

**cloud**
Named camera positions for the parts view, one per slot, plus `default`, `checkout` and `explode`. An XUtils 2 v3 point cloud file. Record it with Garage Location Creator rather than writing it by hand.

**path**
One idle camera move, one file each. An XUtils 2 v3 path file, with Garage's extras (`title`, `adaptive`, `shake`, `focus`, `frame`) under `app.garage`. Garage Location Creator records these too. See [Paths](GC-Data.md#paths).

**title path**
The path that opens every visit. See [The title path](GC-Data.md#the-title-path).

**adaptive path**
A garage path that gets moved and scaled onto whatever car's on the deck. A static one plays exactly where it was recorded.

**focus**
Where depth of field stays sharp along a path. It never aims the camera.

**frame**
Where a cloud or path was captured (`center`, `yaw`, `halfHeight`), so Garage can move it onto the car on the deck.

**`bbox.json`**
Hand-measured sizes for cars the auto-measure gets wrong, by record or by model. See [defaults/bbox.json](GC-Data.md#defaultsbboxjson).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="Troubleshooting.md"><b>Help: Troubleshooting</b></a></td>

</tr></table>

<!-- page-nav:end -->

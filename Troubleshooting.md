# Troubleshooting

Find your symptom, check the likely cause, apply the fix. Most problems live in the first two sections. For "how does X work" questions, try the [FAQ](FAQ.md).

---

## Check the basics first

Game version 2.5, which is what XUtils 2 is built for, and all of these:

- RED4ext 1.31+, redscript, [Codeware](https://www.nexusmods.com/cyberpunk2077/mods/7087) 1.21+, TweakXL, Input Loader
- XUtils 2.0.0+ and VehicleCore 2.0.0+, from the same release as Garage

Recommended: [Mod Settings](https://www.nexusmods.com/cyberpunk2077/mods/4885). Without it nothing breaks, you just can't change any setting from its default.

Optional: AudioXL for garage music and sounds, XOS for Garage's advanced settings window, Focus for a better depth of field.

Not needed anymore: Cyber Engine Tweaks. Garage doesn't use it.

Coming from GarageCore 1.x? Take out GarageCore and its five addon mods (CET's `mods` folder and `r6/scripts` both), and every part of XUtils 1.x. XUtils 2 stays off while 1.x is installed. [Home](README.md#coming-from-garagecore-1x) has the full list.

Garage checks XUtils and VehicleCore when a save loads. If either one's too old, or XUtils' archive is missing, `Garage.log` says so right away and the garage refuses you at the door with the same line (see below).

---

## Redscript compile error, and every script mod is off

**Likely cause:** Garage, VehicleCore and XUtils from different releases, or one of them missing. Garage's scripts import the other two directly, so a missing one fails the whole compile. A VehicleCore 1.x counts as missing, since Garage needs VehicleCore 2.0's API. Leftover GarageCore 1.x scripts in `r6/scripts` do the same. And when redscript fails, it fails for everyone, which is why your other mods went down with it.

**Fix:** Install all three from the same release: Garage, VehicleCore 2.0.0+ and XUtils 2.0.0+. Delete the old `r6/scripts/GarageCore` folder and its addon folders if they're still there. Then check the rest of the list above, requirements of requirements included.

**Still failing?** If the error names a car's script, that car was built for VehicleCore 1.x, or isn't gated for VehicleCore at all. A plain 1.x car still compiles on 2.0 and just tells you it needs an update, but one with an override, a 1.1.0 audio file or its own feature scripts breaks the compile, gated or not. Take the car out until its author ships the 2.0 update, or see [Upgrading](VC-Upgrading.md) if it's yours. If the error names a mod that adds a garage service, that mod was probably built for GarageCore and needs an update.

---

## The garage won't let me in

Garage runs the same checks every time you hold the key, in this order, and tells you the first one that failed. Find your message:

| Message | Why | Fix |
|---------|-----|-----|
| *Garage needs XUtils 2.0.0 or newer (installed: ...).* (or VehicleCore) | That mod is older than Garage needs | Update it, and keep all three on the same release |
| *Garage needs XUtils' archive file (xutils.archive). Reinstall XUtils.* | `archive/pc/mod/xutils.archive` is missing, so the garage camera can't work | Reinstall XUtils, archive folder included |
| *Stand up if you want to do business here.* | You're crouched | Stand up |
| *Holster your weapon if you want to do business.* | Weapon out | Holster it |
| *Heat level too high. You're on your own!* | Three stars or more | Lose the cops first |
| *Approach the vehicle to begin customization* | You're near the garage but not inside it, the area you can enter from | Walk in closer |
| *Your nearest CYX Garage is ... (X m)* | You're nowhere near that garage | Go there |
| *You've been permanently banned from this garage.* | You drove off in a car you'd sold here | Another garage, or Unban All Garages in Garage's XOS window (Cheats tab) |
| *Locked Down. Come back in ...* | You ran a Quick job here | Wait it out. **Cooldown Multiplier** on the Economy tab of Garage's XOS window shortens the next ones (0 turns them off), not one that's already running |
| *Exit your vehicle to begin customization.* | You're still in the car | Get out, leave it on the deck |
| *No vehicles nearby. We don't work on Wonder Woman's jet.* | No car near the deck | Park closer |
| *That car's up for sale here.* | It's the car you just listed, or left here for Sell Now | Bring a different car. A listing pays when its wait's up |
| *No amount of customization is going to fix that...* | The car is destroyed | Nothing to do here |
| *Park your vehicle on the service deck. (Xm)* | Car's near, but not on the deck | Move it. The number is how far off it is |
| *This garage cannot service this vehicle tier* | The car's class is above what this garage takes | Try a bigger garage |
| *Too big for this garage: width ..., length ...* | Car's too big for this garage | A different garage, or turn off **Enforce Garage Size Limits** on the Economy tab of Garage's XOS window |
| No prompt at all | You're not inside the garage yet (its exit ring), you're still in the car, you're banned there, or the garage is switched off | Walk in closer on foot. Check **Mod Settings > Garage Locations**, or the Garages tab of Garage's XOS window for your own garages and packs. If it still won't show, check the log (see [Getting logs](#getting-logs)) |

A damaged car gets in fine. Only Parts minds the damage, see below.

---

## I'm in the garage, but a button doesn't do what I expected

Grayed buttons still click on purpose, so the screen can tell you why there's nothing to do.

- **Parts says they don't sell parts for this car.** It isn't a VehicleCore car. Only cars built for VehicleCore get the parts menu.
- **Parts says to repair it first.** **Block Parts When Damaged** is on and the car's too beaten up. Repair it, or switch the setting off under **Mod Settings > Garage > General**.
- **Parts, Swap or Full Repair say to put it on your title first.** The car's stolen. Claim it first. With Chop Shop switched off, Parts and Full Repair work on stolen cars anyway.
- **Quick says to put it on your title first.** It's a stolen car built for VehicleCore, and VehicleCore paints every copy of that model at once. Claim it, or switch Chop Shop off.
- **Swap says it only changes the look on cars you own.** Chop Shop's off and the car's stolen. Swap never restyles a car that isn't yours.
- **Swap says there's nothing else in the catalog.** The car has no other looks, or it's a modded car whose author hasn't switched Swap on for it.
- **Swap says "Pulling up the catalog..."** It's reading the car's looks. Give it a second, the list fills in by itself.
- **Swap or Quick says that one's one of a kind.** Quest and gift cars keep the look the game gave them.
- **Swap or Quick says it can't change this car's look.** The game has nowhere to keep a look for that car, so a new one wouldn't stick.
- **Repair says no damage.** There's nothing to fix.
- **Full Repair won't go while you're wanted.** Lose the heat, or use Quick Repair.
- **Quick says you're clean.** Quick is for cars with the cops on them. No stars, nothing to cover up.
- **Quick says you've paid, now get moving.** The getaway clock from your last Quick job is still running. Drive.
- **A button's missing.** Its service is switched off under **Mod Settings > Garage > Services**, or a service mod you expected isn't installed or wasn't updated for Garage.

---

## Claim or Sell won't go

| Message | Why |
|---------|-----|
| *It's already on your title.* | You own this model already, so there's nothing to claim |
| *We can't put this one on your title.* | A quest car, or one the game won't put on your list |
| *They just scrubbed a VIN here. No more hot cars for ...* | This garage's cooldown from your last claim or stolen sale. Other garages are open, and so is everything else here |
| *This garage already has a car up for sale. One at a time.* | List for Sale is taken. Sell Now still works, or try another garage |
| *Sell now comes out of the shop's cash. It has X, this needs Y.* | The shop's short today. List it instead, or come back when business has picked up |
| *One of a kind. We won't be able to sell it.* | Quest and gift cars don't sell |
| *Nobody's buying that one here.* | That car can't be sold, or it's worth less than the claim it skipped |
| *Not with the cops on you. Lose the heat first.* | **Block Chop Shop With Any Heat** is on in Garage's XOS window |

**I listed a car and never got paid.** Listings pay when the wait's up, in game time. Walk away from the garage on foot after you confirm: the wait only starts once you've left. Driving off in that car instead cancels the sale and gets you banned from that garage. Come back early and the garage tells you: *We haven't cleared the vehicle yet. We'll get back to you once it's done.*

**I picked Sell Now and still have the car.** You get paid once you've walked out of the garage's area and the car's gone. Drive off in it, or load a save before you leave, and there's no sale. Nothing's paid and nothing's lost, try again.

---

## A repair or swap failed and I got refunded

Swap and Full Repair on your own car, and Quick on your own car that isn't built for VehicleCore, replace it with a fresh copy behind a black screen. Garage gives the game 3 seconds to spawn that copy. Your old car stays on the deck until the new one's out, so a swap that fails just leaves you with the car you had.

When it goes wrong you get your money back and a banner saying so (*Couldn't change the look. Refunded ...* or *Full Repair failed (the car never arrived). Refunded ...*), and Garage's log gets one line naming what happened and the likely cause:

```
swap failed: timeout, wanted <look>, old car left on the deck. The game never spawned the car, another mod may be blocking vehicle spawns
```

| Reason | What it means |
|--------|---------------|
| `busy` | Another mod's car summon was running at the time |
| `timeout` | The game never spawned the car. Another mod may be blocking vehicle spawns |
| `lost` | The car despawned mid-summon. Another mod may be despawning vehicles |
| `wrong_look` | Something put a different look on it. Another mod may be setting vehicle appearances |
| `bad_args`, `canceled`, `aborted` | Garage's own side, worth a bug report |

On a clean install these don't happen, so the fix is usually finding the mod that spawns, despawns or repaints cars and trying without it. The line also says whether the fresh car was kept or your old one's still on the deck. If a fresh car did come out, it came out fixed, so the small repair part of a Swap or Quick bill isn't refunded. A Full Repair that left you a fixed car counts as done.

---

## My car loads as a plain car

**Likely cause:** VehicleCore is missing or older than 2.0.0. A properly built car is gated for VehicleCore, so its scripts quietly compile out and it carries on as a normal car without customization, keys or custom sound.

**Fix:** Install VehicleCore 2.0.0+. If the car looks wrong without it (parts missing, wrong colors), that's on the car: its defaults aren't baked into the `.app`. See [Cars without VehicleCore](VC-Standalone.md).

Got a "VehicleCore: ... won't work right" message on screen instead? That car did register but something in its file doesn't line up. See [Reading VehicleCore's messages](#reading-vehiclecores-messages-mod-authors).

---

## Popup, roof or air key does nothing

- **Not in the car.** The keys only listen while you sit in a car that has those toggles.
- **The car doesn't have one.** Not every car has popups or a roof. The key does nothing there, by design.
- **You rebound it.** Check **Mod Settings > Vehicle Core**. Defaults are V for popups, O for the roof, U for air.

More in [Features](VC-Features.md).

---

## My 1.x garages didn't come in

1. **Right folder?** It's `red4ext/plugins/XUtils/data/Garage/import/`. Any layout inside it works.
2. **Loaded a save?** The import runs when a save loads, and a banner says how many garages, paths and camera sets came in: *From Garage 1.x: garages 2, paths 5, camera sets 1. Details in import/report.txt*
3. **Read `import/report.txt`.** It lists every file and what happened to it. Files Garage 1.x or its packs shipped are skipped on purpose, Garage 2.0 has its own versions of those.
4. **Look in `import/done/`.** Every file that came in, or was skipped, moves there, so it doesn't get read twice.
5. **Car cameras waiting?** Files for a car mod or garage that isn't installed stay in `import/` and get another go on the next load. Paths need their camera set too, so copy GLC's point cloud for that car or garage in with them.

More in [Converting old files](GC-Data.md#converting-old-files).

---

## A garage isn't on the map

1. **Filter on?** Garages show under the map's **Garages** filter.
2. **Switched off?** Check **Mod Settings > Garage Locations**. Your own garages and garage packs are on the Garages tab of Garage's XOS window.
3. **Just loaded?** The pins go up a couple of seconds after the save's in.
4. **Your own garage or a pack?** A location file that doesn't read is skipped, and `Garage.log` gets a line saying which file and why: `skipping my_garage.json: it has no deck.yaw`. See [Broken files](GC-Data.md#broken-files).

A garage you're banned from or locked out of stays on the map, with the closed icon.

---

## My car isn't customizing (mod authors)

Work through these in order. None of them stop the car from loading, so they're easy to miss.

1. **The appearance in `Car()` doesn't match.** It has to be exactly the appearance name from your `.app` (`n"your_car_base"`), case and all. Get it wrong and VehicleCore never notices your car spawned. This is the big one. See [Components](VC-ENT-Components.md).
2. **The car didn't register, or registered with problems.** Run `Game["VehicleCore.VehicleCoreBridge::Dump;"]()` in the CET console. Your car should say `registered`, with nothing under it. The next section explains each message.
3. **Ids don't line up.** Every mapping, rule and `Default()` has to name categories and choices that exist on the car, spelled exactly the same. VehicleCore checks this at registration, `car_check.js` before you launch.
4. **Component names don't match.** The `CName` in `AddPart` / `AddAppearance` / etc. has to match the `.app` component character for character.
5. **Colors don't change.** The mesh needs an appearance for every color ID, in lowercase. `Metallic_red` needs `metallic_red`. A missing one quietly shows the default. See [Color Palettes](VC-Color-Palettes.md#material-appearances-on-your-meshes).
6. **Parts flash invisible right after spawn.** Normal. VehicleCore applies about 0.1 s after the car attaches. Bake your defaults into the `.app` to hide the gap, see [The default look](VC-Standalone.md#the-default-look).
7. **A script didn't compile.** Check the redscript log for your files. An ungated car script, or one still on the 1.x API, takes the whole compile down.

Run `node tools/car_check.js <your mod folder>` from the VehicleCore repository before any of this. It catches most of the list in seconds.

---

## Reading VehicleCore's messages (mod authors)

VehicleCore checks every car when the game starts, and again at the first spawn. Anything wrong goes in that car's status and in the log as `<car id>: <message>`. A car with a problem from the first table also gets one on-screen line per session, about 10 seconds after the player spawns: *VehicleCore: Your Car won't work right. VehicleCore's Dump or the CET log says why.*

VehicleCore logs through CET, so the lines land in CET's `gamelog.log` (in the `cyber_engine_tweaks` folder). Nothing goes to `r6/logs`, which only holds the redscript compiler's log. To see everything at once, run `Game["VehicleCore.VehicleCoreBridge::Dump;"]()` in the CET console. `Game["VehicleCore.VehicleCoreBridge::SetVerbose;Bool"](true)` adds one line per refresh, if you need to see what's applied when.

These are problems (the car's status, the on-screen line):

| You see | It means | Fix |
|---------|----------|-----|
| `Build() never called Car()` | The class has no `Car(...)` line, or it never ran | Call `this.Car(...)` first in `Build()` |
| `empty id` | `Car()` got `n""` | Give the car an id |
| `same id or record as <Class>, ignored` | Another car file uses that id or TweakDB record. The first one wins | Make the id and record unique |
| `no appearance in Car()` | The last argument of `Car()` is empty | Pass your `.app` appearance |
| `mesh mappings but no Meshes()` | `Add*` calls swap meshes, but there's no folder to find them in | Add `.Meshes(...)` to the `Car()` chain |
| `<category> is declared twice` | Two `Part()` / `Color()` lines with one id. Only the first one counts | Rename or merge them |
| `<category> has no Default()` | No `.Default(...)` on that category | Add one |
| `<category> defaults to X, which isn't one of its choices` | A typo, or a choice you removed | Default to a choice it offers |
| `<component> follows unknown category X` | A mapping names a category that isn't there | Fix the id on either side |
| `<component> takes its appearance from unknown category X` | The color category of an `AddPaintedPart` or similar isn't there | Same |
| `pose on unknown category X` | A `Pose()` on a category that isn't there | Same |
| `constraint on unknown category X` / `constraint resolves unknown category X` | A `When()` / `Block()` names a category that isn't there | Same |
| `<what> names X, which <category> doesn't offer` | A `Letters()` map, `Pose()`, `When()` or `Block()` names a choice the category doesn't have, so that rule never fires | Fix the choice id or the range |
| `its record isn't in TweakDB, check the t"..." in Car() and the yaml` | The record in `Car()` doesn't exist once a save is up | Fix the record, or the yaml that should define it |
| `sound source X isn't a vanilla profile, the car has no sound` | `Sound()` names a profile the game doesn't have | Fix the name, see [Sound](VC-Sound.md) |
| `traffic sound source X isn't a vanilla profile, traffic copies have no sound` | Same for the traffic profile | Pass the right one as the second argument of `Sound()` |
| `couldn't point its record at the custom sound` | VehicleCore couldn't set the record's audio fields when the game started | Check the record in `Car()` and the yaml that defines it |

These only get logged and listed in the Dump, once per car per session, when a car actually spawns:

| You see | It means | Fix |
|---------|----------|-----|
| `mesh not found, <path>` | That file isn't in your archive. The component keeps the mesh it had | Pack it, or fix the meshBase or letter. A path ending in `_none_a.mesh` means you used `"none"` as a meshBase |
| `no component <name> on the car` | The component isn't on the spawned entity | Check the name in your `.app` |

`car_check.js` catches most of these offline and fails the car for them. Whether the record is in TweakDB and whether a sound source is a real vanilla profile only show up in game.

---

## Names and translations look wrong (mod authors)

- **Colors show as raw IDs like `color_dark_blue`.** The garage only has names for the shared palette. Name yours with `.Label(...)` on the color category. See [Giving your colors proper names](VC-Color-Palettes.md#giving-your-colors-proper-names).
- **A shared color (`blue`, `Metallic_red`) stopped translating.** You labeled it, and your label wins over the translated name. Take the `.Label(...)` out.
- **Translations don't show.** Check the keys first: `VehicleCore-<vehicleId>-<category>-Name` and friends, with the schema's ids exactly. Any key that doesn't match shows the schema's English. See [Language files](VC-Getting-Started.md#language-files). For Garage, VehicleCore or Garage Manager's own text, the class has to extend that mod's translation class, see [Translating](Translating.md).
- **A category never shows up.** It's marked `.Hidden()`, or the car has more than eight sections and it's in one past the eighth. A section id other than `body`, `interior`, `paint`, `wheels` or `misc` still gets a button, it just shows the id as you wrote it.
- **"Wheels (All)" shows up and makes no sense on your car.** The built-in groups switch on whenever both categories exist. Drop it with `this.DropGroup(n"wheel_all")`. See [Virtual groups](VC-Getting-Started.md#virtual-groups).

---

## The cart did something weird

Most of these are on purpose. The garage checks every pick against what's installed plus what's in the cart, so the preview, the popup and the bill agree.

- **I removed one part and others went with it.** Parts a rule forced into the cart live and die with the pick that forced them. Removing just the forced rear rim would leave tires that don't fit the front, so the whole group goes.
- **I picked a front rim and the rear changed too.** A rule says they have to match in size. The rear gets the same rim if it has it, otherwise the rule's fallback.
- **I changed my mind and the extra parts went back.** Right. When a different pick doesn't need them, they go back to what's installed.
- **No warning icon on a part that has a rule.** The icon only shows when picking that part would change something else. If what it needs is already in the cart, there's nothing to warn about.
- **I paid for a part I already owned.** You paid the labor fee. Owned and stock parts skip the part price, not the fee.
- **I paid for the same paint twice.** Paint and other colors are used up, so each one's bought every time, unless the car's author made it a keeper. Parts are kept.

If a constraint just isn't firing, check which side you wrote it from. "Trunk C needs headlight F" and "headlight F needs trunk C" are different rules. See [Constraints](VC-Getting-Started.md#constraints).

---

## No garage music

1. **AudioXL installed?** Music needs it. Without AudioXL the garage is just quiet. Audioware doesn't count, that's what GarageCore 1.0 used.
2. **Music switched on?** **Mod Settings > Garage Music > Enable Garage Music**.
3. **A music pack installed, and switched on?** Garage ships no tracks of its own. Packs usually have their switch under **Mod Settings > Garage Music > Music Packs**. Packs made for GarageCore 1.x need their Garage update.
4. **Volume.** Garage music follows the game's Music slider, or the SFX slider if you turned off **Follow Game Music Volume**, and **Garage Music Volume** on top.

---

## Getting logs

Still stuck, or reporting a bug:

1. Turn on **Debug Logging** under **Mod Settings > Garage > Debug**. It takes effect right away.
2. Reproduce the problem.
3. Grab `red4ext/plugins/XUtils/logs/Garage.log`. That's where Garage writes now, not the CET console.
4. If Garage acts like XUtils isn't there at all, add XUtils' own load log, `red4ext/logs/xutils-*.log`.
5. If a car is involved or scripts failed to compile, add the redscript log, `r6/logs/redscript_rCURRENT.log`.
6. If a VehicleCore car looks or sounds wrong and you have CET, run `Game["VehicleCore.VehicleCoreBridge::Dump;"]()` in the CET console and add CET's `gamelog.log` (in its `cyber_engine_tweaks` folder).

Say what you were doing, which car and which garage. "It's broken" gets you a reply asking those three things.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="FAQ.md"><b>Help: FAQ</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="Reference.md"><b>Help: Reference</b></a></td>
</tr></table>

<!-- page-nav:end -->

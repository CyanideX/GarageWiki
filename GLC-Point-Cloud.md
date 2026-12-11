# Garage Location Creator: Point Cloud Mode

A point cloud is a set of camera shots, one per part of the car. When a player hovers a part in the garage menu, Garage flies the camera to that part's shot. Without one, Garage falls back to the garage's own shots or its default set, scaled to your car's size. They're fine. Yours will be better.

In game the banner calls this mode `Parts Capture`, and the rest of this wiki calls it Parts mode. Same thing.

---

## Before you start

- **Select the car in Location mode** (`G`). With no car selected, `Tab` skips this mode.
- **Register the car with VehicleCore** if the shots are for that car. GLC reads the car's schema for its slot list, and the shots get saved under the car's id, so they follow it to every garage.

A car with no schema still works. You get `<car> has no VehicleCore schema. Using the default part list, saved as this garage's cloud.` and the shots become the garage's own: used for any car at this garage that doesn't bring its own, scaled to its size. A schema with no categories gets the default list too, but those shots still belong to the car.

Park the car where you'd want it in a garage. Every shot is stored relative to the car, so the room doesn't matter much, but good lighting makes framing a lot less painful.

---

## The panel

| Row | What it shows |
|-------|--------------|
| Progress | `[current/total]` in the queue |
| Part ID | The slot id, which becomes the shot's `name` |
| Part Name | The slot's display name |
| Status | `Captured` or `Empty` |
| Captured | How many slots have a shot |
| Target | Distance to the focus point while you hold `X`, otherwise `--` |

The camera's own rows (speed, FOV, roll and so on) show above it.

---

## The capture queue

The queue always starts with four fixed slots:

| Slot | Used for |
|------|----------|
| `default` | The fallback shot for any part without its own. Capture this one whatever else you skip |
| `checkout` | Where the camera goes at checkout. The exploded view uses it too, unless the cloud has an `explode` shot |
| `showcase` | A name Garage reserves. Nothing flies there on its own yet |
| `stock` | Same |

After those come your car's slots, from the first of these that exists:

1. The `Slot()` calls in your car file (see [below](#slots-in-your-car-file)). Slots whose categories your car doesn't have are dropped, so slots copied from another car don't clutter the queue.
2. Every category in your schema, sorted by id.
3. GLC's built-in list of common slots (paint, bumpers, lights, wheels, interior and so on), when there's no schema or it has no categories.

---

## Navigating slots

| Key | Action |
|-----|--------|
| `E` | Next slot (wraps around) |
| `Q` | Previous slot (wraps around) |
| `T` | Jump the camera to this slot's stored shot: position, angle, roll and FOV |

`T` is how you check an old shot, or start from it and nudge. You get `Applied: <slot>`, or `No position stored for: <slot>` on an empty one.

---

## Capturing a shot

1. Pick the slot with `E` / `Q`.
2. Fly to a good angle for that part.
3. **Hold `X`.** A yellow ball shows the focus point: whatever's under the crosshair, up to 50 m away, or 3 m ahead if there's nothing there.
4. Scroll while holding `X` to push or pull the ball along your view. Each notch moves it 10% of the distance, or 2% with `Ctrl` held. Middle-click puts it back on the crosshair.
5. **Let go of `X`** to capture.

GLC stores the camera position, yaw, pitch, roll and FOV, says `Captured: <slot>`, and jumps to the next empty slot. Once everything is captured it stays put.

The focus point only gets saved if you scrolled it. It's for depth of field: with **Depth of Field** on, Garage keeps that point sharp. Without one, Garage focuses on whatever's in the middle of the shot, which is what the ball sits on anyway. So scroll only when the middle of the shot isn't the part, like a wheel shot that looks past the tire.

---

## Framing

Set these before you let go of `X`:

| Key | Action |
|-----|--------|
| Hold `R` + scroll | Roll |
| Hold `R` + middle-click | Reset roll |
| Hold `F` + scroll | FOV |
| Hold `F` + middle-click | Reset FOV |
| `L` | Gridlines: Off, Crosshair, Thirds, Cinematic |
| Scroll (nothing held) | Camera speed |
| Middle-click (nothing held) | Reset camera speed |

`F` is FOV here. In Location mode it's the bounding box, which catches everyone at least once.

Roll gets saved in whole degrees. Roll and FOV stay put when you switch to Paths, but Location, Audio and Door Card level the camera and put the FOV back.

---

## What's already there

Entering Parts mode fills the queue with what the car already has, in this order:

1. The cloud your car mod ships.
2. Your own saved copy, over the top of it.
3. When you're editing a saved garage, that garage's own shots, but only for slots nothing else filled.

You'll see `Loaded N positions`, or `Loaded N positions (M from this garage)` when the garage filled some. To redo a slot, go to it and capture again. The old shot is replaced and the others are left alone.

Shots the garage filled in count as yours from then on. Capture anything and they're saved with your car's set, so check them or capture over them.

Shots from another garage are moved onto your car where it sits now, so they line up. Move the car after capturing and the shots move with it.

Each car model you pick keeps its own set of shots until you load another garage. Pick a different car and you get its queue, pick the first one again and yours are still there.

---

## Slots in your car file

Slots decide which parts share a camera. They're `Slot()` calls in your car's `Build()`:

```swift
this.Slot(n"paint_body", "Body", [n"car_paint", n"car_secpaint", n"livery"]);
this.Slot(n"bumper_front", "Front Bumper", [n"bumper_front", n"splitter_front"]);
this.Slot(n"hood", "Hood", [n"hood"]);
```

- The id is the slot, and the `name` of its shot in the cloud.
- The list is the categories that use this shot. Open any of them in the garage and the camera goes here.
- The name is the label GLC shows. The full layout is in [Advanced Vehicle](Example-Advanced-Vehicle.md).

When a slot has no shot, Garage tries a related slot for well-known ids (`headlight` falls back to `bumper_front`, `spoiler` to `wing`), then `default`. So you don't need to capture everything, but each one you skip lands somewhere less specific.

---

## Saving

Press `Enter`. The Parts Capture line on the save screen lists each car with new shots (`12 of 31 shots for <car>`). **Save** writes them through Garage:

- A car with a schema: `red4ext/plugins/XUtils/data/Garage/vehicles/<vehicleId>/cloud.json`. It wins over the cloud your car mod ships.
- A car without one: the garage's own cloud, `garages/clouds/<garage id>.json` in the same folder.

Empty slots are left out, and a banner lists them (`Skipped: ...`). Only clouds you changed are written, so saving near a car you didn't touch doesn't copy its mod's shots into your folder.

To ship the shots with your car, use **Pack for Release** and copy `r6/scripts/<YourCarFolder>/data/cloud.json` out of the release folder. The [Guide](GLC-Guide.md#for-car-authors) walks through it.

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GLC-Location-Mode.md"><b>Location Creator: Location Mode</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GLC-Paths.md"><b>Location Creator: Paths Mode</b></a></td>
</tr></table>

<!-- page-nav:end -->

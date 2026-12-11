# Garage Location Creator: Location Mode

Location mode is the physical garage: where the car parks, which way it faces, the door, where V stands, how big a car fits and how close the player has to be. It's the mode GLC starts in, and the only one you strictly need.

Most keys here are "hold, aim, let go". While you hold, a reticle shows what you're aiming at. Hold the same key and middle-click to clear whatever it set.

---

## The panel

The Garage section shows what you've got so far:

| Row | What it shows |
|-------|--------------|
| Name | The garage's name once it has one, else `---` |
| Location | The district you started the garage in. It's the `region` players see next to the name |
| Coords | Deck x, y, z and (yaw). Live while you're moving the car |
| Vehicle | The selected car |
| Door Hash | The captured door, or `---` |
| Player Spawn | Spawn x, y, z and (yaw), or `Not set` |
| Enter Radius | In meters |
| Exit Radius | In meters |

---

## Selecting your vehicle

**Hold `G`, aim at the car, let go.**

A cyan reticle follows what you're aiming at while you hold. Let go and GLC takes the car under the crosshair (up to 100 m away) and says `Selected: <car>`, or `No Vehicle Found` if you missed.

### Why the car matters

- **It's the deck.** The car's position and heading become the garage's deck: where Garage parks the player's car, and which way it faces.
- **It's the measuring stick.** Space detection measures out from the car's box, and the shots in Parts mode are stored relative to it.
- **It unlocks Parts mode,** and Vehicle scope paths as long as the car is registered with VehicleCore.

Any car works for the location itself.

Hold `G` and middle-click to let go of the car (`Vehicle Cleared`). That only unpicks it. The deck, door and size limits stay where they are.

---

## Moving the car into position

**Press `M` to pick the car up. Press `M` again to put it down.**

While you're carrying it, the car follows your crosshair and sits on the first static surface it finds, up to the **Raycast Range** in Mod Settings (15 m by default). A cyan box shows its size. It stays level and keeps its heading until you scroll. With no car picked, `M` just says `No vehicle selected. Use Select first.`

| While carrying | Key | What happens |
|---|---|---|
| Turn | Scroll | 5 degrees per notch. Hold `Ctrl` for 0.5, hold `Shift` for 15 |
| Undo the turn | Middle-click | Back to the heading it had when you picked it up |
| Set distance | Hold `R` + scroll | 1 m per notch, 2 to 100 m. Only does anything when there's no floor under the crosshair |
| Reset distance | Hold `R` + middle-click | Back to the distance you picked it up at |

If the crosshair leaves the floor (over a gap, or past the Raycast Range), GLC says `Static surface lost. Hold R + scroll to adjust distance.` and highlights the car so you can still find it. Point back at a floor and it snaps down again.

Put it down facing the way a car would naturally park. You get `Vehicle Released`, and that spot and heading are the deck now.

**Experimental Mode** in Mod Settings lets the car stick to walls and ceilings while you carry it. Great for screenshots, no use for a garage.

---

## Bounding box and highlight

**`F`** toggles a cyan box around the car. Once you've measured the space, `F` shows or hides that box, its red markers and the car's box together, which helps when the screen gets busy.

**`H`** toggles a cyan see-through highlight on the car, handy when it's half inside a wall.

---

## Targeting the door

**Hold `T`, aim at the door or shutter, let go.**

You get `Door Captured: <hash>` or `Invalid Door`. Hold `T` and middle-click to clear it (`Door Hash Cleared`). No door, or a door you can't capture? Skip this. The garage works fine without one.

### Why the door matters

Garage opens the door when the player crosses the enter radius on the way in, so it's open by the time they get there, and closes it once they're out past the exit radius.

Only devices can be captured: animated gates, shutters, door panels. Plenty of doors in the game are plain meshes with nothing behind them. If you get `Invalid Door`, that's usually why, and no amount of aiming will fix it.

### The door pushes your radii out

Once a door is set, GLC keeps the radii door-safe:

- The exit radius has to reach at least 3 m past the door, measured flat from the deck. Any less and the door closes on the player's back as they walk out.
- The enter radius has to be at least 1 m bigger than the exit radius.

GLC raises them for you and says by how much (`Exit radius raised to 14.2 m so it sits past the door (door is 11.2 m from the deck)`), and you can't scroll below the minimum. It checks when you capture the door, move the deck, load a garage and save.

To check, it needs the door streamed in. If it isn't, saving warns `Door not loaded: exit radius not checked. Save again near the door.`

The door you pick here is also the one [Door Card mode](GLC-Guide.md#door-card-mode) snaps the card to.

---

## Setting the player spawn

**Hold `P`, aim at the floor, let go.**

This is where V stands while the garage is open. GLC aims at the floor, terrain and invisible walls, within the Raycast Range. While you hold, a yellow marker follows your aim: a pad on the floor, a post up to a ball at head height (1.6 m), and a view cone that matches V's field of view, so you can see roughly what V will see.

The marker starts out facing the way the camera faces. Scroll while holding `P` to turn it in 15 degree steps. Facing V towards the car usually looks best.

Hold `P` and middle-click to clear it (`Player Spawn Cleared`). Without a spawn, Garage puts V beside the car on whichever side they were nearer. That works, it's just less tidy.

---

## Detecting garage space

**Put the car down first, then tap `B`.**

GLC grows a box out from just outside the car, all five sides at once (left, right, front, back and up), 25 cm at a time. Each side is a solid slab swept outwards, so walls, beams, the wall above a door and pipes all stop it. A side stops when it touches something, or at the Raycast Range if there's nothing there. The floor starts 10 cm up so curbs and the floor pad don't count.

A yellow box shows the space it found. Small red spheres show what stopped it, so when a number looks wrong you can see what it hit. In Symmetrical you only get the tighter side of each pair, since that's the one that counts.

It only sees things the game gives collision to. A mesh without any (some hanging cables are like that) is invisible to it, so check the box against the room.

Tap `B` again with the car in the same spot and it doesn't measure again, it just shows the last result. Move the car and it does. A car that's still streaming in gets `Vehicle still loading, try again`, and one you're carrying gets `Place the vehicle first`.

### Symmetrical or Full

Hold `B` and scroll to switch. The banner says which one you're on.

| Mode | Width (and length) | When to use it |
|------|-------------------|----------------|
| Symmetrical (default) | Double the tighter side. 3 m to the left wall and 4 m to the right gives 6 m | The car isn't centered and you don't want to move it. Safe and a bit stingy |
| Full | The whole gap. 3 m plus 4 m gives 7 m | You want every bit of the room |

Full assumes the car sits in the middle of the gap, so it drops a yellow target on the floor at the gap's center. Carry the car (`M`) to within 0.5 m of it and it snaps to the center (`Snapped to center`). Put it down and tap `B` again so the numbers match the new spot.

### Fine-tuning

| Hold + scroll | Adjusts | Per notch |
|---------------|---------|-----------|
| `X` | Width | 0.5 m (0.25 m each side) |
| `Y` | Length (the hint calls it Depth) | 0.5 m (0.25 m each end) |
| `Z` | Height | 0.25 m |

Hold `B` and middle-click to throw the detection away. That removes the size limits too.

Load a garage that already has limits and the box shows those, so you can fine-tune them without measuring again.

### Why size limits matter

The detection sets the garage's width, length and height limits. When a player brings a car that's too wide, long or tall, Garage turns it away with its sizes listed (`Too big for this garage: width 2.31 m (max 2.20 m)`), unless they turned off **Enforce Garage Size Limits** in XOS. Better than a truck parked halfway through the back wall.

Height is measured from the deck up to the lowest thing overhead. Skip detection entirely and there are no limits: any car fits.

---

## Proximity radii

Hold `I` and scroll for the enter radius, `O` and scroll for the exit radius. Each notch is 0.5 m, and neither goes below 1 m. A green sphere around the deck shows the radius while you scroll. Turn on **Show 2D Radius Indicator** in Mod Settings if you'd rather see a disc on the ground too.

A new garage starts at 15 m enter and 5 m exit.

| Radius | What Garage does with it |
|--------|--------------------------|
| Exit | The garage itself. The player can open the garage from anywhere inside it, and that's where the prompt shows. Walking out counts as leaving, and with a door it closes behind them. Garage looks for the car inside 80% of it (never under 2 m) |
| Enter | The outer ring. With a door, crossing it on the way in opens the door. It's where the [door card](GLC-Guide.md#door-card-mode) rises, and how GLC spots which garage you're standing in when you start |

Without a door or a card, the exit radius is the one that counts. With a door, keep the enter radius comfortably bigger. GLC enforces the minimums above anyway.

---

## Gridlines

**`L`** cycles the guide overlay: Off, Crosshair, Thirds, Cinematic (2.39:1 bars). It works in every mode and matters most when framing shots. **Guideline Thickness** and **Guideline Opacity** are in Mod Settings.

---

When it's ready, press `Enter` and save. How the save screen works is on the [Guide](GLC-Guide.md#saving).

<!-- page-nav:start -->

---

<table width="100%"><tr>
<td width="50%" align="left" valign="top" nowrap><sub>&lsaquo;&nbsp; Previous</sub><br><a href="GLC-Guide.md"><b>Location Creator: Guide</b></a></td>
<td width="50%" align="right" valign="top" nowrap><sub>Next &nbsp;&rsaquo;</sub><br><a href="GLC-Point-Cloud.md"><b>Location Creator: Point Cloud Mode</b></a></td>
</tr></table>

<!-- page-nav:end -->

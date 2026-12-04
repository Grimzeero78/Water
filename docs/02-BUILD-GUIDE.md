# 02 - Build Guide

The one and only build guide - plain Markdown, so it reads directly on GitHub,
including on phones where PDF previews often fail. Print settings match
`TapTamer.scad` and the six files in `stl/`.

![Exploded view - front](images/exploded-front.png)
![Exploded view - side](images/exploded-side.png)

## How the build works

Seven phases, in the order a real plumber would do them. Each phase ends with a
**check** - do not move on until the check passes. Total bench time is about
**2-3 hours** plus one day of printing and one night of epoxy cure. No machining,
no lathe, no special tools: if you can change a tap washer, you can build this.

Realism note: TapTamer copies the architecture of a real pillar tap. Water comes
from the **wall supply**, through an **isolating (angle) valve** and a **braided
flexible hose** to the tap's **G1/2 tail**, exactly like the tap you have now.
The only difference is what sits inside the head: instead of one washer-on-a-spindle,
there are two valves in series and two oil dashpots that close the water for you.

---

## Phase 0 - Shop once (one trip, about 15 minutes in the shops)

**Plumbing aisle** (any hardware shop - ask for *"parts for a 1/2-inch pillar tap"*):

| Item | Exact spec | Qty |
|---|---|---|
| Brass tail insert | G1/2 (1/2" BSP) brass insert, or a short 1/2" brass tank-connector tail | 1 |
| Tap fixing kit | 1/2" **brass back-nut + top-hat (C) washer** | 1 kit |
| Isolating valve | **1/2" x 1/2" angle valve** (quarter-turn, chrome) - skip if one is already under your basin | 1 |
| Flexible hose | **1/2" BSP x M10 braided tap connector**, 300-500 mm - or reuse the hose already on your old tap | 1 |
| Tap washers | 19 mm OD x 12 mm ID (the standard 1/2" washer size) | 2-3 |
| PTFE tape | 12 mm thread tape | 1 roll |
| Epoxy putty | Potable-water-rated: J-B Weld WaterWeld, PC-Plumbing or equivalent (NSF/WRAS wording on the pack) | 1 stick |

**Hobby / RC shop:**

| Item | Exact spec | Qty |
|---|---|---|
| Silicone shock oil | **350 cSt** (RC damper oil; Tamiya #350 or any brand) | 1 small bottle |
| Closing spring | Compression spring **12 mm OD x 1.2 mm wire x 45 mm long**, ~30 N | 1 |
| Nitrile O-rings | To suit the dashpot pistons (from an O-ring assortment pack) | a few |

**Fasteners / consumables:** 3 x **M3 x 10 mm** screws with washers; silicone grease.

**Check:** every row above is on the bench before you start printing.

---

## Phase 1 - Print the parts (about a day)

PETG (it tolerates hot water and constant damp), 0.2 mm layers, 4 walls for all
wet parts. Nozzles: standard 0.4 mm.

| STL file | Part | Supports | Notes |
|---|---|---|---|
| `1_wet_body.stl` | Tail + flange + **plain column** + head drum + gooseneck spout + the head lid (prints beside the body) | Spout arc, tail | The column is empty on purpose - do not put anything inside it |
| `2_knob.stl` | Dome knob with square socket | No | Ream the square socket crisp |
| `3_limiter.stl` | Flow limiter: seat ring + needle cone + square drive rod, one piece | No | Light film of silicone grease on the cone seat |
| `4_poppet.stl` | Poppet disc + tube stem + flange | No | Face the disc with a 19 x 12 mm washer (Phase 3, step 4) |
| `5_dashpot_short.stl` | Short dashpot: tube + piston + orifice cap | No | Orifice opens to ~1.8 mm |
| `6_dashpot_long_latch.stl` | Long dashpot + latch lever + rocker lever | No | Orifice opens to ~1.1 mm |

**Check:** all six parts off the printer, holes open, no stringing inside the
head drum or the dashpot tubes. Scrub the parts in warm soapy water and dry them
- epoxy and silicone oil will not bond to greasy prints.

---

## Phase 2 - Make the tail a real G1/2 fitting (30 minutes work, overnight cure)

The printed tail gets a solid brass G1/2 insert, so the connection under the
basin is metal-on-metal, same as a bought tap. G 1/2 measures **20.955 mm across
the threads, 14 threads per inch (pitch 1.814 mm)** - the thread your back-nut
and braided hose already expect.

1. Dry-fit the brass insert into the tail's printed bed. It should bottom out
   with the G1/2 thread facing down, ready to receive the back-nut.
2. Knead the epoxy putty until one uniform colour. Push it into the bed and
   around the insert; squeeze out the excess; smooth the seam with a wet finger.
3. Align the insert square to the tail so the fitted tap points straight up.
4. Leave it to cure **24 hours** before it touches water (most putties: handle
   in 1 hour, full cure overnight - check your pack).

**Check:** the insert does not twist when you try to turn it with a spanner,
and the G1/2 thread runs clean when you test-thread the back-nut onto it.

---

## Phase 3 - Assemble the head cartridge (45-60 minutes)

Everything happens inside the head drum - the column stays a plain water tube.
This is the whole mechanism, on your bench:

1. Drop the **flow limiter** (3) onto its spot on the chamber floor. Its square
   drive rod must point straight up.
2. Fit the two **dashpots** (5, 6) to their bosses on the drum wall. Fill each
   tube about 70% with **350 cSt silicone oil**, then slide the piston in slowly
   (tilt it so air escapes, no air pocket) and cap it.
3. Open the orifices with the needle from the oil bottle or a 3 mm drill bit
   turned by hand: about **1.8 mm** for the short dashpot, about **1.1 mm** for
   the long one. Wider = faster close, narrower = slower.
4. Face the **poppet** (4): press a 19 x 12 mm washer into the disc recess,
   PTFE/rubber face down.
5. Stand the **closing spring** on the limiter stem.
6. Lower the **poppet** onto the spring, washer face down. The spring pushes it
   up against its seat - this is the valve that actually closes the water.
7. Fit the **head lid**: its seat ring is the poppet's seat, its boss guides the
   poppet stem, its pivot carries the rocker/latch. Drive the 3 x M3 screws in.
8. Press the **knob** (2) onto the square drive rod.
9. One drop of silicone grease on the limiter cone seat and the poppet stem.

**Check (all with no water connected):**
* Turn the knob - it clicks position by position and the limiter cone rises/sinks
  on its seat. At fully closed the cone sits hard on the seat.
* Press the knob down - the poppet lifts, and it springs straight back up.
* Pull the knob up - the latch catches and holds it; after a few minutes (or if
  you nudge the long dashpot's piston) the latch releases and the poppet drops shut.
* Look down the open tail: the column is empty except the limiter's stem above it.
  Nothing but water ever travels down there.

---

## Phase 4 - Fit it - swap the old tap (10-15 minutes)

It is a complete replacement tap, so fitting is exactly what your old tap went
through, using the same parts sold in every plumbing aisle:

![The three fitting steps](../guide-assets/d3_install.png)

1. **Isolate the water**: close the angle valve under the basin (or the stop-cock).
   Open the old tap to release pressure in the pipe.
2. Unhook the old tap's flexible hose from the tail, undo its **back-nut** under
   the basin (basin wrench for tight corners), lift the old tap out. Bucket + cloth
   for the dribble.
3. (If there is no angle valve yet, fit your 1/2" x 1/2" one on the supply pipe now -
   PTFE tape on the thread. This is also what makes future servicing a 2-minute job.)
4. Feed TapTamer's G1/2 tail through the **same 35 mm basin hole**.
5. Under the basin: slide on the **top-hat washer**, then the **brass back-nut**;
   tighten with a spanner - hand-tight plus a quarter turn, no more.
6. PTFE tape on the tail thread, connect the **braided hose** (1/2" BSP x M10) to
   the tail, other end to the angle valve. Hand-tight plus a quarter turn.
7. **Dry test before water**: turn the knob fully back to zero (LOCK) - press and
   pull all you like, nothing may move water. Turn to half - press: you should
   feel the dashpot resistance and see the poppet close by itself in about 8 s.

**Check:** every joint dry after 10 minutes of tissue-paper under it, knob does
its three gestures, no tools left in the basin.

---

## Phase 5 - Commission it (2 minutes)

1. Open the angle valve slowly. Check the base and hose for drips first.
2. **Interlock proof**: turn fully to zero, press - nothing may come out. That is
   the safety working: turning alone never opens water.
3. Turn to about half, press again: water runs and **must close by itself in
   about 8 seconds**. Too fast? Trim the short dashpot's orifice narrower with
   the needle. Too slow? Open it slightly. Remember: wider = faster, narrower = slower.
4. **Pull** up for the wash and time it: it should bleed itself shut in about
   **3 minutes**. Trim the long dashpot's orifice the same way.
5. Turn fully back to zero: **LOCK**. Press all you like - nothing comes out.

**Check:** one full week of use where every run ended closed without you turning anything off.

---

## Phase 6 - Service it (once a year, 10 minutes at the sink)

Everything serviceable lives in the head, so servicing is one lid - the wall
valve, hose and back-nut are never touched.

1. Close the **angle valve** under the basin (that is what it is for).
2. Undo the **3 x M3 lid screws**, lift the whole cartridge onto a cloth.
3. Hold each dashpot over a jar, pull its piston out, pour the old oil away.
4. Refill both tubes with fresh **350 cSt silicone oil**, refit pistons with the
   same tilt trick (no air pocket), cap them.
5. If the poppet's washer face looks flattened or cut, press in a fresh
   **19 x 12 mm** washer.
6. One drop of silicone grease on the limiter cone seat and the poppet stem.
7. Drop the cartridge back in, drive the 3 screws, open the angle valve.

**Check:** press-rinse closes in ~8 s, pull-wash in ~3 min (Phase 5, steps 3-4
again if the times drifted), and tissue paper under every joint stays dry.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Weep past the poppet while closed | Disc face not sealing on the seat ring | Re-face with a fresh 19 x 12 mm washer, re-lap the seat with silicone grease |
| Rinse closes in 2 s | Short dashpot orifice too wide | Plug with a touch of melted filament, re-drill ~1.8 mm |
| Wash runs past 3 min | Long dashpot orifice too wide | Same, target ~1.1 mm |
| Knob turns but limit does not change | Square socket worn | Ream the socket, or print the knob again at 100.3% X/Y |
| Drip at the tail/back-nut | PTFE tape insufficient or back-nut loose | Re-tape (5-6 wraps, clockwise), re-tighten a quarter turn |
| No water at all, ever | Supply angle valve closed, or you are still in LOCK | Check under the basin; turn the knob off zero |

## Numbers worth knowing when you test

* US law (EPAct 1992, as updated) caps kitchen/lavatory faucets at
  **2.2 gpm = 8.3 L/min** - TapTamer's full-open rate (8 L/min in the
  simulator) is set just under that.
* EPA WaterSense labels lavatory faucets at **1.5 gpm = 5.7 L/min** - which is
  exactly what the simulator's default 50% limit gives you.
* A tap left running wastes **over 6 L/min** (UK water industry figure); a
  dripping tap wastes **at least 5,500 L/year**. TapTamer's worst case is one
  self-closing wash.

Sources for every number: [04 - Facts and Sources](04-FACTS-AND-SOURCES.md).

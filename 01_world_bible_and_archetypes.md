# 01 — World Bible & Worldbuilding Archetypes

> **Craft Frameworks Applied:** *The Game Narrative Toolbox* (Ch. 3 — World Overview Template, Micro-to-Macro Worldbuilding, Environmental Storytelling, Negative Space), *The Art of Game Design* (Lens of the World, Lens of Indirect Control), Structural Worldbuilding Archetypes.

---

## 1. Worldbuilding Archetype Stack

Rather than inventing an isolated biome with tacked-on lore, the world of **Crash Camp** fuses **three structural worldbuilding archetypes** so the physical environment actively mirrors the psychological plot:

| Worldbuilding Archetype | Manifestation in Crash Camp | Psychological / Gameplay Purpose |
| :--- | :--- | :--- |
| **1. The Besieged Micro-World** | **The Campfire Circle** — a tiny ring of amber warmth pressed inward by -25°C dark, wind, hunger, and paranoia. | Forces constant triage and human friction; shrinking visibility makes every rustle in the pines feel threatening. |
| **2. The Fallen / Scarred Place** | **The Kestrel Basin** — an unmapped sub-Arctic valley littered with weathered timber cuts, old surveyor cairns, and the frozen remains of **Charter 218**. | Turns exploration into archaeological storytelling; players deduce the valley's dark history from silent physical remains before anyone explains it. |
| **3. The Utilitarian Corporate Shadow** | **Halcyon Boreal Logistics & Vanguard Recovery** — the invisible mainland bureaucracy whose ledgers, waivers, and "zero-witness protocols" reach into the wilderness via radio static and rotor blades. | Provides the human conspiracy engine; contrasts the raw physical honesty of snow and fire against cold institutional erasure. |

---

## 2. Micro-to-Macro World Architecture (*Game Narrative Toolbox*, Ch. 3)

Crash Camp uses **Bottom-Up (Micro-to-Macro) Worldbuilding**: the player starts face-down in a 40-meter snow clearing and gradually pieces together the wider industrial machinery through physical evidence.

### A. The Macro World (Outside the Basin — Implied, Never Visited)
- **Halcyon Boreal Logistics (HBL):** A privately held northern infrastructure and deep-geothermal extraction conglomerate operating remote sub-Arctic sites under lax provincial oversight.
- **Station 9 (Boreal Borehole):** HBL's flagship winter extraction site 180 km north of the Kestrel Basin. Fourteen months before the game begins, management bypassed seismic casing tolerances to hit Q4 extraction milestones. The resulting **Thaw Breach** collapsed Borehole 9, killing 11 technicians and leaking heavy-metal brine and methane into a protected regional watershed. HBL classified the event as a *"natural permafrost slip"* and sealed the site for winter decommissioning.
- **Whitepine Strip:** A privately leased gravel airstrip servicing northern contractors, lightly staffed and outside continuous civil air-traffic radar coverage.
- **Vanguard Recovery Group:** An off-books corporate risk-mitigation and "asset continuity" firm retained by HBL's legal counsel. Vanguard manages sensitive freight transfers, silences audit anomalies, and operates **The Quiet Corridor**—routing inconvenient cargo or witnesses on unmonitored winter charters across the Kestrel Basin dead-zone.

### B. The Micro World (The Kestrel Basin — Playable Geography)
A 14-kilometer glaciated alpine trough ringed by jagged magnetite-rich ridges in the deep northern interior.

```mermaid
flowchart TD
    Z1["Zone 1: Crash Clearing (South Basin Floor)"] --> Z2["Zone 2: Timberline & Blood Trail (Dense Spruce)"]
    Z2 --> Z3["Zone 3: Frozen River Gorge & Overhang"]
    Z3 --> Z4["Zone 4: The Old Camp (Charter 218 Remains)"]
    Z4 --> Z5["Zone 5: Pine Hollow (Permanent Crash Camp)"]
    Z4 --> Z6["Zone 6: Repeater Ridge (Solar Mast)"]
    Z5 --> Z7["Zone 7: Relay Outpost 4 (Kestrel Shoulder)"]
    Z6 --> Z7
    Z7 --> Z8["Zone 8: Kestrel Saddle (Extraction Ridge & 121.5 MHz Mast)"]
```

| Zone | Physical Feel & Visual Identity | Narrative Role | Negative Space (For Level Design Expansion) |
| :--- | :--- | :--- | :--- |
| **1. Crash Clearing** | Gouged snow furrow, sheared fuselage of Tail N-402HB, tilted port wing, smoking turbine, scattered luggage. | Act I–II opening anchor; shifts from horror (night) to forensic crime scene (daylight). | Side debris pockets, tail-section hollow, ridge overlooks for optional personal-effect clues. |
| **2. Timberline Pines** | Tight black-spruce corridors, knee-deep powder, broken branches, amber wind-drift snow. | Act II tracking ground; introduces navigation by tracks, blood, and sound. | Animal dens, windfall shelters, alternate game trails for scavenging wood/rations. |
| **3. Frozen River Gorge** | Blue-black shelf ice over rushing sub-glacial meltwater, granite overhangs, treacherous crossings. | Act III & VI natural barrier; first meeting with Tom; tests physical vulnerability. | Ice caves, frozen logjams, washed-down debris from upstream Charter 218. |
| **4. The Old Camp** | Collapsed olive-drab canvas tent, rusted food tins stacked neatly in threes, faded survey flagging, dead fire ring. | Act III emotional gut-punch; proves Charter 218 survivors lived here for 19 days. | Hidden cairn cache containing Hannah Mercer's sketches and bearing notches. |
| **5. Pine Hollow (Crash Camp)** | Natural windbreak amphitheater of tall evergreens; player-fortified lean-to, woodpile, hooded low-smoke firepit. | Act IV living hub; shifts survival from solo grit to community management & campfire paranoia. | Expandable craft/storage plots, perimeter watch posts, individual survivor sleeping corners reflecting personality. |
| **6. Repeater Ridge** | Wind-scoured granite shelf with a leaning 1990s VHF solar repeater box and snapped guy-wires. | Act III Act-Turn; where Jun helps decode Vanguard's sweep transmission. | Line-of-sight panorama overlooking the whole valley (visually foreshadows Relay Outpost 4's distant red obstruction light). |
| **7. Relay Outpost 4** | Corrugated steel meteorological relay bunker bolted into dark granite; diesel tank, frost-rimmed bulkhead door, cramped archive bay, radio console. | Act V truth chamber; stripped of sci-fi cliches—smells of cold oil, wet wool, and paperwork. | Locked maintenance shed, generator annex, roof antenna catwalk. |
| **8. Kestrel Saddle** | Exposed knife-edge alpine pass above the treeline; old weather mast retrofitted for 121.5 MHz high-band broadcast. | Act VI climax (The Final Night & Dawn Extraction); full visual echo of Scene 02's lone fire, now defending a whole group. | Rock windbreaks, defensive fire pits, flare drop zone. |

---

## 3. Rules of the World (Internal Logic & Mechanical Synergy)

Every game mechanic in *Crash Camp* has an airtight diegetic rule inside this world:

1. **The Magnetite Dead-Zone Rule (Comms & Beacon Logic):**
   Heavy iron-ore veins in Kestrel Ridge scatter standard low-wattage VHF and obstruct low-angle satellite handshakes from the basin floor. Standard emergency beacons (ELTs) cannot reach civilian Coast Guard relays from the crash clearing—*only* a high-gain receiver sitting on the ridge (**Relay Outpost 4**) can catch them. That is why Flight 402's beacon pinged `CHANNEL V-4` (Vanguard's ridge relay) instead of Search & Rescue.
2. **The Thermal Law (Fire & Visibility):**
   Night temperatures plunge to -28°C. Without fire, hypothermia is fatal within hours. However, smoke columns by day and open flames on exposed ridges by night are visible from aircraft at 4,000 feet. **Safe camps hide their smoke under dense pine canopy** (Act IV); **rescue camps burn openly on the ridge** (Act VI).
3. **The Weather Ceiling Rule (The Ticking Clock):**
   A stalled sub-Arctic storm front pins both civilian SAR and Vanguard's recovery chopper out of the valley for roughly **5 to 6 days**. The blizzard in Act IV is the storm's final violent surge; when the sky clears at the start of Act VI, **Vanguard's sweep helicopter is airborne.** That gives the entire campaign an organic, non-arbitrary deadline.
4. **The Manifest & Chain-of-Custody Rule:**
   Halcyon Boreal runs on obsessive bureaucracy—every crate has a stamped seal number, every passenger has a boarding coupon, every safety sign-off carries a printed initials stamp. That institutional paperwork is *both* how the company hides crimes and how the player proves them.

---

## 4. Historical Timeline ("Before Impact")

| Date / Window | Event | Traceable Evidence in the World |
| :--- | :--- | :--- |
| **3 Years, 6 Months Ago** | Cole Mercer (then a mid-level compliance auditor) signs **Waiver #HB-884**, clearing Halcyon's private charter vendor (*Kestrel Air*) despite overdue fuel-manifold inspections. | Carbon copy archived inside Relay Outpost 4's Corridor Ledger (Act V). |
| **3 Years Ago (Nov 2)** | **Charter 218** disappears crossing Kestrel Basin. On board: **Hannah Mercer** (26, junior hydrologist who flagged early Station 9 groundwater anomalies). Tomasz Kowalski had been paid a quiet bonus to sign off the aircraft's de-icing log. | Old Camp canvas shelter (Act III), Hannah's field journal (19 days of entries), stripped transponder in Outpost 4. |
| **3 Years Ago (Nov 21)** | Hannah reaches Relay Outpost 4 alone, discovers Vanguard's transponder log, records a final cassette tape, and attempts to hike Kestrel Saddle in whiteout conditions. She never makes it off the ridge. | Final cassette tape & snow-buried trail cairn on the ridge approach (Act V–VI). |
| **14 Months Ago** | **Borehole 9 Collapse ("The Thaw Breach")** kills 11 technicians and poisons the local watershed. HBL seals the site and begins quiet decommissioning. | Redacted incident memo in wreckage (Act II); unredacted assays inside Case 04-B (Act V). |
| **48 Hours Before Impact** | Dr. Mara Okafor takes the dead whistleblower's forged boarding slot and slips raw medical/toxicity assays into **Case 04-B**. Vanguard retains **David Halvorsen** to intercept Case 04-B via a staged forced landing near Outpost 4. Elena Vasquez is coerced into filing an off-corridor transponder plan. Jun Park sneaks onto the jump seat after overhearing a Vanguard frequency check. | Boarding coupons, tampered fuel-cutoff valve, Elena's carbon flight-plan slip, CVR audio. |
| **Day 0 — Nov 14, 21:40** | **Flight 402** enters the Kestrel whiteout. Halvorsen trips the sabotaged fuel cutoff—but unexpected crosswinds push the plane 9 miles south of Outpost 4 into the deep basin floor. **4 die; 6 survive.** | Scene 00 Prologue & Scene 01 Crash Clearing. |

---

## 5. Environmental Storytelling & Indirect Control Matrix (*Schell + Toolbox*)

Per `style_guide.txt` (*"The world is the primary interface"*) and Jesse Schell's **Lens of Indirect Control**, the world directs player attention and communicates lore without pop-up tutorials:

| Zone / Scene | Silent Environmental Storytelling Cue | Indirect Control Pull (Where It Leads the Player) |
| :--- | :--- | :--- |
| **Crash Clearing (Night)** | Flickering amber turbine embers; red pulsing LED on the dead beacon half-buried in snow; empty sheared metal bracket on seat 2B where Case 04-B was bolted. | Warm light pulls player from wreckage -> rations -> beacon -> treeline deadfall logs. |
| **Crash Clearing (Dawn)** | Cleanly scored brass fuel-cutoff fitting beside jagged torn aluminum; two divergent boot trails leaving the tail—one heavy & limping with blood drops, one brisk & clean heading north. | Blood trail draws player directly into Timberline Pines without a waypoint arrow. |
| **The Old Camp** | Three rusted ration tins stacked upside-down on a stump (universal old trail sign for *shelter/water*); 19 knife-notches carved into a spruce trunk; a cracked lens with a piece of red electrical tape on the strap (Hannah's signature fix). | Draws player into inspecting the tent interior and lining up the ridge sightline on Hannah's map. |
| **Pine Hollow Camp** | Each survivor's bedroll tells their truth: Tom sleeps gripping a wrench near the woodpile; Mara arranges bandages in strict clinical rows; Jun's corner is tangled with copper wire; Halvorsen's pack sits *packed and cinched* facing the exit trail; his boots lack the soot crust everyone else carries. | Attentive players notice Halvorsen's clean boots and pre-packed gear *two acts before* the reveal. |
| **Relay Outpost 4** | A fresh diesel drip under the generator (someone ran it within 48 hours); a row of four weathered aircraft tail-number tags nailed inside a locker—including `N-218KA` (Charter 218); Case 04-B sitting dry on a steel bench with zero snow melt beneath it. | Immediately confirms someone from *the crash* brought Case 04-B here intentionally. |

---
<!-- NAV_FOOTER -->
[← 00 — Narrative Pillars & Concept](./00_narrative_pillars_and_concept.md) &nbsp;|&nbsp; [Table of Contents](./README.md) &nbsp;|&nbsp; [02 — Characters & Archetypes →](./02_characters_and_archetypes.md)

# 03 — Master Story Architecture, Pacing & Foldback Structure

> **Craft Frameworks Applied:** *The Game Narrative Toolbox* (Ch. 5 — Foldback Structure, Critical Path vs. Golden Path, Pacing), *The Art of Game Design* (Jesse Schell — Lens of the Interest Curve, Lens of the Story Machine, Lens of the Obstacle), *Story* (Robert McKee — Scene Value Charges), *The Hero with a Thousand Faces* / *The Writer's Journey* (Mythic Spine).

---

## 1. Macro Structural Spine (Prologue + 6 Acts / 19 Scenes)

The rewritten campaign retains full drop-in compatibility with Crash Camp's modular 6-Act / 19-Scene engine architecture (`project_requirements.txt`), while transforming every act into a distinct **psychological escalation**:

| Act | Title | Mythic Stage (Campbell/Vogler) | Core Dramatic Shift |
| :--- | :--- | :--- | :--- |
| **Act 0** | **Prologue: The Storm** | Ordinary World Shattered | False normalcy -> Sudden sabotage disguised as weather |
| **Act I** | **The Crash** *(Scenes 01–02)* | Crossing the First Threshold | Shock & survival -> False hope of rescue (`CHANNEL V-4`) |
| **Act II** | **Stranded** *(Scenes 03–05)* | Road of Trials Begins | Solo grit -> Forensic doubt & first fragile human trust |
| **Act III** | **The Forest** *(Scenes 06–08)* | Approach to the Inmost Cave | "When does rescue come?" -> "Who is hunting our fire?" |
| **Act IV** | **The Settlement** *(Scenes 09–11)* | Tests, Allies & Enemies | Building shelter -> Campfire paranoia & blizzard betrayal |
| **Act V** | **The Truth** *(Scenes 12–14)* | The Ordeal & Seizing the Sword | Discovering Relay Outpost 4 -> Every mask ripped off |
| **Act VI** | **The Escape** *(Scenes 15–19)* | The Road Back & Resurrection | Full circle to *The Last Fire* -> Earned reckoning & choice |

---

## 2. Jesse Schell's Interest Curve Blueprint

Per *The Art of Game Design*, continuous high intensity exhausts the player while flat stretches bore them. Crash Camp's tension follows **deliberate rising waves**—pairing intense survival/confrontation peaks with eerie, intimate valleys of discovery and campfire conversation:

```mermaid
xychart-beta
    title "Crash Camp — Narrative & Emotional Interest Curve (Scenes 00 to 19)"
    x-axis ["S00","S01","S02","S03","S04","S05","S06","S07","S08","S09","S10","S11","S12","S13","S14","S15","S16","S17","S18","S19"]
    y-axis "Tension / Emotional Intensity (1-10)" 1 --> 10
    line [8, 6, 7.5, 4.5, 5.5, 7, 5, 6.5, 8.2, 4.8, 6.8, 9, 6.5, 8, 9.5, 6, 7.8, 9.8, 8.5, 7.5]
```

**Key Pacing Valleys (Essential Breathing Room):**
- **Scene 03 (Morning After):** Quiet sunlit snowfall after Scene 02's desperate fire-tending—lets dread seep in through forensic silence.
- **Scene 07 (The Old Camp):** Slow, mournful archaeology—no timer, just snow, rusted tins, and Hannah's journal.
- **Scene 09 (Establishing Camp):** Grounded, tactile warmth of building Pine Hollow—so the player *cares* about the home before Act IV's paranoia and storm tear into it.
- **Scene 15 (Build the Way Out):** Focused, purposeful preparation after Act V's devastating emotional blowout—rallying surviving allies for one final climb.

---

## 3. Foldback Narrative Structure & Persistent Flag System (*Toolbox*, Ch. 5)

To deliver deep player agency without unbuildable branching explosion, Crash Camp uses a **Foldback (Diamond) Structure**. Choices meaningfully shift **5 Persistent `GameState` Narrative Flags** that alter dialogue, camp status, Act V confrontation dynamics, and Act VI ending eligibility—while folding cleanly into each major Act set-piece.

```mermaid
flowchart TD
    S02["Act I: Beacon Pinged on V-4"] --> S05{"Scene 05: Meet Mara"}
    S05 -->|"Share & Trust"| F1["Flag: Trust_Mara +1"]
    S05 -->|"Interrogate / Withhold"| F2["Flag: Trust_Mara -1"]
    F1 --> S08["Act III: Repeater Intercept (Vanguard Sweep)"]
    F2 --> S08
    S08 --> S11{"Scene 11: Blizzard Betrayal"}
    S11 -->|"Save Injured Tom & Fire"| F3["Flag: Camp_Cohesion +1"]
    S11 -->|"Chase Silhouette in Storm"| F4["Flag: Early_Suspect_Dax = true"]
    F3 --> S14{"Scene 14: Outpost 4 Reckoning"}
    F4 --> S14
    S14 -->|"Confess Waiver #HB-884 Publicly"| F5["Flag: Cole_Confessed = true"]
    S14 -->|"Hide Waiver / Deflect"| F6["Flag: Cole_Confessed = false"]
    F5 --> S17["Act VI: The Final Night (Kestrel Saddle)"]
    F6 --> S17
    S17 --> S19{"Scene 19: Final Decision + Flags"}
    S19 --> EA["Ending A: Quiet Extraction"]
    S19 --> EB["Ending B: Burn the Ledger"]
    S19 --> EC["Ending C: Off the Manifest"]
    S19 --> ED["Ending D: The Last Watch"]
```

### Core Persistent Narrative Flags (For Future `GameState` Integration)
| Flag Name | Type | What Drives It | Downstream Payoff |
| :--- | :--- | :--- | :--- |
| `Camp_Cohesion` | Integer (-3 to +5) | Ration sharing, Tom's rescue in storm, transparent leadership, resolving camp disputes | Determines whether survivors work seamlessly in Act VI and whether anyone refuses to board or breaks rank |
| `Cole_Confessed` | Boolean | Whether Cole publicly owns signing Waiver #HB-884 in Scene 14 | Unlocks Tom's full forgiveness and enables the strongest version of **Ending B (Burn the Ledger)** |
| `Case_04B_Status` | Enum (`INTACT`, `COPIED`, `BURNED`, `ABANDONED`) | Player choices in Scenes 12, 15, and 19 | Gates **Ending A** vs **Ending B** and changes how Mara and Halvorsen react |
| `Halvorsen_Fate` | Enum (`RESTRAINED`, `EXILED`, `KILLED`, `ESCAPED`) | Act V climax confrontation (Scene 14) | If `ESCAPED`, Vanguard's ground sweep reaches Kestrel Saddle faster in Scene 17, increasing pressure toward **Ending D** |
| `Hannah_Closure` | Integer (0 to 3) | Finding Hannah's goggles/journal (S07), cassette tape (S13), and ridge cairn (S16) | Unlocks Cole's deepest internal lines and shifts emotional framing of all 4 endings |

---

## 4. Master Scene-by-Scene Beat Sheet (19 Scenes + Prologue)

Every scene specifies its **McKee Value Charge Turn** (what emotional/dramatic truth flips), **Critical Path** (mandatory progression), **Golden Path** (intended investigative arc), and **Optional Environmental Lore**.

---

### ACT 0 — PROLOGUE: THE STORM

#### Scene 00 — Flight 402
- **Location / Weather:** Cabin interior of twin-turboprop Tail `N-402HB`; screaming blizzard night.
- **Value Charge:** *Controlled Routine (+) -> Catastrophic Betrayal (-)*
- **Critical Path:** Brief playable/cinematic prologue. Cole checks the bolted steel latches on **Case 04-B** beneath seat 2B. Through flickering cabin lights, he glances across the aisle: Dr. Mara gripping her coat tightly, Elena biting her thumbnail, Jun muttering over a handheld scanner, and a calm stranger (**Halvorsen**) stepping out from the cockpit bulkhead seconds before Engine 1 dies—not sputtering from ice, just *clicking silent*.
- **Golden Path Hook:** Plants two silent visual clues players won't understand until Act V: Halvorsen's hand wiping dry grease from his cuff, and the cockpit warning light reading `PORT FUEL CUTOFF — MANUAL`.

---

### ACT I — THE CRASH *(Solo Survival & False Hope)*

#### Scene 01 — The Crash
- **Location / Weather:** Crash Clearing (South Basin Floor); nightfall, snow drifting across smoldering aluminum.
- **Value Charge:** *Disoriented Helplessness (-) -> Grim Determination (+)*
- **Critical Path:** Wake beside the sheared fuselage. Salvage emergency rations and cockpit medkit (discovering Captain Bell dead at the yoke). Inspect the half-buried Emergency Beacon—battery dead, requires thermal/crank charge.
- **Golden Path Discovery:** Seat 2B's steel retaining bracket is **unbolted, not snapped**—**Case 04-B is already gone.**
- **Optional Lore:** Cracked cabin boarding stub stamped *WHITEPINE STRIP — UNSCHEDULED CHARTER*.

#### Scene 02 — The Last Fire
- **Location / Weather:** Crash Clearing; deep sub-zero night (-26°C).
- **Value Charge:** *Imminent Death (-) -> Fragile Relief (+)* -> *Subtle Uncanny Doubt (-)*
- **Critical Path:** Gather fallen spruce logs from the dark treeline, keep the campfire roaring against freezing gusts, and hold beacon power at peak until transmission locks.
- **Climax / Ending Beat:** Pale gray sunrise breaks. Beacon screen flashes: `SIGNAL ACKNOWLEDGED — CHANNEL V-4`. No civilian SAR acknowledgment code (`121.5`), just `V-4`. Silence returns. No rotor blades.

---

### ACT II — STRANDED *(Forensic Doubt & First Human Friction)*

#### Scene 03 — Morning After
- **Location / Weather:** Crash Clearing; stark blue-white dawn, eerie silence.
- **Value Charge:** *False Hope of Rescue (+) -> Chilling Suspicion (-)*
- **Critical Path:** Investigate the wreckage in daylight. Retrieve the soaked **Flight Manifest** (lists 8 passengers—Wait: seat 4A is listed as *S. Alverez, Male*, yet Cole saw a woman sitting there; Jun isn't listed at all). Inspect the sheared port engine—the brass fuel line wasn't torn by trees; it shows **clean file/cutter scoring**.
- **Golden Path Hook:** Spot two sets of boot tracks leaving the wreckage: one erratic, limping trail speckled with crimson drops heading east into Timberline; a second crisp, heavy tread heading north toward the ridge.

#### Scene 04 — Search for Survivors
- **Location / Weather:** Timberline Pines; overcast, wind-driven spindrift.
- **Value Charge:** *Isolation (-) -> Urgent Pursuit (+)*
- **Critical Path:** Follow the bloodied trail through dense snowbound spruce, navigating windfalls and maintaining body heat.
- **Golden Path Discovery:** Recover a torn orange parka snag and a dropped **Halcyon Boreal Medical ID** reading *DR. M. OKAFOR — STATION 9*—a name nowhere on Flight 402's manifest.
- **Optional Lore:** Fresh axe-blazes from *years* ago partially healed into old spruce bark (foreshadowing The Old Camp).

#### Scene 05 — The Other Survivor
- **Location / Weather:** Spruce Windfall Hollow; dusk falling.
- **Value Charge:** *Suspicious Standoff (-) -> Fragile Alliance (+ or Tense Truce)*
- **Critical Path:** Find **Dr. Mara Okafor** propped against deadfall with a splinted ankle, guarding an aluminum trauma kit. First major branching dialogue: **Share rations & splint properly / Confront her forged manifest name first / Demand to know who took Case 04-B.**
- **Narrative Turn:** Mara reveals the first piece of the wider truth—Flight 402 wasn't a routine transfer, and whoever walked out with Case 04-B knew exactly what was inside. Survival is no longer just calories; it is **people**.

---

### ACT III — THE FOREST *(We Are Not the First)*

#### Scene 06 — Into the Forest
- **Location / Weather:** Frozen River Gorge & Granite Overhang; biting midday wind.
- **Value Charge:** *Fragile Duo (+) -> Hostile Gatekeeper (-) -> Earned Cooperation (+)*
- **Critical Path:** Moving away from the exposed clearing, Cole and Mara cross shelf ice along the gorge following faint woodsmoke. They encounter **Tomasz "Tom" Kowalski** holed up under a rock ledge with salvaged aircraft tools. Tom acts as a classic **Threshold Guardian**—hostile, hoarding tools, refusing to share fire with "Halcyon suits."
- **Golden Path Beat:** Cole must win Tom over via practical action (hauling dry driftwood / helping Mara treat Tom's frostbitten hand) and sharp dialogue. The instant Tom hears *"Cole Mercer,"* his face hardens—he lets them stay, but says nothing yet about *why* he knows that name.

#### Scene 07 — The Old Camp
- **Location / Weather:** Sheltered Cedar Clearing upstream; quiet, heavy snowfall *(Pacing Valley)*.
- **Value Charge:** *Present Survival (+) -> Haunted Past / Devastation (--)*
- **Critical Path:** Following old tree blazes, the trio uncovers a collapsed 3-year-old olive canvas camp buried in snowdrift: rusted tins stacked in threes, 19 tally marks carved into spruce bark, a hand-drawn ridge map, and a pair of cracked ski goggles held together with **red electrical tape**.
- **Emotional Gut-Punch:** Inside a waterproof pouch lies **Hannah Mercer's field journal** from **Charter 218**. Cole realizes his sister didn't die on impact—she survived here for 19 days, saw a red obstruction light on the northern ridge, and marched toward it. Tom quietly avoids Cole's eyes, holding back his own secret about Charter 218.

#### Scene 08 — The Signal
- **Location / Weather:** Repeater Ridge; bitter twilight wind overlooking the whole dark basin.
- **Value Charge:** *Desperate Hope for Rescue (+) -> Existential Dread (--)*
- **Critical Path:** Following Hannah's map bearings to an old solar VHF repeater mast, the group collides with **Jun Park**, already stripping frozen wire to jump-start the receiver. Together they wire Tom's salvage battery into the mast.
- **Act III Climax (The Big Flip):** Static clears into a clipped, cold encrypted burst Jun partially decodes:
  `"...Vanguard-Actual to Sweep-2. Beacon 402 confirmed Kestrel South. Weather ceiling holding 72 hours. Hold departure until ridge clears. Confirm Case 04-B intact. Standard zero-witness protocol applies..."`
- **Story Flip:** The central question permanently shifts from *"When will rescue come?"* to **"How do we stay invisible until we find a way out—and who put us on this plane?"**

---

### ACT IV — THE SETTLEMENT *(Community, Paranoia & The Wolf at the Fire)*

#### Scene 09 — Establishing Camp
- **Location / Weather:** Pine Hollow (natural windbreak below the treeline); clear, freezing afternoon *(Pacing Valley)*.
- **Value Charge:** *Hunted Fugitives (-) -> Grounded Home / Solidarity (+)*
- **Critical Path:** Abandoning the exposed wreckage, the four survivors establish **Crash Camp**: build a lean-to windbreak, wood cache, supply rack, and a **hooded low-smoke firepit** hidden under dense evergreen canopy.
- **Narrative Purpose:** Lets the player invest emotionally and mechanically in the camp—hearing Tom and Jun bicker affectionately over wire gauges while Mara quietly asks Cole about Hannah.

#### Scene 10 — More Survivors
- **Location / Weather:** Pine Hollow; dusk, falling snow.
- **Value Charge:** *Safe Circle (+) -> Status Fracture & Creeping Paranoia (-)*
- **Critical Path:** **Elena Vasquez** stumbles into camp half-frozen, claiming she hid in the tail debris until her food ran out. Twenty minutes later, **David Halvorsen** walks out of the north treeline carrying two intact ration crates, warm blankets, and a flare pistol.
- **Camp Friction (Schell's Status Lens):** Halvorsen immediately wins over exhausted nerves with calm authority—arguing they should stay hidden, burn nothing visible, and wait for spring. Ideological rift erupts around the fire: **Wait & Hide (Halvorsen/Elena) vs. Push to the Ridge Light (Cole/Jun) vs. Protect the Assays (Mara) vs. Conserve Fuel (Tom).**
- **Fair-Play Clues (Golden Path):** Elena visibly flinches whenever Halvorsen steps behind her; inspecting gear reveals **Halvorsen's boots have zero black aircraft soot**—unlike every other survivor's.

#### Scene 11 — The Storm
- **Location / Weather:** Pine Hollow; catastrophic 36-hour whiteout blizzard (near-zero visibility).
- **Value Charge:** *Fragile Community (+) -> Crisis & Active Betrayal (--)*
- **Critical Path:** The storm's final violent surge hits. Shelter roof beam cracks, fire drops toward embers, and Tom takes a heavy rib/hypothermia injury bracing the frame. Mid-blizzard, Jun shouts from the pack cache: **the salvaged Emergency Beacon is gone—and a faint red pulse just blinked from the ridge trail.** Someone in camp just re-pinged Vanguard's frequency!
- **Major Mid-Game Dilemma:** Cole cannot be in two places at once:
  - *Stay to haul wood, shore up the shelter, and stabilize Tom with Mara* (`Camp_Cohesion +1`, Tom owes you his life), **OR**
  - *Sprint into the whiteout after the silhouette* (you find the ditched beacon flashing `V-4` and a snapped Vanguard glove strap -> `Early_Suspect_Dax = true`, but the shelter suffers damage and camp trust strains).

---

### ACT V — THE TRUTH *(Relay Outpost 4, The Ledger & The Saboteur)*

#### Scene 12 — The Facility (Relay Outpost 4)
- **Location / Weather:** Granite shoulder of Kestrel Ridge; eerie post-storm calm, frost-coated corrugated steel bunker.
- **Value Charge:** *Fear of the Unknown (-) -> Cold Certainty (+)*
- **Critical Path:** Following the storm-night boot tracks and Hannah's bearing map, Cole leads a small recon party up to **Relay Outpost 4**—a rusted 1980s weather-telemetry station retrofitted by Vanguard Recovery with a diesel generator, transponder relay, and cold storage lockers.
- **Visual Gut-Punch:** The generator pan is still faintly warm with fresh diesel. Inside on a bolted steel bench sits **Case 04-B**—completely dry, latches untouched, no snow melt beneath it.

#### Scene 13 — The Records
- **Location / Weather:** Relay Outpost 4 Archive Bay & Radio Desk; cramped amber work-lamp light.
- **Value Charge:** *Hunting an External Villain (+) -> Devastating Self-Reckoning (--)*
- **Critical Path:** Search the Outpost's physical records and hook up Jun's battery to the salvaged **Cockpit Voice Recorder (CVR)**:
  1. **CVR Audio:** Captain Bell's final 14 seconds—*"Port cutoff's tripped—who opened the bulkhead?! Get back to your seat—"* proving mid-air manual sabotage.
  2. **Hannah Mercer's Cassette Tape:** Recorded three winters ago in this exact room—she found Charter 218's stripped transponder, realized the crash was staged, and left the 121.5 MHz antenna override notes before marching into the ridge storm so someone else might get out.
  3. **The Corridor Ledger:** Four tail tags nailed inside the locker (including `N-218KA`), Vanguard's contract with **D. Halvorsen**, Elena's signed off-corridor transponder slip, Tom's hush-money voucher for Charter 218—and clipped to the very first page: **Compliance Waiver #HB-884, signed by COLE MERCER.**
- **Narrative Peak:** Nobody in camp has clean hands. The player holds the match that can burn *everyone*—including Cole himself.

#### Scene 14 — The Truth
- **Location / Weather:** Relay Outpost 4 main room / Campfire clearing outside; brittle dawn frost.
- **Value Charge:** *Exposed Lies (--) -> Moral Reckoning & Cathartic Turn (+/-)*
- **Critical Path:** Halvorsen arrives (or locks the exit bulkhead with the flare pistol/fuel leverage), calmly dropping the protector mask. The full conspiracy lands: Mara's smuggled Station 9 assays inside Case 04-B would trigger criminal indictments; Halvorsen was hired to drop Flight 402 near Outpost 4 cleanly, but the blizzard blew him 9 miles off mark.
- **The Mirror (Shadow vs. Hero):** Halvorsen doesn't rant—he holds up Waiver #HB-884 in front of Tom, Mara, Elena, and Jun: *"Look at who signed the first sheet of paper, Mercer. I didn't build the Quiet Corridor. You cleared it for takeoff."*
- **Two Consecutive Pivotal Choices:**
  1. **Own Your Guilt (`Cole_Confessed`):** Confess everything openly to Tom and the group (breaking Halvorsen's psychological leverage and earning Elena's courage to expose Vanguard's radio lockouts), **OR** deflect/bury the waiver to keep tactical authority (preserving control at a steep cost to trust).
  2. **Halvorsen's Fate (`Halvorsen_Fate`):** Restrain him to face testimony, exile him into the snow without gear, strike him down in the struggle, or lose him into the ridge fog if camp cohesion fractured.

---

### ACT VI — THE ESCAPE *(Full Circle & Earned Reckoning)*

#### Scene 15 — Build the Way Out
- **Location / Weather:** Relay Outpost 4 & Pine Hollow; brittle blue morning sky—**the storm ceiling is breaking** *(Pacing Valley before Finale)*.
- **Value Charge:** *Shattered Aftermath (-) -> Unified Purpose (+)*
- **Critical Path:** With the sky clearing, Vanguard's sweep helicopter will enter Kestrel Basin within 24 hours. The only real rescue is **hijacking the ridge weather mast on Kestrel Saddle** to broadcast Flight 402's distress coordinates *and* the Borehole 9 assay packet simultaneously across the **public 121.5 MHz Civilian Aviation Emergency Band**—forcing Coast Guard SAR and regional ATC to flood the airspace before Vanguard can sweep the valley.
- **Ensemble Payoff (Every Character Function Unites):** Tom rigs the portable diesel inverter; Jun compiles the 121.5 MHz relay burst; Elena supplies Vanguard's frequency-jammer bypass code; Mara stabilizes the injured for the climb.

#### Scene 16 — The Journey
- **Location / Weather:** Pine Hollow -> Frozen River Gorge -> Kestrel Ridge Trail -> Kestrel Saddle; hard afternoon climb, distant rotor thump echoing off distant peaks.
- **Value Charge:** *Determined Push (+) -> Relentless Attrition (-)*
- **Critical Path:** Multi-stage group trek hauling the generator cell, Case 04-B (if kept), and wounded survivors across cracking river ice and steep switchbacks.
- **Optional Emotional Beat (`Hannah_Closure`):** Passing a snow-drifted stone cairn just below the saddle bearing a scrap of red electrical tape—Hannah's last resting marker.

#### Scene 17 — The Final Night
- **Location / Weather:** Kestrel Saddle (exposed ridge pass); -30°C black night, howling ridge wind.
- **Value Charge:** *Encircled Desperation (--) -> Defiant Endurance (+)*
- **Critical Path (Full Circle to Scene 02 — *The Last Fire*):** The 121.5 MHz upload and homing lock require sustained generator heat and manual mast alignment through the coldest night of the storm.
  - **Scene 02 was:** *Cole -> One Fire -> Own Survival.*
  - **Scene 17 is:** *Cole -> Fire + Generator + Wounded Allies + Exposed Ridge -> Everyone's Survival.*
- **Escalation:** Halfway through the night, a dark unlit helicopter sweeps the basin floor below with a white searchlight—Vanguard's Sweep-2 hunting the old camp. The ridge mast must hold until civilian SAR locks the public band.

#### Scene 18 — Rescue
- **Location / Weather:** Kestrel Saddle; brilliant gold-and-amber sunrise breaking over jagged white peaks.
- **Value Charge:** *Exhausted Dread (-) -> Stunning Relief & Moral Weight (+)*
- **Critical Path:** At first light, two bright orange-and-white **Civilian Coast Guard SAR twin-rotors** crest the southern pass, hailing on open 121.5 MHz. Down in the basin shadow, Vanguard's dark chopper banks sharply north and vanishes off radar.
- **Character Payoffs:** Survivors react dynamically based on `Camp_Cohesion`, `Cole_Confessed`, and `Case_04B_Status`—Tom clasping Cole's shoulder (or turning silently away), Mara gripping the assay case, Jun finally dropping his sarcastic armor in disbelief, Elena breathing freely for the first time in days.

#### Scene 19 — The Ending (4 Earned Resolutions)
The final choice—shaped by what the player carried, confessed, and protected—answers McKee's **Controlling Idea** directly:

| Ending | Trigger / Requirements | What Happens | Thematic Verdict |
| :--- | :--- | :--- | :--- |
| **Ending A — Quiet Extraction ("Home")** | Leave or burn **Case 04-B** (`BURNED`/`ABANDONED`) and board the SAR chopper cleanly. | Every living survivor flies out to warmth and safety. Officially, Flight 402 is logged as a winter storm tragedy. Halcyon Boreal settles quietly out of court; Cole walks free—carrying the exact silence he boarded the plane with. | *Negative Controlling Idea:* Safety bought with silence preserves the cold inside you. |
| **Ending B — Burn the Ledger ("The Truth")** | Carry **Case 04-B** (`INTACT`/`COPIED`) onto the SAR chopper **AND** transmit/hand over the full Corridor Ledger (strongest if `Cole_Confessed = true`). | The Borehole 9 assays, Charter 218 transponder logs, and CVR hit federal investigators before Vanguard can touch them. Halcyon's cover-up shatters publicly, vindicating Hannah—and Cole voluntarily hands over Waiver #HB-884, walking off the tarmac toward prosecution with Tom and Mara standing beside him. | *Positive Controlling Idea:* Truth costs safety, yet it is the only warmth that actually endures. |
| **Ending C — Off the Manifest ("Stay")** | Low `Camp_Cohesion` OR player explicitly chooses to slip away from the ridge before SAR touches down once the others are aboard. | The survivors lift off; Cole watches the orange rotors shrink over the peaks, then walks back down toward Pine Hollow—or stays with one fiercely loyal survivor who refuses civilization's ledger. *"They already wrote us off the manifest. Let them keep it."* | *Tragic/Defiant Resolution:* Rejecting both the corporate machine and the world that feeds it. |
| **Ending D — The Last Watch ("Sacrifice")** | Triggered when the ridge mast relay freezes/fails during the final minutes (or if `Halvorsen_Fate == ESCAPED` brings Vanguard's ground sweep up the ridge) and Cole chooses to stay at the manual override. | Cole holds the manual mast clamp and keeps the fire lit on Kestrel Saddle so the 121.5 MHz lock never drops while Mara, Tom, Elena, and Jun lift clear with Case 04-B. Alone by the dying embers as sunrise hits his sister's cairn below, Cole finishes the watch Hannah started three winters ago. | *Mythic Self-Sacrifice:* Completing the Hero's Journey by giving others the dawn you couldn't buy for yourself. |

---
<!-- NAV_FOOTER -->
[← 02 — Characters & Archetypes](./02_characters_and_archetypes.md) &nbsp;|&nbsp; [Table of Contents](./README.md) &nbsp;|&nbsp; [04 — Mystery & Clue Architecture →](./04_mystery_and_clue_architecture.md)

# Scripts — Act II (Stranded)

> **Scenes Covered:** Scene 03 (*Morning After*), Scene 04 (*Search for Survivors*), Scene 05 (*The Other Survivor*)
> **Arc:** False hope dissolves -> Forensic proof of sabotage -> Tracking blood in snow -> First human trust test
> **Active Cast:** Cole Mercer (PC), Dr. Mara Okafor (first spoken appearance).

---

## SCENE 03 — MORNING AFTER *(ACT II)*

- **Setting:** Crash Clearing. Crisp blue-white morning light after the storm lull *(Intentional Pacing Valley)*. Silence is oppressive. Everything hidden by darkness now stands exposed.
- **Value Charge:** *False Hope of Rescue (+) -> Chilling Suspicion (-)*
- **Critical Path Goals:**
  1. Inspect the soaked Flight Manifest in the cockpit/fuselage (`ART-03`).
  2. Inspect the sheared port engine fuel manifold (`ART-04`) and locate the survivor tracks leaving the clearing (`CLUE_05`).

### Beat 1 — Empty Sky
`[SFX: Quiet crunch of frozen crust snow underfoot. Dying campfire crackles once and goes out.]`

> **COLE**
> "Four hours past sunrise. Clear ceiling—if Coast Guard had that ping, we'd hear rotors by now."

### Beat 2 — Inspecting the Flight Manifest (`ART-03`)
*Clipboard half-buried beneath shattered cabin paneling near Seat 3C.*

> **[OBJECT INSPECTION — FLIGHT MANIFEST (`ART-03`)]**
> *Charter: Whitepine Strip to Fort Nelson. Crew: 2. Passengers: 7 listed. Seat 4A reads "S. ALVEREZ (M)"—but the woman in the dark coat sat in 4A. Seat 1C is stamped "D. HALVORSEN — ASSET ESCORT." No entry at all for the kid in the aft jump seat.*

> **COLE** *(thumbing the wet paper)*
> "Wrong name in 4A. Unlisted kid in the back. And nobody told me Halcyon put an 'asset escort' in 1C."

### Beat 3 — Inspecting the Port Engine (`ART-04` / `CLUE_03`)
*Detached turbine lying thirty yards down the snow furrow.*

> **[OBJECT INSPECTION — PORT ENGINE FUEL LINE (`ART-04`)]**
> *Frozen kerosene stains the drift yellow-brown. The brass cutoff collar isn't bent or torn by pine trunks. Two clean, parallel tool grooves bite halfway through the threads.*

> **COLE** *(quiet, breath fogging)*
> "That's not ice. Pine branches don't leave machinist grooves."

### Beat 4 — The Two Trails (`CLUE_05` — Indirect Control Pull)
*At the edge of the scorched tail section, two clear tracks break into the undisturbed powder.*

> **[OBJECT INSPECTION — SPLIT BOOT TRACKS]**
> *Trail East: Erratic stride, left heel dragging, bright crimson drops every six paces heading into Timberline. Trail North: Deep, unhurried boot print—steady weight on the right shoulder, marching straight toward the high ridge.*

> **COLE**
> "North track's carrying something heavy. Probably Case 04-B. East track won't make it past dark bleeding like that."

`[ENV: Player chooses to follow the crimson east trail into the dense black spruce.]`
`[TRANSITION -> Scene 04: Search for Survivors]`

---

## SCENE 04 — SEARCH FOR SURVIVORS *(ACT II)*

- **Setting:** Timberline Pines. Tight corridors of snow-laden spruce, knee-deep powder, muted twilight shadows even at noon.
- **Value Charge:** *Isolation (-) -> Urgent Pursuit (+)*
- **Critical Path Goals:**
  1. Follow the bloodied trail and broken branches through Timberline.
  2. Recover the dropped Station 9 ID lanyard (`ART-05`) and locate the survivor's shelter hollow.
- **Optional Lore:** Spot weathered old axe-blazes healed into spruce bark (foreshadowing Charter 218 / The Old Camp).

### Beat 1 — Entering the Pines
`[SFX: Wind drops to a low hiss high in the canopy. Snow clumps thud softly off branches.]`

> **COLE**
> "Left ankle's blown—dragging every step. Still moving smart, though. Sticking to tree cover."

### Beat 2 — Optional Environmental Discovery: Healed Tree Blazes
*Halfway up a dry ridge spur, an old chest-high hatchet scar sits half-grown over with amber resin.*

> **[OBJECT INSPECTION — WEATHERED BLAZE MARK]**
> *Not fresh—two, maybe three winters old. Someone hacked a line of sight marks right through this valley long before Flight 402.*

> **COLE**
> "Survey crew? No... cut with a pocket blade. Uneven. Somebody was lost out here."

### Beat 3 — The Dropped ID Badge (`ART-05` / `CLUE_04`)
*Snagged on a snapped spruce bough beside a dark smear of blood and a scrap of orange lining.*

> **[OBJECT INSPECTION — HALCYON BOREAL ID (`ART-05`)]**
> *Lanyard snapped on a branch above fresh blood. Photo matches the woman from Seat 4A: DR. MARA OKAFOR — MEDICAL / TOXICOLOGY, STATION 9. Cleared "DECOMMISSIONING ONLY." Not a single mention of her on the flight manifest.*

> **COLE** *(pocketing the lanyard)*
> "Dr. Okafor. Why fly south under a dead man's seat ticket?"

### Beat 4 — Smoke & Voices Ahead
`[VISUAL: Fifty yards ahead, beneath a collapsed spruce root-ball, a tiny blue-gray wisp of twig smoke curls up—deliberately small, hidden under branches.]`

> **COLE** *(calling softly, hands visible)*
> "Hey! From the plane—Seat 2B! Don't run, I'm not armed!"

`[SFX: Sharp metallic snap of an aluminum latch closing in the hollow ahead.]`
`[TRANSITION -> Scene 05: The Other Survivor]`

---

## SCENE 05 — THE OTHER SURVIVOR *(ACT II CLIMAX)*

- **Setting:** Spruce Windfall Hollow. Dusk bruising the snow indigo. **Dr. Mara Okafor** sits braced against frozen roots, a makeshift branch splint tied tightly around her left ankle, a heavy steel flare-wrench resting across her knees beside an aluminum trauma kit.
- **Value Charge:** *Suspicious Standoff (-) -> Fragile Alliance (+) or Guarded Truce (-)*
- **Critical Path Goal:** Navigate the first human confrontation; stabilize Mara and decide how to handle her secret.
- **Persistent Flags Impacted:** `Trust_Mara` (`+1` / `-1` / `-2`), `Inventory.Food` (optional -1).

### Beat 1 — The Standoff
> **MARA**
> "Stop where the light hits you. Hands out of your coat."

> **COLE** *(stepping slow, palms open)*
> "Cole Mercer. Seat 2B. Followed your blood from the tail."

> **MARA** *(exhales tightly; breath hangs white)*
> "Then you know I'm not going anywhere. Drop your pack three feet left."

### Beat 2 — First Major Branching Choice (Dilemma #1)

> **PLAYER CHOICE:**
> - **[A] Toss her an emergency ration & offer to re-tie her splint.** *(Costs 1 Food | `Trust_Mara +1`)*
> - **[B] Hold up her dropped Station 9 ID badge.** *("Manifest said S. Alverez, male. Want to explain Dr. Okafor?")* *(`Trust_Mara -1`)*
> - **[C] Demand to know who took Case 04-B.** *("The case bolted under my seat was unscrewed. Did you see who walked north?")* *(`Trust_Mara -2`)*

---

#### Branch A — Share Rations & Help (`Trust_Mara +1`)
`[VISUAL: Cole slides a vacuum-sealed calorie brick across the snow. Mara stares at it two seconds, then lowers the wrench half an inch.]`

> **COLE**
> "You're shaking. Eat first. Talk second."

> **MARA** *(tearing the foil with numb teeth, voice softening slightly)*
> "Didn't think Halcyon's compliance escort would share rations."

> **COLE**
> "I'm not on the clock anymore. And your manifest name didn't match the badge you dropped half a mile back."

> **MARA** *(quiet beat; decides to test him with partial truth)*
> "Dr. Henrik Lind was supposed to be in 4A. He died thirty-six hours before boarding—'cardiac event' in a healthy forty-year-old. I forged S. Alverez's canceled pass so I could get off Station 9 before they sealed it."

---

#### Branch B — Confront Forged ID Immediately (`Trust_Mara -1`)
> **COLE**
> "You dropped this half a mile back. Manifest listed Seat 4A as S. Alverez. Male."

> **MARA** *(doesn't blink; voice turns steel)*
> "And the manifest listed you as Halcyon's compliance escort. Tell me, Mr. Mercer—when Halcyon pays an escort in November, do they usually tell you what's inside the box?"

> **COLE**
> "Decommissioned site records. Routine custody."

> **MARA**
> "Nothing leaving Station 9 is routine. And if you're hunting me for Halcyon, you picked a stupid night to freeze for them."

---

#### Branch C — Demand Case 04-B First (`Trust_Mara -2`)
> **COLE**
> "Someone unbolted Case 04-B from Seat 2B while I was out cold. Did you take it, or did you see who went north?"

> **MARA** *(grip tightens on the wrench)*
> "I crawled out with a broken fibula and a medkit. If you care more about corporate hardware than bleeding people, turn around and chase the north tracks yourself."

> **COLE**
> "I'm asking because whoever unscrewed that case also scored the port engine's fuel line."

`[VISUAL: That stops her cold. Her shoulders drop an inch.]`

---

### Beat 3 — Foldback Convergence (The Station 9 Reveal)
*All three branches fold cleanly into Mara revealing why Flight 402 was never an accident.*

> **MARA**
> "Eleven technicians died in Borehole 9 fourteen months ago. Halcyon called it a permafrost slip. It wasn't—they bypassed casing tolerances, and heavy-metal brine is already hitting the watershed."

> **COLE** *(quietly)*
> "And Case 04-B?"

> **MARA**
> "Before the custody latches locked at Whitepine, I slipped the unredacted toxicity assays inside your case. If those drives reach a mainland lab, Halcyon's board goes to prison."

`[SFX: Wind gusts hard over the hollow, showering dry snow across the dying twig fire.]`

> **COLE**
> "I fired the emergency beacon last night. It didn't ping Coast Guard—it locked onto something called Channel V-4."

> **MARA** *(looking up sharply)*
> "Then nobody's coming to save us, Mercer. And whoever took your box north is still out there."

> **COLE** *(checking the horizon as dusk turns black)*
> "We can't stay at the clearing. Tomorrow we move down the gorge—saw a thin column of woodsmoke west before dark. Somebody else survived."

> **MARA** *(wrapping her scarf tighter)*
> "Fine. Just keep your hands where I can see them."

`[ACT II ENDS — TRANSITION -> Scene 06: Into the Forest]`

---
<!-- NAV_FOOTER -->
[← Scripts: Prologue & Act I](./act_0_and_1_the_crash.md) &nbsp;|&nbsp; [Table of Contents](../README.md) &nbsp;|&nbsp; [Scripts: Act III — The Forest →](./act_3_the_forest.md)

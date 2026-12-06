# Scripts — Act III (The Forest)

> **Scenes Covered:** Scene 06 (*Into the Forest*), Scene 07 (*The Old Camp*), Scene 08 (*The Signal*)
> **Arc:** Crossing the gorge & earning Tom's reluctant help -> Finding Hannah Mercer's 3-year-old camp -> Intercepting Vanguard's zero-witness sweep with Jun
> **Active Cast:** Cole Mercer (PC), Dr. Mara Okafor, Tomasz "Tom" Kowalski (intro), Jun Park (intro), Hannah Mercer (Ghost Voice via journal/artifacts).

---

## SCENE 06 — INTO THE FOREST *(ACT III)*

- **Setting:** Frozen River Gorge & Granite Overhang. Blue-black shelf ice groaning over dark rushing meltwater. Bitter crosswind. Woodsmoke curls cleanly from beneath a granite ledge on the far bank.
- **Value Charge:** *Fragile Duo (+) -> Hostile Threshold Guardian (-) -> Earned Cooperation (+)*
- **Critical Path Goals:**
  1. Navigate the cracking river shelf with Mara (splinted ankle).
  2. Confront **Tomasz "Tom" Kowalski** at the granite overhang and earn access to his fire and salvaged aircraft tools.

### Beat 1 — Crossing the Gorge
`[SFX: Deep hollow GROAN beneath river ice. Black water hisses through a pressure crack.]`

> **MARA** *(leaning on a spruce crutch, testing the shelf)*
> "Stay on the white ice—black ice is thin over the current."

> **COLE**
> "Take my shoulder. Slowly. Smoke's fifty yards past the boulder."

*If `Trust_Mara >= 1`:*
> **MARA** *(glancing at his pocket)*
> "You keep touching your jacket pocket like there's a compass in there."

> **COLE** *(hand drops away instantly)*
> "Just checking the zip. Keep moving."

### Beat 2 — The Threshold Guardian (Meeting Tom Kowalski)
`[VISUAL: Beneath a granite overhang, an aluminum engine-cowling sheet blocks the wind. A compact fire burns beside a canvas tool roll and two dry fuel cans. **TOMASZ KOWALSKI** (52, grease-stained wool jacket, frostbitten knuckles wrapped in oily rags) steps out holding a heavy steel breaker bar.]`

> **TOM**
> "Far enough. I don't feed Halcyon suits."

> **MARA**
> "Put the iron down. You're bleeding through that rag—frostbite's already blistering your thumb."

> **TOM** *(ignoring her, eyes locked on Cole)*
> "You're the compliance auditor from Whitepine. Seat 2B."

> **COLE**
> "Cole Mercer. And you're the loadmaster who pre-checked 402."

`[VISUAL: The instant Tom hears "Mercer," his knuckles whiten on the breaker bar. A two-second silence—cold, heavy, unexplained.]`

> **TOM** *(voice dropping flat and hard)*
> "...Mercer."

> **COLE**
> "Something wrong with my name?"

> **TOM** *(spitting into the snow, turning back to his fire)*
> "Plenty. If you want heat, haul dry cedar from the logjam downriver. Nobody warms up here for free."

### Beat 3 — Earning the Gatekeeper's Respect
*Player gathers dry driftwood from the frozen logjam and brings it back while Mara dresses Tom's frostbitten hand.*

> **MARA** *(wrapping sterile gauze around Tom's palm)*
> "Two more hours in wet wool and you'd have lost the index joint. Hold still."

> **TOM** *(wincing, nodding once at the stacked dry wood Cole drops)*
> "Good spruce. Dry heartwood. Alright—sit down before you turn blue."

> **COLE** *(warming hands near the cowling shield)*
> "I looked at the port engine this morning, Tom. The brass fuel cutoff collar had clean file grooves on it. Tell me I'm seeing things."

> **TOM** *(staring into the embers—long beat)*
> "You're not seeing things. I bolted that manifold myself two days ago. Wasn't a scratch on it when we rolled out of the hangar."

> **MARA**
> "Someone cut it after your inspection."

> **TOM** *(picking up a battered wrench, grim)*
> "And the storm's locking in for five days. We can't live under a rock shelf. Saw old blazed trees up the west creek—higher timber, better windbreak. We scout it before dark."

`[TRANSITION -> Scene 07: The Old Camp]`

---

## SCENE 07 — THE OLD CAMP *(ACT III — PACING VALLEY & EMOTIONAL GUT-PUNCH)*

- **Setting:** Sheltered Cedar Clearing upstream. Quiet, steady snow falling through towering evergreens. Half-buried beneath three winters of drift sits a collapsed olive-drab canvas tent, a ring of black hearth stones, and three rusted ration tins stacked upside-down on a stump.
- **Value Charge:** *Present Survival (+) -> Haunted Past / Devastation (--)*
- **Critical Path Goals:**
  1. Investigate the abandoned campsite (stacked tins, trunk tally notches, cracked goggles).
  2. Read **Hannah Mercer's Field Journal** (`ART-07`) and decide how much to share with Mara & Tom (Dilemma #2).
- **Persistent Flags Impacted:** `Hannah_Closure +1`, `Camp_Cohesion` (`+1` / `0` / `-1`).

### Beat 1 — Archaeological Discovery
`[SFX: Wind dies completely inside the dense cedars. Only snow sifting softly onto canvas.]`

> **MARA** *(examining the rusted tins on the stump)*
> "Three tins inverted. Old northern bush sign—means *water nearby, moved north*. These have been out here years."

> **TOM** *(touching nineteen deep knife notches cut into a cedar trunk)*
> "Nineteen days. Somebody held out here nearly three weeks."

`[VISUAL: Half-buried under the collapsed tent flap, a glint of yellow plastic catches the snowlight.]`

### Beat 2 — Hannah's Goggles (`ART-06` / `CLUE_06`)
*Player brushes snow off the cracked ski goggles.*

> **[OBJECT INSPECTION — CRACKED GOGGLES (`ART-06`)]**
> *Yellow-tinted alpine lenses, spider-webbed down the left side. The frayed elastic strap is spliced together with a neat double-wrap of red electrical tape. Hannah fixed every loose strap she ever owned the exact same way.*

`[SFX: Subtle low ringing tone. Cole's hand shakes once as he pulls the worn photo halfway from his coat to compare—then shoves it back.]`

> **COLE** *(barely a whisper)*
> "...Hannah."

### Beat 3 — Hannah's Field Journal (`ART-07`)
*Inside a cracked oilskin pouch wedged beneath the tent ridge-pole: a hand-drawn valley bearing map and a water-stained notebook.*

> **[OBJECT INSPECTION — FIELD JOURNAL, H. MERCER (`ART-07`)]**
> *DAY 14: No search planes. Found the tail beacon—frequency crystal was swapped out before takeoff. Charter 218 wasn't icing.*
> *DAY 19: Saw a steady red obstruction light high on the north ridge through the break in the clouds. Leaving camp at dawn. Bearing 018 true. If anyone finds this—don't trust the relay.*

`[VISUAL: Tom stands ten paces back near the trees—the instant "Charter 218" is visible/spoken, Tom's jaw locks rigid and he stares hard at the snow.]`

### Beat 4 — Branching Choice (Dilemma #2)

> **PLAYER CHOICE:**
> - **[A] Hand the journal to Mara & Tom openly.** *("Charter 218. My sister Hannah was on that flight. She survived nineteen days here.")* *(`Camp_Cohesion +1` | `Hannah_Closure +1`)*
> - **[B] Fold the map out, pocket the journal silently.** *("There's an old relay light at bearing 018 north. That's all we need to know.")* *(`Hannah_Closure +1`)*
> - **[C] Confront Tom immediately.** *("You flinched when I said Mercer. You knew Charter 218, didn't you?")* *(`Camp_Cohesion -1` | `Hannah_Closure +1`)*

---

#### Branch A — Share Openly (`Camp_Cohesion +1`)
> **MARA** *(quietly reading the page, eyes softening)*
> "Hannah Mercer... I saw her name once in Station 9's archived water logs. She flagged the brine seepage two years before the collapse."

> **TOM** *(throat tight, looking away)*
> "...She wasn't supposed to die in that ice, Cole. None of 'em were. Come on—let's follow her bearing before dusk kills the light."

#### Branch B — Pocket Quietly
> **MARA** *(watching him tuck the notebook away)*
> "You're still keeping ledgers closed, Mercer. Fine. Show me the bearing."

> **TOM** *(muttering low)*
> "Bearing zero-one-eight climbs straight to the old repeater shelf. Let's move."

#### Branch C — Confront Tom Hard (`Camp_Cohesion -1`)
> **COLE**
> "You froze at my name back by the river, Tom. You serviced Charter 218, didn't you?"

> **TOM** *(snapping back, raw guilt disguised as fury)*
> "I turn wrenches for a living, Mercer! You want someone to blame for 218, take a hard look at the office that signed off Kestrel Air! Now shut up and walk!"

---

`[TRANSITION -> Scene 08: The Signal]`

---

## SCENE 08 — THE SIGNAL *(ACT III CLIMAX — THE BIG FLIP)*

- **Setting:** Repeater Ridge. Wind-scoured granite shelf overlooking the vast dark bowl of Kestrel Basin. A leaning 1990s VHF solar repeater box hums faintly beneath snapped guy-wires. Far across the opposite northern ridge, a tiny, steady **red aircraft obstruction light** pulses once every five seconds through mist.
- **Value Charge:** *Desperate Hope for Rescue (+) -> Existential Dread (--)*
- **Critical Path Goals:**
  1. Encounter **Jun Park** at the solar repeater mast.
  2. Wire Tom's salvaged battery into the repeater and decode the incoming transmission (`ART-08`).

### Beat 1 — Meeting Jun Park (The Trickster)
`[VISUAL: **JUN PARK** (24, oversized Halcyon parka, frost on his glasses, pliers clamped between his teeth) jumps backward off the battery box as Cole's boots crunch gravel.]`

> **JUN** *(spitting out the pliers, holding up a screwdriver like a shiv)*
> "Whoa—back up! Back up! Which one of you is corporate security?!"

> **TOM**
> "Put the flathead down before you poke your own eye out, kid. You weren't even on the manifest."

> **JUN** *(blinking at Mara, then Cole)*
> "Yeah, well, half the people on the manifest are dead in the snow, so maybe skipping paperwork was my best move. Wait—you're Dr. Okafor. You're actually alive."

> **MARA**
> "Jun Park—telemetry desk, Station 9. What are you doing on this ridge?"

> **JUN** *(tapping the corroded VHF repeater box)*
> "Trying to wake up this prehistoric relic before my fingers fall off. My pocket scanner caught an encrypted VHF burst bouncing right off this ridge two hours ago. Give me a live twelve-volt cell and I can pull the buffer."

### Beat 2 — Powering the Repeater
*Player connects Tom's salvaged battery leads while Jun strips wire with chattering teeth.*
`[SFX: Sharp spark. Relay solenoid clicks shut. Speaker hisses violently with white static—then locks onto a cold, clipped voice.]`

### Beat 3 — The Intercept (`ART-08` — Act III Turning Point)

> **[RADIO INTERCEPT — ENCRYPTED VHF BURST (`ART-08`)]**
> **VOICE (VANGUARD-ACTUAL):** *"...Vanguard-Actual to Sweep-2. Confirm Beacon 402 pinged Kestrel South, grid four-echo..."*
> **VOICE (SWEEP-2):** *"...Copy grid four-echo. Storm ceiling holding seventy-two hours. Holding bird at Whitepine until visibility clears..."*
> **VOICE (VANGUARD-ACTUAL):** *"...Acknowledge. Confirm Case 04-B intact on arrival. Standard zero-witness protocol applies. Out."*

`[SFX: Carrier tone dies. Wind roars back across the granite shelf—twice as loud as before.]`

### Beat 4 — The Realization
`[VISUAL: Nobody speaks for three full seconds. Four frost-crusted faces staring at a dead speaker.]`

> **JUN** *(breaking the silence with brittle gallows humor)*
> "Good news: the repeater works. Bad news: whoever's listening isn't bringing hot cocoa."

> **MARA** *(voice tight, staring down at the crash clearing miles below)*
> "'Zero-witness protocol.' That beacon you fired last night, Cole—it didn't call Coast Guard. It gave them our address."

> **TOM**
> "We got seventy-two hours—maybe less—before this storm lifts and that bird drops in. Anyone still sitting by the wreckage gets erased."

> **COLE** *(gaze fixed on the distant red obstruction light pulsing high across the north shoulder)*
> "Look north. Bearing zero-one-eight. That's the light Hannah saw three years ago. That's where Channel V-4 lives—and that's where Case 04-B went."

> **JUN**
> "Great. So we hide from a hit squad in minus twenty-five and hike toward their front door?"

> **COLE**
> "First we disappear under the timberline and build a camp they can't spot from the air. Then we find out what's sitting under that red light."

`[ACT III ENDS — TRANSITION -> Scene 09: Establishing Camp]`

---
<!-- NAV_FOOTER -->
[← Scripts: Act II — Stranded](./act_2_stranded.md) &nbsp;|&nbsp; [Table of Contents](../README.md) &nbsp;|&nbsp; [Scripts: Act IV — The Settlement →](./act_4_the_settlement.md)

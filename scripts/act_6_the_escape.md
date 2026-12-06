# Scripts — Act VI (The Escape & All Four Endings)

> **Scenes Covered:** Scene 15 (*Build the Way Out*), Scene 16 (*The Journey*), Scene 17 (*The Final Night*), Scene 18 (*Rescue*), Scene 19 (*The Ending*)
> **Arc:** Unified preparation -> Brutal ridge trek past Hannah's cairn -> Full-circle *Final Night* under Vanguard searchlights -> Dawn SAR arrival -> 4 earned endings answering the Controlling Idea
> **Active Cast:** Surviving cast (Cole, Mara, Tom, Elena, Jun; plus Halvorsen if `RESTRAINED`).

---

## SCENE 15 — BUILD THE WAY OUT *(ACT VI — PACING VALLEY & ENSEMBLE PAYOFF)*

- **Setting:** Relay Outpost 4 & Pine Hollow staging area. Crisp, brilliant sub-zero morning. The six-day storm ceiling has lifted—every ridge peak gleams razor-sharp against cobalt sky.
- **Value Charge:** *Shattered Aftermath (-) -> Unified Purpose (+)*
- **Critical Path Goals:**
  1. Assemble the portable 121.5 MHz ridge broadcast rig using every surviving ally's unique craft skill.
  2. Decide initial custody of **Case 04-B** (`INTACT` vs. `COPIED` vs. `ABANDONED` at Outpost 4).

### Beat 1 — Every Character Function Unites (Schell Payoff)
`[VISUAL: Every survivor moves with quiet, stripped-down urgency—no masks left.]`

- **At the Generator Bay (Tom):**
  > **TOM** *(bolting the portable diesel inverter onto a pack frame, wincing once at his taped ribs)*
  > "Sixty pounds dry, plus two jerrycans. She'll run eight hours in minus thirty if we keep a fire ring three feet from the carb."
  *(If `Cole_Confessed == true`):*
  > **TOM** *(meeting Cole's eyes steadily)*
  > "Your sister did the hard math three winters ago, Cole. Let's make sure the wires hold."

- **At the Radio Console (Jun & Elena):**
  > **ELENA** *(writing a crisp 8-digit sequence on Jun's forearm in black marker)*
  > "That's Vanguard's V-4 lockout override. Bridge pins four and seven like Hannah's note says, punch those eight digits, and the saddle dish locks wide open on civilian 121.5."
  > **JUN** *(nodding—respect replacing his old sarcasm)*
  > "Look at you, Vasquez. Not bad for a manifest clerk."

- **At the Medical Bench (Mara & Case 04-B):**
  > **MARA** *(checking splints and frostbite salve, glancing at the bolted titanium case)*
  > "Case 04-B weighs twenty-two pounds. Up a knife-edge ridge, that's extra calories and extra frostbite. Tell me straight, Cole—are we carrying it up Kestrel Saddle, or leaving it here to buy ourselves a lighter climb?"

> **PLAYER CHOICE (`Case_04B_Status`):**
> - **[A] Strap Case 04-B & the Corridor Ledger onto your pack.** *(`Case_04B_Status = INTACT` — heavier climb, unlocks full **Ending B**)*
> - **[B] Pull only the micro-drives & assay vials into a waterproof pouch, leave the heavy steel box.** *(`Case_04B_Status = COPIED` — lighter climb; harder to prove chain-of-custody without full ledger unless `Cole_Confessed == true`)*
> - **[C] Leave Case 04-B behind on the Outpost bench.** *(`Case_04B_Status = ABANDONED` — fastest climb, steers cleanly toward **Ending A**)*

`[TRANSITION -> Scene 16: The Journey]`

---

## SCENE 16 — THE JOURNEY *(ACT VI)*

- **Setting:** Multi-stage alpine ascent: Pine Hollow -> Frozen River Gorge -> Wind-Scoured Switchbacks -> Kestrel Saddle Approach. Late afternoon sun dropping fast behind jagged western peaks.
- **Value Charge:** *Determined Push (+) -> Relentless Attrition (-)*
- **Critical Path Goals:**
  1. Guide the group across the cracking river shelf and up the steep switchbacks to Kestrel Saddle.
  2. *(Optional Emotional Beat):* Inspect **Hannah's Ridge Cairn** just below the saddle (`Hannah_Closure` max).

### Beat 1 — Distant Rotors
`[SFX: Halfway up the switchbacks, a faint, rhythmic THUMP-THUMP-THUMP echoes off the southern valley walls—still miles away, moving slow and low.]`

> **JUN** *(freezing on the scree slope)*
> "Tell me that's wind."

> **COLE** *(scanning the dimming basin floor far below)*
> "Twin-blade turbine. Unmarked dark hull sweeping the crash clearing. Sweep-2 just entered the valley."

> **ELENA** *(whispering)*
> "They'll check Pine Hollow next once they see the wreckage is empty."

> **TOM**
> "Good—buys us until dark to climb above the timberline. Keep moving!"

### Beat 2 — Optional Emotional Beat: Hannah's Cairn (`Hannah_Closure == 3`)
*Fifty yards below Kestrel Saddle, tucked behind a wind-carved granite outcrop, stands a low stack of flat alpine stones. Lashed to the top stone—frayed pale pink by three winters of sun and ice—is a tiny knot of **red electrical tape**.*

> **[OBJECT INSPECTION — STONE CAIRN, KESTREL APPROACH]**
> *Stacked by numb hands thirty yards shy of the pass. She almost made it. Looking north from this rock, the entire saddle mast sits clean against the evening stars.*

> **COLE** *(setting his worn photograph gently beneath the top stone; breath steady for the first time in three years)*
> "I got it from here, Hannah. You can rest."

*(If `Halvorsen_Fate == RESTRAINED`, Halvorsen stares silently at the cairn as Tom prods him past—saying nothing.)*

`[TRANSITION -> Scene 17: The Final Night]`

---

## SCENE 17 — THE FINAL NIGHT *(ACT VI CLIMAX — FULL CIRCLE)*

- **Setting:** Kestrel Saddle — exposed alpine knife-edge above the treeline (-30°C). An old steel weather mast rises thirty feet into star-pricked black sky. Below in the pitch-black basin, a pale white helicopter searchlight sweeps slowly across Pine Hollow.
- **Value Charge:** *Encircled Desperation (--) -> Defiant Endurance (+)*
- **Mechanical & Narrative Echo (Full Circle to Scene 02 — *The Last Fire*):**
  - **Scene 02:** Cole -> One Fire -> Own Survival -> Trapped by `V-4`.
  - **Scene 17:** Cole -> Fire + Diesel Inverter + Wounded Allies + Exposed Mast -> Everyone's Survival -> Breaking Open `121.5 MHz`.
- **Critical Path Goals:**
  1. Wire the saddle mast override (bridging pins 4 & 7) and launch the public 121.5 MHz distress + assay burst.
  2. Keep the fire burning, keep the diesel carb thawed, and keep every survivor's warmth above critical until the 100% SAR homing handshake locks at dawn.

### Beat 1 — Firing the Open Band
`[SFX: Wind howls raw across the exposed ridge. Jun's fingers fumble pins 4 and 7 under Cole's headlamp.]`

> **JUN** *(teeth rattling)*
> "Pin four... pin seven... Elena, call the last four digits!"

> **ELENA** *(shouting over the gale)*
> "Seven-zero-four-nine! Hit transmit!"

`[SFX: High-band relay CLUNKS loud enough to hear over the wind. Red LED flips steady EMERALD GREEN. LCD reads: BROADCASTING — 121.5 MHz PUBLIC EMERGENCY GUARD.]`

> **JUN**
> "We're live! Every commercial jet over the Yukon and every Coast Guard tower within two hundred miles just lit up like Christmas!"

> **TOM** *(shoving pitch-pine into the wind-sheltered rock hearth beside the coughing inverter)*
> "Generator's icing up! Keep the coals hot beside the intake or we drop carrier before Coast Guard locks our bearing!"

### Beat 2 — Searchlights Below (High-Tension Waves)
*As the player juggles firewood, inverter heat, and checking on shivering allies across the freezing night:*

- **At 35% Signal Lock:**
  `[VISUAL: Far below in Pine Hollow, a stark white searchlight cuts through the dark pines—Vanguard's Sweep-2 circling the empty lean-to.]`
  > **MARA** *(huddling beside Elena)*
  > "They found Pine Hollow. They know we moved north."

- **At 70% Signal Lock (if `Halvorsen_Fate == ESCAPED`):**
  `[SFX: Sharp red flare bursts 300 yards down the switchback trail—Halvorsen signaling Sweep-2 up toward Kestrel Saddle!]`
  > **TOM**
  > "Halvorsen's firing flares from the lower shelf! They're climbing straight up the saddle—hold the mast, Cole!"

- **At 90% Signal Lock (Critical Freeze / Setup for Optional Sacrifice):**
  `[SFX: Mast coupling shrieks in a 70-knot gust—antenna bracket shears loose, dropping signal strength rapidly!]`
  > **JUN** *(screaming as signal bars plunge)*
  > "Lock bolt sheared off the manual clamp! If someone doesn't hold the dish aligned into the south pass, we lose 121.5 before SAR gets a fix!"

`[VISUAL: Cole braces himself against the freezing steel mast, locking the alignment arm by hand while Tom & Mara feed the last scraps of spruce into the fire.]`

### Beat 3 — Contact on Open Guard
`[SFX: Static breaks—clear, warm, unmistakable human voice flooding the radio speaker:]`

> **COAST GUARD SAR (121.5 MHz):**
> *"—Flight 402 survivors, this is Rescue Six-Zero-Four on guard. We have your 121.5 lock on Kestrel Saddle! Two orange Sikorsky units inbound—ETA twelve minutes. Pop smoke or keep your fire visible. Stay alive up there!"*

`[VISUAL: Pale gold sunrise splits the eastern horizon. The dark unlit silhouette of Vanguard's Sweep-2 hovers briefly at the edge of the valley, spots twin orange-and-white SAR strobes cresting the southern pass—banks hard north, and disappears behind the peaks.]`

`[TRANSITION -> Scene 18: Rescue]`

---

## SCENE 18 — RESCUE *(ACT VI)*

- **Setting:** Kestrel Saddle at sunrise. Gold-and-amber light spilling across endless white ridges. Two bright orange-and-white **Civilian Coast Guard SAR twin-rotors** hover down over the wind-swept snow pad, rotor wash kicking glittering ice dust into the sky.
- **Value Charge:** *Exhausted Dread (-) -> Stunning Relief & Final Moral Weight (+)*
- **Dynamic Survivor Reactions (Driven by Persistent Flags):**

`[SFX: Deafening, glorious rotor roar. SAR rescue medics drop out of the cabin door waving orange glow-wands.]`

- **Tom Kowalski:**
  - *If `Camp_Cohesion >= 1` and `Cole_Confessed == true`:* Clasps Cole hard by the shoulder, eyes glistening in the cold wind. *"You walked back into the fire for her, Mercer. Let's go home."*
  - *If `Cole_Confessed == false`:* Nods stiffly once without meeting Cole's eyes, helping Mara toward the cabin ramp.
- **Dr. Mara Okafor:**
  - *If `Case_04B_Status == INTACT` or `COPIED`:* Grips Cole's arm firmly, looking down at the case/pouch. *"One last choice, Cole. Once we hand that across the tarmac, there's no taking your name off page one."*
  - *If `Case_04B_Status == ABANDONED`:* Looks quietly toward Outpost 4 far below. *"We're alive. Maybe that's all we get."*
- **Elena Vasquez:** Takes one long, trembling breath of sunrise air, finally smiling through frostbitten tears as she boards with Jun.
- **Jun Park:** Taps the frozen radio handset one last time, grinning crookedly. *"Tell Coast Guard their coffee better be hot."*

`[TRANSITION -> Scene 19: The Ending]`

---

## SCENE 19 — THE ENDING *(4 EARNED BRANCHING RESOLUTIONS)*

*Final dramatic decision at the threshold of extraction—each ending directly answers Robert McKee's Controlling Idea.*

---

### ENDING A — QUIET EXTRACTION *("HOME")*
- **Trigger:** `Case_04B_Status == ABANDONED` **OR** player chooses at the ramp to kick/leave Case 04-B & the Corridor Ledger behind in the snow so everyone boards cleanly with no legal war.

> **SAR MEDIC** *(shouting over rotors, pulling Cole inside)*
> "Last man! Grab my hand—we're lifting!"

`[VISUAL: Cabin door slides shut. Warmth hits Cole's skin for the first time in six days. Through the round Plexiglas port, Kestrel Saddle shrinks into endless clean white snow—Case 04-B slowly disappearing under drifting powder beside the dead fire ring.]`

> **COLE** *(voiceover — quiet, hollowed out)*
> *"Official inquiry logged Flight 402 as sudden winter icing over Kestrel Basin. Halcyon Boreal settled quietly with four families out of court and sealed Station 9 under ten feet of concrete. Every one of us made it home warm. Nobody went to jail. And every November, when the wind hits the glass, I still hear the fire going out."*

> **[END CARD]**
> `RESCUE CONFIRMED — SURVIVORS ACCOUNTED FOR`
> `ENDING A: QUIET EXTRACTION`

---

### ENDING B — BURN THE LEDGER *("THE TRUTH")*
- **Trigger:** Player carries `Case_04B_Status == INTACT` (or `COPIED`) onto the SAR chopper **AND** chooses to hand the full package—**including Waiver #HB-884**—directly to federal aviation & environmental investigators on the tarmac. *(Reaches fullest catharsis when `Cole_Confessed == true` and `Halvorsen_Fate == RESTRAINED`.)*

> **MARA** *(on the chopper bench, voice quiet over the rotor hum as Cole opens the ledger to Page 01)*
> "You can still pull your waiver out before we land, Cole. Nobody here would say a word."

> **COLE** *(closing the binder cleanly—leaving Page 01 stapled right on top)*
> "Hannah told me not to walk out quiet. Let them read all of it."

`[VISUAL: Tarmac at dusk. Flashing amber beacon lights, press vans behind chain-link fencing, federal investigators signing chain-of-custody tags on Case 04-B and the CVR. Tom stands squarely beside Cole's shoulder as a marshal steps forward—not abandoning him. Mara and Jun wait just behind the barrier, holding up the unredacted Borehole 9 assays.]`

> **COLE** *(voiceover — grounded, finally at peace)*
> *"It took eight months for Halcyon Boreal's board to be indicted. Three weeks longer for them to pull Charter 218's wreckage out of the upper gorge and bring Hannah home properly. My hearing starts Monday. I lost my license, my savings, and maybe five years of my life. Funny thing is—for the first time in three winters, I'm not cold anymore."*

> **[END CARD]**
> `CORRIDOR EXPOSED — FEDERAL INDICTMENTS FILED`
> `ENDING B: BURN THE LEDGER`

---

### ENDING C — OFF THE MANIFEST *("STAY")*
- **Trigger:** Available when `Camp_Cohesion <= 0` **OR** player explicitly steps back off the landing zone once the final survivor is safely aboard, waving the SAR pilot off.

`[VISUAL: Mara, Tom, Elena, and Jun are strapped inside the orange cabin. Cole steps three paces backward into the blowing snowdrift, raises one gloved hand in a flat cut-off gesture, and does not climb the ramp.]`

> **JUN** *(leaning out the doorway against the harness, shouting over blades)*
> "Mercer?! What the hell are you doing—get on the bird!!"

> **COLE** *(quiet—unheard over the rotors, smiling faintly for the first time in the game)*
> "You've got the case. Tell them Cole Mercer didn't make it off 402."

`[VISUAL: The twin-rotors bank away into golden morning cloud, shrinking to two bright sparks, then silence. Wind settles clean and crisp across Kestrel Saddle. Cole shoulders his axe and pack, turns down the sunlit trail past Hannah's cairn toward the sheltered green quiet of Pine Hollow.]`

> **COLE** *(voiceover)*
> *"Halcyon wrote us off the manifest before the wheels ever left Whitepine. Maybe they did me a favor. Down under the pines, nobody asks you to sign a waiver to keep the fire lit."*

> **[END CARD]**
> `MANIFEST STATUS: MISSING — PRESUMED LOST`
> `ENDING C: OFF THE MANIFEST`

---

### ENDING D — THE LAST WATCH *("SACRIFICE")*
- **Trigger:** Unlocked when the saddle mast clamp shears in the final minutes (or when `Halvorsen_Fate == ESCAPED` brings Vanguard's ground flare push up the switchbacks) and Cole chooses to stay manually bracing the ridge mast + holding Vanguard off long enough for the SAR chopper to clear the ridge with every other survivor and Case 04-B aboard.

`[VISUAL: Rotor blades roar thirty feet away—too steep to hover while the dish alignment wobbles in 70-knot gusts and red flares blink just below the switchback rim.]`

> **TOM** *(grabbing Cole's sleeve at the mast base, eyes fierce)*
> "Let go of the clamp, Cole! They're on visual—run for the ramp!"

> **COLE** *(shoving Case 04-B into Tom's chest, bracing both boots hard against the frozen steel bracket)*
> "Vanguard's fifty yards down the scree—if the dish drops, the second bird can't clear the ridge line! Get Mara and the kid in the air, Tom! Go!"

`[VISUAL: Tom hesitates half a heartbeat—sees the quiet certainty in Cole's face—and hauls Mara and Case 04-B through the rotor wash into the cabin. The orange Sikorsky pulls hard pitch and lifts cleanly over the golden ridge, banking safely south.]`

`[SFX: Rotor roar fades into wind. The camp fire crackles low beside Cole's boots. Sunlight breaks full gold across the granite shoulder—hitting the tiny scrap of red electrical tape on Hannah's cairn fifty yards below.]`

`[VISUAL: Cole lets his hands drop from the cold steel mast, sits slowly beside the dying amber embers, and breathes out one long white cloud into the sunrise.]`

> **COLE** *(whispered, watching the orange dot vanish safe across the southern peaks)*
> "Made it out, Hannah. Every last one of 'em."

> **[END CARD]**
> `SIGNAL HELD UNTIL EXTRACTION COMPLETE`
> `ENDING D: THE LAST WATCH`

---
<!-- NAV_FOOTER -->
[← Scripts: Act V — The Truth](./act_5_the_truth.md) &nbsp;|&nbsp; [Table of Contents](../README.md)

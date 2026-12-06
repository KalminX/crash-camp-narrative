# 05 — Moral Dilemmas, Dialogue Craft & Vertical-Slice Scripts

> **Craft Frameworks Applied:** *The Game Narrative Toolbox* (Ch. 7 — Dialogue, Subtext, Interactive Choice), *The Art of Game Design* (Lens of Meaningful Choices, Lens of Emotion, Lens of Character).

---

## 1. The Five Signature Moral Dilemmas

Per *The Game Narrative Toolbox* and Jesse Schell's **Lens of Meaningful Choices**, a true dilemma never pits "Saint" against "Cartoon Villain." Every major choice in *Crash Camp* forces a trade-off between **Survival, Trust, and Truth**.

| # | Scene | The Dilemma | Option 1 (Cost & Payoff) | Option 2 (Cost & Payoff) | Option 3 (Cost & Payoff) |
| :-: | :--- | :--- | :--- | :--- | :--- |
| **1** | **Scene 05** *(Meeting Mara)* | Mara is injured, armed with a trauma kit, and lying about her manifest name. | **Share Your Rations & Splint Her First:** Costs 1 food ration; builds `Trust_Mara +1` so she shares the Station 9 toxicity truth earlier. | **Confront Her Forged Name Immediately:** Keeps rations; Mara turns guarded (`Trust_Mara -1`) and withholds the assay details until Act IV. | **Demand Case 04-B's Location First:** Frames Cole as a corporate fixer; Mara suspects Cole is Vanguard (`Trust_Mara -2`). |
| **2** | **Scene 07** *(The Old Camp)* | Cole finds Hannah's journal and sees Tom flinch at the name *Charter 218*. | **Share Hannah's Journal Openly with Mara & Tom:** Exposes Cole's personal wound (`Camp_Cohesion +1`); cracks Tom's hostility early. | **Pocket the Journal Quietly:** Keeps Cole's vulnerability hidden; Tom stays cold and defensive through Act IV. | **Press Tom Hard About Charter 218:** Forces early tension—Tom clams up, stalling camp cooperation until the Storm. |
| **3** | **Scene 11** *(The Storm)* | Shelter collapses on Tom while a silhouette slips out into the blizzard with the ELT beacon. | **Stay to Brace the Roof & Save Tom:** Saves Tom cleanly (`Camp_Cohesion +1`, Tom's deep loyalty); saboteur escapes unseen, delaying proof until Outpost 4. | **Chase the Silhouette Into the Whiteout:** Recovers the ditched beacon + Halvorsen's glove strap (`Early_Suspect_Dax = true`); Tom worsens, shelter loses fuel, Mara furious. | **Order Jun to Track While You Guard Fire:** Splits risk—Jun gets frostbitten fingers (slower Act VI rig) but spots Halvorsen's direction north. |
| **4** | **Scene 14** *(The Truth)* | Halvorsen exposes **Waiver #HB-884** with Cole's signature in front of the entire group. | **Confess Publicly ("I signed it. And it killed my sister."):** Strips Halvorsen's leverage (`Cole_Confessed = true`), earns Tom's forgiveness & Elena's defiance; Cole accepts future prosecution. | **Deflect / Frame It as Routine Audit Paperwork:** Preserves short-term command status (`Cole_Confessed = false`), but Tom withdraws and Mara distrusts Cole's motives. | **Burn the Waiver Page Quietly Before Leaving Outpost 4:** Erases Cole's legal guilt—if Jun catches him, `Camp_Cohesion -2` and **Ending B** loses its moral core. |
| **5** | **Scene 14 & 19** *(Halvorsen & Case 04-B)* | What to do with Halvorsen at Outpost 4—and whether Case 04-B boards the SAR chopper at dawn. | **Restrain Halvorsen + Carry Case 04-B Out:** Highest danger on the ridge climb, unlocks **Ending B (Burn the Ledger)** with live testimony. | **Exile / Leave Halvorsen + Abandon Case 04-B:** Cleanest physical escape (**Ending A: Quiet Extraction**), but Vanguard escapes untouched. | **Hold the Ridge Override Alone / Stay Behind:** Unlocks **Ending D (The Last Watch)** or **Ending C (Off the Manifest)**. |

---

## 2. Dialogue Style & Subtext Guide (*Game Narrative Toolbox*, Ch. 7)

All dialogue in Crash Camp is engineered to match the physical, restrained HUD in `style_guide.txt` and `DialogueUI.js`:

1. **The 25-Word Breath Rule:** People freezing at -25°C do not deliver 80-word monologues. Standard dialogue boxes stay between **10 and 30 words**—short bursts punctuated by physical cues (shivering, fire crackle, boot crunch).
2. **Subtext Over Exposition:** Characters rarely state their exact feelings. Tom doesn't say *"I feel guilty about your sister"*—he says *"Put your gloves on before you drop the wrench, Mercer."*
3. **Zero "As You Know" Lore Dumps:** Never have two characters explain Station 9 to each other if both worked there. Let the player deduce context from shorthand (*"Borehole 9"*, *"the thaw"*, *"Whitepine clearance"*).
4. **Action Beats Inside Silence:** Leave intentional quiet stretches between exchanges during traversal and fire-tending so the wind and fire audio carry half the emotional weight.

---

## 3. Vertical-Slice Sample Scripts

These three short vertical-slice scripts establish the exact narrative tone, rhythm, and branching feel across early, mid, and late acts.

---

### Sample Script 1 — Act I / II Transition: The Scored Brass *(Scene 03 — Morning After)*

**Setting:** Pale gray dawn over the Crash Clearing. Smoke ribbons thin into still freezing air. Cole kneels beside the sheared port turbine.

> **[OBJECT INSPECTION — PORT ENGINE FUEL LINE]**
> *Frozen kerosene stains the drift yellow-brown. The brass cutoff collar isn't bent or torn by pine trunks. Two clean, parallel tool grooves bite halfway through the threads.*
>
> **COLE** *(quiet, breath fogging)*
> "That's not ice."
>
> *[He stands, scanning the clearing. The beacon sits silent on a snow-dusted crate—screen still faintly lit: `ACK: CH-V4`.]*
>
> **COLE**
> "Four hours since dawn. No choppers. No guard channel. Just V-4."
>
> *[Camera/gaze follows two sets of tracks leaving the scorched tail section: one staggered, crimson-flecked line breaking east into dense spruce; one crisp, steady stride heading straight north.]*
>
> **COLE**
> "One of them's bleeding. The other one knew where he was going."

---

### Sample Script 2 — Act II Climax: First Human Friction *(Scene 05 — The Other Survivor)*

**Setting:** Beneath a snow-draped spruce windfall at dusk. **Dr. Mara Okafor** sits braced against a trunk, a makeshift splint lashed to her left ankle, one gloved hand resting near a heavy aluminum trauma latch.

> **MARA**
> "Stay where the light hits you. Hands out of your pockets."
>
> **COLE**
> "Seat 2B. Cole Mercer. I followed your blood from the tail."
>
> **MARA** *(exhales slowly, still guarded)*
> "Then you know I'm not running anywhere. Drop the pack if you're staying."
>
> **PLAYER CHOICE:**
> - **[1] Toss her an emergency ration first.** *(Costs 1 Ration | `Trust_Mara +1`)*
> - **[2] Hold up her dropped Station 9 ID.** *("Manifest said S. Alverez, male. Want to explain Dr. Okafor?")*
> - **[3] Ask about Case 04-B.** *("The titanium case bolted under my seat is gone. Did you see who took it?")*

*If Player selects **[2] Hold up her dropped Station 9 ID**:*

> **COLE**
> "You dropped this half a mile back. Manifest listed Seat 4A as S. Alverez. Male."
>
> **MARA** *(doesn't blink; voice drops colder)*
> "And the manifest listed you as Halcyon's compliance escort. Tell me, Mr. Mercer—when Halcyon sends an escort in November, do they usually mention what's inside the box?"
>
> **COLE**
> "Decommissioned site records. Routine custody."
>
> **MARA**
> "Eleven men died in Borehole 9, Mercer. That wasn't a rockslide, and what I put inside your box before the latches closed isn't 'routine.'"
>
> *[Wind hisses through the spruce needles. She shifts her splinted ankle with a tight wince.]*
>
> **MARA**
> "Someone unbolted Case 04-B while you were unconscious and walked north. So decide right now: are you working for the people who downed that plane—or are you going to help me build a fire before we both lose our toes?"

---

### Sample Script 3 — Act V Climax: The Mirror *(Scene 14 — The Truth)*

**Setting:** Inside **Relay Outpost 4**. A single amber work-lamp hums off the diesel generator. On the steel bench: **Case 04-B** (bone-dry), the open **Corridor Ledger**, and the silent **CVR recorder** that just played Captain Bell's last words. **Tom**, **Mara**, **Elena**, and **Jun** stand tight along the frost-rimed steel wall. **David Halvorsen** leans calmly near the bulkhead door, flare pistol resting loosely against his thigh—unpanicked, measuring the room.

> **JUN** *(voice shaking, pointing at the CVR)*
> "You heard Bell. Port cutoff didn't ice over—you tripped it from the bulkhead."
>
> **HALVORSEN**
> "Crosswind pushed us nine miles south of the shelf. Wasn't supposed to be a week in the trees, kid. Just a clean transfer."
>
> **ELENA** *(tears freezing on her cheeks)*
> "You told me it was a customs reroute! You said nobody gets hurt if I set the ELT to V-4—"
>
> **HALVORSEN** *(never raising his voice)*
> "And you typed the code in, Elena. Twice. Don't act like we're different species now."
>
> *[He slides one single stapled sheet across the scarred metal table—stopping right in front of **Cole** and **Tom**.]*
>
> **HALVORSEN**
> "Go ahead, Kowalski. Read page one. Look who cleared Kestrel Air's private corridor three and a half years ago."
>
> *[Silence drops heavier than the snow outside. Tom's eyes drop to the signature line: `WAIVER #HB-884 — C. MERCER`. His jaw locks.]*
>
> **TOM** *(barely audible)*
> "I saw your name on the old sheet three years back... I told myself it was another Mercer. Jesus Christ, Cole. That was your own sister on 218."
>
> **HALVORSEN** *(looking straight at Cole—the Shadow holding up the mirror)*
> "You signed the first sheet of paper, Mercer. I just finished the audit. Leave Case 04-B on this bench, walk down the hill, and when the ceiling lifts we all tell the same quiet story. Nobody freezes. Nobody goes to prison."
>
> **PLAYER CHOICE (DEFINING MOMENT):**
> - **[1] Own the Waiver Publicly.** *("I signed it. I let them call it routine, and Hannah died on that ridge. I'm done signing quiet stories.")* -> Sets `Cole_Confessed = true`; breaks Halvorsen's hold on the room; Elena steps forward with the Vanguard jammer bypass codes.
> - **[2] Deflect & Push Tactical Control.** *("That was three years ago—and I didn't pull a fuel cutoff on ten people. Drop the pistol, Halvorsen.")* -> Sets `Cole_Confessed = false`; escalates directly to standoff while Tom backs away coldly.
> - **[3] Stall to Reach the Generator Kill-Switch.** *(Physical tactical play—kills the amber lamp, plunging Outpost 4 into pitch black to rush Halvorsen's flare pistol.)*

---
<!-- NAV_FOOTER -->
[← 04 — Mystery & Clue Architecture](./04_mystery_and_clue_architecture.md) &nbsp;|&nbsp; [Table of Contents](./README.md) &nbsp;|&nbsp; [06 — Schell Lenses Audit →](./06_lenses_audit_checklist.md)

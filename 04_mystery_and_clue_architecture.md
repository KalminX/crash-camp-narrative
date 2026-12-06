# 04 — Mystery, Sabotage & Diegetic Clue Architecture

> **Craft Frameworks Applied:** *The Game Narrative Toolbox* (Ch. 3 — Environmental Storytelling & Lore Delivery), Fair-Play Detective/Mystery Structure, *The Art of Game Design* (Lens of Indirect Control & Lens of Curiosity).

---

## 1. The Unredacted Truth Bible (Authoritative Canon)

This section is the ground truth against which every scene, line of dialogue, and physical prop is checked. **No clue may ever contradict these facts.**

### What Happened Three Years Ago (Charter 218)
1. **Cole Mercer** signed **Compliance Waiver #HB-884** clearing Halcyon Boreal's flight vendor (*Kestrel Air*) despite overdue fuel-manifold inspections.
2. Six months later, **Hannah Mercer** (junior hydrologist at Station 9) discovered early toxic heavy-metal brine seepage near Borehole 9 and booked a flight south aboard **Charter 218 (`N-218KA`)** carrying her field logs.
3. **Vanguard Recovery** sabotaged Charter 218 over the Kestrel Basin iron-ore dead-zone, then paid Whitepine Strip mechanic **Tomasz Kowalski** hush money (clearing his late wife's hospital debt) to sign a backdated de-icing clearance so the crash looked like winter icing.
4. Hannah survived the crash for **19 days** at **The Old Camp**, spotted the red obstruction light on Kestrel Ridge, reached **Relay Outpost 4**, found Charter 218's stripped transponder, recorded a **final cassette tape** with 121.5 MHz override instructions, and died trying to cross Kestrel Saddle in a whiteout.

### What Happened on Flight 402 (Day 0 — Nov 14)
1. Fourteen months ago, the **Thaw Breach** collapsed Borehole 9, killing 11 technicians. Halcyon sealed Station 9 for decommissioning and contracted **Cole Mercer** to escort the sealed titanium compliance archive (**Case 04-B**) south—assuming a compliant auditor who already signed #HB-884 would stay quiet.
2. Two days before takeoff, Station 9 whistleblower **Dr. Henrik Lind** died abruptly. **Dr. Mara Okafor** forged her way onto Flight 402 under a canceled technician's name (*"S. Alverez"*) and slipped Lind's unredacted groundwater toxicity assays inside **Case 04-B** before the custody seal closed.
3. Vanguard learned the assays had left Station 9 and dispatched **David Halvorsen** onto Flight 402. Before departure at Whitepine Strip:
   - Vanguard coerced logistics clerk **Elena Vasquez** into filing an off-corridor transponder plan and setting Flight 402's Emergency Locator Transmitter (ELT) to **Channel V-4** (Vanguard's private ridge relay) instead of public `121.5 MHz`.
   - **Jun Park** overheard a Vanguard frequency test mentioning `N-402HB` and stowed away on the aft jump seat.
   - **Halvorsen** scored and rigged the port engine's manual fuel-cutoff relay so he could force a controlled descent near **Relay Outpost 4**, walk off with Case 04-B, and let Vanguard's winter chopper erase the scene.
4. **Why the Plan Went Wrong:** Entering the Kestrel whiteout, Halvorsen stepped behind the cockpit bulkhead and tripped the fuel cutoff (captured on Captain Bell's CVR). Unforeseen 65-knot shear winds threw the crippled twin-turboprop **9 miles south** of Outpost 4 onto the basin floor. Four people died on impact; six survived.
5. **What Halvorsen Did Before Act IV:** Uninjured in the aft bulkhead, Halvorsen unbolted Case 04-B from seat 2B while Cole was unconscious, hiked north in clean gaiters/boots, locked Case 04-B dry inside Relay Outpost 4, and started the diesel generator—only to realize the storm ceiling was locking in for 6 days. Needing fire, warmth, and eyes on the witnesses until Vanguard's Sweep-2 could fly, he grabbed two ration crates from Outpost 4 and walked back into **Pine Hollow (Scene 10)** posing as a lost survivor.

---

## 2. Three-Layer Fair-Play Reveal Architecture

Great mysteries never cheat the player. Every twist in Act V is **visibly planted** in Acts I–IV under a plausible surface reading:

```mermaid
flowchart LR
    L1["LAYER 1 (Acts I-II): Surface Assumption — Freak blizzard & dead radio"] --> L2["LAYER 2 (Acts III-IV): Pattern Breaks — Scored valve, forged seat, old camp, V-4 sweep, soot-free boots"]
    L2 --> L3["LAYER 3 (Act V): The Full Ledger — Outpost 4, CVR audio, Hannah's tape, Waiver #HB-884, Halvorsen unmasked"]
```

| Clue ID | Found In | Surface Misreading (First Glance) | True Meaning (After Act V) |
| :--- | :--- | :--- | :--- |
| `CLUE_01` | Scene 00 / 01 | Seat 2B bracket broke in impact; Case 04-B was thrown into the snow. | The retaining bolts were **unscrewed cleanly**—Halvorsen removed Case 04-B minutes after impact while Cole was out cold. |
| `CLUE_02` | Scene 02 | `SIGNAL ACKNOWLEDGED — CHANNEL V-4` means rescue heard us. | `V-4` is Vanguard's private ridge relay, pre-programmed by Elena under duress. Cole accidentally gave Vanguard the crash coordinates. |
| `CLUE_03` | Scene 03 | Port engine fuel line sheared on spruce trunks. | Brass threads show **parallel tool scoring** from Halvorsen's pre-flight sabotage. |
| `CLUE_04` | Scene 03 / 04 | Manifest error (*"S. Alverez, Male"*) is sloppy winter paperwork. | Mara Okafor took a canceled technician's boarding pass to smuggle Station 9's toxicity assays south. |
| `CLUE_05` | Scene 03 | Two boot trails mean two survivors fled in panic. | The limping bloody trail east is Mara; the brisk, straight trail north is Halvorsen carrying Case 04-B straight toward Outpost 4. |
| `CLUE_06` | Scene 07 | The Old Camp belonged to unlucky hikers or an old survey crew. | It was **Hannah Mercer's** 19-day camp from Charter 218—proving Halcyon has used Kestrel Basin as a disposal corridor for years. |
| `CLUE_07` | Scene 10 | Halvorsen is a seasoned outdoorsman who kept his gear tidy. | His boots have **zero black jet-fuel soot**, and his "salvaged" ration crates have **dry cardboard seals**—taken from Outpost 4's storage shelf, not the burning snow wreckage. |
| `CLUE_08` | Scene 11 | Someone panicked during the blizzard and tried to call for help. | Halvorsen re-pinged the ELT on `V-4` so Vanguard's Sweep-2 would lock Pine Hollow's new coordinates once the storm ceiling broke. |

---

## 3. Diegetic Artifact Catalog (Formatted for `DialogueUI`)

Each inspectable artifact is written to fit Crash Camp's restrained, physical `DialogueUI.js` format: **short, tactile, zero exposition bloat, high forensic payoff.**

### Act I Artifacts

#### `ART-01` — Seat 2B Custody Bracket *(Scene 01 — Fuselage Floor)*
> **TAG:** `SEAT 2B — CARGO MOUNT`
> **TEXT:** *"Steel tie-down plate bolted to the cabin rail. Empty. The four hex bolts aren't sheared—they're lying loose in the frost beside the seat track. Somebody didn't lose Case 04-B in the crash. Somebody unscrewed it."*

#### `ART-02` — Emergency Beacon Readout *(Scene 02 — Dawn)*
> **TAG:** `ELT BEACON — LOG OUTPUT`
> **TEXT:** *"TRANSMISSION LOCKED. RELAY ACK: CH-V4 [KESTREL NORTH]. No standard 121.5 MHz civil guard ping. Just four amber characters pulsing in the gray light—and then nothing but wind."*

---

### Act II Artifacts

#### `ART-03` — Soaked Flight Manifest *(Scene 03 — Cockpit Clipboard)*
> **TAG:** `FLIGHT MANIFEST — N-402HB`
> **TEXT:** *"Charter: Whitepine Strip to Fort Nelson. Crew: 2. Passengers: 7 listed. Seat 4A reads 'S. ALVEREZ (M)'—but the woman in the dark coat sat in 4A. Seat 1C is stamped 'D. HALVORSEN — ASSET ESCORT.' No entry at all for the kid in the aft jump seat."*

#### `ART-04` — Port Engine Fuel Manifold *(Scene 03 — Detached Turbine)*
> **TAG:** `PORT ENGINE — FUEL LINE`
> **TEXT:** *"Frozen kerosene coats the snow, but look at the brass cutoff collar: two clean, parallel file marks biting halfway through the threads. Pine branches don't leave machinist grooves."*

#### `ART-05` — Dropped Station 9 ID Badge *(Scene 04 — Timberline Trail)*
> **TAG:** `HALCYON BOREAL ID — FROSTED`
> **TEXT:** *"Lanyard snapped on a spruce branch above fresh blood drops. Photo matches the woman from Seat 4A: DR. MARA OKAFOR — MEDICAL / TOXICOLOGY, STATION 9. Cleared 'DECOMMISSIONING ONLY.' Not a single mention of her on the flight manifest."*

---

### Act III Artifacts

#### `ART-06` — Hannah's Cracked Ski Goggles *(Scene 07 — The Old Camp)*
> **TAG:** `CRACKED GOGGLES — SNOWDRIFT`
> **TEXT:** *"Yellow-tinted alpine lenses, spider-webbed down the left side. The frayed elastic strap is spliced together with a neat double-wrap of red electrical tape. Hannah fixed every loose strap she ever owned the exact same way."*

#### `ART-07` — Hannah Mercer's Field Journal *(Scene 07 — Waterproof Pouch)*
> **TAG:** `FIELD JOURNAL — H. MERCER (NOV, 3 YEARS AGO)`
> **TEXT:** *"DAY 14: No search planes. Found the tail beacon—frequency crystal was swapped out before takeoff. Charter 218 wasn't icing. DAY 19: Saw a steady red obstruction light high on the north ridge through the break in the clouds. Leaving the camp at dawn. Bearing 018 true. If anyone finds this—don't trust the relay."*

#### `ART-08` — Intercepted VHF Sweep Burst *(Scene 08 — Repeater Ridge)*
> **TAG:** `VHF INTERCEPT — ENCRYPTED BURST`
> **TEXT:** *"...Vanguard-Actual to Sweep-2... Beacon 402 pinged Kestrel South, grid 4-echo... storm ceiling holds 72 hours... hold bird at Whitepine until visibility clears... confirm Case 04-B intact on arrival... standard zero-witness protocol applies..."*

---

### Act IV Artifacts

#### `ART-09` — Halvorsen's Ration Crate Seal *(Scene 10 — Optional Camp Inspection)*
> **TAG:** `RATION CRATE — SEAL #VR-09`
> **TEXT:** *"Halvorsen said he pulled these two crates from the burned tail section. The waxed cardboard corners are crisp, bone-dry, and smell faintly of diesel oil—not jet fuel or scorched spruce."*

#### `ART-10` — Snapped Tactical Glove Strap *(Scene 11 — Only if Player Chases Silhouette)*
> **TAG:** `RIPPED NYLON STRAP — RIDGE TRAIL`
> **TEXT:** *"Caught on a frozen juniper branch ten paces from the re-triggered ELT beacon. Matte black Kevlar-weave wrist tab—matches the cold-weather tactical gloves Halvorsen keeps clipped inside his parka."*

---

### Act V Artifacts (Relay Outpost 4)

#### `ART-11` — Cockpit Voice Recorder (CVR) Transcript *(Scene 13 — Radio Bench)*
> **TAG:** `CVR PLAYBACK — FLIGHT 402 (FINAL 14s)`
> **TEXT:** *"[BELL]: Icing's heavy, holding 9,200—wait. Port cutoff light just went amber. Who opened the bulkhead door? Hey—step back from the console—[ALARM TONE]—engine one's dead! Get back to your—[STATIC / IMPACT]"*

#### `ART-12` — Hannah's Final Cassette Tape *(Scene 13 — Outpost Desk)*
> **TAG:** `MICROCASSETTE — H. MERCER`
> **TEXT:** *"[BREATHING HARD, DIESEL HUM]: ...made it to the ridge shed. Charter 218's transponder is sitting in a metal locker like a trophy. They run a dead-zone relay out of here... I'm too frostbitten to wait them out. Leaving my notes taped under the console: bridge pins 4 and 7 on the saddle mast to force public 121.5 MHz. Cole—if you're ever stupid enough to come looking—don't walk out quiet."*

#### `ART-13` — The Corridor Ledger & Waiver #HB-884 *(Scene 13 — Locked Cabinet)*
> **TAG:** `CORRIDOR LEDGER — PAGE 01`
> **TEXT:** *"Four steel aircraft tail-tags clipped to the cover: N-114, N-189, N-218KA, and an empty hook stamped N-402HB. Inside: Elena Vasquez's off-corridor transponder filing; Tomasz Kowalski's $42,000 hospital wire receipt; David Halvorsen's Vanguard retainer. And stapled to the very front—the document that authorized Kestrel Air's private corridor three and a half years ago: COMPLIANCE WAIVER #HB-884. Signed: C. MERCER."*

---
<!-- NAV_FOOTER -->
[← 03 — Master Story Architecture](./03_master_story_architecture.md) &nbsp;|&nbsp; [Table of Contents](./README.md) &nbsp;|&nbsp; [05 — Dilemmas & Dialogue Guide →](./05_dilemmas_and_dialogue_guide.md)

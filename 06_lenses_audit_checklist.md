# 06 — Jesse Schell Lenses & Game Narrative Toolbox Audit

> **Craft Frameworks Applied:** *The Art of Game Design: A Book of Lenses* (Jesse Schell — 12 Core Narrative, Character, World & Pacing Lenses) and *The Game Narrative Toolbox* (Ch. 9 — Narrative Troubleshooting & Production Readiness).

This document serves as the **quality gate** for the Crash Camp Narrative Direction Bible (`00` through `05`) before any dialogue scripting, voice casting, or Three.js scene integration begins.

---

## 1. Jesse Schell's 12-Lens Story Audit

| # | Schell Lens | Core Question Asked | Crash Camp Audit Result | Status |
| :-: | :--- | :--- | :--- | :---: |
| **1** | **Lens of the Elemental Tetrad** | Do Mechanics, Story, Aesthetics, and Technology work as one cohesive whole? | Feeding the fire = keeping trust alive; powering the beacon = unknowingly alerting Vanguard; utilitarian dark-earth UI (`style_guide.txt`) mirrors the grounded industrial conspiracy; isolated scenes + 5 `GameState` flags support Foldback branching cleanly. | **PASS** |
| **2** | **Lens of Unification** | Does every element reinforce the single Controlling Idea (*costly honesty vs. self-preserving secrecy*)? | Every survivor hides a real sin tied to Station 9 or Charter 218; Halvorsen is Cole's dark mirror; all 4 endings directly answer whether safety bought with silence is worth keeping. | **PASS** |
| **3** | **Lens of the Story Machine** | Does player action generate story—rather than merely pausing gameplay for cutscenes? | Scene 02's survival loop triggers the Act III Vanguard intercept; Scene 11's blizzard choice splits time between rescuing Tom or exposing Halvorsen; Scene 17 echoes Scene 02's exact mechanics at collective stakes. | **PASS** |
| **4** | **Lens of the Obstacle** | Are obstacles varied, escalating, and meaningful to the narrative? | Obstacles evolve cleanly across Acts: Cold/Fire (Act I) -> Tracking/Suspicion (Act II) -> River/Gatekeeper/Past Trauma (Act III) -> Status Conflict/Blizzard (Act IV) -> Moral Exposure (Act V) -> Coordinated Ridge Ascent & Final Night (Act VI). | **PASS** |
| **5** | **Lens of Indirect Control** | Does the world guide the player organically without heavy HUD arrows? | Smoke plumes, beacon LEDs, scored brass, twin boot trails, red-taped goggles, soot-free boots, and distant ridge obstruction lights pull curiosity naturally. | **PASS** |
| **6** | **Lens of the World** | Does the world feel consistent, physically believable, and larger than the playable clearing? | Magnetite dead-zone explains why ELTs hit Outpost 4 instead of 121.5 MHz; 6-day storm ceiling creates an organic ticking clock; micro-valley implies Halcyon/Vanguard without exposition dumps. | **PASS** |
| **7** | **Lens of Character Function** | Does every character earn their place mechanically *and* narratively? | Zero filler NPCs: Mara (medicine/assays), Tom (craft/forensics), Elena (codes/morale), Jun (comms/CVR), Halvorsen (security/status rivalry/antagonist). | **PASS** |
| **8** | **Lens of the Interpersonal Circumplex** | Are characters well-distributed across Dominance/Submission and Warmth/Hostility? | Yes: Tom (Dom/Hostile-Loyal), Mara (Dom/Warm-Guarded), Halvorsen (Dom/Cool-Hostile), Elena (Sub/Warm), Jun (Sub/Prickly), Cole (Center, player-steered). | **PASS** |
| **9** | **Lens of the Character Web** | Do NPCs have rich relationships with *each other*, not just with the player? | Yes: Halvorsen intimidates Elena; Tom suspects Halvorsen's clean boots; Mara suspects Elena's roster edits; Tom & Jun form a reluctant engineering duo; Mara & Jun hunt Station 9's truth together. | **PASS** |
| **10** | **Lens of Status** | Do power dynamics shift visibly over time? | Status flows from Cole/Mara -> Tom's gatekeeping -> Halvorsen's charismatic takeover in Act IV -> total collapse in Act V -> earned collective trust (or brittle isolation) in Act VI. | **PASS** |
| **11** | **Lens of Character Transformation** | Do characters measurably change under pressure and player choices? | Every survivor has a mapped Start State, Midpoint Crack, and conditional High-Trust vs. Low-Trust End State tied to `Camp_Cohesion` and `Cole_Confessed`. | **PASS** |
| **12** | **Lens of the Interest Curve** | Are tension peaks balanced with intentional breathing valleys, building to a higher final climax? | Yes: deliberate valleys at Scenes 03 (dawn forensics), 07 (Hannah's camp), 09 (building Pine Hollow), and 15 (pre-climb prep) separate escalating peaks at Scenes 02, 08, 11, 14, and 17. | **PASS** |

---

## 2. *The Game Narrative Toolbox* (Ch. 9) Troubleshooting Check

| Pitfall Checked | Diagnostic Question | Verification & Safeguard Built Into Bible |
| :--- | :--- | :--- |
| **Ludonarrative Dissonance** | Does gameplay contradict the story's tone? | Prevented: scavenging is scarce and grim, fire requires constant tending, and there is no superhero combat—conflict is environmental, forensic, and psychological. |
| **Combinatorial Branching Trap** | Will choices explode production scope across 19 scenes? | Prevented via **Foldback Structure** ([03_master_story_architecture.md](./03_master_story_architecture.md)): only **5 persistent flags** govern branching reactivity across scenes and unlock the 4 endings. |
| **Unfair / Ass-Pull Twist** | Does Act V's saboteur reveal come out of nowhere? | Prevented via **Three-Layer Clue Architecture** ([04_mystery_and_clue_architecture.md](./04_mystery_and_clue_architecture.md)): 8 concrete fair-play clues (`CLUE_01`–`CLUE_08`) are planted across Scenes 00–11. |
| **Passive Protagonist Syndrome** | Does the player merely watch NPCs drive the plot? | Prevented: Cole actively sets camp strategy, chooses whether to save Tom or chase the saboteur in the storm, decides whether to confess Waiver #HB-884, determines Halvorsen's fate, and controls the final extraction choice. |
| **Wall-of-Text UI Overload** | Will lore artifacts clash with Crash Camp's physical HUD? | Prevented: every artifact in `ART-01`–`ART-13` and every vertical-slice line obeys the **10–30 word breath rule** and restrained physical tagging tailored to `DialogueUI.js`. |

---

## 3. Watch-Items for Future Implementation (When Moving From Story to Engine)

When you eventually transition from narrative design into Three.js / scene scripting, keep these **3 design watch-items** flagged early:
1. **Scene 00 (Prologue) Visual Clarity:** Ensure the 2–3 second glimpse of Halvorsen stepping from the cockpit bulkhead and wiping his cuff reads clearly in dim cabin lighting—otherwise players miss `CLUE_01`'s earliest visual seed.
2. **Scene 10 (Camp Arrival) Pacing:** Give Halvorsen at least one genuinely helpful camp moment *before* the Scene 11 blizzard hits so his Act V unmasking feels like a real betrayal rather than an obvious villain entrance.
3. **Scene 17 (The Final Night) Echo:** Mirror the exact fire/beacon HUD rhythm from Scene 02 (*The Last Fire*)—upgraded with survivor warmth/generator stability readouts—so players *feel* the full-circle closure mechanically without needing dialogue to point it out.

---
<!-- NAV_FOOTER -->
[← 05 — Dilemmas & Dialogue Guide](./05_dilemmas_and_dialogue_guide.md) &nbsp;|&nbsp; [Table of Contents](./README.md) &nbsp;|&nbsp; [Scripts: Prologue & Act I →](./scripts/act_0_and_1_the_crash.md)

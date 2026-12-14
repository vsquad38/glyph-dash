# GLYPH DASH — Combat Design Document (Entry #2)

**Design Pillar:** *"What Sonic is to Mario, Glyph Dash is to Zelda."*  
**Core Engine Status:** Locked & Validated (20-Room Mechanics POC)

---

## 1. Diegetic Character UI & Kinematics
To keep the player’s eyes locked on high-speed enemy routing rather than HUD corners, all core movement and combat states are rendered directly onto the character sprite.

### 1.1 The Back Number (Dash Charges & Regeneration)
* **Visual Representation:** A glowing numeral stamped onto the center of the player’s cloak/tunic.
* **Base & Upgrade Range:** Starts at **2** charges; expandable up to **6** via Tunic Crests.
* **Consumption:** Initiating a dash or executing a mid-flight **Snap-Pivot Re-Dash** consumes `1` charge.
* **Automatic Regeneration (`0.85s`):** Whenever current charges drop below `maxCharges` (whether at `1` or `0`), a `0.85s` regeneration timer runs automatically. A diegetic amber progress ring fills around the character until all charges snap back to maximum with an emerald pulse and audio chime.

### 1.2 The Arm Stripes (Dash Reach & Velocity)
* **Visual Representation:** Glowing bands (`1` to `4`) wrapped around both sleeves of the character.
* **Scaling Formula:** Each stripe extends single-dash travel distance and top speed:
  - `Dash Distance = (200 + 160 * Stripes) * ElementBonus`
  - `Dash Speed = (940 + 45 * Stripes) * ElementBonus`
  - **1 Stripe:** `360 px` reach at `985 px/s`
  - **2 Stripes:** `520 px` reach at `1030 px/s`
  - **3 Stripes:** `680 px` reach at `1075 px/s`
  - **4 Stripes:** `840 px` reach at `1120 px/s` (near full-screen traversal)
* **Aim Sightline:** While grounded/un-dashed with available charges, a dashed gradient sightline projects forward from the character to preview initial launch trajectory.

---

## 2. The High-Speed Flow Loop (Locked-In Feel)

### 2.1 Continuous Mid-Dash Steering
* **Turn Rate:** `26.0 rad/s` (`~1,490°/sec`).
* **Behavior:** Holding or tilting the Left Stick, D-Pad, or WASD/Arrow keys while dashing smoothly curves the player's velocity vector in real time. This ultra-tight turning radius lets players carve S-curves through patrol lanes, hook around frontal shields, and orbit spike pits on a single charge.
* **Active Duration Ring:** An emerald arc surrounds the player during flight, shrinking proportionally to remaining dash time (`dashTimer / dashMaxTime`).

### 2.2 Instant Snap-Pivot Re-Dash
* Pressing Dash again mid-flight immediately snaps `facing` to the current input direction, refreshes dash duration/distance, clears the per-dash hit list (`hitThisDash`), and costs `1` charge—enabling instantaneous `90°`–`180°` hairpin reversals.

### 2.3 Kill-Reset (Infinite Chain Potential)
* **Trigger:** Slaying an enemy mid-dash (or absorbing a matching elemental slime).
* **Reward:**
  1. **Active Dash Timer Reset:** `dashTimer` and `dashRemaining` immediately reset to `100%` of their maximum values, accompanied by a cyan pulse ring and ascending chime.
  2. **Charge Refund:** Refunds `+1` Back Number charge (up to `maxCharges`), or `+2` charges on an Opposite-Element Shatter.

### 2.4 Contact Vulnerability, Knockback & Pit Hazards
* **Un-Dashed Contact:** Touching any enemy hitbox while not dashing deals **1 Heart** of damage (out of `5` base hearts), launches the player backward at `440 px/s` (`0.22s` knockback lock), triggers `0.045s` hitstop, and grants `0.95s` of flashing invulnerability frames.
* **Pit Hazards:** While dashing, the player glides safely across spike pits and chasms. Ending a dash over a pit triggers a hazard reset back to the room entry point.

---

## 3. Collision Priority & Arsenal Matrix
When a dashing player intersects an enemy hitbox, the engine resolves interactions in the following strict priority order:

1. **Directional Shields (*Aegis / Warden*):** Frontal arc (`±81°` from enemy facing) blocks all standard dashes. Player must curve or snap-pivot behind the enemy's rear arc. Without Rubber Suit: `-1 Heart` Shield Bash + knockback. With Rubber Suit: reflects dash angle cleanly (`SHIELD BOUNCE!`).
2. **Thick Armor (*Iron Boars*):** Requires `swordTier >= enemy.armor` (`0` = Bare, `1` = Steel Rapier, `2` = Void Lance). Without Rubber Suit: `-1 Heart` Armored Repel + knockback. With Rubber Suit: reflects dash angle (`ARMOR DEFLECT!`).
3. **Elemental Attunement (*Fire, Water, Volt, Ice*):** Same Element absorbs enemy, escalates Tier (`1 → 2 → 3`), refunds `+1` charge, and resets active dash timer. Opposite Element (*Volt↔Water*, *Fire↔Ice*) triggers instant Shatter kill, refunds `+2` charges, and resets active dash timer.
4. **Demolition Fuse (*Bomb Tagging*):** Phase-shifts through the enemy without stopping and attaches a sticky bomb (`bombCount + 1`). Pressing **Detonate** blows up all tagged foes simultaneously for `Damage = (Total Tagged Charges)^2`.
5. **Kinetic Strike (*Standard & Overcharged*):** Deals `1` base damage (`4` at Elemental Tier 2; `16` at Tier 3 Supernova). Lethal hits trigger **Kill-Reset**.

### Passive Physics Gear: The Rubber Suit
* Normally, colliding with an arena boundary or interior block terminates the dash and initiates cooldown. With the **Rubber Suit** equipped, wall impacts reflect the velocity vector across the surface normal, clear `hitThisDash` so enemies can be struck on the rebound, and preserve the active dash chain.

---

## 4. Enemy & Boss AI Archetypes
1. **Skitterers (Fodder / Patrols):** Low-HP (`1 HP`) swarmers that hold formation or patrol straight horizontal/vertical lanes (`190–250 px/s`).
2. **Pursuit Stalkers (Chasers):** Aggressively track and pursue the player (`130–160 px/s`).
3. **Aegis Knights (Directional & Tracking):** Carry a `162°` frontal tower shield (`#38bdf8`) and expose a vulnerable crimson back arc. Tracking variants rotate toward the player (`2.1–2.7 rad/s`).
4. **Iron Boars (Armored & Telegraph Chargers):** Protected by heavy hides (`Armor 2`). Charger variants project a red dashed telegraph line (`0.65s` wind-up), bull-rush at `520 px/s`, and enter a `1.05s` recovery window.
5. **Sentinel Orbiters (Circular Slipstreams):** Revolve around hazards or bosses at fixed radii and angular velocities (`±1.35 to ±2.1 rad/s`).
6. **Elemental Slimes & Wardens (Elemental / Bosses):** Multi-HP constructs (`16–25 HP`) testing Tier 3 Overcharge, `Chain²` bombs, and multi-phase shield/charge patterns.

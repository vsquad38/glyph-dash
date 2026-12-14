# ⚡ GLYPH DASH

> *"What Sonic is to Mario, Glyph Dash is to Zelda."*

A high-speed, top-down kinetic action-adventure inspired by the original 1986 *The Legend of Zelda*. Drop into a sprawling, interconnected world with zero hand-holding and turn your own body into a high-velocity projectile.

---

## 🎮 Core Mechanics & Diegetic UI

Instead of cluttering the screen with stamina bars, all movement and combat metrics are rendered directly onto your character sprite:

* **The Back Number (Consecutive Dash Charges):** A glowing numeral stamped onto your tunic shows how many dashes you can chain in a row (`2` to `6`). Charges automatically regenerate after a `0.85s` cooldown—or refill mid-flight whenever you score a kill.
* **The Arm Stripes (Dash Reach & Speed):** Glowing bands (`1` to `4`) wrapped around your sleeves dictate single-dash distance (`360px` up to `840px`) and top speed.
* **Continuous Mid-Dash Steering:** Carve ultra-tight S-curves (`26.0 rad/s` turn rate) mid-flight with your analog stick, D-pad, or WASD, or press Dash again for an instant hairpin snap-pivot.
* **Flow-State Kill-Reset:** Slaying an enemy mid-dash immediately resets your active dash timer and refunds `+1` charge, letting you clear entire rooms on a single initial dash.

---

## ⚔️ Arsenal & Physics Gear

* **The Rubber Suit:** Reflects your trajectory off walls, shields, and heavy armor without breaking your dash chain.
* **Kinetic Blades (Steel Rapier → Void Lance):** Pierces thick-skinned Iron Boars that otherwise repel bare dashes.
* **Demolition Fuse:** Phase-shift through enemies to plant sticky bombs, then press **Detonate** to deal `Chain²` damage (`5 tagged = 25 DMG`).
* **Elemental Attunement (Fire, Water, Volt, Ice):**
  * **Opposite Shatter** (*Volt ↔ Water*, *Fire ↔ Ice*): Instant 1-hit shatter + `+2` dash charge refund.
  * **Same-Element Overcharge:** Absorb matching enemies to escalate from Tier 1 to Tier 3 Supernova (`16 DMG`).

---

## 🕹️ Controls

| Action | Gamepad (Xbox / PS / Switch) | Keyboard & Mouse |
| :--- | :--- | :--- |
| **Move & Steer Mid-Dash** | Left Analog Stick / D-Pad | `W A S D` / Arrow Keys |
| **Dash / Snap-Pivot** | `A` / `X` / `RT` | `Space` / `J` / `Z` / Left Click |
| **Detonate Bombs** | `B` / `Circle` / `LT` | `Shift` / `F` / `K` / `X` |
| **Switch POC Room (1–20)** | `LB` / `RB` | `Q` / `E` or `[` / `]` |
| **Quick Reset Room** | `Y` / `Triangle` | `R` |

---

## 📂 Repository Structure

```text
glyph-dash/
├── index.html                        # Playable 20-Room HTML5 & Gamepad POC
├── docs/
│   └── glyph_dash_combat_design.md   # Locked-in Combat & Kinematics Design Doc
└── README.md
```

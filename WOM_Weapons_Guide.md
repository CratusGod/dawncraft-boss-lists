# Weapons of Miracles (WOM) — Deep-Dive Guide (DawnCraft)

> Tailored to this server's exact `WeaponsOfMiracles-18.1.7.38.jar` build, DawnCraft villager quests, Paragliders stamina rules, and Sword Soaring restrictions.

---

## Quick Reference: All Obtainable Weapons

| Weapon | Category / Role | Base Dmg Mod (Total) | Atk Speed | Stamina / Swing | Innate Skill (`R`) | Primary Obtain Methods |
|---|---|---:|---:|---:|---|---|
| **Moonless** | Tachi / Stance Hybrid | +6.0 (7.0) | -2.4 | 3 | *Lunar Eclipse* (160, 2 stacks) | Desert Pyramid chests, Quest `0164`, Ruby Grade |
| **Antitheus** | Scythe / Wither Drain | +7.0 (8.0) | -2.1 | 3 | *Demonic Ascension* (666) | Quest `0161`, Ruby Grade |
| **Satsujin** | Katana / Iaido Burst | +6.0 (7.0) | -1.8 | Default | *Sakura State* (60, 8 stacks) | Smith `Uchigatana + Demon Seal`, Quest `0162`, FTB Bosses, Ruby Grade |
| **Ruine** | Longsword / Tempo Thief | +6.0 (7.0) | -2.45 | 2 | *Souls Snatch* (16, 10 stacks) | Stronghold Corridor/Crossing chests, Quest `0159`, Ruby Grade |
| **Agony** | Spear / Plunge Nuke | +5.0 (6.0) | -2.0 | 2 | *Tribulation* (50, 3 stacks) | Simple Dungeon chests, Quest `0157`, Ruby Grade |
| **Torment** | Heavy Axe / Charge & Wrath | +8.0 (9.0) | -2.7 | 2 | *True Wrath* (200) | Woodland Mansion & Pillager Outpost chests, Quest `0158`, Ruby Grade |
| **Ender Blaster** | Gun / Ranged Hybrid | +6.0 (7.0) | -2.0 | Default | *Ender Blast* (12) / *Ender Fusion* (24) | End City Treasure chests, Quest `0160` (gives 2x), Ruby Grade |
| **Herrscher** | Sword (Paired Main Hand) | +5.0 (6.0) | -2.25 | Default | *Regierung* (when paired w/ Gesetz) | Underwater Ruins (Small & Big) chests, Quest `0163`, Ruby Grade |
| **Gesetz** | Shield (Paired Off-Hand) | +3.0 (4.0) | -2.5 | Default | Enables *Regierung* (+4 Armor, +1.5 Toughness) | Underwater Ruins (Small & Big) chests, Quest `0163` |
| **Staffs** (Wood–Netherite) | Staff / Multi-hit Whirlwind | +1.0 to +5.0 (2.0–6.0) | -1.25 to -1.65 | 5 | *Charybdis into Scylla* (6.0 Stamina) | Crafting Table / Smithing (Netherite) |
| **Greataxes** (Iron–Netherite) | Greatsword Moveset | +7.0 to +11.0 (8.0–12.0) | -2.8 | 3 | *Steel Whirlwind* (Epic Fight Greatsword) | Crafting Table / Smithing (Netherite) |

*Note on **Solar** (`wom:solar`): Solar classes/assets exist unfinished inside this WOM jar, but Solar is **not registered as an item** and cannot be crafted, looted, or spawned in this version.*

---

## Global Rules That Apply Across All WOM Weapons

1. **Sweeping Edge is the #1 WOM Enchantment:** Almost every unique WOM weapon reads your **Sweeping Edge** level to scale its special ability (reducing self-damage, extending Demon/Buff timers, adding extra bleed/slash hits, doubling Blindness gain, or multiplying bullet damage). Put the highest Sweeping Edge level you can get on every signature WOM weapon.
2. **Guard & Counter Support:**
   - **Full Counter / Guard / Parry support (custom animations):** **Agony**, **Ruine**, **Satsujin**, **Moonless**, **Staffs**, **Herrscher** (solo or paired with Gesetz), and **Greataxes** (standard Greatsword guard/parry).
   - **No Guard Stance (offense/dodge weapons):** **Torment**, **Antitheus**, and **Ender Blaster** use Right-Click for charging, aiming/shooting, or Dark Portals instead of blocking.
3. **Sword Soaring Flight Blacklist:** All 9 unique WOM weapons (`agony`, `tormented_mind`, `ruine`, `ender_blaster`, `antitheus`, `satsujin`, `herrscher`, `gesetz`, `moonless`) are blacklisted in DawnCraft's `sword_soaring` config—you **cannot** Sword-Soar while holding them. (Staffs and Greataxes are not blacklisted.)
4. **Apotheosis Gems & Reforges:** Epic Fight uses **Critical Knowledge** / skill crits rather than vanilla jump-crits, so prioritize **Attack Damage (flat + %)**, **Attack Speed**, **Armor Shred**, and **Life Steal / Overheal** rather than Crit Chance / Crit Damage gems.

---

## 1. Moonless (`wom:moonless`)
**Role:** Dual-Stance Assassin / Chain-Kill Burster (strong in both PvP and PvE)  
**Stats:** `+6.0` Attack Damage (`7.0` total), `-2.4` Attack Speed, `1.2` Impact, `3` Max Strikes, `3` Stamina/swing. Treated as a **Tachi / Sword** for skills & Apotheosis.

### How It Works
- **Two Stances (Recto & Verso):** You start in **Recto**. Use a **Dash Attack** (`Sprint + Attack`) to swap between **Recto** (`Reversed Bypass`, 1.0x) and **Verso** (`Bypass`, 1.0x).
- **Innate Skill — *Lunar Eclipse* (160 cost, up to 2 charges):**
  - Strikes in front of you and applies **Glowing for 7 seconds**.
  - If the target is **already Glowing**, casting Lunar Eclipse again upgrades their Glowing level by `+(2 + Sweeping Edge) * 2` and spreads that Glowing to every living entity within `10 + min(40, Glowing level)` blocks (**10–50 blocks**).
- **Stacking & Buffs (7-second decay timer):**
  - **In Recto** (hits against **Glowing** targets): Adds **2x your dealt damage** to your Lunar Eclipse burst stack, refreshes the 7s decay timer, gives **you 7 seconds of Invisibility** (hidden particles), converts Glowing into **Blindness** (`Glowing level * 5`), and removes Glowing.
  - **In Verso** (hits against **Blinded** targets): Extends Blindness duration and adds **`+5 * (1 + Sweeping Edge / 3)` Blindness levels per hit** (`+10` levels per hit at Sweeping Edge III). Hitting a **Glowing** target in Verso still grants **7s Invisibility** and refreshes stacks, but only adds **1x dealt damage** and removes Glowing.
- **Jump-Attack Finishers:**
  - **Recto Jump Attack — *Crescent* (Single Target):** Deals `2.0x` base hit + unleashes `4 * stacks / sqrt(1 + stacks / 8)` bonus damage, increased by **+1% per Blindness level** on the target (consuming their Blindness & Glowing). **If this kills the target**, it chains to the nearest enemy within `10–50` blocks (scaled by Glowing level), dealing **95%** of the damage—and **keeps bouncing recursively from kill to kill**!
  - **Verso Jump Attack — *Fullmoon* (15-Block AoE Pull):** 5-phase spinning slam (`0.5 + 0.5 + 0.5 + 0.5 + 1.0 = 3.0x`) whose final hit unleashes **70%** of your stacked damage across a **15-block box**, pulling mobs inward. Any secondary blinded mobs caught in the AoE take `fullmoon_dmg * (1 + Blindness level)`.

### Optimal Usage & Setup
1. Cast **Lunar Eclipse (`R`)** to tag enemies with Glowing (cast twice if you have 2 charges and want massive spread/levels).
2. Stay in **Recto** and land `Auto 1` (`1.5x`) -> `Auto 2` (fast 3-hit flurry `1.5 + 0.5 + 0.5`) to bank **2x stacks** and trigger **7s Invisibility**.
3. **Dash Attack** into **Verso**; use Verso's ultra-fast `1.6`-speed 3-hit `Auto 2` (`1.0 + 1.0 + 1.0`) to rapidly stack **Blindness** levels.
4. Jump-attack before 7s expires: use **Fullmoon** (Verso) to wipe groups, or Dash Attack back to Recto and **Crescent** to nuke a boss or start a chain-kill bounce.
5. **Best Enchants & Skills:** **Sweeping Edge** (doubles Blindness stacking & boosts Glow spread), **Sharpness / Critical Hit**, **Counter Attack** (Moonless has a unique `1.4x` **Rewinder** parry counter).

---

## 2. Antitheus (`wom:antitheus`)
**Role:** Wither-Burst Sustain Scythe & Demon Form Brawler  
**Stats:** `+7.0` Attack Damage (`8.0` total), `-2.1` Attack Speed, `20%` Armor Negation, `2.1` Impact, `6` Max Strikes, `3` Stamina/swing.

### How It Works
- **Passive — *Demon Mark*:** Every hit has a `20% + (10% * Sweeping Edge)` chance to inflict **Wither** for `6s + (2s * Sweeping Edge)` (refreshes and upgrades Wither tier up to level X on withered targets). Dash attacks (`Guillotine`) have **double** the Wither chance.
- **Innate Skill — *Demonic Ascension* (666 cost):**
  - On cast, sweeps a large area applying Wither and immediately triggering **50% Catharsis** (detonates 50% of remaining Wither damage as instant burst + heals you, extending Demon Form by `+3s` on Wither II / `+6s` on Wither III).
  - Enters **Demon Form** for **`20s * (1 + Sweeping Edge / 3)`** (`OCHS` style: wide multi-hit scythe combos, **Stun Immunity**, and **80% Catharsis** on normal hits!). Pressing `R` while in Demon Form cancels early with **Lapse** (3-hit slam).
- **Demon Form Special Moves:**
  - **Dash Attack (*Blink*):** Double Wither chance + fast gap-closer, **but costs 10% of your current HP per cast** (`demon_fee`) if spammed.
  - **Right-Click (*Darkness Shoot & Portal Pull*):** Fires an `AntitheusDarkness` bolt (`4.0` damage) that marks a target. Right-clicking again while a target is marked activates a **Demon Portal**, teleporting/striking the marked target!
  - **Black Hole:** Spawns a lingering vortex (`30` max strikes) that pulls nearby enemies in, stacks Wither, and detonates for burst damage.

### Optimal Usage & Setup
- Build Wither stacks quickly using wide sweeps (`Auto 1` 2-hit, `Auto 3` 2-hit) and `Guillotine` dash attacks before popping **Demonic Ascension** near a crowd so the initial 50% Catharsis immediately extends your timer and heals you.
- Avoid spamming **Ascended Blink** unnecessarily since each dash takes a chunk of current HP; weave `Auto 1 -> 2 -> 3` for safe 80% Catharsis sustain + healing.
- **Best Enchants & Skills:** **Sweeping Edge** (longer Demon Form + up to 60%+ Wither chance + longer Wither duration for huge Catharsis heals), **Sharpness**, **Heart Shield / Vampirize**. *(Cannot guard; pair with a strong Dodge skill like **Shadow Step** or **Ender Step**.)*

---

## 3. Satsujin (`wom:satsujin`)
**Role:** High-Speed Iaido Katana & Delayed Multi-Slash Finisher  
**Stats:** `+6.0` Attack Damage (`7.0` total), `-1.8` Attack Speed (very fast), `1666` Durability, `1.2` Impact, `2` Max Strikes.

### How It Works
- **Passive — *Automatic Sheathing*:** After **4 seconds** without attacking/actions (or very quickly right after a Sheathed attack), Satsujin automatically **sheaths** (`KATANA_SHEATHE`). Sheathing is even faster if you use the **Meditation** passive! Blocking or doing normal unsheathed actions resets the sheath timer.
- **Stance Differences:**
  - **Unsheathed:** Ultra-fast `1.8` speed combos (`0.8x` -> `0.5+0.5` -> `1.2x`), `1.2x` dash.
  - **Sheathed:** Strong burst draw attacks (`0.7+0.7` -> `0.6+0.6+0.4` -> **`1.8x` Auto 3** finisher), plus **`1.5x` Sheathed Counter**.
- **Innate Skill — *Sakura State* (60 cost, up to 8 stacks):**
  - Casting draws a **Sakura Slash** (or if sprinting, **Sakura Dash Slash**, which dashes straight *through* enemies in front of you, cutting them all).
  - Initial cast enters **Sakura State** (you get extra bonus stacks based on `1 + Sweeping Edge / 3`). You have **4 seconds** between Sakura Slashes before losing remaining stacks. Every Sakura Slash automatically re-sheaths your blade.
- **Hidden Mechanic — *Perpetual Slash*:**
  - **Sheathed Dash**, **Sheathed Counter**, **Sakura Dash Slash**, and **Fatal Draw** apply **`3 + Sweeping Edge` stacks** of **Perpetual Slash** onto hit enemies.
  - If you do not hit them with another sheathed/Sakura strike for **1.5s** (`2.0s` on Fatal Draw Dash), all stored Perpetual Slashes detonate at once, slicing the enemy repeatedly from side to side!
  - *(Quirk: Jump attack uses a `3`-hit spinning cleave borrowed from `Herrscher Ausrottung`, `0.8x x 3` = `2.4x` total!)*

### Optimal Usage & Setup
- Let the blade **sheath** -> **Sheathed Dash** or **Sheathed Counter** to apply Perpetual Slash -> chain **Sakura State (`R`)** while sprinting through packs to pass through targets and stack Perpetual Slash on the whole room -> pause 1.5–2 seconds or disengage and watch everything melt to delayed cuts.
- **Best Enchants & Skills:** **Sweeping Edge** (more initial Sakura stacks + extra Perpetual Slash cuts per stack), **Meditation** (faster sheathing + damage/speed buffs), **Counter Attack** (triggers the fast `1.5x` Sheathed Counter that also applies Perpetual Slash!).

---

## 4. Ruine (`wom:ruine`)
**Role:** Mobility Longsword / Buff-Stealing Boss & Mob Bruiser  
**Stats:** `+6.0` Attack Damage (`7.0` total), `-2.45` Attack Speed, `1.4` Impact, `3` Max Strikes, `2` Stamina/swing.

### How It Works
- **Innate Skill — *Souls Snatch* (16 cost, starts at 1 stack, max 10 stacks):** Has **4 distinct actions** depending on movement & stacks:
  1. **Jump + `R` — *Redemption* (costs 1 stack):** Heavy leaping slam (`1.8x` damage, `2.0x` impact). When hitting while buffed, extends your Plunder buff timer by `(3 + Sweeping Edge)s` and refreshes speed stacks.
  2. **Sprint + `R` — *Expiation* (costs 1 stack):** Double-hit forward strike (`0.8x + 1.2x = 2.0x` damage, massive `3.0x` impact) that can also start/refresh the Soul Snatch speed buff!
  3. **Standing/Walking + `R` at 10 stacks — *Plunder* (consumes all 10 stacks):** Thrusts Ruine into the ground (`0.7x + 1.3x` hits, up to **20 targets**, grants **Stun Immunity** during cast). Every enemy hit:
     - Heals **`1 + Sweeping Edge` HP** and restores **5% Max Stamina**.
     - Inflicts **Slowness & Mining Fatigue** for `9 + 3*Sweeping Edge`s (or `12 + 4*Sweeping Edge`s if already affected).
     - Grants **1 Strength stack (up to 40)**, boosting **Movement Speed by +3%** and **Attack Speed by +1.5% per stack** (up to **+120% Move Speed and +60% Attack Speed**!) for **`10s * (1 + Sweeping Edge)`**.
  4. **Target-Lock Teleport:** With `> 1` stack (or `6` stamina with Hypervitality), Ruine's **Comet** / **Expiation** animations teleport you directly onto your last hit target!
- **Counter Attack:** Ruine has a custom 2-hit `RUINE_COUNTER` (`2.0` flat + `1.2x` multiplier).

### Optimal Usage & Setup
- Because you start at **1 stack**, you always have an emergency **Expiation (`Sprint + R`)** or **Redemption (`Jump + R`)** ready right away, plus a built-in gap-closing teleport onto your last hit enemy.
- In crowds, build to **10 stacks** -> cast **Plunder** (standing/walking `R`) in the middle of the pack -> enjoy huge healing, stamina refill, and up to +60% Attack Speed for `10s * (1 + Sweeping Edge)`!
- **Best Enchants & Skills:** **Sweeping Edge** (dramatically boosts Plunder heal per enemy and multiplies buff duration to 20s/30s/40s+), **Hypervitality** (lets you spend 6 stamina for Redemption/Expiation/Teleports even at 1 stack), **Counter Attack**.

---

## 5. Agony (`wom:agony`)
**Role:** High-Impact Spear & Charged Plunge Nuke  
**Stats:** `+5.0` Attack Damage (`6.0` total), `-2.0` Attack Speed, `0.9` Impact, `2` Max Strikes, `2` Stamina/swing.

### How It Works
- **Moveset:** Fast multi-hit spear thrusts (`Auto 2`: `0.7+0.7`, `Auto 3`: `1.0+0.8`, `Auto 4`: `0.5+0.5+1.0`), high-stagger dash `Clawstrike` (`1.2x` + `2.5x` impact, `FALL` stun), and **3-hit Jump Attack (`Agony Air Slash`: `0.6 + 0.6 + 0.9 = 2.1x`)** that lets you leap 2 blocks high. Also has a strong **`1.8x` Counter Attack**.
- **Innate Skill — *Tribulation* (50 cost, up to 3 charges):**
  - Launches you upward and plunges forward into a massive **10-target AoE slam** (`9.0` impact + `1.2x` follow-up, **Knockdown** stun, **Stun Immunity**, clears fall damage).
  - **Charge Multiplier:** Multiplies plunge damage by **`1x`, `2x`, or `3x`** based on how many Tribulation charges you stacked! *(Note: If you equip **Hypervitality**, casting uses `AGONY_PLUNGE_FORWARD_X` and locks the multiplier to **1x**.)*
  - **Self-Damage Catch:** Casting Tribulation hits *you* for **`40% - (10% * Sweeping Edge)` of your current HP** (`agonized_to_death`)! At **Sweeping Edge IV or higher**, self-damage drops to **0%**.

### Optimal Usage & Setup
- **Do not spam Tribulation without Sweeping Edge** unless you have healing ready—missing Sweeping Edge costs 40% of your current HP every plunge.
- Build **3 charges** with fast spear autos and jump slashes, then unleash a **3x Tribulation** nuke to flatten packs or stun-lock bosses. Do **not** run Hypervitality if you want 3x Tribulation bursts.
- **Best Enchants & Skills:** **Sweeping Edge IV+** (eliminates self-damage completely), **Counter Attack** (`1.8x` spear counter), **Sharpness**.

---

## 6. Torment (`wom:tormented_mind`)
**Role:** Charge-Attack Buster & Berserk Juggernaut  
**Stats:** `+8.0` Attack Damage (`9.0` total), `-2.7` Attack Speed, **`50%` Armor Negation**, `2.8` Impact, `4` Max Strikes, `2` Stamina/swing. *(Cannot guard or Sword-Soar.)*

### How It Works
- **Right-Click Charge (`TormentPassiveSkill`):** Hold **Right-Click** to charge!
  - While charging, you take **20% less damage**, gain **Stun Immunity**, get **Haste II → III → IV**, and gain a massive charging movement speed boost (costing stamina past the initial grace window).
  - Charge thresholds release stronger attacks when you swing/let go:
    - `20–49 ticks` (1–2.5s): **Charged Attack 1** (`0.6 + 0.6 + 1.0 = 2.2x`, 3 hits)
    - `50–79 ticks` (2.5–4s): **Charged Attack 2** (`2.0x` single slam, `FALL` stun)
    - `80–109 ticks` (4–5.5s): **Charged Attack 3** (`3.0x` slam, `KNOCKDOWN` stun!)
    - **`110+ ticks` (5.5s+):** Grants **CHARGED** state, multiplying your **next hit's base damage by `3.0x`!** *(Combined with Charged Attack 3's `3.0x` animation multiplier, that's a massive armor-piercing nuke with 50% Armor Negation!)*
- **Innate Skill — *True Wrath* (200 cost):**
  - Activates **Berserk Stance** (`OCHS` style): grants permanent **Stun Immunity**, switches to heavy cleave animations (`Berserk Auto 1/2` `1.1x` x3 targets, `Berserk Dash` 3 hits `0.4x x3`, `Berserk Airslam` **`2.0x` knockdown** x4 targets), and tints your screen red.
  - After the initial `3 + Sweeping Edge` duration cycles expire, True Wrath **drains 4% of your Max HP every cycle** (`Heartattack_from_wrath`) until you press `R` to turn it off or drop too low.

### Optimal Usage & Setup
- **Against Bosses:** Hold Right-Click while walking/circling (using the 20% damage reduction + Stun Immunity to poise through light hits) until **110 ticks** for the **3.0x** Charged nuke, then unleash **Charged Attack 3** (`50%` Armor Negation + Knockdown).
- **For Pure Aggro / Burst Windows:** Pop **True Wrath** when you have lifesteal/regen (`Vampirize` or Apotheosis Life Steal gems) to offset the 4% Max HP drain, and spam `Berserk Airslam` (`2.0x`, `4` targets, knockdown) and `Berserk Dash`.
- **Best Enchants & Skills:** **Sweeping Edge** (extends safe True Wrath duration before HP drain starts), **Critical Knowledge** (scales well with Torment's huge base hits), **Vampirize** / Life Steal gems, **Dodge Master / Shadow Step**. *(Cannot guard.)*

---

## 7. Ender Blaster (`wom:ender_blaster`)
**Role:** Dual-Wield Gun Kata / Invuln-Bypassing Ranged DPS  
**Stats:** `+6.0` Attack Damage (`7.0` total), `-2.0` Attack Speed, `+0.01` Move Speed, `1.4` Impact.

### How It Works
- **One-Hand (*Ender Blast*, 12 chambers)** vs **Dual-Wield (*Ender Fusion*, 24 shared chambers):** Quest `0160` gives **2 Ender Blasters**—putting one in **Main Hand** and one in **Off Hand** upgrades your moveset and Innate Skill to **Ender Fusion**, doubling chamber capacity to **24** and turning your combo into multi-bullet gun-kata volleys!
- **Bullet Mechanics (`EnderBullet`):**
  - Bullets deal **`(7.0 + enchant damage bonus) * (1 + Sweeping Edge / 4)`** damage!
  - **Resets target invulnerability frames (`hurtTime = 0`) on every hit**, meaning multi-shot volleys (`Shoot 2` = **8 bullets**, `Shoot 3` = **6 bullets**, `Airshoot` = **6 bullets**, `Pistolero` = **6 bullets**) land **every single bullet** without i-frame loss!
- **Shooting & Reloading:**
  - **Right-Click** aims and fires quick single shots; **Innate Skill (`R`)** fires directional gun-kata combos:
    - Standing `R`: 3-step shoot chain (`Shoot 1 -> Shoot 2 -> Shoot 3 -> Shoot 4` (`2.8x` melee/blast finisher)).
    - `Sprint + R` / `Dash`: Dash gunfire (`3` hits + `6x` max strikes).
    - `Jump + R`: **Airshoot** (2 bullets solo / **6 bullets** dual-wield) and **cancels fall damage**!
    - **Dual-Wield Dodging:** Using directional dodges/evades in Ender Fusion fires **4 bullets** mid-evade (`Evade Left / Right`).
  - **Reload:** Automatically reloads 1 chamber every **4 seconds (`80` ticks)** while held in main hand (don't use right during Meditation).
  - **Sweeping Edge Ammo Refund:** Each shot has a chance (`100 * (1 - 1 / sqrt(1 + total Sweeping Edge))`% — note `EnderBlastSkill` sums main+offhand Sweeping Edge!) to **refund the spent chamber immediately**.

### Optimal Usage & Setup
- **Always Dual-Wield two Ender Blasters** for **Ender Fusion** (`24` chambers, `6–8` bullet volleys, evade-shooting).
- **Enchant BOTH Main Hand and Off-Hand Blasters** with **Sweeping Edge** + **Sharpness / Smite / Bane** (Main Hand damage enchants add straight to bullet damage; Sweeping Edge multiplies bullet damage by `1 + level/4` and refunds ammo).
- Use `Airshoot` both for 6-bullet burst and to safely cancel fall damage from high drops.

---

## 8. Herrscher (`wom:herrscher`) & Gesetz (`wom:gesetz`)
**Role:** Paired Sword & Magnetic Shield Tank / Guard-Point Counter Bruiser  
**Stats:**  
- **Herrscher:** `+5.0` Attack Damage (`6.0` total), `-2.25` Attack Speed, `0.8` Impact, `2` Max Strikes (`SWORD`).  
- **Gesetz:** `+3.0` Attack Damage (`4.0` total), `-2.5` Attack Speed, `+4.0` Armor, `+1.5` Armor Toughness, `2.6` Impact, `4` Max Strikes (`SHIELD`).

### How It Works
- **Solo vs Paired:** Holding Herrscher alone just gives standard Epic Fight Sword moves, and **Regierung (`R`) will NOT execute** unless **Herrscher is in Main Hand AND Gesetz is in Off-Hand**.
- **Paired Moveset & *Regierung*:**
  - Normal attacks use Herrscher's fast Sword/Shield style (`Auto 1` 2-hit `0.8+0.8`, `Auto 2` `1.4x`, `Auto 3` `1.6x`, `Befreiung` dash `1.4x`, `Ausrottung` 3-hit jump attack `0.8x3`).
  - **Regierung (`R`, 10 cost):** Cycles `Gesetz Auto 1` -> `Gesetz Auto 2` -> `Gesetz Auto 3` (shield slams & sword follows), `Sprint + R` (`Krummen`), and `Jump + R` (`Sprengkopf` with **Stun Immunity**!).
  - **Guard Points & Duration Stacking:** Key animations put Gesetz in front of you with an active **Guard Point** (`GUARD_POINT`). Any frontal attack hitting you during the Guard Point is **completely blocked** (`BLOCKED`), triggers a shield-block shock, and **extends Regierung's active duration** (`+1s` on Gesetz Auto 1, `+2s` on Herrscher Auto 2/Trane, `+5s` on Herrscher Auto 3).
  - **Duration-Scaled Nuke:** **`Gesetz Sprengkopf` (`Jump + R`)** adds **`remainingDuration / 20` flat bonus damage**! Also passively lowers `Counter Attack` stamina penalty to `0.2`.

### Optimal Usage & Setup
- Always pair **Herrscher (Main)** + **Gesetz (Off-Hand)**—Quest `0163` rewards both together.
- Time your `R` shield swings (`Gesetz Auto 1`) and `Herrscher Auto 2/3` into incoming enemy attacks to proc **Guard Points**, block damage for free, and stack active duration—then dump that stored duration with **`Jump + R` (*Sprengkopf*)**.
- **Best Enchants & Skills:** **Sweeping Edge** (adds `+10s` per level to Regierung max duration), **Counter Attack** (special Herrscher parry + reduced `0.2` penalty), **Protection / Tank affixes** on Gesetz.

---

## 9. Staffs (`wom:wooden_staff` .. `wom:netherite_staff`)
**Role:** Martial Multi-Hit Crowd Control & Whirlwind  
**Stats:** `attackDamage = 1.0 + tier bonus` (Wood `+1.0`, Stone `+2.0`, Gold `+1.0`, Iron `+3.0`, Diamond `+4.0`, Netherite `+5.0`); Attack Speed `-1.25` (Wood/Gold/Diamond), `-1.40` (Stone/Netherite), `-1.65` (Iron); Impact `2.3`–`4.5` (Gold has `4.5` impact, Netherite `3.6`); `5` Stamina/swing.

### How It Works
- Craftable early (`stick + material`, upgrade Diamond -> Netherite in Smithing Table).
- **Moveset:** Rapid multi-hit chains (`Auto 1`: 4 hits of `0.4x` = `1.6x`; `Auto 2`: 3 hits of `0.6x` = `1.8x`; `Auto 3`: 2 hits of `0.95x` = `1.9x`), `Staff Dash` (`0.5+0.5`), and **`Staff Kinkong` Jump Attack (`2.4x` single slam!)**.
- **Innate Skill — *Charybdis into Scylla*:** Costs **6.0 Stamina** (no weapon charge needed!). Spins into an **8-hit** whirlwind (`0.35x` x8 = `2.8x` total at `2.65` speed with extra collider reach).
- Supports **Guard**, **Counter Attack** (`Staff Dash`), **Perfect Bulwark**, and **Vengeful Parry**.

### Optimal Usage & Setup
- Because Staff base damage is low (`6.0` total on Netherite) while hitting 3–8 times per attack, **flat Attack Damage** (Sharpness, flat Apotheosis Attack Damage gems) scales dramatically across multi-hit strings (`Charybdis` hits 8 times!).
- Watch stamina closely: each normal swing costs `5` stamina and Charybdis costs `6`, so invest in **Max Stamina / Stamina Regen** armor stats or **Vengeful Parry** (`0` guard penalty).

---

## 10. Greataxes (`wom:iron_greataxe` .. `wom:netherite_greataxe`)
**Role:** Craftable Heavy Armor-Piercing Greatswords  
**Stats:** `7.0 + tier bonus` Attack Damage (`+7.0` Gold, `+9.0` Iron, `+10.0` Diamond, `+11.0` Netherite -> `12.0` total), `-2.8` Attack Speed, `-1%` Move Speed, **`30%–60%` Armor Negation** (Netherite = `60%`), `2.6–3.5` Impact, `3–4` Max Strikes, `3` Stamina/swing. *(No Wood or Stone tier exists.)*

### How It Works
- Crafted from `axe + ingots + sticks` (and Netherite via Smithing Table from Diamond Greataxe).
- Uses Epic Fight's **Greatsword** capability (`Steel Whirlwind` innate skill, heavy sweeping Greatsword swings, standard Greatsword guard/parry).

### Optimal Usage & Setup
- Best early-to-midgame craftable heavy weapon before unlocking unique quest weapons: **60% Armor Negation** on Netherite Greataxe punches straight through armored bosses and Iron/Diamond Golems.
- Pair with **Attack Speed** gems/affixes to offset `-2.8` swing speed, and **Hypervitality** or **Steel Whirlwind** timings for big sweeping cleaves.

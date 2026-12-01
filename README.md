# 🎯 PLINKO DUNGEON

> **IMT01306618 Games Development | Odd Semester 2026/2027**  
> **Author:** Sean Tandjaja  
> **Engine:** GDevelop 5 (Physics 2.0 Box2D)  
> **Project Files:** `game.json` (Standard GDevelop) & `Plinko Dungeon.json`

![Plinko Dungeon Mockup](screen_mockup_1280x720.png)

---

## 📜 Logline
A roguelike physics-pachinko descent. Drop orbs through pegs to damage monsters, choose your path across procedurally generated dungeon maps, and see how deep one run can go.

---

## 🎮 Core Loop
1. **Map**: Each act is a fresh branching map (battles, elites, rest sites, shops, treasure, and a boss). Pick a glowing room to enter it.
2. **Battle**: A random enemy (scaled by act and depth) on a procedurally generated peg board (classic, scatter, diamond, caverns or lanes layouts). Neon deflectors slant inward along both walls and the outer pegs leave a gap the orb falls through, so orbs don't wedge against the walls. If an orb stalls or rests it gets a nudge, and an orb resting on a bucket divider is settled into that bucket.
3. **Wager & Drop**: Choose `[1]` Ante ($10) or `[2]` High Roller ($25, damage x1.5), aim and throw (see Aiming below), then drop with `[SPACE]` or a click. Orbs come from your shuffled orb bag (see Orbs).
4. **Cascade**: Each peg scores once per shot.
   - ⚪ **White peg**: + the orb's damage per peg.
   - 🟡 **Gold peg**: +0.5x multiplier.
   - 🔴 **Bomb peg**: +6 damage, then the blast **destroys the orb**. The shot ends right there at a flat 1x (no bucket).
5. **Bucket**: `[0.5x, 1.5x, 5.0x, 1.5x, 0.5x]`. Damage = `pegs × multiplier × bucket (× 1.5 high roller) − armor`. Chips won = `wager × bucket`.
6. **Enemy turn**: If the enemy survives it attacks, and may regenerate, enrage, steal chips or tax you.
7. **Rewards**: Battles give a new orb or an orb upgrade, elites and treasure give relics, and the boss gives a relic, a heal and the next act. The run never ends until you die.

---

## 👹 Enemy Intents

The left panel always shows the enemy's next move, so you can plan your wager before you drop:

| Intent | Effect |
|--------|--------|
| ATTACK | Deals its attack damage |
| HEAVY STRIKE | Deals 1.8x damage |
| BRACE | No damage; +armor against your next drop only |
| MEND | Heals 15% of its max HP (only when hurt) |

Traits such as steal and tax happen when it hits; regen and enrage still happen every turn.

## 🎯 Aiming
The dropper is fixed in the middle of the top of the board and **rotates** (up to 75° either side of straight down). You choose both the **direction** and the **power** of the throw:
- **Mouse**: point anywhere on the screen (the buttons are ignored). The direction from the dropper is the angle, and the distance is the power, so a cursor far to a side gives the full angle.
- **Keyboard**: `[A]`/`[D]` rotate, `[W]`/`[S]` raise or lower the power.
- A short **dotted stub** shows the launch direction and strength only. It deliberately does not show where the orb lands: you read the board yourself.
- The power bar and the angle are shown in the top-left corner of the board.

## 🔮 Orbs
| Orb | Base | Per Peg | Bounce | Notes |
|---|---|---|---|---|
| Standard Iron | 1 | +1 | 0.30 | Balanced and predictable |
| Bouncy Slime | 0 | +1 | 0.55 | Long cascades |
| Heavy Boulder | 5 | +1 | 0.08 | Falls fast and smashes white pegs |
| Thunder Orb | 1 | +1 | 0.35 | Every 4th hit zaps 2 nearby white pins |
| Bomber Orb | 2 | +1 | 0.25 | Survives bombs, bombs deal +6 |
| Golden Orb | 0 | +1 | 0.35 | Double gold pins and double chips |
| Vampire Orb | 2 | +1 | 0.30 | Heals 1 HP every 3 pin hits |
| Dice Orb | 0 | 0-4 | 0.45 | Random damage on white pins |
| Triple Orb | 0 | +1 | 0.40 | Splits into 3 balls; bucket multiplier is averaged, any centre landing is a jackpot |

You start with **a Standard Iron and a Bouncy Slime**. Orbs you win join your **orb bag**, which is shuffled and dealt one orb at a time. The right panel shows the current orb; bright icons are still to come this round. Upgrades name the exact orb they improve: +1 base and +1 per peg.

## 💎 Relics (23)
Lucky Clover, Loaded Dice, Whetstone, Gold Tooth, Powder Keg, Iron Skin, Vampire Fang, Heart Container, Piggy Bank, Rubber Pegs, Lead Lining, Phoenix Feather, Jackpot Magnet, Bomb Bag, Gold Leaf, Kick Gloves, Lucky Seven, Echo Pins, Chaos Dice, Short Fuse, Loot Magnet, Insurance, Stun Battery.

## 🎰 Gambling & Juice
- **Slots**: three reels spin on every drop. Two matching = x1.3 damage, three matching = x2, 777 = x4. High Roller and Lucky Seven improve the odds.
- **Jackpot** (centre bucket): plays "I can't stop winning", fires a lightning projectile and **stuns** the enemy for its turn.
- Damage lands when the projectile hits the enemy. Big hits show NICE / BIG / MEGA WIN.
- **Mid-air kick**: once per drop, `SPACE`, click or `A`/`D` shoves the orb sideways.
- **Item drops**: each hit has a 20% chance (always on jackpot): Health Potion, Chip Bag, Gold Shield, Forge Spark or Rare Relic.

## 🏗️ Tall Board
The playfield is now a tall board (772 x 1180). The camera shows the whole board while aiming and zooms in to follow the balls. The five buckets **slide sideways** (faster against elites and bosses).

## 🎲 Rainbow Roulette, Streak, Shuffled Bag
- **Rainbow roulette pin**: each turn there is a 20% chance one white pin turns rainbow. Hit it and, when the shot ends (bucket or bomb), a roulette spins by itself: x2 damage or BUST, 50/50.
- **Streak**: consecutive shots landing in 1.5x or better add +20% damage each, up to x2.
- **Shuffled bag and reroll**: balls come in random order and each one appears once before any repeats. A roulette under 1 second reveals it (`[SPACE]`, `[ENTER]` or click skips). `[R]` or the REROLL button swaps it for a different kind: once per turn, $10, +$10 for each reroll in the same fight. A new run starts with Standard Iron and Bouncy Slime.

## 👑 Bosses (one per act)
Goblin King (shield pins give armor), Mimic Dealer (moves the 5x bucket), King Slime (healing goo pins), Storm Wizard (fast reversing buckets, zapping pins), Dragon Landlord (moving fire zone).

## 💥 Effects
Layered explosions, screen shake and zoom punch, bomb slow-motion, flying coins, confetti and rotating rays on jackpots. Settings has **Screen Shake** and **Flash Effects** toggles. Relic cards have Common, Rare and Legendary tiers (rarer ones are offered less often).

## 🌀 Room Challenges
Most battle and elite rooms (orange dot on the map) have a rule: Heavy Air, Crosswind, Minefield, Gold Rush, Thick Hide, Rubber Room or High Stakes.

## 📘 Learning the Game
A first-run tutorial (replay it in Settings), plus How to Play, Word List and Power-Up Guide pages in the menu.

## 👹 Enemies
- **Normal**: Goblin Grunt, Goblin Archer, Cave Slime, Gold Grubber, Ember Slime, Ironclad Goblin, Bone Wyrmling, Toxic Slime
- **Elite**: Goblin Warlord, Slime Brute, Drake Sentinel
- **Bosses**: Goblin King, Mimic Dealer, King Slime, Storm Wizard, Dragon Landlord (acts 1 to 5). They repeat as "Elder" bosses in endless acts.

HP and attack scale with act and map depth.

---

## 🕹️ Controls
| Action | Key / Input |
|---|---|
| Rotate the dropper | mouse, or `[A]` / `[D]` (arrow keys left / right) |
| Set the power | distance of the mouse from the dropper, or `[W]` / `[S]` (arrow keys up / down) |
| Drop orb | `[SPACE]`, `[ENTER]`, or click the playfield |
| Mid-air kick | `[SPACE]`, click, or `[A]` / `[D]` while the orb falls |
| Ante $10 / High Roller $25 | `[1]` / `[2]` or click the buttons |
| Map: choose room | Click, or `[LEFT]`/`[RIGHT]` + `[SPACE]` |
| Cards: pick / skip | Click or `[1]` `[2]` `[3]` / `[S]` |
| Pause menu | `[ESC]`, `[P]` or the `MENU` button (top right) |
| Menus | `[W]`/`[S]` or arrows to select, `[ENTER]` or click to confirm, `[ESC]` back, `[A]`/`[D]` or arrows to change sliders |
| Reroll your ball | `[R]` or the REROLL button |
| Mute | `[M]` |

## 🏆 Win & Lose
The run is endless, so your score is how deep you got. You lose when your HP hits 0 (Phoenix Feather saves you once). With fewer than $10 in chips you still drop for free, but earn no chips. Your best run is saved in the browser.

---

## 🎛️ Menus
- **Main menu**: Continue (when a saved run exists), New Run, How to Play and Settings, over an animated board of bouncing orbs. It also shows your best run.
- **Pause menu** (`[ESC]` or the `MENU` button in the top-right corner): Resume, How to Play, Settings and Quit to Menu. Physics freezes while paused.
- **Settings**: music volume, sound effects volume, screen shake on/off and fullscreen. These are saved in the browser.
- **Continue**: the run is saved every time the map opens, so Continue always resumes at a map screen. Quitting mid-battle returns you to the last map you visited. Dying deletes the save.
- **Game over**: run stats, a "new best run" flag, then New Run or Main Menu.

## 🖥️ Screen Size
The project uses the `scaleOuter` resize mode. The full 1280x720 layout is always visible, and any spare space on wide or tall windows shows dungeon wall instead of black bars.

## 🧩 Code Layout
Aiming and visual cleanup are visual events. The roguelike systems are **JavaScript code events** in the `Game` scene, each with a title comment: data tables, procedural map, board generator, run state, card screens, map screen, battle and physics, payout and enemy turn, title and game over, HUD, effects, slots, tutorial, board and camera, bosses, rainbow roulette and streak, and the main loop. All balance numbers live in the first "Data" event.

---

## 📁 Repository Structure
```
Plinko Dungeon/
├── game.json                    ← GDevelop 5 canonical project definition (opens directly across platforms)
├── Plinko Dungeon.json          ← GDevelop 5 alternate project file (synchronized 1:1)
├── screen_mockup_1280x720.png   ← 1280x720 art & layout reference
├── asset_preview.png            ← Asset preview sheet
├── .gitattributes               ← Preserves binary integrity for PNG/WAV across OSes
├── README.md                    ← Game design & repository documentation
└── assets/                      ← 32x32 pixel sprites & 16-bit audio assets (57 total)
    ├── card_draft_*.png / ui_draft_header.png  ← legacy art, no longer used in the scene
    ├── ui_banner_frame.png
    ├── ui_btn_ante.png / ui_btn_highroller.png / ui_aim_dots.png
    ├── ui_hp_frame.png / ui_hp_fill.png / ui_neon_horiz.png / ui_neon_vert.png
    ├── ui_chip.png / ui_heart.png
    ├── boss1_goblin_guard.png / boss2_slime_brute.png / boss3_dragon_landlord.png
    ├── bucket_0_5x_a.png / bucket_1_5x_a.png / bucket_5_0x.png / bucket_1_5x_b.png / bucket_0_5x_b.png
    ├── dropper.png
    ├── orb_standard_iron.png / orb_bouncy_slime.png / orb_heavy_boulder.png
    ├── peg_standard_white.png / peg_standard_white_hit.png
    ├── peg_multiplier_gold.png / peg_multiplier_gold_hit.png
    ├── peg_bomb_red.png / peg_bomb_red_hit.png
    ├── fx_spark_cyan_f1..f4.png / fx_spark_gold_f1..f4.png / fx_spark_bomb_f1..f5.png
    ├── torch_f1.png / torch_f2.png
    ├── wall_brick.png / wall_mossy.png
    ├── bgm_chiptune.wav         ← 130 BPM 16-bit arcade battle theme
    └── 8 SFX (.wav), including sfx_cant_stop_winning
```

---

## 🚀 How to Run in GDevelop 5
1. Open **GDevelop 5**.
2. Click **Open a project** (or browse to the folder).
3. Select `game.json` (or `Plinko Dungeon.json`).
4. Click the **Preview** button (play icon) in the top toolbar.

### ⚠️ Collaborator Git Pull Guide (If Assets Don't Load)
If collaborators pulled previously and encounter missing assets or red placeholders, it is usually caused by an outdated local working copy or Git blocking a pull due to local autosaves:
```bash
# 1. Reset any local autosaves or uncommitted scene changes
git reset --hard origin/main

# 2. Pull the latest assets and project files
git pull origin main

# 3. Open game.json or Plinko Dungeon.json directly in GDevelop
```
# Plinko-Dungeon

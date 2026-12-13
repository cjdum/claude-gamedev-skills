# 2. Encounters, waves, budgets, pacing and arenas

Open this chapter when you are building a room's fight, writing a spawner or wave generator, deciding an alive cap, pacing a room or a run, or designing an arena.

---

## 2.1 Hades' encounter generator, exactly [HadesData]

Hades builds most combat rooms from a template with a **difficulty budget**. This is the best-documented proven system for a Hades-like, so it is written out in full. All names and numbers come from Hades' shipped `EncounterData.lua` and `RunManager.lua` (`GenerateEncounter`, `FillEnemyTypes`, `FillEnemyCounts`).

### Step 1: the room's budget

`DifficultyRating = BaseDifficulty + BiomeDepth × DepthDifficultyRamp` (then multiplied by the Heat condition that adds enemies, and never below 10).

| Biome | Base | Ramp per room in the biome | Hard room ramp | Waves | Enemy types per wave | Alive cap | Max elite types | "Fast clear" threshold |
|---|---|---|---|---|---|---|---|---|
| Tartarus | 30 | +11 | +12 (hard enemy set) | 1–3 | 1–2, +0.20 per depth, cap 4 | 2.3 + 0.35 per depth, max 8 | 1 (hard: 5) | 25 s |
| Asphodel | 170 | +25 | +30 | 2–3 | 2, +0.35 per depth, cap 5 | 5 + 1.0 per depth, max 8 | 2 | 40 s |
| Elysium | 220 | +70 | +80 | 2–3 | 2, +0.35 per depth, cap 5 | +0.4 per depth, max **6** | 3 | 45 s |
| Styx | 900 | 0 | – | 3 | 2–4, cap 4 | 5, max 8 | 3 | 50 s |

Example: a mid-Tartarus room (biome depth 5) has 30 + 55 = **85 points**. A Thug costs 10, a Witch 5, a Numbskull 3, a Lout 15, an elite Thug 26 (chapter 1). Late Tartarus (depth 10) has 140 points: the budget grows about 3.5× across the biome, while enemy health stays the same.

### Step 2: split the budget across waves

`WaveDifficultyPatterns`:

| Waves | Share of the budget per wave |
|---|---|
| 1 | 100% |
| 2 | 50 / 50 |
| 3 | **30 / 15 / 55** |
| 4 | 30 / 10 / 20 / 40 |
| 5 | 25 / 10 / 15 / 15 / 35 |

Every pattern with three or more waves has a **dip after the first wave and the biggest wave last**. The second wave is a breather, the last is the peak. That is an intensity curve inside one room, built into the data.

### Step 3: pick enemy types ("highlight encounter")

When a room has more than one wave, the generator picks **one highlight enemy type**. Wave 1 contains only that type; wave 2 has it plus one more; wave 3 has it plus two more (capped by the biome's types-per-wave). So each room **introduces its featured enemy alone, then mixes it**. If there is only one wave, it builds a "family" encounter from the eligible set instead.

An enemy is only eligible in random rooms once its **intro encounter** has been completed (`RequiredIntroEncounter`), and elites only once the base form is known.

### Step 4: share the wave's points among its types

For each type: take a normal-distributed slice (mean = wave budget ÷ number of types, standard deviation = mean ÷ 3), give at least one of each type, convert points to a count (`ceil(slice ÷ cost)`), and respect each type's `MaxCount` (Skullomat 4, Inferno-Bomber 2, Skull-Crusher 1, Voidstone 2). The last type takes whatever budget is left.

### Step 5: spawn

- The first wave is **pre-spawned** in the room at least 750 units from the player (1150 in Asphodel), so the fight starts the moment the door closes.
- Later waves start 1.0 s after the previous wave is cleared, spawn near the player (within 1250–1500 units) and already aggroed.
- Enemies within a wave appear 0.175–0.225 s apart, but **never above the alive cap**; the rest wait.
- Asphodel turns traps **off for wave 1** and **on for the second-to-last wave**, and unpauses lava for the last wave: the arena itself escalates.

### What to copy from this

1. **One number per room, rising with depth,** spent on enemies with a cost each. Tune cost per enemy, not counts per room.
2. **A wave pattern with a dip and a final peak.**
3. **One featured enemy per room**, introduced alone, then combined.
4. **An alive cap that rises with depth** (2–3 at the start of the run, 6–8 later) separate from the total.
5. **Hazards that switch on as the room escalates.**
6. **A clear-time target**: 25 s early, 40–50 s later.
7. **Variance with a floor**: the normal-distributed slice makes rooms differ, but the minimum-one-of-each rule and the wave pattern keep the shape.
8. **Biome steps** change the enemy set, base budget and health, so each new biome is a new problem, not the old one with more HP.

---

## 2.2 Pacing: intensity curves and rest beats

### Left 4 Dead's AI Director [L4D-Booth]

The cleanest published model of adaptive pacing:
- **Estimate each player's "intensity"**: it rises with damage taken (proportional), being incapacitated, being pulled off a ledge, and nearby enemies dying (more if closer). It **decays toward zero over time, but not while enemies are actively engaging the player**.
- **Build up:** full threat population until intensity crosses a peak threshold.
- **Sustain peak:** keep the full threat for **3–5 s** after the peak, so build-ups have a minimum length.
- **Peak fade:** switch to minimal threats and let the current fight play out until intensity decays out of the peak range (this stops the relax timer starting mid-fight).
- **Relax:** minimal threats for **30–45 s** (or until the players move on), then build up again.

The result: reliable peaks and valleys whose timing and location differ every time. Booth noted that the intensity estimate is crude, yet the pacing it produces works.

### Hades' rhythm

- **Inside a room:** the 30/15/55 wave split (dip, then peak), a 1.0 s gap between waves, and a slow-motion beat on the room's last kill (simulation speed drops to 35%) [HadesData].
- **Between rooms:** every combat room ends with a reward choice and a door choice. Non-combat rooms (shops, fountains, story rooms) and a fountain heal in the stairway after each boss are the long rests [HadesWiki-Chamber].
- **Across a biome:** budget and elites ramp, a miniboss room sits mid-biome, the boss closes it.
- **Survival rooms** (45 s of endless spawns) and Thanatos' kill race change the *goal*, not just the count [HadesWiki-Chamber].

### Rules

- **Plan intensity, don't hope for it.** Write the intended curve for a run (room by room) and for a room (wave by wave) before tuning numbers. Then measure it (chapter 4).
- **The player needs valleys to feel peaks.** Constant pressure fatigues; flat low pressure bores. Pac-Man's scatter phases and Left 4 Dead's relax periods are deliberate rest [GMTK-PacMan][L4D-Booth].
- **A room's last wave should be its hardest moment**, and the room's first seconds should already ask something (pre-spawned enemies).
- **A run should have a sawtooth, not a ramp or a plateau:** each biome or act rises, peaks at a miniboss and boss, then drops at the start of the next section with a rest beat.
- **Big spikes should be authored.** A single room that costs five times the others should be a miniboss, an elite or a trial the player chose, not an accident of the generator. If spikes come from random mixes, cap the budget variance or the number of elite types.

---

## 2.3 Keeping the player moving

- **Enemies are the pieces that move the player.** Hugo Martin: id uses its "chess pieces" to move the player around, get them off ledges and stop them kiting [DoomEternal-PCGN]. Design each room's mix so that standing in one place is punished from at least one direction.
- **No safe corners.** Doom's levels avoid spots where the player can safely pick demons off [DoomEternal-PCGN]; Doom's AI moves in on a player playing peek-a-boo [DoomEternalGD].
- **Resources in the middle.** Doom places health, armour and ammo around the arena to pull players across it [AdamAtomic-Doom]. Pickups (or drops from kills) placed away from the player's current spot create movement.
- **Ranged enemies that keep distance, melee enemies that close, area denial that moves.** The mix of preferred ranges makes the player keep repositioning.
- **Ammo that is scarce on purpose.** Doom Eternal cut ammo capacity so the chainsaw (an aggressive close-range act) is needed [AdamAtomic-Doom][DoomWiki-Chainsaw]. Games where melee refills the gun already have this; make sure the gun is *needed* so the loop runs.

---

## 2.4 The arena is part of the encounter

- **An encounter is enemies plus a space.** Vary fights by mixing enemy types and arena shapes, not by adding bodies [GMTK-WhatWeLearn].
- **Two arena families** [AdamAtomic-Doom]: *jungle gyms* (separate levels, cover from long-range fire, routes between skirmishes) and *canyons* (open, continuous, long sight lines). Too many of one kind makes cover and mobility pointless. Alternate them.
- **Interactive props make the location matter.** Enter the Gungeon's team added flippable tables (that delete nearby bullets), explosive barrels, chandeliers, coffins and mine carts so that *where* the fight happens matters [Gungeon-QA].
- **Hazards that enemies suffer too.** Nuclear Throne's barrels kill the bandits around them [NTWiki]; Doom 2016 has demon infighting [DoomAI]; Hades rooms have spike traps, explosive urns and lava that hit enemies, and knockback into a wall or trap is a whole boon family. A knockback or slam verb without walls, pits and traps to push enemies into has half its job missing.
- **Hand-made rooms beat fully generated ones.** Gungeon found hand-designed rooms more fun and fair, then assembled floors from them with rules [Gungeon-QA]. Hades' level lead found it was more effort to make a room modular than to make more rooms, so variety came from encounters [DigiPen-Gorinstein].
- **Shape decides tactics.** Open circular arenas give room to read and circle enemies (God of War's first ambush) [GD-GoWLevel]; narrow corridors favour piercing and frontal attacks; pillars favour breaking line of sight on snipers. Write down which verb each room shape favours, and make sure every verb has rooms where it shines.
- **Escalate the room.** Hades switches traps on mid-fight [HadesData]; arenas can shrink, flood, darken, or gain hazards as waves progress.
- **Spawn honestly.** Show where enemies will appear (a marker, a portal, a sound) with enough notice, and never spawn on top of the player or behind them off screen. Hades spawns later waves near the player but aggroed and announced by a spawn effect; earlier waves are already in the room.

---

## 2.5 Room goals beyond "kill everything"

- Hades: standard waves, survival (45 s), Thanatos kill races, trials where a spurned god sends extra waves, miniboss rooms, Erebus challenge rooms with Heat [HadesWiki-Chamber].
- Doom: arenas where the gate opens after set waves, with a "kill priority" (Archviles, Buff Totems) that changes order.
- Halo: battle lines, attacking and defending states, retreat conditions and fortifications for each group [Halo-Illusion].
- Ideas that fit a Hades-like: protect or destroy an objective, a bounty target that flees, a timed cache, a no-hit bonus, waves that come from a direction you must hold. Each goal should change Priority or Position, not just add a timer.

---

## 2.6 Encounter checklist

1. Which enemy is this room's highlight, and is it introduced alone first?
2. What is the room's budget and how does it compare with the rooms before and after?
3. What is the wave split? Is there a dip and a final peak?
4. What is the alive cap, and does it rise with depth?
5. Does the mix punish standing still? From which direction?
6. Which verb does this room shape favour? Which verb does this mix demand?
7. Are there hazards, props or walls that the player's knockback, slam or AoE can use?
8. Where and how do enemies spawn, and how much warning does the player get?
9. What is the target clear time and damage taken for a competent player (chapter 4)?
10. If this room is a spike, was it authored as one, and does the player know it's coming?

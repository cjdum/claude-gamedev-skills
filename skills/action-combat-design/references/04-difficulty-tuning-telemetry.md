# 4. Difficulty: curves, targets, telemetry and reading playtest data

Open this chapter when a playtester says the game is too easy, too hard, "off", boring or frustrating; when tuning numbers; when designing difficulty options or Heat-style modifiers; or when building analytics.

---

## 4.1 The two failure ends

- **Boredom:** the player's skill far exceeds the challenge. Symptoms: rooms with no damage taken, one verb used for everything, "enemies are boring and easy", no interest in upgrades (they solve nothing the player can feel).
- **Frustration:** the challenge exceeds what the player can read or react to. Symptoms: deaths the player can't explain, "unfair", "I didn't see it", damage from off screen, quitting after a spike.
- **Flow sits between them and moves upward with skill** [Chen-Flow]. A good curve keeps raising the challenge as the player improves, with dips for recovery.

**Both ends can appear in one session.** A run where most rooms cost nothing and one room costs half your life has *both* problems: the baseline is boring and the spike is a frustration. The fix is not "harder" or "easier", it's shape.

---

## 4.2 Difficulty as variety, not stat inflation

**Proven games make later content and higher difficulties *different*, not just bigger.**

**Hades' Pact of Punishment** (Heat) [HadesWiki-Pact]: each condition is a dial, and most change *what the player must do*:

| Condition | Change | Kind |
|---|---|---|
| Hard Labor | foes deal +20% damage per rank (5 ranks) | stat |
| Lasting Consequences | −25% healing per rank (4) | resource |
| Convenience Fee | prices +40% per rank (2) | resource |
| Jury Summons | +20% enemies per rank (3) | density |
| Extreme Measures | bosses gain new techniques, one region per rank (4) | **behaviour** |
| Calisthenics Program | foes +15% health per rank (2) | stat (only 2 ranks, i.e. at most +30%) |
| Benefits Package | armoured foes gain perks, +1 per rank (2) | **behaviour** |
| Middle Management | +1 armoured foe (or another problem) in each miniboss room | composition |
| Underworld Customs | must give up a boon to leave each region | build |
| Forced Overtime | foes +20% move and attack speed per rank (2) | **tempo** |
| Heightened Security | traps and magma +400% damage | **arena** |
| Routine Inspection | disables meta talents, 3 per rank (4) | build |
| Damage Control | foes ignore their first hit(s), 1 per rank (2) | **verb change** (multi-hit verbs matter) |
| Approval Process | one fewer choice per offer, per rank (2) | build |
| Tight Deadline | a timer per region, 9 min minus 2 per rank | tempo |
| Personal Liability | removes the player's post-hit invulnerability | defence |

Note how small the pure health dial is (+30% at most) compared with the behaviour, tempo and composition dials. Health inflation makes fights longer, not harder in an interesting way.

**Dead Cells' Boss Stem Cells** [DeadCellsWiki-BSC]: each cell raises enemy tier, density and variety, changes bosses' early phases, removes healing fountains (eventually all flask refills), and at the top level increases mobs' detection range and lets them teleport to the player. Rewards rise with it (more cells, better items, new doors).

**Doom Eternal** [Shack-DoomEternal]: higher difficulties mean more decisions per second; Eternal throws strong enemies at players from the start instead of ramping over three or four levels. Doom 2016's token counts rise with difficulty [DoomAI].

**Halo** [Halo-Illusion]: tougher enemies were *perceived as smarter* (section 4.5), and "consistent challenge" plus "negative reinforcement for boring tactics" were explicit design rules.

**Nuclear Throne** [NTWiki]: difficulty (portals entered) raises the number of enemies; loops add only 5% health each.

**Rule:** to make a game harder, in order of preference:
1. New enemy types or combinations (a new question).
2. New behaviour on existing enemies (elite perks, new attacks, faster tempo).
3. More attackers at once (tokens, alive cap) and denser waves.
4. Arena changes (hazards on, less space, darkness).
5. Resource pressure (less healing, fewer choices).
6. Damage dealt by enemies.
7. Enemy health, last, and sparingly.

---

## 4.3 Curves

- **Hades' in-biome curve** [HadesData]: the room budget rises linearly with depth (Tartarus 41 → about 150 points across the biome), types per wave and alive cap rise with depth, elites become more likely, then a new biome resets to a new enemy set with about twice the health and a higher base budget. Health stays flat within a biome; numbers and composition do the work.
- **Sawtooth, not ramp:** each section builds to a peak (miniboss, boss), then drops at the next section's start [GMTK-PacMan]. Spelunky's second world is often the hardest because the player is tired, not because its numbers are bigger [game-design ch. 3 §8].
- **Early run: let the player win, then bite.** Keep the first 30 s easy and give an easy win in the first few minutes [game-design ch. 3 §8], but by the third or fourth room an ordinary room should cost a careless player something.
- **Upgrades must be outpaced.** If the player's damage grows with boons and enemy durability and threat don't, the late run collapses into boredom (the classic roguelite "upgrades too strong" complaint). Hades raises base health by biome (about ×2 per biome) and the budget by room, which together outpace typical boon growth while letting strong builds feel strong.

---

## 4.4 Target ranges (starting points, tune by play)

These combine shipped data (cited) with this skill's suggested defaults (marked "suggested").

| Measure | Range | Basis |
|---|---|---|
| Ordinary combat room clear time | 25–50 s; early rooms ~25 s | Hades' fast-clear thresholds 25 / 40 / 45 / 50 s by biome [HadesData] |
| Survival-type room | ~45 s | Hades [HadesWiki-Chamber] |
| Enemies alive at once | 2–3 early, rising to 6–8 | Hades alive cap 2.3 + 0.35/room to 8 in Tartarus; Elysium max 6 [HadesData] |
| Waves per room | 1–3 early, 2–3 mid, 3 late | Hades [HadesData] |
| Enemy types per room | 1–2 early, 2–4 late | Hades [HadesData] |
| Fodder hits-to-kill (when introduced) | 1–3 | Hades Numbskull 2, HLD 1–3 [HadesData][HLDWiki] |
| Standard enemy hits-to-kill | 1–2 combos | Hades Thug ~2 combos, Witch ~1 [HadesData] |
| Damage per ordinary enemy hit | 8–25% of starting life | Hades 3–10 of 50 [HadesData]; HLD 20–40% [HLDWiki] |
| Post-hit invulnerability | ~1–1.5 s after a big hit only | Hades 1.3 s after ≥25% of max life or ≥10 damage within 0.6 s [HadesData] |
| Rooms with zero damage taken (competent player, mid-run) | suggested: under 30% | – |
| Room-to-room damage variation | suggested: no ordinary room above ~3× the median; bigger spikes only in authored rooms (miniboss, elite, trial) | – |
| Typical ordinary room cost, mid-run | suggested: 5–15% of max life for a competent player | derived from the health budget below |

### The health budget (how to set damage targets for a run)

1. Total health available across a section = starting max life + healing the section offers (fountains, drops, shop) + expected upgrades to max life.
2. Subtract a margin the player should arrive at the boss with (say 50–70% of max life for a competent player).
3. Divide the rest by the number of combat rooms, weighting authored peaks (miniboss ×2–3).
4. That is the per-room damage target. Compare the logs with it room by room.

---

## 4.5 Reading playtest data

### What to log (per room, per run)

- Room id, depth, budget, waves, enemy types and counts, elites.
- Time to clear; time per wave.
- Damage taken, split by enemy type and attack; hits taken; damage taken while off screen.
- Damage dealt per verb, uses per verb, hits per use, kills per verb, armour broken per verb, interrupts and hazard kills.
- Enemies alive over time (to see the intensity curve) and the number attacking at once.
- Resource flow: shots fired, shots refilled, empty-gun time; super gauge filled, fired, targets hit.
- Deaths: what killed the player, where, at what health, and what they were doing.
- Choices: which upgrades were offered and picked, and how long the pick took.

### How to read it

- **Read shape before averages.** A per-room damage series such as 6, 0, 9, 0, 50, 12, 0 has a mean of 11 that describes no room. Plot it. Here the shape is a boring plateau with one spike.
- **Separate the spike's cause.** Was it one enemy type, a combination, an elite, a lack of space, an off-screen attack, or the player's attention (a long upgrade pick before the room)? Spikes caused by a combination are design opportunities; spikes caused by off-screen damage are bugs.
- **Zero-damage rooms mean nothing in the room could threaten that player.** Check the room's alive cap, tokens, tells and enemy speed before blaming health.
- **A verb with many uses and little effect is a tell of a design gap,** not of player error (chapter 3).
- **Compare a human with a bot.** A bot with human-like reaction times and miss rates shows the floor; the designer's own play shows the ceiling; a playtester's play is the truth for feel. Bots can't feel boredom: a bot that loses sometimes doesn't mean a human is challenged.
- **Halo's lesson:** Bungie asked testers whether the game was too hard and whether the AI seemed intelligent, and compared weak and tough enemy builds. The tough build moved "too easy" from 36% to 0%, "about right" from 52% to 92%, and "AI not intelligent" from 20% to 0% [Halo-Illusion]. *Ask how it felt as well as measuring.* And: making enemies tougher can fix "boring" and "dumb" at the same time.
- **Death heatmaps.** Bungie recorded where and how players died in Halo 3 playtests to find encounters that spiked unfairly [Wired-Halo3]. Cluster deaths (and big damage events) by room and enemy type.
- **Count across players.** One person's run is an anecdote; look for the same pattern across sessions [game-design §6].
- **Change one thing at a time, and change it a lot.** Doubling or halving finds the space faster than nudging [game-design §6].
- **Ignore proposed fixes, keep the problems** [game-design §6]. "Make enemies stronger" is a proposed fix; "I'm not interested in upgrades" and "enemies are boring" are the problems.

### Symptom → cause table

| What the player says or the log shows | First things to check |
|---|---|
| "Too easy", many zero-damage rooms | Alive cap and tokens too low; tells too long; enemies too slow; enemies die before attacking; player damage outpacing health ramp; player's post-hit invulnerability too generous |
| "Enemies are boring" | Enemies don't differ in the question they ask; they die before showing behaviour; no combos of enemies; no elites with behaviour changes; arenas don't interact |
| "Not interested in upgrades" | Upgrades don't solve a felt problem (no pressure); they change numbers, not behaviour; the base kit already wins |
| One enormous spike | An authored peak with no warning; an unlucky mix (variance too high); an off-screen or stacking attack; the alive cap jumping |
| "Unfair", "didn't see it" | Off-screen hits; tells shorter or quieter than others; attacks starting during the player's lockout; hit reactions not readable |
| One verb does most of the damage | Chapter 3's table |
| The super fires at nothing | Chapter 3.6 |
| Difficulty "off" overall | Flat curve (no ramp within a section) plus random spikes; check budget vs depth, elite rate vs depth, and damage multipliers by depth |

---

## 4.6 Adaptive versus fixed difficulty

- **Fixed difficulty with optional dials** (Hades' Pact, Dead Cells' Boss Cells) suits a roguelite: players choose harder conditions for rewards, and the curve inside each run stays authored.
- **Explained assists** let players lower the challenge without shame: Hades' God Mode starts at 20% damage resistance and adds 2% per death, up to 80%, and doesn't change enemy damage or the player's output otherwise [Inverse-GodMode]. Celeste's Assist Mode is explained up front [game-design ch. 5].
- **Hidden adaptive difficulty** (Left 4 Dead's director, Resident Evil 4's hidden difficulty, Hunicke's Hamlet system that adjusted supply) works best for *pacing* (when threats come) rather than *power* (how strong they are) [L4D-Booth][Hunicke-DDA]. Players who notice rubber-banding on power feel cheated; players rarely notice pacing.
- **Hades does a little invisible help:** the 1.3 s auto-defense after big hits, and Heat conditions that can turn it off [HadesData][HadesWiki-Pact].
- **Recommendation for a Hades-like:** a fixed, authored curve per run; optional Heat-style dials that mostly change behaviour; an explained assist; pacing-only adaptation (for example, delaying the next wave's spawn when the player is at low health), never secret enemy weakening.

---

## 4.7 Tuning practice

- **The designer (or the agent) owns the numbers; the playtester judges by playing.** Present changes as before/after with the measured effect.
- **Tune by data files, not code.** Every number in this chapter should be a field in a data file with a comment saying what it does.
- **Tune in this order:** encounter composition and alive cap → enemy tells and tempo → enemy damage → player kit costs → health. Health last.
- **Re-measure after every change** with the same seeds (bot runs) and record the per-room series, not just win rate.
- **Expect knock-on effects.** Doom Eternal's critic notes that small changes (weak point damage scaling, ammo caps) had large secondary effects on which weapons were viable [AdamAtomic-Doom].

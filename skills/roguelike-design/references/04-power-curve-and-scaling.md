# Power curve versus enemy scaling

Why runs get boring when the player outscales, how the reference games keep pressure while upgrades still feel strong, and how to measure it.

## 1. The core problem

A roguelite run has two curves:
- **P(t):** the player's power. It covers damage per second and how many hits it takes to kill each enemy type, effective health (max health, damage reduction, dodge, healing) and control (stuns, knockback, slows, charm, deflect).
- **D(t):** the game's pressure. It covers enemy health and armour, damage, speed and aggression, how many enemies are alive and attacking at once, how complex their patterns are, the room hazards and the limits on healing.

**Fun lives in the gap.** P should jump above D for a room or two after each spike, so the player *feels* the upgrade. Then D should catch up through new threats, so the next upgrade is wanted again.

- If P climbs while D stays flat, every room gets shorter and easier. Upgrades stop mattering because nothing tests them. That is the outscaling death: "enemies get super boring and easy, so why care about upgrades?"
- If D climbs while P stays flat, upgrades feel weak and the player feels cheated.
- If both climb **as pure numbers** (enemy health up 10%, player damage up 10%), nothing changes for the player. That is the stat treadmill, and it makes upgrades feel fake.

**Law:** scale pressure with *new kinds* of threat more than with bigger numbers. A new threat asks for a different answer, which makes the matching upgrade exciting.

## 2. How each reference game scales

### Hades: change the roster, add armour, add perks
- **By region, not by chamber:** each region has its own enemy set, traps and arena shapes. Asphodel's standard enemies have about 2× Tartarus' health (Bloodless 310 against Thug 160) plus magma. Elysium's enemies come back as ghosts if you don't collect their souls. Styx adds poison and satyrs.
- **Within a region:** later chambers have more waves and more **elites**. Elites are armoured, with armour of about 1.5–3× their health (Thug 160 health and 480 armour), can't be staggered until the armour breaks, and use upgraded attacks. Every region has one optional miniboss behind a skull door, with a richer reward.
- **Heat** puts the levers in the player's hands. Its prices (chapter 1, §6) show what Supergiant thinks hurts: speed (+20% a rank) costs 3 Heat, fewer choices and fewer Mirror talents cost 2, health (+15%) and damage (+20%) cost 1. Benefits Package gives armoured foes perks: teleporting, gravity, linked lasers, shields for allies, decoys.
- **Bosses** get Extreme Measures (new moves and phases), not just health.
- **Result:** you outscale Tartarus mid-run, and then Asphodel's new threats arrive. Each region is a fresh test of the build.

### Dead Cells: enemy tier by biome, power budget fixed by biome
- Each biome has an **enemy tier range**: Prisoners' Quarters 1–3, Promenade 3–7, Ramparts 7–13, Stilt Village 14–18, Clock Tower 19–23, High Peak Castle 24–27.
- Each biome also has a **gear level** and a **fixed number of Scrolls**: Prisoners' Quarters 2 Power; Ramparts 3 Power + 2 dual; Clock Tower 4 Power + 2 dual.
- Because the designers know how many Scrolls a player *can* have at each biome, enemy tiers are tuned against a known power budget. Side routes that skip a Scroll (Prison Depths' one Scroll is in a cursed chest) are a risk choice.
- **Boss Stem Cells** (0–5) are difficulty levels unlocked by winning:
  - each raises enemy tier, density and variety;
  - each cuts healing: flask refills between biomes go away by stages, down to none at 4–5;
  - 4+ cells give enemies more detection range and teleporting;
  - 5 cells add the Malaise meter (it rises over time, killing lowers it, and high Malaise makes enemies stronger);
  - in return, more cells drop, item levels rise and the Legendary Forge cap goes up.
- **Lesson:** healing scarcity is the main lever, not enemy health.

### Risk of Rain 2: time is the enemy
- The difficulty coefficient (from the wiki) is (1 + 0.3×(players−1) + minutes × 0.0506 × difficulty × players^0.2) × 1.15^stages, where difficulty is 1 on Drizzle, 2 on Rainstorm and 3 on Monsoon.
- Enemy level = 1 + (coefficient − playerFactor)/0.33. Each level gives +30% health and +20% damage. The coefficient also sets spawn rates and which monsters can appear: elites, then minibosses and bosses outside the teleporter event.
- Chest prices = base × coefficient^1.25, so gold buys a falling share of power if you dawdle.
- **Directors** spend "credits" on spawn cards. Each card has a weight, a cost and a minimum stage. Elites cost a multiple of the base card. Credit income rises with the coefficient.
- **Lesson:** pressure rises continuously and visibly (the difficulty bar names its levels: Easy, Normal, Hard, Very Hard, Insane, Impossible, then "I SEE YOU" and worse). The player races it by looting faster: speed of play is the counter-lever.

### Slay the Spire: acts and Ascension
- Each act has a debut pool (the first 3 fights of Act 1 draw from weaker enemies), new elites and a new boss pool, so the threat changes in kind.
- Elites always pay a relic. Players choose map paths through more elites (risk, power) or fewer (safety).
- **Ascension 1–20** stacks modifiers:
  - ~60% more elites;
  - deadlier and then tougher normal enemies, elites and bosses;
  - less healing after bosses;
  - starting damaged, cursed, with lower max HP and one fewer potion slot;
  - fewer upgraded cards;
  - poorer bosses, worse events, dearer shops;
  - **harder movesets** at A17–19;
  - a **double boss** at A20.
  - The late levels change *behaviour*, not numbers.

### Balatro: an exponential target forces multiplicative builds
- Base chip targets by ante (White stake) are 300, 800, 2,000, 5,000, 11,000, 20,000, 35,000 and 50,000. That is about ×2.5 per ante early.
- Small Blind = 1× base, Big Blind = 1.5×, Boss Blind = 2× (The Wall is 4×). Boss Blinds add a rule that hurts certain builds.
- **Lesson:** additive upgrades (+Chips, +Mult) can't keep up with an exponential target, so the curve itself *demands* that players find multiplicative synergies (×Mult Jokers, retriggers). The difficulty curve and the build system are the same system.

### The Binding of Isaac: floors, curses, champions
- Each chapter brings a new floor theme and enemy set, and later floors have harder room layouts.
- **Champions:** coloured variants with properties.
- **Curses** (Darkness, Labyrinth, Lost, Unknown, Maze, Blind) change *information* or layout, not stats. The chance of a cursed floor rises with progression.
- Health is scarce, and Devil deals tempt you to trade it.

### Returnal: proficiency caps per act
- Weapon power comes from Proficiency, which kills raise. It is capped per act (15 in Act 1, 30 in Act 2), so the player can't run away with power within an act. Each biome's enemies are tuned against that cap.
- **Adrenaline** (gained by killing without being hit, lost when hit) gives skilful play a power spike that taking a hit takes away. Pressure stays *personal*.

## 3. Levers for raising pressure, best first

Rank them by how much they change what the player has to *do*:

1. **New enemy kinds** that need different answers (shielded fronts, snipers, summoners, burrowers, healers, bombers, flyers). Every new kind makes an upgrade family relevant again.
2. **Elite modifiers:** armour that needs a breaker; perks such as teleporting, gravity, linked beams, ally shields, decoys; upgraded attacks.
3. **Composition:** pairing enemies whose threats combine (a shield wall in front of artillery, a healer behind brutes, a fast flanker with a slow zoner).
4. **Simultaneity:** more enemies alive and attacking at once, overlapping waves, attack tokens.
5. **Arena hazards:** traps, magma, smoke and pits that enemies and the player can both use.
6. **Speed and aggression:** shorter wind-ups, faster projectiles, less recovery time. Use with care, because fairness depends on readable tells.
7. **Fewer resources:** less healing, dearer shops, fewer offer choices.
8. **Raw health and damage:** the weakest lever and the most "fake-feeling". Keep it small (Hades caps health inflation at +30%) and pair it with the levers above.

## 4. Keeping upgrades feeling strong while pressure rises

- **Scale threat in kind; let upgrades scale in number.** The player sees their damage number grow and enemies die faster, *and* meets new threats that make the next pick matter.
- **Hits-to-kill is the felt number.** Pick targets per enemy class and depth, for example:
  - fodder 1–2 hits all run;
  - standard enemies 5–7 hits at the start, 3–4 with a good build mid-run, back to 5–6 against the next tier;
  - heavies 12–15 hits plus armour.

  Let the player see standard enemies melt *for a while* after a spike. Then introduce the next tier rather than inflating the old one.
- **Armour as a gate, not a sponge:** armour that only some verbs or upgrades break (Hades' Hide Breaker) makes "which upgrade do I take?" a real question.
- **Let elites and minibosses carry depth pressure.** They are the rooms where the build is tested, and they should pay better.
- **Reward fast and clean play** (Hades' Pierced Butterfly, Thanatos' kill race, Erebus no-hit gates, Returnal's Adrenaline, Dead Cells' timed doors). Strong builds then race for bonuses instead of coasting.
- **Give strong players opt-in pressure** (Heat, Boss Cells, Ascension, stakes) with rewards. Don't punish everyone for the best player's build.

## 5. Spotting outscaling in data

Instrument and chart these by room depth:
- **Time to kill** each enemy role, and damage dealt per verb (attack, special, cast, dash, super). If the time to kill a standard enemy halves from depth 2 to depth 8 while its role and health stay the same, the player is outscaling.
- **Health lost per room.** It should *rise* with depth, or stay flat while waves get more complex. Zero-damage rooms in the second half are a red flag.
- **Room clear time.** Late rooms should not be much shorter than early ones. If they are, pressure isn't keeping up; if they are much longer, damage is too low.
- **Share of damage by verb.** If one verb deals 70–80% of all damage, the other verbs' upgrades are dead picks. Hades' Attack, Special, Cast and Dash all get used in every fight.
- **Offer behaviour:** time to pick, skip or reroll rates, and pick rate per upgrade (Slay the Spire's method). Very fast picks with near-uniform rates mean the choice doesn't matter. One upgrade picked about 90% of the time is a dominant option.
- **Win rate by build** (by giver mix and by verb): this exposes dominant builds and dead ones.
- **Run length and deaths by depth.** Deaths should spread across the run with a bump at bosses and elite rooms, not cluster in one room.

## 6. Questions to ask

- At depth N, what's new that the player hasn't had to answer before?
- Which upgrade families does each enemy kind make valuable? Is any upgrade family valued by no enemy?
- After the best possible pick at room 3, how many hits does a standard enemy take at room 6? Is that by design?
- Where does the run *test* the build: miniboss, elite room, boss? Does each test reward the investment?
- Which pressure lever did we last pull? If it was health or damage, what kind-of-threat lever could replace it?
- Is there an opt-in difficulty ladder for players who outscale everything?

# Why upgrades feel exciting: offers, rarity, synergy and economies

What makes a player lean in at a reward screen, with the offering systems of the reference games and their numbers. General principles from Game Maker's Toolkit and Indie Game Clinic live in the `game-design` skill, chapter `04-roguelike-progression.md` (sections 3–5). This chapter adds the reference data and the action-roguelite reading.

## 1. The seven reasons a player cares about an upgrade

1. **It changes what I do, not just how big the number is.**
   - A Daedalus Hammer that turns the blade's thrust into a crit thrust changes which button you press.
   - A Hades Legendary changes a rule.
   - Even Hades' raw-damage boons come with a status effect.
   - A "+10% damage" card is a choice, but not an interesting one.
2. **It builds toward something.**
   - Tier-2 boons that need a Tier-1 signature, Slay the Spire's Body Slam (damage equals Block), Dead Cells' colour scaling, Isaac's tear modifiers that stack visibly: each pick makes the next pick of that family better.
   - The feeling is "I'm one card away".
3. **I can see and hear it.**
   - Every Hades god has a colour, a sound and a voice line when the effect fires.
   - Balatro animates every scoring step (the chips tick up, each Joker wiggles, the Mult catches fire).
   - Isaac shows items on Isaac's body and changes the tears.
   - An upgrade the player can't see is forgotten by the next room.
4. **The situation keeps asking for it.**
   - Chain lightning matters only in crowds, deflect only against bullets, armour-piercing only against armour.
   - Upgrades are exciting when the next rooms will *test* them. Enemy and room variety is what gives upgrades value.
5. **It's scarce.**
   - Hades allows 2 Hammers a run and one boon per slot.
   - Isaac's Devil deals cost max health.
   - Gungeon's Magnificence makes a second A/S item unlikely.
   - Dead Cells puts a fixed number of Scrolls in each biome.
   - Scarcity makes each pick a commitment.
6. **It's a gamble with a known shape.**
   - Rarity colours, a skull on a door, a sealed chest, a Chaos gate or a Devil room price are all *partial information*: the player knows the kind of thing and its odds, not the exact card.
   - Anticipation lives between the door and the pick.
7. **It costs something I care about.**
   - The pain of choice: taking one thing means losing another (2-of-3 left behind; an exchange that replaces a held boon; Chaos' curse first; Returnal's parasites with a downside; Dead Cells' cursed chest).
   - A choice with no cost is a formality.

## 2. "Want" versus "need"

A good reward system offers both on most screens and at most doors.
- **Need:** health (Centaur Heart, fountains, food), money before a shop, defence before a boss, a fix for a weakness the run exposed (no area damage, no ranged answer to snipers).
- **Want:** the next card of a forming build, a Duo, a Legendary, a Hammer.

Hades does this at two levels:
- **The door** decides the kind (boon from which god, Pom, Hammer, health, gold, meta currency).
- **The offer** lets you pick among a god's three, and the three usually mix kinds: a slot boon, a passive, sometimes an exchange or a Duo.

**Smell test:** if the best door is obvious every room, either all doors are the same kind of thing or one kind is always strongest.

## 3. Offering patterns in the reference games

### Hades
- The door shows the god. The offer is 3 of that god's eligible boons, weighted toward slot boons for empty slots, Tier 2 when the prerequisites are held, and Duos and Legendaries when eligible.
- Only one boon per slot. A new god's slot boon can **exchange** a held one at one rarity higher, keeping the level. That makes late offers interesting even when every slot is full.
- **Poms** level a boon of your choice (3 offered), with diminishing returns after level 3. They are the "deepen" option against new boons, the "widen" option.
- **Hammers** are separate, rare (2 a run) and change the weapon.
- **Chaos** is a curse now for a blessing later, behind a health toll.
- **Hermes** adds a slotless speed boon now and then.
- **Rerolls:** Fated Authority (doors) and Fated Persuasion (offers), bought with meta currency, few per run.
- **Bias tools:** keepsakes (which god first, better rarity), Mirror rarity talents.

### Slay the Spire (MegaCrit)
- **Card rewards:** 3 cards after each fight. Rarity per card:
  - normal fights 60% Common, 37% Uncommon, 3% Rare;
  - elites 50% / 40% / 10%;
  - shops 54% / 37% / 9%.
- **Rare pity offset:** starts at −5%, rises 1% for each Common rolled, resets to −5% when a Rare appears, and caps at +40%. Long dry spells make a rare more likely.
- You can **skip** a card reward. Removing cards (shops, events) matters as much as adding, because a lean deck draws its combo.
- **Relics:**
  - elites always drop a relic;
  - bosses offer a choice of 3 boss relics (big, often with a drawback);
  - the shop's third relic slot is always a shop relic;
  - event relics come only from events.
- **Neow** at the start offers 4 blessings: one card-related, one small, one "big reward plus a drawback", and one that swaps your starter relic. A short 2-option list appears if you died before the first boss.
- **Metrics practice** (Giovannetti, GDC 2019, "Metrics Driven Design and Balance"): an in-house metrics server from early development; pick rates and win rates per card and relic drove buffs and nerfs; designers were warned not to misread metrics without context.

### The Binding of Isaac (McMillen)
- 700+ items in Repentance, each in one or more **item pools** (Treasure, Shop, Boss, Devil, Angel, Secret, Curse, Library, Planetarium and more). Each pool has its own feel and power band.
- Almost all items have weight 1. A few are down-weighted (Mega Blast 0.2 in the Devil pool).
- Hidden **quality 0–4** per item is used by some rerolling effects.
- **One free Treasure Room a floor** (keyed from floor 2), a boss item each floor, and a shop.
- **Devil Rooms:**
  - 1% base chance after a boss;
  - +35% if you took no red-heart damage in the boss fight;
  - +99% if you took none all floor;
  - other modifiers for behaviour;
  - the chance falls to ×0.25 if you saw a Devil door less than two floors ago.
  - Items cost 1–2 heart containers, so you pay in survivability.
  - Taking any deal locks Angel Rooms out for the run. Refusing makes Angels possible (free, holy items).
- **Planetarium:** 1% base, rising for each Treasure Room you *skip*. Skipping one reward makes a rarer one likelier.
- **Synergies** are emergent and visible: tear-modifier items combine (homing + piercing + explosive + split shot), and the result is visible on screen. Players chase "broken" combos, and the game accepts them because runs reset.

### Enter the Gungeon (Dodge Roll)
- 5 qualities, D, C, B, A and S, by chest colour (brown, blue, green, red, black). Boss reward odds rise by floor:

  | Floor | D | C | B | A | S |
  |---|---|---|---|---|---|
  | 1 (Keep) | 10% | 50% | 35% | 4% | 1% |
  | 2 (Proper) | 0% | 40% | 44% | 11% | 8% |
  | 3 (Mines) | 0% | 20% | 40% | 30% | 10% |
  | 4 (Hollow) | 0% | 10% | 50% | 30% | 10% |

- **Magnificence** stops runs from collecting many top items. Each A or S item you pick up adds 1 Magnificence. When the game then rolls an A or S reward, it is downgraded with a chance of **about 80% at 1 Magnificence, 96% at 2 and 99% at 4**.
  - Result: most runs get roughly one top-tier item, so a run's identity forms around it.
- **Room-clear reward pity:**
  - The chance starts at (10 + Coolness − Curse)%.
  - Each cleared room without a reward raises it by 3×1.25^n, up to 20.
  - It resets when a reward drops.
  - A reward is 20% a chest and 80% a pickup.
- **Two treasure chests a floor:** one is always a gun, the other always an item. Locked by keys, which are scarce.
- **Synergies** are hand-authored pairs (named, with a visible icon when they activate).

### Dead Cells (Motion Twin)
- **Weapons and skills** have random **affixes**. Each item has one or two colours (Brutality, Tactics, Survival), and damage scales with your Scroll points in that colour. Builds are "which colour am I stacking".
- **Scrolls of Power** are placed in fixed numbers per biome:
  - Prisoners' Quarters: 2 Power;
  - Ramparts: 3 Power + 2 dual;
  - Clock Tower: 4 Power + 2 dual.
  - The power curve per biome is therefore **guaranteed**, and only the colour choice varies.
- **Cursed chests:** a big reward, and you die in one hit until you kill 10 enemies.
- **Timed doors:** reach them before a run-clock time for bonus loot (the first, in Prisoners' Quarters, closes at 2 minutes).
- **Challenge Rifts:** a 20% chance per non-boss biome; a trap gauntlet for a chest.
- **Blueprints** drop at fixed rarities (100%, 10%, 1.7%, 0.4%, 0.03%) and widen the item pool once paid for at the Collector.

### Risk of Rain 2 (Hopoo)
- **Small chests:** 79.2% Common, 19.8% Uncommon, 0.99% Legendary.
- **Every item stacks.** A second copy adds a defined amount (linear, hyperbolic or "proc chance plus duration"), so even common items stay exciting late. Builds are stacks.
- Chest **prices scale with difficulty** (cost = base × difficulty coefficient^1.25), so money keeps pace with enemies.
- Shrines and printers convert items. The Lunar Bazaar sells cursed items with big upsides and real downsides.

### Balatro (LocalThunk)
- Jokers are 70% Common, 25% Uncommon, 5% Rare. Legendary only from a rare Spectral card.
- **5 Joker slots** by default force choices and selling. Effects are mostly *additive Mult*, *multiplicative Mult* or *conditional*.
- The score target grows **exponentially** by ante, so additive upgrades fall behind and the player is pushed to find multiplicative combos (see chapter 4).
- **Boss Blinds** have rules that invalidate certain builds. They don't repeat until all have been seen, and each has a minimum ante.

### Returnal (Housemarque)
- **Weapons:** traits are grouped (4 groups per weapon, at most one trait per group) and unlock as you fire the weapon.
- **Proficiency** rises with kills and sets found weapons' power. It is capped per act (15 in the first act, 30 in the second).
- **Parasites:** each has a positive and a negative effect, shown before you attach it (max 5).
- **Malignant items:** a chance to give a Malfunction that you clear by completing a shown task.
- **Adrenaline:** levels gained by killing without being hit and lost when hit; the reward is for playing well, not for picking well.

## 4. Rarity and anticipation

- **Show rarity always** (colour of card and frame, Hades' laurels, Gungeon's chest colours). Rarity is the anticipation channel.
- **Rarity should raise the same effect,** not swap it for a different one, so a player can learn a boon once and value higher rarity at a glance (Hades: Common to Heroic multiplies the same number, roughly ×1.25, ×1.5, ×2).
- **Use rarity sparingly for "rule" items:** Hades' Legendaries and Duos are their own colour and need prerequisites, so they feel *earned* rather than lucky.
- **Pity timers** keep dry spells short: Slay the Spire's rare offset, Gungeon's room-reward ramp, Isaac's Planetarium bonus.
- **Diminishing top-end** keeps runs from snowballing: Gungeon's Magnificence; Hades' 2-Hammer cap; Poms' falloff after level 3.
- **Skull doors and elite rooms:** better rarity for harder rooms is the cleanest risk-reward in the genre.

## 5. Timing of power spikes

- **A first build-defining pick early.** Hades' first chamber gives a boon, and keepsakes let you pick whose. Slay the Spire gives a card after the first fight and Neow at the start. The player should have an identity within 2–3 rooms.
- **A spike before a test.** Charon's shop sits right before each boss; minibosses mid-region pay higher rarity; Dead Cells' Scroll count rises before bosses.
- **Late spikes need prerequisites.** Duos and Legendaries need Tier 1 and 2 picks, so they arrive in the second half of a run, when the player has invested. A one-biome run of about 10 rooms only covers Hades' Tartarus, where Duos are rare. Shorter runs must lower prerequisites or give more picks a room.
- **Re-spike after a plateau.** Exchanges (rarity +1), Poms, Hammers and Chaos blessings that turn on after a curse all give "new" power late without new slots.
- **Pacing check:** chart power (damage per second, effective health) against enemy pressure by room. The player should *feel* each spike for a room or two, and then the game should catch up (chapter 4).

## 6. Shops and economies

- **One currency for the run, one for the meta.** Hades: Obols in the run; Darkness, Keys, Gems, Nectar, Diamonds, Ambrosia and Titan Blood in the meta, each with one job. Isaac: coins, keys and bombs, each a verb.
- **Shops come at decision points.** Charon appears before each boss and occasionally mid-region. A shop's three items are all "gold laurel" kinds, so it's a chosen reward, not a trash bin.
- **Prices make the choice:** Hades' base prices are boon 150, random boon 125, Centaur Heart 125, Pom 100, Hammer 200 and food 50, against about 100 Obols per gold door plus drops. A shop visit is usually 1–2 items, which keeps the pain of choice.
- **Narrow the pool as the run goes:** Hades offers only 4 Olympians per run once 4 are held, so later rewards deepen the build.
- **Sell-back** (Hades' Pool of Purging) lets a player correct a build and fund a pick.
- **Health as currency** (Isaac's Devil deals, Hades' Chaos toll, Dead Cells' curse, Gungeon's blood shrines) is the most dramatic price, because it's paid in risk.
- **Gamble options** (Gungeon's chance shrines, RoR2's Shrine of Chance, Isaac's beggars and machines) give money a second use and make small surprises.

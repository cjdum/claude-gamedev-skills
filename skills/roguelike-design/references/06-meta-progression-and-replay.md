# Meta progression and replay hooks

What pulls a player into run 20 and run 100. The general principle (meta should add variety, knowledge and options more than raw power) is in the `game-design` skill, chapter 04 §10. This chapter gives the reference systems and their pacing.

## 1. Five kinds of hook

1. **Mastery:** I got better; this run I'll reach further. This needs a game where skill matters and death is clearly the player's fault.
2. **Variety unlocks:** new items, rooms, weapons and characters join the pool. Run 30 contains things run 3 didn't.
3. **Power unlocks:** permanent stat or ability gains. They help weaker players and make the curve forgiving, but blur "did I improve or did the game get easier?"
4. **Story and characters:** something new is said or happens after each run, win or lose. Hades' signature hook.
5. **Goals and challenges:** bounties, prophecies, achievements, Heat, Ascension, daily seeds. Each tells the player *how* to play this run differently.

Strong games stack all five. Each run should advance at least two, so a bad run still pays.

## 2. Hades' meta systems and what each one does

| System | Currency | What it gives | Hook kind |
|---|---|---|---|
| Mirror of Night | Darkness | talents, many of them build options (back-stab, ammo-in-foe, two statuses, gods held), plus some raw power (health, revives) | power and variety |
| House Contractor | Gems, Diamonds | **new room kinds in the run** (fountains, troves, urns, Erebus gates), keepsake swapping, cosmetics | variety and story |
| Keepsakes | Nectar gifts to characters | an equippable modifier per region; ranks up with use (25 and 50 encounters); god keepsakes steer offers | variety and steering |
| Companions | Ambrosia | a summonable ally per character, as a Call | variety |
| Weapon Aspects | Keys, Titan Blood | 24 rule-changing variants of 6 weapons | variety and mastery |
| Pact of Punishment | — | opt-in difficulty with bounties of rare currency | goals and mastery |
| Fated List | — | 55 tasks that point at unused content | goals |
| Codex | — | lore entries filled by meeting things | story and knowledge |
| Relationships | Nectar, Ambrosia | dialogue chains, quests, endings, story beats | story |
| Fishing, the music stand, decor | various | small, optional pleasures at home | texture |

**How the story hook works:**
- Hades wrote about 10 hours of dialogue in event chains, with priority and condition rules. After every run, characters comment on what happened: which boss killed you, which weapon you used, which god you favoured.
- Supergiant chose a roguelike partly because *Pyre* showed most players finish a game only once; a game played repeatedly can carry a branching story.
- Death is the story's engine: you return home, and home is where the story happens.
- The game's writing is detailed in the `game-writing` skill.

**How the difficulty hook works (God Mode):** 20% damage reduction that grows 2% per death, up to 80%. It's a toggle, not an easy mode, so the loop stays intact.

## 3. Unlock pacing

- **Hades:**
  - run 1 has no Wells; the Mirror arrives after the first death;
  - Alecto and Tisiphone join Megaera after a few attempts;
  - Trials appear after 3 runs and Chaos gates after 6;
  - the Mirror's green talents need 300 Darkness collected;
  - weapons need Keys (one more per weapon);
  - the Pact arrives after the first clear;
  - Extreme Measures needs all three Furies seen;
  - Contractor items unlock in chains (Fountain Tartarus first);
  - the story's ending needs about 10 clears, and an epilogue follows.
  - New systems keep arriving for 20–60 hours.
- **Dead Cells:**
  - blueprints drop in a run but must be carried to the Collector between biomes and paid for in cells; die first and they're lost.
  - Runes (vine, teleport, ram and more) open new routes.
  - Boss Cells unlock by winning.
  - New items widen the pool, and early items are diluted.
- **Slay the Spire:**
  - each character's cards unlock in batches by score;
  - characters 2–4 unlock by playing;
  - Ascension levels unlock one at a time per character;
  - Act 4 unlocks via three keys;
  - Neow's blessing scales with how far the last run got.
- **Isaac:** hundreds of unlocks tied to achievements (beat X with Y, do Z). Each adds items to pools, characters, challenges and endings. The pool grows over hundreds of hours.
- **Gungeon:** Hegemony Credits buy items in the Breach that then appear in the pool. Rescued NPCs set up shop. Shortcuts open with resource offerings.
- **Balatro:** decks and stakes unlock by winning; Jokers by achievements. There are 8 stakes per deck.
- **RoR2:** survivors, skills, items and artifacts unlock through challenges. Eclipse is 8 stacking difficulty levels per survivor.

**Pacing rules drawn from these:**
- Something new should arrive in each of the first 5 runs, and at least every 2–3 runs for the first 20.
- New *kinds* (room types, mechanics, characters) arrive before new *numbers*.
- Gate advanced systems behind understanding: Hades shows Chaos after 6 attempts, when the player knows the core.
- A first win should *open* the game (Pact, endings, new acts), not close it.
- Let currency come from most rooms (Hades' blue-laurel doors) so a short failed run still buys something.

## 4. Narrative as a replay hook

- **Respond to the run.** Characters notice what you did: the weapon, the god, the boss that killed you, a rare event, a streak.
- **Short beats each run, long chains across runs.** One or two lines at home and a line or two in the run; arcs paid off over 10–40 runs.
- **Characters you return to.** NPC rooms in the run (Sisyphus, Eurydice, Patroclus) and gift-giving at home turn the cast into people the player wants to see again. Each NPC visit is also a mechanical choice.
- **Keep it out of the fight.** Hades talks before and after combat, at doors and at home, never mid-wave.

## 5. Meta anti-patterns

- **The power treadmill:** the main progress is +5% damage per run. Players feel the game, not themselves, got easier, and the first hours feel weak on purpose.
- **Locking variety behind grind:** a new weapon costs 20 runs of currency, so players never see breadth.
- **Currency soup:** six currencies with overlapping uses. Hades has many, but each has one clear job and its own door icon.
- **A meta that doesn't touch the run:** the hub's upgrades never change what happens in a run, so the hub feels like a menu.
- **Unlocks that add more of the same:** "+3 new common items" that play like the old ones.
- **Spoiling the surprise:** a shop catalog at home that lists every room kind and event before the player meets it in a run.

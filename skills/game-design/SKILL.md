---
name: game-design
description: Use before inventing, pitching, judging, prototyping or fixing any game idea, mechanic, enemy, upgrade, level, tutorial or core loop. Distilled from every video of Game Maker's Toolkit (237) and Indie Game Clinic (158). It gives the laws, the named tests, the idea-generation methods, the pitch format and the prototype/playtest process, plus ten deep reference chapters.
---

# Game design: the operating manual

This skill is built from structured notes on all 395 regular videos of **Game Maker's Toolkit** (Mark Brown) and **Indie Game Clinic** (Joe Baxter-Webb). The ten chapters in `references/` hold the depth: principles with reasons and examples, named techniques, pitfalls and sources. This file is the part you run every time.

**Use it like this:**
1. Before generating ideas, read §1 (the laws) and §2 (where ideas come from).
2. Before showing any idea to anyone, run it through **§3, the gates**. Write the results into the pitch.
3. Pitch in **§4's format**.
4. Before building, plan the prototype with **§5**. After a playtest, read the feedback with **§6**.
5. For any specific question (an enemy, an upgrade, a tutorial, a boss, difficulty), open the matching chapter (§8) and use its "Questions to ask of any design" checklist.

---

## 1. The laws (the 30 things both channels keep proving)

### Finding the game
1. **Mechanics make the experience; the setting doesn't.** Pick the feeling first, then choose mechanics that produce it (MDA). A theme cannot rescue a dull verb, and a pile of features cannot add up to a feeling.
2. **Your brain is a bad game simulator. Build to find out.** Ideas rarely arrive finished. Prototype, find the single most interesting interaction, strip everything else and rebuild around it ("follow the fun": Ape Out's grab-and-throw, Into the Breach's shown enemy intent).
3. **Fresh comes from narrowing, not widening.** The best hooks are:
   - a constraint that becomes the verb (one jump, five finger-shots, a rule banned each loop);
   - a removed genre default (Snake Pass has no jump);
   - one clever addition to a known form;
   - the "law of opposites": find the genre's most annoying chore and design it out.

   About 80% proven foundation and 20% new is the usual mix.
4. **Combine genres only to solve named problems.** Spelunky paired platformer and roguelike because each fixed the other's flaw. "Chess boxing" is the warning: two good things can be worse together. Every part must need the other.
5. **One cohesive fantasy, with every system pointing at it.** Doom 2016 heals you for close-range kills because the fantasy is the aggressive demon slayer. Theme and mechanic should be one thing. The theme also sets expectations: a fireball-wizard theme promises fireballs.
6. **Be specific enough to fail the swap test.** If the description could fit another game ("dude with a sword", "top-down action roguelite with upgrades"), it isn't an idea yet.
7. **Pillars are feelings, used as filters.** Set two or three experience pillars, plus "never" rules (Romero's Doom rules, The Witcher 3's "no filler quests"). Every feature is accepted or cut against them.

### Depth
8. **A mechanic is deep only if the player can't ignore it.** The signature mechanic must be involved in nearly every situation, and be the *only* answer to some of them (the Nova 111 lesson). If a layer can be skipped, it's decoration.
9. **One tool, many jobs.** Give one verb several uses:
   - Downwell's gunboots are jump, attack and reload at once.
   - Mario Odyssey's hat is move, attack and possession.
   - The Leviathan Axe is melee, throw, freeze and puzzle key.

   Get depth from one button through press, hold, release, double-press and combination with movement. Tie reload, heal and currency to the main verb instead of adding buttons. Avoid "orphaned verbs" that do one thing in one place.
10. **Depth comes from combining few pieces.** Few nouns with many verbs beats many nouns. A small kit whose parts interact, where timing and position matter, beats a pile of unlocks (Vanquish, Ico's design by subtraction).
11. **Incentives decide how people play.**
    - **Players optimise the fun out of a game:** given a safe, boring, repeatable strategy, they will take it.
    - **Build the behaviour you want into the loop:**
      - Doom glory kills drop health.
      - Bloodborne's rally returns health to players who hit back.
      - Diablo 3 replaced potion spam with health orbs.
      - Hyper Light Drifter recharges ammo through melee.
      - Physical pickups, collected at risk, beat auto-vacuumed ones.
    - **Kill a dominant strategy at its incentive,** not with a small nerf.
12. **Every option has a cost and a counter.** Balance by **exaggerating each strength and attaching a real drawback**, not by shaving strengths down. No enemy should die to only one move, and nothing should be safe to spam.
13. **Meaningful decisions are partially predictable, with competing goals.** Outcomes are neither unknowable nor inevitable (Tynan Sylvester). State the central decision as a **"but" sentence** ("I want X, but Y"). If there's no "but", there's no decision. No decisions is better than fake decisions.
14. **Chains, not just loops.** A resource matters only if the player can see what it feeds. Collecting sticks isn't fun; building the thing is.

### Combat, enemies and bosses
15. **Every enemy has one job and demands a different answer.** In Doom, hitscan means take cover, a slow projectile means strafe, melee means back off. Differ in kind, not in health. Introduce enemies one at a time, then combine them. The first enemy the player meets shouldn't be fodder. Bosses should attack the game's core verb or change its rules; a bigger copy of a normal enemy isn't a boss.
16. **Readable, predictable, fair.**
    - Every attack has a clear wind-up, hit and recovery.
    - Enemy AI is simple enough to read: players enjoy predicting enemies, and "smart" isn't fun.
    - One colour and shape is reserved for danger (Voidigo).
    - Telegraphs sit on the body, not on the floor.
    - Every hit the player takes is traceable to their own mistake.

### Roguelikes and builds
17. **Roguelike appeal is build variety: a different character each run.** Random levels alone give you an action game. Prototype **two extreme builds** (aggro and control) in a fixed, handmade level before any procedural generation.
18. **Upgrades change rules or add toys, never only numbers.**
    - Good examples: a fire-trail dash, shots that bounce, mold that becomes good with the right helper.
    - Bad: "+10% damage", and upgrades "you'll all get eventually".
    - Items should hint at their partners, and synergies should change what an item *means* in context.
19. **A broken build is fun only while it's unreliable.** Counter the strategy players converge on with content (Slay the Spire's anti-cheap-card bosses, Balatro's boss blinds), random availability, and a pool that grows and dilutes with unlocks.
20. **Meta progression unlocks variety, not power.** Persistent power needs a counter-force (Mooncrash's rising hazards, Spelunky's ghost).
21. **Randomness the player can plan around.**
    - **Input randomness** (shown before the decision) creates planning. **Output randomness** creates frustration unless it's in the player's favour.
    - **Give tools to bend luck:** rerolls, peeks, shuffles.
    - **For generation,** use authored chunks plus rules and guarantee a path.

### Difficulty and failure
22. **Challenge and difficulty are different things.** Challenge is *which* skill the game tests; difficulty is *how much*. Choose the challenge first.
    - **Fair hardness:** deaths are the player's fault, repeats are cheap, and stuck players have escape hatches.
    - **Mario's three pipes:** one average path, optional harder content, and costly assists the player can move between mid-play.
    - **Shape:** raise difficulty with damage and new combinations, not health sponges. A bumpy ramp beats a smooth one.
    - **Pressure:** it should arrive as escalation or a missed opportunity, not an instant fail state.
    - **Start easy and give the player something to lose,** then threaten it.

### Teaching, feel and readability
23. **Teach by doing.** Introduce safely, develop, twist, conclude (Nintendo's four-step stage design, kishōtenketsu): isolate a mechanic, combine it, then test it under pressure.
    - **Pacing:** one concept per room or level.
    - **Telling isn't teaching:** a mechanic the player is told about once and can skip is forgotten.
    - **Onboarding sells the fantasy and the fun first,** then teaches only the verbs needed for it.
    - **The first 30 seconds should be easy wins.**
24. **Toys before challenges; feel before content.** The core interaction must feel good on its own before any levels, weapons or story are added:
    - hit-stop;
    - sound layered on every impact;
    - enemy flinch;
    - anticipation, contact and recovery poses;
    - control forgiveness: coyote time, input buffering, two gravities, instant interrupts.

    "Give me some juice" is the most common feedback on indie action games.
25. **Readability decides whether decisions exist.** Showing information is part of mechanic design: Into the Breach cut every idea it couldn't show. If a mechanic can't be made readable, simplify the mechanic, don't patch the UI.
    - **The squint test:** squint at a screenshot and check the important things still stand out.
    - **About 7 distinct things per screen.**
    - **Show upgrade effects in the world.**
    - **Never rely on colour alone.**
    - **Feedback in the world:** flinches, flashes and sounds beat UI bars.

### Process
26. **Prototype only the unknown, to answer one written question.**
    - **Park the genre staples you know work:** combat basics, menus, shops.
    - **Test desirability (do players want it?) before viability (can we afford it?) and feasibility (can we build it?).**
    - **The order:** ugly prototype, then vertical slice at final quality, then production. Never put content on an unproven core.
27. **Playtest by watching, silently.**
    - **Don't explain anything to the tester.**
    - **Record problems, not their proposed fixes.** Feedback is symptoms.
    - **"Too hard" often means a broken control or a confusing rule** (Derek Yu: fix the broken racket strings, don't lower the net).
    - **Look for patterns across testers, not one opinion.**
    - **Test with your target audience.**
    - **The "wrong" way being more fun is design data.**
28. **Tune by doubling or halving, not by nudging.** Make content data-driven and small (one class per perk with event hooks, Mark Brown's Word Play), so 150 items are cheap to balance. Tune by ratio to one anchor value.
29. **Scope is focus, not size.** Excel at one or two things (Sylvester's value curve; Noita). Cut darlings. Solo developers are judged against teams, so pick a scope you can do excellently.
30. **Know the genre's fans and why the reference games' features exist.** Copying the form without the reason is cargo-cult design. Play widely, and compare 10 games in the genre.

---

## 2. Where ideas come from (methods that beat "think of something")

- **Subtract a default.** Take away the genre's core verb (jumping, shooting) and design with what's left (Snake Pass, Captain Toad).
- **Make the constraint the verb.** Limit a resource, a count or a rule until the limit becomes the decision (jam games: one tower, five finger-shots, ten instruction slots).
- **Use the law of opposites.** List the genre's most annoying chores and design one out (IGC, Chris Zukowski).
- **Swap the metaphor.** A camera instead of a gun (Pokémon Snap); a vocabulary instead of a deck (Word Play).
- **Combine to fix.** Pick two forms where each one's weakness is the other's strength (Spelunky).
- **Puzzle matrix (GMTK Developing).** Grid your mechanics against each other and fill each cell with an interaction.
- **Role reversal.** Play the other side: the boss, the tower, the level.
- **SCAMPER:** Substitute, Combine, Adapt, Modify, Put to other use, Eliminate, Reverse.
- **Steal from outside games:** chores, sports, jobs, crafts, physical toys.
- **Make the player's body or the physics the danger,** not only enemies (GMTK on Snake Pass).
- **One clever addition to a known form.** A glide on a timed jump, friendly fire on towers, a laser that destroys props (GMTK jam showcases).
- **Follow the fun.** Build something rough, watch what's most interesting, and rebuild around only that.

**Then generate many and cut hard.** Sylvester keeps an "idea reservoir". A good idea solves several problems at once.

---

## 3. The gates: run every idea through all of them before showing it

Write each gate's result into the pitch. An idea that fails a gate is either fixed or dropped, and the pitch says which.

1. **One-sentence game.** Write the goal plus the 2-4 actions in one sentence. If you can't, it's a setting, not a game.
2. **Swap test.** Hide the name. Could this description be another game's? If yes, it's generic.
3. **Verb and question.** What do the hands do most? What does the player decide every 2-5 seconds? Write it as a "but" sentence.
4. **Lazy-player test.** For every move, resource and enemy, ask "what if I ignore it?" and "what will I spam?" If ignoring costs nothing, it's fake. If one move answers everything, the rest is decoration.
   - **Forcing functions:**
     - resources that only come from the verb;
     - lost health won back by hitting;
     - enemies that punish distance or waiting;
     - the verb doubling as movement;
     - pressure that escalates, not a countdown bolted on.
5. **Can't-ignore test.** Is the signature mechanic involved in nearly every situation, and the only answer to some?
6. **Chess-boxing test.** If it combines two things, does each fix a named problem in the other, or do they just sit side by side?
7. **Cost-and-counter test.** Does every option have a real drawback and a counter? Which strategy will players converge on, and what content will break it?
8. **Readability test.** Can the decisive information be seen in the world at a glance? Picture the busiest screen and run the squint test. If it can't be shown, simplify the mechanic.
9. **Teaching test.** Can the first 30 seconds be wins that teach the core verb with no text?
10. **Freshness check.** Search the web for the idea. Name the 3 closest games and what's different *in the hands*. If the only difference is theme, it isn't fresh.
11. **Feel check.** Will the core action feel good with no content around it? What's its juice: hit, sound, flinch, motion?
12. **Desirability/viability/feasibility.** Do players want it? Can we afford it, in art, animation, AI and content? Can we build it?
13. **Fun-in-the-hands check.** Is this a real-time action game that feels good every second? Planning puzzles, bolted-on timers and stat meters are where action ideas usually fail.

---

## 4. The pitch format

1. **One line** (the one-sentence game).
2. **The fantasy and the 2-3 feeling pillars.**
3. **The verb and the "but" sentence.**
4. **The forcing function,** and the lazy-player result: "If you just dash, X."
5. **Ten seconds of play,** described as moments.
6. **A room, and a run.** How variety arises: the two extreme builds, and what changes between runs.
7. **Enemies:** 3-5, each with its job and the answer it demands.
8. **The 3 closest games,** and what's different in the hands.
9. **The objections** (dominant strategy, readability, cost, why it might not be fun), with their answers.
10. **The first prototype:** its one question, its smallest form, and what we'll watch for.

---

## 5. Planning a prototype

- **Write the question first,** e.g. "Is perfect-dodging to learn enemy moves fun for 3 minutes?" One question per prototype.
- **Build only the unknown.** Reuse every proven piece. Ugly is fine, but the core action needs basic feel (impact, sound, flinch), or the test lies.
- **Use one handmade room, not a generator.** For a roguelite, include two extreme builds.
- **Decide success and kill criteria in advance.** What would we see if it works? What would make us drop it?
- **Keep text minimal.** If the idea needs a wall of rules to start, that's a readability or clarity failure, not a tutorial problem.

## 6. Reading feedback

- **Watch first.** Where did they stall, look confused, or stop doing the intended thing?
- **Translate opinions into symptoms:**
  - "Too hard" may be a broken control, an unreadable attack, or unclear rules.
  - "Boring" may be a dominant strategy, no decision, or no feedback.
  - "Confusing" may be too many concepts at once, or no in-world feedback.
- **Ignore proposed fixes;** keep the problems.
- **Count across players.** One person is an anecdote.
- **When players find the "wrong" way more fun,** consider building around it.
- **Change one thing at a time.** Big changes (double or halve) find the space faster than nudges.

## 7. Library: mechanics that worked, and why

| Game | Mechanic | Why it works |
|---|---|---|
| Doom 2016 / Eternal | Glory kills for health, chainsaw for ammo, flame belch for armour; weak points; a few distinct enemies (the "4 Ps": priority, preference, preservation, position) | Resources come from aggression; each enemy asks a different question |
| Bloodborne | Rally: regain lost health by hitting back quickly | Retreat is the wrong answer |
| Diablo 3 | Health orbs dropped by enemies replaced potion spam | Fixed a dominant strategy at its incentive |
| Downwell | Gunboots: shooting down slows the fall; landing reloads | One button does three jobs |
| Rollerdrome | Tricks refill ammo; perfect dodge plus slow-mo | Two verbs linked by a resource; enemy attacks become an asset |
| Neon White | Each card is a gun or a movement ability | Every shot is a movement decision |
| Hyper Light Drifter | Melee recharges gun ammo | Forces closing in |
| Into the Breach | Every enemy attack shown before it happens; pushing is the main tool | Perfect information plus repositioning |
| Slay the Spire | Synergies; bosses that punish common decks; card removal | Builds are engines, counters keep them honest |
| Balatro | Jokers break rules; boss blinds invalidate builds | Rule-breaking upgrades on a familiar base |
| Spelunky | Authored chunks plus rules; risk/reward objects (shop, idol, ghost) | Emergence from simple overlapping rules |
| Vampire Survivors | Orthogonal weapons; physical gems on the floor | Movement becomes a judgment; low floor |
| Voidigo | Two weapon slots; room-bound ammo; one reserved danger colour | Trade-off builds; readability under chaos |
| Celeste | Coyote time, input buffering, short acceleration; explained Assist Mode | Forgiving input, strict challenge |
| Mario (3D World, Odyssey) | One concept per level, four-step structure; one hat for every job | Teaches with no text; cohesion |
| Hades | Few moves; boons change what moves do; story moves on at death | Upgrades change play; failure is progress |
| Sekiro | Posture: break the guard, deflect to build it | Defence is offence |
| Mullet Madjack / Sifu | A clock reset by kills / ageing on death | (Use with care: playtesters often call a bolted-on clock annoying) |

## 8. The chapters (open the one you need)

All are in `references/`. Each has a summary, principles with sources, named techniques, pitfalls, an action-roguelite section, where sources disagree, a question checklist and sources. They are long (14-17k words each): read the summary and the section you need, or grep for a game or term.

`references/video-notes/` holds the raw per-video notes (b01-b11 are GMTK and b12-b26 are IGC, one section per video with its tags, principles, examples and link), plus `00-cross-cutting-themes.md`. Grep them when you need what a specific video said.

| Chapter | Open when |
|---|---|
| `01-ideas-originality.md` | Generating or judging ideas, hooks, pillars, theme fit, genre remixing |
| `02-core-loop-mechanics.md` | Designing verbs, loops, decisions, resources; fixing dominant strategies |
| `03-combat-enemies-bosses.md` | Combat systems, enemy rosters, telegraphs, encounters, bosses |
| `04-roguelike-progression.md` | Run structure, builds, upgrades, synergy, offers, meta progression, randomness, death |
| `05-difficulty-accessibility.md` | Difficulty curves, fairness, assists, failure, accessibility |
| `06-level-design-teaching.md` | Onboarding, tutorials, kishōtenketsu, rooms and levels, pacing, camera |
| `07-feel-feedback-readability.md` | Juice, controls, hit feedback, visual hierarchy, HUD and UI, information design |
| `08-story-theme-psychology.md` | Theme as mechanic, story in a roguelite, motivation, rewards, player behaviour |
| `09-prototyping-playtesting-process.md` | Planning prototypes, running playtests, iterating, tuning, scope |
| `10-indie-mistakes-business.md` | Checking a plan against the common indie traps; hooks, store pages, demos |

For any dialogue, barks, character voice, intro or item text, or a reactive-line system, use the separate `game-writing` skill (`../game-writing/SKILL.md`).

For Hades-like upgrades, givers, offers, rarity, run and room structure, difficulty against the power curve, and meta hooks with exact reference-game data, use the separate `roguelike-design` skill (`../roguelike-design/SKILL.md`).

For environments, props, set dressing, lighting, VFX look, cinematics and intros, visual bugs like flicker, or judging a screenshot, use the separate `game-visual-polish` skill (`../game-visual-polish/SKILL.md`).

For any sound effect, music, mix, UI sound, dialogue babble or audio complaint, use the separate `game-audio` skill (`../game-audio/SKILL.md`).

For building or tuning enemies, telegraphs, encounters, waves, the player's combat verbs, difficulty curves, combat playtest data or bosses (with Hades' exact encounter and enemy numbers), use the separate `action-combat-design` skill (`../action-combat-design/SKILL.md`).

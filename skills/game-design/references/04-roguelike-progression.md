# Roguelikes, builds, upgrades and randomness

## Summary: the core truths

1. **A roguelike's appeal is the build, not the random map.** Each run the player assembles a different character, then pilots it against the challenge. If the character never changes ("monkey no change"), you have made an action game with random levels. Design builds first; procedural generation solves a content problem, not a design problem.
2. **An upgrade must change how you play, not just how big the numbers are.** "+10% damage" is a choice but not an interesting one. The best upgrades change a rule, add a new behaviour, or hang off the few verbs the player already uses. Upgrades you will get eventually, in any order, are not choices.
3. **Synergy is the engine of depth,** and randomness plus permadeath are what keep synergy from becoming one solved strategy. Items should hint at their partners, combos should need setup, and declining or removing things should be a real decision.
4. **Players will optimise the fun out of a game.** If a safe, boring strategy (kite and shoot, dash past everything, ignore the resources) wins, they will use it every run. Make the fun play the best play: put rewards in danger, link resources to the verbs you want, and counter-design against what testers converge on.
5. **Prefer input randomness to output randomness.** Randomise what the player responds to (offers, layouts, enemy sets), not whether their committed action works. Shape randomness with bags, decks, weights, pity timers and guaranteed contents, and give the player tools to bend it.
6. **Meta progression should add variety, knowledge and options, not raw power.** Permanent power inverts the difficulty curve and blurs "did I get better, or did the game get easier?" Unlock items into the pool (which also dilutes old dominant picks), unlock characters that play differently, and make the game winnable with zero upgrades.
7. **Death is a tool for tension, and the player needs something to lose.** Make death legible and self-attributable, give it ceremony, keep runs short enough that losing is cheap, and avoid runs that are lost but not over.
8. **Economies are flows.** Map taps, inventories, converters, drains and traders; hunt for free positive loops; make the core activity the best earner; use few currencies with many uses.

---

## 1. What a roguelike is actually for

**Treat "roguelike" as a mode layered on a proven moment-to-moment game.** Joe Baxter-Webb's pyramid: the base is the 30-second activity (the genre: character, camera, controls); the middle is progression and structure (the mode: roguelike, deckbuilder, Metroidvania); the top is theme and mood. If the base isn't fun, nothing above rescues it. Don't build a level generator until the game is fun to play once, and don't produce content until the base has proven compelling more than once. (IGC: "Game Genres - a Design Perspective")

**The core of the genre is engine building: a different build every run, then tested.** A run compresses RPG progression into 10-90 minutes, so players can try wizard, then rogue, then fighter, which a 150-hour RPG can't offer (long RPGs either let you do everything, so you become a Swiss Army knife, or lock you out of choices). Ape Out is the counter-example: levels change, the ape doesn't, so it is not really a roguelike. Don't market a game as a roguelike for random levels alone; you attract players who come for builds and then find none. (IGC: "Making a ROGUELIKE? Watch This First...")

**"Roguelike" really means a large body of objects the player learns and combines.** Joe's own Spelunky-like realised the itch isn't randomness for replay; it is a deep pool of items, relics, mobs and cards with interactions. A deckbuilder without interesting card interactions fails the same way. Random set pieces still need to be learnable so the player can master and combine them over time. (IGC: "9 Months of Dev… Pivot or Perish?")

**Take the spirit of a genre, not its ingredient list.** "Roguelike" got reduced to permadeath plus procedural generation, much as Souls clones copy flasks, bonfires and rolling. Spelunky kept what its author valued (variety from random levels, meaningful death), mixed it with a platformer, and dropped grids, turns and ASCII. Reduce an inspiration to why each feature exists and what experience it creates. (GMTK: "Do We Need a Soulslike Genre?")

**Start a mashup from what you dislike in each parent genre.** Derek Yu liked platformer action but disliked replaying fixed levels, and liked roguelike variety but disliked memorising obscure commands. Each genre cured the other's flaw. Problem-based design gives the combination a reason to exist; "I like A and B" does not. (IGC: "Derek Yu - Spelunky"; GMTK: "How To Combine Video Game Genres")

**Pick blend partners whose strengths cancel each other's weaknesses, and avoid mixes where one genre's strength is lost.** Chasm's procedural generation undercut the handcrafted map a Metroidvania needs. Look for shared glue (simple controls, randomness, long runs, thinking ahead). When fusing, design the connections: Joe found that items carried and thrown across rooms are what made room-drafting matter in a platformer. Mixing two good things is not enough; they have to need each other. (GMTK: "How To Combine Video Game Genres"; IGC: "I Put Scary Fungus in My Game...")

**Keep the genre's appeal and put your novelty where it matters.** In a roguelike deckbuilder the appeal is the link between long-term building (limited by randomness) and turn-by-turn piloting. Arcane Path dropped discards, so new cards were rarely drawn and every pick felt irrelevant. Change one big thing, then test: do options still play meaningfully differently? (IGC: "What Makes a Good Roguelike Deckbuilder?")

### Technique: the two-extremes prototype
Build two opposite archetypes first (wizard vs thief, aggro vs control) in one fixed, handmade test level. Aggro goes fully offensive fast; control is tanky and builds to a big payoff. The extremes define the design space; items and skills should add up to recognisable archetypes between them. Hearthstone was reportedly prototyped for a long time with only two classes. Add generation, more classes and mixing later. (IGC: "Making a ROGUELIKE? Watch This First...")

### Technique: build in layers
Mark Brown's Word Play order: (1) a really juicy core action working on every input; (2) the roguelike loop (rounds, shop, perks) end to end; (3) content, perks all day; (4) QA and balance. Reaching a playable end-to-end loop is the milestone that matters. Every perk he added improved the game and taught him what made it fun. (GMTK: "How I Made Word Play"; GMTK: "Sorry I stopped posting, but I made another game")

### Pitfalls
- **Generator first.** Spending months on procedural levels before the core is fun. Fix: test the unknown (the builds, the verb) in a static level. (IGC: "Making a ROGUELIKE? Watch This First...")
- **Random levels around a trivial verb.** Fix: what players love in roguelikes is usually build variety, not random layouts. (IGC: "Game Genres - a Design Perspective")
- **Story the audience doesn't want.** Run-based action players often don't want dialogue interrupting play; Hades works because its writing is strong. Story that flushes the build from short-term memory hurts. Make events serve the systems first (Slay the Spire's events are gambling/healing/deck-change functions with a story wrapper). (IGC: "9 Months of Dev… Pivot or Perish?"; IGC: "Don't Let a Bad Story Hurt a Good Game")

---

## 2. Run structure, loops and pacing

**Analyse the game as nested loops and check that each small loop visibly feeds a larger one.** List each repeating activity, how long a cycle takes and what it feeds (Elden Ring: fight, clear-and-collect, level up, boss/area). Underneath polished its smallest loop (enter cave, kill, loot) but the quest, selling and upgrade loops were distant and random, so the whole game became "run forward and hope". Killing and looting must turn into upgrades, purchases or progress quickly. (IGC: "Procedural Generation, Dwarves and Immersive Simulation in 'Underneath'")

**Think in chains, not just loops.** A bare loop (kill, coin, upgrade) only says the game repeats. Ask what each step is for. Combo chains raise stakes with each correct step. Value chains give collecting meaning: picking up sticks isn't fun, building what the sticks go into is. A visible destination (Fallout 4's copper wiring needed for lights) changes how the player judges every pickup. Hidden chains reward discovery; in run-based games repetition makes players stumble on triggers by accident, so make the first link easy to hit. (IGC: "Gameplay Loops Are Out, Chains Are In")

**Keep runs short enough that losing is cheap and retrying is tempting.** Joe targets 5-15 minute runs so a session fits several. Neon White's 20-30 second levels never make a retry a chore. Bad North's campaign was too long for one run: one bad island could doom a three-hour run. (IGC: "How I'm Designing Accessible Progression in My Game"; GMTK: "How Neon White Lets You Speedrun Speedrunning"; IGC: "Bad North")

**Build downtime into the structure.** Subdivide runs into rooms or zones where pressure stops once cleared (Isaac rooms, Hades chambers). A game with constant pressure from start to finish, with shops inside the combat space, limits its audience to hardcore players and physically tires them. (IGC: "An Indie to Rival HADES?") Alternate intensity and activity: long stretches of max intensity exhaust (Doom made Mark quit), long calm stretches bore. (GMTK: "How to Keep Players Engaged (Without Being Evil)")

**Apply soft pressure so players don't scour every corner, and make it escalate rather than kill.** Spelunky's ghost (~2.5 minutes), FTL's chasing fleet, Don't Starve's hunger, Dead Cells' timed doors. Without pressure (Returnal, Deathloop) players wander cleared levels collecting stuff. Instant death from a timer is too harsh. (GMTK: "Wait, Didn't Arkane Already Make Deathloop?"; GMTK: "How Game Designers Protect Players From Themselves") The constraint works best when it changes what you do, not when it is a timer bolted on: the jam games that made the countdown the core verb (five finger-guns, a fuse you lay yourself) beat the ones where it only added pressure. (GMTK: "My Favourite Games From GMTK Game Jam 2026")

**Shape difficulty within a run as a spiky staircase, with the hump early.** Space Invaders gets harder, then eases at each new stage, giving tension and breath. Players tire after 30-40 minutes, so Yu put Spelunky's difficulty hump early and let late levels run on novelty. Challenge should be bumpy, not a smooth 1%-per-item ramp; Schell's hosts found a perfectly linear power curve less satisfying. (GMTK: "The 100 Games That Taught Me Game Design"; IGC: "Derek Yu - Spelunky"; IGC: "Jesse Schell - The Art of Game Design")

**Start easy, then climb.** Vampire Survivors gives you time to enjoy popping weak enemies so you come to value staying alive; if danger arrives too early, attention goes to survival and the player never gets attached. Give an easy win in the first 2-3 minutes. When a new area brings new enemies, open with a short easy level so learning gets its own space. (IGC: "How to Make the Best Bullet Heaven"; IGC: "an actual wizard plays Epic Wizardry...")

**Make the second level different.** If level one has a gimmick, players expect every level to be a new playset. A grind to unlock a second level that looks like the first gives no reason to continue. (IGC: "Live Game Crit: Night of the Werewolf...")

**Give the run a moment-to-moment micro-goal.** Joe's customers who want specific foods fixed "runs feel aimless", like Subnautica's pinned recipes. Clean Twin's category quests (remove 8 of 10 beer bottles) and high-placed XP gave 2-3 competing tasks to prioritise, cheaply. (IGC: "9 Months of Dev… Pivot or Perish?"; IGC: "Clean Twin")

**Layer timescales so each is meaningful:** permanent across the run (deck, build), temporary for one encounter (buffs), and per-moment piloting. Slay the Spire asks for planning per turn, per combat and per run. (IGC: "Delightful Scifi Deckbuilding"; GMTK: "How Synergies Make Slay the Spire Fun")

### Technique: pacing chart
Map each beat of a run to a pillar (combat, traversal, shop, choice, boss) and an intensity. Look for flat stretches, long max-intensity stretches, and any idea that outstays its welcome. Resident Evil 4 swaps battle, puzzle, scavenging, shop and boss before anything gets stale. (GMTK: "How to Keep Players Engaged"; GMTK: "The 100 Games That Taught Me Game Design")

### Technique: experiential timeline
Plot every piece of content on a Gantt-style chart of when it appears and fades over a player's progression, and track "how long since the player last saw something new" at each stage. New ideas then have a known slot and gaps are visible. (IGC: "How I'm Designing Accessible Progression in My Game")

### Pitfalls
- **The Monopoly problem.** Players don't mind losing; they mind taking a long time to lose. If losing two of five commanders dooms a Bad North run but the game won't end, the player is stuck in a soft-lose state. Fix: recovery mechanics (FTL, XCOM), fast resolution, or a concede button. (IGC: "Bad North")
- **Corpse runs in an open structure.** They drag players back to one spot and fight "go elsewhere" design. (GMTK: "The World Design of Hollow Knight: Silksong"; GMTK: "The World Design of Hollow Knight | Boss Keys")
- **A false countdown.** Blue Prince's visible day counter implies time pressure where there is no limit; roguelikes usually avoid pressuring with the number of failed runs. (GMTK: "Blue Prince: Can a random puzzle game actually work?")

---

## 3. Upgrades that matter: rules, verbs and toys

**Make upgrades new powers, not +x%.** A good skill makes you excited to unlock it and eager to use it, creating a loop: unlock, test, earn, repeat. Skills with two jobs (Metroid's ice beam is weapon and traversal) are best. A small tree of interesting upgrades beats a huge forest of filler. (GMTK: "Building Better Skill Trees")

**An upgrade that adds a toy beats a stat bump.** A triple-shot gun or a grapple changes what you do; Twisted Tower's upgrades didn't. (IGC: "Twisted Tower Demo First Impressions") Upgrades that change behaviour signal early that unlocks will matter: a dash that leaves a fire trail, poison mines dropped by dashing, summoned wards. (IGC: "'It Consumes': a Pitch-Black Arena Shooter") Everything Is Crab's evolutions change appearance and behaviour (a mammal path makes you "cute", so other animals fight for you), so the character feels different to pilot. (IGC: "I Went to a Crab Museum to Learn Game Marketing")

**Rare upgrades should change a rule.** Voidigo's best rares alter the boss-hunting beacon (it follows you, or gains a spinning blade) instead of adding percentages. (IGC: "Voidigo") NET.CRAWL's relic "when your data value becomes odd, drop a trace" makes picking up 1s attractive when you'd normally take the biggest number: a passive that changes how you use the basic resource. (IGC: "Should You Play the NET.CRAWL Demo?")

**Upgrades that change what an action can do beat upgrades that change its cost.** Avianos's blessings give diagonal movement, surprise attacks, new unit types, new resources. Cost reductions are the weakest kind. (IGC: "Strategy Game Design for Bird-Brains")

**Hang passives off the few verbs the player has.** Voidigo has few actions (jump on enemies, reload, melee, touch beacon) but many upgrades trigger from each, so a few verbs support many builds: small-magazine guns for reload triggers, melee plus laser-on-melee. Few actions, many things that happen when you use them. (IGC: "Voidigo") This is the strongest single pattern in the bundle for an action roguelite: it makes every upgrade a reason to use a verb differently.

**The upgrade must change how the game feels to pilot.** If turn decisions reduce to one binary (hit or stand in roguelike blackjack), deck composition can't create enough richness, however many cards you add. (IGC: "Is 'Roguelike Blackjack' a Cursed Design Concept?") Upgrades that are only "+1 to this" don't change the feel and are a bad mutation. (IGC: "What Makes a Good Roguelike Deckbuilder?")

**If upgrades arrive eventually, in any order, they are not a choice.** Without a build-defining decision the player isn't invested. (IGC: "Twisted Tower Demo First Impressions") Don't let the player unlock everything in normal play; scarcity forces specialisation and gives choices consequences (Assassin's Creed Origins: specialising in hunter and seer made him weak in melee and forced different approaches). (GMTK: "Building Better Skill Trees")

**Give unlocks drawbacks so they act as modes or styles, not just easier play.** Cult of the Lamb's fleeces and FTL's ships trade something for something. Wonder's badges: one at a time, some make the game easier, some harder. (IGC: "Dungeon Crawling, Auto-Battling, and Game Design Minimalism in 'Inventory Quest'"; GMTK: "Super Mario's Invisible Difficulty Settings")

**Make upgrades require coordination, not silver bullets.** Bad North's archer volleys work best on an enemy pinned by pikemen; bombs and warhammers hurt your own units. Friendly fire and setup requirements turn items into toys to learn. (IGC: "Bad North")

**Seed "bad" things that become good under the right passive.** In Let You Cook, mold is a penalty until a helper pays +5 per moldy ingredient and a customer floods the table with mold. Players learn a rule, then get a build that breaks it: the moments they screenshot. (IGC: "Omelet You Cook") Joe's version: add a problem (a monster, a lock), then immediately design a relic that bends the rules to answer it; add relics that reward drafting peril rooms (a cursed coin per red room) so danger is wanted. (IGC: "I Put Scary Fungus in My Game...")

**Perks that grow, or that demand specific outcomes, create plans and tension.** Word Play's core action ("find the longest word") went stale until perks asked for exactly four tiles, exactly seven, or avoiding a letter; then the game "starts getting really good". Perks that grow each time you use a related thing build a plan. Delayed-growth items (diamond tiles gain value each turn unused) create save-or-spend tension. (GMTK: "Let's Play Word Play!") Avianos ties upgrades to use (favour earned each time you pray to the same god), pulling players toward specialising without a separate meta system. (IGC: "Strategy Game Design for Bird-Brains")

**Visible, theatrical payoffs.** Upgrades that clearly show what they do (a big laser) are the most satisfying; opaque ones are forgotten. (IGC: "Ball x Pit") Card effects need loud feedback when they trigger. (IGC: "Is 'Roguelike Blackjack' a Cursed Design Concept?") Balatro gives the payoff theatre: numbers ticking up, each card stepping forward, the multiplier catching fire. (GMTK: "Balatro's 'Cursed' Design Problem") An item's look must not lie: a sword-shaped ranged gun repeatedly frustrated players building melee. (IGC: "Voidigo")

**Dual-purpose everything.** Downwell's jump button fires gun boots in the air; the boots kill, break blocks, slow your fall and steer. Stomping reloads and builds combo; landing reloads and ends it. Gems are shop currency, unlock currency and (collected quickly) a power state. Pickups combine effects (a new gun also boosts ammo or health), so every pickup is a decision. For each element, ask what second and third job it can do. (GMTK: "Downwell's Dual Purpose Design") Neon White's cards are a weapon or, discarded, a movement move: one resource, two verbs. (GMTK: "How Neon White Lets You Speedrun Speedrunning")

**Make the core decision survive into every part of the run.** A boss that removes the core mechanic (Epic Wizardry's weapons stop cycling) loses agency. Inventory Quest's player is the inventory manager, so bosses should attack the inventory (slime that spreads, items knocked out, eggs filling slots). (IGC: "an actual wizard plays Epic Wizardry..."; IGC: "Dungeon Crawling... 'Inventory Quest'")

### Technique: the verb web
List every noun in the game and draw the verbs that link them. A verb that applies to many nouns (push, jump onto, cut) gives a tight design with less content. (IGC: "Bloodthief: First Impressions") Count verbs in the head as well as on the controller: perceiving, judging, deciding where to stand and what to risk. (IGC: "an actual wizard plays Epic Wizardry...")

### Technique: the kit of toys
Build small toys with simple rules that overlap; N systems give roughly N² interactions. Spelunky's tribesman picks up a boomerang from a shop, leaves without paying, and the shopkeepers go berserk. (IGC: "Derek Yu - Spelunky") General tools beat key-and-lock tools: Mosa Lina's random tools (tentacle, gravity box) aren't tied to specific locks, so players invent solutions; Deathloop and Dishonored hand out abilities as keys to specific doors, which removes creativity. (GMTK: "A puzzle game where your tools are completely random")

### Technique: architecture for 150 perks
Give each perk its own tiny script inheriting from one base class with default do-nothing hooks (on hit, on kill, on dash, on reload, on room clear, on reroll, on take damage...). The game loops over owned perks in list order and calls the hook, so trigger order is the player's list order (essential for order-dependent scoring). Return a sentinel ("nothing happened") so the loop knows whether to play the ping animation and sound. Keep icon, text, rarity and tuning numbers editable as data. The same pattern works for enemies and guns. Mark's first version used hard-coded "if has perk X and Y" checks, which became spaghetti with undefined order. (GMTK: "How I Coded the Perks in my Roguelike")

### Pitfalls
- **Stat-bump level-ups.** "A choice, not necessarily an interesting choice." Fix: each option must add a behaviour or rule. (IGC: "This Game Needs FloorChicken")
- **Gating basic moves the player expects at start** (Horizon's ledge grab). (GMTK: "Building Better Skill Trees")
- **Early abilities that look and feel alike.** The player feels no choice. Fix: make the first options differ in feel and give a way to be clever early. (IGC: "PhD Designer Reviews Your Games: Skeleton Special")
- **One-use features.** Every new tool should be reused in several different ways. (IGC: "PhD Designer Reviews Your Games")

---

## 4. Synergy and build variety

**A synergy is two elements that together beat the sum of their parts.** It makes the player feel powerful and smart and sneakily adds depth. Ten cards that combine give around 100 strategies at half the learning cost of 20 cards that work alone: "lenticular design", simple on the surface, deep for experts. (GMTK: "How Synergies Make Slay the Spire Fun")

**Make items hint at their partners.** Body Slam (damage equals block) immediately suggests block cards; Heavy Blade scales with strength and invites strength cards. The item text should plant the idea of a build. (GMTK: "How Synergies Make Slay the Spire Fun")

**The player should feel they found the combo.** The designers planned it, but discovery gives the "outsmarted the developer" feeling. (GMTK: "How Synergies Make Slay the Spire Fun") Ball x Pit's fusion screen shows a black silhouette of the result so players want to see it; even generic fusions get custom art as a treat. (IGC: "Ball x Pit")

**Combos should need setup.** One that assembles too easily is less fun. Require planning at three scales: per turn, per combat, per run. (GMTK: "How Synergies Make Slay the Spire Fun")

**Make declining and removing real choices.** In Slay the Spire, skipping or deleting cards matters as much as adding, because a lean deck feeds synergies. The core tension of deckbuilding is synergy versus bloat: more cards, more options, lower odds of drawing your combo. (GMTK: "How Synergies Make Slay the Spire Fun"; IGC: "The Evolution of Deckbuilder Games") Let You Cook's feed-trash-to-the-dog (free once per shop, more costly after) nudges players to trim a little each round. (IGC: "Omelet You Cook")

**Make combos save slots.** Fusing two balls in Ball x Pit frees a slot, so builds feel like engines. (IGC: "Ball x Pit") Limited slots force trade-offs: Hollow Knight's charms, Voidigo's two weapon slots with no weapon upgrading and ammo that stays in the room where you found it, forcing you to drop a favourite or pistol-whip when empty. (GMTK: "The World Design of Hollow Knight | Boss Keys"; IGC: "Voidigo")

**Synergy plus randomness is stable; synergy without resets is not.** Slay the Spire's combos feel game-breaking, but because you can never guarantee the cards, they can stay in. Permadeath keeps one broken build from becoming the permanent optimum. A fixed game would have to patch them. (GMTK: "The 100 Games That Taught Me Game Design"; GMTK: "How Synergies Make Slay the Spire Fun")

**Build from what appears early.** You can't pick the perfect combo from a list; you adapt to the pool. Each run carries the hope of a perfect synergy. (GMTK: "How Synergies Make Slay the Spire Fun"; IGC: "Omelet You Cook")

**Scoring from spatial relationships turns placement into a puzzle.** Let You Cook scores by what touches what (pepper +3 per adjacent meat, broccoli loses points near meat). Become the Moon and Forge the Fates use position (leftmost copies enemy stats; runes that shield while sitting on the grid). (IGC: "Omelet You Cook"; IGC: "Is This The Best Single Player Autobattler Yet?"; IGC: "'Decks & Tiles & Tactics, Oh My!'")

**Characters should break a rule, not raise a stat.** Ball x Pit's characters pierce, have no baby balls, use a paddle-shield, fire twin balls, play turn-based or auto-play. Voidigo gives each character a deliberately awkward way to play (one splits the thing that takes damage from the thing that aims). Slay the Spire's characters differ in rules, not stats. (IGC: "Ball x Pit"; IGC: "Voidigo"; IGC: "What Makes a Good Roguelike Deckbuilder?") A defined set of characters can also break comfortable playstyles: Prey: Mooncrash splits capability across characters so some styles become impossible. (GMTK: "Wait, Didn't Arkane Already Make Deathloop?")

**Offer both reliable and gamble archetypes.** Chance-based builds are a taste. (IGC: "Into the Grid")

### Test: does each run have an identity?
For a roguelike deckbuilder, the check is whether runs feel like different identities (a paladin-and-knights run vs a spiders-and-rats town), not whether the cards work. Big swingy relics change how the game feels. (IGC: "Doc's Recommendations December 2025")

### Test: the silly-play test
Let a tester do something odd (turn a strength character into an intelligence one; build a zoo with no animals). If the system survives, it is flexible and signals depth. (IGC: "Dungeon Crawling... 'Inventory Quest'"; IGC: "Live Game Crit: Night of the Werewolf...")

### Pitfalls
- **Combos that assemble themselves.** Fix: require setup across turns or rooms. (GMTK: "How Synergies Make Slay the Spire Fun")
- **One dominant variable.** Let You Cook's extra dispenses were so valuable that taking ingredients for a focused deck felt penalised (compare action economy in D&D). Fix: watch for a single resource every build wants first. (IGC: "Omelet You Cook")
- **Unexplained fusion or merge rules.** NET.CRAWL's merge step was the least intuitive part. (IGC: "Should You Play the NET.CRAWL Demo?"; IGC: "Ball x Pit")

---

## 5. Offers, pools and choice screens

**Pick-one-of-three works because you know exactly what you're discarding.** A small set of clearly different options feels weighty; a "+5%" tree node feels pointless and is daunting to new players. Understand why the pattern exists before replacing it: it supports strategising. (IGC: "Strategy Game Design for Bird-Brains"; IGC: "October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies")

**All three options must be real.** Never show two versions of the same upgrade where one is clearly better. Make the popup obviously clickable. (IGC: "This Game Needs FloorChicken") Limit level-up choices to three for casual audiences, and make progression felt in the first ten minutes. (IGC: "Clean Twin")

**Use compound action selection: pick the kind of choice first, then the details.** Avianos offers three of five gods each turn; each god frames three sub-actions. The "where shall we eat" test: "pick a cuisine, then a restaurant" reaches an answer faster than an open question. Use it to restructure any level-up screen. Letting a pick lock out other options for a while creates rhythm. (IGC: "Strategy Game Design for Bird-Brains")

**Treat complexity as an economy.** Ask how often the player must think and what they get per unit of thinking. Cut options that make players think without leading anywhere. (IGC: "Strategy Game Design for Bird-Brains") Complexity is a budget spread out; heavy rules are tolerable when input is simple. (IGC: "Should You Play the NET.CRAWL Demo?")

**Keep choice menus quick so they don't break pace,** or make unlocks automatic (Downwell picks one of three between levels). (GMTK: "Building Better Skill Trees") A slowdown while choosing from a bar helps in action games. (IGC: "Alien Ecosystems... [CleanFall]")

**Passive options are the safe pick for a player still learning the controls, so passives must still be worth taking.** (IGC: "'It Consumes'")

**Start with three, not six.** Don't open a tree with six equal options; some will be strictly bad and you won't know which until thousands of plays. (IGC: "I Think I Broke Hexagod?")

**Don't use rarity words that push the wrong pick.** "Common/rare" makes players take the rarest instead of what's useful. (IGC: "I Think I Broke Hexagod?") But keep rarity visible on items at all times rather than only in tooltips. (IGC: "Dungeon Crawling... 'Inventory Quest'")

**Use pool dilution.** Unlock items gradually so the pool grows (Slay the Spire cards, Vampire Survivors weapons). Early "best" picks become rarer, new items tempt experimentation, and run 30 stays fresh. (IGC: "October Patreon Q&A 1/3"; IGC: "Omelet You Cook") A big pool the player never sees all of means they can't rely on one thing. (IGC: "I Put Scary Fungus in My Game...")

**Weight offers instead of rolling flat.** Diablo 3 weights loot to your class; Mario Kart gives weak items to the leader and strong ones to trailing players. (GMTK: "The Two Types of Random in Game Design"; GMTK: "The 100 Games That Taught Me Game Design")

**Value isn't equal, and needn't be.** Some "wobble" (picks usually good or bad but situationally different) is healthy; avoid a set you should always take. (IGC: "October Patreon Q&A 1/3")

**Show what a choice leads to.** A node labelled "Dastardly Den" the player has never seen isn't a decision. Node maps should show reward type, as Hades does, with icons rather than three-letter codes. (IGC: "'Decks & Tiles & Tactics, Oh My!'"; IGC: "Into the Grid")

**Use partial information on route choices.** Hades shows the reward but hides the challenge; Slay the Spire shows the challenge but hides the reward. Bad North shows enemy types and reward type, not counts or which relic. Enough to choose, never enough to plan the whole run. Over-revealing future map information turns progress into homework. (IGC: "I Playtest Your Games [Feb 2025]"; IGC: "Bad North"; IGC: "The Evolution of Deckbuilder Games")

**Guarantee contents where the player plans around them.** Joe's "dairy farm" room card always contains milk; many spawn points exist but exactly one milk spawns, so drafting the card is a meaningful choice. Independent rolls can give zero or a hundred. (IGC: "Mike Cook - Next Level")

### Pitfalls
- **Fake decisions in the first minute.** Joe would rather have no decisions at first than a pick of five things he doesn't understand. Fix: fixed starting hand, choices added as concepts are taught. (IGC: "Live Game Crit: Night of the Werewolf...")
- **Shop ambiguity.** A shop that spends resources suggests you can buy several items; if you can only pick one, say so. (IGC: "'Decks & Tiles & Tactics, Oh My!'")
- **Unlabelled meta purchases.** See section 9.

---

## 6. Degenerate strategies, the lazy player and counter-design

**Players will optimise the fun out of a game.** (Soren Johnson, quoted in GMTK: "Playing Past Your Mistakes", "Balatro's 'Cursed' Design Problem", "How Game Designers Protect Players From Themselves"; IGC: "October Patreon Q&A 1/3") Don't hope they choose the fun play; design pressure so the fun play is the best play. The Swindle's original dominant strategy was to steal tiny amounts and leave, thousands of times, however tedious. (GMTK: "Is The Swindle the First Great Heist Game?")

**A degenerate strategy breaks the purpose of the game, not its rules.** It deletes friction and decisions. Power spikes are fun because they are transgressions; reliably available every run, they become a toy. Reliability is the key variable: rare pieces, or a build that doesn't always win, make it a clever plan, not a degenerate one. (IGC: "October Patreon Q&A 1/3")

**An obvious best answer robs the build-crafting player.** There are players who just want to win and players who enjoy working out builds. A known best option is fine for the first and kills the puzzle for the second, and it discourages risk and experimentation, wasting your build-variety work. In roguelike blackjack the best pick is obviously more Aces, so choices come from the maths, not the player's plan. (IGC: "October Patreon Q&A 1/3"; IGC: "Is 'Roguelike Blackjack' a Cursed Design Concept?")

**Counter kiting by putting reward in danger.** Mage Keepers' run-away-and-shoot beat everything because nothing discouraged it. Hades' kill drops force a split-second choice to stay safe or run in. Auto-vacuuming loot removes that reason. (IGC: "An Indie to Rival HADES?") Vampire Survivors' floor gems make the arena two overlapping heat maps, threat and reward, so movement is a risk/reward judgment. Many small gems beat few rare ones. (IGC: "How to Make the Best Bullet Heaven")

**Link resources to the verb you want.** Doom 2016's staggered enemies drop health when glory-killed, so low health sends you toward enemies, not cover. Without incentives players default to the safest, most boring play. Hyper Light Drifter recharges gun ammo with sword hits. Bloodborne's rally heals on aggression. Burnout boosts from danger. Rollerdrome refills ammo from tricks, making a genre mash-up one loop instead of two. Diablo 3 tried diluted potions and regen, which made players passive, then switched to health orbs dropped by enemies, rewarding aggression. (GMTK: "Finding the Fun in FPS Campaigns"; GMTK: "How Game Designers Protect Players From Themselves"; GMTK: "You Should Play Rollerdrome"; GMTK: "How Game Designers Solved These 11 Problems")

**Prefer incentives to punishments.** WoW's declining XP caused revolt; the same numbers framed as a rest bonus were accepted. XCOM 2's mission-failing timers felt punitive; mods removed them. Keep the unwanted tactic valid but non-exclusive. Avoid insta-fail on a style you dislike. (GMTK: "How Game Designers Protect Players From Themselves")

**Use multipliers and deadlines that make greed and survival conflict.** The Swindle's global 100-day limit (each run costs a day) makes tiny scores waste the clock; ghost bonuses and thief XP grow with risky play; falling behind pushes more greed. (GMTK: "Is The Swindle the First Great Heist Game?")

**Counter-design in content.** If testers converge on one way to play, add enemies, bosses and encounters that pressure it (Slay the Spire bosses punishing decks of many cheap cards), hidden among semi-random map challenges. (IGC: "October Patreon Q&A 1/3") Change rules the player has come to rely on, not HP: each NET.CRAWL boss core has a special rule (your moves repeat); Slay the Spire introduces enemies that attack what the player takes for granted. Balatro's boss blinds and Word Play's special rounds are restrictions that can invalidate your build, so builds need adaptability. (IGC: "Should You Play the NET.CRAWL Demo?"; GMTK: "Let's Play Word Play!") In single-player, replace the human opponent's pressure with encounter variety: bullet sponges with no attack vs a ticking spell that must be raced. (IGC: "Is This The Best Single Player Autobattler Yet?")

**Hard games force the player to use every mechanic; easy ones let one repetitive strategy win.** Tune difficulty so the lazy dominant strategy fails. Furi would be dull if you could stand and trade hits. (GMTK: "What's The Point Of Hard Games, Anyway?")

**Players switch styles only when pushed.** Most stick with one; don't reward a style with tools that only help that style. Hades rewards switching weapons. Breath of the Wild's breaking weapons force new tools. (GMTK: "How To Combine Video Game Genres"; GMTK: "Wait, Didn't Arkane Already Make Deathloop?") MGS V's AI counters your habits (helmets after headshots). (GMTK: "The 100 Games That Taught Me Game Design")

**If players find the "wrong" way more fun, build around it.** Clean Twin testers preferred throwing trash out of windows to shooting it. (IGC: "Clean Twin") Rollerdrome formalised a prototype discovery (dodging through enemies) into a mechanic. (GMTK: "You Should Play Rollerdrome")

### Test: the degenerate-strategy question
During play, ask: "Is there anything that would make me do something other than what I am doing now?" If not, a dominant strategy exists. (IGC: "An Indie to Rival HADES?") Audit: "Can the player reach the goals more easily in a boring way?" (GMTK: "How Game Designers Protect Players From Themselves")

### Test: stack the strongest option
Playtest for exploits by stacking the same strong-looking upgrade repeatedly. Hexagod's sundial (extra turns per day cutting food costs) broke the economy. Fix by making such effects one-off, expensive or capped. Find a tester who plays differently from you (a journalist found The Swindle's safe loop). (IGC: "I Think I Broke Hexagod?"; GMTK: "Is The Swindle the First Great Heist Game?")

### Feedback loops
Positive loops (success compounds) speed games to an end but cause snowballs and death spirals; negative loops create comebacks but can feel unfair to winners. Dampen runaway loops (Call of Duty stopped killstreak rewards counting toward further streaks; rising level-up costs stop boosting). Pair a positive loop with a negative one framed as a goal, not a penalty: Pyre makes you send away your strongest characters as the point of the game. Give good players extra challenge as the reward, not power: Devil May Cry's score currency helps those who need it least, while Donkey Kong Country's KONG letters unlock harder levels. Early decisions in positive loops carry outsize weight. (GMTK: "How Games Use Feedback Loops")

### Pitfalls
- **Dodge-spam with long i-frames.** Voidigo's jump-as-dodge lets players cheese the busiest moments. (IGC: "Voidigo")
- **Auto-collect.** Deletes the risk/reward layer. (IGC: "How to Make the Best Bullet Heaven"; IGC: "An Indie to Rival HADES?")
- **Tiny 5% nerfs.** Use "double it or cut it in half"; find the root cause (Dying Light's "weapons break too fast" was "too many hits per zombie"). (GMTK: "How Game Designers Solved These 11 Problems"; IGC: "Derek Yu - Spelunky")
- **Crafting that lets one build trivialise everything.** Dead Space 3's rifle-plus-rocket-launcher moved decisions to a menu and killed the horror. (GMTK: "The Design of Dead Space - Part 3")

---

## 7. Economies and resources

### Framework: the five economy entities (GMTK: "How Video Game Economies are Designed")
- **Taps (sources):** put rewards where you want players to go (loot on enemies, health on glory kills, special materials per biome). Flow rate sets scarcity and pace.
- **Inventories:** cap them to force choices and stop hoarding.
- **Converters** (shops, crafting, XP to level): cost and tap output set pace. Fewer currencies with many uses make harder decisions than many single-purpose currencies (Metro Exodus beats Ghost of Tsushima).
- **Drains** (ammo, breaking weapons, hunger, losing currency on death): slow power growth, force action, mix up strategies, add risk that grows with what you carry (Death Stranding cargo).
- **Traders:** their own stock and prices create arbitrage puzzles; control them with supply and demand or risk.

Then check every loop for free positive return. Witcher 3's cow-farming exploit was "fixed" with a monster that itself became an exploit. Convert-and-repeat power loops are addictive (idle games, roguelites) but turn into grinding; fix with an optimisation puzzle, rising costs (Elden Ring makes weak enemies stop being worth it), or drains.

**Scarcity creates decisions and tension; abundance creates gods.** Resident Evil's scarce ammo and tiny inventory make every shot count; abundant visible power-ups feel godlike. Turn the resource dial on purpose. (GMTK: "The 100 Games That Taught Me Game Design") Dead Space 3's universal ammo (1,000+ bullets) erased resource management and weapon switching. (GMTK: "The Design of Dead Space - Part 3") Metro Exodus's single shared crafting pool (metal, chemicals) forces trade-offs between medkits, ammo and filters. (GMTK: "Why Metro Exodus is so Immersive")

**One resource with several uses makes each use a decision.** Bloodthief's blood is health and fuel for the dash; the dash is traversal and attack; a drain pushes fast play. (IGC: "Bloodthief: First Impressions") Octojump's ink buys extra jumps, hover, skips and upgrades. (IGC: "This Puzzle Platformer Has a Unique Approach to Difficulty") Health can be a currency (F-Zero boost, Bloodborne bullets, Isaac doors) or a reward for the style you want. (GMTK: "How Games Do Health")

**But split resources when one is starving another.** Into the Grid pays for card draw with a separate "virtual memory" resource, so draw isn't a weak choice that costs a turn. (IGC: "Into the Grid")

**Make the core activity the best way to earn.** Don't let a side loop (smashing jars) out-earn the intended play (feeding customers). Harder tasks must pay more. Inverse risk/reward fails when the safe option dominates: in Oregon Trail-style hunting, if the huge easy target gives most food, nobody hunts small hard ones. (IGC: "How I'm Designing Accessible Progression in My Game"; IGC: "Oregon Trail, Keep Driving, 80 Days, Organ Trail")

**Value items by effort, against an anchor.** Price by travel distance, risk, rarity and required knowledge (knowledge-based difficulty shrinks as players learn). Pick a gold-standard item and define others as ratios of it, so changing one number rescales the economy. Tune value tiers (A-F) rather than individual entries; tiers also support difficulty levels (a "high gold" value is 75% on hard, 125% on easy). Tune like stringing a guitar: all strings roughly in tune first, fine-tune later. (IGC: "How I'm Designing Accessible Progression in My Game")

**Keep currency values small but pickups frequent.** Voidigo's shards are many tiny pickups adding up to one shard: collection juice, while shop prices stay at 15-30 and each choice matters. (IGC: "Voidigo") Costs must make sense next to prices: repairing a machine shouldn't cost more than buying a new one. (IGC: "Finding Trash and Grinding for Cash in Arcade Shop Simulator")

**Small resource sets can carry a lot of push-your-luck.** OddCore's five-minute time budget per trip plus a limited soul bank that forces you back to spend produce "when do I leave, when do I farm" decisions. (IGC: "First Impressions: OddCore") Joe saves permanent progress on a failed run but gates run coins on extracting. (IGC: "How I'm Designing Accessible Progression in My Game")

**Growth should remove chores, not add them.** If a bigger business means more manual cash collection, offer automation. (IGC: "Finding Trash and Grinding for Cash in Arcade Shop Simulator")

**Light upkeep keeps the player aware of their needs; meter-driven survival turns the world into meters.** Keep penalties momentary. (GMTK: "Why Metro Exodus is so Immersive")

**Floor pickups when health can't regenerate.** If a long dungeon has no recovery drops, players feel doomed to fluke through. (IGC: "This Game Needs FloorChicken") Regenerating health erases consequences between encounters; persistent health makes every encounter matter. Hybrids: segmented bars, dynamic drops when low, restore after encounters. (GMTK: "How Games Do Health")

### Pitfalls
- **A cleanly visible exploit loop** (safe repeated minimal action). Fix: a timer, a multiplier, or a cap. (GMTK: "Is The Swindle the First Great Heist Game?")
- **Unexplained resource conversion.** (IGC: "Oregon Trail, Keep Driving...")
- **Every resource strange because the world is strange.** Players need familiar anchors ("10 stone, 5 wood") to plan. (IGC: "This Game LOOKS cool. But What Is My Goal?")
- **Hidden key resource.** Let You Cook's dispense triangles took a long time to understand; make urgent resources big and visible. (IGC: "Omelet You Cook"; IGC: "Live Game Crit...")

---

## 8. Randomness: input, output and shaping

### Framework: input vs output randomness (GMTK: "The Two Types of Random in Game Design")
- **Input randomness** happens before the player decides (the draw, the offer, the layout, enemy intent shown). It supports strategy: the player reads it and responds. Slay the Spire moved enemy intent from hidden to shown and got better; Into the Breach is almost all input randomness.
- **Output randomness** happens after the player commits (hit chance, crit, damage roll). It can undercut strategy: XCOM's 95% misses feel like gut-punches, and even its designer regrets it. (Also GMTK: "The 100 Games That Taught Me Game Design")
- Output randomness is acceptable when it tests risk management and contingency planning, or when it can only help (a rare enemy miss in Into the Breach). Players never complain when they expect bad and get good.
- Make output randomness less binary: Phoenix Point simulates each bullet, so partial hits replace all-or-nothing misses.
- Output randomness becomes next turn's input randomness; a good player has a backup plan.

**Use randomness for a reason.** Variety (forcing mastery of mechanics over memorising stages), balancing mixed skill, exciting rewards, or limiting how far ahead players can plan. (GMTK: "The Two Types of Random in Game Design")

**Cap the information horizon.** Full information gives analysis paralysis and airtight plans; surprise forces re-plans and creates drama. Time new information in spikes: a slow flow between occasional high-impact reveals (XCOM pod discoveries), not new random info every turn. (GMTK: "The Two Types of Random in Game Design")

**Shape randomness with structure, not raw rolls.**
- **Bags and decks:** Tetris bags; Pandemic seeds epidemic cards evenly. A deck guarantees a known distribution while order varies; 52 independent d20 rolls could all be ones. Cards give dependent probability, which enables synergies. (GMTK: "The Two Types of Random in Game Design"; IGC: "Mike Cook - Next Level")
- **Weighting:** Diablo 3 weights loot to your class; Spelunky avoids a dark level if you were fast. (GMTK: "The Two Types of Random in Game Design")
- **Pity timers and quiet skews:** Fire Emblem's displayed 90% is about 99%; streak protection. Players misjudge probability. (GMTK: "The Two Types of Random in Game Design"; IGC: "Jesse Schell - The Art of Game Design")
- **Controlled starts:** Slay the Spire gives start bonuses only if you reached the first boss last run, which stops restart-until-lucky. (GMTK: "The Two Types of Random in Game Design")

**Give the player tools to bend randomness.** Word Play's refreshes, shuffles and saved letters let players chase a 1-in-4 emerald at 5x. (GMTK: "Let's Play Word Play!") Blue Prince needs ways to remove, boost, re-roll and filter draws. (GMTK: "Blue Prince: Can a random puzzle game actually work?") Mosa Lina allows a re-roll when the random tool set makes a level unwinnable. (GMTK: "A puzzle game where your tools are completely random") The GMTK 2022 jam's best dice games let you design the faces, place pins, spend dice as action points, or reroll at a cost; pure randomness removes agency. (GMTK: "The Best Games from GMTK Game Jam 2022")

**Tie random results to survival resources** (dice as ammo, movement distance or health) so randomness matters to the core. (GMTK: "The Best Games from GMTK Game Jam 2022")

**Test random elements against plans.** Blue Prince's "join the dots" problem: you have clue A but your house this run has no B, so a solved puzzle can't be acted on. For each random element, ask whether it can block a known solution. (GMTK: "Blue Prince: Can a random puzzle game actually work?") Never leave long-term goals to pure chance; Underneath's quests had no way to aim at targets. (IGC: "Procedural Generation, Dwarves and Immersive Simulation in 'Underneath'")

**Hidden information: be truly hidden or be shown.** "Hidden but attainable" is the worst category: Balatro hides its score preview for the hype, but the number is calculable, so hardcore players use spreadsheets. Isaac's unexplained items became wiki lookups (its designer calls it his biggest flaw). If players do tedious external work to play well, fix it: Balatro added a deck peek because testers counted cards by hand. (GMTK: "Balatro's 'Cursed' Design Problem") Decide how much to reveal on purpose: Into the Breach telegraphs everything and becomes a puzzle; Thief vs Mark of the Ninja shows how information changes the genre. (GMTK: "The 100 Games That Taught Me Game Design")

**Randomise the small things when layouts are fixed.** Mooncrash keeps detailed 3D maps but randomises hazards, broken shortcuts, item and enemy placement, collapsed stairs and unusable stations. Familiarity plus surprise forces improvisation. (GMTK: "Wait, Didn't Arkane Already Make Deathloop?") Hitman reintroduces unpredictability into known levels with limited-time targets and unknown schedules. (GMTK: "Hitman, and the Art of Repetition")

**Small unpredictable setbacks force improvisation without save-scumming.** Far Cry 2's jammed guns and malaria bounce the player from execution back to planning; they're small and recoverable, so nobody reloads to avoid them. (GMTK: "Playing Past Your Mistakes")

**Randomness that damages a skill loop is wrong for that game.** Neon White began as a random deckbuilder; hand-placing cards as a breadcrumb trail turned it into a speedrun game. (GMTK: "How Neon White Lets You Speedrun Speedrunning")

### Pitfalls
- **Starting randomness that decides whether a run is worth playing.** Players can't tell skill from luck and restart until lucky. (GMTK: "The Two Types of Random in Game Design")
- **Dice that ruin the run with no recourse.** (GMTK: "The Best Games from GMTK Game Jam 2022")
- **Random discards** cause loss aversion; accept that some builds will feel bad to some players. (IGC: "Delightful Scifi Deckbuilding")
- **A boss that wins on one lucky roll while the player waits.** Give a way to prepare or intervene. (IGC: "Dungeon Crawling... 'Inventory Quest'")

---

## 9. Procedural generation

**Generation solves a content problem, and its output is authored design.** It only produces what your rules allow. Build it alongside the mechanics, like tennis (Spelunky), not for years before the game exists (Starfield and early No Man's Sky: impressive generation, little to do). (IGC: "Mike Cook - Next Level"; IGC: "Derek Yu - Spelunky")

**Avoid "10,000 bowls of oatmeal"** (Kate Compton's phrase): outputs that differ only in numbers or cosmetics feel identical. Each output should put the player in a different situation. Borderlands guns work because a modular system with real restrictions makes meaningfully different guns. (IGC: "Mike Cook - Next Level")

### Technique: Spelunky's golden-path chunk generator (GMTK: "How (and Why) Spelunky Makes its Own Levels"; IGC: "Derek Yu - Spelunky")
1. A 4x4 grid of rooms. Random-walk from the top row down to create the critical path; rooms on it get exits matching the path.
2. Stamp each room from many hand-built templates (drop-down, landing, corridor, side room), then randomly mutate chunks inside.
3. Everything off the path is optional and can be open or walled. The player never needs consumables (bombs, ropes) to progress; those exist to cope with awkward results.
4. Roll spawns per tile with weighted rules: gems and crates favour spaces surrounded by walls, enemies avoid cramped spaces, rare things are throttled so a level isn't full of fire frogs.
5. Scatter authored decision objects through the random space: shop (buy or steal, with wrath persisting for the run), golden idol with boulder trap, sacrificial altar, damsel carried to the exit for health, the ghost. Each asks "what do you risk?" and aims for both the satisfaction of choosing right and the regret of choosing wrong.
6. Prefer playable to natural-looking; a visible grid costs less than a stuck player.

Randomised levels make decisions meaningful: with memorised levels you'd just execute the known best path. When levels can't be learned, players learn the systems (jump physics, whip reach, enemy properties).

**Design the pacing first, then fill it.** Cyclic dungeon generation (Joris Dormans) generates the sequence of events (battle room, puzzle room, rest, key and lock), like the abstract graphs Doom mappers drew, then lays geometry over it. Pure "random rooms with 60% monster" drifts to sameness. (IGC: "Mike Cook - Next Level") Define a room-type alphabet (small cave, ruins, big set piece) and control cadence (A A B A A C) so every player has seen the key things by room 10; escalate space types (a large "wow" room after a few small caves). (IGC: "This Game LOOKS cool. But What Is My Goal?")

**Step through an ordered random table.** For procedural encounters, roll to jump forward along a difficulty-ordered table, so each run skips most content, gets related encounters in clusters, and still ramps. Encounters should be designed, not "three spiders in this room". (IGC: "Live Game Crit: Night of the Werewolf...")

**Mix authored and generated.** Caves of Qud starts the same every run (a familiar home base) and grows stranger outward, with fixed anchor locations and authored books among generated ones. (IGC: "Mike Cook - Next Level") Early runs need consistency; if reaching the tutorial hub varies hugely between runs, new players get lost or killed before achieving anything. (IGC: "Procedural Generation, Dwarves and Immersive Simulation in 'Underneath'")

**Generate the effect first, then backfill the meaning.** Qud picks an interesting historical event and invents the reason afterwards, guaranteeing interest where a pure simulation only hopes for it. Players project meaning onto simple systems (apophenia): Rimworld characters seem jealous when nothing so deep is modelled. (IGC: "Mike Cook - Next Level")

**Make place types legible and make the map remember.** Names, themes or icons should tell the player what a place contains so they can learn patterns and plan routes; tag explored places with what was found there. Generated levels give places, not events, so add systems that create small stories (spiders feeding on a fresh corpse). (IGC: "Procedural Generation, Dwarves and Immersive Simulation in 'Underneath'") Recognisable room characters (red rooms are peril, green are forest) let players plan their draft. (IGC: "I Put Scary Fungus in My Game...")

**Look at many outputs at once.** Render dozens of maps to images, simulate many runs, let a bot play. No Man's Sky photographed about 500 worlds to see "too many pink worlds". Eyeballing misses rare edge cases; statistics miss feel. Use both. Seeds are fragile across code changes; record events if old results must stay valid. (IGC: "Mike Cook - Next Level")

### Other generation tools named (IGC: "Mike Cook - Next Level")
Drunkard's walk for caves and corridors; layered Perlin noise (value bands for terrain, a thin band for rivers or paths); seeding; wave function collapse (learns local rules from a sample); layering generators (shape, then detail); grammars (Tracery) for text.

### Pitfalls
- **Messy, unfocused, dead-end levels from raw algorithms.** Fix: chunks plus golden path. (GMTK: "How (and Why) Spelunky Makes its Own Levels")
- **Generators built because they're fun, with no game.** (IGC: "Mike Cook - Next Level")
- **Confusing variety of output with variety of play.** (IGC: "Mike Cook - Next Level")
- **Smart, unpredictable AI.** Players enjoy predicting opponents; Total War's AI was simplified to a build order a decent player would use. Alien: Isolation works because its aim is to disempower. (IGC: "Mike Cook - Next Level")

---

## 10. Meta progression

### Framework: roguelike vs roguelite trade-off (GMTK: "Roguelikes, Persistency, and Progression")
- **Pure roguelike (no persistent power):** difficulty is flat across attempts, so a win proves skill. Costs: low-skill players may never finish, and a failed run leaves nothing tangible.
- **Roguelite (persistent upgrades):** every run earns something and anyone can eventually win. Costs: difficulty is highest at the start and falls over time (the opposite of normal games), success depends on character level, and a win is ambiguous: "Did you get better, or did the game just get easier?"

**Unlock variety, not strength.** Gungeon adds guns to the pool at roughly the same power level; Nuclear Throne unlocks characters that are different, not stronger; Downwell unlocks cosmetics; Hades unlocks story and relationships so failure still advances something. (GMTK: "Roguelikes, Persistency, and Progression") Voidigo has no permanent power upgrades; unlocks widen characters, bosses and enemies per area, and getting better is the progression. Because players now expect Hades-style spend-to-grow, a skill-based game must communicate that its progress is mostly knowledge. (IGC: "Voidigo")

**Pool dilution is meta progression that also fights dominant strategies.** Unlock rewards quietly make early strategies harder to repeat. (IGC: "October Patreon Q&A 1/3") Slay the Spire starts with one class and unlocks others and harder cards gradually, partly to hide complexity. (IGC: "The Evolution of Deckbuilder Games")

**Help weaker players without changing balance forever.** Shortcuts that skip content but cost something (Spelunky's shortcuts forfeit leaderboard time and secret-ending items); one-run carry-over boosts (Into the Breach keeps one levelled pilot). (GMTK: "Roguelikes, Persistency, and Progression")

**Force proof of skill inside one run.** Rogue Legacy's Charon takes all unspent gold; Dead Cells loses unspent cash on death unless you reach the station. "Bank it or lose it" stops trickle-saving across runs. (GMTK: "Roguelikes, Persistency, and Progression")

**Make the game winnable with zero upgrades,** and treat that as a meta challenge (people finish Rogue Legacy at level 0). (GMTK: "Roguelikes, Persistency, and Progression")

**If you allow permanent power, add a counter-force.** Deathloop lets you keep everything (infusing) and becomes overpowered after a few hours. Mooncrash raises difficulty (hazards, shrinking timer, storms) as the player completes more objectives. (GMTK: "Wait, Didn't Arkane Already Make Deathloop?") Meta health upgrades lower continuous difficulty. (IGC: "Challenge & Difficulty in Game Design")

### Framework: three progression types (IGC: "Deep Space Cache..."; IGC: "Live Game Crit: Night of the Werewolf...")
1. **Visible:** something you can see and aim for (a tree).
2. **Mystery:** you know it exists but not what it is (question-mark items).
3. **Surprise:** rewards you didn't know existed.
Vampire Survivors balances all three. All-visible is flat; all-hidden gives no roadmap. Give landmark upgrades a visual identity (bigger pictorial icons, varied colour) so players can tell boring passives from the node that unlocks a new bullet type. Symmetric linear trees feel like padding; irregular branches excite. Fog the unknown (a star map with nebulae). Start nearly monochrome and add colour as content appears so each new colour is a reward.

**Meta spending must be readable.** Voidigo's main complaint: grinding a currency, then choosing from unlabelled camp upgrades. A mix of known and surprise is fine; too much hidden spending demotivates. Its meta currency only dropping from bosses felt bad in a hard game. (IGC: "Voidigo")

**Theme the meta layer.** Rogue Legacy's castle, Darkest Dungeon's hamlet: a hub that is a place in the fiction is cheaper and more engaging than an abstract menu. (IGC: "This Game Needs FloorChicken"; IGC: "Live Game Crit...") Ball x Pit reuses the core mechanic for the base (a pinball mini-game builds buildings). (IGC: "Ball x Pit") MMO 98 makes the prestige reset fictional (launch a new MMO), but warn clearly what is lost. (IGC: "3 GameDev Games for Devs Who Game")

**Use unlocks to re-tutorialise and to push variety.** New Ball x Pit characters change play and make players notice old things. Per-level "beaten with this character" checkboxes push players to try characters. (IGC: "Ball x Pit") Hitman unlocks toys and start locations for varied objectives, making the same kill unattractive. (GMTK: "Hitman, and the Art of Repetition")

**Gate content by a single progress variable.** Joe's Golem Gourmet uses one never-resetting currency (customer approval / "stars") to gate harder recipes, the scary challenge door and strange ingredients, hiding complexity from new players and removing trivial tasks from veterans. Make onboarding content deliberately too easy and phase it out. (IGC: "How I'm Designing Accessible Progression in My Game"; IGC: "Challenge & Difficulty in Game Design")

**Make skill points earned by doing something,** steering toward skilful play or exploration (Prey's physical Neuromods, BotW shrines), but beware rewarding grind (Skyrim dagger crafting). (GMTK: "Building Better Skill Trees")

**Persist knowledge, not just stats.** The best "loop" jam games persisted one thing (an item, notes, a drawn map) so knowledge was the progression. (GMTK: "My Favourite Games from GMTK Game Jam 2025") Hitman's competence comes from knowing the level, not a power-up. (GMTK: "Hitman, and the Art of Repetition")

### Pitfalls
- **Meta power so large the early game is the hardest part.** (GMTK: "Roguelikes, Persistency, and Progression")
- **Artificial grind barriers.** You can't progress until you unlock stronger items (Let You Cook's early game). Losing to "not upgraded enough" feels worse than losing to a mistake. (IGC: "Omelet You Cook"; IGC: "Ball x Pit")
- **FOMO structures.** Expiring passes, streaks and dailies make players play from guilt. Self-check: "Am I playing because it is fun, or because I'll miss out?" (GMTK: "How Fortnite Exploits Your FOMO"; GMTK: "How to Keep Players Engaged")
- **Overjustification.** Explicit checklists made Don't Starve players optimise boringly and quit when the quests ran out. Prefer open-ended measures (personal bests, histograms) and unexpected, low-value rewards tied to the action. (GMTK: "This Psychological Trick Makes Rewards Backfire")

---

## 11. Death and failure

**Death is a tool for tension; the player needs something to lose.** Avoiding death alone is a weak motive; give collection and progression that feels good to keep. (IGC: "How to Make the Best Bullet Heaven") Stakes need failure that stings, but not so punitive that players stop taking risks. (GMTK: "Is The Swindle the First Great Heist Game?")

**Fair deaths are self-attributable.** Fairness test: can the player see how to improve, feel themselves improving, blame their own mistakes and retry quickly? (GMTK: "What's The Point Of Hard Games, Anyway?") Bad North's deaths read as "my fault": spread too thin, bad upgrade, misplaced unit. (IGC: "Bad North") Danger should be visible well ahead; where something is unfair (a spawn on top of you), give a very prominent warning. (IGC: "an actual wizard plays Epic Wizardry...") Failures feel fair when the player chose to enter (peek in and retreat). (IGC: "a Roguelike Where You Mix Things and Die") Unclear early deaths (weak or just hard?) are a problem. (IGC: "Death Howl")

**Give death ceremony.** Music change, greyscale, a pause, a motif, ghosts flying up. A win and a loss both deserve a big beat; a bare "game interrupted" doesn't. (IGC: "a Roguelike Where You Mix Things and Die"; IGC: "Is 'Roguelike Blackjack' a Cursed Design Concept?"; IGC: "I Think I Broke Hexagod?") Dark Souls' death announcement and retrieval is a ritual. (IGC: "Gameplay Loops Are Out, Chains Are In")

**Let losing be fun.** With high content variety, dying shows new weapons, enemies and bosses, lowering the sting. Plan funny ways to die; a silly tone makes "I can never do it right" funny. (IGC: "Voidigo"; IGC: "Omelet You Cook")

### Framework: a wide failure spectrum (GMTK: "Playing Past Your Mistakes")
Build many states between perfect success and total failure (MGS V: suspicion, reflex slow-mo, a guard must call for help, retreat, a chopper). One mistake nudges you along the spectrum and is reversible; it doesn't end the run. Don't let mistakes snowball (XCOM's dead veterans replaced by weak rookies drive save-scumming). Aspirational rewards for perfection (ranks) are fine; mechanical punishment for imperfection is not. The Swindle's three-way outcome (clean success, partial failure, full failure) always produces a story. (GMTK: "Is The Swindle the First Great Heist Game?") "Mistakes became a road bump on the way to the conclusion, not a tipping point." (GMTK: "How Games Use Feedback Loops")

### Checklist: what can a death change? (GMTK: "Redesigning Death")
- **The world:** regenerated levels prevent memorisation and force mastery of rules.
- **Who you are:** Rogue Legacy's heirs with traits; Transistor removes one of four powers and forces a loadout remix.
- **The enemies:** Shadow of Mordor's orc who killed you gets promoted and remembers you.
- **A recoverable cost:** Souls corpse runs; fighting your zombified previous character.
- **Play itself:** past selves fight beside you (Super Time Force); corpses as platforms.
- **A second chance:** last stand, buddy rescue, spirit world.
Pick one that fits your theme. Avoid the default black-screen-and-retry, and avoid revives so lenient tension disappears.

**Make failure as interesting as success.** The Nemesis system gives non-death outcomes so enemies return (flee, retreat, cheat death, humiliate), makes winners promote and rename themselves, and gives better loot for revenge. (GMTK: "How the Nemesis System Creates Stories")

**Lives: decide what they're for.** Tie them to the encounter, not the character (Furi: 3 per boss); soften restarts by keeping upgrades or randomising content; make checkpoints a decision (Shovel Knight: break them for gems); or flip lives into an opt-in score. (GMTK: "Are Lives Outdated Game Design?") Rental items lost on death only matter if the economy is tight. (GMTK: "The Legend of Zelda: A Link Between Worlds' dungeon design")

**If you want consequences to stick, remove rewinding.** Autosave constantly or use suspend-and-delete saves (Darkest Dungeon, Dark Souls). (GMTK: "Playing Past Your Mistakes")

**A skill game that fails you often needs near-instant restarts.** (IGC: "Bloodthief: First Impressions")

### Pitfalls
- **Long run-backs to a boss, ammo that doesn't regenerate on death.** "BS" difficulty. (GMTK: "What's The Point Of Hard Games, Anyway?")
- **Soft locks:** losing everything with no income; an unwinnable but unquittable run. (IGC: "Live Game Crit..."; IGC: "Bad North")
- **Invalid-move penalties that feel unfair** (Word Play's invalid-word penalty, hated by non-native speakers). (GMTK: "Sorry I stopped posting...")

---

## 12. Difficulty inside a run-based game

**Separate challenge from difficulty.** Challenge is which skill is tested (reflexes, planning, navigation, judgement); difficulty is how much. Decide the first in pre-production through prototypes; leave tuning for later. Remove barriers to play (broken controls, colour-only info) before tuning: Yu's image is the player asking you to remove the net when the racket's strings are broken. (IGC: "Challenge & Difficulty in Game Design"; IGC: "Derek Yu - Spelunky")

**Pick the direction difficulty rises in.** More of the same enemies tests little; tougher versions test reaction and defence; more enemy types raise cognitive load and test prioritisation. (IGC: "Challenge & Difficulty in Game Design") Scale by enemy damage, not health; bullet sponges feel bad in a brutal game. (IGC: "Twisted Tower Demo First Impressions") Single-player difficulty that is only rising numbers is weak. (IGC: "Is This The Best Single Player Autobattler Yet?")

### Framework: continuous vs aspirational difficulty (IGC: "Challenge & Difficulty in Game Design")
Continuous: how hard the game is trying to make you fail right now (stress and relief). Aspirational: how much better play there is to reach (achievement). Action roguelikes are high on both; Hades-style roguelites have less continuous difficulty because meta currency lowers it; bullet heavens sit in the middle. Map your game on both axes deliberately.

### Framework: the three pipes (GMTK: "Super Mario's Invisible Difficulty Settings")
- **Critical path** at average difficulty.
- **Top pipe:** optional harder content and performance criteria (par scores, medals, rank) above it.
- **Bottom pipe:** temporary, local help below it (Super Guide, invincible suit after deaths), which lapses next stage and costs something (a bronze star).
Players move between pipes mid-game rather than picking Easy/Hard before they know their skill. Don't let optional challenge rewards make the game easier; reward experts with harder content.

**Degrees of success.** Give a base success plus a better one (Hotline Miami grades, Overcooked stars, Celeste strawberries). Weaker players progress, stronger ones replay. Pass/fail on a narrow band frustrates. (IGC: "Challenge & Difficulty in Game Design") Neon White's medal-gated Insight system (bronze unlocks the leaderboard, gold a shortcut hint) turns players into speedrunners by tiers. (GMTK: "How Neon White Lets You Speedrun Speedrunning")

**Short runs allow per-run difficulty choice.** Voidigo lets players pick relaxed or hardcore by mood, with reward scaling gently. (IGC: "Voidigo") But don't offer mode choices before the player understands them; default to the easiest and allow changing later. (IGC: "a Roguelike Where You Mix Things and Die")

**Diegetic difficulty valves.** Octojump's ink buys help per level inside the fiction, so players don't feel embarrassed using it; boosts help without trivialising. (IGC: "This Puzzle Platformer Has a Unique Approach to Difficulty") In-game choices players find (Spelunky shortcuts, Souls summons, spells at range) beat a start menu. (GMTK: "Should Dark Souls Have an Easy Mode?")

**Escape hatches.** Let stuck players go elsewhere, find power, find helpers or skip optional bosses (Silksong's Flea Caravan removes a boss). (GMTK: "What's The Point Of Hard Games, Anyway?"; GMTK: "The World Design of Hollow Knight: Silksong")

**Low floor, high ceiling.** Reward mastery without requiring it (Bayonetta). Separate complexity assists from challenge assists. An earned power fantasy is more satisfying than a handed one; prime expectations so a player who must earn power isn't presented as the best hero from minute one. (GMTK: "Who Gets to be Awesome in Games?") Downwell's stomp-vs-shoot is a risk-reward ladder inside one mechanic; Rollerdrome's perfect dodge turns attacks into an asset; risky timing on the same buttons. (GMTK: "Downwell's Dual Purpose Design"; GMTK: "You Should Play Rollerdrome")

**Match presentation to difficulty.** Cute art and soft music read as relaxed; a hard, thinky design under them clashes. (IGC: "I Think I Broke Hexagod?") Commit to horror or power fantasy; the middle lands neither. (IGC: "Twisted Tower Demo First Impressions")

**Tune by watching, not asking.** Players think with their hands; they say "clunky" but not why. Playtest at random points of progression (set progress randomly each launch). Rebalance with run data (what did losing players hold?). (IGC: "PhD Designer Reviews Your Games"; IGC: "How I'm Designing Accessible Progression in My Game"; IGC: "I Think I Broke Hexagod?") Use a paid QA group of engaged fans to find overpowered and pointless perks; nerf game-breakers and buff rubbish. (GMTK: "How I Made Word Play"; GMTK: "Sorry I stopped posting...")

---

## 13. Onboarding the build game

**Start with duplicates.** Slay the Spire's starter deck is mostly Strikes and Defends plus one special card. Duplicates lower information load, and growth from generic to specialised is itself rewarding. Count distinct effects in the opening hand, not cards. (IGC: "Deckbuilder Devs! Please Pay Attention")

**Introduce a concept only when it becomes relevant.** Show a resource, let players find its use, explain on hover. Keep a persistent rules reference (keyword hovers, a compendium you can open mid-run). (IGC: "'Decks & Tiles & Tactics, Oh My!'"; IGC: "Omelet You Cook") Don't trigger eight tag tutorials at once. (IGC: "Omelet You Cook") Teach weird concepts one at a time with a minute of play each. (IGC: "'It Consumes'")

**Lead with the thing that sells the game.** Show combat first, not a map and jargon. Spend tutorial time on what's different, little on genre basics. (IGC: "Into the Grid"; IGC: "Is This The Best Single Player Autobattler Yet?")

**Show toys early.** CleanFall's best toy (roping turrets to physics blobs) emerged late; show players its best form early. A Hades/Isaac competitor needs "toys in the toy box" shown early. (IGC: "Alien Ecosystems... [CleanFall]"; IGC: "Live Game Crit...") Abilitease: Symphony of the Night opens with full power then strips it to motivate earning it back. (GMTK: "The World Design of Castlevania: Symphony of the Night")

**Show the whole structure as a promise.** A map of biomes with little detail; a visible rhythm of "finish a section, get a new spell". Tease locked things early so players want them. (IGC: "Death Howl"; IGC: "an actual wizard plays Epic Wizardry..."; GMTK: "How to Keep Players Engaged")

**Icons and colour.** Use an icon everywhere once it exists; it can remove 40-50% of on-screen text. Colour-code keywords and linked UI (the same purple for a currency and the cards it unlocks). Reserve colour; if everything is red, nothing draws attention. (IGC: "'Decks & Tiles & Tactics, Oh My!'"; IGC: "I Think I Broke Hexagod?"; IGC: "Deckbuilder Devs! Please Pay Attention")

---

## Applying this to an action roguelite

These are implications for a 3D action roguelite built mostly by AI agents.

**Against "meaningless upgrades":**
- Every upgrade offer must pass the "does it change how I pilot?" test. Default to rule changes and new behaviours hung off the existing verbs (on dash, on melee hit, on reload, on kill, on pickup, on taking damage), Voidigo-style. Ban pure +% offers from the main pool, or make them rare filler with a twist (they grow, they trade off, they demand a condition).
- If every upgrade will arrive eventually in any order, there is no build. Use limited slots, mutually exclusive branches and drawbacks so taking one thing means not being another thing.
- Make items hint at partners in their text, and make combos need setup across a room or across rooms. Check with the "synergy sum" question: does the pair do more together than apart?
- Each run should have an identity a player could name ("the bleed-and-blade run", "the ricochet run"). If two runs can't be told apart after ten minutes, the upgrade pool is too flat.
- Bosses should attack the build or the core verb, not just have more HP. Ask of every boss: which part of the core mechanic does it make the player use differently?

**Against "I can just dash and ignore the resources":**
- Run the degenerate-strategy question on every prototype: is there anything that would make me do something other than what I'm doing now? If dashing past everything wins, something is missing.
- Put the reward in the danger. Drops that must be physically collected mid-fight (no auto-vacuum), health that comes from aggression (Doom glory kills, Bloodborne rally), ammo refilled by the risky verb (Hyper Light Drifter's sword hits recharging the gun; Rollerdrome's tricks; Downwell's stomps). This makes the resource the reason to engage instead of a meter to ignore.
- Make the resource scarce enough to matter. Abundance (Dead Space 3's 1,000 bullets) deletes the decision. Fewer currencies with more uses each.
- Check the i-frame dash: generous invulnerability lets players cheese the busiest moments (Voidigo). Tie dash power to something it costs, or make some threats undodgeable by dash alone.
- Make the economy's core activity (fighting well) the best earner. If skipping fights is cheaper than taking them, players will skip.

**Against "a Hades clone":**
- Copy the spirit, not the ingredient list: room-by-room reward previews, a hub with NPCs and a mirror of permanent stat upgrades are Hades's ingredients. Ask what each is for before importing it, and change at least one big thing at the level of the verb or the build system, not the skin.
- Prefer meta progression that unlocks variety and knowledge (new items into the pool, characters that break a rule, harder variants) over a stat mirror. Make the game winnable with zero meta upgrades.
- Use problem-based mashup: name what you dislike in Hades-likes and what another genre fixes about it.
- Hades shows reward but hides challenge; Slay the Spire does the reverse. Choosing a different information split is a cheap way to make route choices feel different.

**Against "an annoying countdown mechanic":**
- A timer that only adds pressure is the weak version. Make the constraint the verb (the resource you spend is also the clock), or make pressure escalate (Spelunky's ghost, a pursuer) rather than end the run. Frame counter-pressure as incentive, not penalty (rest bonus vs XP penalty). Don't show counters that imply pressure that isn't there.

**Against "confused" and "generic":**
- Keep the verb set tiny and the triggers many. Complexity is a budget: if the action is demanding, keep upgrade text short and icon-led.
- About 70-80% familiar, the rest the game's own spin. A strong theme limits what content players expect (Bad North's six enemy types feel complete because the setting is grounded).
- Onboard the build: start the run with a fixed kit and duplicates, no choices in the first minute, then add choices one concept at a time. Show the best toy early.

**Against "not a fun video game" (planning-heavy ideas):**
- The roguelike layer sits on top of the 30-second action. Prove the action fun in one static room first (the two-extremes prototype: build an aggro and a control archetype in a fixed arena) before generators, meta or story.
- Prefer input randomness (offers, enemy mixes, room layouts visible before you commit) over output randomness (hit chances) in a skill-based action game. Use bags and weighted offers so runs vary without feeling rigged.

**Run structure to aim for:**
- Short runs (the sources give no single number for action roguelites; Joe targets 5-15 minutes for a lighter game, and the principle is that a lost run must feel cheap), rooms with a clear "pressure off" state, a difficulty hump early with novelty carrying the late run, a mid-run shop or choice beat as downtime, ceremony on death and on victory, and near-instant restart.
- A wide failure spectrum inside a run: chip damage, lost resources, a forced retreat, a near-death state, before the run ends. Avoid runs that are lost but not over; if a run is doomed, let it end fast.
- Generated layouts from authored chunks with a guaranteed critical path, a room-type alphabet with designed cadence, and authored decision objects (a risky shrine, a shop you can rob, a cursed reward) scattered through. In 3D where full generation is expensive, follow Mooncrash: fixed or semi-fixed layouts with randomised hazards, shortcuts, enemy and item placement.

**Implementation for an agent-built game:**
- Perks as small classes with event hooks, executed in list order, with all numbers in data files. Value tiers and an anchor value rather than per-item magic numbers. "Double it or halve it" when tuning.
- Render many generated layouts to images and let a bot run many seeds before judging; then play.
- Test exploits by stacking the strongest-looking upgrade repeatedly.

---

## Where the sources disagree or it depends

- **Meta power vs pure skill.** GMTK's persistency video and Voidigo favour variety-only unlocks; IGC also notes players now expect Hades-style spend-to-grow, and Ball x Pit's time-based progression works for a casual audience. Permanent power helps weaker players finish but inverts the difficulty curve. The choice depends on audience: a skill game should say clearly that progress is knowledge.
- **Synergy that breaks the game.** Broken builds are celebrated in Slay the Spire (randomness keeps them rare) but are damaging when reliable (IGC Q&A). The variable is reliability, not power.
- **Hidden vs shown information.** Balatro hides the score for theatre and gets spreadsheet players; Into the Breach shows everything and becomes a puzzle; Bad North shows partial info. Full numbers suit pure-numbers games; action games may prefer partial info. "Hidden but attainable" is bad in all cases.
- **Time pressure.** It turns Let You Cook from spreadsheet into chaos (one host only enjoyed it with the belt moving), and Spelunky's ghost prevents dawdling; but 80 Days' real-time clock stressed a host, XCOM 2's timers felt punitive, and Mooncrash's corruption timer was too harsh. Pressure works when it escalates, links to the core verb and doesn't end the run instantly.
- **Downtime vs constant pressure.** Vampire Survivors is constant pressure by design; IGC criticises Mage Keepers for having none. The difference is audience and run length.
- **Auto-collection.** Removing it creates risk/reward (IGC bullet heaven); but Voidigo and Ball x Pit praise generosity and removing small annoyances. Keep the pickups that are decisions; automate the ones that are chores.
- **Randomness and skill.** Neon White got better by removing random draws; Spelunky's randomness forces mechanical mastery. Randomness in layouts tests adaptability; randomness in execution undercuts skill.
- **Corpse runs.** Redesigning Death counts retrieval as a fair recoverable cost; the Hollow Knight videos say it fights open exploration.
- **Lives.** Fear of loss raises stakes; losing cleared content frustrates newcomers. Level-scoped lives and opt-in lives scores are the compromises.
- **Gradual complexity.** Slay the Spire's slow unlocks are praised; a zoo game that added one rule per level felt too casual for a board-game audience. Pace depends on the audience.
- **Difficulty curve.** A spiky staircase (Space Invaders), an early hump (Spelunky), and a bumpy curve (Schell) all differ from a smooth climb. Hidden dynamic difficulty is accepted by some (RE4), disliked by others (players want to beat the thing that killed them).
- **Story in a run-based game.** Hades shows it can work; IGC repeatedly warns that most teams lack the writing to justify it and that it interrupts the build in short-term memory.
- **Tone and modularity.** A silly tone supports wild modular effects ("all bullets are rats") and makes failure funny; a grim, realistic game must limit them.
- **Choice-in-menu vs choice-in-world.** Some sources prefer quick pick-one-of-three screens; Metro Exodus and Epic Wizardry argue for upgrades found or swapped in the world. Both work if the choice is real.

---

## Questions to ask of any design

1. What changes about the player character from run to run? Could a player name the identity of this run after ten minutes?
2. For each upgrade: does it change how I pilot, or only a number? Which verb does it hang off?
3. If the player takes every upgrade eventually, in any order, what choice did they actually make? What did they give up?
4. Is there anything in this room that would make me do something other than the safest, most boring thing (kite, dash past, hide)?
5. Where are the rewards physically placed, and are they in the danger or away from it? Is anything auto-collected that should be a decision?
6. Which resource links two verbs, so using one fuels the other? Can the player ignore the resource and still win?
7. Map the economy: taps, inventories, converters, drains, traders. Is there a safe repeatable loop with free positive return? Does the core activity earn the most?
8. Which items hint at partners? Does any combo assemble itself without setup? Is declining or removing a real choice?
9. What happens if I stack the strongest-looking option five times?
10. Is each random element input or output randomness? Can any random draw block a plan the player has already made, with no tool to bend it?
11. Are offers shaped (bags, weights, pity, guaranteed contents), or flat rolls that can give zero or a hundred?
12. Is any information "hidden but attainable", so players will compute it or look it up?
13. On the route choice, what is shown and what is hidden, and is that different from Hades and Slay the Spire on purpose?
14. Does generated content create different situations or just different labels (oatmeal)? Is there a guaranteed critical path and a designed cadence of room types?
15. Does meta progression add power, variety, knowledge or difficulty? Can the game be won with zero meta upgrades? "Did you get better, or did the game get easier?"
16. Is the meta spending readable? Are there visible, mystery and surprise rewards?
17. When the player dies, can they say why and blame themselves? Is there ceremony? How long until they're playing again?
18. Is there a run state that is lost but not over? How does the game end it quickly?
19. How wide is the failure spectrum between a perfect room and death? Are mistakes reversible, or do they snowball?
20. Where is the downtime in a run, and where is the escalating pressure that stops dawdling?
21. Which skill does difficulty test at each stage, and does it rise by more enemies, tougher enemies or more enemy types?
22. Do bosses and special rooms attack the player's build or core habits, or just have more health?
23. What is the first decision the player makes, and do they understand it when they make it?
24. Which part of this is a genre ingredient we copied without knowing what it does?

---

## Sources

- GMTK: My Favourite Games From GMTK Game Jam 2026 (https://youtu.be/awegilW3DTc)
- GMTK: How I Coded the Perks in my Roguelike (https://youtu.be/n1cd1FhVAWY)
- GMTK: The World Design of Hollow Knight: Silksong (https://youtu.be/l7xXW0EbK4g)
- GMTK: What's The Point Of Hard Games, Anyway? (https://youtu.be/Ip5pYl-MuYs)
- GMTK: My Favourite Games from GMTK Game Jam 2025 (https://youtu.be/kG3LWpuiLqg)
- GMTK: How I Made Word Play (https://youtu.be/uuXrwA9nzM8)
- GMTK: Let's Play Word Play! (https://youtu.be/SHZpaNdpJWo)
- GMTK: Sorry I stopped posting, but I made another game (https://youtu.be/MHKRWmfcMBw)
- GMTK: Blue Prince: Can a random puzzle game actually work? (https://youtu.be/9K7zYN6_-2I)
- GMTK: The 100 Games That Taught Me Game Design (https://youtu.be/gWNXGfXOrro)
- GMTK: Balatro's 'Cursed' Design Problem (https://youtu.be/zk3S3o1qOHo)
- GMTK: Super Mario's Invisible Difficulty Settings (https://youtu.be/gkvyYTSKTQY)
- GMTK: A puzzle game where your tools are completely random (https://youtu.be/2ZYAew_4tsc)
- GMTK: How Neon White Lets You Speedrun Speedrunning (https://youtu.be/xi8ZT2h8z9k)
- GMTK: How Fortnite Exploits Your FOMO (https://youtu.be/V1kbBcm9XRI)
- GMTK: You Should Play Rollerdrome (https://youtu.be/xDsJgB3uzPM)
- GMTK: How Game Designers Solved These 11 Problems (https://youtu.be/rJZyPdYIbZI)
- GMTK: How To Combine Video Game Genres (https://youtu.be/H63Bqex1Urs)
- GMTK: The Best Games from GMTK Game Jam 2022 (https://youtu.be/XNCGdi2A6fQ)
- GMTK: How Video Game Economies are Designed (https://youtu.be/Zrf1cou_yVo)
- GMTK: Wait, Didn't Arkane Already Make Deathloop? (https://youtu.be/UXQ6uBw2ycU)
- GMTK: How the Nemesis System Creates Stories (https://youtu.be/Lm_AzK27mZY)
- GMTK: Who Gets to be Awesome in Games? (https://youtu.be/XSvclSkmdyY)
- GMTK: Are Lives Outdated Game Design? (https://youtu.be/c2CLO8CcBjg)
- GMTK: This Psychological Trick Makes Rewards Backfire (https://youtu.be/1ypOUn6rThM)
- GMTK: The Two Types of Random in Game Design (https://youtu.be/dwI5b-wRLic)
- GMTK: The World Design of Hollow Knight | Boss Keys (https://youtu.be/7ITtPPE-pXE)
- GMTK: Why Metro Exodus is so Immersive (https://youtu.be/8geGHbWIMXA)
- GMTK: How Synergies Make Slay the Spire Fun (https://youtu.be/terD4Bk3L_8)
- GMTK: Roguelikes, Persistency, and Progression (https://youtu.be/G9FB5R4wVno)
- GMTK: Building Better Skill Trees (https://youtu.be/wsmEuHa1eL8)
- GMTK: The World Design of Castlevania: Symphony of the Night | Boss Keys (https://youtu.be/a1hHOVIkrcc)
- GMTK: Playing Past Your Mistakes (https://youtu.be/Go0BQugwGgM)
- GMTK: How to Keep Players Engaged (Without Being Evil) (https://youtu.be/hbzGO_Qonu0)
- GMTK: How Games Use Feedback Loops (https://youtu.be/H4kbJObhcHw)
- GMTK: How Game Designers Protect Players From Themselves (https://youtu.be/7L8vAGGitr8)
- GMTK: The Legend of Zelda: A Link Between Worlds' dungeon design | Boss Keys (https://youtu.be/E7sm-0nGV34)
- GMTK: Do We Need a Soulslike Genre? (https://youtu.be/Lx7BWayWu08)
- GMTK: The Design of Dead Space - Part 3 (https://youtu.be/edcBLDNR2Ig)
- GMTK: Finding the Fun in FPS Campaigns (https://youtu.be/-Bx5t0baXhc)
- GMTK: How Games Do Health (https://youtu.be/4AEKbBF3URE)
- GMTK: Downwell's Dual Purpose Design (https://youtu.be/i5C1Uj7jJCg)
- GMTK: Hitman, and the Art of Repetition (https://youtu.be/5N4U46QOyeA)
- GMTK: Should Dark Souls Have an Easy Mode? (https://youtu.be/K5tPJDZv_VE)
- GMTK: How (and Why) Spelunky Makes its Own Levels (https://youtu.be/Uqk5Zf0tw3o)
- GMTK: Is The Swindle the First Great Heist Game? (https://youtu.be/cUbyNJKsi7E)
- GMTK: Redesigning Death (https://youtu.be/6WyalnKQIpg)
- IGC: How I'm Designing Accessible Progression in My Game (https://youtu.be/bTCUuNsXc1w)
- IGC: October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies (https://youtu.be/-DRkCe-6eYY)
- IGC: Oregon Trail, Keep Driving, 80 Days, Organ Trail (One More Run ep05) (https://youtu.be/2FbaFRi8s80)
- IGC: Ball x Pit (One More Run! ep04) (https://youtu.be/oLIDHoEVriE)
- IGC: Mike Cook - Next Level: Making Games That Make Themselves (GDL ep09) (https://youtu.be/s14EfGPNHFk)
- IGC: Voidigo (One More Run! ep03) (https://youtu.be/YHGZC0tX3Tg)
- IGC: Challenge & Difficulty in Game Design (https://youtu.be/FLCet4Z7zew)
- IGC: Omelet You Cook (One More Run! ep02) (https://youtu.be/QV_boT8Nb5I)
- IGC: I Went to a Crab Museum to Learn Game Marketing (https://youtu.be/vIblzdmsTlQ)
- IGC: Don't Let a Bad Story Hurt a Good Game [Stream Highlights] (https://youtu.be/6PD0fj2jwf0)
- IGC: Bad North (One More Run! ep01) (https://youtu.be/KtofceAFIVc)
- IGC: Deckbuilder Devs! Please Pay Attention (https://youtu.be/JS4IooypQJc)
- IGC: 9 Months of Dev… Pivot or Perish? (https://youtu.be/CbWpsNs7nrg)
- IGC: "Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13] (https://youtu.be/saDqDQqfcMY)
- IGC: 3 GameDev Games for Devs Who Game (https://youtu.be/dsDQa-q4cSg)
- IGC: First Impressions: OddCore [Indie Roguelike FPS] (https://youtu.be/oi31676OLrc)
- IGC: Doc's Recommendations December 2025 (https://youtu.be/dSfGxVIS2Fs)
- IGC: What Makes a Good Roguelike Deckbuilder? [Stream Clip] (https://youtu.be/UzTDVqlF9rg)
- IGC: Gameplay Loops Are Out, Chains Are In (https://youtu.be/6SYX17NzNqE)
- IGC: Should You Play the NET.CRAWL Demo? (https://youtu.be/qjwfxtbcb_Y)
- IGC: I Put Scary Fungus in My Game About Being a Builder Golem (https://youtu.be/qA4IY1uk7e0)
- IGC: Jesse Schell - The Art of Game Design (Game Developers' Library ep03) (https://youtu.be/zDVepE43Umc)
- IGC: Delightful Scifi Deckbuilding [Negative Space Stream Highlights] (https://youtu.be/zpXQT9y3NEs)
- IGC: Is This The Best Single Player Autobattler Yet? [Become the Moon] (https://youtu.be/ZfBgVM8JYks)
- IGC: Derek Yu - Spelunky (Game Developers' Library ep01) (https://youtu.be/-8K0bPGM2yk)
- IGC: This Puzzle Platformer Has a Unique Approach to Difficulty [Octojump] (https://youtu.be/IcSD7w-fdJ8)
- IGC: Game Genres - a Design Perspective (https://youtu.be/3KJbYdNP5js)
- IGC: Alien Ecosystems, Emergent Gameplay, and Touching Balls [CleanFall Demo Highlights] (https://youtu.be/rnI2dBzMLMk)
- IGC: I Think I Broke Hexagod? | First Impressions Stream Highlights (https://youtu.be/11dC1f_z1Mw)
- IGC: Into the Grid (Cyberpunk Deckbuilder) First Impressions | Stream Highlights (https://youtu.be/cMLPcxawku0)
- IGC: Clean Twin (Indies Under the Knife) (https://youtu.be/os3k80_zojA)
- IGC: Bloodthief: First Impressions (https://youtu.be/3SHMHnzbgbM)
- IGC: I Playtest Your Games [Feb 2025 Discord Stream Highlights] (https://youtu.be/UALynYdUw7w)
- IGC: Twisted Tower Demo First Impressions (https://youtu.be/I6dzgDQbRSQ)
- IGC: Finding Trash and Grinding for Cash in Arcade Shop Simulator (https://youtu.be/LLJFgWsDGGk)
- IGC: Death Howl [Demo] - First Impressions (https://youtu.be/QcO2r2FyGm8)
- IGC: a Roguelike Where You Mix Things and Die (Alchemists Alcove) (https://youtu.be/8cdCJMn3wj8)
- IGC: Is "Roguelike Blackjack" a Cursed Design Concept? [RogueJack 21 Design Review] (https://youtu.be/ejkZmOQ5GKo)
- IGC: "It Consumes": a Pitch-Black Arena Shooter (https://youtu.be/HFTf9eJTlHA)
- IGC: Making a ROGUELIKE? Watch This First... (https://youtu.be/0cvu_ZyBv8g)
- IGC: Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More (https://youtu.be/BqUlDU9EkWw)
- IGC: This Game Needs FloorChicken (https://youtu.be/MvTU5qnwyOw)
- IGC: Deep Space Cache is a gorgeous bullet heaven incremental game. Let's talk about progression types. (https://youtu.be/5uStvPaggEM)
- IGC: This Game LOOKS cool. But What Is My Goal? [Undergoes Review] (https://youtu.be/79WNV7ahU9s)
- IGC: an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes (https://youtu.be/YeIqoY_N8lA)
- IGC: How to Make the Best Bullet Heaven [2 Principles, 3 Examples] (https://youtu.be/QbYsg2hK_Wg)
- IGC: The Evolution of Deckbuilder Games (https://youtu.be/iGhIRioGrQQ)
- IGC: Strategy Game Design for Bird-Brains [UFO50: Avianos] (https://youtu.be/CcFIdvF-LfA)
- IGC: PhD Designer Reviews Your Games: Skeleton Special (https://youtu.be/DA5VnAEQULI)
- IGC: An Indie to Rival HADES? - pro game designer reacts (feat. Some Wizards) (https://youtu.be/GwF0SSbwqjI)
- IGC: Procedural Generation, Dwarves and Immersive Simulation in "Underneath" (https://youtu.be/fdNG8ZGgdts)
- IGC: Dungeon Crawling, Auto-Battling, and Game Design Minimalism in "Inventory Quest" (https://youtu.be/f-dt5oc5aPs)

# Chapter 2: Core loops, verbs and mechanical depth

**The core truths of this topic**

1. A game is an activity, not a place, a story or a list of features. Start from one verb that is fun in an empty room and that touches almost everything in the world.
2. Depth means getting more out of a few mechanics through combination, timing and positioning. Adding more mechanics, weapons or enemies adds breadth, which is not the same thing.
3. The best mechanics do two or three jobs at once. A mechanic the player can ignore while the rest of the game carries on has no depth.
4. Every decision needs a real cost. If you cannot write a sentence about the game with a "but" in the middle, there is no decision.
5. Players will optimise the fun out of a game. Find the boring, reliable route and make the fun route the best one, preferably with incentives built into moment-to-moment play rather than punishments or instant fail states.
6. Loops are nested and must feed each other. Repetition is what makes something a game; variation that tests the core skill in new ways is what makes it good. Variation by numbers alone (more HP, shorter timers) tests nothing new.
7. Systemic play needs consistent, universal rules and general tools. Emergence has to be designed for, or a single exploit will replace it.
8. Feel is part of the mechanic. Be generous to the player's intent, and copy control conventions unless the unusual control is itself the fun.

---

## 1. Start from the verb

**Start from a verb, not a setting, story or mood.** Nintendo's method is to replace the hero with a dot and ask what movement would be fun; if the verb isn't new or interesting, the game isn't made. Character, enemies, art, music and even story are then built around the action. Splatoon's squid kids, punk music and graffiti came after the ink mechanics, and Navi exists because Ocarina needed a targeting system. (GMTK: "Nintendo - Putting Play First") Starting from mood ("a cozy game", "a horror game") leaves you unsure what is fun and produces art you are too attached to cut. (IGC: "Game Genres - a Design Perspective") Building a world to tell a story and neglecting what the player does is "fantasy storyteller-itis". Players will not push through dull play to reach the plot. (IGC: "For Evelyn II: Shards of Creation (Indies Under the Knife)") Don't build a fictional world and then cram mechanics into it. (IGC: "Game Mechanics & Systems Thinking")

**A game is an activity that happens in a place.** An open world with nothing to do between points is dead time. Design the activity first and the place second. (IGC: "Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis]") A world full of objects is not a game until you add an activity. (IGC: "Your Game Must Do These 2 Things")

**One strong verb that touches almost everything gives a small action set with a huge interaction space.** Pikmin is throw and recall; Luigi's Mansion is the vacuum. Attach new mechanics to the main action instead of adding buttons: in Splatoon, shooting ink also paints a surface you swim in, and swimming reloads and climbs. (GMTK: "Nintendo - Putting Play First")

**The core mechanic must be involved in practically every scenario, not be one of many equal elements.** Mark's magnet game got feedback that the magnet "was not really the core"; his fix was to introduce its variants (polarity, giant magnets, recall) earlier. (GMTK: "What did people think of my game demo? (Developing 5)") Nova 111 was a good idea that didn't land because its puzzles ignored the real-time element, its easy combat made the clever kills optional, and no enemy could only be beaten with real-time attacks. Build at least some content that cannot be solved without the headline mechanic. (GMTK: "3 Lessons from a Real-time, Turn-based Game") Event[0]'s conversational AI became "a glorified hint system" because the puzzles could be solved without it. (GMTK: "How Event[0]'s AI Puzzle Assistant Works") Watch Dogs: Legion's play-as-anyone system was nearly meaningless because every operative could do everything and missions never rewarded picking the right person. Ask "why should anyone care?" of any system before building it. (GMTK: "How Watch Dogs: Legion Generates Infinite Londoners")

**A mechanic you can ignore while the rest proceeds has no depth.** Mark's Picross-versus-monsters prototype failed because the combat on top was irrelevant to the puzzle below: no tactics, no change in play per enemy. (GMTK: "The mistake every new game developer makes (Developing 2)")

**Count the verbs in the player's head, not only those on the controller.** Perceiving, judging, deciding where to stand and what to risk are all actions. Compelling games often have few buttons and many mental actions, while many-button games can feel expressive yet amount to the same action. (IGC: "an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes") Design the decisions in the player's head, not only the inputs; even split-second reactions are decisions. (IGC: "Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07)") Cognitive verbs (noticing, judging, deducing, remembering) count as mechanics. (IGC: "Game Mechanics & Systems Thinking")

**Verbs first, then adverbs.** Give a character one clear verb tied to a need; the "adverb" (jump slowly, fly quickly) is the game feel. Hollow Knight's defining trait is how slowly the knight falls. (IGC: "Anna Anthropy - Rise of the Videogame Zinesters (Game Developers' Library ep08)")

### Techniques

- **The idea template.** For a seed idea, answer: what is the win state, what obstacle pushes the player away from it, what is the fail state, and what actions does the player use to overcome the obstacle? A story or a lone mechanic is not yet a game idea. (GMTK: "How to find amazing game ideas")
- **One-sentence goal-plus-actions pitch.** If you cannot state a goal and a few actions ("save cities; destroy kaiju, upgrade mechs"), you have a setting, not a game. (IGC: "The Secret to GOOD Game Ideas [Practical Ideation Methods Explained]")
- **Rules / mechanics / systems vocabulary.** Rules are any "when X then Y" logic, often hidden. Mechanics are player verbs and goals plus what the game does back. Systems are larger rule sets that supply the nouns the verbs act on (waves, level design, progression). Information display is part of the mechanic: the decoration that says a wall is climbable belongs to the climbing mechanic. (IGC: "Game Mechanics & Systems Thinking")
- **The noun/verb web.** List every noun in the game and draw the verbs linking them. A verb that applies to many nouns (push, jump onto, kick) gives a tight design with less content. (IGC: "Bloodthief: First Impressions") A verb-and-noun matrix (kick, push, throw × enemy, hazard, gear, projectile) exposes untried pairings; in Fall Guys "grab" works on objects, players and things above your head. Expand a verb's uses before expanding the content list. (IGC: "Critters Too Cute to Kick? ("Wispy Dreams" Critical Playtest)")
- **MDA.** Mechanics (rules) cause dynamics (what players do), which cause aesthetics (what players feel). You only edit mechanics, so reason forward from each knob to the emotion; players experience the chain in reverse. Name the feeling in strong words (tense, sneaky, flustered, clever), never just "fun". (GMTK: "How To Think Like A Game Designer"; IGC: "Why is Vampire Survivors RELAXING? Flow States and Gameplay Dynamics Explained.")
- **Knob up / knob down.** Walk a variable to both extremes and predict the behaviour: high ammo makes players reckless and powerful, low ammo makes them cautious and fearful. (GMTK: "How To Think Like A Game Designer")
- **The genre pyramid.** Base: core mechanics (the 30-second activity). Middle: progression and structure ("mode": roguelike, deckbuilder, Metroidvania). Top: theme and mood. If the base isn't fun, nothing above rescues it. (IGC: "Game Genres - a Design Perspective")
- **The strip-down test.** Remove points, story, graphics, music and level design. Is the interaction still fun? Mario 64 was tuned in a blank room. (GMTK: "Secrets of Game Feel and Juice") Celeste's movement is fun in an empty room with no goals. (GMTK: "Why Does Celeste Feel So Good to Play?")

### Pitfalls

- **A pile of systems before the fun part is found.** Heat Signature took years because "go inside spaceships" needed many systems before ship combat turned out to be the game. Fix: build rough, play, find the most interesting part, strip everything else (Ape Out's grab-and-throw became the whole game). (GMTK: "The Games That Designed Themselves")
- **Treating "roguelike" as random levels.** If the character never changes it is an action game with random levels ("monkey no change", of Ape Out). The appeal is a build that differs every run and is then tested. (IGC: "Making a ROGUELIKE? Watch This First...")
- **Generators before games.** Procedural generation solves a content problem, not a design problem; its function is known, so don't test it first. (IGC: "Making a ROGUELIKE? Watch This First..."; IGC: "Mike Cook - Next Level: Making Games That Make Themselves (GDL ep09)")

---

## 2. Multi-purpose mechanics and versatile verbs

**Give each element a second and third job.** Miyamoto's rule, quoted across many videos: a good idea solves several problems at once. Downwell's jump button fires gun boots in the air; the gun boots kill, break blocks, slow your fall and steer. Stomping an enemy reloads and builds a combo; landing reloads and ends the combo, so there is no reload button and no ammo crate. Gems are shop currency, unlock currency and, collected quickly, a power state that rewards speed. (GMTK: "Downwell's Dual Purpose Design") In Spelunky, "descend a cave" made generation easier, gave a reason for bombs and ropes, and fit the theme. (IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)") A subtraction-minded version: a good idea lets you take stuff away without taking anything away from the game. (IGC: "Indie Game Genres & Subtractive Design")

**A signature tool with several roles stays relevant whatever the player is doing.** Odyssey's hat is attack, capture, platforming aid (air time, mid-air reorientation, bounce platform) and switch/coin interactor, so "when in doubt, throw your hat". (GMTK: "The Design Behind Super Mario Odyssey") The Leviathan Axe covers melee, ranged, freezing, puzzles and traversal. (GMTK: "Forging God of War's Leviathan Axe") Prey's Gloo Cannon freezes enemies, plugs hazards and builds climbable routes, so it stays on quick-select whether the player fights, sneaks or explores. (GMTK: "The Genius of Prey's Gloo Cannon") Shovel Knight's downward pogo is both attack and platforming bounce, and enemies and objects are built around it. (GMTK: "Shovel Knight's Signature Moves")

**When one tool does two jobs, using it for one job costs you the other. That cost is the decision.** A thrown axe leaves Kratos with weaker fists, so when to throw is a trade-off; some enemies resist the axe and others are weak to fists. Make recall manual: the player chooses when to leave the axe (pin a turret, freeze an enemy) and when to call it back (through a shield-carrier's back). Auto-return left players unsure why it came back. (GMTK: "Forging God of War's Leviathan Axe") Neon White's cards are a weapon or can be discarded for a movement move: one resource, two verbs. (GMTK: "How Neon White Lets You Speedrun Speedrunning")

**Link two verbs through a resource so a mash-up becomes one loop.** Rollerdrome's tricks refill the ammo you shoot, so skating and shooting are one game, not two. (GMTK: "You Should Play Rollerdrome") Hyper Light Drifter's gun ammo recharges through sword hits. (GMTK: "How Game Designers Protect Players From Themselves") Splatoon makes shooting and swimming mutually dependent (paint makes the surface you swim in; swimming refills ink), so every encounter juggles both instead of "shoot for a bit, then move for a bit". (GMTK: "5 Bits of Good Game Design from 2015") Jam examples: shoot-to-move, deflect as the only attack, a jet blast as the weapon. (GMTK: "The Best Games from GMTK Game Jam 2017") I Brought My Shotgun to Work uses recoil to propel an office chair, so you alternate between shooting and turning around to travel. (IGC: "Doc's Recommendations December 2025")

**Let one resource be both health and ammo (or fuel), so every use is a decision.** Bricker Breaks Free's body is ammo and health: shooting shrinks you but lets you squeeze through gaps. (GMTK: "The Best Games from GMTK Game Jam 2023") Bloodthief's blood is health and fuel for the dash, which is also traversal and attack, and its drain pushes fast play. (IGC: "Bloodthief: First Impressions") Health can be a currency (boost in F-Zero, bullets in Bloodborne, paying to pass doors in Isaac). (GMTK: "How Games Do Health") Ori's soul links spend the same energy used for powerful attacks, so saving competes with fighting. (GMTK: "5 Bits of Good Game Design from 2015")

**Avoid orphaned verbs.** Abilities so specific that the player forgets them before the one situation that needs them are dead weight (Anna Anthropy, quoted). Keep powers as separate states (one capture at a time) instead of stacking them into a 20-action character. (GMTK: "The Design Behind Super Mario Odyssey") Ori cut a drill ability as not versatile enough; each ability should change how you play, not just open a door. (GMTK: "Making Ori and The Will of the Wisps' Best Level")

**A great ability links systems and turns threats into tools.** Ori's Bash turns enemies and projectiles into platforming, combat and puzzle tools, asks for two directions at once, and is skill-based, not instant. (GMTK: "Deconstructing Ori and the Blind Forest's Best Bit") Freezing or stunning is a classic utility effect: it opens a window to switch weapons, scan or flee. (GMTK: "The Genius of Prey's Gloo Cannon")

### Technique: the versatile verb audit

For each button, ask what **press, hold, release, double-press, press-after-another-verb and press-while-moving** each do. (GMTK: "The Secret of Mario's Jump (and other Versatile Verbs)")

- **Hold must be a real choice, not a pure upgrade.** Charge shot: small now versus big later at risk. Cooked grenade: timing risk.
- **Release as a decision.** In Luftrausers you heal only when you stop firing, so offence and defence swing back and forth. Dark Souls' raised shield blocks stamina regen. Motorstorm's boost overheats unless released.
- **Second press in a timing window** (double jump, Gears' active reload) adds a tactical bite.
- **Combining two verbs in a timing window creates a new move** (Psychonauts' jump-then-attack palm bomb). Design moves as outcomes of combining verbs, not arbitrary button combos.
- **Tie movement into the verb** (Mario's jump arc depends on run speed and direction), so skill goes into fundamentals.
- **Link systems to one verb to remove clutter.** Heal tied to shoot removes a heal button and health packs.
- Holds, multi-presses and mashing create accessibility problems; offer alternatives.

### Technique: complexity lives in the character or the environment

A simple character needs interesting levels: Shovel Knight is dull in an empty room. A complex-movement character (Plague Knight) is expressive in an empty room but hard to control. Compare moves along axes: control lost, duration, state clarity, recovery options. Taking control away (committed bursts) steepens the learning curve; offset it with repeatable trajectories, late control return, cancels and recovery moves. Specter Knight's dash-slash has the same control loss as Plague Knight's burst, but only works near targets, shows a trajectory line and gives slow fall afterwards, so nobody calls it uncontrollable. Make states legible (Celeste's hair colour, Downwell's reload flash). (GMTK: "Shovel Knight's Signature Moves")

### Pitfalls

- **A multi-purpose tool that breaks progression.** Gloo enabled sub-7-minute sequence breaks; decide in advance whether the space tolerates player-made routes (Prey's station has ceilings). A constraint (Gloo won't stick to Gloo) keeps solutions bounded. (GMTK: "The Genius of Prey's Gloo Cannon")
- **Bolting mechanics that clash.** Mario-like momentum on top of King Knight's bash was "too scary" and dropped. (GMTK: "Shovel Knight's Signature Moves") Piling new moves on old makes inputs crowded; Ori's early moveset was more elegant than its late one. (GMTK: "Deconstructing Ori and the Blind Forest's Best Bit")
- **A summon verb that makes combat trivial forces other changes.** Echoes of Wisdom replaced Link as protagonist so his sword wouldn't make the summons pointless. (GMTK: "Can I fix Zelda's UI using Unity?")

---

## 3. Depth versus complexity

**Depth is combination, timing and positioning of a small kit. Breadth is more stuff.** Platinum's games support three levels of play: novices can button-mash and still have fun; learners discover that mechanics combine; masters find techniques the tutorial never mentions (Vanquish's boost dodge, cancelling a slide into a dodge before it overheats; reload-cancelling by weapon swap). Those tricks emerge from the base kit rather than being added features. (GMTK: "Depth, Mastery, and Vanquish")

**Make each ability more useful with good timing or context.** Metal Gear Rising's blade mode is strongest when an enemy is injured; Vanquish's slow-mo triggers during rolls and jumps. Rollerdrome's perfect last-moment dodge grants "super reflex", turning enemy attacks into an asset: same buttons, riskier timing. (GMTK: "Depth, Mastery, and Vanquish"; GMTK: "You Should Play Rollerdrome")

**Attach a cost to power so the player alternates tempo.** Vanquish's suit overheats when you slide or use slow-mo, so you plan your retreat before you go in. (GMTK: "Depth, Mastery, and Vanquish")

**Make options orthogonal: different in kind, not in number.** Doom's enemies differ in kind (hitscan, slow projectile, melee, charger, tank), so the player must pick targets, position and choose weapons. Plot enemies on two axes (damage versus attack speed, say); if they cluster you have palette swaps. Keep the cast small (about seven) so players hold every behaviour in working memory. Vary encounters by combining types and arena shapes, not by adding bodies. (GMTK: "What We Can Learn From DOOM") Vampire Survivors' weapons differ in movement, piercing, area and pattern, so the loadout changes how you move. (IGC: "Why is Vampire Survivors RELAXING? Flow States and Gameplay Dynamics Explained.") Smash characters must be describable in one sentence that no other character shares ("Puppet Fighter"); "dude with a sword" is cut. Chrom was rejected as redundant with Marth and Ike. (GMTK: "How a Super Smash Bros. Fighter is Designed")

**Synergies add depth cheaply.** Ten cards that combine give around a hundred strategies at half the learning cost of twenty cards that work alone ("lenticular design": simple on the surface, deep underneath). Let items hint at partners (Body Slam, which deals damage equal to block, suggests block cards). The player should feel they found the combo. Make combos need setup, and plan at three scales: per turn (play order), per fight (setting up), per run (draft, shop, relics). Removal matters: deleting cards is as important as adding them. (GMTK: "How Synergies Make Slay the Spire Fun") Fusing two items to free a slot makes a build feel like an engine (Ball x Pit). (IGC: "Ball x Pit (One More Run! ep04)")

**Upgrades should change how you play, not add percentages.** A good skill makes you eager to use it, creating an unlock-test-earn loop; skills with two jobs (Metroid's ice beam is weapon and traversal) are best. Avoid filler and +x% nodes. (GMTK: "Building Better Skill Trees") Fire-trail dashes, poison mines spawned by dashing and summoned wards change how you play; a few offered early signal that unlocks will matter. (IGC: ""It Consumes": a Pitch-Black Arena Shooter") Upgrades should change what an action can do (diagonal movement, surprise attack, new unit type), not only its cost; cost reductions are the weakest kind. (IGC: "Strategy Game Design for Bird-Brains [UFO50: Avianos]") A "+1" upgrade doesn't change how the game feels to pilot. (IGC: "What Makes a Good Roguelike Deckbuilder? [Stream Clip]") In Ball x Pit each character breaks a rule (pierce through enemies, no baby balls, a paddle shield, auto-play), which re-tutorialises the game. (IGC: "Ball x Pit (One More Run! ep04)")

**Treat complexity as a budget, and spend it where the fun is.** Heavy rules and text are tolerable when input is very simple (NET.CRAWL: click where to go), because the player reads the board rather than executing inputs. (IGC: "Should You Play the NET.CRAWL Demo?") Ask how often the player must think and what reward they get per unit of thinking; cut options that make players think without leading anywhere. (IGC: "Strategy Game Design for Bird-Brains [UFO50: Avianos]") Cognitive load must suit the player's stage: many new things at once, many skills tested at once, or many things on screen raise it. (IGC: "Challenge & Difficulty in Game Design") Into the Breach cut enemies and weapons that were too hard to display. (GMTK: "The Power of Video Game HUDs") Bad North keeps the control surface tiny so depth lives in decisions and timing. (IGC: "Bad North (One More Run! ep01)")

**Low floor, high ceiling, and separate complexity options from challenge options.** Difficulty sliders don't reduce the number of buttons to remember; assists do (DMC auto-combo, bigger parry windows, optional counter indicators). Reward mastery without requiring it (Bayonetta). Layer complexity over the whole game (Ori adds moves gradually). (GMTK: "Who Gets to be Awesome in Games?") Kick each enemy once as a beginner; chain enemies into each other as an expert. (IGC: "Critters Too Cute to Kick? ("Wispy Dreams" Critical Playtest)")

**Some idiosyncrasy in controls gives something to master.** Perfectly one-to-one responsiveness can leave nothing to learn; drift, delay and harder 180-degree turns are skills. (IGC: "This Racing Game is WHEELY Fun") An unruly, toy-like character is part of the fun when the player can master it. (IGC: "Don't Judge a Game 'Til You See it Moving [Control Yourself!]") Momentum is a built-in skill check: the faster you go the harder you are to control. (GMTK: "How to Turn Movement into a Game Mechanic")

**Don't automate a verb into nothing.** Holding up on a stick to scale a tower, auto-grabs and auto-aimed jumps make a gap meaningless. Give traversal the same decisions as combat: several moves, a slow safe route versus a fast risky one, physical constraints (grip, stamina, momentum). Compare the depth of each verb in your game and check whether one has been automated away. (GMTK: "Climbing in Games") A traversal verb needs decisions: Jusant adds a 40 m rope and a three-piton checkpoint budget, so saving becomes a tactical choice. (GMTK: "How Jusant Makes Rock-Climbing More Immersive") Effortless swinging is satisfying but shallow; depth comes from constraints (limited anchor points, manual aim, limited refilling grapples) or by making movement also damage. (GMTK: "Does Spidey's Web-Swinging 'Make You Feel Like Spider-Man'?")

### Techniques

- **Three levels of play** (novice / player / master) as a checklist: is level 1 fun when brute-forcing, do mechanics visibly combine at level 2, is there something beyond the tutorial at level 3? (GMTK: "Depth, Mastery, and Vanquish")
- **Six movement elements:** chaining, environment, timing windows, momentum, trajectory, physics. Prefer analogue input over fixed paths (Titanfall 2's steerable grapple versus Zelda's fixed hookshot). (GMTK: "How to Turn Movement into a Game Mechanic")
- **Compound action selection.** Have the player pick the kind of turn first (which of three gods to pray to), which frames a short list of sub-choices. The "where shall we eat" test: an open question is slower than picking a category, then a place within it. Use it to restructure any level-up screen. (IGC: "Strategy Game Design for Bird-Brains [UFO50: Avianos]")
- **Inverted pyramid of decisions.** One decision on turn one, dozens by the end (Civilization). (GMTK: "Can we Improve Tutorials for Complex Games?"; GMTK: "The 100 Games That Taught Me Game Design")
- **Koster's challenge checklist.** Do you prepare beforehand, in different ways? Does the environment affect it? Are the rules solid? Can the core support several challenge types? Can the player bring several abilities, and must they at high difficulty? Is there skill in using an ability? Are there several success states? A rhythm game with one right input fails it. (IGC: "Raph Koster - A Theory of Fun (Game Developers' Library ep02)")

### Pitfalls

- **Breadth where depth is needed.** Thirty weapons get less polish than five, so everything feels worse. (IGC: "I Played 150 of Your Games; Common Problems (and Solutions!)") Don't make ten weapons if the first is not fun. (IGC: "Your Game Must Do These 2 Things")
- **Opaque scoring hides the depth.** Vanquish shows a bare number with no breakdown, so players can't tell what advanced play to aim for. (GMTK: "Depth, Mastery, and Vanquish")
- **Synergies that assemble too easily** are less fun; in a game without resets they become one permanent optimal strategy. (GMTK: "How Synergies Make Slay the Spire Fun")

---

## 4. Decisions and trade-offs

**Write the "but" sentence.** A sentence about the game with a "but" in the middle shows competing goals ("upgrading generals costs risk, because saving houses means leaving the hill"). Even twitch games need small split-second choices (play safe or go for the coins). Difficulty from more health, shorter timers or stricter rules appeals only to a niche; most players want hard, interesting decisions. (IGC: "Your Game Must Do These 2 Things")

**A meaningful decision has outcomes that are neither unknowable nor inevitable.** Random explosions on room entry kill the decision; so does an obvious best move. Add code exceptions (coyote time, input buffering, auto-aim) so a system feels more predictable and fair than its raw simulation. (IGC: "Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07)") Tic-tac-toe stops engaging once you see the best move. (IGC: "Turn-Based Monster Battling, Worldbuilding and Homage in "Terra Dentium"")

**Every attack and option fills a niche, paid for with a matching cost.** Melee moves should differ (strong, fast, wide, long, knockback, pull-in, stun, guard-break), each with a cost (slow wind-up, low damage, recovery vulnerability, resource, cooldown), so the player picks a move for the situation instead of mashing. (GMTK: "What Makes a Good Combat System?") Balance by exaggerating a strength and attaching a big, matching drawback, not by sanding the strength down: Ganondorf strongest but slowest; Charizard's Flare Blitz hurts itself; Wonderwing has five uses. (GMTK: "How a Super Smash Bros. Fighter is Designed") In turn-based combat, if one move is always best and moves have no cost or risk, players press the same button. (IGC: "Turn-Based Monster Battling, Worldbuilding and Homage in "Terra Dentium"")

**Make the cost of a choice real.** In a deckbuilder that keeps unplayed cards in hand, "play now or next turn" costs nothing, so the decision is empty. Discard-and-redraw also churns the deck so every added card gets used. Changing such a rule without seeing its role breaks the design. (IGC: "What Makes a Good Roguelike Deckbuilder? [Stream Clip]")

**Management and resource games need a seesaw of competing priorities.** Food versus favour versus growth; happiness versus money. Without conflicting priorities the player runs out of things to decide. (IGC: "I Think I Broke Hexagod? | First Impressions Stream Highlights"; IGC: "Champagne (Indies Under the Knife)") Avoid dead turns: every round should offer a decision. (IGC: "Champagne (Indies Under the Knife)") Give the player two or three competing tasks for moment-to-moment prioritisation (category mini-quests, pickups placed high up so you must climb). (IGC: "Clean Twin (Indies Under the Knife)") Know the central repeated decision and make it a real trade-off (spend a turn buffing versus scoring now, with a turn limit). (IGC: "Delightful Scifi Deckbuilding [Negative Space Stream Highlights]")

**Tie progress to a cost in the moment.** In Epic Wizardry, collecting the crystal you need changes your weapon, so grabbing progress may cost you the right tool. Players clear the area first, hold a good weapon or choose pickup order: choices without a menu. Show the next weapon (Tetris-style preview) so the game tests positioning, not memory. (IGC: "an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes")

**Pick-one-of-three works because choices are situational.** Read the board and the current need instead of taking whatever is always good. (IGC: "Mixing 2 Incompatible Game Genres (Like an Idiot)") Picking from a few clearly different options feels weighty because you know exactly what you discard. (IGC: "Strategy Game Design for Bird-Brains [UFO50: Avianos]") Understand why the pattern exists before discarding it. (IGC: "October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies")

**Combat as simultaneous re-evaluated questions (the 4 Ps).** Doom forces priority (which enemy), preference (which weapon), preservation (how to restore resources) and position (where to move), all at once and constantly re-asked. Keep all four live with distinct enemies, many weapons, resources tied to kills, and open arenas with routes and elevation. Things that collapse a question: indistinct enemies (target choice becomes random), two-weapon loadouts, regenerating health (hide instead of engage), and cover (position becomes trivial). (GMTK: "The 4 "P"s of DOOM's Amazing Combat")

**Positional risk-reward.** A boss game where moving close turns your gun into a shotgun makes distance a decision; hits regenerate stamina so attacking weak points has flow. (IGC: "Retro Boss Rush vs Game Design Doctor [Stream Highlights]") Downwell puts the risk-reward ladder inside the verb: stomping pays most but is riskiest, so novices shoot and experts graduate to stomping. (GMTK: "The 100 Games That Taught Me Game Design")

**Two heat maps.** Physical pickups on the floor turn the arena into overlapping maps of danger and reward, so movement becomes a risk/reward judgment. Auto-collect deletes that layer. Many small gems beat a few rare ones. (IGC: "How to Make the Best Bullet Heaven [2 Principles, 3 Examples]")

### Information and randomness shape decisions

- **Input versus output randomness.** Input randomness happens before the decision (a dealt hand, a revealed enemy intent) and supports strategy; output randomness (XCOM's hit chance after you commit) can undercut it. Slay the Spire got better when enemy intent became visible. Output randomness is fine when it tests contingency planning or only ever helps the player. Use bags and decks instead of independent rolls, pity timers, and spiky information flow (slow trickle, occasional big reveal). (GMTK: "The Two Types of Random in Game Design")
- **Cap the information horizon.** Full information produces analysis paralysis and airtight plans; surprise forces re-planning. (GMTK: "The Two Types of Random in Game Design") Give partial information before commitments: Bad North shows an island's enemy types and reward, not how many enemies or which relic. (IGC: "Bad North (One More Run! ep01)") Too much map information turns progress into homework. (IGC: "The Evolution of Deckbuilder Games")
- **Gauges and previews.** HUD elements either surface hidden state (gauges) or show an action's result in advance (previews). Precision changes behaviour: Reigns' exact numbers made players optimise and ignore the story. Choose exact numbers, a meter or a vague warning depending on what the player must do with it. (GMTK: "The Power of Video Game HUDs")
- **Hidden but attainable is the worst category.** If a determined player can compute a hidden number, they will, with spreadsheets and wikis, and the game becomes busywork. Show it or make it truly unknowable. Balatro added a deck view because testers counted cards by hand. (GMTK: "Balatro's 'Cursed' Design Problem")
- **Agency needs visible cause and effect.** Choices without information feel unfair. (IGC: "actual Satan reacts to new city-builder. Is this Frostpunk in Hell?") If building happens separately from the action and the player can't see how a choice changed results, it feels random; run the action live with pause-and-build (FTL). (IGC: "Can an Idea be TOO Unique? [I Review Your Games]")
- **Show limits up front.** Hidden caps ("max 3 miners") feel arbitrary and stop planning; show "3/5 built". (IGC: "Cosmic Outpost is a bug-blasting base-builder")

### Pitfalls

- **An inverse risk/reward undermined by a safe dominant option.** Oregon Trail-style hunting where the huge easy target gives the most food leaves no reason to take hard shots. (IGC: "Oregon Trail, Keep Driving, 80 Days, Organ Trail (One More Run ep05)")
- **One key variable dominating every pick** (Let You Cook's extra dispenses made focused decks feel penalised). (IGC: "Omelet You Cook (One More Run! ep02)")
- **Plan-then-watch designs that become trial and error.** Real-time execution avoids the disconnect. (GMTK: "The Best Games from GMTK Game Jam 2020")

---

## 5. Loops, chains and economies

**Games are nested loops of different lengths, and their character comes from how the loops interact.** Encounter (seconds), dungeon (tens of minutes), quest line (hours), main story (the whole game). Short loops give bodily groove; long, slowly resolving loops give grandeur. Draw them as stacked music tracks and ask what repeats, what alternates, what is dropped in for variation, and what runs over a longer arc. Souls games feel different because respawning enemies add a try-and-die loop above the room loop and an area-boss loop above that. In farming games the seasonal loop changes the daily loop (plant more trees and you can't collect all the fruit). Players may ignore the top layers, so lower loops must stand on their own. (IGC: "What are "Game Loops"? Explained with Music!")

**The small loop must visibly and quickly feed the larger loops.** Underneath polishes "enter cave, kill, loot" but its quests, selling and upgrading are too distant and too dependent on random generation, so the game becomes "run forward and hope". List each repeating activity, how long one cycle takes and what it feeds; look for a loop that is too big, too small or unconnected. Don't leave long-term goals to chance: the player needs a way to aim at them. (IGC: "Procedural Generation, Dwarves and Immersive Simulation in "Underneath"") Individually good events that don't connect feel like a stand-up set of unrelated jokes; build a through-line and a reason to return to base. Often the fix is rescheduling existing content into a rhythm, not adding content. (IGC: "I Played 150 of Your Games; Common Problems (and Solutions!)")

**Loops are out, chains are in.** "Kill, coin, upgrade" says only that games repeat. Chains, ordered sequences where each step raises the stakes or gives meaning to the last, explain why actions matter. (IGC: "Gameplay Loops Are Out, Chains Are In")
- **Value chains:** picking up sticks is not fun; building the thing the sticks go into is. A visible destination changes how the player judges every pickup (Fallout 4's copper wiring for lights). Ask of every resource "what is this used for, and does the player know?"
- **Combo chains:** each correct step raises the stakes, so failing at step five hurts more than at step one.
- **Hidden chains:** secrets whose first link is easy to trigger by accident (Spelunky's chain to the true ending) add depth to simple controls.
- **Ritual:** celebrate the loop's beats (Dark Souls' death announcement and corpse retrieval).

**Repetition makes a game; variation that tests the core skill in new ways makes it good.** Halo's "30 seconds of fun" was meant to repeat in new contexts (weapons, vehicles, enemy mixes, enemies fighting each other). Adding enemy health or shortening a timer tests the same skill. Aim for a wobbling flow channel with spikes and downtime, not a smooth line. Be generous with variety where your genre's players care (cards, levels, unlockables). Staged production: (1) a mechanical prototype of one repeatable unit of fun, tested by players; (2) a variety prototype where you temporarily overscope to find where variety will come from and what tools you need; (3) production. (IGC: "How (and Why) to Design for "Repetition With Variety"") Vary the context around fixed verbs, like a driver on a new road. (IGC: "Game Mechanics & Systems Thinking")

**Ways to vary a mechanic that actually test skill:** introduce alone, escalate, then combine two learned mechanics (Mega Man 11's drills, then drills on moving platforms); vary room shapes so the same enemy plays differently from above; add a breather room and an optional "secret test" room that needs mastery. (GMTK: "How Mega Man 11's Levels Do More With Less") Carry one mechanic across a world with a twist per level, then finish with a high-speed climax built only from taught pieces (Rayman Legends). (GMTK: "Breaking Down the Best World in Rayman Legends") Use the A, AB, AABB ladder; recombine learned elements rather than keep introducing new ones. (IGC: "We Need to Talk About Platformers [Stream Highlights]") Change the rules the player relies on rather than the numbers: NET.CRAWL's boss cores repeat your movement; Slay the Spire enemies attack what you take for granted. (IGC: "Should You Play the NET.CRAWL Demo?") Every enemy should demand a different player verb; difficulty can rise by quantity (tests little), toughness (reaction, defence) or variety (prioritisation, spatial awareness). Pick the direction on purpose. (IGC: "Challenge & Difficulty in Game Design")

**Pace intensity, not just difficulty.** Space Invaders' accidental speed-up created the sawtooth curve: harder within a level, reset for the next with a higher baseline. (GMTK: "How Space Invaders Birthed Japanese Games") Pac-Man's scatter phases are deliberate rest; alternating attack and retreat feels natural. (GMTK: "What Pac-Man Brought to Game Design | Design Icons") Doom's unbroken high intensity made Mark quit; alternate pillars (combat, climbing, puzzles) and intensity. (GMTK: "How to Keep Players Engaged (Without Being Evil)") A promising action roguelite with no cleared-area moments physically exhausted the host after 45 minutes; subdivide into rooms where pressure stops when cleared (Isaac, Hades). (IGC: "An Indie to Rival HADES? - pro game designer reacts (feat. Some Wizards)") Players tire after 30-40 minutes, so put the difficulty hump early and drive the late game with novelty. (IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)") Swing between powerless and powerful (Pac-Man's power pellet). (GMTK: "The 100 Games That Taught Me Game Design") Power moments are release valves after tension. (GMTK: "The Design of Dead Space - Part 1")

### Technique: map the economy (taps, inventories, converters, drains, traders)

(GMTK: "How Video Game Economies are Designed")
- **Taps** (sources) steer behaviour: put rewards where you want the player to go. Doom puts health on glory kills.
- **Inventories:** cap them to force choices and stop hoarding.
- **Converters** (shops, crafting, XP): fewer currencies with many uses make harder decisions than many single-use currencies.
- **Drains** (ammo, breaking weapons, hunger, losing runes on death) slow power growth, force action and mix up strategies.
- **Traders** create arbitrage; control exploits with supply and demand or risk.
- Then look for any loop that yields free positive return (Witcher 3's cow farming).

**Feedback loops.** Positive loops (success compounds) end games faster but snowball; negative loops create comebacks but can punish doing well. Pair them: Pyre forces you to send away your strongest characters as the goal of the game. Dampen runaway loops: Call of Duty stopped killstreak rewards counting toward further streaks. Make the counter-force a goal or a narrative good, not a penalty. Consider rewarding good play with extra challenge rather than power (Donkey Kong's KONG letters unlock harder levels; DMC's score currency helps those who need it least). (GMTK: "How Games Use Feedback Loops")

**Make the core activity the best way to earn.** Don't let a side loop (smashing jars) out-earn the intended play (serving customers), or it becomes the default. Harder tasks must pay more. Value items by effort: travel, risk, rarity, required knowledge. Anchor values to one gold-standard item and tune by category, not by entry. (IGC: "How I'm Designing Accessible Progression in My Game")

**Growth should not just mean more tedium.** If a bigger shop means more manual cash collection, offer automation. Income upgrades should remove past chores. (IGC: "Finding Trash and Grinding for Cash in Arcade Shop Simulator")

### Pitfalls

- **Incremental loops as padding** (dig, sell, upgrade) without variety, secrets or story. (GMTK: "The 100 Games That Taught Me Game Design")
- **Convert-and-repeat power loops become grinding.** Fix by turning it into an optimisation puzzle, rising costs, or drains. (GMTK: "How Video Game Economies are Designed")
- **Forced pauses that flush working memory.** Long story interruptions in a build-focused game wipe the build from the player's head. (IGC: "Don't Let a Bad Story Hurt a Good Game [Stream Highlights]")

---

## 6. Dominant strategies and how to remove them

**Given the opportunity, players will optimise the fun out of a game** (Soren Johnson, quoted in several videos). You can't ask players not to reload or not to exploit; build the game so the unwanted route isn't attractive. (GMTK: "Playing Past Your Mistakes"; GMTK: "How Game Designers Protect Players From Themselves") If a loophole gives an easy win, players will use it over and over however tedious. The Swindle originally had a dominant strategy of stealing tiny amounts and leaving, thousands of times. (GMTK: "Is The Swindle the First Great Heist Game?")

**Define it precisely.** A degenerate strategy is allowed by the rules but deletes the challenge and the decisions. Reliability is the key variable: a broken build that needs rare pieces and doesn't always win is a clever plan; one you can do every run turns the game into a toy. Options need not be equal; some "wobble" in value is healthy. Avoid a set of picks you should always take. (IGC: "October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies") Even in single player, a cheese you've found spoils your fun because you can't unlearn it. (IGC: "Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07)")

### Detection tests

- **"Is there anything that would make me do something other than what I am doing now?"** Ask it during play. In a 2D action roguelite, running away and shooting was simply better than everything else, so skill became concentration, not decisions. (IGC: "An Indie to Rival HADES? - pro game designer reacts (feat. Some Wizards)")
- **"Can the player reach the goals more easily in a boring way?"** (GMTK: "How Game Designers Protect Players From Themselves")
- **Stack the strongest-looking option.** Hexagod broke when an extra-turns sundial was stacked; make such effects one-off, expensive or capped. (IGC: "I Think I Broke Hexagod? | First Impressions Stream Highlights")
- **Look for "safe repeated minimal action"** and give it to someone who will find the exploit (a journalist found The Swindle's safe loop). (GMTK: "Is The Swindle the First Great Heist Game?")
- **Look at the data.** What did winners hold, what did early deaths pick; pick rate as well as win rate. A balanced but unfun option just goes unpicked (Symmetra was redesigned). Win rate by skill bracket hides high-floor options. (GMTK: "How Games Get Balanced"; IGC: "October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies")

### Fixes, roughly in order of preference

1. **Embed the incentive in moment-to-moment mechanics.** Doom's glory kills give health, so low health sends you toward enemies instead of into cover; without such incentives players default to the safest, dullest play. (GMTK: "Finding the Fun in FPS Campaigns") Bloodborne's rally lets you regain lost health by striking back quickly. Burnout boosts from danger. (GMTK: "How Game Designers Protect Players From Themselves") Diablo 3 tried several potion fixes, learned that regeneration made players passive, and switched to enemies dropping health orbs. (GMTK: "How Game Designers Solved These 11 Problems") Tie health recovery to the verb you want; every system should point at the one fantasy. (GMTK: "The 100 Games That Taught Me Game Design")
2. **Put rewards on the floor in the fight.** Hades' drops from kills give a split-second choice: stay safe or run in. Auto-vacuumed loot removes the reason to go back in. (IGC: "An Indie to Rival HADES? - pro game designer reacts (feat. Some Wizards)"; IGC: "How to Make the Best Bullet Heaven [2 Principles, 3 Examples]")
3. **Prefer incentives to punishments, and frame them as rewards.** WoW's declining XP caused revolt; the same numbers framed as a rest bonus were accepted. (GMTK: "How Game Designers Protect Players From Themselves") Reward speed rather than punish slowness (Mario + Rabbids grades turn count against par). (GMTK: "Three Other Approaches to Turn Timers | GMTK Extra")
4. **Keep the unwanted tactic valid but not exclusive.** Cover can be countered with grenades and breakable cover; Batman is weak against guns, so stealth is better, yet a spotted player can escape. Avoid insta-fail on being spotted. (GMTK: "How Game Designers Protect Players From Themselves")
5. **Add pressure that escalates rather than ends the run.** A roguelike needs pressure to stop players scouring every corner (Spelunky's ghost, FTL's fleet, Dead Cells' timed doors). Instant death from a timer is too harsh. Mooncrash raises difficulty as you complete objectives. (GMTK: "Wait, Didn't Arkane Already Make Deathloop?") Invisible, Inc.'s Security Level adds cameras and guards every few notches, so slowness raises difficulty and creates new wrinkles instead of a fail state. XCOM: Enemy Within's self-destructing Meld canisters make failure a missed opportunity. Choose the stakes of the clock: fail state, escalation or missed reward. (GMTK: "Three Other Approaches to Turn Timers | GMTK Extra")
6. **Use a global deadline plus multipliers on risk.** The Swindle's 100-day limit means tiny scores waste the clock; ghost bonuses and thief XP that grow with survival make greed and safety conflict. Give risk a three-way outcome (success, partial failure, full failure) that always makes a story. (GMTK: "Is The Swindle the First Great Heist Game?")
7. **Counter-design content.** If testers converge on one way to play, add enemies, bosses and encounters that pressure it (Slay the Spire bosses that punish many cheap cards). Hide counters among semi-random challenges. (IGC: "October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies") Make AI counter habits: MGS V adds helmets after many headshots and floodlights if you always raid at night. (GMTK: "The 100 Games That Taught Me Game Design"; GMTK: "What Makes Good AI?")
8. **Randomness, permadeath and pool dilution.** Random drops mean the best build's pieces don't always appear; unlocking new items gradually dilutes the pool so early "best" strategies become rarer. (IGC: "October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies"; IGC: "Omelet You Cook (One More Run! ep02)") Permadeath keeps a broken synergy from becoming a permanent optimal strategy. (GMTK: "How Synergies Make Slay the Spire Fun") Make tools disappear each run, or split capabilities across characters, so players can't settle into one comfortable style. (GMTK: "Wait, Didn't Arkane Already Make Deathloop?")
9. **Give every option a counter, and make every option a counter to something.** Hard counters negate; soft counters give an edge and keep outcomes uncertain. Fix a dominant option by buffing its counters (buffs land better than nerfs). (GMTK: "How Games Get Balanced") Proportional counters let you pick a mix (70/20/10) rather than one answer. (IGC: "Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07)")
10. **Fix the specific cause with the one knob that matters.** The Halo 3 sniper kept its range, damage and one-shot kill; only time between shots changed (0.5 to 0.7 s). (GMTK: "How Game Designers Solved These 11 Problems")

### Technique: the seven balancing levers (from stealth gadgets, general to any strong tool)

Inherent limits (battery, range, cap), temporary effects (lights flicker back), limited quantity (pay for arrows; finite physical objects instead of infinite rocks), enemy counters (enforcers see through disguises), adaptive counters (helmets after headshots), special-case scenarios (a gas-filled room bans weapons), and abstract or systemic costs (alarm level rises per kill, score grade, narrative change). Goal: weapons risky, information imperfect, strategies varied. Killing everything "depopulates a level" and makes it boring. (GMTK: "The Five Types of Stealth Game Gadget - School of Stealth Part 2")

### Common dominant strategies in action games and their fixes

- **Parry dominates** (early Assassin's Creed counter-waiting): tighter window, punish misses, limit by ammo, or make parry give a stun or slow-mo instead of a kill. (GMTK: "What Makes a Good Combat System?") RE4 Remake made the knife breakable so Leon's new parry didn't make him overpowered. When you change one mechanic, rebalance the others to protect the feel: strafing was offset by more aggressive enemies. (GMTK: "Why Capcom is the King of Remakes")
- **Stun-lock:** poise/super armour, stamina, multiple attackers, unstoppable moves, break-outs. (GMTK: "What Makes a Good Combat System?")
- **One silenced tranq gun makes clever plans unnecessary** (MGS V); Hitman makes you weak in firefights; Zelda breaks weapons. (GMTK: "The Rise of the Systemic Game")
- **A free instakill undercutting a fear economy** (Callisto Protocol: scarce ammo, but free stealth kills). (GMTK: "How To Think Like A Game Designer")
- **One crafted super-weapon** (Dead Space 3) moves decisions from the battlefield to a menu and makes enemies built for tension meaningless. (GMTK: "The Design of Dead Space - Part 3")
- **Single correct answer per enemy** (Doom Eternal's weapon-specific weak points; mandatory-first targets like the Buff Totem) collapses the decision. (GMTK: "The 4 "P"s of DOOM's Amazing Combat") Resistances are good only if they force other moves. (GMTK: "What Makes a Good Combat System?")
- **Permanent meta power** inverts the difficulty curve and blurs whether skill or grind won ("did you get better, or did the game just get easier?"). Unlock variety, not strength (Gungeon's same-power guns, Nuclear Throne's different-not-stronger characters). Force proof of skill in one run: Rogue Legacy's Charon takes unspent gold; Dead Cells loses unspent cash on death. Make the game winnable with zero upgrades. (GMTK: "Roguelikes, Persistency, and Progression")
- **Snowballing mistakes** (XCOM's lost veterans replaced by rookies) cause save-scumming. Build a wide, reversible failure spectrum and small, recoverable setbacks. Aspirational rewards for perfection are fine; mechanical punishment for imperfection is not. (GMTK: "Playing Past Your Mistakes")

### Pitfalls

- **Fixing the reported symptom.** Dying Light's "weapons break too fast" was really "too many hits per zombie". Testers say "remove the net" when the racket's strings are broken. (GMTK: "How Game Designers Solved These 11 Problems"; IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)")
- **Tiny 5% nerfs** that never reach the answer: double it or halve it. (GMTK: "How Game Designers Solved These 11 Problems")
- **Balancing into sameness.** A sniper versus a shotgun is a more exciting choice than two assault rifles. (GMTK: "How Games Get Balanced")
- **Forced inefficiency to encourage variety** (Echoes of Wisdom's slow menu) may just push players to the same few favourites. (GMTK: "Can I fix Zelda's UI using Unity?")
- **Rarity labels** push players to the rarest pick over the contextually useful one. (IGC: "I Think I Broke Hexagod? | First Impressions Stream Highlights")

---

## 7. Incentives: steering behaviour toward the intended experience

**Mechanics set the emotional tone.** Far Cry 2 (jamming guns, malaria, breaking vehicles, far respawns, a fast-degrading silent sniper) feels harrowing; Far Cry 4 (fast travel, ample checkpoints, overpowered silent rifles, tagging through walls) feels like a toy box, with almost the same premise. Do a tone audit: list each mechanic's friction or generosity against the intended emotion. (GMTK: "Theme and Mechanics in Far Cry 2 and Far Cry 4"; GMTK: "10 Game Design Lessons from 10 Years of GMTK") Scarcity creates dread; a horror game with infinite ammo is an action game with scary art. (IGC: "Why is Vampire Survivors RELAXING? Flow States and Gameplay Dynamics Explained.")

**Mechanics that undermine each other send mixed signals.** Before borrowing a mechanic, ask what behaviour and feeling it will produce here: checkpoints made Alien: Isolation players careless, so saves became manual and slow. (GMTK: "How To Think Like A Game Designer") A mechanic is a part in a machine; copy it only after understanding its role in its original game. (IGC: "Game Mechanics & Systems Thinking")

**Score the behaviour you want.** Tony Hawk's multipliers reward combos, degrade repeated tricks (so you vary) and add gap bonuses (so you move around). MGS V scores accuracy, speed and rescues and penalises being spotted, rewarding stealth without punishing other styles. A score gives scalable difficulty without a menu. (GMTK: "Are Score Systems Still Relevant?") Make the core challenge match the expert experience: Assault Android Cactus's draining battery makes every player frantically kill, so a novice's panic mirrors a veteran's chain panic. (GMTK: "Are Score Systems Still Relevant?") DMC's style rank pushes variety and punishes mashing. (GMTK: "The 100 Games That Taught Me Game Design")

**Degrees of success beat pass/fail.** A base success plus a better one (grades, stars, optional strawberries) lets weaker players progress and gives stronger players a reason to replay. (IGC: "Challenge & Difficulty in Game Design") Neon White hides the leaderboard, ghost and shortcut hints behind medals so players drift into speedrunning. (GMTK: "How Neon White Lets You Speedrun Speedrunning") Hitman unlocks toys and start points for completing varied objectives, making repeated identical kills unattractive. (GMTK: "Hitman, and the Art of Repetition")

**Beware the overjustification effect.** Explicit goals and rewards can undermine intrinsic motivation: Don't Starve's quests taught players to optimise boringly and avoid risk. Prefer measures with no ceiling (personal bests, histograms), large open goals, and unexpected, low-value rewards tied to the action. (GMTK: "This Psychological Trick Makes Rewards Backfire")

**Give a non-default option a real payoff.** Stealth games usually make killing best; MGS V's Fulton lets you recruit good guards, so knocking out becomes worth the effort. (GMTK: "5 Bits of Good Game Design from 2015") Morality works when tied to resources the player already cares about, with the evil path easier or more profitable. (GMTK: "Morality in the Mechanics")

**Players stick to one style unless pushed.** Don't reward a style with tools that only help that style (a positive feedback loop); offer general upgrades, respec or incentives to switch (Hades rewards switching weapons). (GMTK: "How To Combine Video Game Genres") Assets with drawbacks (Cult of the Lamb fleeces) act as new modes, not easier play. (IGC: "Dungeon Crawling, Auto-Battling, and Game Design Minimalism in "Inventory Quest"") Tie assists to rewards (Forza reduces XP with assists on). (GMTK: "Who Gets to be Awesome in Games?")

**Signal importance by presence.** Mark of the Ninja stripped combat down so players understood fighting was not the focus. A feature's weight in the design should match its importance. (GMTK: "How Game Designers Protect Players From Themselves")

**Teach a mechanic by needing it repeatedly, not by telling.** Time Cowboy's punch-to-heal was forgotten because respawns gave no reason to use it; onboarding means structuring play so the mechanic is needed. (IGC: "Time Cowboy is Everything I Love About Boomer Shooters") A game that only tells you what to do and has you do it is a challenge, not a game; something (inference, a real decision) must fill the gap. (IGC: "4 Unpublished Horror Games For You To Poop Yourself To")

---

## 8. Systems and emergence

**Systemic means entities have inputs and outputs and react to each other by consistent, universal rules.** If one wooden object burns, all wooden objects burn; broken rules make players stop experimenting. Abstract to general stimuli (fire, piercing, explosive) rather than specific object names, so players find combinations you never planned. Make the system a little unstable (weather, AI with its own goals) so things happen without the player. Give tools that change or add entities (hack allegiance, decoys, releasing animals), not just remove them; killing is the least systemic action. (GMTK: "The Rise of the Systemic Game") Tell the goal, not the method; avoid special cases and fail states other than death. (GMTK: "The Comeback of the Immersive Sim")

**N simple systems give roughly N-squared interactions.** Spelunky's tribesman picks up a boomerang from a shop, leaves without paying, and the shopkeepers go berserk. Build a kit of toys with small, simple rules. (IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)")

**General tools create emergence; tools that act as keys for specific locks remove it.** Modern immersive sims (Dishonored, Deathloop) often hand out abilities as keys to specific doors. Mosa Lina's random tool sets over fixed levels have no intended solution, and a re-roll covers unwinnable sets. (GMTK: "A puzzle game where your tools are completely random") Ultrahand works because it is radically simple (45-degree rotation steps, snap points, a small set of powerful parts that look like familiar objects), playful, and limited only where it broke the game (perpetual motion was nerfed). (GMTK: "How Nintendo Designed Ultrahand")

**Decide where you sit on the passive-to-active spectrum.** Passive design authors the experience; active design builds a sandbox, gives toys and a goal, and gets out of the way. Systems-driven puzzles make players feel like geniuses; any ability that skips content means accepting cheese, and giving everything up front removes the pacing of new tools. Mixing modes is often best. (GMTK: "Has Zelda Changed Forever?")

**Systems must serve the design, not just exist.** A complex simulation does not automatically produce interesting play; destruction must have a purpose (remove cover, open sight lines, drop structures on enemies). (GMTK: "How Games Do Destruction") Variety of output is not variety of play: avoid "10,000 bowls of oatmeal". Generate the pacing structure first (battle, puzzle, rest, key and lock), then fill it in; guarantee contents the player must plan around (a "dairy farm" room always has milk). (IGC: "Mike Cook - Next Level: Making Games That Make Themselves (GDL ep09)") Spelunky places authored decision objects (shop, idol, damsel, altar, ghost) inside random space; each asks "what do you risk?" (GMTK: "How (and Why) Spelunky Makes its Own Levels")

**Enemy AI should be predictable in action, unpredictable in consequence.** Players enjoy predicting opponents; unpredictable "intelligent" AI removes that fun. (IGC: "Mike Cook - Next Level: Making Games That Make Themselves (GDL ep09)") Halo's grunts always flee when you sneak up, but where they go varies. Let AI use the game's systems (Breath of the Wild enemies light clubs and kick bombs) so players can exploit it indirectly. Cheat invisibly in the player's favour. (GMTK: "What Makes Good AI?") Pac-Man's ghosts each have one simple targeting rule, and the result reads as teamwork. (GMTK: "What Pac-Man Brought to Game Design | Design Icons") Utility AI (objects advertise what they satisfy; characters score adverts by need and pick among the top few, not the top one) adds content without new code and feels alive. (GMTK: "The Genius AI Behind The Sims") Couple enemy behaviours (Halo grunts panic when elites die), and add systemic wrinkles like pain chance and infighting. (GMTK: "What We Can Learn From DOOM")

**Simple rules plus readable presentation create perceived depth.** Players project meaning onto simple systems; you can fake depth with presentation. (IGC: "Mike Cook - Next Level: Making Games That Make Themselves (GDL ep09)") Give encounters non-death outcomes so enemies return changed and remember the player (Nemesis); keep dramatic events rare. (GMTK: "How the Nemesis System Creates Stories")

**Coordination over silver bullets.** Bad North's archer volleys work best on enemies pinned by pikemen; bombs and warhammers hurt your own units. Friendly fire and setup requirements make items toys to learn. (IGC: "Bad North (One More Run! ep01)") Self-created chaos with a risk dial makes players push their luck: Two-Timin' Towers' towers have friendly fire, so stronger defences make the battlefield deadlier. (GMTK: "The Best Games from GMTK Game Jam 2020")

**Implementation pattern for perks.** Give each perk its own small script on a base class with do-nothing event hooks (on hit, on kill, on reroll, on lose a life); loop over owned perks in list order so trigger order is the player's order; keep tuning data editable. Hard-coded "if has perk X" checks become spaghetti. The same pattern fits enemies and guns. (GMTK: "How I Coded the Perks in my Roguelike")

### Pitfalls

- **Systems undermined by linear missions with fail states** (GTA and Far Cry main missions). Levels should set a goal and not care how. (GMTK: "The Rise of the Systemic Game")
- **Deep systems the rest of the game never forces you to use** (Watch Dogs: Legion). (GMTK: "How Watch Dogs: Legion Generates Infinite Londoners")
- **Smartness for its own sake.** Doom 2016's hunting enemies made players back up, so they were told to hold ground and let the player push. (GMTK: "What Makes Good AI?")
- **AI that sends every unit to one target** gives all-or-nothing outcomes; spread targeting. (IGC: "Cosmic Outpost is a bug-blasting base-builder")

---

## 9. Controls and feel

**Feel is part of the mechanic; lock in the feel of whatever the player does constantly, early.** (IGC: "Game Mechanics & Systems Thinking") Nail the hit and hurt feel before adding features. (IGC: "Critters Too Cute to Kick? ("Wispy Dreams" Critical Playtest)") Each toy (the sword, picking up coins, opening a chest) must feel good by itself; no one cares about the challenge if the moment-to-moment hit doesn't. (IGC: "Your Game Must Do These 2 Things") In a game with one repeated action, players become very sensitive to its efficiency and feel, so its sound and upgrades matter most. (IGC: "2 of Your Spooky Nautical Games [Playtest Highlights]")

**Be precise but not perfect: generous to intent.** Coyote time, input buffering, corner correction, small spike hitboxes, variable jump height, capsule colliders. Casual players feel better and experts still get frame-perfect play. (GMTK: "Why Does Celeste Feel So Good to Play?"; GMTK: "How to make a good platforming character (Developing 6)") Rescue moves (Tony Hawk's board realign, Ghostrunner's slow-mo dash) soften skill barriers. (GMTK: "How to Turn Movement into a Game Mechanic")

**Responsiveness over smoothness.** Smash wind-ups snap in on the first frame after the press and transition frames are sped through. Wind-ups must clearly telegraph to both attacker and victim. (GMTK: "How a Super Smash Bros. Fighter is Designed") Cut anticipation frames in a responsive game and let animations interrupt each other on input. (GMTK: "How to make a good platforming character (Developing 6)") Anticipation sets an attack's speed and is its vulnerable window. Cancelling is a feel choice: none (Dark Souls) is committed; free (Bayonetta) is fluid but needs more aggressive enemies. Low "stickiness" (no auto-snap) makes range and positioning matter. Crunch comes from a big wind-up, a very fast strike, a few frames of hit-pause and a long recovery. (GMTK: "What Makes a Good Combat System?")

**Kinaesthetic design: the input resembles the action.** Jusant's triggers grip the left and right hands; holding is gripping. (GMTK: "How Jusant Makes Rock-Climbing More Immersive") Skate maps tricks to stick motions; Katamari's two sticks mimic pushing a ball. Design to the controller's strengths: sticks move characters and are poor at fast precise pointing. Limit deep verbs and make them repeatable. (GMTK: "Controllers Control Everything")

**Copy established control schemes unless the experiment is the fun.** Controls are muscle memory; one good scheme beats three mediocre options. Treat the 3 Cs (camera, character, controls) as a full discipline tested before anything else. In top-down games keep the camera facing one way and give strafing; keep it far enough back to see where you are going. (IGC: "Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis]") Keep familiar genre controls so players reach your novelty quickly. (IGC: "Can an Idea be TOO Unique? [I Review Your Games]")

**Reduce input load.** Mark reduced a complex scheme to one button (tap to throw, hold to aim, release to throw). (GMTK: "How to make a good platforming character (Developing 6)") Independent steering and aiming across two screens overloaded Star Fox Zero; needing an hour and a training mode to understand controls is a warning sign. (GMTK: "A Deep Dive into Star Fox Zero's Controls") Don't add buttons as a substitute for depth. (GMTK: "How Jusant Makes Rock-Climbing More Immersive") A toggle and remapping are basic accessibility; don't tie a simplified input scheme to easier rules, since motor ability has nothing to do with decision-making. (GMTK: "Making Games Better for Players with Motor Disabilities | Designing for Disability")

**Show state on the character, not only the HUD.** Celeste's hair turns blue when dash is available. (GMTK: "Why Does Celeste Feel So Good to Play?") Eyes sit on the avatar, so show ability state through animation and VFX. (IGC: "Physics-Based Platforming, Level and Character Design in "SpHero"") Signal cooldown readiness if an ability is central to mastery. (IGC: "Bad North (One More Run! ep01)")

**Juice amplifies the core, it doesn't replace it.** Screen shake, hit pause, white flash, knockback, bassy sound with rising pitch for combos, persistent evidence. Double down on what the game is about. (GMTK: "Secrets of Game Feel and Juice") The Leviathan Axe sells weight with hit-stop, the axe lodging for a few frames, a curved, visible return path and distinct rumble on catch. (GMTK: "Forging God of War's Leviathan Axe") Killing must feel like popping bubble wrap in a horde game. (IGC: "How to Make the Best Bullet Heaven [2 Principles, 3 Examples]")

**Camera is part of decision-making.** Ask what the player needs to see to decide; devs often zoom in to show off art and hide the threats. (IGC: "How to Make the Best Bullet Heaven [2 Principles, 3 Examples]"; IGC: "An Indie to Rival HADES? - pro game designer reacts (feat. Some Wizards)")

---

## 10. Finding and testing a core loop

**Your brain is a poor game simulator; build to find out.** Things that feel cool in your head often aren't fun, and good ideas come from accidents in the build. (GMTK: "How to find amazing game ideas"; GMTK: "10 Game Design Lessons from 10 Years of GMTK") A prototype is a scrappy testbed to ask "is it fun?", with stolen art, no music and no story. (GMTK: "The mistake every new game developer makes (Developing 2)")

**Prototype the unknown part first.** Implementing combat, coins or health you already know work teaches nothing; test the novel combination. (IGC: "Mixing 2 Incompatible Game Genres (Like an Idiot)"; IGC: "I Put Scary Fungus in My Game About Being a Builder Golem") The work in a mash-up is making the parts need each other (items carried across rooms make the drafting choice mean something). (IGC: "I Put Scary Fungus in My Game About Being a Builder Golem") A house you place becomes a platform you climb, so building and platforming need each other. (IGC: "Building Affordable Housing for the Meowletariat")

**Prototype two extreme builds in a fixed, handmade test space.** For a roguelike, design two very different archetypes (aggro versus control) first; extremes define the design space. (IGC: "Making a ROGUELIKE? Watch This First...")

**Follow the fun, including the "wrong" way.** If testers find an unintended approach more enjoyable (throwing trash out of windows instead of shooting it), build around it. (IGC: "Clean Twin (Indies Under the Knife)") Into the Breach followed from telegraphed attacks being the best part of an Advance Wars-like: if you know the attack, why not move? So protect static buildings; so push enemies. Bugs became cores (Rocket League's air boost, Devil May Cry's juggle). (GMTK: "The Games That Designed Themselves") Rollerdrome formalised dodge-clipping found in prototyping. (GMTK: "You Should Play Rollerdrome")

**Implement, then look for unforeseen consequences.** Ask small questions ("what if this object were immune to rewind?") and keep surprising results as rules; apply each new rule to every object; cull rules whose consequences aren't surprising or overlap. (GMTK: "How Jonathan Blow Designs a Puzzle") Open systems produce trivial answers, so the designer's job is to lock off easy answers with restrictions. (GMTK: "How Baba Is You Makes Brain Busting Puzzles") Workshop one element: sketch as many unique situations as you can that exploit its properties. (GMTK: "Making Ori and The Will of the Wisps' Best Level")

**Tune by doubling or halving.** Small tweaks assume the rule is almost right. (IGC: "Game Mechanics & Systems Thinking"; GMTK: "How Game Designers Solved These 11 Problems")

**Fresh verbs come from subtraction, reversal and constraint.**
- *Remove the genre's defining verb.* A platformer without jumping (Snake Pass: the body is both your grip and what drags you off), a shooter without guns. "Think about what the snake can't do." (GMTK: "How Snake Pass Became a Platformer Without Jumping"; GMTK: "The Best Games from GMTK Game Jam 2018")
- *Limit to one.* One tower, one jump, one bullet turns any genre into a puzzle. (GMTK: "The Best Games from GMTK Game Jam 2019")
- *Make the constraint the mechanic, not a timer bolted on.* The best "countdown" jam games used the countdown to change what you do (five finger-weapons used up, a fuse you lay yourself), not just to add pressure. (GMTK: "My Favourite Games From GMTK Game Jam 2026")
- *Flip the role* (be the enemy army, want to be spotted). (GMTK: "The Best Games from GMTK Game Jam 2023")
- *Genre DNA:* boil a genre down (FPS = line up a crosshair) and swap the metaphor. Fix a genre's problem; combine genres so each fixes the other's flaw. (GMTK: "How to find amazing game ideas"; GMTK: "How To Combine Video Game Genres")
- *SCAMPER* (Substitute, Combine, Adapt, Modify/Magnify, Put to another use, Eliminate, Rearrange/Reverse). (IGC: "The Secret to GOOD Game Ideas [Practical Ideation Methods Explained]")
- *Design by subtraction:* identify the core and remove every feature that doesn't serve it, but don't over-subtract (Ico's combat is too thin). (GMTK: "Ico, and Design by Subtraction")

**Standards and innovations.** List genre standards a fan expects and your innovations; leave out a standard only for a design reason. Roughly 60/40 in a vertical slice. No innovation means you're making a worse version of an existing game; if testers aren't excited by your innovations, swap them. (IGC: "Prototyping, Vertical Slices, and Planning a Complex Game") Keep the genre's appeal when innovating; a weird idea often puts the emphasis on the wrong thing. (IGC: "What Makes a Good Roguelike Deckbuilder? [Stream Clip]")

---

## Applying this to an action roguelite

These are concrete implications for a 3D action roguelite in Godot.

**"I can just dash and ignore the resources."** This is the degenerate-strategy test failing. Run the question "is there anything that would make me do something other than what I'm doing now?" during every playtest. Fixes from the sources, in rough order:
- Put resources physically on the floor inside the danger, never auto-vacuumed, so the arena becomes a danger map and a reward map (Hades blood gems, bullet-heaven gems).
- Make the resource refill through the verb you want. Health or ammo from close-range kills (Doom glory kills, Bloodborne rally, Hyper Light Drifter's melee-recharged gun, Rollerdrome's trick-refilled ammo).
- Give enemies orthogonal behaviours that punish one answer: projectiles that punish kiting in a straight line, chargers that punish standing still, shields that punish facing them.
- Make dash itself a versatile verb with a cost or a better timed version (a perfect dodge that grants a window, as in Rollerdrome and Vanquish; an overheat that forces a retreat plan).
- If the dash is so good that resources don't matter, the resource is not tied to anything the player needs. Find what it feeds (value chain) and make the player know.

**"Meaningless upgrades."** Upgrades must change what an action does, not add percentages. Each pick should alter how you move, aim or prioritise (fire-trail dash, poison mines on dash, a projectile that pierces, a melee that pulls). Offer one of three, situationally different. Make them hint at partners so synergies can be discovered (Body Slam logic). Characters or starting kits should each break a rule. Unlock variety, not strength, in the meta layer. Use the monkey test: if the character never changes run to run, it isn't delivering the roguelike promise.

**"An annoying countdown mechanic."** A fail-state timer reads as punishment. If you need pressure against dawdling, escalate instead (Invisible, Inc.'s security level, Spelunky's ghost that arrives late and doesn't kill instantly, Mooncrash's rising difficulty), reward speed rather than punish slowness (par grades), or use expiring opportunities (XCOM's Meld). Better still, make the constraint the verb itself, so it changes what you do rather than adding stress.

**"A Hades clone."** Copying one reference produces a clone you can't innovate on deliberately. Play ten games in the genre and compare how each handles the same element. Reduce Hades to why its features exist (room-by-room downtime, reward preview on doors, drops that pull you in) rather than its checklist. Find the one or two axes where the game is unusual and accept being merely fine elsewhere (value curve). The headline mechanic must be central to every room and enemy, with some content that can only be solved with it.

**"Not a fun video game" (turn-based planning).** Fear and careful thinking compete, as do action and long deliberation. If planning matters, put it in short bursts between action (pick-one-of-three, a pause-and-build moment), not as the main activity, and keep execution real-time to avoid plan-then-watch disconnect. Real-time elements force instinctive play and varied tempo (Nova 111).

**"Confused" and "generic."** Write the one-sentence goal-plus-actions pitch and the "but" sentence. If either needs more than one clause per part, the idea is confused. Test the mechanic in an empty room: does the core verb feel good before any content? If two halves of a mash-up don't need each other, cut one.

**Further implications:**
- **Combat budget.** Keep about seven enemy types that differ in kind; vary fights by combination and arena shape; stage encounters in waves triggered by kills or thresholds. Keep all 4 Ps live: no cover-camping, no regen-and-hide, more than two weapon answers.
- **Melee and gun together.** A melee-plus-ranged pair is a natural dual-purpose design (the Leviathan Axe state: throwing leaves you weaker up close). Tie them through a resource so the player alternates by choice, not by menu. Watch for parry or any single defensive move becoming dominant.
- **Downtime.** Use rooms that go quiet when cleared. Put the difficulty hump early and let novelty drive late runs. Spiky staircase, not a smooth ramp.
- **Loops.** The room loop must feed the run loop within seconds (visible drops, immediate picks), and the run loop must feed the meta loop with variety and knowledge, not raw power. Check each layer stands on its own.
- **Feel first.** Responsiveness over smoothness, generous input windows, hit-stop and knockback on every hit, state shown on the character. Camera wide enough to read the threat map.
- **Scale with systems, not content.** Stimulus-based rules (fire, shock, push) applied universally to enemies, props and the player give N-squared interactions from a small kit.

---

## Where the sources disagree or it depends

- **Show or hide information.** Into the Breach and Slay the Spire improved by showing enemy intent; Balatro hides its score preview for theatre; Alien: Isolation hides AI senses for fear; Reigns' exact numbers killed the story. The rule that holds: never leave something hidden but calculable. Otherwise, choose by the feeling you want: planning wants transparency, dread wants ambiguity. (GMTK: "The Power of Video Game HUDs"; GMTK: "Balatro's 'Cursed' Design Problem"; GMTK: "How Stealth Game Guards See and Hear - School of Stealth Part 1")
- **Randomness.** Input randomness supports strategy and output randomness undercuts it (GMTK), yet random setbacks like Far Cry 2's jams force improvisation (GMTK: "Playing Past Your Mistakes"). Hand-placed resources made Neon White a speedrun game where random draws made it worse. Randomness suits build variety and replay; it hurts skill-routing and puzzle "join the dots" play.
- **Friction.** Far Cry 2's annoyances serve its fantasy; Echoes of Wisdom's deliberately slow menu backfired. Derek Yu warns against smoothing every edge, since mystery and tension need some discomfort. Friction is good only when it produces decisions or the intended feeling, not busywork.
- **Fantasy given or earned.** Spider-Man's free swinging is satisfying but shallow; DOOM Eternal makes you earn power. Both exclude someone. Bayonetta's low floor and high ceiling is the usual compromise. (GMTK: "Who Gets to be Awesome in Games?")
- **Smart AI.** AI should be predictable so players can plan (GMTK, IGC), yet MGS V and Alien: Isolation adapt to stop one strategy. The reconciliation: adaptation as unlockable counters to habits, not unpredictable moment-to-moment behaviour.
- **Responsiveness versus mastery.** Celeste and Smash push for instant, forgiving response; IGC argues one-to-one controls leave nothing to learn and that quirks (drift, momentum) create mastery. Probably: responsive inputs, with momentum and physics quirks in the movement model.
- **Permanent progression.** Roguelites give every run meaning but invert the difficulty curve; pure roguelikes prove skill but feel wasteful. Unlocking variety, not power, and banking-or-losing currency are the common middle ground.
- **Constant pressure.** Vampire Survivors is constant pressure by design and relaxing; an action roguelite with no downtime exhausted players. It depends on input load: one-input games can run hot longer.
- **Parry.** GMTK treats parry as exciting but dominant-prone and lists fixes; IGC's host personally dislikes parries. Treat it as a high-risk inclusion.
- **Balance.** Perfect balance is not the goal (Smash keeps weak characters); single-player roguelikes can tolerate broken synergies because runs reset; but reliable broken builds turn the game into a toy. Rare transgressions are fun, reliable ones are degenerate.
- **One mechanic per level versus weaving many.** Nintendo's introduce-escalate-discard pattern versus Tropical Freeze and Rayman Legends weaving or carrying mechanics further. Weaving costs more design but produces surprise.

---

## Questions to ask of any design

1. What is the one verb, and is it fun in an empty room with no goals, points or art?
2. Can I state the goal and three actions in one sentence? Can I write the "but" sentence?
3. Does the core verb touch nearly every enemy, room and system? Is there content that can only be solved with it?
4. What are the second and third jobs of each element (button, resource, pickup, enemy)?
5. What do press, hold, release, double-press and press-while-moving do on the main button?
6. Could the player ignore this mechanic and still succeed? If yes, it has no depth.
7. Is depth coming from combination, timing and positioning, or from adding more things?
8. Do options differ in kind? Plot enemies and weapons on two axes; are any palette swaps?
9. Does every strength have a matching, visible cost?
10. What is the boring, reliable way to win, and what in the game makes the player do something else instead?
11. Which resource refills through the behaviour I want? Are rewards on the floor in the danger, or vacuumed to safety?
12. Do upgrades change what an action does, or only its numbers? Does the character change run to run?
13. Does each small loop feed a larger loop quickly and visibly? What is each resource for, and does the player know?
14. Where is the downtime? Is pressure escalating, or a fail-state countdown?
15. Is any number hidden but calculable? Does the player see the cause and effect of their choices?
16. Are randomness and information applied before the decision (input) or after (output)?
17. Are rules consistent and universal, so experimenting pays off? Are tools general, or keys for specific locks?
18. How does variation test the core skill differently, rather than just raising numbers?
19. Is the game generous to intent (buffers, coyote time, readable wind-ups) and is state shown on the character?
20. What does the novice do, what does the learner discover, what does the master find that the tutorial never mentions?
21. Am I prototyping the unknown part, or building known-fun systems first?
22. If I removed the genre's defining verb or limited the player to one of something, what would the game become?

---

## Sources

- GMTK: My Favourite Games From GMTK Game Jam 2026 (https://youtu.be/awegilW3DTc)
- GMTK: How I Coded the Perks in my Roguelike (https://youtu.be/n1cd1FhVAWY)
- GMTK: Has Zelda Changed Forever? (https://youtu.be/MILJzR0x3IY)
- GMTK: How Games Do Destruction (https://youtu.be/JZ9GRFD-mSc)
- GMTK: How to find amazing game ideas (https://youtu.be/0m60QbT85Tc)
- GMTK: Can I fix Zelda's UI using Unity? (https://youtu.be/e4vsgC41bYg)
- GMTK: How a Super Smash Bros. Fighter is Designed (https://youtu.be/_TjTBE9ii8k)
- GMTK: 10 Game Design Lessons from 10 Years of GMTK (https://youtu.be/Cm2_drGLGbc)
- GMTK: The 100 Games That Taught Me Game Design (https://youtu.be/gWNXGfXOrro)
- GMTK: Balatro's 'Cursed' Design Problem (https://youtu.be/zk3S3o1qOHo)
- GMTK: How Jusant Makes Rock-Climbing More Immersive (https://youtu.be/GtYDhcVTNxo)
- GMTK: A puzzle game where your tools are completely random (https://youtu.be/2ZYAew_4tsc)
- GMTK: How Nintendo Designed Ultrahand (https://youtu.be/pvOqTunOQB8)
- GMTK: The Best Games from GMTK Game Jam 2023 (https://youtu.be/tYxZ_LOlFnU)
- GMTK: The Genius AI Behind The Sims (https://youtu.be/9gf2MT-IOsg)
- GMTK: Why Capcom is the King of Remakes (https://youtu.be/baV1fTQBDyo)
- GMTK: How To Think Like A Game Designer (https://youtu.be/iIOIT3dCy5w)
- GMTK: How Neon White Lets You Speedrun Speedrunning (https://youtu.be/xi8ZT2h8z9k)
- GMTK: You Should Play Rollerdrome (https://youtu.be/xDsJgB3uzPM)
- GMTK: How Game Designers Solved These 11 Problems (https://youtu.be/rJZyPdYIbZI)
- GMTK: How To Combine Video Game Genres (https://youtu.be/H63Bqex1Urs)
- GMTK: How Video Game Economies are Designed (https://youtu.be/Zrf1cou_yVo)
- GMTK: How to make a good platforming character (Developing 6) (https://youtu.be/ep_9RtAbwog)
- GMTK: What did people think of my game demo? (Developing 5) (https://youtu.be/OyWtPQfehKc)
- GMTK: Wait, Didn't Arkane Already Make Deathloop? (https://youtu.be/UXQ6uBw2ycU)
- GMTK: The mistake every new game developer makes (Developing 2) (https://youtu.be/ZMbIvmv25u0)
- GMTK: Can we Improve Tutorials for Complex Games? (https://youtu.be/-GV814cWiAw)
- GMTK: Making Ori and The Will of the Wisps' Best Level (https://youtu.be/gIdHTL18kTU)
- GMTK: The Power of Video Game HUDs (https://youtu.be/4Bv45aPMGyI)
- GMTK: How to Turn Movement into a Game Mechanic (https://youtu.be/rlmVxrq-3Go)
- GMTK: How the Nemesis System Creates Stories (https://youtu.be/Lm_AzK27mZY)
- GMTK: How Watch Dogs: Legion Generates Infinite Londoners (https://youtu.be/oYUZp4I3ksE)
- GMTK: Who Gets to be Awesome in Games? (https://youtu.be/XSvclSkmdyY)
- GMTK: This Psychological Trick Makes Rewards Backfire (https://youtu.be/1ypOUn6rThM)
- GMTK: The Games That Designed Themselves (https://youtu.be/kMDe7_YwVKI)
- GMTK: The Best Games from GMTK Game Jam 2020 (https://youtu.be/RGeAkU2wu4o)
- GMTK: The Five Types of Stealth Game Gadget - School of Stealth Part 2 (https://youtu.be/QLWC081dDpc)
- GMTK: The 4 "P"s of DOOM's Amazing Combat (https://youtu.be/I9ZsFT_eqXY)
- GMTK: How Stealth Game Guards See and Hear - School of Stealth Part 1 (https://youtu.be/Ay-5g36oFfc)
- GMTK: The Genius of Prey's Gloo Cannon (https://youtu.be/aJ9x3AtGADM)
- GMTK: Shovel Knight's Signature Moves (https://youtu.be/8fjCKMIE1Pg)
- GMTK: The Two Types of Random in Game Design (https://youtu.be/dwI5b-wRLic)
- GMTK: How Baba Is You Makes Brain Busting Puzzles (https://youtu.be/7zLwa4bztWs)
- GMTK: What Pac-Man Brought to Game Design | Design Icons (https://youtu.be/S4RHbnBkyh0)
- GMTK: How Space Invaders Birthed Japanese Games (https://youtu.be/Jbn8IRmSq8M)
- GMTK: The Best Games from GMTK Game Jam 2019 (https://youtu.be/o-WrQ77zUvA)
- GMTK: Why Does Celeste Feel So Good to Play? (https://youtu.be/yorTG9at90g)
- GMTK: How Games Get Balanced (https://youtu.be/WXQzdXPTb2A)
- GMTK: How Synergies Make Slay the Spire Fun (https://youtu.be/terD4Bk3L_8)
- GMTK: Roguelikes, Persistency, and Progression (https://youtu.be/G9FB5R4wVno)
- GMTK: Building Better Skill Trees (https://youtu.be/wsmEuHa1eL8)
- GMTK: How Mega Man 11's Levels Do More With Less (https://youtu.be/nYxHMZX6lN8)
- GMTK: Making Games Better for Players with Motor Disabilities | Designing for Disability (https://youtu.be/Ufe0i26DGiA)
- GMTK: Does Spidey's Web-Swinging 'Make You Feel Like Spider-Man'? (https://youtu.be/DKSpE2PGJjI)
- GMTK: The Best Games from GMTK Game Jam 2018 (https://youtu.be/s2ebZXQ_J8Q)
- GMTK: Playing Past Your Mistakes (https://youtu.be/Go0BQugwGgM)
- GMTK: Forging God of War's Leviathan Axe (https://youtu.be/vwbz9gxoQFg)
- GMTK: Are Score Systems Still Relevant? (https://youtu.be/K6y9PJipfpk)
- GMTK: What Makes a Good Combat System? (https://youtu.be/8X4fx-YncqA)
- GMTK: How to Keep Players Engaged (Without Being Evil) (https://youtu.be/hbzGO_Qonu0)
- GMTK: The Rise of the Systemic Game (https://youtu.be/SnpAAX9CkIc)
- GMTK: Breaking Down the Best World in Rayman Legends (https://youtu.be/Ea6XJRqHUU4)
- GMTK: How Games Use Feedback Loops (https://youtu.be/H4kbJObhcHw)
- GMTK: How Snake Pass Became a Platformer Without Jumping (https://youtu.be/4NNPr2Ay4OM)
- GMTK: The Design Behind Super Mario Odyssey (https://youtu.be/z_KVEjhT4wQ)
- GMTK: Three Other Approaches to Turn Timers | GMTK Extra (https://youtu.be/QAVf7rb0IwM)
- GMTK: How Game Designers Protect Players From Themselves (https://youtu.be/7L8vAGGitr8)
- GMTK: Deconstructing Ori and the Blind Forest's Best Bit (https://youtu.be/VQ_KrRq4UiA)
- GMTK: The Best Games from GMTK Game Jam 2017 (https://youtu.be/yDmjt-UfybM)
- GMTK: What Makes Good AI? (https://youtu.be/9bbhJi0NBkk)
- GMTK: The Design of Dead Space - Part 3 (https://youtu.be/edcBLDNR2Ig)
- GMTK: The Design of Dead Space - Part 1 (https://youtu.be/m5A0qttazXo)
- GMTK: The Secret of Mario's Jump (and other Versatile Verbs) (https://youtu.be/7daTGyVZ60I)
- GMTK: Finding the Fun in FPS Campaigns (https://youtu.be/-Bx5t0baXhc)
- GMTK: How Event[0]'s AI Puzzle Assistant Works (https://youtu.be/bCJw4hQkPj4)
- GMTK: Nintendo - Putting Play First (https://youtu.be/2u6HTG8LuXQ)
- GMTK: The Comeback of the Immersive Sim (https://youtu.be/kbyTOAlhRHk)
- GMTK: How Games Do Health (https://youtu.be/4AEKbBF3URE)
- GMTK: Downwell's Dual Purpose Design (https://youtu.be/i5C1Uj7jJCg)
- GMTK: Hitman, and the Art of Repetition (https://youtu.be/5N4U46QOyeA)
- GMTK: A Deep Dive into Star Fox Zero's Controls (https://youtu.be/m544qfVMIPs)
- GMTK: Controllers Control Everything (https://youtu.be/VJGKDyrR8qc)
- GMTK: How (and Why) Spelunky Makes its Own Levels (https://youtu.be/Uqk5Zf0tw3o)
- GMTK: Depth, Mastery, and Vanquish (https://youtu.be/IG8LVpuzYls)
- GMTK: How Jonathan Blow Designs a Puzzle (https://youtu.be/2zK8ItePe3Y)
- GMTK: Morality in the Mechanics (https://youtu.be/6RHH7M4siPM)
- GMTK: What We Can Learn From DOOM (https://youtu.be/yuOObGjCA7Q)
- GMTK: 5 Bits of Good Game Design from 2015 (https://youtu.be/c5EcpT3O0r8)
- GMTK: Climbing in Games (https://youtu.be/lQRr3pXxsGo)
- GMTK: Ico, and Design by Subtraction (https://youtu.be/AmSBIyT0ih0)
- GMTK: 3 Lessons from a Real-time, Turn-based Game (https://youtu.be/1ythOI5yEqw)
- GMTK: Is The Swindle the First Great Heist Game? (https://youtu.be/cUbyNJKsi7E)
- GMTK: Secrets of Game Feel and Juice (https://youtu.be/216_5nu4aVQ)
- GMTK: Theme and Mechanics in Far Cry 2 and Far Cry 4 (https://youtu.be/Xm5myQWcJxc)
- IGC: How I'm Designing Accessible Progression in My Game (https://youtu.be/bTCUuNsXc1w)
- IGC: October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies (https://youtu.be/-DRkCe-6eYY)
- IGC: Oregon Trail, Keep Driving, 80 Days, Organ Trail (One More Run ep05) (https://youtu.be/2FbaFRi8s80)
- IGC: Ball x Pit (One More Run! ep04) (https://youtu.be/oLIDHoEVriE)
- IGC: Mike Cook - Next Level: Making Games That Make Themselves (GDL ep09) (https://youtu.be/s14EfGPNHFk)
- IGC: Challenge & Difficulty in Game Design (https://youtu.be/FLCet4Z7zew)
- IGC: Anna Anthropy - Rise of the Videogame Zinesters (Game Developers' Library ep08) (https://youtu.be/fDPSisWfWLk)
- IGC: Omelet You Cook (One More Run! ep02) (https://youtu.be/QV_boT8Nb5I)
- IGC: We Need to Talk About Platformers [Stream Highlights] (https://youtu.be/QvpP6j-46_k)
- IGC: Don't Let a Bad Story Hurt a Good Game [Stream Highlights] (https://youtu.be/6PD0fj2jwf0)
- IGC: Bad North (One More Run! ep01) (https://youtu.be/KtofceAFIVc)
- IGC: Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07) (https://youtu.be/RFSxLRBht14)
- IGC: Game Mechanics & Systems Thinking (https://youtu.be/nkLmjJK3vOw)
- IGC: Doc's Recommendations December 2025 (https://youtu.be/dSfGxVIS2Fs)
- IGC: Indie Game Genres & Subtractive Design (https://youtu.be/RkcmljWlvrs)
- IGC: What Makes a Good Roguelike Deckbuilder? [Stream Clip] (https://youtu.be/UzTDVqlF9rg)
- IGC: How (and Why) to Design for "Repetition With Variety" (https://youtu.be/Jqh7SVpMR1o)
- IGC: I Played 150 of Your Games; Common Problems (and Solutions!) (https://youtu.be/8bYnlOE_pl0)
- IGC: Gameplay Loops Are Out, Chains Are In (https://youtu.be/6SYX17NzNqE)
- IGC: Should You Play the NET.CRAWL Demo? (https://youtu.be/qjwfxtbcb_Y)
- IGC: I Put Scary Fungus in My Game About Being a Builder Golem (https://youtu.be/qA4IY1uk7e0)
- IGC: Building Affordable Housing for the Meowletariat (https://youtu.be/KTtKgS2TwFQ)
- IGC: Mixing 2 Incompatible Game Genres (Like an Idiot) (https://youtu.be/rxhwblfT0Cg)
- IGC: Raph Koster - A Theory of Fun (Game Developers' Library ep02) (https://youtu.be/28DZLHEH8AI)
- IGC: Time Cowboy is Everything I Love About Boomer Shooters (https://youtu.be/_kyxiTN3ajc)
- IGC: 2 of Your Spooky Nautical Games [Playtest Highlights] (https://youtu.be/kOH4hnjLJeI)
- IGC: Delightful Scifi Deckbuilding [Negative Space Stream Highlights] (https://youtu.be/zpXQT9y3NEs)
- IGC: Derek Yu - Spelunky (Game Developers' Library ep01) (https://youtu.be/-8K0bPGM2yk)
- IGC: Don't Judge a Game 'Til You See it Moving [Control Yourself!] (https://youtu.be/ZyXSNs-1EFE)
- IGC: Game Genres - a Design Perspective (https://youtu.be/3KJbYdNP5js)
- IGC: Retro Boss Rush vs Game Design Doctor [Stream Highlights] (https://youtu.be/TbClC5MjM_o)
- IGC: 4 Unpublished Horror Games For You To Poop Yourself To (https://youtu.be/73WfJvQpH70)
- IGC: I Think I Broke Hexagod? | First Impressions Stream Highlights (https://youtu.be/11dC1f_z1Mw)
- IGC: Clean Twin (Indies Under the Knife) (https://youtu.be/os3k80_zojA)
- IGC: Bloodthief: First Impressions (https://youtu.be/3SHMHnzbgbM)
- IGC: For Evelyn II: Shards of Creation (Indies Under the Knife) (https://youtu.be/8bXx538fh2U)
- IGC: Champagne (Indies Under the Knife) (https://youtu.be/8nnYW_qhWwE)
- IGC: Finding Trash and Grinding for Cash in Arcade Shop Simulator (https://youtu.be/LLJFgWsDGGk)
- IGC: This Racing Game is WHEELY Fun (https://youtu.be/TdnzmmOJ2eY)
- IGC: Prototyping, Vertical Slices, and Planning a Complex Game (https://youtu.be/atUsa3BE7t0)
- IGC: Your Game Must Do These 2 Things (https://youtu.be/rTxKsBclbxk)
- IGC: "It Consumes": a Pitch-Black Arena Shooter (https://youtu.be/HFTf9eJTlHA)
- IGC: Making a ROGUELIKE? Watch This First... (https://youtu.be/0cvu_ZyBv8g)
- IGC: Cosmic Outpost is a bug-blasting base-builder (https://youtu.be/jeLIrVzEajY)
- IGC: What are "Game Loops"? Explained with Music! (https://youtu.be/4T2Ok650IGs)
- IGC: an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes (https://youtu.be/YeIqoY_N8lA)
- IGC: How to Make the Best Bullet Heaven [2 Principles, 3 Examples] (https://youtu.be/QbYsg2hK_Wg)
- IGC: Why is Vampire Survivors RELAXING? Flow States and Gameplay Dynamics Explained. (https://youtu.be/x92QJ69ndMU)
- IGC: Can an Idea be TOO Unique? [I Review Your Games] (https://youtu.be/M25SZmZEZJQ)
- IGC: The Evolution of Deckbuilder Games (https://youtu.be/iGhIRioGrQQ)
- IGC: Strategy Game Design for Bird-Brains [UFO50: Avianos] (https://youtu.be/CcFIdvF-LfA)
- IGC: Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis] (https://youtu.be/0iso1hZeP_M)
- IGC: An Indie to Rival HADES? - pro game designer reacts (feat. Some Wizards) (https://youtu.be/GwF0SSbwqjI)
- IGC: actual Satan reacts to new city-builder. Is this Frostpunk in Hell? (https://youtu.be/g7kuSqGkTYE)
- IGC: Critters Too Cute to Kick? ("Wispy Dreams" Critical Playtest) (https://youtu.be/Ip6i-YOmhJ4)
- IGC: The Secret to GOOD Game Ideas [Practical Ideation Methods Explained] (https://youtu.be/LMOCQNcMleg)
- IGC: Procedural Generation, Dwarves and Immersive Simulation in "Underneath" (https://youtu.be/fdNG8ZGgdts)
- IGC: Physics-Based Platforming, Level and Character Design in "SpHero" (https://youtu.be/B8BrmJjyOJY)
- IGC: Dungeon Crawling, Auto-Battling, and Game Design Minimalism in "Inventory Quest" (https://youtu.be/f-dt5oc5aPs)
- IGC: Turn-Based Monster Battling, Worldbuilding and Homage in "Terra Dentium" (https://youtu.be/hG-a_7yFaHA)

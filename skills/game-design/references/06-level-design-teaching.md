# Level design, teaching and pacing

## Summary

- **Players learn by doing, not by reading.** Show a thing, let the player try it where failure is cheap, make it necessary, then test it under pressure. Fix confusion with layout, framing and feedback first. Text and hints come last.
- **Build each level or room around one idea.** Introduce it, develop it, twist it, conclude it (kishōtenketsu). Variety comes from recombining a small set of elements the player already knows, not from adding new ones.
- **Onboarding means getting the player to the fun and letting them win early,** not explaining every system. The first minutes need control fast, one clear goal and a success.
- **Structure trades guidance against discovery.** Linear stretches give pace and teaching. Open stretches give choice. The best games alternate the two (the "accordion"). Gates must be readable: put the lock near the key, make dead ends memorable, and make sure every new tool answers "where can I use it?"
- **Pace with tension and release at every time scale:** inside a fight, a room, a level, a run. Constant intensity wears players out. The quiet stretches are what make the peaks land.
- **Readability is teaching.** The camera, visual hierarchy and feedback decide what the player can perceive. A rule the player cannot see is just hidden code.
- **Watch playtesters in silence.** A designer cannot judge the clarity or difficulty of their own content.

---

## 1. Teaching without text

### Principles

**Show it, let the player try it safely, then ramp it up one notch at a time.** Half-Life 2 shows a zombie cut in half by a saw blade, puts a blade where the gravity gun can pull it free, then sends in a zombie. The player learns the gravity gun as a weapon in about ten seconds, with no words. Its puzzles add one obstacle at a time to a pattern the player already knows, such as the energy-ball-and-connector setup. In Super Mario Bros., the first mushroom bounces off a pipe and into the player, so they learn it is not an enemy. (GMTK: "Half-Life 2's Invisible Tutorial"; GMTK: "Super Mario 3D World's 4 Step Level Design")

**Introduce every threat where it cannot hurt you yet.** Half-Life 2 puts a zombie behind a fence (where it can only throw things) and a grenade-throwing zombie behind bulletproof glass. It shows a barnacle eating something before the player meets one, and places barrels nearby so the environment hints at the counter. Mario levels let a harmless enemy show how it moves before it matters, and use arcs of coins to show the timing of a jump. Axiom Verge places a harmless critter shaped like a later obstacle, so freezing it teaches the new ability. (GMTK: "Half-Life 2's Invisible Tutorial"; GMTK: "Analysing Mario to Master Super Mario Maker"; GMTK: "Bonus: Playing your Super Mario Maker Levels"; GMTK: "Getting Lost in Axiom Verge")

**Give the player a problem to solve, not an instruction to follow.** "Click here" arrows advance the game but not the player; after following them, the brain has learned nothing. Threes says "use the walls to add 1 and 2". Planet Zoo shows one fix and asks the player to fix the rest. Offworld Trading Company gives a goal list with no arrows. (GMTK: "Can we Improve Tutorials for Complex Games?"; GMTK: "How I learned Unity without following tutorials (Developing 1)")

**Telling is not onboarding. Make the mechanic necessary, and keep making it necessary.** Time Cowboy *told* players that punching heals. Respawns gave them no reason to use it, so they forgot it. Players do not keep what they have not physically done. Super Metroid locks the player in the room with a new power-up until they use it. That is a free tutorial, and the room also hints at where else the power applies. Doom's glory kills drop health, so low health pushes the player toward enemies. The healing rule is taught by need, every fight. (IGC: "Time Cowboy is Everything I Love About Boomer Shooters"; IGC: "a Beautiful Game About Firefighting Planes [The Wildfires]"; GMTK: "The World Design of Super Metroid | Boss Keys"; GMTK: "Finding the Fun in FPS Campaigns")

**Teach each thing when it becomes relevant, not up front.** Willingness to learn grows with investment: a player ten hours in will read a rule they would skip in minute one. Civilization's "inverted pyramid of decisions" starts with one choice on turn one and reaches dozens by the end, so the game teaches as it grows. Mini Metro and Animal Crossing add UI elements over time. Animal Crossing's tool wheel even has to be bought. Never explain what the screen already shows: a map with six nodes and a crown needs no "six levels, then you win". Show a resource and let the player find its use. Explain on hover. (GMTK: "Can we Improve Tutorials for Complex Games?"; IGC: "Decks & Tiles & Tactics, Oh My!"; IGC: "actual Satan reacts to new city-builder")

**Fix confusion with level design before words.** Valve made Portal's test chambers clean and white after a playtester spent half an hour on the wrong object. Metroid Prime added spotlights over morph-ball tunnels. Mark Brown's magnet puzzle stumped every tester, including two professional puzzle designers, until he put a level that taught "leave the magnet behind" before it. A visual hint (a suspicious lump) did not work. Re-ordering did. When a hint is needed, draw it (dotted lines) rather than write it. (GMTK: "Valve's 'Secret Weapon'"; GMTK: "Why do God of War's Characters Keep Spoiling Puzzles?"; GMTK: "How I polished my indie magnet puzzle game (Developing 12)")

**Players don't learn when stressed.** This is Valve's rule of thumb. Never introduce a mechanic at the end of a level over a pit (Mega Man 11's spinning tops). Rayman Legends' musical stage failed where unfamiliar creatures appeared at speed and demanded instant identification. Its sentry world succeeded because every piece in the final chase was already known. When a new area brings new enemies and powers, start it with a short, easy level. Horror games that work separate the scare moments from the thinking moments. (GMTK: "Valve's 'Secret Weapon'"; GMTK: "How Mega Man 11's Levels Do More With Less"; GMTK: "Breaking Down the Best World in Rayman Legends"; IGC: "an actual wizard plays Epic Wizardry"; IGC: "Horror Games Are Stupid (Because Maybe They Have To Be)")

**Teach even the basics that seem obvious to you.** The designer knows every rule, so "obvious" is the least reliable judgement they make. Mark Brown found testers needed teaching to ride the magnet up and to change polarity from afar. In Bloodthief a player missed one tutorial step, which locked them out of a combo that depended on it. Testers did not connect "spend a key to open a door" until a key-spending animation was added. (GMTK: "Don't make this assumption about your players (Developing 10)"; IGC: "Bloodthief: First Impressions"; IGC: "Most Steam Demos Suck; Here's Why")

**VFX, sound and animation are the teaching layer, not decoration.** A jam that banned all text was designed to show developers that what they call "juice" is how a game communicates. A play button carved into a skull still had to glow, float and shake before players saw it. Octojump fades in ink splats on landing only when they are needed, so the tutorial lives in the game's own effects. (IGC: "Make a SELF-EXPLANATORY Game"; IGC: "100 Games Without Words"; IGC: "This Puzzle Platformer Has a Unique Approach to Difficulty [Octojump]")

**Let theme, real-world knowledge and affordances do the explaining.** Spikes hurt, ice is slippery, and a zombie wearing a bucket is tougher than one wearing a cone. Theme works as a heuristic (a gun-shaped item tells you what clicking does) and as a mnemonic (it helps the player remember). In Overwatch, big silhouettes are tanks and small ones are fragile. Make a blocked door *look* blocked (rubble, welded shut), not just unresponsive. Ultrahand's parts are desk fans, skateboards and hydrants, so their use is obvious. A saw stuck in a corpse hints at a weapon. A fried enemy on a fence warns of the hazard. Don't assume players know other games' conventions, though: Total War: Troy used an hourglass for "end turn", and one player spent 40 minutes on turn one. (GMTK: "Can we Improve Tutorials for Complex Games?"; IGC: "LUDOTHEMATICS: Harmony and Dissonance in Game Design"; IGC: "Visual Communication: Why Game Art Matters"; GMTK: "How Nintendo Designed Ultrahand"; GMTK: "How Level Design Can Tell a Story")

**Keep a reference the player can return to.** Players come back after 100 days and won't replay the tutorial. Put tooltips where confusion happens (on icons and choice screens). Give keywords hover definitions (Hearthstone). Let tutorials be replayed from the menu. (IGC: "Deckbuilder Devs! Please Pay Attention"; IGC: "Decks & Tiles & Tactics, Oh My!"; GMTK: "Improving Games for Those with Cognitive Disabilities")

**Teach a new rule with a free sample.** Hitman 3's Berlin level, where the targets are hidden, offers an easy "snack target" first to teach how to identify them. It supplies information through in-world means, such as an earpiece stolen to overhear the handler. Marking every target from the start overwhelmed first-time players. (GMTK: "Making Hitman 3's Best Level")

**Turning a mechanic into a character makes it memorable.** Examples are Cappy, Navi, FLUDD and Fi. Odyssey also shows recharge in the world: a Luma pops up when the ability is ready. (GMTK: "What did people think of my game demo? (Developing 5)"; GMTK: "The Design Behind Super Mario Odyssey")

### Techniques and tests

- **Show / try safely / ramp (Half-Life 2).** For every mechanic, write down where it is shown, where it is first tried without risk, and where it is first required under pressure. If any of the three is missing, the teaching is incomplete.
- **Tutorial brackets (Mortal Kombat 11).** Split teaching into optional basics, advanced and strategy sections, and drop the player back into the game after each one. A beginner mode can be a stripped-down game with fewer systems switched on, not just a dumber AI. (GMTK: "Can we Improve Tutorials for Complex Games?")
- **The no-text drill.** Build the first minutes with no words, digits or speech. Whatever fails to communicate shows where the visuals and feedback are weak. (IGC: "100 Games Without Words"; IGC: "Make a SELF-EXPLANATORY Game")
- **The impatient-player test.** Play your tutorial as someone who skips every text box. If the game no longer makes sense, the tutorial depends on reading. (IGC: "actual Satan reacts to new city-builder")
- **The 20-minute test.** If a player can spend 20 minutes without touching the real game, the tutorial is too long. (IGC: "4 Unpublished Horror Games...")
- **The recall check.** After the tutorial, can the player say what each ability is for without reading it again? (IGC: "'It Consumes': a Pitch-Black Arena Shooter")
- **A scripted failure.** Put an unwinnable fight early in the tutorial so the player meets death and the revive rule immediately. (IGC: "UnderBoard (Indies Under the Knife)")
- **Drop-off analytics.** A tutorial is proven only by where players leave. One big drop point shows the explanation that fails. (IGC: "UnderBoard (Indies Under the Knife)")
- **Miyamoto's swapped hands.** Play with your hands swapped to feel like a novice. Also playtest with children and family. (GMTK: "Don't make this assumption about your players (Developing 10)")
- **The diegetic check.** List every piece of combat information and ask whether the game world also shows it (sound, flinch, flash), not only a bar. (IGC: "PhD Designer Reviews Your Games: Skeleton Special")

### Pitfalls

- **Wall-of-text tutorials.** It Consumes explained its pulse, overload, spells and precision fire up front. A minute of just pulsing and shooting would have taught more. *Fix:* one concept at a time, played for a minute before the next. (IGC: "'It Consumes'"; IGC: "a Beautiful Game About Firefighting Planes")
- **A tutorial that plays the game for you.** Peak flashed where each sound came from, in a game about listening. *Fix:* teach the skill step by step, then drop the player into the real version. (IGC: "4 Unpublished Horror Games...")
- **Tutorial text that doesn't match what works.** Forklift Certified said "slide the forks under the pallet", but only the slot angle worked. *Fix:* test every instruction against the actual physics. (IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified...")
- **Building the tutorial too early.** You rebuild it every time the mechanics change. *Fix:* build it last, from playtest evidence of what people actually struggle with. (IGC: "An Indie to Rival HADES?"; IGC: "Decks & Tiles & Tactics, Oh My!")
- **Over-explaining.** It tells genre veterans the game is for beginners and delays the part that makes the genre fun. *Fix:* decide who the tutorial is for. (IGC: "Decks & Tiles & Tactics, Oh My!")
- **Several prompts at once, a tutorial as hard as a real level, or failure that sends the player back to the tutorial's start.** *Fix:* sequential prompts, one-hit tutorial enemies, and a restart at the failed step. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")
- **Reusing a word that has a mechanical meaning.** In a game about light, "light" and "heavy" spells confuse. (IGC: "'It Consumes'")
- **Companions who spoil the answer before the player has looked.** *Fix:* make hints subtle, delayed, non-repeating and opt-in. (GMTK: "Why do God of War's Characters Keep Spoiling Puzzles?"; GMTK: "Zelda: The Minish Cap's dungeon design")

---

## 2. Onboarding: the first minutes

### Principles

**Hook the player on the fantasy first. Teach only what they need to reach the fun.** Onboarding is how you make the player want to continue, not a tour of every system. Violets of Amicus taught weapon degradation, inventory upgrades and menu management in its first half hour; Joe suggests delaying that system teaching "by about 400%". Into the Grid opened on a map and jargon when its combat was what sold the game. A robot golf game that opens with a long survival intro disappoints players who came for golf. (IGC: "Can We Fix a Flopped Kickstarter Game? [Violets of Amicus]"; IGC: "Into the Grid... First Impressions"; IGC: "Game vs Level Design [explained with Golf and Robots]"; IGC: "Clowns and Ghosts and Freaky Cameras!")

**Let the player win early.** A first boss that kills in three hits teaches nothing; mid-game difficulty belongs in the middle. Bias the first 5-10 minutes toward wins, then raise the challenge. Keep difficulty low for at least the first 30 seconds of a skill game: designers tune for their own mastery and make openings too frantic. In survivor-likes, an easy start lets players enjoy popping enemies and come to *value* staying alive. If it starts hard, attention goes only to not dying. Early checkpoints should be frequent and early bosses short. A good long boss can sit later. (IGC: "Clowns and Ghosts and Freaky Cameras!"; IGC: "Turn-Based Monster Battling... 'Terra Dentium'"; IGC: "Thanks for 40k Subs!!!"; IGC: "How to Make the Best Bullet Heaven"; IGC: "an actual wizard plays Epic Wizardry"; IGC: "Bullet Hell Level and UI Design... Robo-Templar"; IGC: "PhD Designer Reviews Your Games: Skeleton Special")

**Give control fast and cut friction before the core.** Keep the opening story to a couple of lines. Multiple menus, device selection and broken controller prompts all delay the first sight of the core loop. The Forgotten City opens with a short linear tour covering only where you are, what the goal is and why you care, then hands over control. (IGC: "Can We Fix a Flopped Kickstarter Game?"; IGC: "Clowns and Ghosts and Freaky Cameras!"; IGC: "Is Your RPG Actually a Single Player MMO?"; GMTK: "How The Forgotten City Creates The Perfect Mystery")

**Delay choices until the player can understand them.** Joe would rather have no decisions in the first minute than pick one of five things he doesn't understand. Slay the Spire starts with repeated Strikes and Defends plus one special card. Duplicates lower the information load, and growing from generic to specialised is itself rewarding. Count *distinct things* in the opening hand, not cards. New players pick the option with the least new information, so first choices should be low-load. Passive picks should still be worth taking, because learners default to them. (IGC: "Live Game Crit..."; IGC: "Deckbuilder Devs! Please Pay Attention"; IGC: "Death Howl [Demo]"; IGC: "'It Consumes'"; IGC: "a Beautiful Game About Firefighting Planes")

**Show the shape of what's coming.** If level one has a distinct gimmick, players expect each level to be a playset with its own twist. A second level that looks like the first gives no reason to continue. Use three kinds of progression together: visible (a tree you can see), mystery (items shown as a question mark) and surprise (rewards the player did not know existed). Make the unlock rhythm visible (finishing a section yields a new spell). Show the whole game's structure early as a promise, such as a sparse biome map. Tease locked doors. (IGC: "Live Game Crit..."; IGC: "an actual wizard plays Epic Wizardry"; IGC: "Death Howl [Demo]"; GMTK: "How to Keep Players Engaged (Without Being Evil)")

**Teach the whole activity loop in the first minutes.** Minecraft's first night (build a shelter before dark) teaches gathering, building and surviving at once. Don't make the player wait for the genre-defining thing. An auto-battler that delays the second party member delays the genre itself. (IGC: "Procedural Generation, Dwarves and Immersive Simulation in 'Underneath'"; IGC: "UnderBoard")

**Keep familiar what is not your hook. Spend tutorial time on what's new.** Genre players want the basics fast. Copy established control schemes, which are rooted in muscle memory, and deviate only when the deviation is the fun (Katamari). Raymond Loewy's MAYA principle applies: most advanced, yet acceptable. (IGC: "UnderBoard"; IGC: "Is This The Best Single Player Autobattler Yet?"; IGC: "Can an Idea be TOO Unique?"; IGC: "Why You (Probably) Shouldn't Make an Open World Game"; IGC: "Let's Talk Game Design & Art!")

**"Abilitease": open with high power, then strip it.** Symphony of the Night previews the full game and gives the player a reason to earn the power back. Prefer a limited version of this to an unwinnable opener. (GMTK: "The World Design of Castlevania: Symphony of the Night")

### Techniques

- **User-journey timeline.** Write what the player is doing and feeling at minutes 0-10, 30 and 60, and ask at each point whether they would be excited. (IGC: "Can We Fix a Flopped Kickstarter Game?")
- **The story stack.** The central fantasy sits at the bottom, the action that supports it above, and story, world and economy on top. The fantasy is the layer that should move least. Onboarding should reach it first. (IGC: "Can We Fix a Flopped Kickstarter Game?")
- **Finish your first level last (Romero).** Mario's World 1 was built last. Build the middle first, then add onboarding once you know what needs onboarding. (IGC: "Level Design Approaches for Solo Devs"; IGC: "PaperKlay Review")
- **Design for the first 3-6 minutes,** as if every player were a judge with a queue of games. (IGC: "Make a SELF-EXPLANATORY Game")

### Pitfalls

- **Starting the player next to something they cannot beat** with no hint of a future tool. *Fix:* telegraph the future tool or an alternate route. (IGC: "PhD Designer Reviews Your Games: Skeleton Special")
- **Inconsistent early runs in a procedural game.** If reaching the hub varies wildly, new players get lost or killed before they achieve anything. *Fix:* start in the safe hub, or make the first segment fixed. (IGC: "Procedural Generation... 'Underneath'")
- **Lore dumps and self-deprecating jokes before you have earned goodwill.** (IGC: "Is Your RPG Actually a Single Player MMO?")
- **A tutorial-only demo** that hints at systems but never lets the player use them. *Fix:* a vertical slice with all key systems at final quality. (IGC: "Most Steam Demos Suck; Here's Why")

---

## 3. Introducing and combining mechanics

### Kishōtenketsu: the four-step level

Koichi Hayashida's structure for Super Mario 3D World makes each stage a five-minute showcase of one concept, in four parts:

1. **Ki (introduction):** the concept appears where failure is cheap. In 3D World, pits sit over a lower floor, so falling costs no life.
2. **Shō (development):** the same concept with the safety net removed and the demands raised.
3. **Ten (twist):** the concept meets something new that changes how it works, such as a bumper enemy on the flipping platforms.
4. **Ketsu (conclusion):** a brief victory lap or final test, such as the flagpole or a boss.

Optional collectibles add further twists for skilled players. Later levels can reuse earlier concepts with confidence, because players learned them in earlier stages. Ideas can be thrown away after one level (the Goomba's shoe), which keeps the game fresh. The danger it avoids is the "hodgepodge" level, which throws several concepts at once and lets none of them mature (some Super Mario Galaxy stages). (GMTK: "Super Mario 3D World's 4 Step Level Design")

### Principles

**One central idea per level or room, explored through its variations.** Unfocused levels have no room to introduce and develop anything. List every variation of the mechanic (more of it, different heights, with a platform, with a floating enemy). Prototype them in a test room and keep the best four or five. A typical Mario level has one or two ideas. It introduces them safely, then iterates with larger gaps, tighter timing, enemies between jumps, mutated versions and fewer safety nets. (GMTK: "How to Make Your First Super Mario Maker 2 Level"; GMTK: "Analysing Mario to Master Super Mario Maker")

**Budget every mechanic three slots: teach, test, twist.** Mark Brown gave each mechanic a tutorial level, a real puzzle, then a twist or combination level drawn from a matrix of mechanic pairs. Because every level had a purpose, levels were fast to make. (GMTK: "The one thing you need to finish your game (Developing 11)")

**Weave mechanics instead of using each once, then combine them at the end.** The classic Nintendo pattern (introduce, escalate, gauntlet, discard) has downsides: short levels, a predictable structure, and running out of one-shot ideas. Donkey Kong Country: Tropical Freeze uses two to six mechanics per stage. They alternate so each one has breathing room, each has its own evolution, and they combine in surprising ways at the end. A shared theme (a forest fire, a fruit factory) holds them together and suggests new ones. Mega Man 11 introduces each stage's one or two signature mechanics, then avoids repeating them in every room. It weaves them with generic enemies, ramps their complexity across rooms of different shapes, and finally combines two mechanics the player already understands separately. (GMTK: "Donkey Kong Country: Tropical Freeze - Mario's Level Design, Evolved"; GMTK: "How Mega Man 11's Levels Do More With Less")

**Carry one mechanic across a whole world, then end with a finale built from known pieces.** Rayman Legends' sentry world gives each level a twist on the same mechanic: swim past, use a helper for cover, power up then sneak back, rearrange the level, mix with combat. Other mechanics are introduced alone, then combined with it, until a high-speed chase uses everything. Because the player recognises each element, the chase flows instead of becoming trial and error. Reusing one mechanic is also far cheaper than inventing a hundred. (GMTK: "Breaking Down the Best World in Rayman Legends")

**Build the combination ladder: A, AB, AABB.** Introduce drills, then drills with sparks, then more of both. Don't keep introducing new elements; recombine the learned ones with rising complexity. (IGC: "We Need to Talk About Platformers")

**Test the old toolkit, add the new ability, replay the old challenges transformed, then give a final exam.** The Ginso Tree in Ori and the Blind Forest tests the existing moveset first, then introduces Bash. It repeats the same kinds of challenge so the player sees how Bash changes them, combines every use in one room, and ends with an escape set piece. Bash is a great ability because it links systems: enemies and projectiles become platforms, combat tools and puzzle pieces. (GMTK: "Deconstructing Ori and the Blind Forest's Best Bit")

**Don't teach all the escalations of one element in a row.** Spread them among other elements. Ori and the Will of the Wisps layers complexity (holding down on sand, then aiming a burrow through a ball) but scatters the steps. (GMTK: "Making Ori and The Will of the Wisps' Best Level")

**Introduce new mechanics responsibly.** Mega Man 11's warnings: not at the very end of a level over a pit, not as a one-room cameo (Yamato Man's wheels), and not the same enemy in three rooms in a row (Wood Man's dog). Foreshadow later mechanics in the first half of a level so the second half has no unfair surprises. Ease off at the end of a hard level. Players have practised the start most and are tired by the end, so a new trick at the finish feels like trolling. (GMTK: "How Mega Man 11's Levels Do More With Less"; GMTK: "How to Make Your First Super Mario Maker 2 Level"; IGC: "We Need to Talk About Platformers")

**Teach enemies one at a time, then mix them.** Dead Space introduces enemies singly in the first half, as organic tutorials, then combines them in endless mixes in the second. Variety then comes from combinations, not new assets. Doom keeps its cast to about seven orthogonal enemies so the player can hold every behaviour in working memory, and varies encounters by combining types and arena shapes rather than adding bodies. Epic Wizardry introduces a handful of enemies at the start, each with a distinct behaviour, so the player builds a mental model of what to do about each. (GMTK: "The Design of Dead Space - Part 1"; GMTK: "What We Can Learn From DOOM"; IGC: "an actual wizard plays Epic Wizardry")

**Introduce the core tool early, and involve it in nearly every scenario.** Mark Brown's plan had no magnet for too many levels, which he compared to Portal with no portal gun for ten levels. Testers said his game was not "magnet-y" enough: the magnet was one equal element among many. The core mechanic must be in practically every scenario, and its variants (polarity, giant magnets, recall) should arrive early. (GMTK: "The one thing you need to finish your game (Developing 11)"; GMTK: "What did people think of my game demo? (Developing 5)")

**Prefer multi-purpose verbs. Avoid "orphaned verbs".** Mario's hat in Odyssey attacks, captures, extends jumps, acts as a platform and works switches. "When in doubt, throw your hat." Anna Anthropy's "orphaned verbs" are abilities so specific that the player forgets them before the one situation that needs them. Prey's Gloo Cannon freezes enemies, plugs hazards, builds climbable routes and moves objects, so it stays on quick-select all game. Shovel Knight's downward pogo is both attack and bounce, and the enemies and level elements are built around it. (GMTK: "The Design Behind Super Mario Odyssey"; GMTK: "The Genius of Prey's Gloo Cannon"; GMTK: "Shovel Knight's Signature Moves")

**Each new ability should change how you play, not just open a door.** Ori's drill ability was cut as not versatile enough. Every new tool should be reused several ways, so nothing is built for a single use. Choose new abilities by what complements the existing moveset. The burrow came first and the desert followed, not the other way round. (GMTK: "Making Ori and The Will of the Wisps' Best Level"; IGC: "PhD Designer Reviews Your Games: Skeleton Special")

**Make the first use obvious at the moment of acquisition. Teach later uses through the level.** Prey throws enemies at you right after you pick up the Gloo Cannon, and teaches its other uses with a half-finished Gloo staircase. Twilight Princess shows a new tool's value with enemies that are annoying without it and trivial with it. (GMTK: "The Genius of Prey's Gloo Cannon"; GMTK: "Zelda: Twilight Princess' dungeon design")

**Add abilities one at a time, and save the tool that trivialises everything for late.** Too many abilities from the start mean walls can no longer constrain the player. Portal adds things one by one. Half-Life 2's gravity gun arrives near the end. Piling new mechanics onto old ones also crowds the inputs: Ori's early moveset was more elegant than its late one. (GMTK: "Why is it so hard to make game design decisions? (Developing 3)"; GMTK: "Deconstructing Ori and the Blind Forest's Best Bit")

**Take the core mechanic away now and then.** Odyssey has areas without the hat and enemies that steal it, to test other skills. (GMTK: "The Design Behind Super Mario Odyssey")

**Reuse a level's mechanic in its boss, and keep the core decision alive there.** Mega Man 11 reuses the stage mechanic in the boss fight. Epic Wizardry's boss stops weapons cycling on pickup, which removes the game's main decision and with it the player's agency. (GMTK: "How Mega Man 11's Levels Do More With Less"; IGC: "an actual wizard plays Epic Wizardry")

**Use one-level gimmicks and drop them before they go stale.** Titanfall 2's time-travel level is the example. (GMTK: "Finding the Fun in FPS Campaigns")

**Escalate by adding rules to one core idea, not by bolting on unrelated systems.** A jam game's fuse later becomes electrified, then gains a switch trigger, and each rule opens new space. (GMTK: "My Favourite Games From GMTK Game Jam 2026")

**Know where the complexity lives: in the character or in the level.** A simple character (Shovel Knight) needs interesting levels and is dull in an empty room. A complex-movement character (Plague Knight) is expressive in an empty room but hard to control. When a move takes control away, offset it with a repeatable trajectory, control returning late in the move, cancels and recovery moves. Make states legible on the character: Celeste's hair changes colour, Downwell's reload flashes. (GMTK: "Shovel Knight's Signature Moves")

### Techniques

- **Kishōtenketsu** (above), applied to a level, a room or an encounter sequence.
- **Teach / test / twist budget** for every mechanic.
- **The puzzle matrix.** Put every mechanic along both axes and remove duplicates. Each cell is a prompt: what happens when these two meet? Play with the pair in an empty room, find a surprising interaction, then work backwards to a level where that interaction is the only solution. (GMTK: "How I make puzzles for my indie magnet game (Developing 9)")
- **The puzzle bible.** One slide per level listing the mechanics it uses. Reorder for a smooth curve and spot gaps where too many arrive at once (four new mechanics in level 4). Fill them with bridging levels. (GMTK: "How I make puzzles for my indie magnet game (Developing 9)")
- **Workshopping an element.** Take one mechanic and sketch as many unique situations as you can, alone and combined with others. Some should be impossible without it, and some should reward expert moves. (GMTK: "Making Ori and The Will of the Wisps' Best Level")
- **Room beat table (Mega Man 11).** For each room, note the gimmick, breather, secret test (an optional reward that needs mastery), mini-boss, callback (a pattern from room 5 returning in room 14) and finale. (GMTK: "How Mega Man 11's Levels Do More With Less")
- **Mario Maker ten steps.** Main mechanic, list its evolutions, introduce, ramp, find combinations, second half repeats intro-then-ramp with a combo, enemies and items, playtest, study good levels, repeat. (GMTK: "How to Make Your First Super Mario Maker 2 Level")
- **Noun-verb web.** List every noun in the game and draw the verbs that link them. A verb that applies to many nouns gives a tight design with less content. (IGC: "Bloodthief: First Impressions")
- **Verbs in the head vs on the controller.** Count perceiving, judging, choosing where to stand and what to risk. Compelling games often have few buttons and many mental actions. (IGC: "an actual wizard plays Epic Wizardry")

### Pitfalls

- **Kitchen-sink levels.** Too many ideas, all shallow. *Fix:* one or two ideas per level, carried further. (GMTK: "How Mega Man 11's Levels Do More With Less"; GMTK: "How to Make Your First Super Mario Maker 2 Level")
- **A good gimmick with no further twist** (Windowframe, Blueprint Hell). *Fix:* ask what the second idea is that changes how the first one is used. (GMTK: "The Best Games from GMTK Game Jam 2024")
- **A one-trick rule repeated across levels.** Level 2 of a look-away chaser game should change how you approach the rule (many chasers), not repeat it. (IGC: "4 Unpublished Horror Games...")
- **Mechanics that clash.** Shovel Knight's team dropped Mario-like momentum on top of a big bash because it was "too scary". (GMTK: "Shovel Knight's Signature Moves")
- **Gating moves the player expects from the start,** such as ledge grabs. (GMTK: "Building Better Skill Trees")

---

## 4. Puzzle and problem design

This matters for an action game wherever a room asks the player to *work something out*: an enemy combination, a hazard layout, a resource dilemma.

### Principles

**Make the goal obvious, so the player only wonders how.** A good puzzle comes from the game's own rules and has five parts. (1) A **catch**: two needs that seem mutually exclusive, such as standing on the button and walking to the door. (2) An **assumption**: a deliberate false lead that works the obvious way first, gives the player a starting point and focuses attention on the catch. (3) A **revelation**: a non-obvious but logical consequence of the rules that the player keeps in their toolbox. It should be easy to execute once seen and hard to see. (4) **Presentation**: few moving parts, clear feedback such as Portal's coloured lines from button to door, and impossible things that *look* impossible. (5) **Curve**: an order that builds on prior learning. (GMTK: "What Makes a Good Puzzle?")

**Diagnose weak puzzles by which part is missing.** If the conflict is too easy to resolve, the catch is missing. If players stumble into the answer, the assumption is missing. If the puzzle is just busywork, the revelation is missing. (GMTK: "What Makes a Good Puzzle?")

**Use four difficulty dials (Square Enix Montreal):** the number of possible solutions (more is easier), the number of steps (more is harder, and too many is tedious), the options available at each moment, and the prerequisite mechanics. Presentation alone can change difficulty with identical logic: Portal 2 and The Turing Test contain the same puzzle at different difficulties. (GMTK: "What Makes a Good Puzzle?")

**Design backwards from the interaction you want discovered.** Baba Is You starts from a cool interaction, then adds restrictions that each block the obvious route and push toward the next idea, so the player retraces the chain forward. Stumbling blocks should stack toward the solution, not be red herrings or busywork. Jonathan Blow makes each puzzle illustrate one surprising fact about the game's rules, so solving it means "I understand". He explores every consequence of each rule exhaustively, and cuts rules whose consequences don't surprise. (GMTK: "How Baba Is You Makes Brain Busting Puzzles"; GMTK: "How Jonathan Blow Designs a Puzzle")

**Don't add difficulty with extra steps, reset traps or decoys.** Designers assume their puzzles are too easy because they know the answers, then pad them. Mark Brown's testers found the padded levels tedious. One elegant idea per level, with a minute or two of being stuck, got the best reactions. (GMTK: "Don't make this assumption about your players (Developing 10)")

**Clutter is a symptom of a missing tool.** When a puzzle accumulates doors, lasers and boxes to plug bypasses, the cause is usually a gap in the toolbox: one mechanic that would fix it elegantly. Generic, reusable blockers help, such as a beam that stops the player but not the magnet. (GMTK: "What did people think of my game demo? (Developing 5)"; GMTK: "How I make puzzles for my indie magnet game (Developing 9)")

**Keep the rules consistent with the player's mental model.** A platform that blocks the magnet and later does not forces players to throw out their model. Two things that look the same must behave the same. (GMTK: "What did people think of my game demo? (Developing 5)"; IGC: "Live Game Crit...")

**Follow the three golden rules: clear goals, signposting, feedback.** Run several goals at once so a stuck player can work on something else. Litter clues toward the solution. Tell the player whether they are on the right track, and explain *why* an attempt fails. The fairness test is whether, after solving it, the player says "I should have figured that out". (GMTK: "Point and Click Puzzle Design")

**Never let random content supply the clue without the place to use it.** Puzzles "join the dots": find A, apply it to B. Blue Prince's random rooms can give A with no B, so the solution can't be acted on. (GMTK: "Blue Prince: Can a random puzzle game actually work?")

**Design the answer check so it doesn't give the answer away.** Multiple choice prompts the answer. Use a huge answer space, let the player initiate (Papers, Please's select-any-two-items discrepancy), and confirm only in batches (Obra Dinn confirms three correct answers at a time). (GMTK: "The 3 Types of Detective Game"; GMTK: "What Makes a Good Detective Game?")

**Use open-ended problems where many answers are fine.** Give a goal, materials, a workspace and tools, and let the player invent the solution (Zachtronics). Fixed levels with random tools (Mosa Lina) or systemic toolkits create solutions the designer never authored. If a random set can't solve the level, allow a re-roll. (GMTK: "Puzzle Solving... or Problem Solving?"; GMTK: "A puzzle game where your tools are completely random")

**Allow unintended solutions if they are clever and interesting.** Accept them if they take skill and read as a trick on the designer. Block glitchy edge-of-collision exploits. (GMTK: "What did people think of my game demo? (Developing 5)"; GMTK: "How Baba Is You Makes Brain Busting Puzzles")

### Techniques

- **Catch / Assumption / Revelation / Presentation / Curve** as a review checklist.
- **The decoy audit for riddles.** For every wrong option shown, ask whether it fits the clue better than the right one. (IGC: "4 Unpublished Horror Games...")
- **Infinite undo and instant restart.** Never make the player wait for a cycle before retrying. (GMTK: "An excellent block-pushing puzzler on an open ocean"; GMTK: "What did people think of my game demo? (Developing 5)")

### Pitfalls

- **Solutions that feel like secret tricks** (a Braid puzzle that works at only one moment). *Fix:* make the revelation follow logically from the rules so players can experiment toward it. (GMTK: "What Makes a Good Puzzle?")
- **A puzzle the player solves without understanding how.** This is a bad sign even though they progressed. (IGC: "Don't Judge a Game 'Til You See it Moving")
- **Wrong answers that send the player back to the start.** (IGC: "4 Unpublished Horror Games...")

---

## 5. Level and world structure

### Principles

**Decide where you sit between passive and active design.** In passive design the designer authors the order and the single intended solution. In active design the designer builds a sandbox, sets a goal and steps back. Each costs something. Freedom removes the pacing of a new tool per dungeon, invites cheese and can feel empty. Authorship removes the player's invention. A mix often works best: a free overworld with tight handcrafted dungeons. (GMTK: "Has Zelda Changed Forever?")

**Use the accordion: linear acts alternating with open ones.** Dark Souls and A Link to the Past alternate linear stretches (momentum) with open, branching ones (choice). Super Metroid holds the player's hand through a constrained first act, then releases them at the midpoint. Silksong goes linear, then open, then mixed, so the game never "sings one note". Start linear and clear to build confidence, with early keys opening few locks and the progress lock right next to its key. (GMTK: "The World Design of Dark Souls"; GMTK: "The World Design of Super Metroid"; GMTK: "The World Design of Hollow Knight: Silksong")

**Measure a space by meaningful content per step, not by area.** Deus Ex: Mankind Divided's few Prague blocks beat bigger empty worlds. Arkham Asylum's purpose-built space suited its stealth and combat better than its sequels' open city. Go open world only if your mechanics need a sandbox; otherwise the world is an elaborate menu. A game is an activity that happens in a place, not the place. (GMTK: "Deus Ex: Mankind Divided's Amazing Open World"; GMTK: "Batman Arkham Knight and the Scourge of Scale"; IGC: "Why You (Probably) Shouldn't Make an Open World Game"; IGC: "Become a Game Dev NECROMANCER!!!")

**Help players orient: zones, landmarks, hubs, doorways.** Split a space into distinct zones. Add big landmarks ("weenies", a Disney term) and hub-and-spoke layouts. Make sub-areas reachable through clearly identifiable doorways. Give each map one or two *unique* huge landmarks; many identical satellite dishes don't help. Break symmetry deliberately and give each wing an identity, such as coloured lighting or plants on one side. (GMTK: "The World Design of Banjo-Kazooie"; IGC: "Game vs Level Design"; IGC: "Twisted Tower Demo First Impressions"; IGC: "I Playtest Your Games [Feb 2025]")

**Limit exits per room and use thresholds.** Dishonored 2's Clockwork Mansion rule is never more than three ways in or out of a room. It divides the map into four or five zones with strong thresholds. The "door effect" lets the player forget the previous space on crossing one. (GMTK: "Dishonored 2 Devs Explain the Clockwork Mansion")

**"Snail house" plus "Swiss cheese".** Hitman levels wind a clear main path that packs a lot into a small footprint and shows everything. Then they punch holes between rooms (fences, windows, shafts, back doors) that become shortcuts for veterans. Novices walk; veterans nearly teleport, so mastery is visible. Give most rooms at least two exits, so every exit is also a choice of entrance. Layer access in tiers (public, staff, guard, elite), and don't hand out the best access first or the rest of the level is wasted. (GMTK: "Making Hitman 2's Best Level")

**Loop the world back on itself.** Dark Souls opens one-way doors and shortcuts from the far side, so the world becomes steadily more connected. The player isn't overwhelmed at the start and gains a sense of mastery as it links up. Loops also cut the walk back and can disguise a linear path (the Temple of Droplets). (GMTK: "The World Design of Dark Souls"; GMTK: "Zelda: The Minish Cap's dungeon design")

**Chunk large spaces so the player holds only one in their head. Don't break the pattern you set.** Metroid Prime 2's self-contained regions lower the memory burden. It then breaks its own rule by requiring cross-area items, and players don't think to backtrack. Keep distant callbacks for optional rewards. (GMTK: "The World Design of Metroid Prime 2: Echoes")

**Make the space itself the challenge where you can.** Zelda's "find the path" dungeons test spatial reasoning. "Follow the path" dungeons put the next step in front of you and feel like a long tutorial. Good puzzle levels would be fun with the enemies removed. Keep the level small enough to hold in your head. (GMTK: "Zelda: The Minish Cap's dungeon design"; GMTK: "Zelda: The Wind Waker's dungeon design")

**Puzzle boxes: remote effect, limited view, reversible states.** A switch whose effect happens *elsewhere* forces a mental map. A limited view forces reasoning beyond what you can see. Reversible, multi-state changes (water at three levels, a temple that flips) force intentional choices. Each state should open some paths and close others. Big state spaces stop brute force (3 chambers × 4 positions = 64 states). Putting the control in a menu, as Breath of the Wild's divine beasts do, lets players fiddle until it works. (GMTK: "How Zelda's Puzzle Box Dungeons Work"; GMTK: "The Legend of Zelda: Breath of the Wild's dungeon design"; GMTK: "Zelda: Skyward Sword's dungeon design")

**Give one space a second life.** Odyssey's Metro Kingdom transforms after a milestone. Call of Duty WWII's "Liberation" makes you defend spaces you learned earlier. Backtracking is good when the world state has changed. (GMTK: "5 Amazing Levels from 2017"; IGC: "We Need to Talk About Platformers")

**Make a level a portrait of one idea.** Fort Frolic expresses one antagonist through setting, enemies, objectives and props. Psychonauts makes each level's verbs express a character's mind. Ask of every level what it looks like, what the player does there, and what that says about the place. Echo one theme at all three scales: world, place and props. (GMTK: "Why We Remember Bioshock's Fort Frolic"; GMTK: "What Made Psychonauts Special"; GMTK: "How Level Design Can Tell a Story")

**Shape rooms for emotion, and keep space readable at a glance.** Low ceilings and narrow walls create pressure; a vista creates triumph. Change colour to mark turns. Romero's Doom rules: contrast light and dark, open and cramped. Change floor height when the texture changes. Border textures so geometry reads. If you can see outside, you can get there. Telegraph stairs from a distance, and give a vantage point before the player descends into a new room. (GMTK: "How Level Design Can Tell a Story"; IGC: "Level Design Approaches for Solo Devs")

**Separate game design from content design.** Levels test the player's grasp of mechanics as they are introduced, so you can't design them well until the mechanics are settled. Don't build "an 18-hole course before golf has been invented". Build the toolkit (enemies, traps, features) first, then arrange it. (IGC: "Game vs Level Design"; IGC: "We Need to Talk About Platformers"; IGC: "Bloodthief: First Impressions")

### Procedural levels are still level design

**Generate from authored chunks, guarantee the critical path, weight the dice.** Spelunky hand-builds room templates and stamps random variations into them. A random walk guarantees a path from entrance to exit that never needs bombs or ropes. Placement rules are weighted, not flat: gems favour enclosed spaces, enemies avoid cramped ones, and rare items are throttled. Playable beats natural-looking. (GMTK: "How (and Why) Spelunky Makes its Own Levels")

**Scatter authored decision objects through the random space.** Spelunky's shop (buy or steal, with the shopkeeper's anger lasting the run), golden idol with its boulder trap, sacrificial altar, damsel who must be carried out, and ghost that punishes lingering each ask "what do you risk?" (GMTK: "How (and Why) Spelunky Makes its Own Levels")

**Design the pacing first, then lay geometry over it.** Cyclic dungeon generation (Joris Dormans) generates a sequence of events first (battle, puzzle, rest, key and lock), the way Doom mappers drew abstract graphs, then builds rooms to fit. A room-type "alphabet" with a designed cadence (A A B A A C) guarantees every player has seen the key things by room 10. Escalate in *kind*: after a few small caves, give a big "wow" room. A deck (a fixed set in random order) guarantees a known distribution where independent rolls could give all ones. Stepping through an ordered, difficulty-rising table in random jumps gives clusters of related encounters and still ramps. (IGC: "Mike Cook - Next Level: Making Games That Make Themselves"; IGC: "This Game LOOKS cool. But What Is My Goal?"; IGC: "Live Game Crit...")

**Avoid "10,000 bowls of oatmeal."** That is Kate Compton's phrase for outputs that differ only in numbers. Each output should put the player in a different *situation*. Use guaranteed contents when players must plan around them: a "dairy farm" room always has milk. Make place types legible by name or icon so players learn patterns and plan routes. Have the map remember what was found where. Render dozens of generated samples at once to judge them. (IGC: "Mike Cook - Next Level..."; IGC: "Procedural Generation... 'Underneath'")

### Techniques

- **Dependency chart / reach graph.** Draw upgrades as diamonds, locks as squares and optional pickups as triangles. Short-and-wide means lots of branching; tall-and-thin means linear. Mark points of no return. (GMTK: "The World Design of Super Metroid"; GMTK: "The World Design of Metroid 1 and Zero Mission"; GMTK: "The World Design of Hollow Knight | Boss Keys")
- **The four dungeon questions.** Does it branch? Does the player choose the sequence? Is there backtracking? Does the player do the backtracking themselves? Mostly yes means "find the path"; mostly no means "follow the path". (GMTK: "Zelda: The Minish Cap's dungeon design")
- **Dungeon types.** *Lock-and-key* (branching, choices, backtracking), *puzzle box* (the architecture is the puzzle) and *gauntlet* (linear fights and puzzles, good when the story is a chase). (GMTK: "The Legend of Zelda: A Link Between Worlds' dungeon design"; GMTK: "Zelda: A Link to the Past's dungeon design")
- **Connection-graph check.** If every route passes through one hub with nothing in it (Prime's Magmoor), the player makes the same dull trip repeatedly. Move items or add connections. (GMTK: "The World Design of Metroid Prime")
- **Graybox, then a "beautiful corner."** Keep levels in graybox through playtesting. Test the look on one room at final quality. (IGC: "Level Design Approaches for Solo Devs"; GMTK: "How I polished my indie magnet puzzle game (Developing 12)")
- **Whole-game level table (Ed Key's Hangline).** One row per level, with columns for environment, theme, difficulty and mechanics, to check variety and flow. (IGC: "Level Design Approaches for Solo Devs")
- **Blockmesh with the shipping camera and controller.** You only know whether a space works in the closest version of the game. Set point-of-interest density with blobs first. (GMTK: "Making The Last of Us Part II's Best Level")
- **The break test.** Can a huge jump skip the obstacles? Can a normal-speed player finish? Can a failed attempt leave the level unwinnable? (GMTK: "How to Make Your First Super Mario Maker 2 Level")

### Pitfalls

- **Content before rules.** (IGC: "Game vs Level Design")
- **Beautifying before playtesting.** More objects slow iteration, and attachment makes you reluctant to change things. (IGC: "Level Design Approaches for Solo Devs")
- **Copy-paste structure** (Twilight Princess's six hub-and-wing dungeons, Elden Ring's catacombs). Players see the formula and the mystery dies. *Fix:* escalate the structure, or establish a pattern and then break it. (GMTK: "Zelda: Twilight Princess' dungeon design"; GMTK: "The World Design of Elden Ring"; GMTK: "What Makes a Game Feel Mysterious?")
- **Dead ends with nothing in them,** and keys at the end of long hallways you must walk back along. *Fix:* loops, and something small in every dead end. (GMTK: "The Legend of Zelda / Zelda II's dungeon design"; GMTK: "The World Design of Metroid Prime")
- **Sending the player far back on death.** It discourages exploration. (GMTK: "The Legend of Zelda / Zelda II's dungeon design"; GMTK: "The World Design of Hollow Knight | Boss Keys")

---

## 6. Gating: keys, locks and what opens when

### Principles

**When a player gets a new power, they should immediately know where to use it.** Make dead ends memorable. Show the goal but block it (a flooded shaft, so the gravity suit). Pair the obstacle with a hostile condition (heat rooms, so the Varia suit). Put a copy of the obstacle right next to the power-up, so its first use also recalls the others (half-pipes beside the Boost Ball). Show the next blocked obstacle right after a power-up. Don't make the target invisible (X-ray platforms) or a generic map icon. (GMTK: "The World Design of Metroid Prime")

**Keys and locks should be logically connected.** In Metroid Prime 3, unlocks happened by announcement, so the game had to tell the player where to go and they stopped forming a mental map. A blocked lava corridor plus an ice missile needs no text. Hint *where* to go, but not *how*. (GMTK: "The World Design of Metroid Prime 3: Corruption")

**Put the lock near the key, and reduce the locks per key.** This keeps the relevant information in working memory (Metroid Dread). If the lock must be far away, add fast travel or two routes. The opposite approach is valid: Hollow Knight gives each ability several places where it unlocks progress, and each key area several entrances (the Resting Grounds has four). Players can't get stuck and stumble onto progress in any direction. Choose deliberately. (GMTK: "Why You (Probably) Didn't Get Lost in Metroid Dread"; GMTK: "The World Design of Hollow Knight | Boss Keys")

**Avoid single critical locks. Keep several active.** Super Metroid's lone grapple lock is the counter-example. Offer alternate keys for one obstacle (high jump *or* ice beam) and any order for bosses. (GMTK: "The World Design of Hollow Knight | Boss Keys"; GMTK: "The World Design of Metroid 1 and Zero Mission")

**Use soft gates as well as hard ones.** A soft gate is physically open but deters early entry through difficulty, knowledge or cost: tough enemies, harsh climate, an expensive lamp, the Lost Woods maze. Zelda 1 sends you back to the start screen on death, which nudges you away from areas that are too hard. Soft gates feel like part of the world. Their cost is a flat difficulty curve: over-explorers can trivialise bosses when enemy levels are fixed. (GMTK: "The World Design of Hollow Knight | Boss Keys"; GMTK: "The Magic of the First Legend of Zelda"; GMTK: "Zelda: Breath of the Wild - An Open World Adventure"; GMTK: "The World Design of Elden Ring")

**Knowledge can be the key.** In "Metroidbrainia" games (Tunic, Outer Wilds, Toki Tori 2) the only lock is understanding. These gates can be passed any time (sequence breaks, replay), force attention and let clues combine. The risk is that a player skips vital knowledge and gets stuck. (GMTK: "What Makes a Game Feel Mysterious?"; GMTK: "Sequence Breaking with Toki Tori 2")

**Offer more keys than the gate needs.** Mario 64 needs 70 of 120 stars. Isles of Sea and Sky offers more stones than required. Metroid Prime 3's key hunt asks for 5 of 9 and can start early. Stuck players go elsewhere and return with fresh eyes, and easy and hard content coexist. Put the hardest content behind a "finish everything else" door. A Link to the Past gives five keys where two are needed, which makes the level feel bigger and the player feel like a champion solver. A hub with a door per level, one key per level and a final door needing N keys means one stuck level is never a brick wall, and N is a single number to tune. (GMTK: "The stuff no one tells you about game development (Developing 7)"; GMTK: "Super Mario's Invisible Difficulty Settings"; GMTK: "An excellent block-pushing puzzler on an open ocean"; GMTK: "The World Design of Metroid Prime 3: Corruption"; GMTK: "Zelda: A Link to the Past's dungeon design")

**Use different key types for different feelings.** From Link's Awakening: the *small key* (many keys, many locks: choose which door), the *nightmare key* (one for one), the *item* (one key for many locks: everything opens at once, and the anticipation of returning matches the excitement of the item), the *crystal switch* (many for one), and the *heavy ball* (one key you must physically carry, with movement puzzles). You can show more locked doors than keys to look complex, but the keys must cover every lock or players can soft-lock. (GMTK: "Zelda: Link's Awakening's dungeon design")

**Guarantee that the current space can be completed with current tools, and say which obstacles are solvable now.** Otherwise players assume every puzzle needs a later ability. Super Metroid locks the door so you can't leave. Blasphemous II uses one ability per obstacle type. Lock players in puzzle rooms until they are solved, so they know they already have what they need. (GMTK: "The World Design of Banjo-Kazooie"; GMTK: "Getting Lost in Axiom Verge")

**Use points of no return to cap the search space.** Slides you can't climb back up and doors that lock behind you stop the explorable area from growing with every ability. As abilities pile up, the number of rooms to check otherwise explodes; Super Metroid's Power Bomb opens 100+ rooms. Rooms that close behind the player also shrink what they must hold in memory. The price is that they deter optional exploration. (GMTK: "Why You (Probably) Didn't Get Lost in Metroid Dread"; GMTK: "The World Design of Metroid Prime")

**Gate information sparingly, and justify it in the fiction.** The Forgotten City won't let you name the culprit before you have identified suspects, so revelations arrive in a good order. Too many gates contradict an open design. (GMTK: "How The Forgotten City Creates The Perfect Mystery")

**Abilities-as-keys kill creativity. General tools create it.** Modern immersive sims often hand out abilities as keys to specific doors. Mosa Lina's general tools, paired with physics, create solutions nobody authored. (GMTK: "A puzzle game where your tools are completely random")

### Pitfalls

- **Late scavenger hunts that need the final item** (Metroid Prime 2's endgame key hunt). *Fix:* let collectibles be gathered throughout and in any order. (GMTK: "The World Design of Metroid Prime 2: Echoes"; GMTK: "The World Design of Metroid Prime")
- **Critical progress behind secrets that look identical to normal walls** (Zelda 1). *Fix:* secrets go on optional rewards. If one is ever mandatory, teach it once in a safe room. (GMTK: "The Legend of Zelda / Zelda II's dungeon design"; GMTK: "The World Design of Metroid 1 and Zero Mission")
- **A required pickup that can be missed or used up.** In Robo-Templar, running out of the secondary weapon where a section needs it is a dead end. (IGC: "Bullet Hell Level and UI Design... Robo-Templar")
- **Hidden prerequisites for the true ending** (Silksong). (GMTK: "The World Design of Hollow Knight: Silksong")

---

## 7. Guidance, exploration and secrets

### Principles

**Guide with the level, not the UI.** Players flock to the brightest thing in a dark scene. Frame the path with pillars and doorways, and use leading lines. Use motion in a still scene: birds flying off the right way, sparks, a banging door. Use a contrast colour reserved for important things (Uncharted's yellow, Mirror's Edge's red). Use mechanics as push and pull (enemies force a direction, collectibles act as breadcrumbs, ramps invite). Use sound (a TV in the distance) and weenies. Disguise arrows as props. Tilt the camera framing so the destination sits near the centre. (GMTK: "Why Nathan Drake Doesn't Need a Compass"; IGC: "Visual Communication: Why Game Art Matters")

**Breadcrumb with rewards, and make every destination pay.** Metroid Dread places missile packs, enemies and fireflies along the desired route. Breath of the Wild replaced a too-explicit tower-route plan (players felt either on rails or lost) with scattered, recognisable landmarks. Each one gives a concrete benefit (shrines for health, stables for rumours). Triangular hills hide most of the world, so each step reveals a couple of new "what's that?" choices. (GMTK: "Why You (Probably) Didn't Get Lost in Metroid Dread"; GMTK: "How Nintendo Solved Zelda's Open World Problem")

**Guidance has a price. Decide who your player is.** Dread's steering gives action players great pacing and no tedious backtracking, but navigation fans find it patronising. Metroid 1 hid the path and overwhelmed; Zero Mission over-corrected with beacons. Backtracking is rewarding when the player chooses it from memory, and a chore when a marker sends them. (GMTK: "Why You (Probably) Didn't Get Lost in Metroid Dread"; GMTK: "The World Design of Metroid 1 and Zero Mission")

**The map is a hint, not a solution.** An auto-filled map turns a dungeon into a point-to-point errand. Constant objective prompts train players to stop paying attention. Make markers optional, and design signs, landmarks and directions so the world still works with them off. The Witcher 3 with markers off has no signposts, so players get lost. (GMTK: "Zelda: Phantom Hourglass and Spirit Tracks' dungeon design"; GMTK: "The World Design of Metroid Prime 3: Corruption"; GMTK: "Following the Little Dotted Line")

**Create questions by concealing something, but limit how many are open at once.** Mystery is a curiosity gap: a locked door, unexplained rules, unexplored land. Too many open threads overwhelm (Lorelei, Banjo-Tooie's "spinning plates"). Animal Well meters its secrets out and uses one-way walls so shortcuts aren't visible from the wrong side. Layer secrets by audience: a main path for everyone, harder puzzles for enthusiasts, maddening secrets for the community. "Invisible questions" the player doesn't know to ask (illusory walls, environment puzzles) fill the world with question marks, but must be genuinely optional. (GMTK: "What Makes a Game Feel Mysterious?"; GMTK: "The World Design of Banjo-Kazooie")

**Secrets should make players feel smart, and everyone should find many.** Use visible cues (a lip, a crack, misaligned textures), not off-screen traps or random bombing. Good secrets use an advanced technique or a remembered obstacle. Loot that is worse than what the player owns undermines the reward for exploring. (GMTK: "Making Ori and The Will of the Wisps' Best Level"; GMTK: "The World Design of Metroid 1 and Zero Mission"; GMTK: "The World Design of Castlevania: Symphony of the Night"; IGC: "Level Design Approaches for Solo Devs")

**Players sweep spaces because they expect rewards. Keep that promise.** If your game teaches that corners are empty, players stop looking. Every examinable object should say something; don't place one you don't want examined. (IGC: "Level Design Approaches for Solo Devs"; IGC: "Is Your RPG Actually a Single Player MMO?")

**Prefer surprise rewards to announced ones.** Explicit quest lists in Don't Starve taught players to optimise boringly and stop when the quests ran out (the overjustification effect). Rewards that are unexpected, low-value and tied to the action are safe (Korok seeds, a coin cache on a tricky route). Measures with no ceiling (personal bests, histograms) beat thresholds. (GMTK: "This Psychological Trick Makes Rewards Backfire")

**Let players miss things.** Forcing everyone to do everything drags for some players. Make optional content truly skippable. (GMTK: "Making The Last of Us Part II's Best Level"; GMTK: "5 Amazing Levels from 2017")

**Tease what's behind locked doors.** A locked door or unsolvable puzzle seen early (The Witness, Hollow Knight's blocked paths) makes players want what is behind it, and stretches the time between drops of new content. Lead players past locked places so they remember to return. (GMTK: "How to Keep Players Engaged (Without Being Evil)"; IGC: "Twisted Tower Demo First Impressions")

**Hints: subtle, delayed, opt-in, never repeating.** Use a hint level setting, separate difficulty for combat and puzzles, paid hints (statues that reveal chests for a few rupees), or a hint pop-up after the player has been stuck for a while. Testers often don't know hints exist. Offer help when the player is "on the verge of tears", not while they are still determined. (GMTK: "Why do God of War's Characters Keep Spoiling Puzzles?"; GMTK: "Zelda: Phantom Hourglass and Spirit Tracks' dungeon design"; GMTK: "The hardest thing about finishing a game (Developing 15)"; GMTK: "Super Mario's Invisible Difficulty Settings")

### Techniques

- **The squint test.** Squint at (or blur) the screen. The critical path should be the dominant visual element. (GMTK: "Why Nathan Drake Doesn't Need a Compass"; IGC: "Bullet Hell Level and UI Design... Robo-Templar")
- **Heat maps.** Breath of the Wild's data showed an 80/20 split between rail-followers and aimless wanderers. (GMTK: "How Nintendo Solved Zelda's Open World Problem")
- **Hint-off test.** Turn hints off and check whether the design still communicates. (GMTK: "The World Design of Metroid Prime 3: Corruption")
- **Map-poking.** Open the map, check unexplored exits, and try each one. Design so this helps but doesn't trivialise. (GMTK: "The World Design of Hollow Knight: Silksong")
- **Optional lead.** Suggest a first step whose path passes key clues, with obvious off-ramps for players who want to strike out alone. (GMTK: "How The Forgotten City Creates The Perfect Mystery")

### Pitfalls

- **An always-on guide line in a confusing world** becomes the only way to play (Mirror's Edge Catalyst). (GMTK: "What Mirror's Edge Catalyst Should Have Learned From Burnout Paradise")
- **Corpse runs.** They pull players back to one spot and fight "go explore elsewhere". (GMTK: "The World Design of Hollow Knight: Silksong")
- **Pure-black areas.** Players hug walls to find exits. Give a light source or brightness control. (IGC: "This Game LOOKS cool. But What Is My Goal?")
- **A "kill all enemies" counter on a big map.** It gets worse as the last enemies get harder to find. Give goals that structure decisions. (IGC: "Clowns and Ghosts and Freaky Cameras!")

---

## 8. Pacing and rhythm

### Principles

**Alternate tension and release at every scale.** Pac-Man's ghosts switch to "scatter" on a timer: deliberate rest breaks so constant pressure doesn't wear the player out. Mario levels alternate danger zones with safe zones and raise difficulty by stretching the gaps between safe spots. Moments of power (kicking a shell through a row of enemies) act as a release valve after tension. (GMTK: "What Pac-Man Brought to Game Design"; GMTK: "Analysing Mario to Master Super Mario Maker"; GMTK: "The Design of Dead Space - Part 1")

**Use the sawtooth curve.** Difficulty rises with success inside a level, peaks at the end, then resets lower for the next level on a higher baseline. Space Invaders' aliens sped up as their numbers fell (a hardware accident the designer kept). The dip after each peak is a teaching window. (GMTK: "How Space Invaders Birthed Japanese Games")

**Constant maximum intensity exhausts.** Mark quit Doom because its unbroken high intensity wore him out. Uncharted 2 is the model for modulating intensity. Mage Keepers had constant pressure from the start, with shops inside the combat space, and Joe's hands hurt after 45 minutes. Build in rooms or zones where pressure stops once they are cleared (Isaac rooms, Hades chambers). Dread, and any tension, needs quiet stretches to build against. Dead Space 2's nonstop momentum gave variety but killed the dread. (GMTK: "How to Keep Players Engaged (Without Being Evil)"; IGC: "An Indie to Rival HADES?"; GMTK: "The Design of Dead Space - Part 2")

**Pacing has two parts: how often new ideas arrive, and how well core activities are mixed.** Titanfall 2 rotates firefights, platforming, titan fights and story beats, each testing different skills at different speeds, and throws gimmicks away before they go stale. Don't let collectibles and platforming drop the intensity from 11 to zero in a game sold on combat. (GMTK: "Finding the Fun in FPS Campaigns")

**Pace inside an encounter, too.** Doom stages arena fights in phases triggered by kills or health thresholds, so the player isn't swamped at once but is punished for ignoring the big threats. Hazelight paces intensity as a curve even in a highly varied game, and holds that depth is worthless if a mechanic only lasts five minutes: put the best ideas in and don't drag them out. (GMTK: "The 4 'P's of DOOM's Amazing Combat"; GMTK: "Making It Takes Two's Best Level")

**Feed the player novelty, teasing and anticipation.** Keep introducing new areas, mechanics and enemy types; Mario holds attention through novelty although it is mostly platforming. Tease before revealing. Give a long-term goal plus a ladder of short-term ones. Let players imagine a future power state. (GMTK: "How to Keep Players Engaged (Without Being Evil)")

**Think in nested loops of different lengths.** A game is several stacked loops: encounter (seconds to minutes), dungeon (tens of minutes), quest line (hours) and story (the whole game). Short loops give groove; long ones give grandeur. The full "30 seconds of fun" idea is to repeat the 30 seconds with variations: different environments, challenge mixes, tools, goals and stakes. Each smaller loop must visibly and quickly feed the larger ones. Players may ignore the top layers, so the lower loops must stand alone. (IGC: "What are 'Game Loops'? Explained with Music!"; IGC: "Procedural Generation... 'Underneath'")

**Vary the kind of challenge and the mode of play.** Mix reflex, problem-solving, spatial and decision challenges. Isles of Sea and Sky breaks dense puzzles with exploration. Pausing for a decision after minutes of action feels different from deciding mid-fight. (GMTK: "How to Keep Players Engaged (Without Being Evil)"; GMTK: "An excellent block-pushing puzzler on an open ocean"; IGC: "What are 'Game Loops'?")

**Shape a level as an emotional arc.** Naughty Dog's museum level builds to a high point, then contrasts it with a dark, quiet section with no enemies but fake pick-ups. Players are tense from the mere possibility of combat. Put loading and streaming breaks at calm traversal beats. (GMTK: "Making The Last of Us Part II's Best Level")

**Build deliberate quiet moments that let players stop without quitting.** In Life is Strange, Max sits down and the camera lingers until the player chooses to continue. Require a click to start the next level, so a win waits for the player the way a death screen does. (GMTK: "5 Bits of Good Game Design from 2015"; IGC: "an actual wizard plays Epic Wizardry")

**Pressure the player without a fail-state countdown.** Invisible, Inc. raises a Security Level each turn, adding cameras and guards, so slowness makes the game harder rather than ending it. Mario + Rabbids rewards finishing under par and gives fast, fun movement so speed is natural. XCOM: Enemy Within's Meld canisters self-destruct, so slowness costs an opportunity, not the mission. Choose the stakes of the clock deliberately: fail state, escalation, or a missed reward. (GMTK: "Three Other Approaches to Turn Timers")

**End strong.** A short final world ends on a high. Don't add another long, hard stretch after the player has every tool. Add transitional stages so worlds don't end on an anticlimax. Valve found Portal's most climactic moment was its *easiest* puzzle, an escape with time pressure and drama. (GMTK: "The hardest thing about finishing a game (Developing 15)"; GMTK: "Valve's 'Secret Weapon'")

**Protect set pieces.** An escape must be real gameplay with a real fail state, but should preserve the illusion: instant restart, music that continues across attempts, no checkpoints, so success is one unbroken minute. Make 60-80% of an escape readable flow and about 20% curveballs that still allow a reaction. The player should die once or twice, not ten times. Easy set pieces become pure spectacle. (GMTK: "Deconstructing Ori and the Blind Forest's Best Bit"; GMTK: "Making Ori and The Will of the Wisps' Best Level")

**Keep retries cheap.** Very short levels (Neon White's 20-30 seconds) and near-instant restarts make retrying feel fine. Place checkpoints generously early and sparsely later; a single checkpoint at the top of a gauntlet raises tension. Longer stages need more checkpoints. (GMTK: "How Neon White Lets You Speedrun Speedrunning"; GMTK: "The World Design of Dark Souls"; GMTK: "Donkey Kong Country: Tropical Freeze"; IGC: "Bloodthief: First Impressions")

### Player-chosen difficulty inside the structure

**The three pipes.** Build one critical path at average difficulty. Add optional harder content above it (risk-reward pickups, par criteria, secret exits, post-game) and optional help below it (temporary assists, skips). Players move between pipes as they play, instead of choosing a difficulty before they know their skill. Help should lapse after the stage, cost something (a bronze star) and appear only when the player is near giving up. Don't reward expert play with things that make the game easier. That is a negative feedback loop that pushes experts down; reward them with harder stages instead. (GMTK: "Super Mario's Invisible Difficulty Settings")

**Use per-level difficulty valves inside the fiction.** Octojump lets players spend ink on extra jumps or hover time. A stuck player can buy past a level without the stigma of an easy-mode switch. (IGC: "This Puzzle Platformer Has a Unique Approach to Difficulty [Octojump]")

**Make failure a spectrum, not a switch.** Many states should sit between perfect and total failure. One mistake nudges the player along the spectrum (suspicion, reflex slow-motion, retreat) and they can recover. Don't let mistakes snowball. (GMTK: "Playing Past Your Mistakes")

**Scope lives to the encounter, not the character.** Furi gives three lives per boss, so every attempt starts equal. (GMTK: "Are Lives Outdated Game Design?")

### Techniques

- **BioWare's Emotion and Intensity Charts.** Break a level into sections. Assign each a theme, an intended emotion and the environmental tricks that produce it. Plot the intended intensity, then compare it with what playtesters report. BioWare removed monsters from torchlit catacombs that were too intense for a mystery beat. (GMTK: "How Level Design Can Tell a Story")
- **Pillars-and-intensity chart.** Map each beat to a play pillar (combat, climbing, puzzle, set piece) and an intensity, and look for flat stretches. (GMTK: "How to Keep Players Engaged (Without Being Evil)")
- **Safe/danger map.** Colour a level red and green to see its difficulty rhythm. (GMTK: "Analysing Mario to Master Super Mario Maker")
- **Content timeline.** A Gantt-style chart of when each challenge appears and fades, tracking "how long since the player last saw something new" at each stage. Playtest at random points of progression. (IGC: "How I'm Designing Accessible Progression in My Game")
- **Loop-nesting table.** List each repeating activity, how long one cycle takes and what it feeds. Look for loops that are too big, too small or unconnected. (IGC: "Procedural Generation... 'Underneath'"; IGC: "What are 'Game Loops'?")

### Pitfalls

- **Unbroken intensity.** *Fix:* cleared-room calm, breather rooms, power moments after tension. (IGC: "An Indie to Rival HADES?"; GMTK: "How to Keep Players Engaged")
- **Long empty traversal between action.** (IGC: "Thanks for 40k Subs!!!"; IGC: "Become a Game Dev NECROMANCER!!!")
- **Rushed or repetitive late game** (Elden Ring; Symphony of the Night's inverted castle). (GMTK: "The World Design of Elden Ring"; GMTK: "The World Design of Castlevania: Symphony of the Night")
- **Hard fail timers that read as punishment.** (GMTK: "Three Other Approaches to Turn Timers")

---

## 9. Camera

### Principles

**The camera serves gameplay first.** When gameplay and mood conflict, gameplay wins. Choose distance by activity: wide for crowds and wide attacks, tighter for aiming, close for deliberate one-on-one fights. A close camera adds intimacy but loses peripheral vision, and the character blocks part of the screen. (GMTK: "The Challenge of Cameras")

**Camera distance changes behaviour.** With a zoomed-out camera the player felt predatory; with a close one they backed away, afraid of unseen hits. A too-close camera turns navigation into reactive "ghost train" play where things pop in and you respond. Pulling out (character at half size) restores planning. (GMTK: "The Challenge of Cameras"; IGC: "Clowns and Ghosts and Freaky Cameras!")

**Don't zoom in to show off art.** It is a common mistake in survivor-likes. Decide how much the player must see in order to decide. If one arrow carries all the navigation, the camera is probably too tight. A camera centred on the head sees less downward than upward, which makes some directions unfairly dangerous. (IGC: "How to Make the Best Bullet Heaven"; IGC: "This Racing Game is WHEELY Fun"; IGC: "What Makes a Good Twin-Stick Shooter?"; IGC: "An Indie to Rival HADES?")

**If you keep a close camera in crowd combat, compensate.** Use off-screen enemy indicators, a companion who calls out threats, lower aggression for off-screen enemies, magnetic snapping to targets to fix depth judgement, caps on juggle height, and lock-on. (GMTK: "The Challenge of Cameras")

**Prefer a dynamic camera that changes with the activity.** Tight in exploration, pulled back in fights, wider when sneaking or perched, auto-framing the current enemy (Batman: Arkham). Pull back as the player gets hurt, so they can see threats. (GMTK: "The Challenge of Cameras"; IGC: "What Makes a Good Twin-Stick Shooter?")

**Show what's ahead.** Use look-ahead in the facing or aim direction, damping or a dead zone so small moves don't jitter, and framing that biases toward key objects (checkpoints, multiple tracked objects). Don't follow every jump vertically. (GMTK: "How to Make a Good 2D Camera"; IGC: "Let's Talk Game Design & Art!")

**Pick one camera logic and keep it.** Use either a follow camera or authored fixed angles per room (old Resident Evil). Unpredictable angle jumps wreck navigation. Forced camera takeovers in first person feel jarring. In top-down games, keep the camera facing one direction and give the character strafing; tank controls feel awkward. Movement such as a boost or dash should go where the player is travelling, not where the camera points. (IGC: "Horror Games Are Stupid"; IGC: "Twisted Tower Demo First Impressions"; IGC: "Why You (Probably) Shouldn't Make an Open World Game"; IGC: "Physics-Based Platforming... 'SpHero'")

**Handle occlusion.** The camera angle hides what is between it and the player, so allow zooming out or see-through occluders. (IGC: "Live Game Crit...")

**Use framing to reduce information overload,** by showing a small part of the room at a time. Use camera movement to frame the next goal. (GMTK: "What did people think of my game demo? (Developing 5)"; GMTK: "Making The Last of Us Part II's Best Level")

**Use juice with restraint, and allow it to be turned off.** Screen shake that follows the action's direction, hit stop on kills or damage, and short zooms all help. Offer toggles for shake, head bob and motion blur, an FOV slider, and no sudden big camera moves. (GMTK: "How to Make a Good 2D Camera"; GMTK: "Improving Games for Those with Cognitive Disabilities")

### Technique

- **Widen the camera 100% and retest.** It is a cheap experiment that often reveals the game was cramped. (IGC: "This Racing Game is WHEELY Fun")

---

## 10. Readability as teaching

These points belong mainly to a readability chapter. They are here because a player cannot learn what they cannot see.

- **Decide the information hierarchy, then build the visual hierarchy to match.** Use contrast, size, colour, movement and position. The key resource gets a unique saturated colour; the player character gets a bright one. Movement is the cheapest way to get attention: count numbers up, and flash a chunk of the health bar before draining it. (IGC: "Visual Communication: Why Game Art Matters")
- **Make VFX do double duty, looking good and informing.** Give enemy projectiles one colour and pulse them between yellow and white. Make bombs blink faster as they approach detonation. A feature isn't finished until it has sound and visible in-world feedback. (IGC: "What Makes a Good Twin-Stick Shooter?")
- **Layer art by job, not by realism.** Outlines go only on things the player interacts with or must avoid. The background has lower contrast than dangers and rewards. Characters differ from the background in *colour*, not only value. Start the game in a high-contrast area, such as Hades' red-and-black on green. (IGC: "an actual wizard plays Epic Wizardry"; IGC: "Let's Talk Game Design & Art!"; IGC: "We Need to Talk About Platformers")
- **Show state on the character, not just in a corner of the HUD,** because the player's eyes are on the avatar. Use icons, not small numbers, for countable resources. Flash the screen border when a resource hits zero. (IGC: "Physics-Based Platforming... 'SpHero'"; IGC: "Bullet Hell Level and UI Design... Robo-Templar"; IGC: "What Makes a Good Twin-Stick Shooter?")
- **An enemy's silhouette should predict its behaviour.** Give each enemy a distinct silhouette, colour and sound. Keep threat warnings to two words. (IGC: "What Makes a Good Twin-Stick Shooter?"; GMTK: "What We Can Learn From DOOM")
- **Fairness is perceived.** When the player takes damage they should know what they did wrong in the last few seconds. Where something is unavoidable (an enemy spawning on top of the player), warn very prominently, and never in a colour the level already uses. (IGC: "What Makes a Good Twin-Stick Shooter?"; IGC: "an actual wizard plays Epic Wizardry")
- **"I can't tell what's going on" is a design problem, not a bug.** If the player cannot tell an unmarked control or invisible rule from a malfunction, the design has failed. (IGC: "Live Game Crit...")
- **Retest puzzle readability after art goes in.** Greyboxed puzzles read more easily than finished ones. Backgrounds must never compete with gameplay elements. (GMTK: "Why do God of War's Characters Keep Spoiling Puzzles?"; GMTK: "How I polished my indie magnet puzzle game (Developing 12)")

---

## 11. Testing whether the teaching works

- **Watch in silence.** Don't hint, don't explain, and watch hands, faces and body language more than you listen. Players think with their hands. They can say "it's clunky" but not why, and often won't report problems out of embarrassment. (GMTK: "Valve's 'Secret Weapon'"; IGC: "PhD Designer Reviews Your Games: Skeleton Special"; IGC: "Physics-Based Platforming... 'SpHero'")
- **Treat problems as real and proposed solutions as noise.** Testers lack your constraints. (GMTK: "Valve's 'Secret Weapon'")
- **Use fresh testers for anything that relies on discovery.** A hint spoils the test, and the designer can't test their own puzzles. (GMTK: "What did people think of my game demo? (Developing 5)"; IGC: "PhD Designer Reviews Your Games: Skeleton Special")
- **Test with the target audience.** Hardcore FPS testers wanted a harder GLaDOS fight, but the real audience wanted slow and cerebral. Puzzle experts were the wrong judges of a gentle puzzle game. Serve the hardcore through optional content. (GMTK: "Valve's 'Secret Weapon'"; GMTK: "Don't make this assumption about your players (Developing 10)")
- **Test early and often, with a goal.** Fix the known problems first, or testers just repeat them. Valve tested weekly. (GMTK: "Valve's 'Secret Weapon'"; IGC: "Most Steam Demos Suck; Here's Why")
- **Use a quick test for casual-facing action games:** can someone play while holding a conversation? (IGC: "What Makes a Good Twin-Stick Shooter?")
- **Watch for comprehension in a skill game:** after two attempts, can the player tell how to get better? (IGC: "Can an Idea be TOO Unique?")
- **Rebuild a level from scratch once you know what it is.** First drafts are full of discovery fluff. (GMTK: "Don't make this assumption about your players (Developing 10)")

---

## Applying this to an action roguelite

The game is a 3D action roguelite in Godot, built around rooms and combat with run-based progression. These are concrete implications.

**1. Treat every room as a small kishōtenketsu.** Each combat room should have one idea: an enemy, a hazard, an arena shape, or a pressure on a resource. Inside the room: an introduction (the first enemy of the type arrives alone, or the hazard fires harmlessly once), development (more of it, with the safety removed), a twist (combined with a second known element or an arena feature) and a conclusion (a last wave, or a release-valve moment of power). A room that is "eight mixed enemies in a box" has no idea, and reads as generic.

**2. Write the run as Rayman's world, not as a hodgepodge.** A biome or floor can carry one signature mechanic (a hazard type, an enemy family, an arena feature) through several rooms. Each room varies it and combines it with known elements, and the floor ends in a boss or finale built from the pieces the player now recognises. Reuse the floor's mechanic in the boss, and keep the core decision alive there: if the game's identity is a resource tension, the boss must not remove it.

**3. Make the core resource loop necessary from the first room. Don't explain it.** If the player's verbs depend on each other (for example a scarce resource refilled by a different action), the first rooms should make the refill *needed*, not described. The Time Cowboy failure, a mechanic told once and never required, is exactly the "I can just dash and ignore the resources" rejection. Doom's "resource piñata" enemies and Hades' floor pickups pull players into the fight. Auto-collecting loot removes that decision and invites kiting (Mage Keepers). Run the degenerate-strategy check during playtests: "is there anything that would make me do something other than what I am doing now?"

**4. Teach enemies one at a time, then mix.** Keep the cast small (around seven at once, Doom's rule) and orthogonal, each demanding a different verb. A new enemy appears first where it cannot hurt much (a single one, behind a hazard, or with a slow wind-up). Its combinations come later. Run Mega Man 11's warnings against the room sequence: no new enemy introduced in a finale over a pit, no one-room cameos, and not the same new enemy three rooms in a row.

**5. The first room and the first 30 seconds are for winning.** The player should feel competent before being challenged. The first room should teach the core verb against a weak enemy with juicy feedback, then show a glimpse of the twist that is coming. Romero's rule says build the first level last. The current "one great room first" approach is compatible if that room is treated as a vertical slice of the core loop, not as the tutorial. Write the onboarding rooms after the mid-run rooms work.

**6. Generate procedurally from authored rooms, with designed cadence.** Hand-author room chunks. Generate a *pacing sequence* first (fight, fight, elite, breather, shop, fight, mini-boss) from a room-type alphabet with a cadence such as A A B A A C, and fit rooms to it. Use a deck, not independent rolls, so every run shows the key room types by a given depth. Step through an ordered, difficulty-rising table in random jumps so related rooms cluster and difficulty still ramps. Check for the oatmeal problem: two runs should put the player in *different situations*, not just different numbers.

**7. Room choice should carry partial information.** Hades shows the reward and hides the challenge; Slay the Spire shows the challenge and hides the reward. Partial information is what makes the door choice interesting. Make room types legible by icon so players learn and plan routes.

**8. Build downtime into the structure.** A cleared room should go quiet, and pressure stops. Put a breather, a shop or a choice between intense rooms. Use a sawtooth: each floor starts easier than the last floor's peak, on a higher baseline. Break action with a decision moment. Constant pressure narrows the audience and physically tires players.

**9. Pressure without a countdown.** If the design wants urgency, prefer escalation (threat level rising over time adds enemies or hazards), par rewards (bonus for speed) or expiring opportunities (a pickup that decays) to a fail-state timer. This directly addresses the "annoying countdown mechanic" rejection.

**10. Teach across runs with an inverted pyramid.** Early runs should have fewer systems and fewer, simpler choices. Start with duplicate, basic options (Slay the Spire's Strikes and Defends) and unlock complexity over runs. Count *distinct* things on screen and in the choice panel. Don't offer a pick of three things the player can't yet understand. Upgrades should change behaviour (a fire-trail dash, a new toy), not add percentages, or they are "meaningless upgrades". They should also be scarce enough that you can't get them all; otherwise there is no choice.

**11. Use the three pipes inside the run.** The critical path is average difficulty. Optional elite rooms, risky pickups and challenge rooms that need mastery of the floor's mechanic make up the top pipe. A temporary, costed assist that lapses (an in-fiction valve like Octojump's ink) makes up the bottom pipe. Don't reward expert play with items that make the run easier forever; reward it with harder, more interesting content.

**12. Camera: wide enough to plan, dynamic in fights.** In a 3D action roguelite the camera decides whether the player is planning or reacting. Default wide enough to see threats before they hit. Pull back in big fights and when the player is hurt. Add off-screen indicators if it can't be wider. Never zoom in to show off art. Make dash direction follow movement, not the camera. Widen it 100% once and retest.

**13. Make every new enemy and tool teach through VFX and sound.** Silhouette predicts behaviour. Projectiles share one colour that is never used for anything harmless. Wind-ups read at a glance. Resource state shows on the character, not only in the HUD. A feature isn't done until it has sound and in-world feedback. Run the no-text drill on the first three rooms.

**14. Knowledge as progression across runs.** Hitman and Neon White show that repetition can build expertise and still be fun if rooms have depth (alternate routes, Swiss-cheese shortcuts in arenas, risk-reward objects). Spelunky shows that if the player can memorise exact layouts, their decisions become rote. Use authored chunks with randomised specifics: the player masters the *rules* and still has to *read* each room.

**15. Playtest silently, with fresh players, at random points of progression.** Your playtester's play is the verdict. Before showing a build, run the 30-second test, the recall check and the degenerate-strategy check on yourself.

---

## Where the sources disagree or it depends

- **Win early vs lose early.** Joe repeatedly says the first minutes should be wins. Yet Zelda 1 withholds the sword, Breath of the Wild lets an hour-one centaur crush you to show the world is dangerous, and Souls games open with unwinnable fights. Joe's own resolution is that hard openers work for franchises with built-in audiences, and early defeat works when it is *optional* (BotW) rather than the mandatory first experience. A new IP's demo should lean toward wins.
- **One idea per level, weaving, or one idea per world.** 3D World throws ideas away after one stage, which keeps it fresh. Tropical Freeze weaves several per stage for surprise. Rayman Legends carries one through a whole world for mastery and a big finale. These are three valid tools. The choice depends on whether you need freshness, surprise or depth, and on how much content you can afford.
- **Guidance vs getting lost.** Metroid Dread's guidance gives great pacing and suits action players. Axiom Verge, Metroid 1 and Super Metroid fans argue that finding your own way is the reward. Mark's position is that guidance has a price and you must choose your player. Even "freedom" games steer invisibly (Her Story's five-result limit, BotW's triangle rule).
- **Random vs hand-placed.** Spelunky says randomness forces mechanical mastery and makes decisions meaningful. Neon White found random card draws ruined a skill game, and hand-placed breadcrumbs made it work. Hitman finds deep fun in repeating a fixed level. Which fits depends on whether the fun is *reading* a situation or *perfecting* a route.
- **Teach everything up front vs teach when relevant.** Blow teaches all elements early with easy puzzles, then makes later puzzles only about consequences. Most other sources say introduce each thing when it is relevant. These reconcile: "up front" for Blow means in the first stretch of *play*, through puzzles, never text.
- **Hints.** Valve adds hints when playtests demand them. GMTK's God of War and Minish Cap videos argue that over-hinting removes the "aha" and that AAA risk-aversion goes too far. The common ground: layout first, hints last, opt-in, delayed and non-repeating.
- **Over-explaining vs under-explaining.** Joe warns that long tutorials tell the hardcore audience the game is for beginners. He also criticises games that don't explain how to collect currency. Complexity timing depends on the audience: the zoo game's one-rule-per-level pace suited mobile players but under-served board gamers.
- **Responsive controls vs quirks.** Celeste prizes tight, generous controls. Joe suggests one-to-one responsiveness can leave nothing to master, and that slight unruliness (a drifting chair, a toy-like character) is a skill to learn. The answer depends on whether mastering the avatar *is* the game.
- **Stress and learning.** "Players don't learn when stressed" argues for teaching in calm. Dark Souls' local design deliberately disrupts the ideal calm fight with ambushes and snipers, and players learn by dying. The reconciliation: teach the rule calmly, then test it under stress.
- **Fast travel and convenience.** Dark Souls argues that no fast travel builds spatial memory and that late fast travel breaks the world into levels. Other sources urge cutting backtracking with loops, fast travel and teleports out after bosses. Backtracking is good only when the *decision* to return is the player's and the walk is short or changed.
- **Readability vs noise.** Most sources demand clean visual hierarchy. Joe notes that some visual noise in an action game makes focus part of the skill. Readability should be the default; deliberate noise is a difficulty lever, not an excuse.
- **Unintended solutions.** Accept clever ones (Baba Is You, Prey, Hollow Knight's skips). Block cheap or glitchy ones (Mark's magnet game). Prey's ceilings show you can decide in advance how much freedom a space tolerates.
- **Build the first level last vs build one great room first.** Romero says build the middle first and the opening last. Many small teams start with one polished room. Treat that room as the "beautiful corner" or vertical slice, not the onboarding, and these agree.

---

## Questions to ask of any design

1. For each mechanic: where is it shown, where is it first tried safely, and where is it first *required* under pressure?
2. What is the one idea of this room or level? Can I name its introduction, development, twist and conclusion?
3. Is any new element introduced under high pressure, at the end of a level, or as a one-room cameo?
4. Which elements in this room does the player already know, and which one is new? Is there more than one new thing?
5. Could a player who skips every text box still play this correctly?
6. In the first 30 seconds and the first 5 minutes, does the player win something, and do they see the fun the game is selling?
7. Are there choices on screen the player can't yet understand? Could they wait?
8. Is the core resource loop *needed* in normal play, or can a player ignore it (by dashing, kiting or hiding)? What pulls them back into the fight?
9. When the player gets a new tool, do they immediately know where to use it?
10. Is every gate readable, with the lock near its key or memorable, and solvable with what the player has now?
11. Where are the quiet moments? Draw the intensity curve. Is there a flat stretch, or nonstop maximum?
12. Is urgency created by a fail-state timer? Could escalation, a par reward or an expiring opportunity do it instead?
13. Does the next level, room type or biome look and play differently from this one? Would a player see that coming?
14. Can the camera show every threat that can hurt the player before it hits? Is it tight only to show off art?
15. When the player takes damage, can they say what they did wrong in the last few seconds?
16. Does each enemy's silhouette, colour and sound predict its behaviour? Can a room be read at a glance?
17. In procedural content, does every run guarantee the key experiences by a given depth? Do two runs produce different situations or just different numbers?
18. Does this level reuse a small set of known pieces in new combinations, or does it rely on new content to stay fresh?
19. Does the boss test the floor's mechanic and keep the game's core decision alive?
20. Is help available that is temporary, costed and offered only when the player is struggling? Is the optional hard content rewarded with challenge, not easier play?
21. Is there a degenerate strategy? During play: is there anything making me do something other than what I'm doing now?
22. Have I watched someone new play this in silence? What did their hands and face say?

---

## Sources

- GMTK: My Favourite Games From GMTK Game Jam 2026 (https://youtu.be/awegilW3DTc)
- GMTK: Has Zelda Changed Forever? (https://youtu.be/MILJzR0x3IY)
- GMTK: The World Design of Hollow Knight: Silksong (https://youtu.be/l7xXW0EbK4g)
- GMTK: Blue Prince: Can a random puzzle game actually work? (https://youtu.be/9K7zYN6_-2I)
- GMTK: What Makes a Game Feel Mysterious? (https://youtu.be/ilnq1ZNmhoM)
- GMTK: The Best Games from GMTK Game Jam 2024 (https://youtu.be/gqCAeFjB8Uo)
- GMTK: The hardest thing about finishing a game (Developing 15) (https://youtu.be/rIUkuB4WLss)
- GMTK: An excellent block-pushing puzzler on an open ocean (https://youtu.be/VD9TX9qGQOo)
- GMTK: Super Mario's Invisible Difficulty Settings (https://youtu.be/gkvyYTSKTQY)
- GMTK: How I polished my indie magnet puzzle game (Developing 12) (https://youtu.be/n8bqjpq0MIw)
- GMTK: The one thing you need to finish your game (Developing 11) (https://youtu.be/B6auN-GIUeM)
- GMTK: A puzzle game where your tools are completely random (https://youtu.be/2ZYAew_4tsc)
- GMTK: How Nintendo Designed Ultrahand (https://youtu.be/pvOqTunOQB8)
- GMTK: The World Design of Banjo-Kazooie (https://youtu.be/36wclKt4vdk)
- GMTK: How to Make a Good 2D Camera (https://youtu.be/TdWFzpgnljs)
- GMTK: The 3 Types of Detective Game (https://youtu.be/I7q363Ic26o)
- GMTK: Valve's "Secret Weapon" (https://youtu.be/9Yomqk0C6kE)
- GMTK: How Nintendo Solved Zelda's Open World Problem (https://youtu.be/CZzcVs8tNfE)
- GMTK: Don't make this assumption about your players (Developing 10) (https://youtu.be/2G84mU3WPaE)
- GMTK: How I make puzzles for my indie magnet game (Developing 9) (https://youtu.be/akeVPZLZejY)
- GMTK: How Neon White Lets You Speedrun Speedrunning (https://youtu.be/xi8ZT2h8z9k)
- GMTK: Why do God of War's Characters Keep Spoiling Puzzles? (https://youtu.be/cZgjRcYGkY8)
- GMTK: The World Design of Elden Ring (https://youtu.be/LvnlvB9n6ic)
- GMTK: The stuff no one tells you about game development (Developing 7) (https://youtu.be/iAxSqi5LBDM)
- GMTK: Making Hitman 3's Best Level (https://youtu.be/lfJ-vGXX9ag)
- GMTK: What did people think of my game demo? (Developing 5) (https://youtu.be/OyWtPQfehKc)
- GMTK: How The Forgotten City Creates The Perfect Mystery (https://youtu.be/8W_WHbZDBKU)
- GMTK: Why is it so hard to make game design decisions? (Developing 3) (https://youtu.be/eE05LjNNenQ)
- GMTK: Why You (Probably) Didn't Get Lost in Metroid Dread (https://youtu.be/5pop-cc9kmY)
- GMTK: How I learned Unity without following tutorials (Developing 1) (https://youtu.be/vFjXKOXdgGo)
- GMTK: Making It Takes Two's Best Level (https://youtu.be/QbMF1nCiIkQ)
- GMTK: Dishonored 2 Devs Explain the Clockwork Mansion (https://youtu.be/JIZTk4QRRFE)
- GMTK: Can we Improve Tutorials for Complex Games? (https://youtu.be/-GV814cWiAw)
- GMTK: Making Ori and The Will of the Wisps' Best Level (https://youtu.be/gIdHTL18kTU)
- GMTK: How Zelda's Puzzle Box Dungeons Work (https://youtu.be/pwHqY_4nsJ4)
- GMTK: Are Lives Outdated Game Design? (https://youtu.be/c2CLO8CcBjg)
- GMTK: This Psychological Trick Makes Rewards Backfire (https://youtu.be/1ypOUn6rThM)
- GMTK: Making The Last of Us Part II's Best Level (https://youtu.be/KW4JlxAEAE0)
- GMTK: The 4 "P"s of DOOM's Amazing Combat (https://youtu.be/I9ZsFT_eqXY)
- GMTK: The Genius of Prey's Gloo Cannon (https://youtu.be/aJ9x3AtGADM)
- GMTK: How Level Design Can Tell a Story (https://youtu.be/RwlnCn2EB9o)
- GMTK: Shovel Knight's Signature Moves (https://youtu.be/8fjCKMIE1Pg)
- GMTK: How Baba Is You Makes Brain Busting Puzzles (https://youtu.be/7zLwa4bztWs)
- GMTK: The World Design of Hollow Knight | Boss Keys (https://youtu.be/7ITtPPE-pXE)
- GMTK: What Pac-Man Brought to Game Design | Design Icons (https://youtu.be/S4RHbnBkyh0)
- GMTK: The World Design of Metroid Prime 3: Corruption | Boss Keys (https://youtu.be/Vi4fhAdndYA)
- GMTK: How Space Invaders Birthed Japanese Games (https://youtu.be/Jbn8IRmSq8M)
- GMTK: How to Make Your First Super Mario Maker 2 Level (https://youtu.be/Vwj3On5o58U)
- GMTK: The World Design of Metroid Prime 2: Echoes | Boss Keys (https://youtu.be/GBAQTd2MJFQ)
- GMTK: The Challenge of Cameras (https://youtu.be/bHdi5Ar8GXw)
- GMTK: The World Design of Metroid Prime | Boss Keys (https://youtu.be/zyoGD6uwCmk)
- GMTK: Making Hitman 2's Best Level (https://youtu.be/56iiP2xQn74)
- GMTK: Improving Games for Those with Cognitive Disabilities | Designing for Disability (https://youtu.be/ObhvacfIOg0)
- GMTK: Building Better Skill Trees (https://youtu.be/wsmEuHa1eL8)
- GMTK: The World Design of Castlevania: Symphony of the Night | Boss Keys (https://youtu.be/a1hHOVIkrcc)
- GMTK: How Mega Man 11's Levels Do More With Less (https://youtu.be/nYxHMZX6lN8)
- GMTK: Playing Past Your Mistakes (https://youtu.be/Go0BQugwGgM)
- GMTK: The World Design of Super Metroid | Boss Keys (https://youtu.be/nn2MXwplMZA)
- GMTK: The World Design of Metroid 1 and Zero Mission | Boss Keys (https://youtu.be/kUT60DKaEGc)
- GMTK: The World Design of Dark Souls | Boss Keys (https://youtu.be/QhWdBhc3Wjc)
- GMTK: How to Keep Players Engaged (Without Being Evil) (https://youtu.be/hbzGO_Qonu0)
- GMTK: What Makes a Good Puzzle? (https://youtu.be/zsjC6fa_YBg)
- GMTK: Breaking Down the Best World in Rayman Legends (https://youtu.be/Ea6XJRqHUU4)
- GMTK: The Legend of Zelda: Breath of the Wild's dungeon design | Boss Keys (https://youtu.be/GudeeRVNo5U)
- GMTK: 5 Amazing Levels from 2017 (https://youtu.be/lamAqI8v7Y0)
- GMTK: The Legend of Zelda / Zelda II's dungeon design | Boss Keys (https://youtu.be/emtlJ5SXLM4)
- GMTK: The Design Behind Super Mario Odyssey (https://youtu.be/z_KVEjhT4wQ)
- GMTK: Three Other Approaches to Turn Timers | GMTK Extra (https://youtu.be/QAVf7rb0IwM)
- GMTK: What Makes a Good Detective Game? (https://youtu.be/gwV_mA2cv_0)
- GMTK: The Legend of Zelda: A Link Between Worlds' dungeon design | Boss Keys (https://youtu.be/E7sm-0nGV34)
- GMTK: Deconstructing Ori and the Blind Forest's Best Bit (https://youtu.be/VQ_KrRq4UiA)
- GMTK: Donkey Kong Country: Tropical Freeze - Mario's Level Design, Evolved (https://youtu.be/JqHcE6B4OP4)
- GMTK: The Legend of Zelda: Skyward Sword's dungeon design | Boss Keys (https://youtu.be/1ewa26q76fE)
- GMTK: The Design of Dead Space - Part 2 (https://youtu.be/A1x6Jy2CYNo)
- GMTK: The Design of Dead Space - Part 1 (https://youtu.be/m5A0qttazXo)
- GMTK: What Made Psychonauts Special (https://youtu.be/5I4vD2S01d0)
- GMTK: Zelda: Phantom Hourglass and Spirit Tracks' dungeon design | Boss Keys (https://youtu.be/DJWRXVh6GIU)
- GMTK: Zelda: Breath of the Wild - An Open World Adventure (https://youtu.be/vmIgjAM0uh0)
- GMTK: The Magic of the First Legend of Zelda (https://youtu.be/KHbQ6ti5BQ0)
- GMTK: Finding the Fun in FPS Campaigns (https://youtu.be/-Bx5t0baXhc)
- GMTK: Zelda: Twilight Princess' dungeon design | Boss Keys (https://youtu.be/BTsgWepH3GY)
- GMTK: Zelda: The Minish Cap's dungeon design | Boss Keys (https://youtu.be/KEVJXqV7XMc)
- GMTK: Zelda: The Wind Waker's dungeon design | Boss Keys (https://youtu.be/DuU6ojvBIic)
- GMTK: Why We Remember Bioshock's Fort Frolic (https://youtu.be/AffpO05p4V8)
- GMTK: Deus Ex: Mankind Divided's Amazing Open World (https://youtu.be/USVr936aKzs)
- GMTK: Zelda: Link's Awakening's dungeon design | Boss Keys (https://youtu.be/AezAN2RcO8Y)
- GMTK: What Mirror's Edge Catalyst Should Have Learned From Burnout Paradise (https://youtu.be/gg0Nbfzo_00)
- GMTK: Zelda: A Link to the Past's dungeon design | Boss Keys (https://youtu.be/ouO1R6vFDBo)
- GMTK: How (and Why) Spelunky Makes its Own Levels (https://youtu.be/Uqk5Zf0tw3o)
- GMTK: How Jonathan Blow Designs a Puzzle (https://youtu.be/2zK8ItePe3Y)
- GMTK: What We Can Learn From DOOM (https://youtu.be/yuOObGjCA7Q)
- GMTK: 5 Bits of Good Game Design from 2015 (https://youtu.be/c5EcpT3O0r8)
- GMTK: Following the Little Dotted Line (https://youtu.be/FzOCkXsyIqo)
- GMTK: Why Nathan Drake Doesn't Need a Compass (https://youtu.be/k70_jvVOcG0)
- GMTK: Bonus: Playing your Super Mario Maker Levels (https://youtu.be/1OG5S5GDouo)
- GMTK: Analysing Mario to Master Super Mario Maker (https://youtu.be/e0c5Le1vGp4)
- GMTK: Point and Click Puzzle Design (https://youtu.be/EDt6XXsRXag)
- GMTK: Batman Arkham Knight and the Scourge of Scale (https://youtu.be/Kvbnc-7Y0fE)
- GMTK: Puzzle Solving... or Problem Solving? (https://youtu.be/w1_zmx-wU0U)
- GMTK: Getting Lost in Axiom Verge (https://youtu.be/ZGWHxQ2WcBE)
- GMTK: Super Mario 3D World's 4 Step Level Design (https://youtu.be/dBmIkEvEBtA)
- GMTK: Half-Life 2's Invisible Tutorial (https://youtu.be/MMggqenxuZc)
- GMTK: Sequence Breaking with Toki Tori 2 (https://youtu.be/084BUNlI7Gk)
- IGC: How I'm Designing Accessible Progression in My Game (https://youtu.be/bTCUuNsXc1w)
- IGC: Mike Cook - Next Level: Making Games That Make Themselves (GDL ep09) (https://youtu.be/s14EfGPNHFk)
- IGC: 100 Games Without Words (https://youtu.be/VbrH11UuYlo)
- IGC: We Need to Talk About Platformers [Stream Highlights] (https://youtu.be/QvpP6j-46_k)
- IGC: Make a SELF-EXPLANATORY Game [CollabJam26 Announcement] (https://youtu.be/arO0f9Liz5w)
- IGC: Thanks for 40k Subs!!! [and here are this week's playtests] (https://youtu.be/UFb3GEsOPr0)
- IGC: Deckbuilder Devs! Please Pay Attention (https://youtu.be/JS4IooypQJc)
- IGC: "Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13] (https://youtu.be/saDqDQqfcMY)
- IGC: Visual Communication: Why Game Art Matters (https://youtu.be/SV1BBtD3hY4)
- IGC: Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th] (https://youtu.be/6JkczRxclog)
- IGC: Most Steam Demos Suck; Here's Why (https://youtu.be/1vtqBTX2Lzc)
- IGC: Become a Game Dev NECROMANCER!!! (https://youtu.be/nN5VEvl9fik)
- IGC: Level Design Approaches for Solo Devs (https://youtu.be/OLXn6YYAk7M)
- IGC: Can We Fix a Flopped Kickstarter Game? [Violets of Amicus] (https://youtu.be/Ujk-iwSTPek)
- IGC: Time Cowboy is Everything I Love About Boomer Shooters (https://youtu.be/_kyxiTN3ajc)
- IGC: Is This The Best Single Player Autobattler Yet? [Become the Moon] (https://youtu.be/ZfBgVM8JYks)
- IGC: Don't Judge a Game 'Til You See it Moving [Control Yourself!] (https://youtu.be/ZyXSNs-1EFE)
- IGC: This Puzzle Platformer Has a Unique Approach to Difficulty [Octojump] (https://youtu.be/IcSD7w-fdJ8)
- IGC: 4 Unpublished Horror Games For You To Poop Yourself To (https://youtu.be/73WfJvQpH70)
- IGC: LUDOTHEMATICS: Harmony and Dissonance in Game Design (https://youtu.be/uG-RPNilP-8)
- IGC: Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights (https://youtu.be/nqXg_zZczZw)
- IGC: Into the Grid (Cyberpunk Deckbuilder) First Impressions | Stream Highlights (https://youtu.be/cMLPcxawku0)
- IGC: PaperKlay Review (Stream Highlights w/ Game Design Chat) (https://youtu.be/LqsDtsT6GWc)
- IGC: Bloodthief: First Impressions (https://youtu.be/3SHMHnzbgbM)
- IGC: I Playtest Your Games [Feb 2025 Discord Stream Highlights] (https://youtu.be/UALynYdUw7w)
- IGC: UnderBoard (Indies Under the Knife) (https://youtu.be/mLiy_EQG7do)
- IGC: Twisted Tower Demo First Impressions (https://youtu.be/I6dzgDQbRSQ)
- IGC: Death Howl [Demo] - First Impressions (https://youtu.be/QcO2r2FyGm8)
- IGC: This Racing Game is WHEELY Fun (https://youtu.be/TdnzmmOJ2eY)
- IGC: a Beautiful Game About Firefighting Planes [The Wildfires] (https://youtu.be/MTbcY5UzgHI)
- IGC: "It Consumes": a Pitch-Black Arena Shooter (https://youtu.be/HFTf9eJTlHA)
- IGC: Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More (https://youtu.be/BqUlDU9EkWw)
- IGC: What are "Game Loops"? Explained with Music! (https://youtu.be/4T2Ok650IGs)
- IGC: This Game LOOKS cool. But What Is My Goal? [Undergoes Review] (https://youtu.be/79WNV7ahU9s)
- IGC: an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes (https://youtu.be/YeIqoY_N8lA)
- IGC: Horror Games Are Stupid (Because Maybe They Have To Be) (https://youtu.be/cIwYxq1-Yc0)
- IGC: How to Make the Best Bullet Heaven [2 Principles, 3 Examples] (https://youtu.be/QbYsg2hK_Wg)
- IGC: Can an Idea be TOO Unique? [I Review Your Games] (https://youtu.be/M25SZmZEZJQ)
- IGC: Game vs Level Design [explained with Golf and Robots] (https://youtu.be/R7N1XUKL5JE)
- IGC: PhD Designer Reviews Your Games: Skeleton Special (https://youtu.be/DA5VnAEQULI)
- IGC: Is Your RPG Actually a Single Player MMO? [GEOLAND Critical Playtest] (https://youtu.be/ZIHvL1M3rAg)
- IGC: Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis] (https://youtu.be/0iso1hZeP_M)
- IGC: An Indie to Rival HADES? - pro game designer reacts (feat. Some Wizards) (https://youtu.be/GwF0SSbwqjI)
- IGC: actual Satan reacts to new city-builder. Is this Frostpunk in Hell? (https://youtu.be/g7kuSqGkTYE)
- IGC: Bullet Hell Level and UI Design, plus Difficult Symbolism in "Robo-Templar" (https://youtu.be/0YK7acjH52s)
- IGC: Procedural Generation, Dwarves and Immersive Simulation in "Underneath" (https://youtu.be/fdNG8ZGgdts)
- IGC: Physics-Based Platforming, Level and Character Design in "SpHero" (https://youtu.be/B8BrmJjyOJY)
- IGC: Turn-Based Monster Battling, Worldbuilding and Homage in "Terra Dentium" (https://youtu.be/hG-a_7yFaHA)
- IGC: What Makes a Good Twin-Stick Shooter? (Kiloton Playtest) (https://youtu.be/GWEY3Z4BcRQ)

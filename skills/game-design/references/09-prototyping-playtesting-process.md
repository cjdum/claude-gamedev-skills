# Prototyping, Playtesting, Iteration and Production

**Core truths**
- An idea is close to worthless until someone has played it. Designers' heads are poor game simulators: things that feel fun in imagination often are not, and the real fun often turns up somewhere nobody planned.
- A prototype exists to answer one question, usually "is this fun?" Test the risky, unknown part first. Leave out everything you already know works, and leave out everything that only makes the game look finished.
- Build in order: a core activity that is fun to repeat, then the structure and variety around it, then content, then polish. Content, story, meta-progression and procedural generation built on an unproven core are wasted.
- Playtesting is an experiment. Decide what you are testing, watch what players do, and write down problems, not fixes. What players do outranks what they say. Their problems are real; their proposed solutions are usually noise.
- Treat feedback as a symptom. "Too hard" often means "confusing" or "the controls fight me". Find the root cause before changing anything, and make big changes, not 5% nudges.
- Scope is focus. Every extra feature lowers the quality of every other one. A good cut also adds something for the player.
- Progress is measured by what a player can feel, on a fixed rhythm of build, show, watch and fix. Plans, documents and feature counts do not count.

---

## 1. What a prototype is for

### Principles

**Build before you discuss. Your imagination cannot tell you whether a mechanic is fun.** Mark Brown keeps returning to the line that our brains are terrible video game simulators. Two false beliefs kill projects: "it felt cool in my head, so it will be fun" and "I can only tell if it's fun once the whole game is built". Both are wrong. A rough build answers the question in days. Nintendo's habit is to make something before talking about it. Luke Muscat says at least half of his hundreds of prototypes were not fun, and a failure that costs weeks instead of years counts as a success. (GMTK: "What's the Point of Prototyping?"; GMTK: "The mistake every new game developer makes (Developing 2)"; GMTK: "10 Game Design Lessons from 10 Years of GMTK"; IGC: "Stop Looking For Game Dev "Advice"")

**Every prototype answers a stated question. If it doesn't answer one, it's waste.** The three big questions are whether it's fun, whether it's viable to make, and whether people will want it. Pick the riskiest question, which can be technical (how many assets can be on screen?), and test only that. If the game is a clone with one change, only the change needs testing. (GMTK: "What's the Point of Prototyping?"; IGC: "Jesse Schell - The Art of Game Design (Game Developers' Library ep03)")

**A prototype is a test product aimed at what you're unsure of. It is not a sloppy early version of the whole game.** Calling v0.1 a prototype is a category error. A real prototype can be thrown away. If you've already decided to make the game, you're in development, not prototyping. Build quick and dirty to learn, then restart clean with what you learned. Mark threw out his Word Play jam code once the idea was proven. (IGC: "On Prototyping Games & Evaluating Ideas (Stream Highlight)"; IGC: "Making a ROGUELIKE? Watch This First..."; GMTK: "Sorry I stopped posting, but I made another game")

**Prototyping means being selective about what you test.** Joe Baxter-Webb held back damage and health from his golem platformer until about week 8, because he already knew they worked. He also skipped pause menus, shops and inventory until the core activity was fun for ten minutes. Implementing combat or coins you already know are fun teaches you nothing. To find a new kind of fun, you have to try things that might not be fun. (IGC: "I Put Scary Fungus in My Game About Being a Builder Golem"; IGC: "Mixing 2 Incompatible Game Genres (Like an Idiot)")

**Don't confuse a feasibility test with a design test.** "Can I do procedural generation?" or "can I build a jump?" are learning projects. Most beginners only ever test feasibility. The question that matters is whether the thing is fun and wanted. (IGC: "On Prototyping Games & Evaluating Ideas (Stream Highlight)"; IGC: "How (and Why) to Design for "Repetition With Variety"")

**Prototypes persuade better than pitches, and they generate better ideas than documents.** Sea of Thieves won stakeholders with a playable build. Splitting the magnet from the character in Mark's prototype produced two modes of play (nimble without it, heavy with it) and a flood of ideas he could not have planned on paper. NecroDancer's timer became a beat only because someone played a one-second turn timer. (GMTK: "What's the Point of Prototyping?"; GMTK: "The mistake every new game developer makes (Developing 2)"; GMTK: "The Games That Designed Themselves")

**You can prototype a part as well as a whole.** A new boss, a level, or dash versus double jump can each get its own prototype later in development. Prototyping doesn't end when production starts. (GMTK: "What's the Point of Prototyping?"; IGC: "On Prototyping Games & Evaluating Ideas (Stream Highlight)")

### Named frameworks

- **The three questions (fun, viable, liked).** Fun can only be checked by building. Viable asks whether you, specifically, can make it and how long it takes. Liked asks whether it will stand out, which you can test with the headline test (if no interesting headline can be written about the game, it has no hook) and the trailer test (if you can't picture a cool trailer, skip it). (GMTK: "How to find amazing game ideas")
- **DVF: desirability, viability, feasibility.** Apply it to the whole game and to every feature. Desirability: is it good for the player? Viability: what does it cost in time and content? Feasibility: can I build it? Viability numbers ("30 relics") are guesses until a content pipeline exists. Once you've built a few items you learn which ones are expensive, and you rebalance the counts. (IGC: "On Prototyping Games & Evaluating Ideas (Stream Highlight)")
- **The four Ds: discovery, definition, development, delivery.** Discovery and definition decide what to make; development and delivery make it right. All four run all the time, but each dominates at one stage. Design is fractal: every feature passes through all four. (IGC: "On Prototyping Games & Evaluating Ideas (Stream Highlight)")
- **The prototype-time rule.** If the gameplay prototype takes 1-2 days, the game is 1-2 years of work. If the prototype takes two weeks, the game will take a very long time. How long the prototype takes also shows whether the idea is fertile: if puzzles are easy to make, the space is rich. (GMTK: "How to find amazing game ideas"; GMTK: "What's the Point of Prototyping?")
- **Prototype vs MVP.** A prototype tests a mechanic. An MVP tests the mechanic inside a complete but tiny game structure: start, goal, end, about five levels. You need the MVP to learn whether the direction works as a game. (GMTK: "Did I complete my 30 day game making challenge? (Developing 4)")

### Pitfalls
- **Polishing a prototype.** Effort spent on art or juice makes you reluctant to throw the build away, and it makes testers hold back criticism. Fix: grey boxes, a "pre-alpha" notice, placeholder everything (see section 3).
- **Endless feasibility tests.** Fix: name the fun question and build the smallest thing that answers it.
- **Addiction to prototyping.** Starting over every time a new idea appears means you only ever practise beginnings. Fix: put new ideas in a reservoir for the next game and set a date to move to production. (GMTK: "What's the Point of Prototyping?"; IGC: "Scott McCloud - Understanding Comics, The Invisible Art (Game Developers' Library ep06)")

---

## 2. What to prototype first

### Principles

**Prototype the moment-to-moment activity first. If the base isn't fun, nothing above it rescues it.** Baxter-Webb's pyramid has three layers. At the bottom is genre, meaning what the player does in any 30 seconds (character, camera, controls). In the middle is mode: progression and structure across sessions (roguelike, deck-builder, Metroidvania). At the top is mood: theme and aesthetic (cozy, horror). Build in that order. Starting from mood ("a cozy game") leaves you unsure what is fun and produces art you're too attached to cut. (IGC: "Game Genres - a Design Perspective")

**Make a toy before a game.** Build something fun to poke at with no score, goal or system. If the basic interaction isn't fun, nothing else will be. Celeste's team tested movement in an empty room. Moving around should be fun with no goals at all. (IGC: "Jesse Schell - The Art of Game Design (Game Developers' Library ep03)"; GMTK: "Why Does Celeste Feel So Good to Play?")

**Prove the game is fun once before you build systems for replaying it.** Don't build a level generator until one handmade level is fun to play through once. Don't produce levels, enemies, weapons, story or characters until the base activity has been shown to be compelling more than once. (IGC: "Game Genres - a Design Perspective")

**For a roguelike, prototype builds first, using two extreme archetypes in a fixed handmade level.** Procedural generation solves a content problem, and its function is already known, so don't test it first. The roguelike's appeal is a build that differs each run and then gets tested. If the character never changes, you have an action game with random levels. Baxter-Webb's line on Ape Out is that the monkey never changes. Pick two extremes (aggro against control, wizard against thief) and design those first. The extremes define the space the rest of the game fills. Hearthstone was reportedly prototyped with only two classes for a long time. (IGC: "Making a ROGUELIKE? Watch This First...")

**Prototype the novel part, not the familiar part.** If none of your first mechanics are new (pick up, throw, switches), they're not worth much prototype time. Test the combination you don't know works. In a vertical slice, skip proven background features and spend coverage on the risky ones. (IGC: "Mixing 2 Incompatible Game Genres (Like an Idiot)"; IGC: "Prototyping, Vertical Slices, and Planning a Complex Game")

**Prototype systems with mock-ups before engineering them.** Don't build a real deck system or procedural generation before you know the mechanics that will use them. For procedural games, prototype on a handmade or borrowed fixed map (one example used the real Earth). A roguelike developer who spends hundreds of hours on a level generator with no game is pursuing a technical hobby. (IGC: "Game Mechanics & Systems Thinking"; IGC: "Game Design Documents - a Minimalist Approach"; IGC: "Mike Cook - Next Level: Making Games That Make Themselves (GDL ep09)")

**Build the mechanics and the generator together, like a rally in tennis.** Spelunky's generator and mechanics grew side by side. Starfield and early No Man's Sky show the opposite: impressive generation and little to do. (IGC: "Mike Cook - Next Level: Making Games That Make Themselves (GDL ep09)")

**Lock in the feel of whatever the player does constantly, early.** Jump, attack, dash and menu navigation are the game's character. Treat feel as part of the mechanic, not decoration. The 3 Cs (camera, character, controls) are a full discipline and deserve attention and testing before anything else. (IGC: "Game Mechanics & Systems Thinking"; IGC: "Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis]")

**Prototype in the closest version of the real game when space and camera matter.** Naughty Dog blocks out levels in 3D with the shipping character controller and camera, because only that tells you whether a layout works. The dinosaur climb in The Last of Us Part II came from playing the rough version and asking "can I climb it?" (GMTK: "Making The Last of Us Part II's Best Level")

**Check that you can actually make the core with your art and code skills before you commit.** Can you animate a running character? Test the base early. (IGC: "Game Genres - a Design Perspective")

### Named techniques

- **The one-sentence pitch: a goal plus a few actions.** Into the Breach: save cities by destroying kaiju and upgrading mechs. Stardew: build a farm by raising livestock, growing crops and befriending townsfolk. If you can't state a goal and some actions, you have a setting or a story, not a game. Use it to filter a long idea list. (IGC: "The Secret to GOOD Game Ideas [Practical Ideation Methods Explained]")
- **Win state / obstacle / fail state / player action.** To turn a seed into a playable idea, answer four questions per level. What is the win state? What obstacle pushes the player away from it? What is the fail state? What actions does the player use to overcome the obstacle? (GMTK: "How to find amazing game ideas")
- **The dependency stack.** Put the core mechanics at the bottom and enrichment on top. Strip everything away and the base should still be fun. Build first the system that supports the most other systems. When unsure between two options, build the piece that can fork into either, test it, then decide. (IGC: "Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07)")
- **The "workshop an element" method.** Take one mechanic and sketch as many unique situations as you can that exploit its properties, alone and combined with other elements. Recreate the best as blockouts. Ori's burrow ability was developed this way. (GMTK: "Making Ori and The Will of the Wisps' Best Level")
- **List the evolutions, test them, keep the best few.** List every variation of the mechanic (more of it, different heights, add a moving platform, add an enemy). Build them in a test bed and keep the best four or five. (GMTK: "How to Make Your First Super Mario Maker 2 Level")

### Pitfalls
- **Starting with art, story or perfect code.** You can redraw art and fix bugs, but a shallow design can make the whole project unsalvageable. (GMTK: "The mistake every new game developer makes (Developing 2)")
- **"Fantasy storyteller-itis."** A big world and story, few interactions, little to do. Players will not push through dull play to reach the plot. Fix: prototype a small, highly interactive version before building 20 areas. (IGC: "For Evelyn II: Shards of Creation (Indies Under the Knife)")
- **Content before mechanics.** Dragon Age: Inquisition built levels before its mechanics existed after an engine switch. Imagine designing an 18-hole course before golf had been invented. (IGC: "Jason Schreier - Blood, Sweat, and Pixels - Game Developers' Library ep04"; IGC: "Game vs Level Design [explained with Golf and Robots]")
- **The unfocused version.** Heat Signature took years because "go inside spaceships" needed many systems built before the fun part (ship combat) was found. Fix: find the smallest slice that contains the suspected fun. (GMTK: "The Games That Designed Themselves")

---

## 3. Prototype discipline: fast, cheap and honest

### Principles

**Make it ugly and fast: grey boxes, placeholder or borrowed art, no music, no story, no UI, no clean code.** Splatoon's prototypes were white blocks. Breath of the Wild was prototyped top-down with Zelda 1 sprites, and Journey in Flash. Use off-the-shelf pieces (a downloaded controller, built-in physics effectors) so you stay on the question. (GMTK: "What's the Point of Prototyping?"; GMTK: "Nintendo - Putting Play First"; GMTK: "The mistake every new game developer makes (Developing 2)")

**The exception: when the game is visceral, feel is the question, so prototype the juice.** Fruit Ninja's splatter was part of the test. Watch for the trap of adding 20 effects to cover a core that isn't fun. (GMTK: "What's the Point of Prototyping?")

**Ugly art must still tell the truth about mechanics.** A treasure drawn red, spiky and flashing reads as dangerous and corrupts the test. In the first prototype, make treasure, enemy and hazard distinguishable by shape and colour, or your playtest data will be wrong. A useful rule: one colour per object or mechanic, strict size rules. Keep the screen readable, since greyboxed puzzles read more easily than finished art. Re-test readability after the art goes in. (IGC: "Visual Communication: Why Game Art Matters"; IGC: "Mixing 2 Incompatible Game Genres (Like an Idiot)"; GMTK: "Why do God of War's Characters Keep Spoiling Puzzles?")

**Keep gameplay prototypes separate from art-style work, and join them at the vertical slice.** Pretty graphics blind testers to mechanics and make you reluctant to change things. Develop story and art style in parallel. A "beautiful corner" (one room in final art) can test the look while the rest stays grey. Sylvester notes that solo developers may mix in some art early to stay motivated, as long as no part is pushed too far. Baxter-Webb suggests a ratio of about two or three things the game needs to one thing done just for fun. (IGC: "Prototyping, Vertical Slices, and Planning a Complex Game"; IGC: "Level Design Approaches for Solo Devs"; IGC: "Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07)")

**Keep prototypes small and separate.** Run separate prototypes for gameplay, art, tech and audio. Smaller prototypes mean more of them: Mini Motorways took about 20. Run several in parallel; concept art counts. (GMTK: "What's the Point of Prototyping?"; IGC: "Jesse Schell - The Art of Game Design (Game Developers' Library ep03)")

**Use other media when they answer the question faster.** Paper, Lego, spreadsheets, board-game versions, role-play over Discord, animatics, concept videos. Storyteller used cardboard, Metal Gear Solid used Lego levels, Limbo had a concept video. For economies, a spreadsheet or paper version beats code, because coding puts you in the wrong mindset to think like a player. Her Story's designer tested the interaction model with real police interview transcripts before building anything, and dropped his planned keyword gating as a result. (GMTK: "What's the Point of Prototyping?"; IGC: "Prototyping, Vertical Slices, and Planning a Complex Game"; GMTK: "How Her Story Turns Video Clips into Clues")

**When there are two options, build both and test them.** Mark prototyped five alternative menus for one Zelda problem and compared them side by side. Escape from Mu tested a build with a low jump against one with no jump. Players didn't try to jump repeatedly and didn't complain it was gone, so it was cut. (GMTK: "Can I fix Zelda's UI using Unity?"; IGC: "The ULTIMATE Playtest Guide")

**Make tuning live and central.** Expose tuning values (gravity, jump strength, spawn rate, economy numbers) as variables you can change while the game runs. Keep all balance numbers in one spreadsheet or data file. Faster iteration means you'll make bigger, sweeping changes and be less trapped by sunk cost. (GMTK: "The Unity Tutorial For Complete Beginners"; IGC: "Our Game is Nearly Ready to Test..."; IGC: "Jesse Schell - The Art of Game Design (Game Developers' Library ep03)")

### Named techniques
- **Prototype discipline checklist:** no story, no audio, placeholder art, bare-minimum code, one question, a time box. (GMTK: "The mistake every new game developer makes (Developing 2)")
- **Hack a template or mod.** Changing something that already exists (mods, custom maps, a well-structured template) skips the blank page and reaches a go/no-go decision cheaply. Dota and Auto Chess began as Warcraft 3 maps. Check the template's code quality first. (IGC: "Anna Anthropy - Rise of the Videogame Zinesters (Game Developers' Library ep08)"; IGC: "Mixing 2 Incompatible Game Genres (Like an Idiot)")
- **Interactive slideshow.** One scene per beat, where a click does X, to get meaningful symbols on screen before any polish. (IGC: "Anna Anthropy - Rise of the Videogame Zinesters (Game Developers' Library ep08)")

### Pitfalls
- **Drifting into particles, shaders and UI mid-prototype.** Fix: re-read the prototype's question each session. (GMTK: "The mistake every new game developer makes (Developing 2)")
- **Starting from a big pile of ready-made assets.** It lets you build too much before the core works. (IGC: "Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th]")
- **Over-engineering.** Mark spent a day on a finite-state-machine AI when a left/right walker you can stomp did the job. Players don't see the code: Spelunky's shopkeeper just turns to face you, shoots and jumps over obstacles, and still reads as dangerous. (GMTK: "Did I complete my 30 day game making challenge? (Developing 4)"; IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)")

---

## 4. Finding and following the fun

### Principles

**Fail fast, then follow the fun. When one part of a rough build is clearly the most fun, strip away the rest and rebuild around it.** Ape Out began as a stealth game with time loops. Grabbing and throwing guards was the fun, so stealth and loops were cut and the hero became a gorilla. In an Advance Wars-like prototype, the telegraphed enemy attacks were the best part. Into the Breach's pushing, building protection and enemy-kills-enemy design all followed from asking what that implied: if you know where the enemy will strike, why not just move, so give the player static buildings to protect and the means to push enemies. (GMTK: "The Games That Designed Themselves"; IGC: "The Secret to GOOD Game Ideas [Practical Ideation Methods Explained]")

**Let each consequence of a rule dictate the next decision.** Jonathan Blow implements one mechanic, asks little "what if" questions ("what if this object were immune to rewind?"), and keeps the surprising answers as rules. The design is found in the mechanic, not imposed on it. (GMTK: "How Jonathan Blow Designs a Puzzle"; GMTK: "The Games That Designed Themselves")

**Treat accidents, bugs and exploits as candidate cores.** Rocket League's mid-air boost, the Onimusha air-juggle bug that led to Devil May Cry, Minecraft's creeper, SpyParty's exploits turned into features. Snake Pass began as an unattached physics rope that coiled. Nova 111 grew from a bug where an enemy moved between turns. (GMTK: "The Games That Designed Themselves"; GMTK: "How Snake Pass Became a Platformer Without Jumping"; GMTK: "3 Lessons from a Real-time, Turn-based Game"; IGC: "Jesse Schell - The Art of Game Design (Game Developers' Library ep03)")

**When players find "the wrong way" more fun, build the game around it.** In Clean Twin, players enjoyed throwing trash out of windows and into bins more than shooting it with the soap gun. Observe which features players gravitate toward, make those more prominent, and attach the others to them. If testers think a minor element is the point of the game, either shrink it or lean into it, because that may be where the fun is. (IGC: "Clean Twin (Indies Under the Knife)"; IGC: "LinkedIn Wants Game Devs to Train its A.I... so I "Helped""; IGC: "Answering Your Playtesting Questions")

**Follow the game, not your wish. Kill your darlings.** Once Mark's magnet left the character's body, his game pulled from platformer toward puzzle game. Trying to keep both paralysed him. Mixing precision platforming with logic puzzles makes players who want one hate the other. Do what is best for the game. (GMTK: "Why is it so hard to make game design decisions? (Developing 3)"; GMTK: "What did people think of my game demo? (Developing 5)")

**The core mechanic must be involved in nearly every situation. A mechanic you can ignore has no depth.** Nova 111's real-time gimmick failed because there were puzzles that ignored it, combat easy enough that clever kills were optional, and no enemies that only real-time attacks could kill. Players take the easy, boring option unless risky, fun play is forced or rewarded. Build some content that cannot be solved without the headline mechanic. Mark's Picross-plus-monsters example made the same point: the combat on top was irrelevant to the puzzle below, so it added nothing. (GMTK: "3 Lessons from a Real-time, Turn-based Game"; GMTK: "The mistake every new game developer makes (Developing 2)"; GMTK: "What did people think of my game demo? (Developing 5)")

**A novel technology needs a game built around it.** Event[0]'s conversational AI became a glorified hint system because its puzzles could be solved without it. (GMTK: "How Event[0]'s AI Puzzle Assistant Works")

**Hold one fixed anchor while you search.** A theme, such as love in Journey, narrows the space so following the fun doesn't become drift. (GMTK: "The Games That Designed Themselves")

**Re-theme around the fun, and change the protagonist to fit the design.** Baxter-Webb swapped a knight, which implies sword fighting, for a golem, because his game was puzzly. Ape Out's gorilla followed from the grab mechanic. (IGC: "I Put Scary Fungus in My Game About Being a Builder Golem"; IGC: "The Secret to GOOD Game Ideas [Practical Ideation Methods Explained]")

**Pivot when a big area keeps feeling unresolved, and do it for design reasons.** Baxter-Webb noticed he was avoiding thinking about story and meta-progression. That avoidance was the signal. He pivoted by keeping what worked and making cooking, previously a side system, the centre, so rooms, items and pickups all served one purpose. It is never too late to pivot. Pivot because the design demands it, not because something is technically hard. (IGC: "9 Months of Dev… Pivot or Perish?")

### Signals that you have found the fun
- Testers play longer than you asked, or longer than your previous whole game. A shareable result makes others want to try. (GMTK: "Sorry I stopped posting, but I made another game")
- Ideas flow easily, and the prototype is enjoyable just to pick up and play. (GMTK: "The mistake every new game developer makes (Developing 2)")
- At 20 minutes the game still holds a fresh player (Baxter-Webb's 20-minute rule). (IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More")
- Strangers say "take my money" across several jams or small releases. Your own determination to finish is not evidence. (IGC: "Do You Suffer From Premature Entrepreneurialism? [Stream Clips]")
- A free, jam-sized browser build on itch.io draws a real view spike (one guest put a meaningful peak near 5,000 views) within a month or two. (IGC: "Game Marketing Advice with Chris Z")
- You see real "aha" reactions or laughter. (GMTK: "Three things that inspired me to finish my game (Developing 8)")

### Pitfalls
- **Post-rationalising luck.** Some good outcomes of a pivot happen by accident. The repeatable lesson is to prototype quickly and see how it feels. (IGC: "9 Months of Dev… Pivot or Perish?")
- **Clinging to the original plan.** (GMTK: "The Games That Designed Themselves")
- **A mashup made only of things you like.** Mixing two things you like isn't enough; the work is making them need each other. Start from a problem in each genre that the other fixes. (IGC: "I Put Scary Fungus in My Game About Being a Builder Golem"; IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)")

---

## 5. Staged production: prototype, variety, slice, production

### Principles

**Production has stages, and each stage has a gate.** Baxter-Webb's three-stage model:
1. **Mechanical prototype.** A single unit of fun that can be repeated, tested by real players for controls and engagement.
2. **Variety prototype.** For a few weeks, let yourself overscope on purpose. Try every direction to learn where variety will come from and what tools you need (level editor, data management).
3. **Full production,** with a clear plan for what repeats, how it varies, and what any story is for.

Make no Steam page or public promise before stage 3. Projects speed up once the developer knows the base repeating thing and its variety. Projects that drag lack that vision. (IGC: "How (and Why) to Design for "Repetition With Variety"")

**Repetition makes it a game; variation makes it a good one. Variation must test the core skill in new ways, not change numbers.** More enemy health or a shorter timer tests the same skill. Halo's "30 seconds of fun" was meant to be repeated in new contexts (weapons, vehicles, enemy mixes, enemies fighting each other) so that no 30 seconds repeats. Total repetition bores; total variation, as in WarioWare, prevents learning. (IGC: "How (and Why) to Design for "Repetition With Variety"")

**A vertical slice shows about 5% of the game at final quality, with every key system present.** A tutorial-only slice that hints at inventory or magic but never lets you use them looks like hand-waving. A thin "diagonal" slice misses systems. For slow, buildy, sandbox or 4X games, use a horizontal slice instead: a full playable session with breadth cut (one faction, part of the tech tree). Don't make 100 levels or 50 weapons before the slice exists. (IGC: "Most Steam Demos Suck; Here's Why"; IGC: "Prototyping, Vertical Slices, and Planning a Complex Game"; IGC: "Is Your RPG Actually a Single Player MMO? [GEOLAND Critical Playtest]")

**Hold the first combat prototype to the bar of the best game in its genre.** For a hack-and-slash that means one level, one character, no dialogue, tested on 10-20 people, judged against Diablo, Dynasty Warriors or Hades. Content only has value if the core is enjoyable. If you don't have a fun five minutes, you don't need an hour. (IGC: "Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review)"; IGC: "Develop Better Games, Faster, with "Design by Constraint"")

**Build in layers: core feel, then the loop, then content, then QA and balance.** Word Play went from a juicy spelling game working on every input, to the roguelike loop (shop, perks), to perks all day, to QA. The milestone that matters is a playable loop from end to end. (GMTK: "How I Made Word Play")

**Get a complete rough draft of the whole game, then finish it in chunks.** Seeing the whole game shows what is missing: a weak story, an anticlimactic finale, a bloated world. Then finish a world at a time. Romero's advice to finish your first level last applies (Mario's World 1 was built last): build the middle first, and add onboarding once you know what needs onboarding. (GMTK: "The hardest thing about finishing a game (Developing 15)"; GMTK: "How I polished my indie magnet puzzle game (Developing 12)"; IGC: "Level Design Approaches for Solo Devs")

**Plan after the prototype has found the fun, not before.** Planning too early stifles discovery. Planning too late leaves you "aimlessly noodling", as Mark did for two years. Once the fun is found, write a plan that defines scope: how many worlds, which mechanic goes where. (GMTK: "The one thing you need to finish your game (Developing 11)"; GMTK: "What it's like to release a game on Steam")

**Settle the big questions before full production.** What the player does, the core loop, the camera, the art style. Plan technical constraints (resolution, camera, art scale) before final art. Mark spent months compromising on pixel-art scaling, then remade all the art as vectors, which took less time than the compromises had. Changes are cheap in pre-production and expensive later. (GMTK: "What it's like to release a game on Steam"; GMTK: "I just changed my entire game (Developing 13)")

**Lock content, then spend the rest on polish and playtesting.** After a content lock, the game gets better with every test. Polish and playtesting improve a game faster than adding content does. (GMTK: "The hardest thing about finishing a game (Developing 15)")

**A demo is marketing. A playtest build is research. Don't mix them up.** A prototype or alpha validates a game with testers who are doing you a favour. A demo sells a game you already know is fun. A demo should answer the doubts a fan of the genre would have, ship polish, lean easier, and set up a satisfying first combo. (IGC: "Most Steam Demos Suck; Here's Why"; GMTK: "How I got my demo ready for Steam Next Fest")

### Named frameworks
- **Genre standards vs innovations.** Write two columns: what a hardcore fan expects, and your hooks. Leave out a standard only for a design reason, never to save time. Aim for roughly 60% standards and 40% innovations in the slice. If testers aren't excited by your innovations, swap them. If you have no innovation, stop, because you are making a worse version of an existing game. (IGC: "Prototyping, Vertical Slices, and Planning a Complex Game")
- **Proven vs promise, and the 80/20 split.** People buy into a promise in proportion to what you've already shown. Prove the risky part cheaply and early. Aim for about 80% proven and 20% new. Paradox cancelled a game that had too many "firsts". A marketing guest put it at about 30% new. (IGC: "Kim Nordstrom - UP DOWN UP: Why some game companies succeed, while others fail [GDL ep05]"; IGC: "Game Marketing Advice with Chris Z")
- **MAYA (most advanced yet acceptable).** Familiar controls and tropes let players reach the novelty quickly. Keep the genre's camera and control conventions, and spend originality elsewhere. (IGC: "Can an Idea be TOO Unique? [I Review Your Games]")
- **Teach, test, twist.** Give every mechanic a three-level budget: a tutorial level, a real test, then a twist or combination. A puzzle matrix crosses every pair of mechanics, and each cell is a prompt. Levels become fast to make because each has a purpose. (GMTK: "The one thing you need to finish your game (Developing 11)"; GMTK: "How I make puzzles for my indie magnet game (Developing 9)")
- **Kishōtenketsu as a level template:** introduce safely, develop without a safety net, twist by combining with something new, then conclude with a short victory lap. (GMTK: "Super Mario 3D World's 4 Step Level Design")
- **Whole-game planning sheet.** One table with a row per level and columns for environment variation, theme, difficulty and new mechanics. It checks variety and flow across the whole game. A Gantt-style experiential timeline does the same for a roguelite: when each challenge appears and fades, and how long since the player last saw something new. (IGC: "Level Design Approaches for Solo Devs"; IGC: "How I'm Designing Accessible Progression in My Game")
- **Minimalist design document.** Touch every area in a few words so your biases don't leave blind spots. Include about three experience pillars that reinforce each other, who the game is and isn't for, the core gameplay with a justification for each system, and an MVP list versus later ideas. Use "will", "should" and "could" precisely. Don't write a 5,000-word document before any prototype, and don't make more than one level or half an hour of content until 10-20 people have tested the core. (IGC: "Game Design Documents - a Minimalist Approach"; IGC: "What Do "Professional" Game Design Documents Look Like?")
- **Pillars and "never" rules.** Use pillars as a go/no-go filter for features. State some constraints as things you will never do. Witcher 3 banned fetch quests without a twist; Romero's Doom rule says there's no window you can't walk out to. Negative rules are easier to enforce in review. A principle everyone would agree with is not a principle. (IGC: "Jason Schreier - Blood, Sweat, and Pixels - Game Developers' Library ep04"; IGC: "Kim Nordstrom - UP DOWN UP: Why some game companies succeed, while others fail [GDL ep05]")
- **Player experience journey.** For hour 1, hour 10 and hour 100, write what the player is learning, doing and worrying about, and check that the game supports each stage. (IGC: "Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07)")

### Pitfalls
- **Rushing from pre-production into production.** (GMTK: "What it's like to release a game on Steam")
- **Content on an unproven core.** Baxter-Webb calls it "polishing a turd". (IGC: "Develop Better Games, Faster, with "Design by Constraint"")
- **A tutorial-only slice that hides the systems.** (IGC: "Most Steam Demos Suck; Here's Why")
- **A design document written before discovery.** That suits experienced teams making sequels, not indies. (IGC: "On Prototyping Games & Evaluating Ideas (Stream Highlight)")

---

## 6. Playtesting methods

### Principles

**Test early, before the vision feels finished, even with programmer art and one half-built room.** Art and audio are wasted if the mechanic changes, and problems found late only get band-aid fixes. One developer waited a year and found his Metroidvania opening too long, too hard, easy to get lost in, and slow to introduce the unique mechanics. Redoing finished work crushed him. Feedback sharpens a vision like a whetstone; it doesn't corrupt it. (GMTK: "Valve's "Secret Weapon""; IGC: "The ULTIMATE Playtest Guide")

**Test on a fixed cadence. The cadence is also your deadline.** Portal was tested weekly: test on Friday, discuss on Monday, fix, repeat. Mark's loop: Tuesday to Thursday build content, Friday fix bugs and send a build to at most three testers, Monday watch their full recordings and take notes. Two-week cycles work too. A recurring test tells you what to build next, not only whether the last thing worked. (GMTK: "Valve's "Secret Weapon""; GMTK: "I just changed my entire game (Developing 13)"; IGC: "The ULTIMATE Playtest Guide")

**Give every test a goal and write down the indicators in advance.** Write a hypothesis, such as "this moment will make this kind of player do or feel X", and list the observable signs you expect to see or not see. Then you collect behaviour, not just opinions. Tests are cheap experiments, so treat them like science. Decide whether the test is about first-time usability or about depth at high skill, because the method follows from that. (IGC: "The ULTIMATE Playtest Guide"; IGC: "Answering Your Playtesting Questions")

**Shut up and watch.** Give no hints or answers. The friction is the data. Watch behaviour and body language more than words: tension, wandering eyes, white knuckles, repeated attempts at a move, whether they read dialogue, whether they retry or quit after failing. Players who get stuck and then work it out forget they were stuck, so end-of-session questions miss it. Players think with their hands. They can say "it's clunky" but not why, and they may hide problems out of embarrassment. (GMTK: "Valve's "Secret Weapon""; IGC: "Answering Your Playtesting Questions"; IGC: "PhD Designer Reviews Your Games: Skeleton Special"; IGC: "Physics-Based Platforming, Level and Character Design in "SpHero"")

**Set boundaries before the session.** Tell testers what you want them to do and what to ignore, and say you'll help after a set time (for example, one minute stuck), so you still see the rest of the game. (IGC: "Answering Your Playtesting Questions")

**Brief testers that this is a prototype.** Use placeholder art, a pre-alpha notice on the title screen, and leave janky animation in, so people feel allowed to say the design is wrong. A build that looks finished makes testers hold back. (IGC: "The ULTIMATE Playtest Guide")

**Fix what you already know about before testing.** Otherwise testers just tell you what you already know, and bugs drown out feedback on the design. Players who quit early never see late content: in one game, late-game feedback only appeared in the second test because the first test's players quit before reaching it. (IGC: "Most Steam Demos Suck; Here's Why"; GMTK: "Did I complete my 30 day game making challenge? (Developing 4)"; IGC: "The ULTIMATE Playtest Guide")

**Choose testers on purpose, and record their background.** Ask their favourite games, and the closest game to yours they've played. Genre veterans bring habits you must unteach. In Disinherited, players of a reaction-based roguelike kept standing and trading hits as if it were Dead Cells or Hades, even though the main attack was deliberately weak. Newcomers expose broken onboarding and promises you didn't mean to make. Valve's hardcore FPS testers wanted a harder GLaDOS fight, but the real audience wanted slow and cerebral. Puzzle experts were the wrong judges for Mark's gentle puzzle game. (IGC: "The ULTIMATE Playtest Guide"; GMTK: "Valve's "Secret Weapon""; GMTK: "Don't make this assumption about your players (Developing 10)")

**Fresh testers are single-use; depth testers should be reused.** Once someone knows the game they can't tell you whether the tutorial teaches. Baxter-Webb calls this "Kleenex testing". To test depth, reuse the same expert testers over time and watch their strategies develop. Developers make good early testers because they see past rough edges, but they tend to advise "make it like what I'd make". Civilians reveal UX problems. (IGC: "Answering Your Playtesting Questions"; IGC: "You Should Start a Dev Club (Stream Highlight)"; IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)")

**Different testers find different kinds of problem.** Mark's spouse, parent, sibling and an eight-year-old each found a different class: annoyances, bugs, puzzle skips, creative breakage. Reserve days in the schedule for it. (GMTK: "Did I complete my 30 day game making challenge? (Developing 4)")

**Run the test yourself if you own the mechanic.** You feel the problem, and you may spot new ideas in how players behave. In Half-Life: Alyx, players covering their mouths to stop a cough became a mechanic. (GMTK: "Valve's "Secret Weapon"")

**Observed tests change behaviour, so also test wide.** Use analytics for how far people get and which systems they touch, heat maps, and drop-off points. Individual data points are weaker, but repeated themes beat any one friend's opinion. A heat map showed Breath of the Wild an 80/20 split between players following the rail and players wandering aimlessly. One big drop-off point in a demo shows where the explanation fails. (IGC: "The ULTIMATE Playtest Guide"; GMTK: "How Nintendo Solved Zelda's Open World Problem"; IGC: "UnderBoard (Indies Under the Knife)")

**Test at a quota.** Aim for at least one outside tester a month; a long-running project should have had dozens. The worst move is to work unseen for ages, release, and then wonder why it failed. (IGC: "Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis]"; IGC: "Doc's Recommendations December 2025")

### Named techniques

- **Goal plus indicators.** Write the hypothesis and the observable signs before the session. (IGC: "The ULTIMATE Playtest Guide")
- **Three waves.** Wave 1: 2-3 people, to find the obvious problems so they don't swamp the real test. Wave 2: many people, so patterns show above single opinions. Wave 3: selective, to confirm the fixes worked. Fixes often take 3-5 iterations. Test on the road before stress-testing: don't start with 20 or 1,000 testers who all hit the same bug. (IGC: "The ULTIMATE Playtest Guide")
- **RITE (Rapid Iterative Testing and Evaluation).** A team silently watches one player and notes everything noteworthy, reviews the recording, fixes the serious problems, then tests with a new player and repeats. The aim is to remove obstacles to wanting to keep playing, not to make the game easy. (IGC: "The ULTIMATE Playtest Guide")
- **Valve's loop.** Goal, design, playtest, evaluate, change, repeat, until watching tests is no longer excruciating. Two rules of thumb from Valve: players don't learn when stressed, and players don't look up. (GMTK: "Valve's "Secret Weapon"")
- **Moderated think-aloud.** Over a video call with screen and audio recording, ask the player to think aloud. Don't rescue them. Take notes, ask "how did that feel?" at the friction point, and use a fixed question list at the end. (IGC: "The ULTIMATE Playtest Guide")
- **Fast Forward questionnaire (Jesse Schell).** What was most frustrating? Your favourite thing? What did you want to do? If you had a magic wand, what one big change would you make? What were you doing (describe the experience)? How would you describe it to a friend? The last two show whether the game reads the way you meant. Use a structured form, never just "what did you think?", which gets you "fun, neat". (IGC: "Answering Your Playtesting Questions"; IGC: "The ULTIMATE Playtest Guide")
- **A/B builds.** Test two versions of one variable and pick indicators that separate them. (IGC: "The ULTIMATE Playtest Guide")
- **Random-progression playtests.** Set progress to a random value on each launch, so you experience both the new-player state and late-game states. (IGC: "How I'm Designing Accessible Progression in My Game")
- **Miyamoto's novice trick.** Play with your hands swapped to feel like a beginner. Also play with family members and children. (GMTK: "Don't make this assumption about your players (Developing 10)")
- **Break-test checklist.** Can the player skip obstacles? Can a normal-speed player finish? Can a failed attempt leave the game unwinnable? Test rapid mashing of state-switch buttons and odd input bindings. (GMTK: "How to Make Your First Super Mario Maker 2 Level"; GMTK: "I made a game about magnets (Developing 16)")
- **Exploit test.** Stack the strongest-looking option over and over and see if the economy breaks. In Hexagod, a sundial upgrade that gave extra turns per day cut food costs until nothing was left to decide. (IGC: "I Think I Broke Hexagod? | First Impressions Stream Highlights")
- **Silly-play test.** Can the player build a zoo with no animals, or a farm of only bread? If the system survives odd play, it has depth. Turning a strength character into an intelligence one tests build flexibility. (IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More"; IGC: "Dungeon Crawling, Auto-Battling, and Game Design Minimalism in "Inventory Quest"")
- **Five-builds test.** Play the same content as several distinct character types (stealth, talker, brawler, evil, murder-hobo) and check that each has a meaningful route. (GMTK: "Anatomy of a Side Quest: Beyond the Beef")
- **Quick action-game checks.** When the player takes damage, do they know what they did wrong in the last few seconds? For casual-facing games, can people play while holding a conversation? (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")
- **"Is level 2 different?"** If level one has a distinct gimmick, players expect each level to be its own playset. A grind to unlock a second level that looks like the first gives no reason to continue. (IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More")
- **The improvement test.** In a skill game, testers who play twice should be able to say how to get better. If they can't, something is wrong. (IGC: "Can an Idea be TOO Unique? [I Review Your Games]")
- **Airlock.** Nothing enters the game from the workshop until it has survived tests in several scenarios. (GMTK: "What did people think of my game demo? (Developing 5)")
- **Generator sampling.** Render dozens of generated maps to images, let a bot play, look at many outputs at once. No Man's Sky's probe photographed about 500 worlds and caught "too many pink worlds". Eyeballing alone misses rare edge cases, and statistics alone miss feel, so use both. (IGC: "Mike Cook - Next Level: Making Games That Make Themselves (GDL ep09)")
- **Soak test.** Leave the game running unattended for hours, like Rockstar's overnight train test. (GMTK: "How Rockstar fit an entire city into PlayStation 2 memory")
- **Recruiting testers.** Trade playtests with other developers, run a local dev club, join itch.io "feedback quest" jams, use classes, conventions (exhibitor tickets are cheap), small streamers, or pay. Give to a community before asking. (IGC: "You Should Start a Dev Club (Stream Highlight)"; IGC: "Answering Your Playtesting Questions")

### Pitfalls
- **Explaining the game during the test.** (GMTK: "Valve's "Secret Weapon"")
- **Testing only with people who want you to feel good,** and ignoring praise like "a million out of ten". You test to improve the game, not to collect compliments. (GMTK: "Don't make this assumption about your players (Developing 10)"; IGC: "Answering Your Playtesting Questions")
- **Too many testers per build.** You get duplicate footage and duplicate bug reports. (GMTK: "I just changed my entire game (Developing 13)"; IGC: "The ULTIMATE Playtest Guide")
- **Telling testers what changed before a re-test.** It biases them. (GMTK: "How Game Designers Solved These 11 Problems")
- **Assuming streamed play is typical.** Streaming biases play toward fast, careless choices. (IGC: "I Think I Broke Hexagod? | First Impressions Stream Highlights")

---

## 7. Reading feedback as symptoms

### Principles

**Players are right that something is wrong and usually wrong about what to do.** Treat their problems as real and their fixes as noise. Testers lack your constraints. Expert and hardcore players are excellent at finding exploits and bad at advising changes, so trust their behaviour, not their suggestions. The designer stays the creative director: testers show what is urgent, not what to make. (GMTK: "Valve's "Secret Weapon""; IGC: "The ULTIMATE Playtest Guide")

**Find the root cause before fixing anything.** Dying Light's complaint that "weapons break too fast" really meant zombies took too many hits. Enemy health was lowered and weapon durability was left alone. Make sure everyone agrees what the problem is: Astroneer's crafting was called "too simple" by some and "too fiddly" by others, which were different problems. (GMTK: "How Game Designers Solved These 11 Problems")

**"Too hard" often means a usability barrier, not a difficulty problem.** Derek Yu's tennis image: the player asks you to remove the net, but the real problem is a racket with broken strings. An example is an action that needs three button presses where two would do. A barrier is a struggle you didn't intend: colour-only information, forgotten buttons, broken controls. Until barriers are gone, you can't judge whether the challenge is enjoyable. Before making a game easier, check whether the player is confused rather than under-skilled. (IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)"; IGC: "Challenge & Difficulty in Game Design"; IGC: "The ULTIMATE Playtest Guide")

**Write down the problem, not the solution.** "Tester stuck on level 3" is a record. "Make level 3 easier" is a guess that may point at the wrong cause, such as a gap in the tutorial or a bad upgrade curve. Do the fix-finding after the session, once all notes are in, because solving on the fly corrupts the data. (IGC: "Answering Your Playtesting Questions")

**Act on frequency across independent people, not on one voice.** Log every piece of feedback in a spreadsheet with a category, how much you agree (1-5), and how many independent people said it. One developer implemented a single annoying note that turned out to be wrong. The most common Mind Over Magnet complaint was that the character was too slow, so Mark made the hard fix even though it broke puzzles. When several sources line up (Dishonored 2's clockwork soldiers looked goofy), change it. (GMTK: "Was Steam Next Fest worth it? (Developing 14)"; IGC: "The ULTIMATE Playtest Guide"; GMTK: "Dishonored 2 Devs Explain the Clockwork Mansion")

**Ask what emotion the criticised mechanic was meant to create, and find another route to it.** Nioh's durability complaint was answered by turning durability into item familiarity, which kept the reason to swap weapons. XCOM 2's timers wanted risk-taking pressure, which can also come from rewarding speed or from an escalating alarm, as in Invisible Inc. (GMTK: "Should Designers Listen to Negative Feedback?")

**Check onboarding before blaming the mechanic.** Perhaps DOOM Eternal's Marauder problem was a tutorial that never showed the effective strategies. (GMTK: "Should Designers Listen to Negative Feedback?")

**Don't sand off everything interesting.** Resident Evil 3's Nemesis was toned down after complaints about Mr. X, and critics found it neutered. DOOM 3's re-release removed the torch-or-gun trade-off and lost atmosphere. Mystery, tension, challenge and accomplishment all cost the player some discomfort, and smoothing every edge removes a pleasure. Shipping something interesting takes some bravery. (GMTK: "Should Designers Listen to Negative Feedback?"; IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)")

**Positive feedback can hide a worse design.** Half-Life 2's early gun was loved, but Valve delayed combat to give the story a payoff. Go in with a clear goal and test whether you hit it. Also be "data informed, not data driven": Slay the Spire's Madness card showed up in winning decks only because an event handed it out. (GMTK: "Valve's "Secret Weapon""; GMTK: "Should Designers Listen to Negative Feedback?")

**Filter requests against the vision.** Mark declined requests for a mascot, a different art style and Balatro-style infinite scoring because they went against Word Play's tabletop, small-numbers feel. He did remove the penalties for invalid words, because they felt unfair, especially to non-native speakers and dyslexic players. (GMTK: "Sorry I stopped posting, but I made another game")

**Discount the vocal minority and "too many of X" complaints.** Critics skew toward complaints and toward wanting more difficulty and complexity. Complaints that there are too many games of type X usually come from people who never liked X. (GMTK: "Should Designers Listen to Negative Feedback?"; IGC: "Kim Nordstrom - UP DOWN UP: Why some game companies succeed, while others fail [GDL ep05]")

**Fix confusion with design first and text last.** Use layout, lighting, framing and visual clarity. Portal's white walls came after a player spent half an hour on the wrong object, and Metroid Prime added spotlights over morph-ball tunnels. When every tester fails, change the order of levels before adding hints: Mark's "leave the magnet behind" puzzle stumped everyone, including two professional puzzle designers, until an earlier level taught it. (GMTK: "Valve's "Secret Weapon""; GMTK: "Why do God of War's Characters Keep Spoiling Puzzles?"; GMTK: "How I polished my indie magnet puzzle game (Developing 12)")

**Clutter is a symptom of a missing tool.** When a puzzle piles up doors, lasers and boxes to plug bypasses, the cause is usually a gap in the designer's toolbox: a missing mechanic that would fix it cleanly. (GMTK: "What did people think of my game demo? (Developing 5)")

**Your own sense of "obvious" and "too easy" is unreliable.** Mark padded every puzzle with extra steps, traps and decoys because he assumed players would solve them instantly. Players found the levels tedious. A diegetic play button carved into a skull still needed to glow, float and shake before players saw it. (GMTK: "Don't make this assumption about your players (Developing 10)"; IGC: "100 Games Without Words")

**"I can't tell what's going on" is a design problem, not a bug.** If players can't tell a missing control from a bug, the design is at fault. (IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More")

**Unintended play may be worth supporting.** Burnout Paradise's free-roam DLC and Don't Starve Together grew out of players' behaviour. (GMTK: "Should Designers Listen to Negative Feedback?")

### Pitfalls
- **Design-by-committee sludge.** Bending the game to every tester. (GMTK: "Valve's "Secret Weapon"")
- **Implementing the literal fix** a tester or forum proposed. (GMTK: "Should Designers Listen to Negative Feedback?")
- **Knowing the problems but not fixing them** because content is already built on them. Feedback is only useful if applied, and easy half-hour fixes are often left undone. (GMTK: "What did people think of my game demo? (Developing 5)"; IGC: ""Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13]")

---

## 8. Iteration and tuning

### Principles

**Make big changes: double it or halve it.** Small tweaks assume the rule is almost right. A big swing shows you how the thing feels across its range. Make the number huge, then tiny, then bracket in. The Civilization map was halved. Five-percent nerfs never reach the answer. (IGC: "Game Mechanics & Systems Thinking"; IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)"; GMTK: "How Game Designers Solved These 11 Problems")

**Iterate fast through cheap wrong solutions to learn about the problem.** Diablo 3 tried diluted potions, hidden enemy regeneration and out-of-combat regeneration to stop potion spam. All failed, but they taught the team that regeneration made players passive. Enemies dropping health orbs fixed it by rewarding aggression. (GMTK: "How Game Designers Solved These 11 Problems")

**Decide the challenge before the difficulty.** Challenge is qualitative: which skill does this test (reflexes, planning, navigation, judgement)? Difficulty is quantitative: how much of it? Most "how do I balance my game" questions come from people still in pre-production. Don't build balancing systems or difficulty sliders for a prototype nobody has asked to play more of. (IGC: "Challenge & Difficulty in Game Design")

**Raising difficulty in different directions tests different skills.** More of the same enemy tests little, which is fine for a relaxing stretch. Tougher versions test reaction and defence. More enemy types raise cognitive load and test prioritisation and spatial awareness. Choose the direction on purpose. Difficulty tiers should differ in attacks and layouts, not stat inflation. (IGC: "Challenge & Difficulty in Game Design"; IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**Tune roughly across the board first, then fine-tune, like tuning a guitar.** Put all the strings on and get them roughly in tune before fine adjustment. Put items in value categories (tiers A-F) and tune the categories, not individual entries. Price everything against one anchor item (a "diamond"), so one number rescales the economy. Avoid magic numbers scattered through the code. (IGC: "How I'm Designing Accessible Progression in My Game")

**Nerf the game-breakers and buff the rubbish.** Mark's paid QA group found overpowered perks and pointlessly weak ones. Buffing the counters to a dominant option is often better received than nerfing it. (GMTK: "Sorry I stopped posting, but I made another game"; GMTK: "How I Made Word Play"; GMTK: "How Games Get Balanced")

**Change the one knob that matters.** Halo 3's sniper rifle is defined by its range, damage and one-shot kill, so only the time between shots changed, from 0.5 to 0.7 seconds. List the levers you can pull and the ones you can't. (GMTK: "How Game Designers Solved These 11 Problems"; GMTK: "How Games Get Balanced")

**Read balance data with care.** Raw win rate misleads: a character who beats one opponent every time and loses to another every time shows 50%. Check match-up charts, win rate by skill bracket, and pick rate. A balanced but unfun option just goes unpicked, as with Overwatch's Symmetra, who was redesigned. (GMTK: "How Games Get Balanced")

**Keep difficulty bumpy.** Include moments that feel too easy and moments that feel too hard. A perfectly linear power curve felt less satisfying than a bumpy one. Players tire after 30-40 minutes, so Spelunky puts the hump early and lets novelty drive the late game. Flow theory is a guide, not a promise. (IGC: "Jesse Schell - The Art of Game Design (Game Developers' Library ep03)"; IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)"; IGC: "How (and Why) to Design for "Repetition With Variety"")

**Tune character and content together, and be ready to throw work away.** Changing the player forces changes to levels. When a change makes a level trivial, move it or cut it. Rebuild a level from scratch once you know what it is, because first drafts are full of discovery fluff. Some sequences in The Last of Us Part II were redone about 25 times. (GMTK: "Why Does Celeste Feel So Good to Play?"; GMTK: "Was Steam Next Fest worth it? (Developing 14)"; GMTK: "Don't make this assumption about your players (Developing 10)"; GMTK: "Making The Last of Us Part II's Best Level")

**Loop through every area of the game on each pass.** Use Schell's elemental tetrad (aesthetics, mechanics, technology, story/theme) as the axes, and make a small improvement in each quadrant per loop. Comfort-zone-only games end up with beautiful art that doesn't feel good, or good mechanics in a buggy build. Neglected areas are often cheap: a week on palette and shaders can change how the game feels. (IGC: "GameDev as an Iterative Spiral")

**A feature isn't finished until it has sound and visible in-world feedback.** This also helps you estimate a feature's real cost. Schell says a feature needs at least two kinds of feedback. Juice usually gets left to the last week, so schedule it. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)"; IGC: "Jesse Schell - The Art of Game Design (Game Developers' Library ep03)")

**Prefer multiplicative polish to additive polish.** Additive polish improves one place, like unique art in one level. Multiplicative polish improves everything, like eyes that follow the character in every level. Solo developers should favour multiplicative. (GMTK: "How I polished my indie magnet puzzle game (Developing 12)")

**Invest in tools that make iteration one click.** Mark's tools included sliders that update all linked values, gizmos that show a mover's path, a prefab palette, and level order driven by file names, so reordering after feedback is a rename. With good tools, content arrives surprisingly fast. (GMTK: "The stuff no one tells you about game development (Developing 7)"; GMTK: "What it's like to release a game on Steam"; GMTK: "How I make puzzles for my indie magnet game (Developing 9)")

### Named frameworks
- **Seven approaches to a design problem.** Iterate quickly through cheap wrong answers. Identify which levers you can and can't pull. Make big changes. Flip the idea (Shovel Knight's paid checkpoint became a free checkpoint that pays you for breaking it). Solve it in another system (The Last of Us moved weapon upgrades to benches). Prefer fixes that solve several problems at once (the bubble in New Super Mario Bros. Wii both revives and lets weak players step out). Study player behaviour (Gears of War gives novices who never reload early a hidden damage boost). Then check side effects, check the budget, and re-test without telling testers what changed. (GMTK: "How Game Designers Solved These 11 Problems")
- **Miyamoto's rule:** a good idea solves several problems at once. Judge a feature by how many it solves. In Spelunky, descending a cave helped generation, gave a reason for bombs and ropes, and fit the theme. (GMTK: "How Game Designers Solved These 11 Problems"; IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)")
- **Power budget.** Every strength has a matching cost. Advantages spend budget and drawbacks refund it. Don't flatten options into sameness: a sniper against a shotgun is a better choice than two assault rifles. (GMTK: "How Games Get Balanced")
- **Win rate × pick rate matrix.** Respond differently to each of the four quadrants (Rainbow Six Siege). (GMTK: "How Games Get Balanced")
- **Continuous vs aspirational difficulty.** Continuous difficulty is how hard the game is trying to make you fail; it gives stress and relief. Aspirational difficulty is how much better play remains to reach; it gives achievement. Action roguelikes sit high on both. Meta upgrades to health lower the continuous axis. (IGC: "Challenge & Difficulty in Game Design")
- **Bug severity list.** Score each bug from 1 (cosmetic) to 5 (game-breaking) and fix in descending order. Run several QA rounds, because fixes cause new bugs. (GMTK: "I made a game about magnets (Developing 16)")

### Pitfalls
- **Tuning numbers before the game has proven itself.** (IGC: "Challenge & Difficulty in Game Design")
- **Difficulty by quantity only, or by big gaps.** Long jumps become unfair and uninteresting. (GMTK: "Analysing Mario to Master Super Mario Maker")
- **Complexity mistaken for depth.** Extra steps, reset traps and decoys add tedium, not challenge. (GMTK: "Don't make this assumption about your players (Developing 10)")
- **Spending days on details that don't matter,** such as a menu highlight carrying over from mouse to controller, instead of core gameplay. (GMTK: "What it's like to release a game on Steam")

---

## 9. Scope

### Principles

**Scope is focus. Decide what you won't do.** Quality per feature falls as the feature count rises: 30 weapons get less polish than 5, and the whole game feels worse. A big game is only as good as its weakest part, and players compare each part with the best game in that category. "Make smaller games" means fewer parts, not a shorter version of a big game. (IGC: "I Played 150 of Your Games; Common Problems (and Solutions!)"; IGC: "Develop Better Games, Faster, with "Design by Constraint""; IGC: "Indie Game Genres & Subtractive Design")

**Filter every idea with two questions: does it make the game easier to make, and does it make it better for players?** Good ideas pass both. Subtraction must add something: having no humans adds mood, and having only a boat adds focus. A good idea lets you take things away without taking anything away from the game. A solo developer is both creative director and producer. (IGC: "Indie Game Genres & Subtractive Design")

**Design by subtraction: find the core and cut everything that doesn't serve it.** Ico cut combat depth, extra characters, areas and UI until the game was about the bond between the boy and Yorda, then spent the savings on the castle and the animation. Fez's creator cut hearts and weight puzzles that didn't support world rotation, and the game got tighter each time. Don't over-subtract: Ico's combat is too thin. Ask of each feature: is it necessary? (GMTK: "Ico, and Design by Subtraction")

**Pair a developer constraint with a theme that justifies it to the player.** Players don't care what is easier for you. An island explains a single screen. "The gun is their arm" explains having one weapon. Undead, robots or dinosaurs make a small roster feel natural. Put the reason up front, not buried in lore. Theme can also delete systems: Pacific Drive limits crafting to car materials, and swapping fantasy for superheroes could delete a loot and outfit system. (IGC: "Develop Better Games, Faster, with "Design by Constraint""; IGC: "LUDOTHEMATICS: Harmony and Dissonance in Game Design"; IGC: "Turn-Based Monster Battling, Worldbuilding and Homage in "Terra Dentium"")

**Trade breadth for depth.** Darkest Dungeon has 16 unit types that differ a lot and develop over time, instead of 150 similar monsters. (IGC: "Turn-Based Monster Battling, Worldbuilding and Homage in "Terra Dentium"")

**Bigger isn't better. Do less, and do it very well.** Arkham Asylum's small, purpose-built space suited its mechanics, while the open-world sequels diluted combat and stealth. Measure a world by meaningful content per step, not by area. A game is an activity that happens in a place, not the place itself. (GMTK: "Batman Arkham Knight and the Scourge of Scale"; GMTK: "Deus Ex: Mankind Divided's Amazing Open World"; IGC: "Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis]")

**If the deadline is fixed, change the plan.** Wind Waker lost two dungeons, and Shadow of the Colossus went from 48 colossi to 16. Cut the mechanics that cause the most bugs, assets and story complexity. Restore a cut piece only if it proved its worth and the schedule allows. Cut hard when stalling: Mark went from 35 scenes to 14. (GMTK: "The hardest thing about finishing a game (Developing 15)"; GMTK: "Did I complete my 30 day game making challenge? (Developing 4)")

**When scoping by importance, build the three most important scenes first.** If a linear game needs nine scenes, build the three that matter most so it still makes sense, then add. A good film is three great scenes and no bad ones. (IGC: "They Were FORCED to Collaborate [EVERY Game from CollabJam]")

**Know which content multiplies cost.** Dishonored 2 cut a third non-lethal option because every outcome needed voice acting and later reactions. Seasonal level variants cost twice the build time. Let branches reconverge on shared beats. (GMTK: "Dishonored 2 Devs Explain the Clockwork Mansion"; GMTK: "The World Design of Banjo-Kazooie"; GMTK: "Anatomy of a Side Quest: Beyond the Beef")

**In a sequel, expand a few elements, not every axis.** "Bigger, better, more" is the common mistake (Banjo-Tooie, Dead Space 2). (GMTK: "The World Design of Banjo-Kazooie"; GMTK: "The Design of Dead Space - Part 2")

**Distinguish scope creep from analysis paralysis. Both are cured by a deadline and a minimal core.** Scope creep extends the path. Analysis paralysis takes small steps down many paths without committing. A jam mindset helps: a fixed time limit, the minimum mechanics, about five levels. (GMTK: "Why is it so hard to make game design decisions? (Developing 3)")

**Log ideas instead of rejecting them.** Keep a feature backlog with a rationale, a category and a status for each idea. At the start of each time block (for example three weeks of building and one of playtesting and review), choose what moves to "in progress". Nobody is shot down and no good idea is lost. (IGC: "Stopping Scope Creep without Crushing Creativity (Stream Highlights)"; IGC: "Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07)")

### Named techniques
- **Three subtraction categories:** characters (make the character a vehicle or object, or tell absent people through artifacts), levels (replay one space with a twist: arenas, boss rushes, anomaly games), and mechanics. (IGC: "Indie Game Genres & Subtractive Design")
- **Genre descoping.** Blow up one fun element of a big genre into a whole game: backpack inventory from dungeon crawlers, tower defence from RTS. "Don't make GTA, just make the bowling game from GTA." (IGC: "Indie Game Genres & Subtractive Design"; IGC: "I Played 150 of Your Games; Common Problems (and Solutions!)")
- **Scope telescope.** Zooming in cuts things out and makes what remains more defined. Grand Theft Auto began as a cops-and-robbers game in which you could also play the police. The police side was cut because it was less fun, leaving the criminal fantasy. Inventory Quest zooms in on the inventory, so the player is the inventory manager, not the hero. (IGC: "What Do "Professional" Game Design Documents Look Like?"; IGC: "Dungeon Crawling, Auto-Battling, and Game Design Minimalism in "Inventory Quest"")
- **Skills audit.** List what you can do well, what you want to learn, and what you can't do at all, and design the last group out. (IGC: "Develop Better Games, Faster, with "Design by Constraint""; IGC: "The Secret to GOOD Game Ideas [Practical Ideation Methods Explained]")
- **Kanban discipline.** Break cards down until each is finishable without questions. Give each card one owner, keep one or two items in "doing", add an "in review" column, and track dependencies. (IGC: "Manage Your GameDev Projects with Trello/Kanban")

### Pitfalls
- **Reading "small" as "short".** (IGC: "Indie Game Genres & Subtractive Design")
- **A constraint that visibly looks like a shortcut.** Triangle people justified only by "our creator was lazy" jokes read as cutting corners. (IGC: "Is Your RPG Actually a Single Player MMO? [GEOLAND Critical Playtest]")
- **Content generation that doesn't improve quality.** (GMTK: "The hardest thing about finishing a game (Developing 15)")
- **Blanket "out of scope" pushback that loses good ideas.** (IGC: "Stopping Scope Creep without Crushing Creativity (Stream Highlights)")

---

## 10. Working process and devlog lessons

### Principles

**Working faster than your skill hurts the design.** Baxter-Webb's critique of an AI-assisted strategy game: slow execution is where design thinking happens, because it gives you time to ask whether a feature is any good. Rushing many features in leaves unconsidered systems that are neither intuitive nor satisfying, with UI that looks like a stock-trading web app. Assistive tools are only worth it if the time they save goes into making the game better. (IGC: "The Hidden Cost of Vibe-Coding Games [Stream Highlight]")

**Discipline beats motivation. Use external deadlines tied to real players.** Motivation comes in waves. Promise a date to show a build to specific people (a meet-up, a class, a convention, a festival) and pair every deadline with a playtest. Self-set deadlines rarely work. Steam Next Fest worked for Mark as feedback, rehearsal and a deadline at once. Small consistent sessions beat marathon days. (IGC: "Why "Motivation" is Overrated"; IGC: "You Should Start a Dev Club (Stream Highlight)"; GMTK: "Was Steam Next Fest worth it? (Developing 14)")

**Protect momentum.** An MVP needs near-total focus. A month away made restarting very hard for Mark, and he worked on the game only about 9 of 24 months. A plan helps here: you can switch to another kind of work when burnt out, and you know what to do after a break. (GMTK: "Did I complete my 30 day game making challenge? (Developing 4)"; GMTK: "The one thing you need to finish your game (Developing 11)")

**When you keep hunting for a workaround, check whether the real fix would be quicker.** Mark spent longer on pixel-scaling compromises than remaking the art took. (GMTK: "I just changed my entire game (Developing 13)")

**Rebuild clean after the prototype proves the idea.** Throw out the prototype code, then add quality-of-life (controller, keyboard, drag-and-drop, saving) and juice. Keep tools and systems clean, because shoddy setup slows every level and kills motivation. (GMTK: "Sorry I stopped posting, but I made another game"; GMTK: "Did I complete my 30 day game making challenge? (Developing 4)")

**Put sound in early.** Even an on/off button click adds a lot of character. Mark added sound late and regretted it. (GMTK: "Did I complete my 30 day game making challenge? (Developing 4)")

**Build accessibility in as each feature is written.** Too early and it's thrown away; too late and it's a nightmare to retrofit. Make art neutral and tint it in code so colours can be user-configured. (GMTK: "How to make a good platforming character (Developing 6)"; GMTK: "What it's like to release a game on Steam")

**Alternate necessary work with fun work: "one for them, one for me".** Pair tutorial fixes and bugs with new weapons. Add metagame content only after the fundamentals work. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**Prototype in a week, polish for much longer. That gap is where schedules break.** Know when a mechanic is good enough and stop. Depth doesn't help if the mechanic only lasts five minutes. Mark's character controller alone took nearly two months. (GMTK: "Making It Takes Two's Best Level"; GMTK: "How to make a good platforming character (Developing 6)")

**Lead. The designer decides.** Design is a soft skill learned by discovery: judgement, empathy and analysis. You build confidence in your decisions by putting work in front of players. Make written principles your north star. (IGC: "Stop Looking For Game Dev "Advice""; IGC: "Kim Nordstrom - UP DOWN UP: Why some game companies succeed, while others fail [GDL ep05]")

**Own the result.** Post-mortems usually blame marketing or the market, but the cause is often design: the wrong audience, a better competitor, or weak combat feel. If a game's trailer is mostly walking, ask what the actual doing looks like. Known weaknesses at ship time are the hardest part of launch: Mark saw his "too short, too easy, too safe" reviews coming. (IGC: "Their Games "Failed" - What Did They LEARN? (Design Prof Reacts)"; GMTK: "What it's like to release a game on Steam")

**Play the genre and study its fans.** Ten to thirty hours of research play is cheaper than building without understanding what that genre's players enjoy. Read the genre's subreddit, at minimum for 45 minutes. Know its history: someone making roguelikes who has only played Hades lacks depth. Many failed survivors-likes missed what players actually value, which is farming and incremental growth more than dodging. (IGC: "Challenge & Difficulty in Game Design"; IGC: "Stop Looking For Game Dev "Advice""; IGC: "Game Marketing Advice with Chris Z"; IGC: "I Played 150 of Your Games; Common Problems (and Solutions!)")

**Get other eyes on the whole game.** Developers too close to the implementation can't see what the game must give a player (fantasy, emotional back-and-forth). Collaborators bring taste as well as skills. Playing and critiquing other people's unfinished games sharpens your own taste. (IGC: "You Shouldn't Aspire To Work Alone"; IGC: "9 Months of Dev… Pivot or Perish?")

**Treat each project as a chance to practise a clean process, and finish things.** The start is fun and the last 10% is boring. Ship a small version and make a better sequel later (Risk of Rain). Iterative show-and-review gives you evidence for when to quit or pause, instead of deciding out of boredom. (GMTK: "Sorry I stopped posting, but I made another game"; IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)"; IGC: "Why "Motivation" is Overrated")

**Step away from the keyboard.** List what you dislike, then find the fewest changes that fix it. (IGC: "Derek Yu - Spelunky (Game Developers' Library ep01)")

### Pitfalls
- **Juggling the game with other big work.** (GMTK: "Sorry I stopped posting, but I made another game")
- **Vague hope that the game will "coalesce".** Write a roadmap and milestones. (GMTK: "What it's like to release a game on Steam")
- **Premature entrepreneurialism.** Treating the game as a business before outsiders have validated it. (IGC: "Do You Suffer From Premature Entrepreneurialism? [Stream Clips]")
- **Copying the lone-genius survivorship story.** Stardew Valley was a high-quality clone of a game its maker knew well, so much of the design was already done, and he had a partner paying the rent. (IGC: "Jason Schreier - Blood, Sweat, and Pixels - Game Developers' Library ep04")

---

## Applying this to an action roguelite

These follow from the sources above and from common playtest rejections.

1. **Each prototype gets one question, written at the top of its brief, plus the indicators that will answer it.** For example: "Does pairing a scarce-ammo gun with a melee refill make players switch weapons several times per room?" Indicators: weapon switches per room; whether testers ever finish a room using only one weapon; whether they talk about ammo. If a build can't answer its question, it's the wrong build.

2. **Test the risky combination first and leave the known-fun parts out.** Dash, health and basic enemies are known quantities. The new part is the interaction you're betting on, such as resource refill through melee, or helpers. Test that in one handmade arena with grey shapes before any meta-progression, shop, story or generator. The playtest complaint "I can just dash and ignore the resources" is the classic case of a mechanic you can ignore. A good prototype exists to catch exactly that, and it should be caught before art goes in. The fix belongs to the Nova 111 lesson: build enemies and situations that can't be solved without the core verb, and make the safe option worse than the clever one.

3. **Prototype builds before levels, and start with two extreme archetypes.** For example, one all-gun build and one all-blade build, in a fixed room. If the two don't feel like different games to a tester within one run, upgrades will be "meaningless" however many you add. That is the 10,000 bowls of oatmeal problem: variation that changes numbers instead of situations. Each upgrade should change what the player does in the next room.

4. **Use the genre-standards vs innovations split to avoid being "a Hades clone".** List what an action-roguelite fan expects (responsive dodge, readable telegraphs, a varied item pool, short runs, meta progress). Then list your two or three innovations. If testers aren't excited by the innovations, swap them. If you have none, stop. Keep the standards honest, because a combat loop that competes with Hades or Isaac has to be best-in-class in feel.

5. **Hold the combat prototype to the genre's best for feel, judged by a fresh tester.** That means attack cancel windows, hit-stop, layered hit sounds, enemy reactions, and a clear signal when the player is hit. Ask the damage question every time: did the tester know what they did wrong in the last few seconds? A feature isn't done until it has sound and in-world feedback.

6. **Constraints must be the mechanic, not a bolted-on clock.** The jam lesson about countdowns applies directly to "an annoying countdown mechanic". A timer that only adds pressure is weak. One that changes what the player does, like a fuse they lay out themselves, is strong. If a tension source is only pressure, find the emotion it was meant to create and reach it by another route, such as rewarding speed or escalating enemies. (GMTK: "My Favourite Games From GMTK Game Jam 2026"; GMTK: "Should Designers Listen to Negative Feedback?")

7. **Don't judge an idea on paper.** A turn-based planning idea rejected in play as "not a fun video game" is what happens when the fun question goes unbuilt and untested. Make the cheapest playable version (paper, a spreadsheet, or one room) before writing design text. If an idea can't be prototyped in a few days, its scope is probably years.

8. **Run one test loop on a fixed rhythm with a fixed playtester.** Build, then a short instruction ("play three runs, ignore the art"), then watch a recording or ask the Fast Forward questions. Write down the problems before proposing fixes. The playtester judges by playing, so every cycle should end in something felt, and every report should say what was tested and what failed.

9. **Read playtest verdicts as symptoms.** "Confused" usually means the sense-making is overloaded: too many unrelated things, no through-line, or a theme that doesn't explain the mechanics. "Generic" means no innovation column, or innovations that don't reach the core verb. "Meaningless upgrades" means variation by numbers. Find the root cause and make a big change, not a 5% tweak.

10. **Stage the work and respect the gates.** First, one room where the core verb is fun to repeat. Then a variety prototype of a few weeks (enemy types that test different skills, two extreme builds, two room gimmicks). Then a vertical slice of one complete run at target quality with every key system present. Only then content and generation. The level generator is a known solution, so build it late, from handmade chunks and a golden path.

11. **Use the agent workforce with Baxter-Webb's warning in mind.** AI agents let you work faster than your design judgement. Every added system should pass DVF and the two-question filter (cheaper to make? better for the player?), and should be logged in the backlog rather than built on impulse. More agents means more features per week and therefore lower quality per feature, unless a gate stops content from landing on an unproven core.

12. **Tune with data-driven numbers in one place, and use big swings.** Keep enemy health, damage, ammo, refill rates and upgrade values in one data file with live reload. When something feels off, double it or halve it first. Tune categories, not individual items.

13. **Build the first minutes last.** Onboarding, tutorial text and story framing come after the slice shows what actually needs teaching. Early on, let new players win in the first 5-10 minutes.

---

## Where the sources disagree or it depends

- **Ugly prototype or early juice?** Most sources say prototype ugly. Mark makes an exception for visceral games, where feel is the question, and warns against using effects to hide an unfun core. Baxter-Webb insists ugly art must still communicate (colour and shape that tell the truth), and that solo developers may need a little beauty to stay motivated. For an action game, feel and readability belong in the prototype; decoration does not.
- **Novelty or proven formula?** Baxter-Webb tells jammers to pick a proven formula and execute it well, and says that without innovation you're making a worse existing game. The 80/20 (or 70/30, or 60/40) rules sit between those two. The share of novelty depends on stage and audience. The ratio matters less than putting the new part where the player spends their time.
- **Prototype everything first, or plan first?** "Make before you talk" and "no design doc before discovery" pull against Mark's lesson that a lack of planning cost him two years. The resolution in the sources is timing: explore first, and write a scope plan once the fun is found.
- **Listen to testers or protect the vision?** Valve, Mark and Baxter-Webb all treat feedback as data, not orders. They also say not to sand off everything interesting, and that the most common complaint (Mark's slow character) must be fixed even when it's painful. The deciding factors are frequency across independent people, whether the complaint is a barrier or the intended challenge, and whether it conflicts with the experience you're aiming for.
- **Who to test with?** Experts find exploits and depth problems but give bad advice. Novices find onboarding problems but are single-use. Developers see past jank but push their own taste. Target-audience players are the reference for tuning. Different questions need different testers.
- **Observed or wide?** Watching in person gives the richest data but changes how people play. Analytics and wide releases fix that but lose the "why". The sources recommend both, in stages: road test before stress test.
- **Remove friction or keep it?** Clear onboarding and no unintended barriers, yet productive discomfort (getting lost, tension, difficulty) is part of the pleasure. Zelda's deliberately slow menu was meant to encourage variety, but it pushed Mark toward a few favourites. Friction is good only if it's the intended challenge.
- **Smooth or bumpy difficulty?** Introduction-and-ramp structures argue for smooth teaching curves. Schell, Yu and Baxter-Webb argue for bumps, early humps and wobbling flow. Teach smoothly, and let challenge undulate.
- **Ambitious scope or small?** Mark's Developing series and Baxter-Webb's subtractive design push hard toward small. The jam-to-Steam catalogue shows small ideas growing into large games (GMTK: "100 Steam Games that started life during GMTK Game Jam"), and some sources warn that over-limiting yourself is also a failure. The consistent rule: quality per part is the constraint, so grow scope only where it keeps quality.
- **Simple hacks or clean systems?** Yu says players never see the code, so hacky is fine. Mark says shoddy tools kill motivation and the perk architecture should be clean (GMTK: "How I Coded the Perks in my Roguelike"). Hacky is fine in a prototype. Content pipelines and systems that many items will hang off should be clean.

---

## Questions to ask of any design

1. What single question is this prototype answering, and what will I see a tester do if the answer is yes?
2. Is the thing being tested the new, risky part, or something already known to be fun?
3. Is the 30-second activity fun on its own, in one room, with no meta, story or generator?
4. Can a player ignore the core mechanic and still succeed? If so, what content forces or rewards its use?
5. Do two builds made from the extremes of the item pool feel like different games within one run?
6. Does each upgrade or variant change what the player does, or only a number?
7. What are the genre standards here, what are my innovations, and would a genre fan be excited by the innovations?
8. Has anyone other than me played this? How many independent people, and from which audience?
9. Did I watch, or did I ask? What did testers do that they didn't mention?
10. For each piece of feedback: what is the underlying problem, how many independent people hit it, and is it a usability barrier or the intended challenge?
11. When the player took damage or failed, could they say what they did wrong?
12. Have I tried doubling or halving this number, rather than nudging it?
13. Does every feature have sound and in-world visual feedback, and is it readable in grey-box art?
14. What does this feature cost in content and bugs, and does it pass both "easier to make?" and "better for the player?"
15. If I cut this, would the player miss it?
16. Is a constraint I've chosen justified to the player by the theme, or does it look like a shortcut?
17. Am I adding content, story or systems on top of a core that hasn't been shown to be fun more than once?
18. What is the next date a real player sees this build, and what will that test be about?
19. Which part of the design am I avoiding thinking about, and is that a signal to pivot?
20. Am I working faster than I can judge whether each addition is good?

---

## Sources

- GMTK: My Favourite Games From GMTK Game Jam 2026 (https://youtu.be/awegilW3DTc)
- GMTK: 100 Steam Games that started life during GMTK Game Jam (https://youtu.be/usF4cpcxbZc)
- GMTK: How I Coded the Perks in my Roguelike (https://youtu.be/n1cd1FhVAWY)
- GMTK: How Rockstar fit an entire city into PlayStation 2 memory (https://youtu.be/cIbCxbrBCys)
- GMTK: What's the Point of Prototyping? (https://youtu.be/8tHJgtbj6rs)
- GMTK: How I Made Word Play (https://youtu.be/uuXrwA9nzM8)
- GMTK: How I got my demo ready for Steam Next Fest (https://youtu.be/29kb8ouCGLA)
- GMTK: Sorry I stopped posting, but I made another game (https://youtu.be/MHKRWmfcMBw)
- GMTK: How to find amazing game ideas (https://youtu.be/0m60QbT85Tc)
- GMTK: Can I fix Zelda's UI using Unity? (https://youtu.be/e4vsgC41bYg)
- GMTK: What it's like to release a game on Steam (https://youtu.be/5ycSvC0ZM0k)
- GMTK: I made a game about magnets (Developing 16) (https://youtu.be/dWe1pm5zbPw)
- GMTK: 10 Game Design Lessons from 10 Years of GMTK (https://youtu.be/Cm2_drGLGbc)
- GMTK: The hardest thing about finishing a game (Developing 15) (https://youtu.be/rIUkuB4WLss)
- GMTK: Was Steam Next Fest worth it? (Developing 14) (https://youtu.be/1aB23SbsZa4)
- GMTK: I just changed my entire game (Developing 13) (https://youtu.be/UlzgvZqig40)
- GMTK: How I polished my indie magnet puzzle game (Developing 12) (https://youtu.be/n8bqjpq0MIw)
- GMTK: The one thing you need to finish your game (Developing 11) (https://youtu.be/B6auN-GIUeM)
- GMTK: The World Design of Banjo-Kazooie (https://youtu.be/36wclKt4vdk)
- GMTK: Valve's "Secret Weapon" (https://youtu.be/9Yomqk0C6kE)
- GMTK: How Nintendo Solved Zelda's Open World Problem (https://youtu.be/CZzcVs8tNfE)
- GMTK: Don't make this assumption about your players (Developing 10) (https://youtu.be/2G84mU3WPaE)
- GMTK: How I make puzzles for my indie magnet game (Developing 9) (https://youtu.be/akeVPZLZejY)
- GMTK: The Unity Tutorial For Complete Beginners (https://youtu.be/XtQMytORBmM)
- GMTK: Why do God of War's Characters Keep Spoiling Puzzles? (https://youtu.be/cZgjRcYGkY8)
- GMTK: How Game Designers Solved These 11 Problems (https://youtu.be/rJZyPdYIbZI)
- GMTK: Three things that inspired me to finish my game (Developing 8) (https://youtu.be/05qcUU9DzQE)
- GMTK: The stuff no one tells you about game development (Developing 7) (https://youtu.be/iAxSqi5LBDM)
- GMTK: How to make a good platforming character (Developing 6) (https://youtu.be/ep_9RtAbwog)
- GMTK: What did people think of my game demo? (Developing 5) (https://youtu.be/OyWtPQfehKc)
- GMTK: Did I complete my 30 day game making challenge? (Developing 4) (https://youtu.be/0lhjLNYopHM)
- GMTK: Why is it so hard to make game design decisions? (Developing 3) (https://youtu.be/eE05LjNNenQ)
- GMTK: The mistake every new game developer makes (Developing 2) (https://youtu.be/ZMbIvmv25u0)
- GMTK: Making It Takes Two's Best Level (https://youtu.be/QbMF1nCiIkQ)
- GMTK: Dishonored 2 Devs Explain the Clockwork Mansion (https://youtu.be/JIZTk4QRRFE)
- GMTK: Making Ori and The Will of the Wisps' Best Level (https://youtu.be/gIdHTL18kTU)
- GMTK: The Games That Designed Themselves (https://youtu.be/kMDe7_YwVKI)
- GMTK: Making The Last of Us Part II's Best Level (https://youtu.be/KW4JlxAEAE0)
- GMTK: Should Designers Listen to Negative Feedback? (https://youtu.be/P05ONfLOqmY)
- GMTK: Why Does Celeste Feel So Good to Play? (https://youtu.be/yorTG9at90g)
- GMTK: How to Make Your First Super Mario Maker 2 Level (https://youtu.be/Vwj3On5o58U)
- GMTK: How Games Get Balanced (https://youtu.be/WXQzdXPTb2A)
- GMTK: How Snake Pass Became a Platformer Without Jumping (https://youtu.be/4NNPr2Ay4OM)
- GMTK: The Design of Dead Space - Part 2 (https://youtu.be/A1x6Jy2CYNo)
- GMTK: How Event[0]'s AI Puzzle Assistant Works (https://youtu.be/bCJw4hQkPj4)
- GMTK: Nintendo - Putting Play First (https://youtu.be/2u6HTG8LuXQ)
- GMTK: Deus Ex: Mankind Divided's Amazing Open World (https://youtu.be/USVr936aKzs)
- GMTK: How Jonathan Blow Designs a Puzzle (https://youtu.be/2zK8ItePe3Y)
- GMTK: Anatomy of a Side Quest: Beyond the Beef (https://youtu.be/yM1yR7WYqgM)
- GMTK: How Her Story Turns Video Clips into Clues (https://youtu.be/EFvbN3K6EA8)
- GMTK: Ico, and Design by Subtraction (https://youtu.be/AmSBIyT0ih0)
- GMTK: 3 Lessons from a Real-time, Turn-based Game (https://youtu.be/1ythOI5yEqw)
- GMTK: Analysing Mario to Master Super Mario Maker (https://youtu.be/e0c5Le1vGp4)
- GMTK: Batman Arkham Knight and the Scourge of Scale (https://youtu.be/Kvbnc-7Y0fE)
- GMTK: Super Mario 3D World's 4 Step Level Design (https://youtu.be/dBmIkEvEBtA)
- IGC: Do You Suffer From Premature Entrepreneurialism? [Stream Clips] (https://youtu.be/2ctmrhgISrQ)
- IGC: How I'm Designing Accessible Progression in My Game (https://youtu.be/bTCUuNsXc1w)
- IGC: The Hidden Cost of Vibe-Coding Games [Stream Highlight] (https://youtu.be/5cbonpAgR5A)
- IGC: On Prototyping Games & Evaluating Ideas (Stream Highlight) (https://youtu.be/-54wgwXf11s)
- IGC: You Should Start a Dev Club (Stream Highlight) (https://youtu.be/c9XLk_vjMhg)
- IGC: Mike Cook - Next Level: Making Games That Make Themselves (GDL ep09) (https://youtu.be/s14EfGPNHFk)
- IGC: Challenge & Difficulty in Game Design (https://youtu.be/FLCet4Z7zew)
- IGC: 100 Games Without Words (https://youtu.be/VbrH11UuYlo)
- IGC: Anna Anthropy - Rise of the Videogame Zinesters (Game Developers' Library ep08) (https://youtu.be/fDPSisWfWLk)
- IGC: 9 Months of Dev… Pivot or Perish? (https://youtu.be/CbWpsNs7nrg)
- IGC: "Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13] (https://youtu.be/saDqDQqfcMY)
- IGC: Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07) (https://youtu.be/RFSxLRBht14)
- IGC: The ULTIMATE Playtest Guide (https://youtu.be/zXNRJuc48Ek)
- IGC: Scott McCloud - Understanding Comics, The Invisible Art (Game Developers' Library ep06) (https://youtu.be/JQ_ieEtyt00)
- IGC: Game Mechanics & Systems Thinking (https://youtu.be/nkLmjJK3vOw)
- IGC: Doc's Recommendations December 2025 (https://youtu.be/dSfGxVIS2Fs)
- IGC: Visual Communication: Why Game Art Matters (https://youtu.be/SV1BBtD3hY4)
- IGC: Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th] (https://youtu.be/6JkczRxclog)
- IGC: Indie Game Genres & Subtractive Design (https://youtu.be/RkcmljWlvrs)
- IGC: How (and Why) to Design for "Repetition With Variety" (https://youtu.be/Jqh7SVpMR1o)
- IGC: Our Game is Nearly Ready to Test... (https://youtu.be/ZrjbnISKY58)
- IGC: I Played 150 of Your Games; Common Problems (and Solutions!) (https://youtu.be/8bYnlOE_pl0)
- IGC: Kim Nordstrom - UP DOWN UP: Why some game companies succeed, while others fail [GDL ep05] (https://youtu.be/c9E01EdVzwE)
- IGC: Stop Looking For Game Dev "Advice" (https://youtu.be/d5VdFScmXcM)
- IGC: Most Steam Demos Suck; Here's Why (https://youtu.be/1vtqBTX2Lzc)
- IGC: Jason Schreier - Blood, Sweat, and Pixels - Game Developers' Library ep04 (https://youtu.be/78qNeIrfI-w)
- IGC: GameDev as an Iterative Spiral (https://youtu.be/9L6XX9kDQyA)
- IGC: I Put Scary Fungus in My Game About Being a Builder Golem (https://youtu.be/qA4IY1uk7e0)
- IGC: Jesse Schell - The Art of Game Design (Game Developers' Library ep03) (https://youtu.be/zDVepE43Umc)
- IGC: Level Design Approaches for Solo Devs (https://youtu.be/OLXn6YYAk7M)
- IGC: Game Marketing Advice with Chris Z (https://youtu.be/O7GoWKwEwIk)
- IGC: Mixing 2 Incompatible Game Genres (Like an Idiot) (https://youtu.be/rxhwblfT0Cg)
- IGC: Why "Motivation" is Overrated (https://youtu.be/kUTFNgESEUg)
- IGC: Derek Yu - Spelunky (Game Developers' Library ep01) (https://youtu.be/-8K0bPGM2yk)
- IGC: They Were FORCED to Collaborate [EVERY Game from CollabJam] (https://youtu.be/ER-usmQH3BY)
- IGC: Game Genres - a Design Perspective (https://youtu.be/3KJbYdNP5js)
- IGC: LUDOTHEMATICS: Harmony and Dissonance in Game Design (https://youtu.be/uG-RPNilP-8)
- IGC: I Think I Broke Hexagod? | First Impressions Stream Highlights (https://youtu.be/11dC1f_z1Mw)
- IGC: Clean Twin (Indies Under the Knife) (https://youtu.be/os3k80_zojA)
- IGC: For Evelyn II: Shards of Creation (Indies Under the Knife) (https://youtu.be/8bXx538fh2U)
- IGC: Stopping Scope Creep without Crushing Creativity (Stream Highlights) (https://youtu.be/Xyl3tsZx4wQ)
- IGC: Answering Your Playtesting Questions (https://youtu.be/1Ro-cnFHVC8)
- IGC: UnderBoard (Indies Under the Knife) (https://youtu.be/mLiy_EQG7do)
- IGC: Develop Better Games, Faster, with "Design by Constraint" (https://youtu.be/sk4mpNuFGeE)
- IGC: Prototyping, Vertical Slices, and Planning a Complex Game (https://youtu.be/atUsa3BE7t0)
- IGC: You Shouldn't Aspire To Work Alone (https://youtu.be/TpVdL7NC-o8)
- IGC: Manage Your GameDev Projects with Trello/Kanban (https://youtu.be/-SqcrlAarGo)
- IGC: Making a ROGUELIKE? Watch This First... (https://youtu.be/0cvu_ZyBv8g)
- IGC: Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More (https://youtu.be/BqUlDU9EkWw)
- IGC: LinkedIn Wants Game Devs to Train its A.I... so I "Helped" (https://youtu.be/qtxtlYeo0NA)
- IGC: Their Games "Failed" - What Did They LEARN? (Design Prof Reacts) (https://youtu.be/3mJY4jMpSzQ)
- IGC: Can an Idea be TOO Unique? [I Review Your Games] (https://youtu.be/M25SZmZEZJQ)
- IGC: Game vs Level Design [explained with Golf and Robots] (https://youtu.be/R7N1XUKL5JE)
- IGC: PhD Designer Reviews Your Games: Skeleton Special (https://youtu.be/DA5VnAEQULI)
- IGC: Is Your RPG Actually a Single Player MMO? [GEOLAND Critical Playtest] (https://youtu.be/ZIHvL1M3rAg)
- IGC: What Do "Professional" Game Design Documents Look Like? (https://youtu.be/fk-rQlrNYZ8)
- IGC: Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis] (https://youtu.be/0iso1hZeP_M)
- IGC: Game Design Documents - a Minimalist Approach (https://youtu.be/uBxYGFRi-S4)
- IGC: Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review) (https://youtu.be/-p2LzEPPQLk)
- IGC: The Secret to GOOD Game Ideas [Practical Ideation Methods Explained] (https://youtu.be/LMOCQNcMleg)
- IGC: Physics-Based Platforming, Level and Character Design in "SpHero" (https://youtu.be/B8BrmJjyOJY)
- IGC: Dungeon Crawling, Auto-Battling, and Game Design Minimalism in "Inventory Quest" (https://youtu.be/f-dt5oc5aPs)
- IGC: Turn-Based Monster Battling, Worldbuilding and Homage in "Terra Dentium" (https://youtu.be/hG-a_7yFaHA)
- IGC: What Makes a Good Twin-Stick Shooter? (Kiloton Playtest) (https://youtu.be/GWEY3Z4BcRQ)

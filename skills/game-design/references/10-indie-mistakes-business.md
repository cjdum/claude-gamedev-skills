# Chapter 10: The mistakes indie developers keep making, and the market

## Summary

- **The most common indie failure is building content, story and systems on a core that has never been shown to be fun.** Prove one small unit of play (one arena, one weapon, five minutes) with outside players before anything else. If you do not have a fun five minutes, you do not need an hour.
- **Scope is a quality decision, not a size decision.** Every extra feature lowers the polish of every other one, and players compare each part with the best game that has it. Cut whole categories of work, and give each cut a player-facing reason.
- **The market is mostly decided before marketing starts.** Genre, audience, hook, platform, art style and how good the game feels are all marketing choices. "My game failed because of the algorithm" is almost always a design or positioning failure in disguise.
- **A sellable idea is mostly familiar with one sharp twist** (about 70-80% proven, 20-30% new), and the twist must be visible in one sentence, one capsule image and the first seconds of a trailer.
- **Genre fans, not "casuals", are who finds an indie game.** They have played more of the genre than you, they expect its standards, and they will spot a smaller, worse copy at once. Give them the standards, beat the leader on one or two axes, and be generous where they care.
- **A demo is marketing, not a playtest.** Validate with ugly prototypes and friendly testers first; ship a demo only when you know the game is fun, and make its first minutes a win.
- **Watch players instead of asking them.** Players are right that something feels bad and usually wrong about why. Record the problem, not their fix.
- **Own the outcome.** Developers who blame genre, luck or the market learn nothing; the ones who ask "which decision of mine caused this?" improve.

---

## 1. The root mistake: content before a proven core

**Build in layers: a good core first, then the loop, then content, then balance.** Mark Brown shipped Word Play in seven months by refusing to change the order. First, a juicy spelling interaction working on every input. Then the roguelike loop (rounds, shop, perks). Only then perks "all day", and last QA and tuning. The milestone that mattered was a playable end-to-end loop, not polish (GMTK: "How I Made Word Play"). The same order appears as Tynan Sylvester's dependency stack. Foundations go at the bottom and enrichment on top. If you strip away everything above the base, it should still be fun, so build first the system that supports the most other systems (IGC: "Tynan Sylvester - Designing Games").

**Use the pyramid check: mechanics, then mode, then mood.** Joe Baxter-Webb splits a game into three layers. "Genre" is what the player does moment to moment (character, camera, controls). "Mode" is the structure across sessions (roguelike, deck-builder, Metroidvania). "Mood" is the aesthetic layer (cozy, horror). If the base is not fun, nothing above it rescues it. So do not build a level generator until the game is fun to play once. Do not produce levels, enemies, weapons, story or characters until the base activity has proven compelling more than once. Starting from mood ("a cozy game", "a horror game") leaves you unsure what is fun, and it produces art you are too attached to cut (IGC: "Game Genres - a Design Perspective").
- *Application:* list everything built so far and put each item on its layer. If the top layers are thick and the base is untested, stop producing content.

**Separate the game from its content, and do not mass-produce content until the rules are settled.** Content is anything repeated with variation: levels, enemy variants, story beats, unlockables. Levels exist to test the player's grasp of mechanics, so you cannot design them well until the mechanics are known. Joe's image: building an 18-hole course before golf was invented (IGC: "Game vs Level Design"). Dragon Age: Inquisition's engine switch led to level design before any mechanics existed, which the hosts call fundamentally backward (IGC: "Jason Schreier - Blood, Sweat, and Pixels").

**Get feel up to the genre's best in a tiny grey-box before making locations.** The feedback sessions keep showing the same pattern:
- *Power Champions,* a hack-and-slash, arrived with story, voiced cinematics and four characters, while attacks rooted the player in place and enemies piled into an unreadable blob. The fix: one level, one character, no dialogue, brought to the quality of Diablo or Hades and tested on 10-20 people (IGC: "Does This Hack & Slash Make The Cut?").
- *Fade,* a gorgeous solo Souls-like demo, lacked layered hit sounds, flinches and a readable health bar. A trailer hides missing feedback; a playable demo exposes it (IGC: "Indie Soulsborne 'Fade: The First Chapter'").
- *For Evelyn II* had a big world and story but few interactions. Joe calls this "fantasy storyteller-itis": building a world to tell a story and neglecting what the player does. Players will not push through dull play to reach the plot (IGC: "For Evelyn II").
- *Neon Sword,* a solo cyberpunk open world, was atmospheric and empty. A game is an activity that happens in a place, not the place (IGC: "Why You (Probably) Shouldn't Make an Open World Game").

**"Players stop dead to attack, controls feel mushy, then levels and characters are piled on top."** That is the most common pattern Joe found after critiquing about 150 games. The fix is one tasty, toy-like interaction (Wispy Dreams' kick), polished and then reused in many contexts. Quality per feature falls as feature count rises: thirty weapons get less polish than five, so the whole game feels worse (IGC: "I Played 150 of Your Games; Common Problems").

**Use staged production: a mechanical prototype, then a variety prototype, then production.** (IGC: "How (and Why) to Design for 'Repetition With Variety'").
1. *Mechanical prototype.* A single repeatable unit of fun, tested by real players on controls and engagement. It is not a feasibility test ("can I code a jump?").
2. *Variety prototype.* For a few weeks, let yourself overscope. Try every direction to find where variety will come from and which tools you need (level editor, data pipeline).
3. *Production.* Start only with a clear plan for what repeats, how it varies, and what any story is for. No Steam page or public promise before this point.

Projects speed up when the developer knows both the repeating base and its variety; projects that drag lack that vision.

**Order the slice: gameplay prototype, then vertical slice, then full production.** A vertical slice is 5-60 minutes at representative final quality, with all key systems present. Make no 100 levels or 50 weapons before it exists. Keep prototypes ugly and separate from art-style work, because pretty graphics blind testers to the mechanics and make you reluctant to change things. Develop art style and story in parallel, and join them at the slice (IGC: "Prototyping, Vertical Slices, and Planning a Complex Game").

**Prototype selectively.** Test only the combination you do not know works. Joe held back damage and health until about week 8 of his golem game because he knew those work. Delay menus, shops and inventory until the core activity is fun for ten minutes. A pause menu built at the start is wasted if the game gets binned (IGC: "I Put Scary Fungus in My Game About Being a Builder Golem").

**Test the core with outsiders before calling it a game.** Two false beliefs kill projects. One is "it felt cool in my head, so it'll be fun". The other is "I can only tell if it's fun once the game is built" (GMTK: "The mistake every new game developer makes"). Our brains are poor game simulators, so make the thing before you talk about it. Most prototypes fail: Luke Muscat says at least half of his hundreds were not fun. A failed prototype that costs weeks instead of years is a success (GMTK: "What's the Point of Prototyping?"; "How to find amazing game ideas").

**Pitfalls**
- *Polishing art, story or code before the design is known.* You can redraw art and fix bugs, but a shallow design can sink the whole project (GMTK: "The mistake every new game developer makes"). Fix: a prototype with stolen art, no music, no story and no name.
- *Building a pile of systems before finding the fun part.* Heat Signature took years because "go inside spaceships" needed many systems built before the fun (ship combat) was found (GMTK: "The Games That Designed Themselves"). Fix: build rough, find the most fun part, then strip everything else and rebuild around it. Ape Out's grab-and-throw became the whole game.
- *Starting with ready-made assets.* A big stock of assets lets you build too much before the core works (IGC: "Clowns and Ghosts and Freaky Cameras!").

---

## 2. Validation: is this worth making at all?

**Test every idea for desirability, viability and feasibility (DVF).** (IGC: "On Prototyping Games & Evaluating Ideas").
- *Desirability:* is it good for the player? Is it fun and wanted?
- *Viability:* how much will it cost in time and content?
- *Feasibility:* can I build it?

Most beginners test only feasibility ("can I do procedural generation?"). Viability numbers ("30 relics") stay guesses until a pipeline exists. After building a few items you learn which kinds are expensive and rebalance the counts.

**Run the four Ds at every scale.** Discovery and definition decide what to make; development and delivery make it right. They overlap continuously, but one dominates at each stage. This is "fractal": the whole game passes through all four, and so does each feature, such as a new boss. A true prototype can be thrown away. If you have already decided to make it, it is development, not a prototype. A design document written before discovery defines things before you know what you can viably make (IGC: "On Prototyping Games & Evaluating Ideas").

**Run Mark Brown's three-question test: can I make it, will it stand out, is it fun?** For the first, use the scope rule of thumb. If the gameplay prototype took 1-2 days, the game is 1-2 years of work. If the prototype took two weeks, the game will be very long. The second needs a hook (section 6). The third can only be answered by playing (GMTK: "How to find amazing game ideas").

**Check demand cheaply before committing years.** Chris Zukowski's test: put a free, ideally browser-playable, jam-sized version on itch.io for one to two months. A view spike peaking near 5,000 signals a real audience. You cannot "overexpose" a game this way, because the audience is far bigger than developers assume, and early itch players tolerate jank (IGC: "Game Marketing Advice with Chris Z"). Vampire Survivors began as a free HTML5 game before it became a product (IGC: "Derek Yu - Spelunky").

**Treat difficulty recruiting testers as data.** If you cannot find people willing to try the idea, that warns you about the concept. One developer whose game flopped found testers hard to recruit, and their feedback was "too mobile for Steam" (IGC: "The ULTIMATE Playtest Guide").

**Use "take my money" reactions as the signal, not your own determination.** Joe's "premature entrepreneurialism" is treating game-making as a business before anyone has shown they want what you make. Several jams or small releases where outsiders say they would pay are the validation. Wanting to finish is not (IGC: "Do You Suffer From Premature Entrepreneurialism?"). Appeal can be tested with pictures alone: concept art and characters shown early. Engagement needs playtests (IGC: "Your Game Must Do These 2 Things").

**Prove what you promise.** People buy into a promise in proportion to what you have already shown you can do, so shrink the gap between proven and promised. Prove the risky part cheaply and early, to investors, collaborators or yourself. Paradox cancelled a game that had too many "firsts" (IGC: "Kim Nordstrom - UP DOWN UP"). Darkest Dungeon's Kickstarter worked because animatics and a thorough design document proved the style. Imagine Software's grand "mega-game", hyped before it existed, helped kill the company (GMTK: "The Rise and Fall of Britain's Bedroom Coders").

**Pitfalls**
- *Calling v0.1 a prototype.* A prototype answers a question and gets thrown away. Fix: write the question first.
- *Feasibility tests forever.* Proving you can build things says nothing about whether anyone wants them. Fix: every test must touch desirability.
- *Pivoting for the wrong reason.* Pivot for design reasons, not because something is technically hard. And beware post-rationalising a lucky pivot (IGC: "9 Months of Dev... Pivot or Perish?").

---

## 3. Scope: focus, subtraction and constraints

**Read "make smaller games" as "make games with fewer parts".** It does not mean shorter versions of big games. The smaller the game, the higher the quality of each part. A big game is only as good as its weakest part, and players compare every part with the best game in that category (IGC: "Develop Better Games, Faster, with 'Design by Constraint'"; "Indie Game Genres & Subtractive Design").

**Filter every idea with two questions: does it make the game easier to make, and does it make it better for players?** Good ideas pass both. A solo developer is both creative director and producer. Miyamoto's rule, quoted repeatedly by the hosts, is that a good idea solves several problems at once. In Spelunky, "descend a cave" made generation easier, because gravity helps the player. It also gave a reason for bombs and ropes, and it fit the theme (IGC: "Indie Game Genres & Subtractive Design"; "Derek Yu - Spelunky").

**Subtract from three categories: characters, level design and mechanics.** (IGC: "Indie Game Genres & Subtractive Design").
- *Characters.* Make the character a vehicle or object (Pacific Drive's car, Dredge's boat). Or make humans absent and tell them through artifacts (Gone Home, Portal). Or play roles through UI and documents (Papers, Please; Reigns). A person who must also get the "three Cs" (character, controls, camera) right is costly.
- *Level design.* Replay the same space with a twist: anomaly games, arena combat (Hyper Demon), boss rushes, or difficulty that makes players repeat content.
- *Mechanics.* "Genre descoping": take one fun element of a big genre and make it the whole game. Backpack inventory games come from dungeon crawlers; tower defence came from RTS.

AAA open worlds use 10-40+ level designers, which is why they are out of reach for tiny teams. Subtraction must add something for the player: no humans adds mood, and a boat adds focus.

**Use design by constraint, with a "blue/green" pairing.** (IGC: "Develop Better Games, Faster, with 'Design by Constraint'").
1. Do a skills audit: what you do well, what you want to learn, what you cannot do at all. Leave the last group out of the design.
2. Pick one to three constraints that remove whole categories of work (single screen, one weapon, no visible characters, one level, no story).
3. Mood-board games that share the constraint, since most developers lack reference points beyond big games.
4. Pair each developer constraint (blue) with a player-facing theme (green) that makes it look intentional. An island explains a single screen. "The gun is their arm" explains having one weapon.
5. Put that reason on the front of the store page, not in buried lore.

Players do not care what is easier for you, so a constraint shown without a reason reads as a shortcut. *Sphero,* a ball with no reason to be a ball, reads as a placeholder. Rock of Ages and Katamari give their balls a reason (IGC: "Develop Better Games, Faster..."; "Physics-Based Platforming... in 'SpHero'").

**Treat scope as a telescope.** Zooming in cuts things out and makes what remains sharper. GTA began as cops-and-robbers where you could play the police; the cop side was cut because it was less fun, and that left the criminal fantasy (IGC: "What Do 'Professional' Game Design Documents Look Like?"). Inventory Quest zooms in on one subsystem of a dungeon crawler, managing an auto-battling hero's backpack. That gives focus, lower cost and a selling point at once (IGC: "Dungeon Crawling, Auto-Battling... in 'Inventory Quest'"). Shrink a big inspiration to one slice: "Don't make GTA, just make the bowling game from GTA" (IGC: "I Played 150 of Your Games").

**Design by subtraction around a core.** Fumito Ueda's question for each feature: is it necessary to what you are trying to accomplish? Ico removed combat depth, extra characters and UI so that every remaining mechanic carries the bond with Yorda. Fez's creator cut hearts and weight puzzles because they did not support rotating the world. Do not over-subtract, though: Ico's combat is too thin (GMTK: "Ico, and Design by Subtraction"). Arkham Asylum's purpose-built space suited its stealth and combat. The open-world sequels diluted both with padding, and the director's lesson was to do less but do it amazingly well (GMTK: "Batman Arkham Knight and the Scourge of Scale").

**Write "never" rules.** Negative constraints are easier to enforce in review than positive goals. Witcher 3 banned plain fetch quests: every quest needs a twist. Shovel Knight's five-person team added only what all five agreed fit "Mega Man, but a digging knight" (IGC: "Jason Schreier - Blood, Sweat, and Pixels"). Once a theme is locked, use it as a filter: "it's a samurai game, so no bazookas" (IGC: "I Played 150 of Your Games").

**Plan once the fun is found, then lock content and polish.** Do not plan heavily before the prototype has found the fun. But once it has, write a plan that lists what is in the game, and by implication what is not, or development drifts ("aimlessly noodling"). Mark's working time was about 9 of 24 months, partly because other work broke momentum (GMTK: "The one thing you need to finish your game"). If the deadline is fixed, change the plan. Cut the mechanics that cause the most bugs, assets and story complexity, as Wind Waker, Shadow of the Colossus and Dark Souls all did. Get a complete beginning-to-end version first, then set a content lock. After the lock, every playtest makes the game better (GMTK: "The hardest thing about finishing a game").

**Tell scope creep apart from analysis paralysis.** Scope creep extends the path. Analysis paralysis takes small steps down many paths and never commits. Mark's magnet game drifted from platformer to puzzle game, and he froze trying to keep both. The cure for both is a deadline and a minimal set of core features, the "game-jam mindset": one month, the minimum mechanics, about five levels (GMTK: "Why is it so hard to make game design decisions?").

**Log ideas instead of rejecting them.** Keep a spreadsheet: feature, rationale, category, status. Categorise each feature by the pillar or experience it serves. Work in fixed blocks (for example three weeks building, one week playtesting), and at the start of each block pick what goes "in progress" while the rest stays "on hold". Nothing is lost and nothing creeps in unchosen (IGC: "Stopping Scope Creep without Crushing Creativity"). Sylvester calls the same idea an "idea reservoir" (IGC: "Tynan Sylvester").

**Budget for content costs you cannot see.** Every branch multiplies. Dishonored 2 cut a third non-lethal option for one target because each outcome needs voice acting and later reactions (GMTK: "Dishonored 2 Devs Explain the Clockwork Mansion"). Prototyping takes a week, but polish takes far longer, and that gap is where schedules go wrong (GMTK: "Making It Takes Two's Best Level").

**Make something only you could make.** Mix what you care about with what an audience will like (IGC: "Our Game is Nearly Ready to Test..."). The hedgehog concept asks three overlapping questions: what are you passionate about, what can you be best at, and what can make money? Zachtronics' most formulaic game (Opus Magnum) did best, and their departure (Ironclad Tactics) did worst. Supergiant built each game on the last (IGC: "Kim Nordstrom - UP DOWN UP").

**Pitfalls**
- *Reading "small" as "short".* A two-hour open-world epic is still an open-world epic. Fix: cut categories, not minutes.
- *Building a smaller copy of a giant premise* ("GTA with a cyberpunk skin"). Fix: limit the player's role to what it needs. Dredge never lets you leave the boat, and Hotline Miami has no driving (IGC: "Why You (Probably) Shouldn't Make an Open World Game").
- *Sequel or expansion bloat.* Banjo-Tooie expanded every axis at once. Fix: expand a few elements, not all (GMTK: "The World Design of Banjo-Kazooie").
- *Restarting every time a new idea appears.* If you always restart, you only ever practise beginnings. Save the idea for the next game (IGC: "Scott McCloud - Understanding Comics").
- *Working faster than your skill.* Joe reviewed an AI-assisted strategy game that was bloated with unconsidered systems and web-app UI. Building slowly is where design thinking happens, and the overlap between what you can do and what is good for the project is productive. Assistive tools must buy time to improve the game, or you lose the learning as well (IGC: "The Hidden Cost of Vibe-Coding Games").

---

## 4. What the hosts keep seeing in feedback sessions

These come up again and again in Indie Game Clinic's critiques and Mark's own devlogs. Each is cheap to fix and expensive to ignore.

### 4a. Weak feel and missing feedback

**Action games depend on juice, so feedback is not late polish.** Moments of success and failure need VFX, sound and hit reactions. Enemies that just vanish when hit are not good enough, and "it's a prototype" is no excuse if you send it as an action game (IGC: "Thanks for 40k Subs!!!"). A feature is not complete until it has sound and visible in-world feedback, and adding that also helps estimate a feature's real cost (IGC: "What Makes a Good Twin-Stick Shooter?"). VFX, sound and animation are how a game communicates; they are not decoration (IGC: "Make a SELF-EXPLANATORY Game").

**Run the damage test.** Can the player tell they were hit without looking at the health bar (IGC: "Fade")? After taking damage, do they know what they did wrong in the last few seconds? Fairness is perceived, not calculated (IGC: "What Makes a Good Twin-Stick Shooter?").

**Layer hit sounds.** Use the weapon's impact sound plus a separate sound for the target's reaction. If a barrel makes a more impactful noise than an enemy, the enemy hit is wrong (IGC: "Clowns and Ghosts and Freaky Cameras!"; "Fade").

**Treat a game as toys strung together by goals.** Each toy (the sword, picking up coins, opening a chest) must feel good alone. No one cares about the challenge if the moment-to-moment hit does not feel good. Do not make ten weapons if the first is not fun (IGC: "Your Game Must Do These 2 Things"). Twisted Tower succeeded as a set of toys (smashable crates, throwable items, materials with different hit effects), and Joe adds that in action games moment-to-moment interaction matters more than challenge (IGC: "Twisted Tower Demo First Impressions").

### 4b. Choices that are not choices

**Give every weapon and ability a reason to be chosen.** If melee does not reliably kill and a ranged weapon does as well or better, melee is dead weight (IGC: "Clowns and Ghosts and Freaky Cameras!"). Three moves that do not feel different from each other, or a dash that does not feel like a dash, are failures of differentiation (IGC: "Thanks for 40k Subs!!!").

**Make upgrades change behaviour.** A dash that leaves a fire trail, mines spawned by dashing, and summoned flame walls all change how you play. Offering a few early signals that unlocks will matter (IGC: "'It Consumes'"). A new toy (a triple-shot, a grapple) beats a stat bump. If you will get every upgrade eventually, in any order, they are not a choice. Without a build-defining decision the player is not invested (IGC: "Twisted Tower"). Skill trees fail the same way: unlock-everything trees, percentage boosts and basic moves gated behind points (GMTK: "Building Better Skill Trees").

**Run the "but" sentence test.** Write a sentence about your game with a "but" in the middle that names competing goals. Bad North works: saving the houses means leaving the hill. Even twitch games need small split-second choices (play safe, or go for the coins). Difficulty from more health, shorter timers or stricter rules appeals only to a niche, and most players want hard, interesting decisions (IGC: "Your Game Must Do These 2 Things").

**Make sure the headline mechanic cannot be ignored.** A mechanic you can ignore while the rest of the game proceeds has no depth. A Picross-plus-monsters game failed because the combat on top was irrelevant to the puzzle beneath (GMTK: "The mistake every new game developer makes"). In Nova 111, puzzles ignored the real-time element and easy combat made the clever kills optional. Players take the easy, boring option unless the risky, fun one is forced or rewarded, so build some content that only the headline mechanic can solve (GMTK: "3 Lessons from a Real-time, Turn-based Game"). Watch Dogs: Legion's "play as anyone" system was clever, but no mission ever made the choice of character matter (GMTK: "How Watch Dogs: Legion Generates Infinite Londoners").

**Scale difficulty by enemy damage, not enemy health.** Bullet sponges feel bad in a game meant to feel brutal. And if a skilled reviewer never dies in your demo, there is no peril (IGC: "Twisted Tower").

### 4c. Onboarding that loses players in minutes

**Let the player win first.** Keep difficulty low for at least the first 30 seconds. Skill games designed around the designer's own mastery are too frantic at the start (IGC: "Thanks for 40k Subs!!!"). In a demo, tilt the first 5-10 minutes toward wins. A first boss that kills in three hits teaches nothing. Dark Souls' unwinnable opener only works for franchises with built-in audiences. Onboarding is not just tutorials: it is how you make the player feel good about continuing (IGC: "Clowns and Ghosts and Freaky Cameras!"; "Turn-Based Monster Battling... in 'Terra Dentium'").

**Hook the player on the fantasy before teaching systems.** Teach only what is needed to reach the fun. Delay system-heavy teaching (weapon degradation, inventory upgrades) "by about 400%". Write a user journey for minutes 0-10, 30 and 60, and ask at each point whether the player would be excited (IGC: "Can We Fix a Flopped Kickstarter Game?").

**Do not bring things up until they are immediately relevant.** Do not explain what the screen already shows. Show a resource and let players discover its use, then explain it on hover. Keep a persistent rules reference (keyword tooltips) for players returning after 100 days (IGC: "Decks & Tiles & Tactics, Oh My!"). Joe would rather have no decisions in the first minute than pick one of five things he does not understand (IGC: "Live Game Crit: Night of the Werewolf...").

**Make sure the tutorial survives a player who skips text.** Real players skip, experiment and miss steps. Have them do the action and teach one thing at a time (IGC: "actual Satan reacts to new city-builder"). In action games, do not make the player read. A short stretch of just pulsing and shooting would have taught It Consumes better than paragraphs (IGC: "'It Consumes'"). If a viewer plays 20 minutes without touching the real game, the tutorial is too long (IGC: "4 Unpublished Horror Games...").

**Cut friction before the core loop.** Multiple menus, device selection and broken controller prompts all delay the first sight of the game (IGC: "Clowns and Ghosts and Freaky Cameras!"). Do not make players wait for the thing that defines the genre. UnderBoard might start the player with two party members (IGC: "UnderBoard").

### 4d. Illegibility

**Show all state.** Untooltipped resources, unclear map tiles and hidden cause and effect all lose players (IGC: "Thanks for 40k Subs!!!"). Hidden caps ("max 5 miners", unstated) feel arbitrary; show "3/5" and why (IGC: "Cosmic Outpost"). Joe's line: if it's just "I can't tell what's going on", that is a design issue, not a bug (IGC: "Live Game Crit").

**Keep characters readable against the world.** Separate character and background by colour, not just value. Grey-on-grey and purple-on-purple are recurring failures, and gore piles should fade so enemies do not vanish into them (IGC: "Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games)"). Pull the camera back when spatial planning matters. A close camera produces reactive "ghost train" play where things appear and you respond (IGC: "Clowns and Ghosts and Freaky Cameras!"; "What Makes a Good Twin-Stick Shooter?").

**Make enemy silhouettes predict behaviour** (Isaac, Hades). Do not give one name to enemies with different attacks (IGC: "What Makes a Good Twin-Stick Shooter?"). Do not use a mini-boss-looking monster as repeated fodder (IGC: "Fade").

### 4e. No goal, no through-line, no rhythm

**Give the moment a larger purpose.** Individually good events that do not connect feel like a stand-up set of unrelated jokes. If a game with plenty of content feels dull, the problem is often content scheduling, not quantity. Rearrange the existing parts into a rhythm with a larger goal and a reason to return to base before adding more (IGC: "I Played 150 of Your Games"). A kill-all-enemies counter on a wandering map is an uninspiring goal (IGC: "Clowns and Ghosts and Freaky Cameras!").

**Make the small loop visibly feed the larger loops.** In Underneath, killing and looting did not quickly become upgrades or quest progress, and long-term goals depended on random generation. The whole game collapsed into "run forward and hope" (IGC: "Procedural Generation... in 'Underneath'").

**Avoid dead turns.** Every round should offer a decision (IGC: "Champagne").

### 4f. Theme, tone and the wrong inspiration

**A confused theme causes confused gameplay.** If players cannot tell what they are building or why, they cannot make meaningful decisions. Test themes early (IGC: "I Played 150 of Your Games"). Make sure theme and mechanics agree. A "Zen relaxation" colour game built from frantic scribbling, countdowns and score-chasing failed both pillars. Check every pillar against input, art, pacing, feedback and typography (IGC: "Can This Colour-Mixing 'Zen' Game Relax Me?").

**Commit to one tone.** Heavy gore with goofy enemies does not gel, and a game between horror and power fantasy lands neither (IGC: "Clowns and Ghosts and Freaky Cameras!"; "Twisted Tower"). Mixing pixel art, low-poly 3D and hand-drawn items looks bad (IGC: "For Evelyn II").

**Learn from small games at your scope, not AAA.** An AAA-only media diet produces unrealistic scope, such as Cyberpunk-scale open worlds with nothing to do between stops (IGC: "I Played 150 of Your Games"). Hold your game to the standard you would apply to others'; many developers would not play their own game if someone else released it (IGC: "We Need to Talk About Platformers").

**Add story only if the genre's audience wants it.** Players of run-based action games mostly do not want dialogue interrupting play. Hades is the exception because its writing is exceptional, so do not copy Hades' story if you lack its writing (IGC: "9 Months of Dev... Pivot or Perish?"). Keep "vibes per word" high, and never let story push the real loop out of a prototype (IGC: "Don't Let a Bad Story Hurt a Good Game"). A badly written story added to a good action game makes it worse (IGC: "Story in Games: Characters & Dialogue").

### 4g. Fixes left undone

**Apply the feedback.** Developers often leave easy half-hour fixes undone (IGC: "Decks & Tiles & Tactics"). Mark knew about problems in his magnet game but left them because levels were already built on them, and the rushed late levels were rated worse (GMTK: "What did people think of my game demo?"). If you keep hunting for a workaround, check whether the real fix would take less time. Mark spent longer on pixel-scaling compromises than remaking the art took (GMTK: "I just changed my entire game").

---

## 5. Feedback: listen, interpret, keep the vision

This is covered in depth in the playtesting chapter; here are the parts that bear on avoiding indie failure.

**Test before the vision feels finished.** The vision is foggier and more malleable than you expect, and feedback sharpens it rather than corrupting it. One developer waited a year and then learned his Metroidvania's opening was too long, too hard and slow to show the unique mechanics. Redoing finished work was crushing (IGC: "The ULTIMATE Playtest Guide"). The worst move is to work for ages unseen, release, and then wonder why the game failed (IGC: "Doc's Recommendations December 2025"). Set a quota: at least one outside tester per month (IGC: "Why You (Probably) Shouldn't Make an Open World Game").

**Problems, not solutions.** Players are right that something feels bad and often wrong about why. Derek Yu's tennis image: a tester asks you to remove the net when the real problem is a racket with broken strings, such as an action needing three presses where two would do (IGC: "Derek Yu - Spelunky"). Before making a game easier because testers say "too hard", check for confusion, a usability barrier or a tutorial gap (IGC: "Challenge & Difficulty in Game Design"; "The ULTIMATE Playtest Guide"). Write "tester stuck on level 3", not "make level 3 easier" (IGC: "Answering Your Playtesting Questions").

**Ask what emotion the criticised mechanic was meant to create, then reach it another way.** Players hated Nioh's durability, so it became weapon familiarity, which kept the reason to swap weapons. XCOM 2's timers wanted risk-taking pressure, which can also come from rewarding speed or an escalating alarm, as in Invisible Inc. Be "data informed, not data driven". Do not sand everything off: Resident Evil 3's Nemesis was neutered after complaints about Mr. X. Optional modes can widen the audience without damaging the core (GMTK: "Should Designers Listen to Negative Feedback?").

**Filter requests against the vision, and act on frequency.** Mark declined requests for a mascot, a new art style and Balatro-style infinite scoring because they cut against Word Play's small-numbers, tabletop feel (GMTK: "Sorry I stopped posting, but I made another game"). He logged every demo comment in a spreadsheet: category, an agreement score from 1 to 5, and how many independent people said it. The most common note (the character is too slow) got the hard fix even though it broke puzzles (GMTK: "Was Steam Next Fest worth it?"). Act only on feedback you hear consistently and from people you trust (IGC: "The ULTIMATE Playtest Guide").

**Pick testers from the target audience, and challenge your mastery bias.** Mark had padded every puzzle with extra steps and decoys because he assumed players would solve things instantly; players found it tedious. Designers know every answer, so they overestimate how easy things are. Puzzle experts were the wrong judges for a gentle puzzle adventure (GMTK: "Don't make this assumption about your players"). Genre veterans bring habits you must unteach. Players of a deliberately weak-attack roguelike kept trading hits as though it were Dead Cells (IGC: "The ULTIMATE Playtest Guide").

**Use external deadlines.** Self-set deadlines rarely work. A show date with real people playing is both a deadline and a playtest (IGC: "You Should Start a Dev Club"; "Why 'Motivation' is Overrated"). Steam Next Fest worked for Mark as a hard deadline and a marketing beat (GMTK: "I just changed my entire game").

---

## 6. Ideas that sell: hook, anchor, positioning

**Have a hook: information that makes people want to try or discuss the game.** Test it with the headline test. Write the news headline for your game, and if no headline is interesting, you lack a hook. Do not be so original that nobody knows what the game is. Arco was too novel to market and sold badly. Attach an anchor (a familiar set of mechanics) to the hook. Zachary Richman's formula is "simple, with something unexpected": tower defence where your own bullets hurt you (GMTK: "How to find amazing game ideas").

**Use the 80/20 split: about 80% proven, 20% new.** The new part can be small, even the same mechanics with a different theme (IGC: "Kim Nordstrom - UP DOWN UP"). Zukowski says about 30% new, inside a genre you know thoroughly: reassemble known pieces in a new way rather than going wild (IGC: "Game Marketing Advice with Chris Z"). For a systems game's vertical slice, Joe suggests roughly 60% genre standards and 40% innovations. If you have no innovation, stop: you are making a worse version of an existing game. If testers are not excited by your innovations, swap them out (IGC: "Prototyping, Vertical Slices, and Planning a Complex Game").

**Change one rule of a familiar genre.** That gives instant identity. The GMTK Game Jam games that reached Steam mostly kept one sharp twist through expansion: Rollerdrome's "do skating tricks to reload your guns", tower defence where your towers have friendly fire, a boomerang shooter where you teleport to the boomerang. But a good jam game does not guarantee sales. Wrangle Ranch, a Balatro-style lasso roguelike, reportedly lost money (GMTK: "100 Steam Games that started life during GMTK Game Jam"). Strong jam pitches were one-sentence reversals with a clear first minute (GMTK: "The Best Games from GMTK Game Jam 2023").

**Fix a problem the genre's fans are tired of (the "law of opposites").** A Don't Starve-like sold on "you will never starve" by cutting the hunger mechanic everyone was tired of. Lead the trend by spotting what players are sick of (IGC: "Game Marketing Advice with Chris Z"). Necrodancer made roguelikes skill-based rather than RNG-based, and Islanders made city builders simple (GMTK: "How to find amazing game ideas"). Make a game you like, but fix what you disliked in the original: Path of Exile versus Diablo II. Then you compete only with the original (IGC: "Kim Nordstrom").

**Mash genres only to solve problems.** "I like A and B" is not a reason. Derek Yu liked platformer action but disliked replaying fixed levels, and liked roguelike variety but disliked obscure commands. Each genre fixed the other (IGC: "Derek Yu - Spelunky"; "What Makes a Successful Game?"). The work is making the two halves need each other. In Joe's golem game, items carried and thrown across rooms make the room-drafting choice mean something (IGC: "I Put Scary Fungus..."). The "chess boxing" test: two good things combined can be worse than either, because the audience that wants both is tiny (IGC: "Don't Let a Bad Story Hurt a Good Game").

**Copy a genre's spirit, not its ingredient list.** Genres go from innovative hit, to clones, to mutating clones, to a genre. Stuck at the clone stage, you get games that are more like sequels. Spelunky kept what Rogue's author valued (variety, meaningful death) and dropped grids, turns and ASCII. Souls clones copy the flasks, bonfires and rolling (GMTK: "Do We Need a Soulslike Genre?"). Boil a genre to its "DNA" (an FPS lines up a crosshair with a target) and swap the metaphor: a camera instead of a gun gives Pokémon Snap (GMTK: "How to find amazing game ideas").

**Plot a value curve and stand out on one or two axes.** Score your game against competitors on each appeal factor, by how much you invest in it rather than how good it is. Excel at one or two unusual things, accept being merely OK at the rest, and do not compete where a bigger studio wins (art, music, writing). Noita is deep on pixel physics and wands and does not try to do everything. A clone with the original's appeal profile has no answer to "why pick yours?" (IGC: "Tynan Sylvester").

**Have an answer to "why would someone choose this over the nearest competitor?"** A differentiator cannot be "like X but with less" or "less polished". Play the nearest competitor before committing (IGC: "Finding Trash and Grinding for Cash in Arcade Shop Simulator"). The audience does not care that you are one person. A homage invites "we have X at home" comparisons, so trade breadth for depth: Darkest Dungeon has 16 very different heroes rather than 150 similar monsters (IGC: "Turn-Based Monster Battling... in 'Terra Dentium'"). Stardew Valley looks like "one person in a room", but it was a high-quality clone of a game its maker knew, which did much of the design work, and he had a partner paying the rent. Do not set your bar lower than that (IGC: "Jason Schreier").

**Use the "X but Y" pitch, where Y makes people say "huh".** Uniqueness is not automatically good: Pokémon where the monsters cry and write diaries is unique, but its audience is small (IGC: "Terra Dentium"). The sources should be neither too similar nor too distant. Monaco is "Pac-Man married with Hitman": pill-clearing, constant motion and a power-up window, mapped onto a heist (IGC: "What Do 'Professional' Game Design Documents Look Like?").

**Check appeal as well as engagement.** Engagement keeps people playing; appeal is why anyone tries the game. Appeal comes from creative direction: premise, art style, the central fantasy, and contrasting moods (cute and dark, as in Animal Well). Pacific Drive shares mechanics with Subnautica, but its fantasy makes it read as a different game. Genre "curses" (puzzle platformers sell badly) are usually about one game's appeal and engagement, not the genre (IGC: "Your Game Must Do These 2 Things"). Appeal types include fantasy ("I want to be this"), exploration, toy ("I want to touch this"), challenge, comedy and nostalgia. Lucas Pope's test: if you cannot imagine a cool trailer, skip the idea (GMTK: "How to find amazing game ideas").

**Make the premise legible from the title and the character.** Shovel Knight's verb is in its name, and the whole game is built around one memorable character (IGC: "Jason Schreier"). A name should say what the game is (GMTK: "The one thing you need to finish your game"). Alliteration signals slapstick (IGC: "9 Months of Dev...").

**Play widely, and treat one hit as a sole inspiration as a red flag.** Strong designers can name what influenced their influences. Citing only "Hades" with no curiosity beyond it is the warning sign. Someone making roguelikes who has played Hades but not Risk of Rain lacks depth (IGC: "What Makes a Successful Game?"; "Game Marketing Advice with Chris Z").

---

## 7. Genre expectations and the audience

**Read genre tags as promises about skills.** Metroidvania promises navigation and spatial awareness. Combat promises timing and enemy knowledge. Souls-like promises loss on a corpse run. How long a consequence lasts matters: Darkest Dungeon's choices punish for 30-40 hours, while a roguelite that keeps some resources between deaths feels more casual (IGC: "Challenge & Difficulty in Game Design").

**List the genre standards and leave one out only for a design reason.** A hardcore fan expects the standards. Dropping one to save time makes you a lesser version (IGC: "Prototyping, Vertical Slices..."). A city-builder in Hell had too much innovation and was missing the genre core. Joe's verdict on a roguelite combat game: if your core combat loop competes with Hades or Binding of Isaac, it must be best in class. That means a dodge roll, varied tools, new things unlocking soon and "toys in the toy box" shown early (IGC: "Live Game Crit"). A roll giving split-second stay-or-leave decisions is what keeps Diablo-likes interesting (IGC: "Does This Hack & Slash Make The Cut?").

**Be generous where the genre's players care.** Variety is often why players pick one game over a similar one. If your genre usually has 100 enemies and you ship 10, you need a strong hook (IGC: "How (and Why) to Design for 'Repetition With Variety'"). Variation must test the core skill in new ways rather than change numbers. Halo's "30 seconds of fun" was meant to repeat in new contexts (same source).

**Know what the genre is really about.** Survivors-likes are about farming and incremental growth more than dodging, and many clones missed that (IGC: "I Played 150 of Your Games"; "Stop Looking For Game Dev 'Advice'"). What players love in roguelikes is usually build variety, not random layouts (IGC: "Game Genres - a Design Perspective"). The pleasure is a different character each run, not a different level (IGC: "Live Game Crit"). For a roguelike deck-builder the test is whether different runs feel like different identities (IGC: "Doc's Recommendations").

**Do genre research before building.** Play 10-30 hours of the genre; it is cheaper than building without understanding what its players enjoy (IGC: "Challenge & Difficulty in Game Design"). Reading the fans' subreddit for 45 minutes is the bare minimum before copying a hot genre (IGC: "Kim Nordstrom"). Study how fans talk about the genre: if you cannot say why people enjoy a game from watching them, you have a design problem (IGC: "Stop Looking For Game Dev 'Advice'"). Copy established control schemes, because controls live in muscle memory. Experiment only when the experiment is the fun (IGC: "Why You (Probably) Shouldn't Make an Open World Game"; "Let's Talk Game Design & Art!").

**Do not target "casuals".** Casual players buy what is on the top shelf with a global brand behind it, and they cannot be reached at indie scale. The people who find an indie game are fans who study the genre and will notice an unrefined jump or shallow design. Calling a game "casual" is often a defence against criticism (IGC: "What Makes a Successful Game?"; "Game Marketing Advice with Chris Z"). You can, however, give your own idea casual *qualities* to widen it: undemanding and interruptible, needing no prior genre skill, warm in presentation (IGC: "How Casual Genres Become Shovelware").

**Do not pick a genre from saturation charts.** Crowded genres are mostly beginner hobby projects, so the numbers show who attempts the genre, not what the market wants (IGC: "We Need to Talk About Platformers"; "Their Games 'Failed' - What Did They LEARN?"). Ignore "too many of X" complaints: they usually come from people who never liked X. Demand is over- or under-served, and it does not vanish. Imitator floods follow a breakout about a year later (IGC: "Kim Nordstrom"). Market data only shows the past: a town with 20 kebab shops may signal a gap, not demand (IGC: "How Casual Genres Become Shovelware").

**Do not cargo-cult a trend.** Clones copy the form without the reason. Librarian Tidy Up's small ambiguity about where each book goes is a micro-puzzle, and clones that put "yellow on yellow shelf" lose it. Developers skew hardcore in taste and misread casual audiences (IGC: "How Casual Genres Become Shovelware").

**Treat art style as an audience signal.** A cute "Memphis Junior" style reads as a kids' game on Steam (IGC: "Roasting Steam Pages"). A nostalgic Spyro or Zelda look signals "simple, for kids". Adults who come for nostalgia leave if the depth is missing, so an indie 3D platformer needs to be the grown-up version (IGC: "Their Games 'Failed'"). If a game looks polished and pretty, players expect it not to be a rage game (IGC: "Thanks for 40k Subs!!!"). Raising realism raises expectations for every other part (IGC: "Horror Games Are Stupid").

**Nostalgia means the feeling, not the literal design.** Shovel Knight borrowed from the whole genre and threw out lives, cheap hits and respawning enemies. Its look matches how the old games feel in memory (GMTK: "Shovel Knight and Nailing Nostalgia"). Players often enjoyed the old game despite parts of it, so assume the source is flawed (IGC: "Terra Dentium").

**Separate genre from mood.** Horror is a mood, not a gameplay genre: say what the player does (puzzle, survival, sneak) (IGC: "4 Unpublished Horror Games"). A horror game with infinite ammo is an action game with scary art (IGC: "Horror Games Are Stupid"). Dead Space 3 shows a tense resource game dying as it chased mass appeal. Universal ammo and a crafting system that let one build trivialise everything removed the decisions. Sometimes it is better to make a game a few people will love (GMTK: "The Design of Dead Space - Part 3").

**Let the business model shape the design honestly.** Free-to-play with ads or gacha pulls design toward addictive loops whatever the team size, so pick premium or commit properly to F2P (IGC: "When is an Indie Game Not an Indie Game?"). Do not import daily-gift countdowns into a premium single-player game (IGC: "Is Your RPG Actually a Single Player MMO?"). Streaks and expiring passes make players feel punished for taking time off (GMTK: "How Fortnite Exploits Your FOMO").

**State who the game is NOT for.** "A game for everyone" does not work (IGC: "Game Design Documents - a Minimalist Approach"). Good principles repel some people; if everyone would agree with one, it is not a principle (IGC: "Kim Nordstrom").

---

## 8. Store pages, copy, capsules, trailers and tags

**A store page must tell a skimming stranger, in seconds, what the game is and what they will do in it.** Every element must say the same thing (IGC: "Roasting Steam Pages with a Marketing Expert").

**Use the unique verb.** Generic verbs (explore, fight, survive) describe a hundred games. Specific beats vague: "your boss kills people every Friday and you hide the bodies" (IGC: "Roasting Steam Pages").

**Run the cover-the-title test.** Hide the game's name and read the description. If it could describe another game, especially the genre leader, rewrite it (IGC: "Roasting Steam Pages").

**Lead with mechanics and fantasy, not lore.** People buy on what they get to do and which kind of badass they get to be; lore matters only once they are in. Name the specific problems the player faces, not "unexpected crises". Do not foreground third-order secrets (IGC: "Roasting Steam Pages").

**Write three sentences, on the Dredge model.** (IGC: "How To Write Marketing Copy For Your Game").
1. What it is: genre plus mood.
2. The loop, ordered from the most frequent action to investment to long-term goal (sell your catch, upgrade your boat, dredge for secrets).
3. The stakes or the big question.

Start sentences with verbs, which also checks that the game has clear actions. Write to the reader as the character, not "the player". Never use "exciting", and do not call a system "unique" without saying what it lets the player do (IGC: "Can We Fix a Flopped Kickstarter Game?"). Order features from familiar to surprising, with the "huh" one last (IGC: "2 of Your Spooky Nautical Games").

**Describe each screenshot in words.** If the sentence has no verb, the image is dull. Pick images that attract the right audience (IGC: "How To Write Marketing Copy"). Show variety and depth. Do not spend screenshots on things you are proud of that are not what the game is about, and do not promise features the screenshots do not show (IGC: "Roasting Steam Pages").

**Put the core verb on the capsule.** Capsule art is the YouTube thumbnail of game development, so outsource it if you cannot do it well (GMTK: "Was Steam Next Fest worth it?"). Show the character doing the core verb. Do a competitor capsule scan: look at every capsule in the genre, note any visual element that appears twice, and add those clues to yours. Rogue Jack 21's slot-machine numerals and cards say "blackjack deck-builder" at once. Use a professional logo treatment: a flat row of equal all-caps letters signals that no designer was involved (IGC: "Roasting Steam Pages").

**Copy the tags of your closest comparable games.** Tags are for the algorithm, not for you. Copy the most similar game's tags, fill every slot (the top ~5 weigh most), drop "indie", and check your "more like this" list shows the right neighbours (IGC: "Roasting Steam Pages").

**Show the junction.** If the game blends genres, the junction is the hook, and the first seconds of the trailer must show how the two parts connect (IGC: "Roasting Steam Pages").

**Build the trailer to communicate the hook in about 90 seconds.** (GMTK: "How to Make an Indie Game Trailer"). Players cannot imagine themselves in a game they do not understand. Use five beats:
1. Cold open: strong action, a joke or gameplay, no logos.
2. Introduction: slow down and explain the mechanic.
3. Escalation: more mechanics, faster cuts, variety.
4. Climax: peak, then stop, leaving a question.
5. Optional button joke after the title.

Crop out HUD clutter, keep the focus point in the same screen place across cuts, record many clean takes, cut to the beat, keep sound effects, and ask for one call to action. Mark's devlog arc is a variant: simple mechanic, then the character, then what it can do, then a montage, then a wishlist call. A trailer can be cut from unfinished content that is indicative of the final game (GMTK: "I just changed my entire game"). A trailer that only shows a character walking suggests the maker is an environment artist, not a designer (IGC: "This Game LOOKS cool. But What Is My Goal?"; "Their Games 'Failed'").

**Market honestly, because marketing feeds back into design.** What you promise draws an audience that then asks for it. A survival-crafting game labelled "horror" drew horror feedback that pulled the design the wrong way (IGC: "This Game LOOKS cool..."). Do not market a text-heavy classification game as an "anomaly" game, whose audience expects visual spotting (IGC: "Clowns and Ghosts..."). A "no combat" claim beside screenshots of maces is false advertising (IGC: "Roasting Steam Pages").

**Use affinity marketing.** Reach a community that shares your game's subject, humour or tone, not "gamers" in general. Find partners who share a real passion and give them something back. Everything Is Crab held an event at a crab museum. Do not expect thousands of wishlists from one event; the payoff is distinctive content (IGC: "I Went to a Crab Museum to Learn Game Marketing").

**Make outreach targeted.** One email to the right person with something they need beats scattershot posts (IGC: "Game Marketing Advice with Chris Z"). Pitching streamers is a business-to-business favour. Contact creators who play games at your quality and scope (small streamers read their inbox), and run outreach as an experiment (IGC: "Do You Suffer From Premature Entrepreneurialism?").

---

## 9. Demos, wishlists, festivals and launch

**A demo is marketing, not a playtest.** A prototype or alpha validates the game with testers doing you a favour. A demo sells a game you already know is fun (IGC: "Most Steam Demos Suck; Here's Why"; GMTK: "How I got my demo ready for Steam Next Fest"). Do not ask for wishlists before you know it is fun.

**Pick the right slice.** (IGC: "Most Steam Demos Suck").
- *Vertical slice:* 5% of the game at final quality with every key system present. A tutorial-only slice that hints at systems the player never uses looks like hand-waving. A thin "diagonal" slice misses systems.
- *Horizontal slice:* for slow, sandbox, city-builder or 4X games. A full session with breadth cut (one faction, part of the tech tree).

A demo must show the whole loop. An inventory menu with no items in it is a problem (IGC: "For Evelyn II").

**Make a "doubts list".** Write down what doubts a genre fan would have, and check that the demo answers them. Genre fans have played more than you and will notice hiding (IGC: "Most Steam Demos Suck").

**Follow Mark's seven Next Fest rules.** (GMTK: "How I got my demo ready for Steam Next Fest").
1. Release the demo *before* the festival so players find the big problems while there is time to fix them.
2. Aim for a median playtime of about 30-90 minutes (check Steamworks). Mind Over Magnet's 15 minutes did not excite. Too much lets people feel finished.
3. Make a great first impression. Ship polish such as music, lean easier rather than harder, and make a good first combo likely, for example by including two perks that synergise strongly so players feel clever.
4. Tease what is missing: locked buttons labelled "in the full release", a news post, a store-page button.
5. Put all feedback in one place (a Discord forum) linked from everywhere, including an in-game "report an issue" button. Handle the most common complaint with a system (Word Play's invalid-word petition button).
6. Strip locked content from the demo files. Do not rely on a flag: players unlocked the full game on day one.
7. Release the full game soon after, while interest is warm. Balatro and Pepper Grinder launched within weeks of Next Fest (GMTK: "I just changed my entire game").

**Keep the numbers realistic.** These are the figures the sources report, so treat them as benchmarks, not promises.
- Word Play had 25,000 wishlists before Next Fest, with a demo of 25 perks out of 120 (GMTK: "How I got my demo ready...").
- Mind Over Magnet's demo reached 9,640 players and added 3,961 wishlists, for over 40k in total. Visibility among about 1,800 festival demos should not be expected (GMTK: "Was Steam Next Fest worth it?").
- About 20% of Mind Over Magnet's ~50k wishlists converted to sales in week one. It sold 12,446 copies at 88% positive. After point-of-sale costs, refunds (about 2%), Valve's 30%, contractors and tax, 100 of gross became about 43. Those sales also leaned on Mark's existing audience (GMTK: "What it's like to release a game on Steam").
- Zukowski's Steam benchmark is roughly 5-7k wishlists after six months on "coming soon" (IGC: "Game Marketing Advice with Chris Z").

**Price in line with similar-length games, leaving room for discounts.** Expect the criticisms you already know about: Mind Over Magnet's "too short, too easy, safe" were weaknesses Mark saw coming (GMTK: "What it's like to release a game on Steam").

**Make the store page early, but only after validation.** Mark made his name, logo and store page mid-development to gather wishlists, and used them as a break from level work (GMTK: "The one thing you need to finish your game"). Joe's staged model says no Steam page or public promise before production starts. See section 12 for how to reconcile the two.

**Track where demo players drop off.** A tutorial is only proven by where players leave, and a single big drop point shows where the explanation fails (IGC: "UnderBoard").

**Show variety early.** Show later levels to be different: a grind to unlock a second level that looks like the first gives no reason to continue (IGC: "Live Game Crit"). A demo can compress the economy to show later features (IGC: "Twisted Tower"). Spread weapon types early so players can feel them (IGC: "Fade").

**Submit store builds early.** Mark's four Steamworks rejections taught him its quirks. Test on every platform you ship: his demo crashed on Mac (GMTK: "Was Steam Next Fest worth it?").

---

## 10. The developer's own blind spots

**Own the outcome (internal locus of control).** When a game fails, find the decision you owned, such as what you chose to make and its quality bar. "Wrong genre" is an excuse, because hits exist in every genre. Look at the quality of games that sold in your genre and ask what you would have needed to reach it. Exercise: watch several "my game failed" postmortems and count lessons about the developer's own choices against external factors. Note where speakers disguise one as the other (IGC: "Good Devs Take Responsibility").

**Marketing includes every decision before advertising.** Postmortems blame advertising, but the causes are usually design. The wrong audience on the platform, a better competitor, weak combat feel, or depth that does not match a nostalgic look all count. Ask whether the right audience is on this platform and what they already play that does this better (IGC: "Their Games 'Failed' - What Did They LEARN?"). The limiting factor is usually that the game is not fun enough, and no social posting fixes that (IGC: "Game Marketing Advice with Chris Z").

**Swap "marketing is hard" for "business is hard".** That shows what you signed up for, and it makes you decide whether you want a business at all. Consider stepping stones: a job using the skills, work-for-hire, a publisher (IGC: "Do You Suffer From Premature Entrepreneurialism?").

**Separate learning projects from commercial ones.** A hobby project that quietly becomes a Steam release invites failure (IGC: "Their Games 'Failed'"). Shipping a viable commercial game within a year or two of starting is not realistic (IGC: "Building Affordable Housing for the Meowletariat"). Most successful indies were made by people with prior professional experience (IGC: "What Do 'Professional' Game Design Documents Look Like?").

**Balance three motivations: hustler, dreamer and tinkerer.** The hustler asks "will it sell?". The dreamer has the vision and the story. The tinkerer enjoys making. A hustler-only approach cannot tell a special story about the game; tinkerers make the best work but struggle to finish. Combine all three, and watch for false-consensus bias, the assumption that others share your motives (IGC: "How Casual Genres Become Shovelware").

**Get out of your comfort zone with the iteration spiral.** Loop through aesthetics, mechanics, technology and story or theme, making a small improvement in each per pass (Schell's elemental tetrad). Comfort-zone games give beautiful art that does not feel good, or good-feeling mechanics in a buggy build. Most games Joe reviews that "have no future" were built that way. Neglected areas are often cheap: a week on palette and shaders can transform a game (IGC: "GameDev as an Iterative Spiral").

**Collaborate for quality.** Collaborators bring taste and catch blind spots. If you lack a skill such as story, leave it out of the design or find a partner, and do not choose a genre that depends on it (IGC: "You Shouldn't Aspire To Work Alone").

**Rely on discipline, not motivation.** Motivation comes in waves. Small consistent sessions beat marathon days. Iterative show-and-review dates also give evidence for when to quit a project, rather than quitting from boredom (IGC: "Why 'Motivation' is Overrated"). The start is fun and the last 10% is boring, so finish things, ship small and make the better sequel later (IGC: "Derek Yu - Spelunky").

**Invest in tools that make iteration cheap.** Live-tweak values while playing, use an in-game room editor, and keep data out of code. Faster iteration means bigger, braver changes and less sunk-cost paralysis (IGC: "Our Game is Nearly Ready to Test..."; GMTK: "What it's like to release a game on Steam").

**Do not overspend on the irrelevant.** Mark lost days on menu highlights carrying over from mouse to controller. Settle the big questions (what the player does, the core loop, camera, art style) in pre-production, where changes are cheap (GMTK: "What it's like to release a game on Steam").

---

## 11. Applying this to an action roguelite

Typical playtest verdicts on failed action-roguelite ideas: confused, generic, "a Hades clone", an annoying countdown, meaningless upgrades, "I can just dash and ignore the resources", and "not a fun video game". Nearly every one maps to a mistake catalogued above.

**"A Hades clone" / "generic" means the hook and the value curve are missing.**
- Run the cover-the-title test on the pitch: if "fight through rooms, collect boons, escape" also describes Hades, it fails.
- Run the headline test and write the "X but Y" pitch. Y must produce a "huh", not just a reskin.
- Plot a value curve against Hades, Dead Cells, Gungeon and Isaac. Pick one or two axes to beat them on hard, accept "fine" on the rest, and never pick an axis where a big studio wins (writing, art volume).
- Use the law of opposites: name what action-roguelite players are tired of (boon soup that plays itself, dodge-spam, samey biomes, long meta grind) and build the hook as its removal.
- Keep the anchor about 70-80% familiar. Action-roguelite fans expect a responsive dodge, varied tools, readable telegraphs, frequent unlocks and build identity, so drop a standard only for a design reason.

**"I can just dash and ignore the resources" means the headline mechanic can be ignored.**
- If players can win by dashing past a system, the system has no depth, and players take the easy, boring option unless the fun one is forced or rewarded.
- Fix it at the design level. Build enemies, rooms and bosses that cannot be beaten without the core resource. Make the safe option costly (as in Kiloton, where regenerating enemy shields punish pure kiting). Make the risky option pay.
- Apply the boss-attacks-the-core-system test from Inventory Quest: for every boss, ask which part of the core mechanic it forces the player to use differently.

**"Meaningless upgrades" means the upgrades change numbers, not behaviour.**
- Upgrades must change how you play (fire-trail dash, mines from dashing), not add +10%.
- If the player gets every upgrade eventually in any order, there is no choice.
- Unlocks should have drawbacks, so they act as modes (Cult of the Lamb's fleeces, FTL's ships).
- The real test: do two runs feel like two different characters?
- Show what an upgrade affects on screen, next to the thing it changes, and make passive helpers visibly do their work.

**"An annoying countdown" means pressure was used as a patch.**
- Ask what emotion the timer was meant to create (urgency, risk-taking). Then reach it another way: reward speed, escalate threat, or make staying costly through the world itself.
- A mechanic that disables the player's main tool, or a meter that drains too fast with no clear way to manage it, reads as a patch for a problem the player has not met yet.
- Joe's survival-builder note: the pleasure is gradually turning lethal into safe, not fighting a drain.

**"Confused" means no one-sentence pitch, pillar conflicts, or a theme that does not explain the rules.**
- Write the one-sentence pitch with a goal and three player actions. If you cannot, you have a setting, not a game.
- Check every pillar against every system, including art tone, audio and HUD.
- Pick a theme that justifies the odd rules. "The gun is their arm" is the IGC example of a theme that turns a one-weapon constraint into a selling point, and it fits a gun-plus-arm-blade design directly.
- Commit to one tone. Between horror and power fantasy, neither lands.

**"Not a fun video game" (the turn-based planning idea) means the toy was missing.**
- Action games live on moment-to-moment feel. If a prototype's best moment is a menu decision, it is in the wrong genre for this author.
- Prove one fun arena first: one weapon, one enemy set, no story. If the first five minutes are not fun, an hour will not be.

**Production rules for this project**
- *Content before core is the highest risk.* Do not build biomes, rosters, bosses, meta-progression or story until one room with one loadout is fun to replay ten times, judged by outside players. This matches the one-room approach already in the project's plan.
- *Run the damage and feedback audit on every feature.* No feature is done until it has sound and in-world feedback. Can the player tell they were hit without the HUD? Do they know what they did wrong in the last few seconds? Are hit sounds layered (weapon plus reaction)?
- *Scale difficulty by enemy damage and behaviour, not HP.* Avoid bullet sponges. Raise difficulty along a chosen axis: tougher versions test defence, more enemy types test prioritisation.
- *Author the procedural pacing.* Use a deck or cadence (A A B A A C), or step through an ordered encounter table, so every run shows the key set pieces by room N. Design encounters; do not just roll "three spiders in this room". Avoid the "10,000 bowls of oatmeal" problem, where outputs differ only in numbers (IGC: "Mike Cook - Next Level"; "Live Game Crit"; "This Game LOOKS cool...").
- *Make the first minutes a win.* The first 5-10 minutes of any demo should lean toward success, with variety shown early. The demo needs a vertical slice with every key system, a first-impression combo that is likely to happen, and a median playtime of 30-90 minutes.
- *Store page and capsule.* Show the character doing the core verb (shooting with the arm-gun, slashing with the blade), and make the copy lead with that verb. Do not lead with lore.
- *Mind the AI-built pipeline.* "Working faster than your skill" applies to agent-built games. Speed must buy more design iterations, not more unconsidered systems. Joe will not promote AI-art games, a personal stance, not a rule. And asset-pack or generated art that is consistent but generic makes players expect top-tier UX and readable signifiers. Hold every unit and pickup to a gameplay-legibility check.
- *Story only if it earns its place.* Run-based action players mostly do not want dialogue between rooms. Hades is the exception because of its writing. Keep "vibes per word" high, and let theme live in the verbs.

---

## 12. Where the sources disagree, or it depends

- **Polish early or late?** Prototypes should be ugly, so pretty graphics do not blind testers or anchor you (GMTK: "What's the Point of Prototyping?"; IGC: "Prototyping, Vertical Slices..."). But action games "rely on juice", and missing feedback is no excuse even in a prototype (IGC: "Thanks for 40k Subs!!!"). Mark carves out game feel as the exception. *Resolution:* in an action game, feel and feedback are part of the core being tested; environment art, UI chrome and content are not.

- **Store page early, or no public promise before validation?** Mark made the page mid-development for wishlists (GMTK: "The one thing you need to finish your game"). Joe says no Steam page before production (IGC: "How (and Why) to Design for 'Repetition With Variety'"). Zukowski wants a free itch build out early and says you cannot overexpose (IGC: "Game Marketing Advice with Chris Z"). *Resolution:* test demand with free, rough builds early. Open the commercial page once the core is proven and the hook is fixed, because a page fixes promises that pull the design (IGC: "This Game LOOKS cool...").

- **How new should the idea be?** "Execute a proven formula well" freed jammers to polish (IGC: "100 Games Without Words"). "If you have no innovation, stop" (IGC: "Prototyping, Vertical Slices..."). Arco was too novel to sell (GMTK: "How to find amazing game ideas"). The quoted ratios vary: 80/20, 30% new, 60/40 standards to innovations. *Resolution:* the twist must be sharp and visible, and everything else familiar. The ratio depends on how well you know the genre.

- **Listen to feedback, or keep the vision?** Act on consistent feedback, and do the hard fix (GMTK: "Was Steam Next Fest worth it?"). Don't sand off everything interesting, since bravery is sometimes required (GMTK: "Should Designers Listen to Negative Feedback?"). Productive discomfort is part of the pleasure (IGC: "Derek Yu - Spelunky"). *Resolution:* accept the problem, choose the fix yourself, and protect the intended emotion.

- **Is genre saturation real?** Ignore the charts, since good games succeed in any genre (IGC: "We Need to Talk About Platformers"). But Mark notes puzzle-platformers flooding his jam, and Joe half-jokes that if your cute 3D platformer is not as good as PaperKlay, make something else (GMTK: "The Best Games from GMTK Game Jam 2024"; IGC: "PaperKlay Review"). *Resolution:* saturation raises the quality bar; it does not close the genre.

- **Casual qualities, or no casual target?** Do not target casuals (IGC: "What Makes a Successful Game?"), yet casual qualities widen any game's audience (IGC: "How Casual Genres Become Shovelware"). *Resolution:* sell to genre fans, and use casual qualities to lower barriers without lowering depth.

- **How long should a demo be?** Mark says a 30-90 minute median (GMTK). Joe's vertical slice runs 5-60 minutes (IGC). *Resolution:* long enough to show the whole loop and answer genre fans' doubts, short enough to leave them wanting the rest.

- **How much tutorial?** Over-explaining signals "for beginners" and alienates a genre's hardcore audience (IGC: "Decks & Tiles & Tactics"). Yet unfamiliar premises need step-by-step teaching (IGC: "Can This Colour-Mixing 'Zen' Game Relax Me?"), and introducing one rule at a time felt too slow for a board-game audience (IGC: "Live Game Crit"). *Resolution:* the right complexity timing depends on who the audience is.

- **Planning: early or late?** A minimal design document that touches every area finds blind spots early (IGC: "Game Design Documents - a Minimalist Approach"). Heavy design documents before discovery are a mistake (IGC: "On Prototyping Games..."), and Mark plans only after the fun is found (GMTK: "The one thing you need to finish your game"). *Resolution:* write a short, living pitch-and-pillars document early, and a scope plan after the prototype.

- **Difficulty in demos.** "Don't make it fair on the enemy, give the player a good time" (GMTK: "The Best Games from GMTK Game Jam 2024"). "Lean easier for first impressions" (GMTK: "How I got my demo ready..."). Yet a demo with no peril failed to engage (IGC: "Twisted Tower"). *Resolution:* win early, then threaten soon. Perceived peril matters more than numbers.

- **Exploits and jank.** Guard rails that reset player workarounds cut off emergent play, and "good jank" can be the design (IGC: "Live Game Crit"). Mark left speedrunner physics glitches in (GMTK: "What it's like to release a game on Steam"). Yet edge-of-collision exploits are not interesting solutions (GMTK: "What did people think of my game demo?"). *Resolution:* keep exploits that are clever and skilful. Remove ones that are just broken.

- **Solo or with others?** Solo is the fastest way to learn; collaboration is the way to quality (IGC: "You Shouldn't Aspire To Work Alone"). A single vision keeps a game coherent (IGC: "Anna Anthropy - Rise of the Videogame Zinesters"). *Resolution:* one creative director, many critical eyes.

- **Hades as a reference.** It is the standard combat feel to match (IGC: "Does This Hack & Slash Make The Cut?"; "Live Game Crit"). It is also the red-flag sole inspiration (IGC: "What Makes a Successful Game?"), and its story is not to be copied without its writing (IGC: "9 Months of Dev..."). *Resolution:* match its feel bar, and diverge on everything else.

---

## 13. Questions to ask of any design

1. Have outside players played the core, with no content around it, and wanted to keep going? What did they *do*, not say?
2. Is there a fun five minutes? If you stripped story, meta-progression and all but one weapon, would it still be fun?
3. What is built on a layer above an unproven base (content, story, meta, generator)? Should it stop?
4. Can the pitch be said in one sentence with a goal and three player actions? Does it pass the cover-the-title test against the genre leader?
5. What is the headline? Would anyone write it? What is the "huh" in "X but Y"?
6. Which 70-80% is familiar, and which 20-30% is new? Is the new part visible in a capsule image and the first five seconds of a trailer?
7. What do genre fans expect as standard? Which standards are missing, and is each omission a design choice or a time saving?
8. On a value curve against the three nearest competitors, which one or two axes do we win, and do we avoid axes where big studios win?
9. Why would someone pick this over the best game in the genre? Is the answer anything other than "it's like X but less"?
10. Can a player ignore the headline mechanic and still win? Which enemies, rooms or bosses force its use?
11. Does each upgrade change behaviour? Would two runs feel like two different characters? Is any choice fake because everything arrives eventually?
12. Is there a "but" sentence of competing goals at every scale (moment, room, run)?
13. Does every feature have sound and in-world feedback? Can the player tell they were hit without the HUD, and why?
14. Do the first 30 seconds and the first 10 minutes let the player win and feel competent? Is anything explained before it is relevant?
15. Does the theme justify the odd rules and constraints? Do art, tone, audio, UI and copy all point at the same feeling? Who is this game *not* for?
16. What did we cut, and what did each cut add for the player?
17. Who exactly is the audience? Do they shop on this platform? What do they already play?
18. Is the demo a validated, polished vertical slice that answers a genre fan's doubts? Or is it a playtest build in disguise?
19. Is the store page specific: unique verb, named problems, core verb on the capsule, tags copied from true neighbours, no lore up front?
20. If this game failed, which of our own decisions would be the cause? Have we tested that risk yet?
21. Is any tool or AI speed producing systems faster than we can judge whether they are good?
22. Do we have an external date where real people will play the next build?

---

## Sources

- GMTK: How I Made Word Play (https://youtu.be/uuXrwA9nzM8)
- GMTK: How I got my demo ready for Steam Next Fest (https://youtu.be/29kb8ouCGLA)
- GMTK: Sorry I stopped posting, but I made another game (https://youtu.be/MHKRWmfcMBw)
- GMTK: How to find amazing game ideas (https://youtu.be/0m60QbT85Tc)
- GMTK: What it's like to release a game on Steam (https://youtu.be/5ycSvC0ZM0k)
- GMTK: The hardest thing about finishing a game (Developing 15) (https://youtu.be/rIUkuB4WLss)
- GMTK: Was Steam Next Fest worth it? (Developing 14) (https://youtu.be/1aB23SbsZa4)
- GMTK: I just changed my entire game (Developing 13) (https://youtu.be/UlzgvZqig40)
- GMTK: The one thing you need to finish your game (Developing 11) (https://youtu.be/B6auN-GIUeM)
- GMTK: Don't make this assumption about your players (Developing 10) (https://youtu.be/2G84mU3WPaE)
- GMTK: What did people think of my game demo? (Developing 5) (https://youtu.be/OyWtPQfehKc)
- GMTK: Why is it so hard to make game design decisions? (Developing 3) (https://youtu.be/eE05LjNNenQ)
- GMTK: The mistake every new game developer makes (Developing 2) (https://youtu.be/ZMbIvmv25u0)
- GMTK: What's the Point of Prototyping? (https://youtu.be/8tHJgtbj6rs)
- GMTK: 100 Steam Games that started life during GMTK Game Jam (https://youtu.be/usF4cpcxbZc)
- GMTK: The Best Games from GMTK Game Jam 2023 (https://youtu.be/tYxZ_LOlFnU)
- GMTK: The Best Games from GMTK Game Jam 2024 (https://youtu.be/gqCAeFjB8Uo)
- GMTK: The Games That Designed Themselves (https://youtu.be/kMDe7_YwVKI)
- GMTK: Should Designers Listen to Negative Feedback? (https://youtu.be/P05ONfLOqmY)
- GMTK: How to Make an Indie Game Trailer (https://youtu.be/4CSYA9R70R8)
- GMTK: How Watch Dogs: Legion Generates Infinite Londoners (https://youtu.be/oYUZp4I3ksE)
- GMTK: Do We Need a Soulslike Genre? (https://youtu.be/Lx7BWayWu08)
- GMTK: The Design of Dead Space - Part 3 (https://youtu.be/edcBLDNR2Ig)
- GMTK: Ico, and Design by Subtraction (https://youtu.be/AmSBIyT0ih0)
- GMTK: Batman Arkham Knight and the Scourge of Scale (https://youtu.be/Kvbnc-7Y0fE)
- GMTK: 3 Lessons from a Real-time, Turn-based Game (https://youtu.be/1ythOI5yEqw)
- GMTK: Shovel Knight and Nailing Nostalgia (https://youtu.be/rHhX5GtWNr8)
- GMTK: How Fortnite Exploits Your FOMO (https://youtu.be/V1kbBcm9XRI)
- GMTK: Making It Takes Two's Best Level (https://youtu.be/QbMF1nCiIkQ)
- GMTK: Dishonored 2 Devs Explain the Clockwork Mansion (https://youtu.be/JIZTk4QRRFE)
- GMTK: The World Design of Banjo-Kazooie (https://youtu.be/36wclKt4vdk)
- GMTK: Building Better Skill Trees (https://youtu.be/wsmEuHa1eL8)
- GMTK: The Rise and Fall of Britain's Bedroom Coders | Design Icons (https://youtu.be/n79SYpEVMgM)
- IGC: Do You Suffer From Premature Entrepreneurialism? [Stream Clips] (https://youtu.be/2ctmrhgISrQ)
- IGC: Good Devs Take Responsibility [Stream Highlight] (https://youtu.be/Wha3efaNPZA)
- IGC: The Hidden Cost of Vibe-Coding Games [Stream Highlight] (https://youtu.be/5cbonpAgR5A)
- IGC: On Prototyping Games & Evaluating Ideas (Stream Highlight) (https://youtu.be/-54wgwXf11s)
- IGC: You Should Start a Dev Club (Stream Highlight) (https://youtu.be/c9XLk_vjMhg)
- IGC: How Casual Genres Become Shovelware (https://youtu.be/bF6ZxOMyXao)
- IGC: Mike Cook - Next Level: Making Games That Make Themselves (GDL ep09) (https://youtu.be/s14EfGPNHFk)
- IGC: Challenge & Difficulty in Game Design (https://youtu.be/FLCet4Z7zew)
- IGC: 100 Games Without Words (https://youtu.be/VbrH11UuYlo)
- IGC: Anna Anthropy - Rise of the Videogame Zinesters (Game Developers' Library ep08) (https://youtu.be/fDPSisWfWLk)
- IGC: I Went to a Crab Museum to Learn Game Marketing (https://youtu.be/vIblzdmsTlQ)
- IGC: We Need to Talk About Platformers [Stream Highlights] (https://youtu.be/QvpP6j-46_k)
- IGC: Make a SELF-EXPLANATORY Game [CollabJam26 Announcement] (https://youtu.be/arO0f9Liz5w)
- IGC: Don't Let a Bad Story Hurt a Good Game [Stream Highlights] (https://youtu.be/6PD0fj2jwf0)
- IGC: Thanks for 40k Subs!!! [and here are this week's playtests] (https://youtu.be/UFb3GEsOPr0)
- IGC: 9 Months of Dev... Pivot or Perish? (https://youtu.be/CbWpsNs7nrg)
- IGC: "Decks & Tiles & Tactics, Oh My!" [IUTK 13] (https://youtu.be/saDqDQqfcMY)
- IGC: Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07) (https://youtu.be/RFSxLRBht14)
- IGC: The ULTIMATE Playtest Guide (https://youtu.be/zXNRJuc48Ek)
- IGC: Scott McCloud - Understanding Comics, The Invisible Art (GDL ep06) (https://youtu.be/JQ_ieEtyt00)
- IGC: Doc's Recommendations December 2025 (https://youtu.be/dSfGxVIS2Fs)
- IGC: Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th] (https://youtu.be/6JkczRxclog)
- IGC: Indie Game Genres & Subtractive Design (https://youtu.be/RkcmljWlvrs)
- IGC: How (and Why) to Design for "Repetition With Variety" (https://youtu.be/Jqh7SVpMR1o)
- IGC: Our Game is Nearly Ready to Test... (https://youtu.be/ZrjbnISKY58)
- IGC: Roasting Steam Pages with a Marketing Expert (https://youtu.be/8gY9SU9ShOw)
- IGC: I Played 150 of Your Games; Common Problems (and Solutions!) (https://youtu.be/8bYnlOE_pl0)
- IGC: Kim Nordstrom - UP DOWN UP: Why some game companies succeed, while others fail [GDL ep05] (https://youtu.be/c9E01EdVzwE)
- IGC: Stop Looking For Game Dev "Advice" (https://youtu.be/d5VdFScmXcM)
- IGC: Most Steam Demos Suck; Here's Why (https://youtu.be/1vtqBTX2Lzc)
- IGC: Jason Schreier - Blood, Sweat, and Pixels - Game Developers' Library ep04 (https://youtu.be/78qNeIrfI-w)
- IGC: GameDev as an Iterative Spiral (https://youtu.be/9L6XX9kDQyA)
- IGC: I Put Scary Fungus in My Game About Being a Builder Golem (https://youtu.be/qA4IY1uk7e0)
- IGC: Building Affordable Housing for the Meowletariat (https://youtu.be/KTtKgS2TwFQ)
- IGC: What Makes a Successful Game? (https://youtu.be/nO9HMnuZO78)
- IGC: Game Marketing Advice with Chris Z (https://youtu.be/O7GoWKwEwIk)
- IGC: When is an Indie Game Not an Indie Game? (https://youtu.be/CyX41iR08Pc)
- IGC: Can We Fix a Flopped Kickstarter Game? [Violets of Amicus] (https://youtu.be/Ujk-iwSTPek)
- IGC: 2 of Your Spooky Nautical Games [Playtest Highlights] (https://youtu.be/kOH4hnjLJeI)
- IGC: Why "Motivation" is Overrated (https://youtu.be/kUTFNgESEUg)
- IGC: Derek Yu - Spelunky (Game Developers' Library ep01) (https://youtu.be/-8K0bPGM2yk)
- IGC: Game Genres - a Design Perspective (https://youtu.be/3KJbYdNP5js)
- IGC: Story in Games: Characters & Dialogue (https://youtu.be/orvZIxC54NU)
- IGC: 4 Unpublished Horror Games For You To Poop Yourself To (https://youtu.be/73WfJvQpH70)
- IGC: Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) (https://youtu.be/nqXg_zZczZw)
- IGC: PaperKlay Review (Stream Highlights w/ Game Design Chat) (https://youtu.be/LqsDtsT6GWc)
- IGC: How To Write Marketing Copy For Your Game (https://youtu.be/m5X_ZYXVpQE)
- IGC: For Evelyn II: Shards of Creation (Indies Under the Knife) (https://youtu.be/8bXx538fh2U)
- IGC: Indie Soulsborne "Fade: The First Chapter" - Game Design Deep-Dive (https://youtu.be/cIi-mgZUELE)
- IGC: Champagne (Indies Under the Knife) (https://youtu.be/8nnYW_qhWwE)
- IGC: Stopping Scope Creep without Crushing Creativity (Stream Highlights) (https://youtu.be/Xyl3tsZx4wQ)
- IGC: Answering Your Playtesting Questions (https://youtu.be/1Ro-cnFHVC8)
- IGC: UnderBoard (Indies Under the Knife) (https://youtu.be/mLiy_EQG7do)
- IGC: Twisted Tower Demo First Impressions (https://youtu.be/I6dzgDQbRSQ)
- IGC: Develop Better Games, Faster, with "Design by Constraint" (https://youtu.be/sk4mpNuFGeE)
- IGC: Finding Trash and Grinding for Cash in Arcade Shop Simulator (https://youtu.be/LLJFgWsDGGk)
- IGC: Prototyping, Vertical Slices, and Planning a Complex Game (https://youtu.be/atUsa3BE7t0)
- IGC: Your Game Must Do These 2 Things (https://youtu.be/rTxKsBclbxk)
- IGC: You Shouldn't Aspire To Work Alone (https://youtu.be/TpVdL7NC-o8)
- IGC: "It Consumes": a Pitch-Black Arena Shooter (https://youtu.be/HFTf9eJTlHA)
- IGC: Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More (https://youtu.be/BqUlDU9EkWw)
- IGC: Cosmic Outpost is a bug-blasting base-builder (https://youtu.be/jeLIrVzEajY)
- IGC: This Game LOOKS cool. But What Is My Goal? [Undergoes Review] (https://youtu.be/79WNV7ahU9s)
- IGC: Horror Games Are Stupid (Because Maybe They Have To Be) (https://youtu.be/cIwYxq1-Yc0)
- IGC: Their Games "Failed" - What Did They LEARN? (Design Prof Reacts) (https://youtu.be/3mJY4jMpSzQ)
- IGC: Game vs Level Design [explained with Golf and Robots] (https://youtu.be/R7N1XUKL5JE)
- IGC: Is Your RPG Actually a Single Player MMO? [GEOLAND Critical Playtest] (https://youtu.be/ZIHvL1M3rAg)
- IGC: What Do "Professional" Game Design Documents Look Like? (https://youtu.be/fk-rQlrNYZ8)
- IGC: Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis] (https://youtu.be/0iso1hZeP_M)
- IGC: actual Satan reacts to new city-builder. Is this Frostpunk in Hell? (https://youtu.be/g7kuSqGkTYE)
- IGC: Game Design Documents - a Minimalist Approach (https://youtu.be/uBxYGFRi-S4)
- IGC: Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review) (https://youtu.be/-p2LzEPPQLk)
- IGC: Procedural Generation, Dwarves and Immersive Simulation in "Underneath" (https://youtu.be/fdNG8ZGgdts)
- IGC: Physics-Based Platforming, Level and Character Design in "SpHero" (https://youtu.be/B8BrmJjyOJY)
- IGC: Dungeon Crawling, Auto-Battling, and Game Design Minimalism in "Inventory Quest" (https://youtu.be/f-dt5oc5aPs)
- IGC: Turn-Based Monster Battling, Worldbuilding and Homage in "Terra Dentium" (https://youtu.be/hG-a_7yFaHA)
- IGC: Can This Colour-Mixing "Zen" Game Relax Me? (Colibrium Playtest) (https://youtu.be/TgD9Eewst3U)
- IGC: What Makes a Good Twin-Stick Shooter? (Kiloton Playtest) (https://youtu.be/GWEY3Z4BcRQ)

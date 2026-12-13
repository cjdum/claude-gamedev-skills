# Difficulty, Challenge, Failure and Accessibility

## Summary: the core truths

1. **Challenge and difficulty are different questions.** Challenge is *which skill* the game tests and what feeling that produces; difficulty is *how much*. Decide challenge first, through prototypes. Tune difficulty last. Raising numbers (more HP, shorter timers) tests nothing new.
2. **Difficulty is a toolbox, not a dial.** Damage, checkpoints, run-back distance, resource loss, information, enemy mix, pressure and death cost are all separate levers, and each changes behaviour and feeling differently.
3. **A hard game is one where the lazy dominant strategy fails.** The best reason for difficulty is to force the player to use the whole kit. If one safe move (kiting, dash-spam, hiding) beats everything, the game is easy *and* shallow at once.
4. **Fair failure is failure the player can read, own and retry quickly.** Telegraphs, a reserved danger language, partial predictability, grace windows and short retry loops make a hard game feel fair. Hidden odds, contact deaths, unwarned spawns and long run-backs make it feel cheap.
5. **The best difficulty settings are woven into play, not picked from a menu.** Optional harder goals above the critical path, optional help below it, risk-reward inside the core verbs, and "go somewhere else" escape hatches let players self-sort moment to moment.
6. **When you do offer assists, frame them.** State the intended experience, name options kindly, make them granular, keep them out of the way, and never make the easy path a lesser, content-cut version.
7. **Death is a tension tool, and it needs something to lose.** Failure should change something, cost something recoverable, and be quick to resolve. "Lose a few minutes and retry" drains stakes; "take an hour to lose" drives players away.
8. **Accessibility is mostly removing barriers that were never the intended challenge.** Remapping, toggles, readable text, no colour-only or sound-only information, and camera-effect switches are cheap, and they make your real challenge testable.

---

## 1. Challenge versus difficulty: what difficulty is for

### Principles

**Decide what skill the game tests before deciding how hard it is.** Challenge is qualitative (reflexes, planning, navigation, prioritisation, judgment, spatial reading); difficulty is quantitative. Most "how do I balance this" questions come from people who have not yet proven the challenge is enjoyable at any level. Don't build balancing tools, sliders or data-driven tuning for a prototype nobody has asked to keep playing. (IGC: "Challenge & Difficulty in Game Design")

**Use difficulty for one of three reasons, and know which.** (1) Satisfaction from overcoming real hardship (catharsis). (2) Alignment with the game's world and tone: a miserable world should punish (Dark Souls, Celeste's persistence theme). (3) Forcing the intended playstyle: Furi would be dull if you could stand and trade hits, so its difficulty makes you use dodge, parry and patience. (GMTK: "What's The Point Of Hard Games, Anyway?"; GMTK: "Should Dark Souls Have an Easy Mode?")

**Tune difficulty so the dominant lazy strategy fails.** Easy games let a single repetitive strategy win; hard games make the player use every mechanic. When your playtester can finish by doing one safe thing, the game is not just too easy, it is missing the reason its other mechanics exist. (GMTK: "What's The Point Of Hard Games, Anyway?"; IGC: "An Indie to Rival HADES?")

**Mechanics, not story or setting, produce the experience.** Far Cry 4 (plenty of ammo, enemy tagging, fast travel, overpowered silent sniper) is a goofy playground; Far Cry 2 (jamming guns, malaria, breaking vehicles, scarce saves, fragile power weapons) is harrowing. Same premise, opposite feelings, because the levers differ. To understand a feeling, ask which mechanics produce it. (GMTK: "10 Game Design Lessons from 10 Years of GMTK"; GMTK: "Theme and Mechanics in Far Cry 2 and Far Cry 4")

**Every rule (saves, damage, healing, enemy threat) chooses an experience; changing it changes the game.** Dark Souls makes enemies dangerous even at their weakest so players must engage parry, backstab, stamina and i-frames. Define the experience first, then judge every difficulty lever by whether it serves it. (GMTK: "Should Dark Souls Have an Easy Mode?"; GMTK: "How To Think Like A Game Designer")

**Raise difficulty in a direction that tests something.** The goblin example: more of the same goblins tests little (fine for a relaxing stretch); tougher goblins test reaction and defence; more *kinds* of goblin (archers, healers, shield-bearers) raise cognitive load and test prioritisation and spatial awareness. Pick the direction on purpose. (IGC: "Challenge & Difficulty in Game Design")

**Variation must test the core skill in new ways, not change numbers.** More enemy health or a shorter timer tests the same skill; new gimmicks and enemies that behave differently make players think differently. The full "30 seconds of fun" idea was to repeat a fun unit with different weapons, vehicles, enemy mixes and contexts. (IGC: "How (and Why) to Design for 'Repetition With Variety'"; IGC: "What are 'Game Loops'? Explained with Music!")

**Hard, interesting decisions beat stat-padding.** Difficulty through more health, shorter timers or stricter rules appeals only to a niche; most players want hard decisions. Even twitch games need split-second choices (play safe or go for the coins). (IGC: "Your Game Must Do These 2 Things")

**Scale threat by damage, not by health.** Bullet-sponge enemies feel bad in a game meant to feel brutal; harder-hitting enemies keep fights short and tense. If a skilled reviewer never dies in your demo, there is no peril. (IGC: "Twisted Tower Demo First Impressions"; GMTK: "How Cuphead's Bosses (Try to) Kill You")

**Escalate by layering, not by speeding up one thing.** Cuphead raises difficulty by stacking patterns plus environmental pushes (fans, jets, moving platforms) and by phases that change the set-up, not by making a single attack faster or a health bar longer. (GMTK: "How Cuphead's Bosses (Try to) Kill You")

**Match difficulty, tone and presentation to one feeling.** Cute art, soft music and rounded fonts tell players "relaxed"; a hard, thinky game in that wrapper gets played like an idle clicker. A game sitting between horror and power fantasy lands neither. If you don't know what feeling the player comes for, the game is for nobody. (IGC: "I Think I Broke Hexagod?"; IGC: "Twisted Tower Demo First Impressions"; IGC: "Challenge & Difficulty in Game Design"; IGC: "Can This Colour-Mixing 'Zen' Game Relax Me?")

**A good challenge has more than one valid approach.** Koster's test asks whether a challenge has multiple success states and lets the player bring several abilities. Mario's enemy can be stomped or bonked from below. A rhythm game with one right input per beat fails this test. (IGC: "Raph Koster - A Theory of Fun")

### Named tools

- **Challenge / difficulty split** (IGC: "Challenge & Difficulty in Game Design"). Write one line for each: "This game tests ___ (skill) and the player comes for ___ (feeling)." Only then: "It gets harder by ___."
- **Challenge levers list** (IGC: same). List everything you can change to vary a challenge: enemy count, toughness, variety, arena geometry, hazards, gravity, which tools you hand out, red herrings, information shown. Plan how the goalposts move once the core skill is mastered.
- **Continuous vs aspirational difficulty map** (IGC: same). *Continuous difficulty* = how hard the game is actively trying to make you fail (stress and relief). *Aspirational difficulty* = how much better play there is to reach (achievement). Action roguelikes and bullet hells sit high on both; Hades-style roguelites sit slightly lower on continuous because meta currency lowers it; cozy and idle games are low continuous with grind. Note: buying max HP in meta progression lowers continuous difficulty.
- **Koster's challenge checklist** (IGC: "Raph Koster - A Theory of Fun"): Do you prepare before it, in different ways? Does the environment affect it? Are the rules solid? Can the core mechanics support several challenge types? Can the player bring several abilities, and must they at high difficulty? Is there skill in using an ability? Are there several success states?
- **Knob up / knob down** (GMTK: "How To Think Like A Game Designer"). For each lever, say what behaviour and feeling each extreme produces. High ammo means reckless and powerful; low ammo means cautious and fearful.
- **Tone audit** (GMTK: "Theme and Mechanics in Far Cry 2 and Far Cry 4"). List every source of friction and generosity and check each against the intended emotion.

### Pitfalls

- **Mistaking a usability barrier for a difficulty problem.** Players say "too hard" when the real issue is colour-only information, a forgotten button, or a clumsy input. Derek Yu's image: the player asks you to remove the tennis net when the real problem is a racket with broken strings. Fix: before easing anything, ask whether the struggle is the *intended* skill; remove barriers first. (IGC: "Challenge & Difficulty in Game Design"; IGC: "Derek Yu - Spelunky")
- **Designing difficulty around your own mastery.** Designers know every solution, so they overestimate how easy things are and pad with extra steps, reset traps and decoys; or they tune action games to their own reflexes so the opening is frantic. Fix: keep one clear idea per encounter, keep the first 30 seconds easy, play with your off hand (Miyamoto's swapped-hands trick), test with people outside your genre. (GMTK: "Don't make this assumption about your players"; IGC: "Thanks for 40k Subs!!!")
- **Complexity mistaken for depth.** Fix: depth is more outcomes from a small kit through combination, timing and positioning (see section 4). (GMTK: "Depth, Mastery, and Vanquish")
- **Difficulty ramp by numbers only.** Fix: each step up should introduce a new combination, behaviour or constraint. (IGC: "How (and Why) to Design for 'Repetition With Variety'")

---

## 2. Fairness: making failure feel deserved

### Principles

**Apply the four-part fairness test.** Can the player (1) see how to improve, (2) feel themselves getting better, (3) blame their own mistakes, and (4) retry quickly? If yes, players stay in the challenge for a long time. If any part fails, difficulty reads as "BS". (GMTK: "What's The Point Of Hard Games, Anyway?")

**Cut the classic sources of BS.** Long repetitive run-backs to a boss after each death; random or unpredictable boss patterns; enemy spawns that clutter the screen until safe spots are unreadable; resources lost permanently on death; deaths from touching the boss's body (it feels self-inflicted, not something the boss did to you); enemies spawning on top of the player with a weak warning, or a red warning on a red level. (GMTK: "What's The Point Of Hard Games, Anyway?"; IGC: "Retro Boss Rush vs Game Design Doctor"; IGC: "an actual wizard plays Epic Wizardry")

**Make patterns predictable and timing uncertain.** Cuphead's mice always come in fours, never threes, so players learn and feel clever; exact timing and position vary, so reaction still matters. Balance memory, reaction and execution; a pure-memory boss tips over into rote. (GMTK: "How Cuphead's Bosses (Try to) Kill You")

**Telegraph proportionally.** Use animation, sound and shape; longer telegraphs for bigger attacks. An untelegraphed screen-filling laser guarantees a first-time hit; acceptable only if death teaches the cue and the cost of that first death is low. (GMTK: "How Cuphead's Bosses (Try to) Kill You")

**Aim for decisions that are "partially predictable".** Tynan Sylvester's rule: outcomes must be neither unknowable nor inevitable. A system that randomly explodes rooms on entry kills the decision. It is worth adding code exceptions so a system feels more predictable and fair than its raw simulation: coyote time, input buffering, auto-aim. (IGC: "Tynan Sylvester - Designing Games")

**Prefer input randomness to output randomness.** Input randomness happens before the player decides (the draw, the enemy intent, the room layout) and supports strategy. Output randomness happens after commitment (a 90% shot that misses) and produces gut-punch failures; even XCOM's designer regrets it. Output randomness is fine when it tests contingency planning, or when it can only help the player (an enemy miss in Into the Breach that never hurts you: nobody complains when they expect bad and get good). Many games quietly skew displayed odds in the player's favour (Fire Emblem's 90% is about 99%), use streak protection and pity timers, or use bags instead of independent rolls (Tetris). (GMTK: "The Two Types of Random in Game Design"; GMTK: "The 100 Games That Taught Me Game Design")

**Make output randomness less binary.** Phoenix Point simulates each bullet, so partial hits replace all-or-nothing misses. A good player treats this turn's bad roll as next turn's input. (GMTK: "The Two Types of Random in Game Design")

**Bias simulations toward what the player believes, not realism.** In stealth, what matters is what the player thinks the guard should see: halve hearing for off-screen guards, raycast to the chest when crouched so peeking works. Good AI secretly cheats for the player: zero hit chance on the frame you pop out of cover, a cap on how many enemies shoot at once, predators that don't turn around during stalking sections. (GMTK: "How Stealth Game Guards See and Hear"; GMTK: "What Makes Good AI?")

**Be precise, but not perfect.** Coyote time, jump buffering, corner leniency (Pac-Man's corner turning), landing assist, a capsule collider that slides off edges, and rescue moves (Tony Hawk's board realign, a slow-mo dash) let the game honour the player's intent rather than their exact frame. Jusant quietly extends the rope near a ledge so near-misses don't sting. Shovel Knight gives air control after knockback to stop chain-deaths. (GMTK: "How to make a good platforming character"; GMTK: "How to Turn Movement into a Game Mechanic"; GMTK: "How Jusant Makes Rock-Climbing More Immersive"; GMTK: "Shovel Knight and Nailing Nostalgia"; GMTK: "What Pac-Man Brought to Game Design")

**Players can only own a mistake if they had the information first.** When something is their fault, players accept it, but the game must have shown them the threat, the limit or the consequence. Hidden caps, unexplained enemy approach directions and blunders the game doesn't warn about feel cruel. (IGC: "Cosmic Outpost is a bug-blasting base-builder"; IGC: "actual Satan reacts to new city-builder")

**Reserve one visual language for danger.** Voidigo gives every enemy attack the same bright pink glow and spiky shape, which keeps a maximally saturated screen readable and frees player weapons to be any colour. Build visual hierarchy so threats and rewards outrank background. Don't draw things as they would look; draw each layer by its job. (IGC: "Voidigo"; IGC: "an actual wizard plays Epic Wizardry"; IGC: "Visual Communication: Why Game Art Matters")

**Make state legible, including your own.** Hidden ability states (King Knight's two identical-looking spin states) make mastery harder; Celeste's hair colour and Downwell's reload flash make state readable. Key meters must be easy to see or death seems to come from nowhere. Show enemy intent when you want the game to be about planning (Slay the Spire got better when intent icons were added). (GMTK: "Shovel Knight's Signature Moves"; IGC: "Horror Games Are Stupid"; GMTK: "The Power of Video Game HUDs")

**Taking control away steepens the learning curve; pay it back.** Committed animations (Plague Knight's burst) are harder than context-limited ones. Specter Knight's dash-slash has the same distance and control loss, but only works near targets, shows a trajectory line and gives slow fall afterward, and nobody calls it uncontrollable. Offer repeatable trajectories, late control return, cancels and recovery moves. (GMTK: "Shovel Knight's Signature Moves")

**Most deaths should be readable; a minority can surprise.** Ori's designers aim for roughly 60-80% of an escape sequence to be readable flow and ~20% curveballs that still allow reaction; the player should die once or twice, not ten times. (GMTK: "Making Ori and The Will of the Wisps' Best Level")

**Check the camera before blaming the player.** A close camera in crowd combat makes players back away from unseen hits; compensate with off-screen indicators, reduced off-screen aggression, lock-on and magnetic snapping, or pull the camera back for fights. A camera zoomed in to show off art hides the danger the player must decide about. (GMTK: "The Challenge of Cameras"; IGC: "How to Make the Best Bullet Heaven"; IGC: "An Indie to Rival HADES?")

### Named tools

- **Fairness checklist** (GMTK: "What's The Point Of Hard Games, Anyway?"): see how to improve / feel improvement / blame self / retry fast.
- **Input vs output randomness classification** (GMTK: "The Two Types of Random in Game Design"). Tag every random element. For output randomness ask: does it ever punish a correct decision with no recourse?
- **Puzzle fairness test** (GMTK: "Point and Click Puzzle Design"): after solving, does the player say "I should have figured that out", or "are you kidding me"?
- **Three reads / squint / greyscale test** (GMTK: "The Power of Video Game HUDs"; IGC: "Darkest Dungeon's Interface Design Principles"; IGC: "Bullet Hell Level and UI Design"). Blur or desaturate a busy combat screenshot; danger should still be the first thing you read.

### Pitfalls

- **Instant fail on one mistake** (stealth instant game-over, an armed target alerting all others). Fix: graded states and softer rules; Hitman 3's Berlin designers cut instant-kill aggression and chain alerts because they were "super punishing". (GMTK: "Making Hitman 3's Best Level"; GMTK: "How do Stealth Games Deal with Detection?")
- **Hidden odds applied after commitment.** Fix: move the randomness before the decision, or show and skew the odds. (GMTK: "The Two Types of Random in Game Design")
- **Contact damage as the main killer.** Fix: make the boss's attacks, not its hitbox, the threat. (IGC: "Retro Boss Rush vs Game Design Doctor")
- **Testing memory in a reflex game.** Fix: preview what's next (Epic Wizardry shows the next weapon like Tetris's next piece). (IGC: "an actual wizard plays Epic Wizardry")

---

## 3. Difficulty curves and pacing

### Principles

**Use a sawtooth, not a ramp.** Space Invaders invented the curve by accident: aliens sped up as they died, so success made it harder within a level, then the next level reset to something manageable with a higher baseline. The result is rising tension, a release, and a teaching window at each reset. (GMTK: "How Space Invaders Birthed Japanese Games"; GMTK: "The 100 Games That Taught Me Game Design")

**Make the curve bumpy on purpose.** Include moments that feel too easy and moments that feel too hard. A perfectly linear power curve (each item 1% better) feels less satisfying than a lumpy one. Flow theory is a guide; aim for a wobbling flow channel with spikes and downtime, not a smooth line. (IGC: "Jesse Schell - The Art of Game Design"; IGC: "How (and Why) to Design for 'Repetition With Variety'")

**Alternate pressure and relief.** Pac-Man's scatter phases are scheduled rest breaks; Left 4 Dead's director tracks each survivor's stress and goes quiet after peaks; Dead Space uses moments of power as a release valve after long tension. Unbroken high intensity exhausts players (Mark Brown quit Doom for this reason). Build cleared-room downtime into the structure; constant pressure from minute one, with shops inside the combat space, limits a game to hardcore players and physically tires hands. (GMTK: "What Pac-Man Brought to Game Design"; GMTK: "The Design of Dead Space - Part 1"; GMTK: "How to Keep Players Engaged (Without Being Evil)"; IGC: "An Indie to Rival HADES?")

**Swing the player between powerless and powerful.** Pac-Man's power pellet flips hunter and prey; Vampire Survivors' upgrades turn the skeleton cloud that killed you into confetti, which gives a smug "I read that correctly" feeling. Power growth should turn old threats into opportunities. (GMTK: "The 100 Games That Taught Me Game Design"; IGC: "Why is Vampire Survivors RELAXING?")

**Start easy and let players get attached before you threaten them.** Keep difficulty low for at least the first 30 seconds; give an easy win in the first two or three minutes. In survivor-likes, a stretch of popping weak enemies makes players value staying alive; starting too hard puts all attention on not dying, and nobody gets attached. Early levels need frequent checkpoints and short bosses because players not yet invested quit when they can't feel progress; a long, good boss belongs later. (IGC: "Thanks for 40k Subs!!!"; IGC: "an actual wizard plays Epic Wizardry"; IGC: "How to Make the Best Bullet Heaven"; IGC: "Bullet Hell Level and UI Design"; IGC: "PhD Designer Reviews Your Games: Skeleton Special")

**Give new content its own easy space.** When a new area brings new enemies and powers, open with a short, easy level before the normal curve resumes. Don't teach all escalations of one element in a row; intersperse them with other elements. (IGC: "an actual wizard plays Epic Wizardry"; GMTK: "Making Ori and The Will of the Wisps' Best Level")

**Introduce, develop, mutate, finale.** A Mario level has one or two ideas introduced in a safe space, then iterated with larger gaps, tighter timing, interceptors and fewer safety nets. Ramp by increasing the distance between safe zones and by hiding the next safe spot. Don't just lengthen jumps; huge gaps are unfair and uninteresting. Follow threat with a cathartic payoff (a shell kicked into a row of enemies). (GMTK: "Analysing Mario to Master Super Mario Maker")

**Teach enemies alone, then combine them.** Dead Space introduces enemies one at a time in the first half and mixes them in the second; variety then comes from combinations rather than new assets. (GMTK: "The Design of Dead Space - Part 1")

**Account for fatigue in long runs.** Players tire after 30-40 minutes; Spelunky puts the difficulty hump early and lets late levels run on novelty. Tired players find later stages harder than the numbers imply (Spelunky's second world is often reported as hardest). Difficulty need not climb linearly across a long run. (IGC: "Derek Yu - Spelunky"; IGC: "Tynan Sylvester - Designing Games")

**Manage cognitive load by stage.** Every new skill costs conscious attention; showing many new things at once, testing many skills at once, or filling the screen with things to judge all raise load. High load isn't bad, but it must fit the player's stage. Players don't learn when stressed; horror that mixes scares with hard deduction narrows its audience, so separate thinking phases from stress phases. (IGC: "Challenge & Difficulty in Game Design"; GMTK: "Valve's 'Secret Weapon'"; IGC: "Horror Games Are Stupid")

**Prefer difficulty that comes from the visible state of play.** Tetris's stack and Snake's tail make difficulty "diegetic": the player sees why it got harder. Mooncrash raises hazards, shrinks the timer and adds storms as the player completes more objectives, so difficulty tracks the player's own progress. (GMTK: "The 100 Games That Taught Me Game Design"; GMTK: "Wait, Didn't Arkane Already Make Deathloop?")

**Non-linear order flattens the curve unless content adapts.** If any dungeon can be first or last, each must be playable without later tools, so difficulty goes flat (A Link Between Worlds; Dark Souls' open acts; Elden Ring's static enemy levels, which over-explorers trivialise). Fixes: scale enemy count or strength by visit order, swap puzzle versions by order (Uncharted: The Lost Legacy), tier areas, or accept it. (GMTK: "The Legend of Zelda: A Link Between Worlds' dungeon design"; GMTK: "The World Design of Dark Souls"; GMTK: "The World Design of Elden Ring"; GMTK: "The Tragedy of Halo 3: ODST")

**Information is a difficulty lever.** A racing line on easy, off on hard; a map placed nearer or farther from the dungeon entrance; enemy intent shown or hidden. Peggle's shot preview stops at the first bounce so players learn ricochets; extending it is a power-up. (GMTK: "The Power of Video Game HUDs"; GMTK: "Zelda: Ocarina of Time's dungeon design")

### Named tools

- **Sawtooth curve** (GMTK: "How Space Invaders Birthed Japanese Games"): ramp within a unit, reset slightly higher at the next.
- **Safe-zone / danger-zone map** (GMTK: "Analysing Mario to Master Super Mario Maker"): colour a level's layout red and green to see its difficulty rhythm.
- **Intensity chart and emotion chart** (GMTK: "How Level Design Can Tell a Story"): plan desired intensity per section, compare to what testers report, fix mismatches. BioWare removed monsters from catacombs because torchlit fights were too intense for the intended mystery beat.
- **Pillars-and-intensity pacing chart** (GMTK: "How to Keep Players Engaged (Without Being Evil)"): map each beat to a play pillar (combat, traversal, puzzle) and an intensity; look for flat stretches.
- **Decision-intensity-over-time graph** (IGC: "Tynan Sylvester - Designing Games").
- **Progress variable gating** (IGC: "Challenge & Difficulty in Game Design"; IGC: "How I'm Designing Accessible Progression in My Game"): one variable for how far the player is (stars, approval) controls when hard content appears and when trivial onboarding content fades out. Map every challenge on a Gantt-style timeline; playtest at random progress values to see both new-player and late-game states.

### Pitfalls

- **Flat difficulty in open sections.** Fix: scale by order or by objectives completed. (GMTK: "The Tragedy of Halo 3: ODST")
- **A first level designed first.** Fix: build the middle first; Romero's rule is to finish the first level last, once you know what needs onboarding. (IGC: "Level Design Approaches for Solo Devs")
- **Unrelenting pressure.** Fix: rooms that go quiet when cleared; scheduled lulls. (IGC: "An Indie to Rival HADES?"; GMTK: "What Pac-Man Brought to Game Design")

---

## 4. Woven difficulty: letting players set it by playing

### Principles

**Build three connected pipes instead of a menu.** Mario has no difficulty menu. It designs one critical path at average difficulty, an optional top pipe (hard coins, bonus worlds, secret exits, post-game, rank criteria) and an optional bottom pipe (Super Guide, invincible suit after several deaths, skips, easier characters, co-op help). Players self-sort and change their minds mid-game rather than guessing their skill on a menu before they have played. (GMTK: "Super Mario's Invisible Difficulty Settings")

**Menu difficulty picked at the start lacks context.** Players choose easier than they need. Better: difficulty as in-game choices players find. Spelunky's shortcuts tempt, but starting from the beginning pays in items and unlocks. Dark Souls offers class and build choice, ranged spells, summons, player notes, grinding and AI cheese. (GMTK: "Should Dark Souls Have an Easy Mode?")

**Give stuck players somewhere else to go.** If a boss blocks progress, offer another route or an optional replacement (Silksong's two routes into the Citadel; a caravan that removes a boss fight). Offer more collectibles than a gate needs (Mario 64 needs 70 of 120 stars; Isles of Sea and Sky needs six stones with more available), so stuck players leave, grow and come back with fresh insight. Optional power found by exploring (health, mana, tools) turns exploration into a difficulty slider. (GMTK: "The World Design of Hollow Knight: Silksong"; GMTK: "An excellent block-pushing puzzler on an open ocean"; GMTK: "Super Mario's Invisible Difficulty Settings"; GMTK: "What's The Point Of Hard Games, Anyway?")

**Put a risk-reward ladder inside the core verb.** In Downwell, stomping pays most and is riskiest; novices shoot, experts graduate to stomping. Mario's fleeing 1-up and timed coins are ignorable by the cautious and rewarding to the confident. Mario Maker levels hide a 1-up behind a hard section. (GMTK: "The 100 Games That Taught Me Game Design"; GMTK: "Super Mario's Invisible Difficulty Settings"; GMTK: "Analysing Mario to Master Super Mario Maker")

**Offer degrees of success, not pass/fail.** Grades (Hotline Miami), stars (Overcooked), optional strawberries (Celeste), medals. Weaker players still progress; stronger players have a reason to replay. Rage games with a single narrow pass/fail band frustrate for exactly this reason. (IGC: "Challenge & Difficulty in Game Design"; GMTK: "Super Mario's Invisible Difficulty Settings")

**Use scores as a scalable difficulty layer, and score the behaviour you want.** A score rewards whatever skill you have without a menu (Thumper's S rank). Tony Hawk multiplies combos, devalues repeated tricks and adds gap bonuses, so high-score play is the intended deep game. MGS V scores accuracy, speed and non-detection, so stealth is rewarded without punishing other styles. Assault Android Cactus aligns novice and expert: a draining battery forces everyone to kill aggressively, so a beginner's panic resembles a veteran's chain panic. (GMTK: "Are Score Systems Still Relevant?"; GMTK: "How Game Designers Protect Players From Themselves")

**Reward expert play with harder content, not more power.** Old games gave extra lives and power-ups for expert tasks, a negative loop that pushes experts down. Devil May Cry's score-based currency helps those who need it least. Donkey Kong Country's KONG letters unlock harder levels instead. (GMTK: "How Games Use Feedback Loops"; GMTK: "Super Mario's Invisible Difficulty Settings")

**Design for three levels of play.** Platinum's games are fun for a novice who mashes (level 1), reveal that mechanics combine for a learner (level 2), and hide techniques beyond the tutorial for masters (level 3: dodge-offset, boost-dodge, reload-cancel). Push players toward level 2 with encounters that demand combination (back weak points need slide plus slow-mo plus retreat); push masters to level 3 with a readable score. Depth comes from combining, timing and positioning a small kit, not from adding mechanics. (GMTK: "Depth, Mastery, and Vanquish")

**Low skill floor, high skill ceiling.** Bayonetta is easy to look good in and has deep optional combo systems. A game that is easy to learn and hard to master costs far more effort than a niche one. (GMTK: "Who Gets to be Awesome in Games?"; IGC: "Challenge & Difficulty in Game Design")

**Separate complexity options from challenge options.** A difficulty slider doesn't reduce the number of buttons to remember. Assists that reduce complexity (Forza's braking and racing-line assists, auto-combo, bigger parry windows, optional counter indicators) are a different axis. Offer multiple ways to win: weapons with different difficulty (Hades' shield versus fists), or unlock-based power for those who win through time instead of skill. Tie assists to rewards so players are nudged to turn them off (Forza reduces XP with assists on). (GMTK: "Who Gets to be Awesome in Games?")

**Earned power fantasy beats a handed one, but price the entry fairly.** Spider-Man's swinging hands the fantasy over almost free and is shallow; DOOM Eternal makes you earn it and is more satisfying, but "control mastery" is the entry price, and if it's too high some players never reach the fun. Prime expectations: don't present the player as the best hero from minute one if they must earn power. Keep the core effortless and put the technical layer in optional content with gold medals. (GMTK: "Who Gets to be Awesome in Games?"; GMTK: "Does Spidey's Web-Swinging 'Make You Feel Like Spider-Man'?")

**If you adjust difficulty dynamically, hide it.** Resident Evil 4 secretly adjusts enemy damage, aggression, rush timing, drop quality and even enemy count to performance. Hidden, it keeps players in flow without patronising them; advertised, it invites deliberate failing (speedrunners exploit it) and offends experts. Left 4 Dead throttles spawns by measured stress. Mario Kart's items do it in the open: weak items to the leader, strong to the trailer. (GMTK: "What Capcom Didn't Tell You About Resident Evil 4"; GMTK: "The 100 Games That Taught Me Game Design")

**Or let players bet on difficulty.** Kid Icarus Uprising and Smash let players wager on a harder setting for a bigger payout; Flow lets you eat red or blue organisms to go up or down. In short-run games, let players pick difficulty per run with gently scaled rewards so the choice isn't punished (Voidigo). (GMTK: "What Capcom Didn't Tell You About Resident Evil 4"; IGC: "Voidigo")

**Make the easy valve a diegetic resource.** Octojump lets players spend ink per level on extra jumps or hover. A stuck player can buy past a hard level; a strong player can dodge the one level they can't get the knack of. Because it's part of the fiction, nobody feels embarrassed. The boost should help without trivialising, and some levels need the right upgrade choice. Ori's soul links make checkpoints cost energy also used for attacks; Jusant gives three pitons per climb. (IGC: "This Puzzle Platformer Has a Unique Approach to Difficulty"; GMTK: "5 Bits of Good Game Design from 2015"; GMTK: "How Jusant Makes Rock-Climbing More Immersive")

**Paid hints serve both groups.** Phantom Hourglass statues reveal chests for a few rupees: players who want to be stuck-proof pay, others ignore it and feel good about not paying. (GMTK: "Zelda: Phantom Hourglass and Spirit Tracks' dungeon design")

**Starting choices can be hidden difficulty.** Keep Driving's background choices change your tools and safety net. (IGC: "Oregon Trail, Keep Driving, 80 Days, Organ Trail")

### Named tools

- **Three pipes model** (GMTK: "Super Mario's Invisible Difficulty Settings"). Tag every feature as critical path, top pipe or bottom pipe. Check that each pipe exists and that players can move between them mid-run.
- **Three levels of play** (GMTK: "Depth, Mastery, and Vanquish"): novice fun / learner discovery / master technique. Write one encounter that pushes each transition.
- **Score components** (GMTK: "Are Score Systems Still Relevant?"): multiplier, decay on repeat, bonus for variety and position, penalty for the anti-pattern.

### Pitfalls

- **Rewarding experts with power.** Fix: reward with harder content, cosmetics, or score. (GMTK: "How Games Use Feedback Loops")
- **Unreadable scoring.** Vanquish shows a bare number, so players can't tell what advanced play to aim for. Fix: grades and medal criteria that name the behaviour. (GMTK: "Depth, Mastery, and Vanquish")
- **Early bad grades demoralise.** Fix: hide expert modes until earned (Cactus hides Pro Mode until a full chain), and keep the core fun without the score. (GMTK: "Are Score Systems Still Relevant?")
- **Visible, mocking help.** Kong's skip and the MGS V chicken hat offend experts and mock strugglers. Fix: hide it, or make it diegetic. (GMTK: "What Capcom Didn't Tell You About Resident Evil 4")

---

## 5. Assists and difficulty options

### Principles

**State the intended experience, then offer help.** Celeste explains, before Assist Mode turns on, that the game is meant to be challenging, who the mode is for, and that it recommends playing without it first. Players know which way is "proper" and that the others are alternatives. (GMTK: "What Makes Celeste's Assist Mode Special"; GMTK: "10 Game Design Lessons from 10 Years of GMTK")

**Place options so they don't carry the weight of the main mode.** Bury them in a menu rather than on the first screen: Darkest Dungeon's config toggle with a warning, Heat Signature's permadeath option with a polite ask. SOMA added Safe Mode two years after launch, once the intended experience was established. (GMTK: "What Makes Celeste's Assist Mode Special"; GMTK: "Balatro's 'Cursed' Design Problem")

**Name and word it as help, not as design.** "Assist" is less judgmental than "Easy" or "Cheat". Tom Francis's point: you are offering help, not asking players to design how the game should work. Use non-patronising wording ("focus on the story" rather than "for babies"), describe exactly what each mode changes, and mark the intended difficulty. (GMTK: "What Makes Celeste's Assist Mode Special"; GMTK: "How Accessible Were 2019's Biggest Games?"; IGC: "Challenge & Difficulty in Game Design")

**Make assists granular and non-punishing.** Celeste: game speed in 10% steps, infinite dashes, invincibility, chapter skip; all content, endings and achievements stay available. Granular per-system difficulty (separate combat, exploration, puzzle and stealth sliders; Dishonored's sliders; Darkest Dungeon turning off corpses; SOMA with no enemies; Furi invincibility) beats easy/normal/hard. (GMTK: "What Makes Celeste's Assist Mode Special"; GMTK: "Improving Games for Those with Cognitive Disabilities"; GMTK: "How Accessible Were 2020's Biggest Games?")

**Don't make the easy path a lesser version.** Cuphead's Simple Mode cut boss phases, was offered before every fight, was poorly explained and didn't count as a win. (GMTK: "What Makes Celeste's Assist Mode Special")

**Help should be temporary and local, timed for despair.** Mario's help lapses after the stage, so the next level asks for skill again. Nintendo agonised over offering Super Guide when the player is near tears, not while still determined. Assists can cost something (a bronze star in Galaxy 2, no shining file star) so players drift back up. Avoid permanent easy switches you can't undo. (GMTK: "Super Mario's Invisible Difficulty Settings")

**Never force an assist.** The Pokemon remakes' mandatory team-wide EXP share ruined challenge for some; an always-visible "tidy inventory" button tempts players who'd rather not. An option that goes against the design intent will be turned on by most people, so ask who each option is for. (GMTK: "Why Capcom is the King of Remakes"; GMTK: "Balatro's 'Cursed' Design Problem")

**Optional modes can widen audience without hurting the core.** SOMA Safe Mode, Below's Explore mode, Pathologic 2's sliders, Bad North's level-restart "learning" toggle (which panelists said made learning counters possible before the harsh mode). (GMTK: "Should Designers Listen to Negative Feedback?"; IGC: "Bad North")

**Keep content beyond combat reachable.** Exploration, lore and story shouldn't be locked behind combat skill. Tunic's options let a non-expert finish. (GMTK: "What's The Point Of Hard Games, Anyway?")

**Don't tie input simplification to easier rules.** A motor disability has nothing to do with decision-making; Detroit's simplified controls also lowered challenge. Offer them independently. (GMTK: "Making Games Better for Players with Motor Disabilities")

**Hints: fix the design first, then hint subtly.** When testers get stuck, first fix layout, lighting, framing (Metroid Prime added spotlights over morph-ball tunnels). If you use hints, make them delayed, non-repeating, in-fiction, and opt-in; let players set a hint level. Over-hinting removes exploration, planning, risk-reward and the "aha". (GMTK: "Why do God of War's Characters Keep Spoiling Puzzles?"; GMTK: "Valve's 'Secret Weapon'")

### Named tools

- **Pre-activation explainer** (GMTK: "What Makes Celeste's Assist Mode Special"): intent, who it's for, recommendation to try without it first.
- **"Who is this option for?" test** (GMTK: "Balatro's 'Cursed' Design Problem"). Other ways to serve the other audience: late-game unlock (Chrono Cross fast-forward), a polite ask, mods, a cheat code.

### Pitfalls

- **Judgmental naming or first-screen placement.** Fix: "Assist", buried, explained. (GMTK: "What Makes Celeste's Assist Mode Special")
- **Assists shown too early.** Fix: offer after repeated failure. (GMTK: "Super Mario's Invisible Difficulty Settings")
- **Assist mode that removes content or credit.** Fix: keep endings and achievements. (GMTK: "What Makes Celeste's Assist Mode Special")

---

## 6. Failure, death and retry

### Principles

**Death is a tool for tension, and tension needs something to lose.** Avoiding death alone is a weak motivator. Give players collection and progression that feels good, so death costs something they care about. (IGC: "How to Make the Best Bullet Heaven")

**Choose what a death changes.** The default black screen and retry drains tension. Alternatives: the world changes (procedural regeneration forces mastery of rules rather than memorised layouts); who you are changes (Rogue Legacy heirs; Transistor removes one of four powers and forces a loadout remix); death leaves a mark (Shadow of Mordor's orc who killed you is promoted and remembers you); a recoverable cost (Souls corpse run, fighting your zombified last character); death becomes part of play (past selves fight beside you); continue past death (a second-chance minigame, a buddy rescue). (GMTK: "Redesigning Death")

**Make the death penalty change how you play the next minute.** Dark Souls drops your currency where you died: a pile "on the line" makes every step tense. (GMTK: "The 100 Games That Taught Me Game Design")

**But don't let death drag the player back over cleared ground in a game that wants them to go elsewhere.** Corpse runs pull players to the same spot, which fights Silksong's and Hollow Knight's "go explore somewhere else" design. Sending players far back on death discourages exploration. Prefer bankable currency, mild penalties, and mana that isn't lost until retrieval. (GMTK: "The World Design of Hollow Knight: Silksong"; GMTK: "The World Design of Hollow Knight"; GMTK: "The Legend of Zelda / Zelda II's dungeon design"; GMTK: "What's The Point Of Hard Games, Anyway?")

**Calibrate stakes: lenient enough to encourage risk, harsh enough to sting.** Uncharted's ten-second respawn removes stakes; FTL-style harshness discourages risk. The Swindle's three-way outcomes (pull it off, partial failure with alarm but escape, full failure) always produce a story. (GMTK: "Is The Swindle the First Great Heist Game?")

**Build a wide, reversible failure spectrum.** Tom Francis's idea: many states between perfect and total failure, so one mistake nudges you along instead of ending the run. MGS V has suspicion, reflex slow-mo, a guard who must call for help, retreat and a chopper call. Graded stealth detection (fill-up meter, suspicious, alerted, combat, search, heightened caution, back to idle) lets mistakes be recovered. (GMTK: "Playing Past Your Mistakes"; GMTK: "How do Stealth Games Deal with Detection?")

**Don't let mistakes snowball.** XCOM's lost soldiers become weaker rookies, more losses, then save-scumming. Aspirational rewards for perfection (ranks) are fine; mechanical punishment for imperfection isn't. Pyre pairs its positive loop with a negative one (XP even for losses, and the goal itself sends your strongest away), so mistakes are road bumps, not tipping points. (GMTK: "Playing Past Your Mistakes"; GMTK: "How Games Use Feedback Loops")

**Small, unpredictable, recoverable setbacks force improvisation.** Far Cry 2's jammed gun, malaria and breakdowns bounce you from execution back to planning. Because they're small and random, players don't reload to dodge them. (GMTK: "Playing Past Your Mistakes")

**If you want consequences, remove the rewind.** Constant autosaves (Darkest Dungeon, The Long Dark) or checkpoint-only suspend saves (Dark Souls) make risk decisions mean something. Quick-save/load undermines tension; encounter-start checkpoints, limited rewinds, or costs that escape can't heal (Batman's health regenerating only after the encounter) keep it. (GMTK: "Playing Past Your Mistakes"; GMTK: "How do Stealth Games Deal with Detection?")

**Ask what lives are for before importing them.** Against: losing cleared content is frustrating and lives are hard to balance. For: fear of losing progress raises stakes, extra lives are a strong reward. Better variants: lives per level or per boss (Furi gives three per fight), softened restarts (keep cash and upgrades), checkpoints as a decision (Shovel Knight lets you break checkpoints for gems; Panzer Paladin spends a weapon; Ori spends currency), or retries counted silently toward a reward (Crash 4's gem for few deaths). Removing lives lets you tune difficulty through level design rather than penalty (Super Meat Boy). (GMTK: "Are Lives Outdated Game Design?"; GMTK: "How Game Designers Solved These 11 Problems")

**Make checkpoints a resource when you want tactics.** Three pitons per climb in Jusant turns a safety net into a choice. (GMTK: "How Jusant Makes Rock-Climbing More Immersive")

**Place checkpoints generously early, sparsely later.** A single checkpoint at the top of a gauntlet raises tension. (GMTK: "The World Design of Dark Souls")

**Retry must be fast.** Neon White's 20-30 second levels never make a retry a chore. Golem Gourmet aims for 5-15 minute runs so a session fits several. (GMTK: "How Neon White Lets You Speedrun Speedrunning"; IGC: "How I'm Designing Accessible Progression in My Game")

**Avoid the "Monopoly problem".** Players don't mind losing; they hate taking a long time to lose. If losing two of five commanders effectively dooms a run but the game won't end it, the player is trapped in a soft-lose state. Provide recovery mechanics, let failure resolve fast, or add a concede button. (IGC: "Bad North")

**Make losing visible and characterful.** Losing deserves a big beat (ghosts flying up, a wincing face), not a bare "game over" text. Gambling research suggests the catharsis of running out is part of the appeal. With enough variety and humour, losing itself is fun because each run shows new things; design funny ways to fail. (IGC: "I Think I Broke Hexagod?"; IGC: "Is 'Roguelike Blackjack' a Cursed Design Concept?"; IGC: "Voidigo")

**Learn-by-dying works only when failures are legible.** Bad North teaches counters through visible, emotional failure, and it works because deaths read as "my fault" (spread too thin, bad upgrade). A failure-heavy game needs enough levers that players feel they're learning, not being told they suck; treat each boss as a puzzle. (IGC: "Bad North"; IGC: "Retro Boss Rush vs Game Design Doctor")

**Repeat success, not just failure.** Dark Souls repeats failure until you succeed; Hitman repeats success until the finish satisfies you. A first Hitman run still completes the mission, then you improve. (GMTK: "Hitman, and the Art of Repetition")

**Early unwinnable defeats can teach and motivate.** Getting wrecked by skeletons in Dark Souls' catacombs, or by Breath of the Wild's Lynel in hour one, creates a goal and makes the later win feel earned, provided the game lets you walk away. (GMTK: "The World Design of Dark Souls"; GMTK: "Zelda: Breath of the Wild - An Open World Adventure")

### Pressure and timers (closely linked to failure)

**Choose the stakes of the clock: fail state, escalation, or missed reward.** XCOM 2's mission-failing timers made players feel punished. Alternatives: Invisible Inc's Security Level rises each turn and adds cameras and guards (slowness raises difficulty rather than ending the run; it still lost some players, so a toggle was added); Mario + Rabbids rewards turn count against par; XCOM Enemy Within's Meld canisters self-destruct, so failure is a missed opportunity. (GMTK: "Three Other Approaches to Turn Timers")

**Pressure should escalate, not end the run instantly.** Roguelikes need something to stop players scouring every corner (Spelunky's ghost at ~2.5 minutes, FTL's fleet, Dead Cells' timed doors). An instant-death timer is too harsh. (GMTK: "Wait, Didn't Arkane Already Make Deathloop?"; GMTK: "How Game Designers Protect Players From Themselves")

**Prefer incentives to punishments, with the same numbers.** World of Warcraft's declining XP caused revolt; the identical system framed as a rest bonus was accepted. (GMTK: "How Game Designers Protect Players From Themselves")

### Named tools

- **Death redesign menu** (GMTK: "Redesigning Death"): world / character / loadout / enemy state / narrative / second chance. Pick one that fits the theme.
- **Failure spectrum** (GMTK: "Playing Past Your Mistakes"): list every state between perfect and dead, and how the player moves back up.
- **Clock stakes choice** (GMTK: "Three Other Approaches to Turn Timers"): fail state vs escalation vs expiring reward vs reward for speed.

### Pitfalls

- **Default "lose a few minutes, retry".** Fix: make death change something. (GMTK: "Redesigning Death")
- **Revive systems so lenient tension disappears** (Prince of Persia; BioShock, where enemies stay damaged after you revive). Fix: attach a cost. (GMTK: "Redesigning Death")
- **Penalties that snowball.** Fix: counter-loop, rookie-forcing missions, or reward instead of punish. (GMTK: "How Games Use Feedback Loops")
- **Hard fail timers.** Fix: escalation or expiring reward. (GMTK: "Three Other Approaches to Turn Timers")
- **Soft-locked runs.** Fix: concede, recovery, or quick resolution. (IGC: "Bad North"; IGC: "Cosmic Outpost")

---

## 7. Roguelike-specific difficulty: persistence, builds and degenerate play

### Principles

**Know the roguelike/roguelite trade.** Pure roguelike: flat difficulty across attempts, so a win proves skill, but weak players may never finish and a failed run leaves nothing. Roguelite: every run earns something and anyone can eventually win, but difficulty is highest at the start and falls over time, success depends on meta level, and wins are ambiguous: did you get better, or did the game get easier? (GMTK: "Roguelikes, Persistency, and Progression")

**Unlock variety, not strength.** Gungeon adds guns at roughly equal power; Nuclear Throne unlocks characters that differ rather than outclass; Downwell unlocks cosmetics; Hades unlocks story and relationships, so failure still gives narrative. Voidigo has no permanent power upgrades; its unlocks widen content, and getting better is the progression, which the game must communicate because players now expect Hades-style spend-to-grow. (GMTK: "Roguelikes, Persistency, and Progression"; IGC: "Voidigo")

**Help weaker players without changing balance forever.** Shortcuts that skip content but cost something (Spelunky's shortcuts forfeit leaderboard time and the items needed for the secret ending), or carry-over boosts that last one run (Into the Breach keeps one levelled pilot). (GMTK: "Roguelikes, Persistency, and Progression")

**Keep grind from replacing skill.** Bank-it-or-lose-it: Rogue Legacy's Charon takes unspent gold, Dead Cells loses unspent cash on death, so you must prove skill within one run to reach the upgrade station. Make the game winnable with zero upgrades and treat that as a meta challenge. (GMTK: "Roguelikes, Persistency, and Progression")

**Permanent power needs a counter-force.** Deathloop lets you keep everything and becomes trivial within hours; Mooncrash raises hazards and shrinks timers as you complete more objectives. (GMTK: "Wait, Didn't Arkane Already Make Deathloop?")

**Control the chaos of random starts.** Slay the Spire gives a start bonus only if you reached the first boss last run, which stops restart-until-lucky. Pandemic seeds epidemics evenly; Diablo 3 weights loot to your class; Spelunky avoids a dark level if you were fast. A start that decides whether a run is worth playing makes skill and luck unclear. (GMTK: "The Two Types of Random in Game Design")

**If randomness can block a plan, give tools to bend it.** Ways to remove, boost, re-roll or filter draws. (GMTK: "Blue Prince: Can a random puzzle game actually work?")

**A degenerate strategy breaks the game's purpose, not its rules; reliability is the key variable.** Broken builds are fun when rare and damaging when reliable. A power spike is fun because it's a transgression; if you can do it every run, it becomes a toy. If a best answer is obvious, players who enjoy working out builds lose their puzzle, and experimentation dies. Options needn't be equal; some "wobble" (usually good, situationally bad) is healthy. (IGC: "October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies")

**Counter-design, then dilute.** If testers converge on one approach, add enemies and bosses that pressure it (Slay the Spire bosses that punish decks of many cheap cards), hidden among semi-random encounters. Grow the item pool through unlocks so early "best" picks appear less often and new items tempt experimentation. Permadeath plus randomness stop one broken synergy from becoming the permanent optimum. (IGC: "October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies"; IGC: "Omelet You Cook"; GMTK: "How Synergies Make Slay the Spire Fun")

**Players will optimise the fun out; make the fun play the best play.** If a loophole wins, players will use it repeatedly however tedious. The Swindle's original dominant strategy (steal tiny amounts and leave, thousands of times) was killed by a 100-day deadline and multipliers for greed. Prefer encouraging the wanted behaviour with moment-to-moment incentives (Doom's glory kills drop health so you run at enemies; Bloodborne's rally heals on aggression; Hyper Light Drifter's gun ammo recharges from sword hits) over hard blocks; keep the unwanted tactic valid but non-exclusive. (GMTK: "Is The Swindle the First Great Heist Game?"; GMTK: "How Game Designers Protect Players From Themselves"; GMTK: "Playing Past Your Mistakes"; GMTK: "5 Bits of Good Game Design from 2015")

**Counter kiting with loot on the floor.** A 2D action roguelike where running away and shooting beats everything gives the player no choices. Hades' drops from kills create a split-second choice to stay safe or dive for the pickup; auto-vacuumed loot removes that and encourages dull, safe play. Survivor-likes rely on the same thing: physical XP gems make the arena two overlapping heat maps, danger and reward. (IGC: "An Indie to Rival HADES?"; IGC: "How to Make the Best Bullet Heaven")

**Watch for i-frame cheese.** Voidigo's jump-dodge has long i-frames, so players spam it at the busiest moments and it stops testing skill. (IGC: "Voidigo")

**Tie healing to the verb you want.** Doom's staggered enemies drop health when executed up close; regenerating health erases consequences and lets sloppy and clean play even out. Health can be a reward for style, a currency, or a state that changes rules. (GMTK: "The 100 Games That Taught Me Game Design"; GMTK: "How Games Do Health"; GMTK: "How Game Designers Solved These 11 Problems")

**Put pressure on the player through resources tied to combat.** Doom's four Ps: priority (which enemy), preference (which weapon), preservation (how to restore health, ammo, armour from combat itself), position (where to stand). Resources from combat make need hijack priorities mid-fight. But resource scarcity so strict it consumes all attention (DOOM Eternal's armour and ammo) over-weights preservation. (GMTK: "The 4 'P's of DOOM's Amazing Combat")

### Named tools

- **Degenerate-strategy check** (IGC: "An Indie to Rival HADES?"): while playing, ask "is there anything that would make me do something other than what I'm doing now?"
- **"Can the player reach the goal more easily in a boring way?" audit** (GMTK: "How Game Designers Protect Players From Themselves").
- **Exploit stack test** (IGC: "I Think I Broke Hexagod?"; GMTK: "Is The Swindle the First Great Heist Game?"): stack the strongest-looking option repeatedly, and look for a safe minimal repeated action; add a timer, cap or multiplier to kill it.
- **Unlock label** (IGC: "Voidigo"): note on every unlock whether it adds power, variety or difficulty.
- **Feedback-loop diagnosis** (GMTK: "How Games Use Feedback Loops"): mark each resource flow as positive or negative, then add a dampener or counter-loop.

### Pitfalls

- **Meta power so large the early game is hardest.** Fix: variety unlocks, bank-or-lose, zero-upgrade wins. (GMTK: "Roguelikes, Persistency, and Progression")
- **No pressure, so players clear every corner.** Fix: escalating pursuer. (GMTK: "Wait, Didn't Arkane Already Make Deathloop?")
- **Upgrades you get eventually in any order.** That isn't a choice; without build-defining decisions players aren't invested. (IGC: "Twisted Tower Demo First Impressions")

---

## 8. Player psychology around challenge

### Principles

**Players read your game's difficulty from its look.** Aesthetic signals difficulty, so a hard game in cute clothing, or a polished, pretty game that is actually a rage game, sets a false promise. (IGC: "I Think I Broke Hexagod?"; IGC: "Thanks for 40k Subs!!!")

**Prime expectations through framing.** If power is earned, don't open by presenting the player as the strongest hero; Skate frames you as an amateur. (GMTK: "Who Gets to be Awesome in Games?")

**Type 2 fun is real but personal.** Hard-to-endure, rewarding-to-remember fun works; but one player's type 2 is another's type 3 (just bad), so know which audience you're targeting. (IGC: "What is Fun? A Game Design Introduction")

**Productive discomfort is part of the pleasure.** Mystery, tension, challenge and accomplishment all cost some discomfort. Smoothing every edge (breadcrumbs, never getting lost) removes a pleasure too. Friction can be a design choice when it supports the fantasy (Far Cry 2). (IGC: "Derek Yu - Spelunky"; GMTK: "The 100 Games That Taught Me Game Design")

**Players want to beat what beat them.** Players dislike auto-balance that eases off after they die; they want to defeat the enemy that killed them. (IGC: "Jesse Schell - The Art of Game Design")

**Players misjudge probability and balance.** They misread odds, which is why games quietly skew numbers; the perception of balance matters as much as balance (a patch-note "nerf" that was never coded still cut a champion's pick rate). (GMTK: "The Two Types of Random in Game Design"; GMTK: "How Games Get Balanced")

**Flow covers flaws, and fatigue changes perceived difficulty.** Players in flow overlook rough edges; breaking flow with friction exposes them. (IGC: "Tynan Sylvester - Designing Games")

**Challenge creates attachment; ease without stakes creates indifference.** If nothing threatens the player, nothing feels earned; if everything does from the start, they never get attached (section 3). (IGC: "How to Make the Best Bullet Heaven")

**Interpret feedback about difficulty; don't obey it.** Feedback shows problems, not solutions. Vocal critics skew toward wanting more difficulty and complexity; use telemetry but be "data informed, not data driven". Check onboarding before blaming a mechanic: maybe the DOOM Marauder's problem is that the tutorial doesn't show the effective strategies. Ask what emotion the mechanic was for (Nioh turned durability complaints into item familiarity, keeping the reason to swap weapons). Don't sand off everything interesting: Resident Evil 3's Nemesis was neutered after Mr. X complaints. Explain your design reasons to build buy-in. (GMTK: "Should Designers Listen to Negative Feedback?")

**Confused players report "too hard".** Before easing, check whether the player is confused rather than under-skilled; onboarding and UX are where playtests help most. Write down the problem ("stuck on level 3"), not the fix ("make level 3 easier"), because the cause might be a tutorial gap or a bad upgrade curve. (IGC: "The ULTIMATE Playtest Guide"; IGC: "Answering Your Playtesting Questions")

**Genre veterans bring habits that distort your difficulty.** Players of a reaction-based roguelike kept standing and trading hits because it looked like Dead Cells or Hades, even though the main attack was deliberately weak. Record each tester's genre background; veterans and newcomers fail in different places. Hardcore players are good at finding exploits and poor at advising fixes. (IGC: "The ULTIMATE Playtest Guide"; IGC: "Answering Your Playtesting Questions"; GMTK: "Valve's 'Secret Weapon'")

**Test difficulty with the right audience.** Hardcore FPS testers wanted a harder GLaDOS fight; the real audience wanted slow and cerebral. Serve the hardcore with optional content. (GMTK: "Valve's 'Secret Weapon'"; GMTK: "Don't make this assumption about your players")

**Watch for difficulty signals in behaviour.** White knuckles, repeated attempts, eyes wandering, retry versus quit after failing. Players forget being stuck once they solve it, so end-of-session questions miss the stumbles. Find where people die with telemetry (Half-Life 2: Episode One). (IGC: "The ULTIMATE Playtest Guide"; IGC: "Answering Your Playtesting Questions"; GMTK: "Should Designers Listen to Negative Feedback?")

### Pitfalls

- **Converging on a middle-of-the-road game by chasing complaints.** Fix: be brave; make contentious mechanics optional rather than deleting them. (GMTK: "Should Designers Listen to Negative Feedback?")
- **Using guilt or FOMO for retention.** Streaks and expiring passes punish players for taking time off. Fix: non-expiring goals, engaging rather than addictive pacing. (GMTK: "How Fortnite Exploits Your FOMO"; GMTK: "How to Keep Players Engaged (Without Being Evil)")

---

## 9. Accessibility

### Principles

**Treat accessibility as barrier removal, separate from challenge.** A barrier is a struggle the designer didn't intend. You can't judge whether your real challenge is enjoyable while barriers exist, and fixes usually help many more players than the target group. A disability is the product of a design that doesn't accommodate. (IGC: "Challenge & Difficulty in Game Design"; IGC: "I Playtest Your Games [Feb 2025]"; GMTK: "Making Games Better for Gamers with Colourblindness & Low Vision")

**Make it a pillar so it survives deadlines; build it into each feature.** Forza Horizon 5 treated accessibility as a core pillar. Mind Over Magnet added colourblind support, full remapping and simple backgrounds per feature rather than retrofitting. Ship it at launch, not months later. (GMTK: "How Accessible Were 2021's Games?"; GMTK: "What it's like to release a game on Steam"; GMTK: "How Accessible Were 2019's Biggest Games?")

**Features must be robust, not just present.** Toggle aim without toggle run, captions saying only "animal noise", and glitchy subtitles undermine the feature. Consult disabled players and specialist reviewers; publish your accessibility information. (GMTK: "How Accessible Were 2021's Games?"; GMTK: "How Accessible Were 2019's Biggest Games?")

### Motor

- **Full remapping inside the game**, per mode and per character where relevant, not just system-level or presets; at minimum a left-handed preset. (GMTK: "Making Games Better for Players with Motor Disabilities"; GMTK: "How Accessible Were 2020's Biggest Games?")
- **Toggle instead of hold** for aim, sprint, block and similar; avoid multi-button holds. Long trigger holds gave Mark Brown RSI in Jusant. (GMTK: "How Accessible Were 2021's Games?"; GMTK: "How Jusant Makes Rock-Climbing More Immersive"; IGC: "I Think I Broke Hexagod?")
- **No forced mashing, wiggling or timed QTEs**; offer hold-instead or auto-complete. (GMTK: "Making Games Better for Players with Motor Disabilities")
- **Sensitivity, response curve and dead-zone sliders**; one-stick or one-hand play via auto-follow camera, aim assist, single-button combos, auto-fire. (GMTK: same)
- **Versatile verbs have an accessibility cost.** Hold, multi-press and repeated tapping create barriers; offer alternatives. (GMTK: "The Secret of Mario's Jump (and other Versatile Verbs)")
- **Pause in all modes.** (GMTK: "Making Games Better for Players with Motor Disabilities")
- **Rumble adjustable and never the only channel.** (GMTK: same)
- **Support multiple input devices**, but budget time: mouse and stick aren't interchangeable. (GMTK: "How to make a good platforming character")

### Visual

- **Never rely on colour alone.** Add shape, symbol, pattern, position or animation (Recore's arrows on enemy health bars; Among Us task symbols). Roughly 1 in 12 men are colourblind. (GMTK: "Making Games Better for Gamers with Colourblindness & Low Vision"; IGC: "I Playtest Your Games [Feb 2025]")
- **Offer palette choices with live preview, not full-screen filters**; lock team colours to safe pairs (blue/orange, red/blue) and use strong light/dark difference. Never ship a mode that merely simulates colourblindness. Make art neutral and tint in code so colours are user-configurable. (GMTK: "Making Games Better for Gamers with Colourblindness & Low Vision"; GMTK: "How Accessible Were 2019's Biggest Games?"; GMTK: "How to make a good platforming character")
- **Text size**: the most common failure. Around 28 px minimum on console (46 for subtitles), UI scale and text size options, and a check that scaled UI and subtitles don't overlap. Test on a TV across the room. (GMTK: "Making Games Better for Gamers with Colourblindness & Low Vision"; GMTK: "How Accessible Were 2019's Biggest Games?")
- **Visual clarity options**: outlines on enemies and pickups in a player-chosen colour, background dimming or desaturation, high-contrast mode, UI opacity. (GMTK: "How Accessible Were 2021's Games?"; GMTK: "How Accessible Were 2020's Biggest Games?")
- **Typography**: plain sans-serif for anything read in play, no full sentences in all caps, high contrast with outline or panel over moving gameplay, few fonts with consistent roles. Hard-to-read instructions measurably worsened task performance in a cited study. (IGC: "Typography Basics Every Game Dev Should Know")

### Auditory

- **Never convey critical information by sound alone.** Pair with visual cues and directional captions (Minecraft arrows, Fortnite's ring of icons). In multiplayer, make the visual sound indicator default so it isn't an advantage. (GMTK: "Making Games Better for the Deaf and Hard of Hearing"; GMTK: "How Accessible Were 2019's Biggest Games?")
- **Subtitles to film standards**: large, plain, high contrast, ~37-42 characters per line, two lines, ~0.3 s per word, speaker names, all lines including combat barks and guard chatter that carry gameplay information, on by default (97% kept them on in Far Cry New Dawn), toggle available before the first spoken line. (GMTK: "Making Games Better for the Deaf and Hard of Hearing"; GMTK: "How Accessible Were 2019's Biggest Games?")
- **Separate volume sliders** for effects, dialogue, music, ambience. **Test by playing muted.** (GMTK: "Making Games Better for the Deaf and Hard of Hearing")

### Cognitive and comfort

- **Switches for camera effects**: screen shake, head and weapon bob, motion blur; an FOV slider; avoid sudden big camera moves. (GMTK: "Improving Games for Those with Cognitive Disabilities"; GMTK: "How to Make a Good 2D Camera")
- **Flashing and pattern options**; check footage with a flash analyser (Harding). (GMTK: "Improving Games for Those with Cognitive Disabilities"; GMTK: "How Accessible Were 2020's Biggest Games?")
- **Text layout**: clean sans-serif, mixed case, 1.5x line spacing, ~70 characters per line, solid background, optional dyslexia font, never auto-advance text. (GMTK: "Improving Games for Those with Cognitive Disabilities")
- **Objective always available** in short plain sentences; replayable tutorials and a practice area; pause with the objective shown; game speed settings. (GMTK: same)
- **Particle and trail switches** reduce visual noise for everyone. (GMTK: "How to make a good platforming character")

### Named tools

- **Audit by category** (GMTK: "How Accessible Were 2019's Biggest Games?"; GMTK: "How Accessible Were 2020's Biggest Games?"): controls, subtitles, audio-only info, text size, visual noise, colour, flashing, difficulty.
- **Simulation filters** (Color Oracle, Sim Daltonism) on HUD, alerts, enemy types, rarity, damage indicators. (GMTK: "Making Games Better for Gamers with Colourblindness & Low Vision")
- **Mute test, across-the-room test, greyscale test.** (GMTK: same; GMTK: "Making Games Better for the Deaf and Hard of Hearing"; IGC: "Darkest Dungeon's Interface Design Principles")
- **Resources named**: Xbox Accessibility Guidelines, CanIPlayThat, DAGERS, AbleGamers, Taming Gaming. (GMTK: "How Accessible Were 2021's Games?"; GMTK: "Making Games Better for Players with Motor Disabilities")

### Pitfalls

- **Colour-only status, micro text, ornate fonts, hold-only inputs, late patches.** (GMTK: "How Accessible Were 2019's Biggest Games?")
- **Forced motion effects and auto-advancing text.** (GMTK: "Improving Games for Those with Cognitive Disabilities")
- **Sound puzzles with no alternative.** (GMTK: "Making Games Better for the Deaf and Hard of Hearing")

---

## Applying this to an action roguelite

These are implications for a 3D action roguelite built around a small verb set (for example, a scarce-ammo gun plus a melee weapon that refills it), judged by players who reject designs where "I can just dash and ignore the resources", where upgrades are "meaningless", where there is "an annoying countdown", and where the game was too easy.

1. **Write the challenge sentence before tuning anything.** "This game tests ___ and the player comes for ___." For a gun-and-blade loop, the skill is likely *resource tempo under threat*: choosing when to spend scarce shots versus closing to melee to refill, while reading who to hit first. If a playtest reveals players are not exercising that skill, no amount of HP tuning will fix it. (IGC: "Challenge & Difficulty in Game Design")

2. **"Too easy" and "I can just dash and ignore the resources" are the same bug.** Both mean the lazy dominant strategy wins. Run the degenerate-strategy check every session: "is there anything that would make me do something other than what I'm doing now?" Then counter-design: enemies that punish standing at range (the reason to close in), enemies that punish dash-spam (delayed or tracking attacks timed to dash recovery, area denial that i-frames don't outlast), and resource drops placed in danger so ignoring them has a cost. Keep dash i-frames short enough that spamming them at the busiest moment fails. (IGC: "An Indie to Rival HADES?"; IGC: "Voidigo"; GMTK: "What's The Point Of Hard Games, Anyway?")

3. **Make the resource the reason to engage, the way Doom does.** Ammo, health or shield that comes *from* the risky verb (melee kills refill ammo; staggered enemies drop health only when finished up close) means preservation hijacks priority mid-fight, which is the Doom 4 Ps engine. Do not auto-vacuum pickups; floor drops create the second heat map. Avoid regenerating health; it lets sloppy and clean play even out. (GMTK: "The 4 'P's of DOOM's Amazing Combat"; GMTK: "How Games Do Health"; IGC: "How to Make the Best Bullet Heaven")

4. **Raise difficulty by mix and damage, not by health.** Introduce each enemy alone, then combine. Each new enemy should need a different answer (priority target, different weapon, different position). Scale damage rather than making sponges. Layer patterns and arena pressure (hazards, shrinking safe ground) rather than speeding one attack. (GMTK: "The Design of Dead Space - Part 1"; IGC: "Twisted Tower Demo First Impressions"; GMTK: "How Cuphead's Bosses (Try to) Kill You")

5. **Replace the countdown with escalation or a reward.** If the room needs pressure to stop camping or kiting, use rising threat (reinforcements arrive, hazards spread, an elite joins) or a reward for speed (bonus drop if cleared fast, an expiring pickup), never a fail-state timer. Spelunky's ghost and Invisible Inc's security level are the model: slowness makes things harder and more interesting, it does not end the run. (GMTK: "Three Other Approaches to Turn Timers"; GMTK: "Wait, Didn't Arkane Already Make Deathloop?")

6. **Use a sawtooth across rooms, with real downtime.** Rooms that go quiet when cleared; a spike, then a breath; an easy short room at the start of each new biome; the difficulty hump early in a run and novelty carrying the late run, because players tire after 30-40 minutes. Keep the first 30 seconds and first room easy enough that the player feels competent and attached before you threaten them. (GMTK: "How Space Invaders Birthed Japanese Games"; IGC: "Derek Yu - Spelunky"; IGC: "How to Make the Best Bullet Heaven"; IGC: "An Indie to Rival HADES?")

7. **Upgrades should change how you play, not +X%.** Unlock variety rather than power between runs, dilute the pool as it grows, and make rare upgrades change a rule. If permanent meta-power exists, add a counter-force or make it bank-or-lose. Make the game winnable with zero meta upgrades. This directly answers "meaningless upgrades". (GMTK: "Roguelikes, Persistency, and Progression"; IGC: "October Patreon Q&A 1/3"; IGC: "Voidigo")

8. **Fairness in 3D needs extra work.** Telegraph every heavy attack with animation and sound, longer for bigger ones; reserve one danger colour and shape language for enemy attacks only; give off-screen indicators or reduce off-screen aggression when the camera is close; avoid contact-damage deaths; warn clearly before spawns appear near the player. Bias hit detection toward the player (forgiving player hurtboxes, generous melee hitboxes). (GMTK: "The Challenge of Cameras"; IGC: "Voidigo"; IGC: "Retro Boss Rush vs Game Design Doctor"; GMTK: "What Makes Good AI?")

9. **Weave difficulty into play rather than a menu.** Optional risk-reward within the run (a harder elite room for a better reward, a cursed pickup), optional performance goals per room (no-damage or speed grades that pay in cosmetics, lore or harder content, not power), and per-run difficulty choice since runs are short. If you add an assist mode, frame it Celeste-style. (GMTK: "Super Mario's Invisible Difficulty Settings"; GMTK: "How Games Use Feedback Loops"; IGC: "Voidigo"; GMTK: "What Makes Celeste's Assist Mode Special")

10. **Make death matter and resolve fast.** A run lost should give something (story beat, unlock of variety, knowledge) and show a characterful loss moment. A run that is clearly doomed should end quickly or offer a concede. Retry from death to control should take seconds. (GMTK: "Redesigning Death"; IGC: "Bad North"; IGC: "I Think I Broke Hexagod?")

11. **Separate "hard to control" from "hard to survive".** A complex move set raises the entry price; offer complexity assists (aim assist, bigger parry window, toggles) as a separate axis from damage or enemy aggression, and never tie simplified controls to easier rules. (GMTK: "Who Gets to be Awesome in Games?"; GMTK: "Making Games Better for Players with Motor Disabilities")

12. **Baseline accessibility for a 3D action game:** in-game remapping for keyboard and controller, hold/toggle options, camera shake/bob/blur switches and an FOV slider, danger encoded in shape and motion as well as colour, subtitles and directional captions for any gameplay-relevant sound, enemy outline options, game speed option, pause anywhere. Build each one when the feature is near-final rather than retrofitting at the end. (GMTK: "How Accessible Were 2021's Games?"; GMTK: "Improving Games for Those with Cognitive Disabilities"; GMTK: "How to make a good platforming character")

13. **When a playtester says "too hard" or "too easy", find the cause.** Watch the playtest for barriers (controls, readability, camera) before touching numbers; write the problem, not the fix; then make big tuning swings (double or halve) rather than 5% nudges. (IGC: "Derek Yu - Spelunky"; IGC: "Answering Your Playtesting Questions"; GMTK: "How Game Designers Solved These 11 Problems")

---

## Where the sources disagree, or it depends

- **Visible options versus woven difficulty.** Celeste's Assist Mode argues for explicit, framed options; the Dark Souls video argues for difficulty woven into play (summons, builds, routes), because menu choices lack context. Both agree the intended experience must be clear. The answer depends on whether your audience needs explicit permission (assist) or will find help in the world. Many games do both. (GMTK: "What Makes Celeste's Assist Mode Special"; GMTK: "Should Dark Souls Have an Easy Mode?")

- **Dynamic difficulty: help or insult?** Resident Evil 4's hidden adjustment keeps players in flow; Schell's discussion reports players dislike auto-balance that eases after death and want to beat what killed them. The resolution in the sources is invisibility: DDA works only when the player can't detect or game it. (GMTK: "What Capcom Didn't Tell You About Resident Evil 4"; IGC: "Jesse Schell - The Art of Game Design")

- **Corpse runs: tension or anti-exploration?** The 100 Games video credits Dark Souls' dropped souls with making every step tense; the Silksong and Hollow Knight videos say corpse runs pull players back to one place and fight a "go elsewhere" structure. It depends on whether your difficulty escape hatch is "explore elsewhere". (GMTK: "The 100 Games That Taught Me Game Design"; GMTK: "The World Design of Hollow Knight: Silksong")

- **Friction: polish it away or keep it?** Valve and the IGC playtests push to remove obstacles; Far Cry 2, Derek Yu and the Zelda menu video defend friction that serves a feeling (though the Zelda menu's deliberate slowness didn't work on Mark). The test is whether the friction produces the intended feeling or is just a barrier. (GMTK: "Theme and Mechanics in Far Cry 2 and Far Cry 4"; IGC: "Derek Yu - Spelunky"; GMTK: "Can I fix Zelda's UI using Unity?")

- **Smooth versus spiky curves.** Mario's critical path is tuned "average" and smooth; Schell and Baxter-Webb want deliberate bumps, too-easy and too-hard moments. Most sources accept a sawtooth with lulls; the disagreement is how much wobble.

- **Constant pressure versus downtime.** Vampire Survivors keeps pressure on by design and is relaxing because inputs are few; the Mage Keepers critique says constant pressure exhausts. The difference is cognitive and physical load per minute, not pressure alone. (IGC: "Why is Vampire Survivors RELAXING?"; IGC: "An Indie to Rival HADES?")

- **When to add accessibility.** Mind Over Magnet says from day one of each feature; the platforming-character devlog says when the code is nearly final, since too early gets thrown away. Practical reading: plan for it from the start (neutral tintable art, input abstraction), implement options when a feature stabilises. (GMTK: "What it's like to release a game on Steam"; GMTK: "How to make a good platforming character")

- **Accessibility versus depth in traversal and control.** The climbing video warns against automating verbs away for accessibility; the accessibility surveys want simplified inputs. The resolution from "Who Gets to be Awesome" is to separate complexity options from the default design, so the deep version remains the default. (GMTK: "Climbing in Games"; GMTK: "Who Gets to be Awesome in Games?")

- **Pure roguelike versus roguelite.** Pure gives clear proof of skill and excludes weaker players; roguelite includes everyone and muddies wins. Neither is right; the sources recommend borrowing fixes from each (variety unlocks, bank-or-lose, zero-upgrade wins). (GMTK: "Roguelikes, Persistency, and Progression")

- **Lives.** Some sources treat them as outdated; the lives video shows they raise stakes when scoped per level or turned into an opt-in score. (GMTK: "Are Lives Outdated Game Design?")

- **Information: show or hide.** Into the Breach and Slay the Spire show intent and become planning games; horror, Thief and Balatro hide information for tension or suspense. Hiding only works if the information truly can't be worked out; otherwise players grind it out with spreadsheets. (GMTK: "The Power of Video Game HUDs"; GMTK: "Balatro's 'Cursed' Design Problem")

- **Listening to feedback.** Valve and the playtest guides say act on consistent problems; the DOOM Eternal video says critics skew toward complaints and designers must sometimes be brave. Both separate the problem (trust it) from the proposed fix (don't). (GMTK: "Should Designers Listen to Negative Feedback?"; GMTK: "Valve's 'Secret Weapon'")

- **Hard games and inclusion.** Sekiro and Souls are criticised for having no options; the Dark Souls video defends difficulty as the point. The sources' compromise: protect the vision, offer framed optional help, keep non-combat content reachable.

---

## Questions to ask of any design

1. What skill does this encounter test, and what feeling is the player here for? Can I say both in one sentence?
2. What is the laziest strategy that works right now (kite, dash-spam, hide, ignore pickups)? What in the game makes it fail?
3. When difficulty goes up, which skill is being tested more: reaction, prioritisation, spatial reading, resource judgment? Or only patience with bigger numbers?
4. When the player dies, can they say what killed them and what they'll do differently? Did they have the information before it happened?
5. Is any randomness applied after the player commits? Could it punish a correct decision with no recourse?
6. Is every threat telegraphed in proportion to its damage, in a danger language nothing else uses?
7. How long from death to control again? How long from "this run is doomed" to the run ending?
8. What does a death change or cost, and is that cost recoverable? Does it pull the player back over cleared ground?
9. Where does the curve rest? Where are the lulls, the easy openers, the cathartic power moments?
10. Can a stuck player go somewhere else, choose a different route, or spend a resource to get past this, without a menu?
11. What do experts get for playing well: harder content, score, cosmetics, or (warning) more power?
12. What is the novice's fun, the learner's discovery, and the master's hidden technique?
13. If there is a timer or pressure, does slowness end the run or make it harder and more interesting?
14. Do meta upgrades add variety or strength? Can the game be won with zero of them? Did the player get better, or did the game get easier?
15. Does presentation (art, music, tone, marketing) promise the same difficulty the mechanics deliver?
16. If there's an assist, does it state the intended experience, avoid judgment, stay granular, keep all content, and stay out of the way?
17. Are control complexity and challenge separate axes, so one can be eased without the other?
18. When a tester says "too hard", is it the intended challenge or a barrier: camera, controls, readability, unexplained rule?
19. Is any critical information carried only by colour or only by sound?
20. Can every action be remapped, every hold be toggled, every camera effect be turned off, and the game be paused anywhere?
21. Is text readable at TV distance, in mixed case, with contrast against moving gameplay?
22. Does the first minute make the player feel competent before it threatens them?

---

## Sources

- GMTK: Has Zelda Changed Forever? (https://youtu.be/MILJzR0x3IY)
- GMTK: The World Design of Hollow Knight: Silksong (https://youtu.be/l7xXW0EbK4g)
- GMTK: What's The Point Of Hard Games, Anyway? (https://youtu.be/Ip5pYl-MuYs)
- GMTK: Blue Prince: Can a random puzzle game actually work? (https://youtu.be/9K7zYN6_-2I)
- GMTK: Can I fix Zelda's UI using Unity? (https://youtu.be/e4vsgC41bYg)
- GMTK: What it's like to release a game on Steam (https://youtu.be/5ycSvC0ZM0k)
- GMTK: 10 Game Design Lessons from 10 Years of GMTK (https://youtu.be/Cm2_drGLGbc)
- GMTK: An excellent block-pushing puzzler on an open ocean (https://youtu.be/VD9TX9qGQOo)
- GMTK: The 100 Games That Taught Me Game Design (https://youtu.be/gWNXGfXOrro)
- GMTK: Balatro's 'Cursed' Design Problem (https://youtu.be/zk3S3o1qOHo)
- GMTK: Super Mario's Invisible Difficulty Settings (https://youtu.be/gkvyYTSKTQY)
- GMTK: How Jusant Makes Rock-Climbing More Immersive (https://youtu.be/GtYDhcVTNxo)
- GMTK: How to Make a Good 2D Camera (https://youtu.be/TdWFzpgnljs)
- GMTK: Valve's "Secret Weapon" (https://youtu.be/9Yomqk0C6kE)
- GMTK: Why Capcom is the King of Remakes (https://youtu.be/baV1fTQBDyo)
- GMTK: Don't make this assumption about your players (Developing 10) (https://youtu.be/2G84mU3WPaE)
- GMTK: How To Think Like A Game Designer (https://youtu.be/iIOIT3dCy5w)
- GMTK: How Neon White Lets You Speedrun Speedrunning (https://youtu.be/xi8ZT2h8z9k)
- GMTK: How Fortnite Exploits Your FOMO (https://youtu.be/V1kbBcm9XRI)
- GMTK: Why do God of War's Characters Keep Spoiling Puzzles? (https://youtu.be/cZgjRcYGkY8)
- GMTK: The World Design of Elden Ring (https://youtu.be/LvnlvB9n6ic)
- GMTK: How Game Designers Solved These 11 Problems (https://youtu.be/rJZyPdYIbZI)
- GMTK: Making Hitman 3's Best Level (https://youtu.be/lfJ-vGXX9ag)
- GMTK: How to make a good platforming character (Developing 6) (https://youtu.be/ep_9RtAbwog)
- GMTK: Wait, Didn't Arkane Already Make Deathloop? (https://youtu.be/UXQ6uBw2ycU)
- GMTK: How Accessible Were 2021's Games? (https://youtu.be/-IhQl1CBj9U)
- GMTK: Making Ori and The Will of the Wisps' Best Level (https://youtu.be/gIdHTL18kTU)
- GMTK: The Power of Video Game HUDs (https://youtu.be/4Bv45aPMGyI)
- GMTK: How to Turn Movement into a Game Mechanic (https://youtu.be/rlmVxrq-3Go)
- GMTK: How Accessible Were 2020's Biggest Games? (https://youtu.be/RWQcuBigOj0)
- GMTK: Who Gets to be Awesome in Games? (https://youtu.be/XSvclSkmdyY)
- GMTK: Are Lives Outdated Game Design? (https://youtu.be/c2CLO8CcBjg)
- GMTK: How do Stealth Games Deal with Detection? - School of Stealth Part 3 (https://youtu.be/uF6c8KJuuEk)
- GMTK: Should Designers Listen to Negative Feedback? (https://youtu.be/P05ONfLOqmY)
- GMTK: The 4 "P"s of DOOM's Amazing Combat (https://youtu.be/I9ZsFT_eqXY)
- GMTK: How Stealth Game Guards See and Hear - School of Stealth Part 1 (https://youtu.be/Ay-5g36oFfc)
- GMTK: How Level Design Can Tell a Story (https://youtu.be/RwlnCn2EB9o)
- GMTK: Shovel Knight's Signature Moves (https://youtu.be/8fjCKMIE1Pg)
- GMTK: The Two Types of Random in Game Design (https://youtu.be/dwI5b-wRLic)
- GMTK: How Accessible Were 2019's Biggest Games? (https://youtu.be/vi98rAn4uXE)
- GMTK: The World Design of Hollow Knight | Boss Keys (https://youtu.be/7ITtPPE-pXE)
- GMTK: What Pac-Man Brought to Game Design | Design Icons (https://youtu.be/S4RHbnBkyh0)
- GMTK: How Space Invaders Birthed Japanese Games (https://youtu.be/Jbn8IRmSq8M)
- GMTK: The Challenge of Cameras (https://youtu.be/bHdi5Ar8GXw)
- GMTK: The Tragedy of Halo 3: ODST (https://youtu.be/3jJT7mxSy1c)
- GMTK: How Games Get Balanced (https://youtu.be/WXQzdXPTb2A)
- GMTK: How Synergies Make Slay the Spire Fun (https://youtu.be/terD4Bk3L_8)
- GMTK: Improving Games for Those with Cognitive Disabilities | Designing for Disability (https://youtu.be/ObhvacfIOg0)
- GMTK: Roguelikes, Persistency, and Progression (https://youtu.be/G9FB5R4wVno)
- GMTK: Making Games Better for Players with Motor Disabilities | Designing for Disability (https://youtu.be/Ufe0i26DGiA)
- GMTK: Does Spidey's Web-Swinging 'Make You Feel Like Spider-Man'? (https://youtu.be/DKSpE2PGJjI)
- GMTK: Playing Past Your Mistakes (https://youtu.be/Go0BQugwGgM)
- GMTK: Making Games Better for Gamers with Colourblindness & Low Vision | Designing for Disability (https://youtu.be/xrqdU4cZaLw)
- GMTK: Making Games Better for the Deaf and Hard of Hearing | Designing for Disability (https://youtu.be/4NGe4dzlukc)
- GMTK: Are Score Systems Still Relevant? (https://youtu.be/K6y9PJipfpk)
- GMTK: The World Design of Dark Souls | Boss Keys (https://youtu.be/QhWdBhc3Wjc)
- GMTK: How to Keep Players Engaged (Without Being Evil) (https://youtu.be/hbzGO_Qonu0)
- GMTK: What Makes Celeste's Assist Mode Special (https://youtu.be/NInNVEHj_G4)
- GMTK: How Games Use Feedback Loops (https://youtu.be/H4kbJObhcHw)
- GMTK: The Legend of Zelda / Zelda II's dungeon design | Boss Keys (https://youtu.be/emtlJ5SXLM4)
- GMTK: How Cuphead's Bosses (Try to) Kill You (https://youtu.be/F8T6Ul4aHTI)
- GMTK: Three Other Approaches to Turn Timers | GMTK Extra (https://youtu.be/QAVf7rb0IwM)
- GMTK: How Game Designers Protect Players From Themselves (https://youtu.be/7L8vAGGitr8)
- GMTK: The Legend of Zelda: A Link Between Worlds' dungeon design | Boss Keys (https://youtu.be/E7sm-0nGV34)
- GMTK: What Makes Good AI? (https://youtu.be/9bbhJi0NBkk)
- GMTK: The Design of Dead Space - Part 1 (https://youtu.be/m5A0qttazXo)
- GMTK: Zelda: Phantom Hourglass and Spirit Tracks' dungeon design | Boss Keys (https://youtu.be/DJWRXVh6GIU)
- GMTK: Zelda: Breath of the Wild - An Open World Adventure (https://youtu.be/vmIgjAM0uh0)
- GMTK: The Secret of Mario's Jump (and other Versatile Verbs) (https://youtu.be/7daTGyVZ60I)
- GMTK: Shovel Knight and Nailing Nostalgia (https://youtu.be/rHhX5GtWNr8)
- GMTK: How Games Do Health (https://youtu.be/4AEKbBF3URE)
- GMTK: Zelda: Ocarina of Time's dungeon design | Boss Keys (https://youtu.be/6LO8Z1DkDqc)
- GMTK: Hitman, and the Art of Repetition (https://youtu.be/5N4U46QOyeA)
- GMTK: Should Dark Souls Have an Easy Mode? (https://youtu.be/K5tPJDZv_VE)
- GMTK: Depth, Mastery, and Vanquish (https://youtu.be/IG8LVpuzYls)
- GMTK: 5 Bits of Good Game Design from 2015 (https://youtu.be/c5EcpT3O0r8)
- GMTK: Climbing in Games (https://youtu.be/lQRr3pXxsGo)
- GMTK: Analysing Mario to Master Super Mario Maker (https://youtu.be/e0c5Le1vGp4)
- GMTK: Point and Click Puzzle Design (https://youtu.be/EDt6XXsRXag)
- GMTK: Is The Swindle the First Great Heist Game? (https://youtu.be/cUbyNJKsi7E)
- GMTK: What Capcom Didn't Tell You About Resident Evil 4 (https://youtu.be/zFv6KAdQ5SE)
- GMTK: Redesigning Death (https://youtu.be/6WyalnKQIpg)
- GMTK: Theme and Mechanics in Far Cry 2 and Far Cry 4 (https://youtu.be/Xm5myQWcJxc)
- IGC: How I'm Designing Accessible Progression in My Game (https://youtu.be/bTCUuNsXc1w)
- IGC: October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies (https://youtu.be/-DRkCe-6eYY)
- IGC: Oregon Trail, Keep Driving, 80 Days, Organ Trail (One More Run ep05) (https://youtu.be/2FbaFRi8s80)
- IGC: Voidigo (One More Run! ep03) (https://youtu.be/YHGZC0tX3Tg)
- IGC: Challenge & Difficulty in Game Design (https://youtu.be/FLCet4Z7zew)
- IGC: Omelet You Cook (One More Run! ep02) (https://youtu.be/QV_boT8Nb5I)
- IGC: Thanks for 40k Subs!!! [and here are this week's playtests] (https://youtu.be/UFb3GEsOPr0)
- IGC: Bad North (One More Run! ep01) (https://youtu.be/KtofceAFIVc)
- IGC: Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07) (https://youtu.be/RFSxLRBht14)
- IGC: The ULTIMATE Playtest Guide (https://youtu.be/zXNRJuc48Ek)
- IGC: Visual Communication: Why Game Art Matters (https://youtu.be/SV1BBtD3hY4)
- IGC: How (and Why) to Design for "Repetition With Variety" (https://youtu.be/Jqh7SVpMR1o)
- IGC: What is Fun? A Game Design Introduction (https://youtu.be/56ENqlUST9U)
- IGC: Jesse Schell - The Art of Game Design (Game Developers' Library ep03) (https://youtu.be/zDVepE43Umc)
- IGC: Level Design Approaches for Solo Devs (https://youtu.be/OLXn6YYAk7M)
- IGC: Raph Koster - A Theory of Fun (Game Developers' Library ep02) (https://youtu.be/28DZLHEH8AI)
- IGC: Darkest Dungeon's Interface Design Principles (https://youtu.be/onm8lIWBMEE)
- IGC: Derek Yu - Spelunky (Game Developers' Library ep01) (https://youtu.be/-8K0bPGM2yk)
- IGC: This Puzzle Platformer Has a Unique Approach to Difficulty [Octojump] (https://youtu.be/IcSD7w-fdJ8)
- IGC: Retro Boss Rush vs Game Design Doctor [Stream Highlights] (https://youtu.be/TbClC5MjM_o)
- IGC: I Think I Broke Hexagod? | First Impressions Stream Highlights (https://youtu.be/11dC1f_z1Mw)
- IGC: I Playtest Your Games [Feb 2025 Discord Stream Highlights] (https://youtu.be/UALynYdUw7w)
- IGC: Answering Your Playtesting Questions (https://youtu.be/1Ro-cnFHVC8)
- IGC: Twisted Tower Demo First Impressions (https://youtu.be/I6dzgDQbRSQ)
- IGC: Your Game Must Do These 2 Things (https://youtu.be/rTxKsBclbxk)
- IGC: Is "Roguelike Blackjack" a Cursed Design Concept? [RogueJack 21 Design Review] (https://youtu.be/ejkZmOQ5GKo)
- IGC: Cosmic Outpost is a bug-blasting base-builder (https://youtu.be/jeLIrVzEajY)
- IGC: What are "Game Loops"? Explained with Music! (https://youtu.be/4T2Ok650IGs)
- IGC: an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes (https://youtu.be/YeIqoY_N8lA)
- IGC: Horror Games Are Stupid (Because Maybe They Have To Be) (https://youtu.be/cIwYxq1-Yc0)
- IGC: Typography Basics Every Game Dev Should Know (https://youtu.be/QuNNdPrVMm0)
- IGC: How to Make the Best Bullet Heaven [2 Principles, 3 Examples] (https://youtu.be/QbYsg2hK_Wg)
- IGC: Why is Vampire Survivors RELAXING? Flow States and Gameplay Dynamics Explained. (https://youtu.be/x92QJ69ndMU)
- IGC: PhD Designer Reviews Your Games: Skeleton Special (https://youtu.be/DA5VnAEQULI)
- IGC: An Indie to Rival HADES? - pro game designer reacts (feat. Some Wizards) (https://youtu.be/GwF0SSbwqjI)
- IGC: actual Satan reacts to new city-builder. Is this Frostpunk in Hell? (https://youtu.be/g7kuSqGkTYE)
- IGC: Bullet Hell Level and UI Design, plus Difficult Symbolism in "Robo-Templar" (https://youtu.be/0YK7acjH52s)
- IGC: Can This Colour-Mixing "Zen" Game Relax Me? (Colibrium Playtest) (https://youtu.be/TgD9Eewst3U)

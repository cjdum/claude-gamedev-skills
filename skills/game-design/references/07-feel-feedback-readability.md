# Game feel, feedback, readability, UI and controls

## Summary: the core truths

1. **Feel is the product, not polish.** Test it first: strip out score, story, art, music and level design and ask whether pressing the buttons is still fun. In an action game, players judge the game on the hit, the jump and the dash within the first minute. No amount of content rescues a limp core. Build one weapon, one enemy and one room to the standard of the genre's best before making a second of anything.
2. **Feedback is communication, not decoration.** Shake, hit-stop, flashes, sound and animation are how the game tells the player what just happened and whether it was good. A feature is not finished until it has sound and an in-world visual response.
3. **Readability is designed in from the first prototype.** First decide what matters most at this moment (information hierarchy). Then make that thing win the eye with size, contrast, colour, motion and position (visual hierarchy). If everything looks important, nothing is.
4. **How much you show changes how people play.** Exact numbers turn a game into a spreadsheet, vague signals bring back feel, and previews let players act with confidence. Information hidden but attainable is the worst case: players dig it out by hand. Choose the level of information on purpose for each system.
5. **Forgive intent, and make failure fair.** Use coyote time, input buffers, generous hitboxes, telegraphs scaled to the danger, and returning control mid-move. After every hit the player takes, they should know what they did wrong in the last few seconds.
6. **Controls, camera and character (the 3 Cs) are one discipline.** Copy established control schemes unless the deviation is the fun. Set camera distance by what the player must see to decide. The camera serves play, not the art.
7. **Art and audio must tell the truth about mechanics.** A treasure that looks spiky is a hazard to the player's brain, and cute art promises an easy game. Two things that look the same must behave the same. A sound that descends reads as defeat even on a win.

---

## 1. The core interaction comes first

**Test the toy before the game.** Strip out points, story, graphics, music and level design. If interacting is still fun, you have a foundation. Mario 64's avatar was tuned in an empty room, and the levels exist to let the player use that move set. (GMTK: "Secrets of Game Feel and Juice"; GMTK: "Why Does Celeste Feel So Good to Play?") Schell's version is "make a toy first": something fun to poke at with no score or systems. Add goals later. (IGC: "Jesse Schell - The Art of Game Design (Game Developers' Library ep03)") Bloodthief's leftover sandbox level with infinite resources shows the right order of work: the toy box first, then the level design. (IGC: "Bloodthief: First Impressions")

**Nail hitting and being hit in grey-box before you build locations, story or inventory.** A gorgeous solo Souls-like demo had strong animation but combat with no impact. The host's verdict was that combat must feel really good before you commit to making locations. (IGC: "Indie Soulsborne "Fade: The First Chapter" - Game Design Deep-Dive") Power Champions built story, cinematics, AI voices and four characters before its combat felt good. The prescribed fix: one level, one character, no dialogue, matched against the best of the genre (Diablo, Hades, Dynasty Warriors) and tested on 10 to 20 people. (IGC: "Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review)")

**No one cares about the challenge if the moment-to-moment hit does not feel good.** Treat a game as a set of toys strung together by goals. The sword, picking up coins and opening a chest must each feel good on their own. Don't make ten weapons if the first is not fun. (IGC: "Your Game Must Do These 2 Things") Quality per feature falls as feature count rises: 30 weapons get less polish than 5, and the whole game feels worse. Build one tasty, toy-like interaction, such as Wispy Dreams' kick, and reuse it in many contexts. (IGC: "I Played 150 of Your Games; Common Problems (and Solutions!)"; IGC: "Critters Too Cute to Kick? ("Wispy Dreams" Critical Playtest)")

**The player character should feel like a toy.** Give it momentum, slight unruliness and expressive life (eyes that track, lights that blink). Learning to master an unruly character is part of the fun. (IGC: "Don't Judge a Game 'Til You See it Moving [Control Yourself!]") Judge games in motion, because static screenshots undersell feel. (same source)

**Polish early in action games, but don't use juice to hide a weak core.** In action games the feel is the product, so missing kill feedback is not excused by "it's a prototype". (IGC: "Thanks for 40k Subs!!! [and here are this week's playtests]") GMTK's prototyping advice runs the other way for most games: keep prototypes grey and plain, except for game feel in visceral games such as Fruit Ninja's splatter. Watch for 20 effects added as a band-aid over a core that is not fun. (GMTK: "What's the Point of Prototyping?") The two agree: juice amplifies a good verb and cannot replace one.

**Double down on what the game is about.** A shooting game gets kicking guns, fast fire and camera shake. A jumping game gets friction and a still camera so landings are readable. (GMTK: "Secrets of Game Feel and Juice")

**Pitfalls**
- *Content before core.* Many weapons, story, cinematics or a huge world before the first hit feels good. Fix: freeze content and build a one-room vertical slice to the genre leader's standard. (IGC: "Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review)"; IGC: "Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis]")
- *A beautiful game that does not feel good to pick up.* Art that is better than the sound and feel raises expectations the rest cannot meet. (IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More"; IGC: "PaperKlay Review (Stream Highlights w/ Game Design Chat)")
- *"If you can't make combat that feels good then take the combat out."* Half-built combat drags down a game whose real strength lies elsewhere. (IGC: "Horror Games Are Stupid (Because Maybe They Have To Be)")

---

## 2. Movement feel and control forgiveness

### Tuning numbers

**Tune acceleration, top speed and deceleration deliberately.** Too long feels heavy or icy, too short feels stiff. Celeste reaches full speed in about 6 frames, stops in about 3, has a modest top speed and no run button. Sonic has long acceleration, Mario icy deceleration and Mega Man 11 is stiff. (GMTK: "Why Does Celeste Feel So Good to Play?") Graph your run and jump curves, measure jump height in body heights and frames, and compare them to reference games. (same source)

**Use two gravities: floaty on the way up, snappy on the way down.** Responsive feel comes from fast acceleration, high top speed and a quick fall, not from realism. (GMTK: "How to make a good platforming character (Developing 6)") Add heavy air friction so players land where they intend, and a little hang time at the apex for aiming landings. (GMTK: "Why Does Celeste Feel So Good to Play?")

**Make jump height variable.** Releasing the button applies heavy gravity at once, so a tap gives a short hop and a hold a full leap. (GMTK: "How to make a good platforming character (Developing 6)")

**Hand-code movement rather than leaning on engine physics,** so you control every input precisely. (GMTK: "Why Does Celeste Feel So Good to Play?") Expose tuning values as live-editable variables so feel can be adjusted while the game runs. (GMTK: "The Unity Tutorial For Complete Beginners") Keep all balance and feel variables in one place (a spreadsheet or a single tuning resource) for fast tweak-and-replay. (IGC: "Jesse Schell - The Art of Game Design (Game Developers' Library ep03)")

**Exaggerate rather than copy real-world physics.** Stylised developers often have better movement instincts because they think of the game as an interactive cartoon, while realism-minded developers copy real jump heights. (IGC: "PaperKlay Review (Stream Highlights w/ Game Design Chat)") Retro or wonky visuals license exaggerated jumps. (IGC: "Time Cowboy is Everything I Love About Boomer Shooters")

### The forgiveness checklist

GMTK treats these as standard for any character controller. (GMTK: "How to make a good platforming character (Developing 6)"; GMTK: "Why Does Celeste Feel So Good to Play?"; GMTK: "How to Turn Movement into a Game Mechanic")

- **Coyote time.** Accept a jump for a few frames after the character leaves a ledge.
- **Input buffer.** Remember a jump (or attack or dash) pressed a few frames before it becomes legal, and fire it when it does. Never silently drop an input.
- **Corner correction.** Nudge the character around a corner it would otherwise clip during a dash or jump.
- **Capsule collider.** Round off edges so the character doesn't snag on platform lips or bonk its head.
- **Generous hazard hitboxes.** Make the hurtboxes of spikes and enemies smaller than their sprites. The game feels fair, not cheap. (GMTK: "The Unity Tutorial For Complete Beginners")
- **Late-timing grace and refunds.** Celeste refunds the dash in some states.
- **Rescue moves.** Tony Hawk's board realign, Ghostrunner's slow-mo dash, King of Cards' free shoulder bash.
- **Air control after knockback.** This prevents cheap death chains. (GMTK: "Shovel Knight and Nailing Nostalgia")
- **Forgiving dodge hitboxes,** so a cornered player can roll out. Don't let the character get stuck on geometry. (IGC: "Indie Soulsborne "Fade: The First Chapter" - Game Design Deep-Dive")
- **Small fudges in the player's favour.** Jusant's rope grows 5 m near a ledge to avoid near-miss frustration. (GMTK: "How Jusant Makes Rock-Climbing More Immersive")

The principle is **be precise but not perfect.** Casual players feel better and experts still get frame-perfect play. (GMTK: "Why Does Celeste Feel So Good to Play?"; GMTK: "How to Turn Movement into a Game Mechanic")

### Responsiveness

**Cut anticipation frames in a responsive game, and let animations interrupt each other instantly.** Looks matter less than the response the player feels. (GMTK: "How to make a good platforming character (Developing 6)") Sakurai snaps the wind-up pose in on the first frame after the press and speeds through transition frames. (GMTK: "How a Super Smash Bros. Fighter is Designed") In 2D action, show the result of the button rather than a realistic wind-up. A big white swish arc (Vampire Survivors) is immediate and also marks the hitbox. (IGC: "Scott McCloud - Understanding Comics, The Invisible Art (Game Developers' Library ep06)")

**Return control early in committed moves.** Celeste hands control back 0.15 s into a dash. (GMTK: "Why Does Celeste Feel So Good to Play?") Attacks that root the player in place with no momentum feel stiff, so allow movement or cancel windows. (IGC: "Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review)") A lack of cancels has to be a conscious feel choice, as in Dark Souls (see section 4).

**Make a hard-to-control move feel controllable with context.** Specter Knight's dash-slash works only near targets, shows a trajectory line and gives slow fall afterward. Its control loss matches Plague Knight's explosive burst, yet nobody calls it uncontrollable. Axes to compare moves on: control lost, duration, state clarity, recovery options, and whether complexity lives in the character or in the level. (GMTK: "Shovel Knight's Signature Moves")

**Make movement abilities compose in any order, and aim them at travel direction.** A boost should go where the player is travelling, not where the camera points. "Boost then jump works, jump then boost fails" is a bug in feel. (IGC: "Physics-Based Platforming, Level and Character Design in "SpHero"")

### Depth in movement

**Movement needs decisions, not just held-up on a stick.** Modern games automated climbing and traversal while combat got deeper. Give traversal combat's decisions: several moves, slow-safe versus fast-risky routes, and constraints such as stamina, grip and momentum. (GMTK: "Climbing in Games")

**GMTK's six building blocks of movement mechanics:**
- chaining moves
- using the environment
- timing windows
- momentum (the faster you go, the harder you are to control)
- analogue trajectories (Titanfall 2's steerable grapple versus Zelda's fixed hookshot)
- physics objects

Good movement has five traits: freedom, analogue input, flow, a test of skill, and satisfaction in performing it. (GMTK: "How to Turn Movement into a Game Mechanic")

**Decide whether the fantasy is given or earned.** Spider-Man's swinging hands the fantasy over almost free: generous air control, no fall damage, wall-running on collision. It satisfies but is shallow. Its combat makes you earn the look of the hero. Keep the core effortless and put the technical layer in optional content with medals, as Mario Odyssey does. (GMTK: "Does Spidey's Web-Swinging 'Make You Feel Like Spider-Man'?")

**Kinaesthetic design: make the hand motion echo the on-screen motion.** In Jusant the triggers grip the left and right hands, holding means gripping and releasing means letting go. In Shadow of the Colossus you clench to hang on. (GMTK: "How Jusant Makes Rock-Climbing More Immersive")

**Pitfalls**
- *Input eaten by a one-frame miss.* Add a buffer. (GMTK: "Why Does Celeste Feel So Good to Play?")
- *Pretty animation that delays response.* Cut the anticipation. (GMTK: "How to make a good platforming character (Developing 6)")
- *A powerful move that throws players into pits with no recovery.* (GMTK: "Shovel Knight's Signature Moves")
- *Sloppy early feel that everything else is built on.* Changing the player later forces changes to every level. (GMTK: "Why Does Celeste Feel So Good to Play?")
- *Moving platforms fighting a custom controller.* Add the platform's velocity to the player's. (GMTK: "How to make a good platforming character (Developing 6)")
- *A "dash that doesn't feel like a dash".* Three abilities that feel alike are a failure of differentiation. (IGC: "Thanks for 40k Subs!!! [and here are this week's playtests]")

---

## 3. Hit feedback and juice

### The juice checklist

From GMTK, IGC and the God of War axe breakdown (GMTK: "Secrets of Game Feel and Juice"; GMTK: "What Makes a Good Combat System?"; GMTK: "Forging God of War's Leviathan Axe"; IGC: "Indie Soulsborne "Fade: The First Chapter" - Game Design Deep-Dive"; IGC: "Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review)"):

- **Hit-stop (hit-pause).** A few frames of freeze on contact. GMTK's "crunch" recipe is a big wind-up, a very fast strike, a 3-frame hit-pause and a long recovery. Celeste uses a 4-frame freeze and a tiny shake on dash. Katana Zero stops on kills, Hollow Knight on taking damage. (GMTK: "How to Make a Good 2D Camera")
- **Screen shake,** in the direction of the action (Celeste's dash), with an option to turn it off.
- **Target reaction:** a white flash, knockback, a flinch, a vocal reaction, exaggerated slapstick reactions (God of War), a change of animation.
- **Player reaction:** recoil when firing, dust on landing, flinch and hurt sound when hit.
- **Layered sound:** the weapon's impact plus a separate sound for the target's reaction. Make it bassy and loud, randomise variants to avoid repetition, and raise the pitch through combos. (IGC: "Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th]")
- **Scale:** big bullets, big explosions, big blood.
- **Persistence:** bodies and marks stay. Let gore fade eventually, though, so enemies don't vanish into it (see section 5).
- **Rumble,** used as a channel but never the only one.
- **Motion lines, trails and particles** on state changes.

**God of War's axe impact and recall recipe.** On impact: hit-stop, the axe sticks in the body for a few frames and then the hand catches up, the enemy reacts in exaggerated fashion, plus grunts, rumble and shake. On recall: the axe wiggles before it returns, flies a curved path so you can see it coming, ramps its speed with distance and shunts the hand on the catch. There are three different vibrations and an attached spin sound. Balance weight against agency: the catch should feel casual, not like a struggle. (GMTK: "Forging God of War's Leviathan Axe")

**Material-aware feedback.** Use the same material system in combat as on props. If a barrel makes a more impactful noise than the enemy, the enemy hit is wrong. (IGC: "Indie Soulsborne "Fade: The First Chapter" - Game Design Deep-Dive") Twisted Tower works as a "set of toys": smashable crates, throwable items, and materials that each have their own hit effects. (IGC: "Twisted Tower Demo First Impressions")

### Rules for feedback

**A feature isn't complete until it has sound and some visual feedback in the world.** This also helps estimate a feature's true cost. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)") Schell's version: every feature needs at least two kinds of feedback, and juice must be scheduled, not left to the last week. (IGC: "Jesse Schell - The Art of Game Design (Game Developers' Library ep03)")

**Moments of success and failure both need feedback.** Enemies that just vanish when hit are not good enough in an action game. (IGC: "Thanks for 40k Subs!!! [and here are this week's playtests]") Enemies that merely flash, with no spin, reaction or impact, made players feel they had wasted money compared with Zelda-likes. (IGC: "Their Games "Failed" - What Did They LEARN? (Design Prof Reacts)")

**The player should know they were hit without looking at the health bar.** Eyes sit on the avatar, not the corner of the screen. (IGC: "Indie Soulsborne "Fade: The First Chapter" - Game Design Deep-Dive"; IGC: "Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review)")

**Put feedback in the fiction as well as the interface.** Health bars, damage numbers and target circles are fine, but every state change also needs sound, a flinch, a flash or an animation at the point of the hit. A game readable only through bars plays like a clicker and is unwatchable for streamers. **Diegetic check:** list every piece of combat information and ask whether it also appears in the world. (IGC: "PhD Designer Reviews Your Games: Skeleton Special") Show ability state through animation, VFX and character changes rather than only a corner HUD. This also makes the game readable for stream viewers. (IGC: "Physics-Based Platforming, Level and Character Design in "SpHero"")

**Kills should feel like bubble wrap.** Use sound and VFX on every kill, with many kills per minute. If popping weak enemies isn't satisfying, players never get attached. (IGC: "How to Make the Best Bullet Heaven [2 Principles, 3 Examples]")

**Give every projectile type its own hit sound.** Spiral bullets with no impact sound feel weightless. (IGC: "Deep Space Cache is a gorgeous bullet heaven incremental game. Let's talk about progression types.") Give feedback to repetitive actions especially: a digging sound that reads as an error is irritating every time, and continuous feedback feels better than tick-based. (IGC: "Alien Ecosystems, Emergent Gameplay, and Touching Balls [CleanFall Demo Highlights]") When the verb set is tiny, every interaction must be pleasurable in itself. (IGC: "Finding Trash and Grinding for Cash in Arcade Shop Simulator")

**Feedback that pulls versus pushes.** Flashy effects push out through the screen. Weighty physical interfaces pull the player in: a heavy lever, spilling resources, deep sounds, satisfying clinks. Sonar Mining Co won attention with a plain loop and excellent sound and UI. (IGC: "100 Games Without Words")

**Make an effect's trigger loud.** When a passive or card effect fires, show it. (IGC: "Is "Roguelike Blackjack" a Cursed Design Concept? [RogueJack 21 Design Review]") Give a payoff its theatre: Balatro's numbers tick up, each card steps forward and the multiplier catches fire. The presentation is part of the mechanic. (GMTK: "Balatro's 'Cursed' Design Problem")

**Deaths and wins deserve ceremony.** Roguelike deaths need a beat (a music change, greyscale, a pause, a motif) so death registers even if the restart is fast. (IGC: "a Roguelike Where You Mix Things and Die (Alchemists Alcove)") Both win and lose states should be big. Gambling research suggests players chase the catharsis of losing, so a bare "game interrupted" screen wastes it. (IGC: "Is "Roguelike Blackjack" a Cursed Design Concept? [RogueJack 21 Design Review]") Losing should have a visible, characterful moment, such as Hexagod's ghosts flying up. (IGC: "I Think I Broke Hexagod? | First Impressions Stream Highlights") Wait for a click before the next level so players can breathe, just as the death screen waits. (IGC: "an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes")

**Sound must signal the right outcome.** A descending "record slowdown" on a win reads as defeat. (IGC: "Is This The Best Single Player Autobattler Yet? [Become the Moon]") A flamethrower that sounds like an alarm misleads. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)") Attack animations should feel aggressive, not like visits. (IGC: "Is This The Best Single Player Autobattler Yet? [Become the Moon]")

**Pitfalls**
- *Juice that doesn't serve the core.* (GMTK: "Secrets of Game Feel and Juice")
- *A trailer that hides missing feedback.* A playable demo exposes it. Budget for a combat-audio specialist if you can. (IGC: "Indie Soulsborne "Fade: The First Chapter" - Game Design Deep-Dive")
- *Constant spectacle.* Not every attack needs a bespoke full animation, and constant spectacle becomes hard to savour. Keep a plain layer as contrast. (IGC: "Voidigo (One More Run! ep03)")
- *Barks unrestrained.* Quips on events add character but annoy if overused. (GMTK: "How I polished my indie magnet puzzle game (Developing 12)")

---

## 4. Attack anatomy and telegraphing

**Build every attack from key poses: anticipation (wind-up), contact (hit), recovery (follow-through).** The wind-up must clearly signal the attack to both attacker and victim. The hit pose must read during hitstop. The follow-through shows vulnerability. (GMTK: "How a Super Smash Bros. Fighter is Designed") Anticipation mostly sets an attack's speed and is its vulnerable window: 14 versus 36 frames in Transformers Devastation, nearly 2 s for a Dark Souls greatsword. Frame timing is itself a balance parameter, since a slow hammer conveys strength. (GMTK: "What Makes a Good Combat System?")

**Animation cancelling is a feel dial.** With no cancelling (Dark Souls) play is committed and deliberate. With free cancelling (Bayonetta) it is fluid, but enemies must then be more aggressive to compensate. (GMTK: "What Makes a Good Combat System?")

**Stickiness is a dial too.** Auto-snapping to enemies (Arkham) makes range irrelevant. Low stickiness (Bloodborne) makes positioning and range matter. (GMTK: "What Makes a Good Combat System?")

**Telegraph length scales with threat.** Telegraph with animation, sound or text, and give bigger attacks longer telegraphs. An untelegraphed screen-filling laser guarantees a first-time hit. That is acceptable only if the death teaches the cue and health is low. (GMTK: "How Cuphead's Bosses (Try to) Kill You") Enemies need readable silhouettes, distinct colours, exaggerated anticipation and sound or visual tells such as a glint. (GMTK: "What Makes a Good Combat System?")

**Predictable pattern, uncertain timing.** Keep patterns learnable ("always four mice, never three") but leave timing and position uncertain so reaction still matters. Balance memory, reaction and execution. A pure-memory boss tips the balance. (GMTK: "How Cuphead's Bosses (Try to) Kill You") The AI version: be predictable in action and unpredictable in consequence. Halo's grunts always flee when you sneak up, but where they flee to varies. (GMTK: "What Makes Good AI?")

**Defensive verbs must read the tell they claim to read.** If a parry works on proximity, the player reads distance rather than animation and the telegraph is wasted. Centre the parry on a clear wind-up. (IGC: "This Game Needs FloorChicken") Keep parries from dominating with a tighter window (Nioh), punishment for misses (Breath of the Wild), an ammo limit (Bloodborne), or a stun or slow-mo payoff instead of a kill (God of War, Witch Time). (GMTK: "What Makes a Good Combat System?")

**Hidden-in-plain-sight tells raise the skill ceiling without text.** In Bad North, units tiptoe back just before a landing boat stuns them, and pikemen raise spears at an approaching boat. (IGC: "Bad North (One More Run! ep01)")

**Communicate every AI state.** Use barks, posture, thought bubbles and last-known-position ghosts. A lazing guard reads as weak and a weapon-raised one as alert. (GMTK: "How Stealth Game Guards See and Hear - School of Stealth Part 1"; GMTK: "How do Stealth Games Deal with Detection? - School of Stealth Part 3"; GMTK: "What Makes Good AI?")

**Warn prominently when something is unfair.** If an enemy can spawn on the player, give a very loud warning, and never in a colour that blends into the level (red warning on a red level). (IGC: "an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes") Timed bombs should blink faster as they approach detonation. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**Make defensive states and vulnerability explicit.** An armour or stun bar that is grey on a grey background isn't understood. Use a high-visibility colour and a clear state change when the enemy is stunned, and show what to do about it. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)") Colour-code weak points: a coloured side is vulnerable, silver is shielded. (IGC: "Retro Boss Rush vs Game Design Doctor [Stream Highlights]") A boss that looks invulnerable leaves the player unsure what to shoot. (IGC: "Bullet Hell Level and UI Design, plus Difficult Symbolism in "Robo-Templar"") Telegraph how close victory is with a clear boss health bar, rather than letting the win arrive "randomly". (IGC: "Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review)")

**Avoid deaths the player didn't author.** Dying from touching a boss feels unsatisfying because the boss didn't do it to you. (IGC: "Retro Boss Rush vs Game Design Doctor [Stream Highlights]") Enemies that pass through rock when the player cannot feel unfair. (IGC: "Alien Ecosystems, Emergent Gameplay, and Touching Balls [CleanFall Demo Highlights]")

**Pitfalls**
- *Wind-ups that don't telegraph.* (GMTK: "How a Super Smash Bros. Fighter is Designed")
- *An enemy blob.* Enemies that pile on with no collision or avoidance can't be read. Give them separation and roles. (IGC: "Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review)")
- *Repeated scripted ambushes.* They teach players to check every corner and become a cheap trick. (IGC: "Indie Soulsborne "Fade: The First Chapter" - Game Design Deep-Dive"; IGC: "Twisted Tower Demo First Impressions")

---

## 5. Readability and visual hierarchy

### The method

**Step 1: rank information by urgency to play.** Hazards beat beautiful backgrounds. (IGC: "This Thing Makes ANY Game Look Better (and Be More Playable)")
**Step 2: translate that ranking into visual hierarchy** using these levers (IGC: "Visual Communication: Why Game Art Matters"; IGC: "This Thing Makes ANY Game Look Better (and Be More Playable)"):
- **Size.**
- **Contrast,** both against the background and *internal* contrast (the gap between an object's own light and dark shades). Important objects get more internal contrast. Floors are washed out and low-contrast. (IGC: "Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights")
- **Colour,** saturated for what matters and neutral for the rest.
- **Movement,** the cheapest attention-getter.
- **Position and proximity.**

**Step 3: test it.**
- **Squint or blur test.** Blur a screenshot and check you can still pick out the player, threats, pickups and the critical path. It goes back to the Crash Bandicoot era. (GMTK: "Why Nathan Drake Doesn't Need a Compass"; IGC: "This Thing Makes ANY Game Look Better (and Be More Playable)"; IGC: "Bullet Hell Level and UI Design, plus Difficult Symbolism in "Robo-Templar"")
- **Greyscale test.** Check that value contrast works without hue. (IGC: "Darkest Dungeon's Interface Design Principles")
- **Layer-tint test.** Cut floor, walls and characters onto separate layers and tint each differently to check legibility. (IGC: "Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights") For UI, screenshot the screen and recolour layers to see which information should pop. (IGC: "Deckbuilder Devs! Please Pay Attention")
- **TV across the room, and the muted test.** (GMTK: "Making Games Better for Gamers with Colourblindness & Low Vision | Designing for Disability"; GMTK: "Making Games Better for the Deaf and Hard of Hearing | Designing for Disability")
- **Conversation test.** Can people play while holding a conversation? It is a quick check for casual-facing action games. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**If you make everything look important, nothing is.** Push unimportant things back (dark, blurred, washed out, low internal contrast) and make important things pop. (IGC: "Darkest Dungeon's Interface Design Principles")

### Specific rules

**Reserve one visual language for danger, and never spend it elsewhere.** Every enemy attack in Voidigo uses the same bright pink glow or outline and a spiky shape. The player's weapons can then be as varied and colourful as you like and the screen stays readable at full saturation. A strict danger colour also frees the character palettes. (IGC: "Voidigo (One More Run! ep03)") Kiloton puts enemy projectiles in one colour and pulses them between yellow and white to raise them in the hierarchy. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)") Downwell uses red for dangerous and red-bottomed for stompable. (GMTK: "Downwell's Dual Purpose Design")

**Ration colour.** If everything on a card or panel is red or yellow, there is no neutral and the colour can't draw attention. Use neutral for borders and most elements, and reserve colour for the thing that matters or for a function, such as one colour per resource. (IGC: "Deckbuilder Devs! Please Pay Attention") Darkest Dungeon keeps the background art black and grey so characters and key items in colour stand out. (IGC: "Darkest Dungeon's Interface Design Principles") Give the key resource a unique saturated colour nobody else uses, and the player character a very bright colour for tracking. (IGC: "Visual Communication: Why Game Art Matters") Make player characters more saturated than the environment. (IGC: "This Thing Makes ANY Game Look Better (and Be More Playable)")

**Separate character from background by hue, not just value.** If the character is grey, tint the background green or blue. Start the game in a high-contrast pairing (Hades opens with red and black on green) so players learn what they can do. Later areas can be muddier once players are invested. (IGC: "Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights"; IGC: "Alien Ecosystems, Emergent Gameplay, and Touching Balls [CleanFall Demo Highlights]") Enemies wearing the player's theme colour lower the contrast of opposition. (IGC: "Bloodthief: First Impressions")

**Use an outline hierarchy.** Binding of Isaac gives thick black outlines and higher interior contrast to characters, projectiles, pickups, dangers and UI. Blockers get softer outlines and decoration gets none. (IGC: "This Thing Makes ANY Game Look Better (and Be More Playable)") Thick outlines go on solid or interactive things and light coloured lines on walk-through decoration. Otherwise players read decoration as solid. (IGC: "Alien Ecosystems, Emergent Gameplay, and Touching Balls [CleanFall Demo Highlights]"; IGC: "Critters Too Cute to Kick? ("Wispy Dreams" Critical Playtest)") Draw each layer by its job, not as it would look. (IGC: "an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes") Mark which layer is the play plane: fading fog on the background and harsh outlines on solids, as Hollow Knight does. (IGC: "We Need to Talk About Platformers [Stream Highlights]") Outlines on smoke make it look solid. (IGC: "I Playtest Your Games [Feb 2025 Discord Stream Highlights]")

**Two things that look the same must behave the same, and vice versa.** Crops you can drive through and walls you can't must not look alike. (IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More") Don't let appearance lie: a sword-shaped item that fired as a gun repeatedly frustrated melee builders. (IGC: "Voidigo (One More Run! ep03)") A spinning shiny object means pickup, so jump pads that look like pickups make players fear they are single-use. (IGC: "Physics-Based Platforming, Level and Character Design in "SpHero"") Don't use one name for enemies with different attacks. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)") Mini-boss-looking monsters should not be the fodder. (IGC: "Indie Soulsborne "Fade: The First Chapter" - Game Design Deep-Dive")

**Form follows function.** Appearance should communicate behaviour. Nintendo made charging enemies look like quarterbacks, and replaced turtles with spinies because players kept jumping on them. (GMTK: "Nintendo - Putting Play First") Enemy silhouette should predict behaviour (Isaac, Hades), so don't add spikes that muddy it. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)") Bad North's brute-archer looks like a brute but carries a huge bow, so the player learns its role within seconds of being shot. (IGC: "Bad North (One More Run! ep01)")

**Prototype art must tell the truth about mechanics.** A treasure that is red, spiky and flashing reads as dangerous and corrupts your playtest data. Make treasure, enemy and hazard shapes and colours distinguishable in the very first prototype. (IGC: "Visual Communication: Why Game Art Matters")

**Affordances: an object's look tells how it works.** A blocked door should look blocked (rubble, welded shut), not just be unresponsive. (IGC: "Visual Communication: Why Game Art Matters") Elden Ring's welded doors and Dishonored's plague clamps give a story reason for "can't open". (IGC: "Scott McCloud - Understanding Comics, The Invisible Art (Game Developers' Library ep06)")

**Realism makes interactivity harder to read.** That is why realistic games resort to yellow paint, detective vision and conspicuous waist-high cover. In a stylised game you control the visual language: shade non-interactive props flatter or more translucent and make interactive things more saturated. (IGC: "Scott McCloud - Understanding Comics, The Invisible Art (Game Developers' Library ep06)") Abstract geometric levels with distinct wall and floor lighting make distances easy to read, and photoreal remakes lose this. (IGC: "Bloodthief: First Impressions") Make platform edges contrast with their sides, so falls feel like the player's own mistake. (IGC: "Time Cowboy is Everything I Love About Boomer Shooters")

**Backgrounds must never compete with gameplay.** Use gradient overlays and low contrast, and offer a simple-background toggle. (GMTK: "How I polished my indie magnet puzzle game (Developing 12)") Thicker black outlines (4 px) made puzzle elements pop from a decorative background. (GMTK: "Three things that inspired me to finish my game (Developing 8)") Keep combat arenas clear and push scenery to the edges. Decorations that look interactable but aren't teach the player either to ignore things or to hunt for them. (IGC: "This Game Needs FloorChicken")

**Never let areas go pure black** unless darkness is the mechanic. Make walls and paths distinguishable and give the player light. (IGC: "This Game LOOKS cool. But What Is My Goal? [Undergoes Review]") If visibility is a resource, spending it must reliably pay off. (IGC: ""It Consumes": a Pitch-Black Arena Shooter")

**Clean visual clutter that blocks threats.** Let gore fade so enemies walking over a pile don't vanish. (IGC: "Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights") Projectiles that grow from small and fade out look better and obscure less. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)") Keep combat readable even under heavy psychedelic or VHS effects. (IGC: "First Impressions: OddCore [Indie Roguelike FPS]") Co-op and chaos multiply unreadability. (IGC: "Voidigo (One More Run! ep03)") Blur effects make a game feel sluggish. (IGC: "Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights")

**Two-for-one VFX.** Effects should look cool and carry information at the same time. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**Make states legible on the character.** Celeste's hair turns blue when the dash is available, and Downwell flashes on reload. When King Knight's two spin states look identical, mastery gets harder. (GMTK: "Shovel Knight's Signature Moves"; GMTK: "Why Does Celeste Feel So Good to Play?") Show unit state (tiredness, role) with clear indicators such as hats, not only subtle animation differences. (IGC: "2 of Your Spooky Nautical Games [Playtest Highlights]"; IGC: "I Think I Broke Hexagod? | First Impressions Stream Highlights")

**Keep a cast small and distinct.** Doom has about seven enemies, each with a distinct silhouette, colour and *sound*. Don't reuse sounds across species. (GMTK: "What We Can Learn From DOOM") Bad North has six types, each legible on sight. (IGC: "Bad North (One More Run! ep01)") Make enemies visibly differ in health and speed so the threat map can be read. (IGC: "How to Make the Best Bullet Heaven [2 Principles, 3 Examples]")

**Abstraction and closure.** Simple, abstract characters invite projection (a two-dot face reads as "me"). They also lower the weight of violence: Lemmings can die comically. Withhold detail the player's mind will supply, such as moving 60 coins one at a time. (IGC: "Scott McCloud - Understanding Comics, The Invisible Art (Game Developers' Library ep06)")

**Visual noise as a skill.** Some noise can be deliberate in action games, making focus part of the skill. (IGC: "This Racing Game is WHEELY Fun") This is a minority view and only works when the danger language stays strict.

**Pitfalls**
- *Grey-on-grey, purple-on-purple, brown-on-brown palettes.* (IGC: "Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights"; IGC: "Indie Soulsborne "Fade: The First Chapter" - Game Design Deep-Dive")
- *Asset packs with identical-looking units.* They are unreadable from above. Signifiers must suit gameplay roles. (IGC: "The Hidden Cost of Vibe-Coding Games [Stream Highlight]")
- *Large pixel art scaled up* is hard to read. Test fullscreen on a big screen. (IGC: "Thanks for 40k Subs!!! [and here are this week's playtests]")
- *Adding detail because resolution allows.* Keep art readable at small sizes. (GMTK: "I just changed my entire game (Developing 13)")

---

## 6. Information design: what to show, hide or blur

### Gauges and previews

**HUD elements are design tools of two kinds** (GMTK: "The Power of Video Game HUDs"):
- **Gauges** surface hidden state the player must plan around. When Slay the Spire showed no enemy intent, players played randomly. Adding intent icons made blocking, attacking and synergies possible.
- **Previews** show an action's result before it happens. Shovel Knight's Specter Knight dash-slash was understood only after a reticle showed where he would end up. Into the Breach previews every outcome.

**Precision changes behaviour.** Reigns showed exact stat effects, and players optimised numbers and ignored the story. Vague bars brought back emotional play. Choose exact numbers, a meter or a vague warning depending on what the player must do with the information. (GMTK: "The Power of Video Game HUDs") Fuzzy previews teach: Peggle's shot line stops at the first bounce, so players internalise ricochets, and extending the line is a power-up. Information can also be a difficulty lever: a racing line on easy, none on hard. (same source)

**The hidden / visible / hidden-but-attainable test.** For any hidden number, ask whether a determined player could compute it or look it up. If yes, treat it as visible and design for that. Hidden but attainable is the worst category: players use calculators, wikis and overlays, and the game becomes busywork. Balatro hides its score preview for drama, but the score is calculable. Isaac's unexplained items became wiki lookups, which its designer calls his biggest flaw. When players do tedious external work to play well, fix it: Balatro added a deck-peek because testers counted cards by hand. (GMTK: "Balatro's 'Cursed' Design Problem")

**Fuzzy versus transparent is a choice about the experience.** Ambiguity creates tension: in Alien: Isolation you must not know where the alien is looking. Full transparency (Mark of the Ninja's drawn view cones and sound rings) gives confidence and lets players feel like apex predators who build traps. (GMTK: "How Stealth Game Guards See and Hear - School of Stealth Part 1")

**Partial information before commitments makes choices interesting.** Bad North's map shows enemy types and rewards but not counts or which relic. (IGC: "Bad North (One More Run! ep01)") Hades shows the reward and hides the challenge. Slay the Spire shows the challenge and hides the reward. (IGC: "I Playtest Your Games [Feb 2025 Discord Stream Highlights]") Revealing too much future map turns progress into homework. (IGC: "The Evolution of Deckbuilder Games") A choice with no information is not a choice: a node labelled "Dastardly Den" the player has never seen gives nothing to decide on. (IGC: ""Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13]") Use icons on node maps, not three-letter codes. (IGC: "Into the Grid (Cyberpunk Deckbuilder) First Impressions | Stream Highlights")

**Agency is understanding the link between choice and consequence.** Choices without information feel unfair. Build a machine where choices and consequences are visibly linked. The only exception is deliberately withholding agency for emotional effect. (IGC: "actual Satan reacts to new city-builder. Is this Frostpunk in Hell?")

**A mechanic only exists if the player perceives it.** Rules the player can't see are just hidden code. (IGC: "Visual Communication: Why Game Art Matters") If a mechanic can't be made clear through the UI, it may not be a good mechanic. Into the Breach cut enemies and weapons that were too hard to display, and Hearthstone's seven-minion cap is what fits on screen. (GMTK: "The Power of Video Game HUDs") "Can't tell what's going on" is a design issue, not a bug. (IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More")

### Fairness through information

**After taking damage, the player should know what they did wrong in the last few seconds.** Fairness is perceived. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)") Make most deaths the player's fault, with danger visible well ahead. (IGC: "an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes") Bad North's deaths read as "my fault": spread too thin, a bad upgrade, a misplaced unit. That is why players returned. (IGC: "Bad North (One More Run! ep01)") Players accept failure that is their fault, but only once the game has given them the information first. (IGC: "Cosmic Outpost is a bug-blasting base-builder")

**Player-favouring simulation.** Bias perception toward what the player thinks an NPC should see or hear, not toward realism. Splinter Cell Blacklist halves the hearing of guards who are off-screen. A crouched player is raycast to the chest, not the head, so they can peek over cover. (GMTK: "How Stealth Game Guards See and Hear - School of Stealth Part 1") Secretly cheat in the player's favour: zero hit chance when popping out of cover, a cap on how many enemies shoot at once, and off-screen enemies less aggressive. (GMTK: "What Makes Good AI?"; GMTK: "The Challenge of Cameras")

**Fuzzy detection beats instant fail.** A filling awareness meter that grows faster when the player is close, lit or standing warns them and gives a chance to recover. (GMTK: "How Stealth Game Guards See and Hear - School of Stealth Part 1"; GMTK: "The Year Stealth Games Got Serious") This generalises to any threat that "notices" the player.

**Show limits and thresholds up front.** Hidden caps feel arbitrary: show "3/5 built" and why. (IGC: "Cosmic Outpost is a bug-blasting base-builder") Upgrades with hidden thresholds ("needs three stacks") need signposting. (IGC: "UnderBoard (Indies Under the Knife)") Show what an item will do before applying it. (IGC: "UnderBoard (Indies Under the Knife)") Show a unit's type before placement, not after. (IGC: "I Think I Broke Hexagod? | First Impressions Stream Highlights")

**Make upgrades and helpers visibly do their work.** Show which on-screen stat each purchase affects, and put the upgrade count near the thing upgraded. Passive helpers should be seen working so the player can count their investment. (IGC: "2 of Your Spooky Nautical Games [Playtest Highlights]") Hovering a stat should highlight what it changes. (IGC: "Dungeon Crawling, Auto-Battling, and Game Design Minimalism in "Inventory Quest"")

**When the game silently tracks player actions, voice the consequence heavily.** Dishonored playtesters thought the game was linear until consequences were stated outright ("this happened because you did X"). (GMTK: "The Power of Invisible Choices")

**Give constant feedback on closeness to the goal**, or success feels accidental. (IGC: "Can This Colour-Mixing "Zen" Game Relax Me? (Colibrium Playtest)") Link objective switches to their effect with a counter such as "1 of 2". (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)") Puzzle feedback can be musical, with layers added as parts activate. (GMTK: "Adaptive Soundtracks in Games")

**Pitfalls**
- *Gaming a visible system.* A visible dynamic-difficulty system invites deliberate failure, and visible help (Kong's skip, a mocking chicken hat) patronises. RE4 hides its difficulty adjustment so players get flow without gaming it. (GMTK: "What Capcom Didn't Tell You About Resident Evil 4")
- *"Hidden" information that the community will tabulate anyway.* (GMTK: "Balatro's 'Cursed' Design Problem")
- *UI as a band-aid for a mechanic too complex to read.* (GMTK: "The Power of Video Game HUDs")

---

## 7. HUD and UI

### Hierarchy and load

**Zach Gage's "three reads."** Rank on-screen information into three levels:
1. **First read:** the core game elements.
2. **Second read:** critical rules.
3. **Third read:** minor context.

Use scale, colour, weight, position and motion so the first read wins. Information can move between reads as the situation changes, as in Hearthstone. (GMTK: "The Power of Video Game HUDs")

**Seven or fewer distinct categories of information per screen.** This rests on the short-term memory limit, and a list counts as one item. Design each screen from scratch around what the player is doing now. Don't carry elements across screens for developer convenience: Darkest Dungeon shows no money in the dungeon. (IGC: "Darkest Dungeon's Interface Design Principles")

**Show UI only when relevant.** Show the boss bar only in the boss fight; Ghost of Tsushima shows health only when the sword is drawn. Cut UI that is repeated, extraneous or window dressing. Keep UI that offloads memory: an ammo counter beats counting shots in your head. (GMTK: "The Power of Video Game HUDs") A minimap the player never uses is padding. Prefer the numbers the player acts on, such as time left over time elapsed. (IGC: "Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review)") Don't show the same stat twice. (IGC: "Is "Roguelike Blackjack" a Cursed Design Concept? [RogueJack 21 Design Review]")

**Always show what the player needs for risky decisions.** Show player health at all times. (IGC: "a Roguelike Where You Mix Things and Die (Alchemists Alcove)") Urgent resources must be big. (IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More") A combo meter must be front of mind, not noticed only when it drops. (same source) Faint progress bars go unnoticed. (IGC: "Clean Twin (Indies Under the Knife)") Key meters in horror, such as an anxiety bar, must be easy to see or death comes from nowhere. (IGC: "Horror Games Are Stupid (Because Maybe They Have To Be)")

### Placement

**Corners are dead zones, and more so on big screens.** Put important timers, such as a parry cooldown, near the centre or on the character. Peripheral elements need strong change animations, like a flash or pop when a heart is lost. (IGC: "This Game Needs FloorChicken") Don't put widgets where the player aims and clicks. Push them to the edges but **flash the screen border when a resource hits zero** so peripheral vision catches it. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**Passive information at the top, active controls at the bottom near the play area.** Top-placed abilities drag the mouse across the field and trigger tooltips by accident. (IGC: ""Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13]"; IGC: "a Roguelike Where You Mix Things and Die (Alchemists Alcove)") Put item info next to the cursor, not in a far panel. (IGC: "a Roguelike Where You Mix Things and Die (Alchemists Alcove)"; IGC: "Dungeon Crawling, Auto-Battling, and Game Design Minimalism in "Inventory Quest"") Tooltips attach to the thing hovered. (IGC: "The Hidden Cost of Vibe-Coding Games [Stream Highlight]") Keep an even margin from the screen edges. (IGC: "Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th]")

**Group related UI by proximity and similarity.** Put an icon and its number in a row, and pair related stats (hearts and keys, coins and crystals). Players infer relationships from layout. Know why conventions exist, or you will break them without knowing. (IGC: "Visual Communication: Why Game Art Matters") Colour-code linked UI, such as the same purple for a currency and the cards it unlocks. (IGC: "I Think I Broke Hexagod? | First Impressions Stream Highlights")

### Motion in UI

**Count values up rather than jumping them,** so peripheral vision registers the change. Flash a health chunk before it drains. (IGC: "Visual Communication: Why Game Art Matters"; IGC: "This Thing Makes ANY Game Look Better (and Be More Playable)") Snapping a selection with no animation feels ugly. (GMTK: "Can I fix Zelda's UI using Unity?")

**Make critical alerts escalate.** Hitman went from a small label under the minimap, to flashing yellow, to a yellow flash plus a sound cue. (GMTK: "The Power of Video Game HUDs") Signal when a central ability comes off cooldown. Bad North players only started managing powers once a "ready" pop-up existed. (IGC: "Bad North (One More Run! ep01)") Make "out of resources" obvious, for example by flashing End Turn when energy is zero. (IGC: ""Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13]")

### Icons, text and type

**Icons over numbers and words for small countable things.** Zelda-style hearts read in peripheral vision in a split second, where pixel numbers don't. (IGC: "Bullet Hell Level and UI Design, plus Difficult Symbolism in "Robo-Templar"") Once an icon exists, use it everywhere instead of the word. This can cut 40 to 50 percent of on-screen text. (IGC: ""Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13]") Bake icons into text. (IGC: "I Think I Broke Hexagod? | First Impressions Stream Highlights") Use letters for two or three items at most, and symbols beyond that. (IGC: "Deep Space Cache is a gorgeous bullet heaven incremental game. Let's talk about progression types.") Icons should state their effect at a glance. (IGC: ""It Consumes": a Pitch-Black Arena Shooter")

**Under threat, warning text is two words at most.** Save longer text for safe moments. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**Typography rules** (IGC: "Typography Basics Every Game Dev Should Know"):
- Use two fonts with clear roles: decorative for titles, plain sans-serif for anything read for play. Diablo pairs a gothic logo with plain item text.
- Add a new style only for a logical reason, and keep its meaning fixed. If italics mean flavour, they always mean flavour. Bold is for keywords and a special style for damage numbers.
- No full sentences in all caps. Caps are fine for headings of up to about five words.
- Keep contrast high, and put an outline, shadow or translucent panel behind text over moving play.
- Avoid big jumps in size among text players must read.
- Fonts carry era and genre meaning (stencil, blackletter, Art Deco). Use them to place the setting.

**Separate rules text from flavour text.** Vague flavour mixed with rules makes players distrust all text. Magic uses italics for flavour. (IGC: ""Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13]") Keep functional text plain and clearly different from character voice. (IGC: "Story in Games: Characters & Dialogue")

**Never reuse a word that has a mechanical meaning.** In a game about light, "light" and "heavy" spells confuse. (IGC: ""It Consumes": a Pitch-Black Arena Shooter") Name things consistently ("tower" versus "turret"). (IGC: "Cosmic Outpost is a bug-blasting base-builder") Don't let one object mean two things. (IGC: "actual Satan reacts to new city-builder. Is this Frostpunk in Hell?") Avoid negative-sounding labels: "Recall" felt like a penalty where "Upgrade" would not. (IGC: "Deep Space Cache is a gorgeous bullet heaven incremental game. Let's talk about progression types.")

**Tooltips where confusion happens, and a persistent rules reference.** Keywords need hover definitions, as in Hearthstone. Players returning after 100 days won't replay a tutorial. (IGC: "Deckbuilder Devs! Please Pay Attention"; IGC: ""Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13]") A compendium that can be opened mid-run and pauses the action helps. (IGC: "Omelet You Cook (One More Run! ep02)")

**Basic quality bar.** Every button needs at least an up and a down state, and icons must be legible. (IGC: "3 Projects for Beginners: Game Design and Art Fundamentals") Follow conventions unless the change adds fun: End Turn sits on the right, and "level I/II" implies more levels exist. (IGC: ""Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13]") Keep one prompt style and one typography throughout. (IGC: "Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th]") Two prompts at once, or a prompt hidden behind the character, are the last nitpicks worth fixing. (IGC: "PaperKlay Review (Stream Highlights w/ Game Design Chat)") UI must look like the game's genre, not a web app: a flat, gradient-bordered, evenly spread interface reads as a stock-trading site. (IGC: "The Hidden Cost of Vibe-Coding Games [Stream Highlight]")

**Give landmark upgrades a visual identity.** If every skill-tree node looks the same, players can't tell boring passives from new weapon types and feel no pull toward a goal. Use bigger pictorial icons and varied colour even at a cost to minimalism. (IGC: "Deep Space Cache is a gorgeous bullet heaven incremental game. Let's talk about progression types.")

### Menus and input

**Match menu shape to the input device.** Grids are digital and suit a d-pad. Radial menus suit sticks because you point, but they hold only about 8 items, so use them as a favourites ring or chain several rings. Long lists need scroll acceleration and a position indicator. Grouping variants under one icon cut Zelda's 100+ item list to 55. (GMTK: "Can I fix Zelda's UI using Unity?") Doom's weapon wheel slows time without stopping it. (GMTK: "Finding the Fun in FPS Campaigns")

**Diegetic UI can change gameplay.** Dead Space puts health on the suit and ammo on the gun. Alien: Isolation's tracker is a held tool, so you choose between information and a weapon. Express state through the world when you can: car damage in Wreckfest, Mario's size. (GMTK: "The Power of Video Game HUDs") Bad North shows squad health as the number of soldiers and building damage as burning. (IGC: "Bad North (One More Run! ep01)") Metro Exodus puts the map on a binder and crafting in a backpack, so crafting in real time leaves you vulnerable. Don't push physicality into tedium, though. (GMTK: "Why Metro Exodus is so Immersive")

**Design UI alongside mechanics, not at the end.** The Last of Us started its HUD eight months before ship. (GMTK: "The Power of Video Game HUDs") Mock up a rearranged layout from screen-grabbed pieces to test it cheaply. (IGC: "a Roguelike Where You Mix Things and Die (Alchemists Alcove)") Compare against reference games before locking a layout. (IGC: "This Game Needs FloorChicken")

**Pitfalls**
- *Everything on screen shouting equally.* (GMTK: "The Power of Video Game HUDs")
- *Grey UI over a grey background.* A blue water meter on a blue sea. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)"; IGC: "a Beautiful Game About Firefighting Planes [The Wildfires]")
- *Removing the HUD for cinematic looks at the cost of readability.* (GMTK: "The Power of Video Game HUDs")
- *Forced inefficiency to encourage variety.* Zelda's deliberately slow echo menu pushed Mark to stick to a few favourites. (GMTK: "Can I fix Zelda's UI using Unity?")

---

## 8. Camera

**The camera should fit the gameplay, not the other way round.** When aesthetics and play conflict, play wins. Good cameras are invisible. (GMTK: "The Challenge of Cameras")

**Camera distance changes behaviour.** A zoomed-out camera felt predatory. A close one made players cautious and back away for fear of unseen hits. Choose distance by activity: wide for crowds and wide attacks, tighter for aiming, close for deliberate one-on-one fights. (GMTK: "The Challenge of Cameras") Too close forces reactive "ghost train" play. Zooming out to half character size restores navigation and planning. (IGC: "Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th]") Developers zoom in to show off art. Ask how much the player must see to decide. (IGC: "How to Make the Best Bullet Heaven [2 Principles, 3 Examples]") If one arrow carries all navigation, the camera is too tight. Try widening it 100 percent and retest. (IGC: "This Racing Game is WHEELY Fun") Keep the camera far enough back to see where you're going. (IGC: "Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis]")

**If you keep a close camera in a crowd fight, compensate.** Use off-screen enemy indicators, a companion calling out threats, reduced aggression for off-screen enemies, magnetic snap to enemies to fix depth judgement, height caps on juggled enemies, and lock-on. (GMTK: "The Challenge of Cameras")

**Prefer a dynamic camera.** Tight in exploration, pull back in fights, widen when sneaking, auto-frame the current enemy. (GMTK: "The Challenge of Cameras") Pull back as the player gets hurt. A camera centred on the head sees less downward than upward and makes direction matter unfairly. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**Show more of what's ahead.** Offset in the facing direction (glide when it flips), bias with speed, or lead with aim. Damp the camera or give it a dead zone. Ignore small vertical moves until landing. Frame key objects. (GMTK: "How to Make a Good 2D Camera") When the camera must follow, bias it toward facing. (IGC: "Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights") A mostly static, zoomed-out camera makes precision easier because only the character moves. (GMTK: "Why Does Celeste Feel So Good to Play?")

**Top-down action:** keep the camera facing one direction and give the character strafing. Tank controls feel awkward and undermine a cool protagonist. (IGC: "Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis]") Let the player stop and aim in arena fights. (IGC: "Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th]")

**Handle occlusion.** The camera hides what is between it and the player, so allow zoom-out or see-through. (IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More") Don't let a zoom tempt the player into spectating while threats build elsewhere. (IGC: "Bad North (One More Run! ep01)")

**Pick one camera logic.** Unpredictable angle jumps wreck navigation. Use either a fixed follow camera or authored fixed angles per room. (IGC: "Horror Games Are Stupid (Because Maybe They Have To Be)") Forced camera takeovers in first person feel jarring. (IGC: "Twisted Tower Demo First Impressions")

**Pitfalls:** a pinned, jittery camera; constant vertical lurching; nauseating shake or swinging (offer toggles). (GMTK: "How to Make a Good 2D Camera"; GMTK: "The Challenge of Cameras")

---

## 9. Controls

**The 3 Cs (camera, character, controls) are a full discipline.** Test them before anything else. (IGC: "Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis]")

**Copy established control schemes.** Controls live in muscle memory, so experiment only when the experiment is the fun (Katamari, Octodad). One good scheme beats three mediocre options. (IGC: "Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis]") Study the genre's mappings (aim the bow in the air, dash on circle). An unjustified deviation speaks a different language from the one players have learned. (IGC: "Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights"; IGC: "Horror Games Are Stupid (Because Maybe They Have To Be)")

**Design to the controller's strengths.** Sticks move characters well and point badly. Abstract buttons mean each new interaction needs teaching, so keep a few deep, repeatable verbs. (GMTK: "Controllers Control Everything") Design for gamepad early. Assigning actions to buttons beats cycling modes. (IGC: "a Beautiful Game About Firefighting Planes [The Wildfires]") Half-mapped controller support makes a game unplayable. (IGC: ""It Consumes": a Pitch-Black Arena Shooter")

**Versatile verbs: more outcomes from fewer buttons.** For each button, ask what press, hold, release, double-press, press-after-another-verb and press-while-moving each do. (GMTK: "The Secret of Mario's Jump (and other Versatile Verbs)")
- *Hold* must be a real choice, not a pure upgrade: a charge shot is small now or big later at risk, and a cooked grenade trades risk against timing.
- *Release* can be a decision. Luftrausers heals only when you stop firing.
- A *second press in a window* adds bite (Gears of War's active reload).
- *Combining two verbs* in a window makes a natural new move.

Tap to quick-throw, hold to aim, release to throw: one button replaces a complex scheme. (GMTK: "How to make a good platforming character (Developing 6)") A charged heavy attack gives a constant light-versus-heavy risk decision, since a missed charge costs more. (IGC: "Twisted Tower Demo First Impressions")

**Don't overload one input.** Star Fox Zero's overloaded stick caused accidental somersaults and bombs. Independent steering and aiming across two screens was too much. Needing an hour and a training mode to understand controls is a warning sign. Never break a feedback element on purpose, as its inaccurate reticle did. (GMTK: "A Deep Dive into Star Fox Zero's Controls")

**Combine control schemes carefully.** A mouse that turns the head fights with clicking cards. Detach the camera when UI is up, or use a dead zone. (IGC: "Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th]") Auto-fire versus manual aim needs a strong reason: turning toward targets to shoot and then away to dodge irritates. (IGC: "Thanks for 40k Subs!!! [and here are this week's playtests]")

**Bind what the player can see.** Keys not shown on screen are indistinguishable from bugs. (IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More") When you need an input prompt, pair the key with an image of the action. (IGC: "Make a SELF-EXPLANATORY Game [CollabJam26 Announcement]")

**Perfect responsiveness can leave nothing to master.** A little idiosyncrasy (drift, a harder 180-degree turn than a 90) gives players something to learn. (IGC: "This Racing Game is WHEELY Fun") Deliberate jank should be exaggerated so it reads as intended slapstick. (IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More") See the tensions section.

**Count the verbs in the player's head, not just on the controller.** Perceiving, judging, choosing where to stand and what to risk are actions. Compelling games often have few buttons and many mental actions. (IGC: "an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes")

**Accessibility checklist for controls** (GMTK: "Making Games Better for Players with Motor Disabilities | Designing for Disability"; GMTK: "How Accessible Were 2020's Biggest Games?"; GMTK: "How Accessible Were 2021's Games?"):
- Full in-game remapping, because system-level remaps can't vary by mode.
- Toggle instead of hold.
- No forced mashing or QTEs.
- Sensitivity, curve and dead-zone sliders.
- Aim assist.
- Pause everywhere.
- Rumble adjustable and never the only channel.
- Don't tie simplified inputs to easier rules.

Add accessibility when the controller code is nearly final. Too early and it gets thrown away, too late and it's a nightmare to retrofit. Make art neutral and tint it in code so colours can be user-configured. (GMTK: "How to make a good platforming character (Developing 6)")

---

## 10. Teaching through feedback (onboarding as readability)

**Self-explanatory first.** VFX, feedback, sound and animation are how a game teaches itself. If it can't teach without words, check what the visuals are saying. (IGC: "Make a SELF-EXPLANATORY Game [CollabJam26 Announcement]") A no-text jam showed that even a glowing skull button needed to glow, float and shake before players saw it. Playtest, tweak and retest in short cycles. (IGC: "100 Games Without Words")

**Show, then let them do it safely, then ramp.** In Half-Life 2 a zombie is cut by a saw blade, the gravity gun can pull the blade out, and then a zombie walks in. Introduce each enemy in a safe context, behind a fence or glass, and demonstrate its threat (the barnacle eats something) before the player faces it. (GMTK: "Half-Life 2's Invisible Tutorial") Teach a mechanic in a safe, readable way before combining it. The first falling statue in Tropical Freeze squishes an enemy to show what it does. (GMTK: "Donkey Kong Country: Tropical Freeze - Mario's Level Design, Evolved")

**Tutorialising is not onboarding.** Telling isn't enough. Structure play so the mechanic is needed repeatedly. Time Cowboy's punch-to-heal was forgotten because respawns removed any reason to use it. (IGC: "Time Cowboy is Everything I Love About Boomer Shooters") Teach each thing when it becomes relevant. Don't explain what the screen already shows. (IGC: ""Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13]") Don't make players read in an action game. Give one weird concept at a time and a minute to play with each. (IGC: ""It Consumes": a Pitch-Black Arena Shooter") Test the tutorial as an impatient player who skips text. (IGC: "actual Satan reacts to new city-builder. Is this Frostpunk in Hell?")

**Let them win early.** Keep difficulty low for at least the first 30 seconds. (IGC: "Thanks for 40k Subs!!! [and here are this week's playtests]") Bias the first 5 to 10 minutes of an action demo toward wins. A first boss that kills in three hits teaches nothing. (IGC: "Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th]") Give an easy win in the first 2 to 3 minutes. (IGC: "an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes") Tutorial enemies should die in one or two hits. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)") Give new players an easy early run. (IGC: "PhD Designer Reviews Your Games: Skeleton Special") Bullet-heaven players must enjoy popping weak enemies before danger rises, or they never come to value staying alive. (IGC: "How to Make the Best Bullet Heaven [2 Principles, 3 Examples]")

**Keep the mental model consistent.** Players build a model of the rules. Changing a rule arbitrarily (a platform blocks the magnet, then later doesn't) breaks trust. (GMTK: "What did people think of my game demo? (Developing 5)") Defensive tools must clear things by a visible rule: a bomb that wipes pink hazards but not orange ones confuses. (IGC: "Bullet Hell Level and UI Design, plus Difficult Symbolism in "Robo-Templar"") Simulations built on a sense must behave the way that sense expects, such as paint-like colour mixing. (IGC: "Can This Colour-Mixing "Zen" Game Relax Me? (Colibrium Playtest)")

**Watch, don't ask.** Players "think with their hands" and can say something is clunky but not why. Run silent observation playtests. (IGC: "PhD Designer Reviews Your Games: Skeleton Special"; IGC: "Physics-Based Platforming, Level and Character Design in "SpHero"")

---

## 11. Audio in service of play

**Sound is a primary feedback channel in combat.** Use layered impact and reaction sounds, distinct sounds per enemy species and per projectile, and a crunchy shotgun. Missing sound on key actions makes a polished-looking game feel cheap. (GMTK: "What We Can Learn From DOOM"; IGC: "Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th]"; IGC: "First Impressions: OddCore [Indie Roguelike FPS]"; IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More"; IGC: "This Game Needs FloorChicken")

**Use music as a state indicator and a beacon.** In Breath of the Wild, music shifts when enemies spot you, a Guardian targets you or a blood moon rises. Places of interest are audible from a distance. (GMTK: "The Music of Breath of the Wild | GMTK Extra") Space Invaders' tempo rises as the threat rises. (GMTK: "How Space Invaders Birthed Japanese Games")

**Adaptive techniques beyond the calm-to-combat crossfade** (GMTK: "Adaptive Soundtracks in Games"):
- vertical layers added with progress or success
- instrument swaps by location
- tempo tied to player speed
- trip-wire crossfades along a course
- a low-pass filter while a state such as a shield is active
- notes played as items are collected

One idea offered: each enemy is an instrument that drops out as you kill it. Music that layers as you succeed makes the first action feel good immediately. (IGC: "100 Games Without Words")

**Match music to what the player is doing.** High-adrenaline synth hurts a slow thinking game. (IGC: ""Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13]") Thinking games want tension that never resolves, like game-show music. (IGC: "Into the Grid (Cyberpunk Deckbuilder) First Impressions | Stream Highlights") Puzzle music should sit in the background, because harsh drums overload players who are still learning. (GMTK: "Was Steam Next Fest worth it? (Developing 14)") Withhold big themes, and let silence make later melodies hit. (GMTK: "The Music of Breath of the Wild | GMTK Extra")

**Use the sound players imagine, not the real one.** (IGC: "Surprised Him With a Theme-Song He Didn't Ask For [Castle Croak Rap]") A soft thud on tile placement fits "building a planet" better than a click. (IGC: "I Playtest Your Games [Feb 2025 Discord Stream Highlights]")

**Lock the sound identity early.** The jam prototype of I'm Gonna Let You Cook already had its 60s game-show jazz and score sounds, and they set the direction to launch. (IGC: "Omelet You Cook (One More Run! ep02)")

**Never carry critical information by sound alone.** Pair audio cues with visuals and caption sounds with their direction. Test the game muted. (GMTK: "Making Games Better for the Deaf and Hard of Hearing | Designing for Disability"; GMTK: "How Accessible Were 2019's Biggest Games?")

**Workflow:** record a short capture of the animation and score sound against it in an editor, rather than iterating inside the engine. (GMTK: "How I polished my indie magnet puzzle game (Developing 12)")

---

## 12. Art direction in service of play

**Art is communication first.** Judge art by legibility: what must be visible and clear at any moment? Colour-code gameplay objects, and back colour with texture or pattern. (IGC: "The Art Isn't Good, But the Game Looks Good - How? [Stream Highlight]") Develop internal rules (line weights, outlines, pixel size) and obey them. Consistency, not drawing skill, is why Binding of Isaac looks good. (same source; IGC: "PhD Designer Reviews Your Games: Skeleton Special") Cheap unifiers: posterise, distance darkening, and simple coloured lights that tint nearby tiles. (IGC: "The Art Isn't Good, But the Game Looks Good - How? [Stream Highlight]")

**The aesthetic signals difficulty and audience.** Cute art, soft music and rounded fonts read as relaxed, so a hard, thinky design clashes with them. (IGC: "I Think I Broke Hexagod? | First Impressions Stream Highlights") A polished, pretty look tells players not to expect a rage game. (IGC: "Thanks for 40k Subs!!! [and here are this week's playtests]") A nostalgic Spyro or Zelda look signals "simple, for kids". (IGC: "Their Games "Failed" - What Did They LEARN? (Design Prof Reacts)")

**Realism raises expectations for everything else.** A stylised look forgives missing animations and a realistic one does not. (IGC: "Horror Games Are Stupid (Because Maybe They Have To Be)") Realistic 3D close-ups make jump-through platforms look like clipping. (IGC: "Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights") Animations from a pack built for another genre feel off: a single-character action game needs snappy anticipation. (same source)

**Tone must match the action you ask for.** Heavy gore with goofy enemies doesn't gel. (IGC: "Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th]") Highly realistic victims make killing feel gross. (IGC: "Scott McCloud - Understanding Comics, The Invisible Art (Game Developers' Library ep06)") Cute enemies beaten until they shrink "asleep" can read as bullying, so the contrast between evil and cured states must be big. (IGC: "Critters Too Cute to Kick? ("Wispy Dreams" Critical Playtest)") Write down the design pillar and judge every choice against it. Anything that makes the player feel less capable, such as a sluggish wind-up or a floaty jump, damages a "feel like a fast, dangerous ninja" pillar. (IGC: "Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights")

**One coherent style.** Mixed pixel art, low-poly 3D and hand-drawn items look bad. (IGC: "For Evelyn II: Shards of Creation (Indies Under the Knife)") 2D illustrations in a 3D game need shared line weight and shading logic. (IGC: "Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis]") Unify a cast's saturation, proportions and detail level. (GMTK: "How a Super Smash Bros. Fighter is Designed") Keep icons at the same level of visual complexity. (IGC: "Can This Colour-Mixing "Zen" Game Relax Me? (Colibrium Playtest)") Particles should step at the same frame rate as the rest of a stylised animation. (IGC: "Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights")

**Make the art's material identity do gameplay work.** PaperKlay's paper trees fold into platforms, and its spin unscrews things. (IGC: "PaperKlay Review (Stream Highlights w/ Game Design Chat)")

**Give areas distinct visual and audio identity.** Five dungeons with the same murky textures and understated music felt interchangeable. (GMTK: "The Legend of Zelda: Breath of the Wild's dungeon design | Boss Keys")

**Polish multiplicatively.** Additive polish is unique art in one place. Multiplicative polish, such as eyes that follow the character, improves every level. Solo developers should prefer the multiplicative kind. (GMTK: "How I polished my indie magnet puzzle game (Developing 12)") A "beautiful corner" (one room at final art) tests the look while the rest stays grey-box. (IGC: "Level Design Approaches for Solo Devs")

**Colour as progression.** Starting nearly monochrome and adding colour as new threat types appear makes each new colour feel rewarding. (IGC: "Deep Space Cache is a gorgeous bullet heaven incremental game. Let's talk about progression types.")

---

## 13. Accessibility as readability

Most accessibility fixes help everyone. A compact checklist (GMTK: "Making Games Better for Gamers with Colourblindness & Low Vision | Designing for Disability"; GMTK: "How Accessible Were 2019's Biggest Games?"; GMTK: "How Accessible Were 2020's Biggest Games?"; GMTK: "How Accessible Were 2021's Games?"; GMTK: "Improving Games for Those with Cognitive Disabilities | Designing for Disability"):

- **Don't rely on colour alone.** About 1 in 12 men are colourblind. Double-code with shape, symbol, pattern or position. Use blue and orange rather than red and green. Offer palette choice with a live preview instead of full-screen filters. Let players recolour key elements such as outlines and lasers. Test with simulation filters. (Also IGC: "I Playtest Your Games [Feb 2025 Discord Stream Highlights]")
- **Text size** is the commonest failure: roughly 28 px minimum on a console (46 for subtitles), with UI scaling. Check the layout still fits with everything scaled up.
- **Visual clarity options:** outlines on enemies and pickups in a chosen colour, background desaturation or dimming, bigger indicators.
- **Motion and flashing:** toggles for shake, head-bob, motion blur and flashes, plus an FOV slider.
- **Audio:** visual equivalents for every gameplay sound cue, directional captions, and separate volume sliders.
- **Difficulty:** granular per-system sliders. Assist options should be framed as help, not as the intended mode (Celeste). (GMTK: "What Makes Celeste's Assist Mode Special")

---

## Applying this to an action roguelite

These follow from the sources, applied to a 3D action roguelite with melee and ranged attacks, built and art-directed largely by agents.

1. **Build the one-room feel slice before anything else, and hold it to the genre leader's bar.** For this genre that means Hades, Isaac and Gungeon-class combat. IGC says a game competing with Hades needs best-in-class combat. Content, items and biomes are worthless until hitting, being hit, dashing and shooting each pass the strip-it-down test. A 3D roguelite's equivalent of Celeste's frame budget is a written spec: frames to full speed and to stop, dash duration, i-frames, when control returns, buffer windows for attack, dash and shoot, and hit-stop frames per weapon.

2. **Give every verb the full juice checklist, and give melee more than ranged.** If the gun is safer, melee needs the stronger payoff: longer hit-stop, bigger knockback, a heavier sound, a reward such as ammo refill made visible at the point of contact. Otherwise players will kite. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)"; IGC: "Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th]") Show refills as a physical event on the character or weapon, with a burst and a sound, not just a counter ticking in the corner.

3. **Resources must be readable on the avatar.** Ammo, blade charge and dash availability belong on the character or weapon (glow, colour, a shell count on the gun), like Celeste's hair and Downwell's flash. The player's eyes sit on the avatar, and a corner HUD makes the game unwatchable for streamers. A corner counter alone lets players ignore the resource. If "I can just dash and ignore the resources" is the complaint, check whether the resource is even perceived during combat.

4. **Use physical pickups to create risk-reward movement.** Drops on the floor make the arena two overlapping maps, one of threat and one of reward, so movement becomes a judgement. Auto-collect deletes that layer. (IGC: "How to Make the Best Bullet Heaven [2 Principles, 3 Examples]") Pickup must be automatic on contact, not a slow animation. (IGC: ""It Consumes": a Pitch-Black Arena Shooter")

5. **Reserve one danger language and never spend it on the player.** Pick one colour and shape family (a glow, an outline, spikes) for every enemy attack and hazard. Then player VFX, weapons and upgrades can be loud and varied without hiding threats. Run the blur test on a busy combat screenshot every time new VFX land.

6. **Make telegraphs proportional, and make every hit traceable.** Big attacks get long wind-ups with sound. Off-screen threats get edge indicators or reduced aggression. After every hit the player takes, ask whether they could name what they did wrong in the last few seconds. Contact damage, spawns on top of the player and unreadable projectiles fail this test and feel cheap.

7. **The camera decides how tactical combat can be.** A close third-person camera makes players cautious and reactive. A higher, wider camera makes them predatory and planful. If combat is meant to be aggressive and tactical, pull the camera back in fights and widen it when hurt. If it stays close, add the full compensation kit: off-screen indicators, lock-on, snap-to-target and capped aggression from enemies behind the player.

8. **Keep the enemy roster small, orthogonal and distinct in silhouette, colour and sound.** Around seven enemy types the player can hold in mind beats twenty palette swaps. Fodder must look like fodder and elites like elites. Each enemy's look should predict its behaviour. Show variety in the first minutes of a run.

9. **Upgrades must be visible in play, not just in a menu.** An upgrade that changes behaviour should change the look or sound of the verb: a fire trail on the dash, a new projectile, a different hit sound. If an upgrade has no visible or audible signature, players won't feel it, and it will read as a "meaningless upgrade". Give landmark upgrades distinct, pictorial icons.

10. **The first run must let the player win something.** Keep the first 30 seconds easy and the first minutes winnable, with enemies that die in one or two hits. Show the toys early. Deaths get a beat of ceremony, then an instant restart.

11. **Check that the art tone matches the difficulty and the violence.** A gritty, sharp, gore-ready look promises a brutal game. If the tuning is soft, the art writes a cheque the play doesn't cash. Gore must fade so it never hides enemies. A stylised, non-photoreal treatment keeps interactivity and edges readable, and makes missing animation forgivable.

12. **Information level per system, chosen on purpose.** Show enemy intent where the player must plan (wind-ups, weak points). Keep build maths visible enough to avoid spreadsheet mining. Use partial information on room or reward choices (reward shown, challenge hidden, or the reverse). Never hide something a player could compute.

13. **Treat AI-made assets as a readability risk.** Agent- or pack-generated art tends to be uniformly detailed and evenly lit, which is exactly what flattens visual hierarchy. Every generated asset needs a hierarchy pass: outline weight, internal contrast and saturation chosen by gameplay role, not by how good it looks alone.

---

## Where the sources disagree or it depends

- **Polish early or late?** GMTK's prototyping advice says to keep prototypes ugly and spend no time on polish, with an exception for visceral feel. (GMTK: "What's the Point of Prototyping?") IGC repeatedly says action games live or die on juice and that missing feedback isn't excused by "prototype". (IGC: "Thanks for 40k Subs!!! [and here are this week's playtests]") Resolution: in an action game, hit and hurt feedback *is* the prototype question, so polish that and nothing else. Don't polish environments, menus or story early.
- **Forgiveness versus mastery.** GMTK praises forgiving, responsive controls (coyote time, buffers, cancels). IGC argues that one-to-one perfect responsiveness leaves nothing to master and that some drift or unruliness is the fun. (IGC: "This Racing Game is WHEELY Fun"; IGC: "Don't Judge a Game 'Til You See it Moving [Control Yourself!]") GMTK's Spider-Man and climbing videos side with IGC on *traversal*: effortless means shallow. Resolution: forgive *input timing* (never eat a press), but keep *physical* constraints (momentum, commitment, recovery) as the skill.
- **Cancelling.** Responsiveness says to cancel freely. Dark Souls shows commitment creates deliberate, weighty combat. Free cancelling requires more aggressive enemies to compensate. (GMTK: "What Makes a Good Combat System?") Choose based on the game's tempo.
- **Show or hide information.** Transparency gives confidence and planning (Into the Breach, Mark of the Ninja, Slay the Spire's intent). Opacity gives tension and drama (Alien: Isolation, Balatro's hidden score, Reigns' vague bars). The firm rule from both channels: never "hidden but attainable".
- **Dynamic difficulty.** RE4's hidden adjustment gives flow without patronising. (GMTK: "What Capcom Didn't Tell You About Resident Evil 4") Schell's discussion reports that players dislike auto-balance that eases off after a death; they want to beat the enemy that killed them, and challenge should be bumpy. (IGC: "Jesse Schell - The Art of Game Design (Game Developers' Library ep03)") If you use it, hide it and adjust drops and aggression, not the enemy that just won.
- **Visual noise.** Most sources want clean arenas and strict hierarchy. One IGC review argues that noise can make focus part of the skill. (IGC: "This Racing Game is WHEELY Fun") This is only safe when the danger language is strict.
- **Telegraphs and first-time deaths.** Cuphead accepts an untelegraphed first hit when death teaches the cue. Epic Wizardry and Kiloton insist deaths must be traceable to the player's choices. A roguelite with long runs has a much higher cost per death, so lean toward always telegraphing.
- **Diegetic versus HUD.** Diegetic UI immerses and can create decisions (Alien: Isolation's tracker). It can also hide critical numbers, and diegetic-only bars that blend into art go unseen. Most sources want both: in-world feedback for feel, plus a clear HUD for numbers the player plans with.
- **Friction as design.** Zelda's slow menu was meant to push variety but pushed Mark to favourites. (GMTK: "Can I fix Zelda's UI using Unity?") IGC notes friction can feel earned when the interface fits the fantasy, such as a heavy physical lever. (IGC: "100 Games Without Words") Friction must be thematic and short. Otherwise cut it.
- **Camera close or far.** A close camera gives intimacy and weight (God of War 2018). A far camera gives information and planning. Neither channel calls one correct; both say the activity decides, and that close cameras need compensation.
- **Gradual complexity.** Teaching one thing at a time is near-universal advice. One IGC review warns that it can feel patronising to a hardcore audience, who want several rules at once sooner. (IGC: "Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More"; IGC: ""Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13]") Pace for your audience.
- **Parry.** GMTK treats parry as exciting but in need of limits. Joe states a personal dislike of twitch parries, especially on mouse. (IGC: "Time Cowboy is Everything I Love About Boomer Shooters"; IGC: "This Game Needs FloorChicken") This is taste, not principle, but it is a reminder that reaction-check verbs alienate some players.

---

## Questions to ask of any design

1. With score, story, art, music and level design stripped away, is pressing the buttons still fun in an empty room?
2. Does the first weapon, enemy and room meet the feel bar of the genre's best game before anything else is built?
3. Does every feature have both a sound and a visible in-world response? Which features have neither?
4. Can the player tell they were hit, and by what, without looking at a bar?
5. After every death or hit, could the player name what they did wrong in the last few seconds?
6. Which inputs can be silently dropped? Are jump, attack, dash and shoot buffered, and is coyote time in place?
7. Does every attack have a readable anticipation, contact and recovery, with telegraph length scaled to the danger?
8. Is there one reserved danger colour and shape language, and does anything else (including the player's VFX) ever use it?
9. In a blurred or greyscale screenshot of the busiest moment, can you still find the player, the threats, the pickups and the way forward?
10. Do any two things look alike but behave differently, or look like something they aren't (a pickup that's a fixture, fodder that looks like a boss)?
11. What does each critical resource look like on the character or weapon, not just in the HUD?
12. For each hidden number: could a determined player compute or look it up? If so, why isn't it shown?
13. Is the precision of each displayed value (exact number, meter or vague warning) chosen for what the player must do with it?
14. How many distinct categories of information are on screen right now? Is it more than seven?
15. Which UI elements sit in the corners, and do they flash, pop or count up when they change?
16. Does the camera show enough to decide, or does it force reactive "ghost train" play? What compensates for threats behind or off-screen?
17. Are controls the genre's established scheme? If not, is the deviation itself the fun?
18. What does each button do on press, hold, release and double-press? Is any of it a free upgrade rather than a choice?
19. Does each upgrade visibly or audibly change the verb, or only a number?
20. Does the art style promise the difficulty, tone and violence the game actually delivers?
21. Does the first minute give the player a win and a toy before it gives them a threat?
22. Do deaths and wins each get a beat of ceremony?
23. Is any critical information carried by colour alone or by sound alone?
24. What would a silent observer see a new player struggle with? Have you watched rather than asked?

---

## Sources

- GMTK: What's the Point of Prototyping? (https://youtu.be/8tHJgtbj6rs)
- GMTK: Can I fix Zelda's UI using Unity? (https://youtu.be/e4vsgC41bYg)
- GMTK: How a Super Smash Bros. Fighter is Designed (https://youtu.be/_TjTBE9ii8k)
- GMTK: Was Steam Next Fest worth it? (Developing 14) (https://youtu.be/1aB23SbsZa4)
- GMTK: Balatro's 'Cursed' Design Problem (https://youtu.be/zk3S3o1qOHo)
- GMTK: I just changed my entire game (Developing 13) (https://youtu.be/UlzgvZqig40)
- GMTK: How Jusant Makes Rock-Climbing More Immersive (https://youtu.be/GtYDhcVTNxo)
- GMTK: How I polished my indie magnet puzzle game (Developing 12) (https://youtu.be/n8bqjpq0MIw)
- GMTK: How to Make a Good 2D Camera (https://youtu.be/TdWFzpgnljs)
- GMTK: The Unity Tutorial For Complete Beginners (https://youtu.be/XtQMytORBmM)
- GMTK: Three things that inspired me to finish my game (Developing 8) (https://youtu.be/05qcUU9DzQE)
- GMTK: How to make a good platforming character (Developing 6) (https://youtu.be/ep_9RtAbwog)
- GMTK: What did people think of my game demo? (Developing 5) (https://youtu.be/OyWtPQfehKc)
- GMTK: The Power of Invisible Choices (https://youtu.be/6HZuSzlN2eI)
- GMTK: How Accessible Were 2021's Games? (https://youtu.be/-IhQl1CBj9U)
- GMTK: The Power of Video Game HUDs (https://youtu.be/4Bv45aPMGyI)
- GMTK: How to Turn Movement into a Game Mechanic (https://youtu.be/rlmVxrq-3Go)
- GMTK: How Accessible Were 2020's Biggest Games? (https://youtu.be/RWQcuBigOj0)
- GMTK: How do Stealth Games Deal with Detection? - School of Stealth Part 3 (https://youtu.be/uF6c8KJuuEk)
- GMTK: How Stealth Game Guards See and Hear - School of Stealth Part 1 (https://youtu.be/Ay-5g36oFfc)
- GMTK: Shovel Knight's Signature Moves (https://youtu.be/8fjCKMIE1Pg)
- GMTK: How Accessible Were 2019's Biggest Games? (https://youtu.be/vi98rAn4uXE)
- GMTK: How Space Invaders Birthed Japanese Games (https://youtu.be/Jbn8IRmSq8M)
- GMTK: Why Does Celeste Feel So Good to Play? (https://youtu.be/yorTG9at90g)
- GMTK: Why Metro Exodus is so Immersive (https://youtu.be/8geGHbWIMXA)
- GMTK: The Challenge of Cameras (https://youtu.be/bHdi5Ar8GXw)
- GMTK: Improving Games for Those with Cognitive Disabilities | Designing for Disability (https://youtu.be/ObhvacfIOg0)
- GMTK: The Year Stealth Games Got Serious (https://youtu.be/Iz-XTR3pwrE)
- GMTK: Making Games Better for Players with Motor Disabilities | Designing for Disability (https://youtu.be/Ufe0i26DGiA)
- GMTK: Does Spidey's Web-Swinging 'Make You Feel Like Spider-Man'? (https://youtu.be/DKSpE2PGJjI)
- GMTK: Making Games Better for Gamers with Colourblindness & Low Vision | Designing for Disability (https://youtu.be/xrqdU4cZaLw)
- GMTK: Making Games Better for the Deaf and Hard of Hearing | Designing for Disability (https://youtu.be/4NGe4dzlukc)
- GMTK: Forging God of War's Leviathan Axe (https://youtu.be/vwbz9gxoQFg)
- GMTK: What Makes a Good Combat System? (https://youtu.be/8X4fx-YncqA)
- GMTK: What Makes Celeste's Assist Mode Special (https://youtu.be/NInNVEHj_G4)
- GMTK: The Legend of Zelda: Breath of the Wild's dungeon design | Boss Keys (https://youtu.be/GudeeRVNo5U)
- GMTK: How Cuphead's Bosses (Try to) Kill You (https://youtu.be/F8T6Ul4aHTI)
- GMTK: Donkey Kong Country: Tropical Freeze - Mario's Level Design, Evolved (https://youtu.be/JqHcE6B4OP4)
- GMTK: What Makes Good AI? (https://youtu.be/9bbhJi0NBkk)
- GMTK: The Music of Breath of the Wild | GMTK Extra (https://youtu.be/3FWVKu1gnWs)
- GMTK: The Secret of Mario's Jump (and other Versatile Verbs) (https://youtu.be/7daTGyVZ60I)
- GMTK: Finding the Fun in FPS Campaigns (https://youtu.be/-Bx5t0baXhc)
- GMTK: Nintendo - Putting Play First (https://youtu.be/2u6HTG8LuXQ)
- GMTK: Shovel Knight and Nailing Nostalgia (https://youtu.be/rHhX5GtWNr8)
- GMTK: Downwell's Dual Purpose Design (https://youtu.be/i5C1Uj7jJCg)
- GMTK: A Deep Dive into Star Fox Zero's Controls (https://youtu.be/m544qfVMIPs)
- GMTK: Controllers Control Everything (https://youtu.be/VJGKDyrR8qc)
- GMTK: What We Can Learn From DOOM (https://youtu.be/yuOObGjCA7Q)
- GMTK: Climbing in Games (https://youtu.be/lQRr3pXxsGo)
- GMTK: Why Nathan Drake Doesn't Need a Compass (https://youtu.be/k70_jvVOcG0)
- GMTK: What Capcom Didn't Tell You About Resident Evil 4 (https://youtu.be/zFv6KAdQ5SE)
- GMTK: Secrets of Game Feel and Juice (https://youtu.be/216_5nu4aVQ)
- GMTK: Half-Life 2's Invisible Tutorial (https://youtu.be/MMggqenxuZc)
- GMTK: Adaptive Soundtracks in Games (https://youtu.be/b0gvM4q2hdI)
- IGC: The Hidden Cost of Vibe-Coding Games [Stream Highlight] (https://youtu.be/5cbonpAgR5A)
- IGC: Voidigo (One More Run! ep03) (https://youtu.be/YHGZC0tX3Tg)
- IGC: 100 Games Without Words (https://youtu.be/VbrH11UuYlo)
- IGC: Omelet You Cook (One More Run! ep02) (https://youtu.be/QV_boT8Nb5I)
- IGC: We Need to Talk About Platformers [Stream Highlights] (https://youtu.be/QvpP6j-46_k)
- IGC: Make a SELF-EXPLANATORY Game [CollabJam26 Announcement] (https://youtu.be/arO0f9Liz5w)
- IGC: Thanks for 40k Subs!!! [and here are this week's playtests] (https://youtu.be/UFb3GEsOPr0)
- IGC: Bad North (One More Run! ep01) (https://youtu.be/KtofceAFIVc)
- IGC: Deckbuilder Devs! Please Pay Attention (https://youtu.be/JS4IooypQJc)
- IGC: "Decks & Tiles & Tactics, Oh My!" - Manic Meeples / Cyber Tile / Forge the Fates [IUTK 13] (https://youtu.be/saDqDQqfcMY)
- IGC: Scott McCloud - Understanding Comics, The Invisible Art (Game Developers' Library ep06) (https://youtu.be/JQ_ieEtyt00)
- IGC: First Impressions: OddCore [Indie Roguelike FPS] (https://youtu.be/oi31676OLrc)
- IGC: Visual Communication: Why Game Art Matters (https://youtu.be/SV1BBtD3hY4)
- IGC: Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th] (https://youtu.be/6JkczRxclog)
- IGC: I Played 150 of Your Games; Common Problems (and Solutions!) (https://youtu.be/8bYnlOE_pl0)
- IGC: The Art Isn't Good, But the Game Looks Good - How? [Stream Highlight] (https://youtu.be/0FbE1jet_DM)
- IGC: Jesse Schell - The Art of Game Design (Game Developers' Library ep03) (https://youtu.be/zDVepE43Umc)
- IGC: Level Design Approaches for Solo Devs (https://youtu.be/OLXn6YYAk7M)
- IGC: Time Cowboy is Everything I Love About Boomer Shooters (https://youtu.be/_kyxiTN3ajc)
- IGC: 2 of Your Spooky Nautical Games [Playtest Highlights] (https://youtu.be/kOH4hnjLJeI)
- IGC: Darkest Dungeon's Interface Design Principles (https://youtu.be/onm8lIWBMEE)
- IGC: Is This The Best Single Player Autobattler Yet? [Become the Moon] (https://youtu.be/ZfBgVM8JYks)
- IGC: Don't Judge a Game 'Til You See it Moving [Control Yourself!] (https://youtu.be/ZyXSNs-1EFE)
- IGC: Retro Boss Rush vs Game Design Doctor [Stream Highlights] (https://youtu.be/TbClC5MjM_o)
- IGC: Alien Ecosystems, Emergent Gameplay, and Touching Balls [CleanFall Demo Highlights] (https://youtu.be/rnI2dBzMLMk)
- IGC: Story in Games: Characters & Dialogue (https://youtu.be/orvZIxC54NU)
- IGC: Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights (https://youtu.be/nqXg_zZczZw)
- IGC: I Think I Broke Hexagod? | First Impressions Stream Highlights (https://youtu.be/11dC1f_z1Mw)
- IGC: Into the Grid (Cyberpunk Deckbuilder) First Impressions | Stream Highlights (https://youtu.be/cMLPcxawku0)
- IGC: Clean Twin (Indies Under the Knife) (https://youtu.be/os3k80_zojA)
- IGC: PaperKlay Review (Stream Highlights w/ Game Design Chat) (https://youtu.be/LqsDtsT6GWc)
- IGC: Bloodthief: First Impressions (https://youtu.be/3SHMHnzbgbM)
- IGC: For Evelyn II: Shards of Creation (Indies Under the Knife) (https://youtu.be/8bXx538fh2U)
- IGC: I Playtest Your Games [Feb 2025 Discord Stream Highlights] (https://youtu.be/UALynYdUw7w)
- IGC: Indie Soulsborne "Fade: The First Chapter" - Game Design Deep-Dive (https://youtu.be/cIi-mgZUELE)
- IGC: UnderBoard (Indies Under the Knife) (https://youtu.be/mLiy_EQG7do)
- IGC: Twisted Tower Demo First Impressions (https://youtu.be/I6dzgDQbRSQ)
- IGC: Surprised Him With a Theme-Song He Didn't Ask For [Castle Croak Rap] (https://youtu.be/LApC2EM6O9A)
- IGC: Finding Trash and Grinding for Cash in Arcade Shop Simulator (https://youtu.be/LLJFgWsDGGk)
- IGC: This Racing Game is WHEELY Fun (https://youtu.be/TdnzmmOJ2eY)
- IGC: Your Game Must Do These 2 Things (https://youtu.be/rTxKsBclbxk)
- IGC: a Roguelike Where You Mix Things and Die (Alchemists Alcove) (https://youtu.be/8cdCJMn3wj8)
- IGC: a Beautiful Game About Firefighting Planes [The Wildfires] (https://youtu.be/MTbcY5UzgHI)
- IGC: Is "Roguelike Blackjack" a Cursed Design Concept? [RogueJack 21 Design Review] (https://youtu.be/ejkZmOQ5GKo)
- IGC: "It Consumes": a Pitch-Black Arena Shooter (https://youtu.be/HFTf9eJTlHA)
- IGC: Live Game Crit: Night of the Werewolf / Forklift Certified / Restaurant at the End of Time + More (https://youtu.be/BqUlDU9EkWw)
- IGC: 3 Projects for Beginners: Game Design and Art Fundamentals (https://youtu.be/cf9xDdPXOA0)
- IGC: Cosmic Outpost is a bug-blasting base-builder (https://youtu.be/jeLIrVzEajY)
- IGC: This Game Needs FloorChicken (https://youtu.be/MvTU5qnwyOw)
- IGC: Deep Space Cache is a gorgeous bullet heaven incremental game. Let's talk about progression types. (https://youtu.be/5uStvPaggEM)
- IGC: This Game LOOKS cool. But What Is My Goal? [Undergoes Review] (https://youtu.be/79WNV7ahU9s)
- IGC: an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes (https://youtu.be/YeIqoY_N8lA)
- IGC: Horror Games Are Stupid (Because Maybe They Have To Be) (https://youtu.be/cIwYxq1-Yc0)
- IGC: Typography Basics Every Game Dev Should Know (https://youtu.be/QuNNdPrVMm0)
- IGC: Their Games "Failed" - What Did They LEARN? (Design Prof Reacts) (https://youtu.be/3mJY4jMpSzQ)
- IGC: How to Make the Best Bullet Heaven [2 Principles, 3 Examples] (https://youtu.be/QbYsg2hK_Wg)
- IGC: The Evolution of Deckbuilder Games (https://youtu.be/iGhIRioGrQQ)
- IGC: PhD Designer Reviews Your Games: Skeleton Special (https://youtu.be/DA5VnAEQULI)
- IGC: Why You (Probably) Shouldn't Make an Open World Game [NEON SWORD Design Diagnosis] (https://youtu.be/0iso1hZeP_M)
- IGC: This Thing Makes ANY Game Look Better (and Be More Playable) (https://youtu.be/3L6KbHF_GcI)
- IGC: actual Satan reacts to new city-builder. Is this Frostpunk in Hell? (https://youtu.be/g7kuSqGkTYE)
- IGC: Critters Too Cute to Kick? ("Wispy Dreams" Critical Playtest) (https://youtu.be/Ip6i-YOmhJ4)
- IGC: Bullet Hell Level and UI Design, plus Difficult Symbolism in "Robo-Templar" (https://youtu.be/0YK7acjH52s)
- IGC: Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review) (https://youtu.be/-p2LzEPPQLk)
- IGC: Physics-Based Platforming, Level and Character Design in "SpHero" (https://youtu.be/B8BrmJjyOJY)
- IGC: Dungeon Crawling, Auto-Battling, and Game Design Minimalism in "Inventory Quest" (https://youtu.be/f-dt5oc5aPs)
- IGC: Can This Colour-Mixing "Zen" Game Relax Me? (Colibrium Playtest) (https://youtu.be/TgD9Eewst3U)
- IGC: What Makes a Good Twin-Stick Shooter? (Kiloton Playtest) (https://youtu.be/GWEY3Z4BcRQ)

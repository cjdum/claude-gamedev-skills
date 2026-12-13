# Combat, enemy design and bosses

## Summary

- **An action game is a stream of decisions, not a stream of inputs.** Good combat makes the player keep re-answering a few questions: which enemy first, which tool, how to get resources back, and where to stand. If one answer is always right, the system has collapsed into a chore.
- **Enemies make the combat, not the player's kit.** A roster of enemies that differ *in kind* (each forcing a different verb, position or target priority) creates more variety than any number of weapons. A small, legible cast that the player can hold in their head beats a big cast of palette swaps.
- **Every strength needs a matching cost, and every move needs its own niche.** Balance by exaggerating differences and attaching drawbacks, never by flattening options into sameness.
- **Feed resources from the behaviour you want.** If health, ammo or charge come from aggressive play (kills, melee, pickups dropped in the middle of the fight), players stop kiting and hiding. Players will take the safest boring route unless the design makes the fun route the best route.
- **Readability is fairness.** Telegraphs, silhouettes, a reserved danger colour, layered hit feedback and an honest camera decide whether a death feels like the player's mistake or the game's cheating.
- **AI serves the experience, not intelligence.** Predictable actions with unpredictable consequences, invisible cheating in the player's favour, and visible "thinking" make enemies feel smart and fair.
- **A boss is an exam on the skill the game has been teaching, with a twist that attacks the core system.** It must keep the core decision alive, telegraph in proportion to danger, escalate through layered phases rather than health, and show the player how close victory is.

---

## 1. Combat as decisions

### Principles

**Count decisions, not buttons.** An action game is about making decisions; the player's real verbs include perceiving, judging, choosing where to stand and what to risk. Compelling games often have few buttons but many mental actions, while many-button games can collapse into the same action repeated. Even split-second reactions count as decisions. (GMTK: "What Makes a Good Combat System?"; IGC: "an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes"; IGC: "Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07)")
- Epic Wizardry has almost no inputs but constant judgments about pickup order and which weapon to hold.
- Bad North has a tiny control surface (a few commanders, one click per order), so the depth sits in decisions and timing.

**Make outcomes partially predictable.** A meaningful decision has an outcome that is neither unknowable nor inevitable. If the result is random (a room explodes on entry) there is no decision; if it is certain, there is no tension. It is worth adding code exceptions (coyote time, input buffering, auto-aim) so a system feels more predictable and fair than its raw implementation. (IGC: "Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07)")

**Reason forwards from each knob to the feeling.** Mechanics create dynamics (what players do), which create aesthetics (what players feel). You only edit mechanics, so predict the chain. Turn each knob up and down in your head: lots of ammo means reckless and powerful, scarce ammo means cautious and afraid. A horror game with unlimited ammo is an action game with scary art. (GMTK: "How To Think Like A Game Designer"; IGC: "Why is Vampire Survivors RELAXING? Flow States and Gameplay Dynamics Explained.")

**Make every system point the same way.** Doom 2016's speed, glory kills, demons that flee rather than hunt, heavy metal and no cover all serve "push forward combat". Watch for mechanics that undermine each other: The Callisto Protocol uses scarce ammo for fear, then hands out a free instant-kill stealth attack that makes you powerful. (GMTK: "How To Think Like A Game Designer"; GMTK: "The 100 Games That Taught Me Game Design")

**Hard combat forces the whole toolset; easy combat lets one strategy win.** Furi would be dull if you could stand still and trade hits. Tune difficulty so the lazy dominant strategy fails. (GMTK: "What's The Point Of Hard Games, Anyway?")

### The 4 Ps of Doom combat (GMTK: "The 4 'P's of DOOM's Amazing Combat")

A checklist for any encounter. A good fight keeps all four questions live and re-asks them every few seconds:

1. **Priority: which enemy do I deal with first?** Needs enemies that differ enough that the choice matters. Mancubus is slow and easy to ignore; the Baron is aggressive, so it's top priority; the Pain Elemental spawns souls but can be put off.
2. **Preference: which weapon or move?** Needs each enemy to have a different best answer, with several valid answers rather than one right one. Rockets for the slow Mancubus, shotgun for the close-range Whiplash, plasma for shields.
3. **Preservation: how do I get my resources back?** Needs resources to come from combat (glory kills give health, chainsaw gives ammo, flame belch gives armour), with weak, endlessly respawning enemies acting as a resource tap. Need for a resource then hijacks priority mid-fight.
4. **Position: where do I move?** Needs enemies that punish standing still, no cover system, and arenas with multiple routes and elevation.

**What collapses the 4 Ps:** indistinct enemies (target choice becomes random), two-weapon loadouts, regenerating health (players hide instead of engaging differently), cover (position becomes trivial). Doom Eternal shows the opposite failure. Weapon-specific weak points taught on loading screens create a single right move. Buff Totems and Archviles must always be killed first. Ammo and armour are so tight that preservation eats the player's attention.

### Other frameworks

- **Dead Space's encounter pillars** (GMTK: "The Design of Dead Space - Part 1"): priority, crowd control, weapon fit, environment, resources. Check each fight against all five.
- **The degenerate-strategy question** (IGC: "An Indie to Rival HADES? - pro game designer reacts (feat. Some Wizards)"): during play, ask "is there anything that would make me do something other than what I am doing now?" If not, the fight is a concentration test rather than a decision space.
- **Game-theory grid** (IGC: "Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07)"): put player choices on one axis and enemy or boss choices on the other, with the outcome in each cell. In a roguelite, treat the boss or the generator as the opponent (a fire build against a slime boss). If one row wins every column, that row is dominant.

### Pitfalls

- **One verb used for 100% of play.** Standing in front of a target and shooting it with no reason to move is weak. Fix: pair verbs that interact (shoot and throw; movement changes aim). (IGC: "Clean Twin (Indies Under the Knife)")
- **Turn-by-turn "attack until it dies".** If one option is always best and options have no cost or risk, players press the same button. Fix: give each option a different cost, risk and reward, and add one genuinely different option. (IGC: "Turn-Based Monster Battling, Worldbuilding and Homage in 'Terra Dentium'"; IGC: "Is Your RPG Actually a Single Player MMO? [GEOLAND Critical Playtest]")
- **Hammer-attack-ignore-defence wins.** That means there is no skill ceiling. Fix: enemies that punish mashing, and rewards for defence. (IGC: "Indie Soulsborne 'Fade: The First Chapter' - Game Design Deep-Dive")

---

## 2. The player's moveset: niches, costs and depth

### Principles

**Give each attack its own niche with minimal overlap, and pay for each strength with a cost.** Niches include strong, fast, wide, long reach, knockback, pull-in, stun and guard-break. Costs include slow wind-up, low damage, vulnerability afterwards, a resource and a cooldown. The player should pick a move for the situation, not mash. Three moves that don't feel different, or a dash that doesn't feel like a dash, are failures of differentiation. (GMTK: "What Makes a Good Combat System?"; IGC: "Thanks for 40k Subs!!! [and here are this week's playtests]")

**Balance by exaggerating each strength and attaching a matching drawback, not by sanding strengths down.** Ganondorf is the strongest but slowest with short range. Simon's whip has huge reach but a long recovery. Charizard's Flare Blitz hurts himself. Wonderwing breaks after five uses. Sanding every advantage makes everything feel the same. (GMTK: "How a Super Smash Bros. Fighter is Designed"; GMTK: "How Games Get Balanced")

**Speed lives in animation phases.** Every attack has anticipation, contact and recovery. Anticipation mostly sets how fast an attack feels and is the vulnerable window (14 vs 36 frames in Transformers Devastation; nearly two seconds for a Dark Souls greatsword). Snap into the wind-up on the first frame after the press and speed through transition frames: responsiveness beats smoothness. Frame timing is itself a balance knob: a slow hammer swing conveys strength. (GMTK: "What Makes a Good Combat System?"; GMTK: "How a Super Smash Bros. Fighter is Designed")

**Choose cancelling and stickiness on purpose.** No cancelling (Dark Souls) feels committed and deliberate. Free cancelling (Bayonetta) feels fluid, but then enemies must be more aggressive. High "stickiness" (auto-snapping to targets, as in Arkham) makes range irrelevant; low stickiness (Bloodborne) makes position and range matter. Attacks that lock the player in place with no momentum feel stiff, so allow movement or cancel windows. (GMTK: "What Makes a Good Combat System?"; IGC: "Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review)")

**Defences should differ in kind.** Block is cheap, drains stamina and can be broken. Dodge is invulnerable but needs timing, has recovery and moves you. (GMTK: "What Makes a Good Combat System?")

**Keep parry from taking over.** A parry is exciting but can dominate (early Assassin's Creed players just waited to counter). Options: a tighter window (Nioh), punish misses (Breath of the Wild), limit by ammo (Bloodborne), make a parry give stun or slow-motion rather than a kill (God of War, Witch Time). The parry must respond to the attack *animation*; a parry that works on proximity makes players read distance, and the telegraph is wasted. (GMTK: "What Makes a Good Combat System?"; IGC: "This Game Needs FloorChicken") Note that Joe Baxter-Webb personally dislikes twitchy parry mechanics, especially on mouse (IGC: "Time Cowboy is Everything I Love About Boomer Shooters").

**Hide depth inside basic verbs through timing.** Rollerdrome's dodge, done at the last moment, gives "super reflex" and turns enemy attacks into an asset, using the same buttons with riskier timing. God of War's axe has a recall-at-the-flash frost follow-up. Metal Gear Rising's blade mode is strongest on injured enemies. Vanquish's slow-motion triggers during rolls and jumps. (GMTK: "You Should Play Rollerdrome"; GMTK: "Forging God of War's Leviathan Axe"; GMTK: "Depth, Mastery, and Vanquish")

**One tool, several jobs.** The Leviathan Axe is melee, ranged, a freezing tool, a puzzle solver and a breaker. One mechanic with many uses is easier to learn, becomes shorthand ("if in doubt, throw the axe") and avoids needing many buttons. Downwell's jump button doubles as fire in the air; shooting slows your fall, kills enemies and reloads. Bloodthief and I Brought My Shotgun to Work reuse one action for several effects. (GMTK: "Forging God of War's Leviathan Axe"; GMTK: "The 100 Games That Taught Me Game Design"; IGC: "Doc's Recommendations December 2025")

**Make a dual-state tool a trade-off.** A thrown axe means weaker fists, so when to throw is a decision, and some enemies resist the axe while others are weak to fists. Manual recall beats auto-return: the player chooses when to leave the axe pinning a turret and when to call it back through a row of enemies. Auto-return left playtesters unsure why it came back. (GMTK: "Forging God of War's Leviathan Axe")

**Link two verbs through a resource or dependency, so they become one loop.** Rollerdrome's tricks refill the ammo you shoot. Splatoon's shooting paints the surface you swim in, and swimming refills ink. Hyper Light Drifter's gun ammo recharges from sword hits. The result is juggling both verbs in every encounter instead of "shoot a bit, then move a bit". (GMTK: "You Should Play Rollerdrome"; GMTK: "5 Bits of Good Game Design from 2015"; GMTK: "How Game Designers Protect Players From Themselves")

**When merging two genres, cut until the combination is natural.** Rollerdrome removed bailing, balance mini-games and manual forward motion; the difficulty lives in enemies and arenas, not controls. Nova 111 shows that combinations work when each half lets you exploit the other (drop a real-time stalactite on a turn-based enemy that can't dodge). (GMTK: "You Should Play Rollerdrome"; GMTK: "3 Lessons from a Real-time, Turn-based Game")

**Every weapon and move needs a reason to be chosen.** Melee that doesn't reliably kill, while the gun does as well or better, gives no reason to use melee. If ranged play is safer, melee needs hit-stop, readable damage and a clear payoff, like Dark Souls crits that pause the action. (IGC: "Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th]"; IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**Make distance a decision.** In a retro boss rush, moving close changes your weapon (shotgun up close, machine gun at range), and hits regenerate stamina. Epic Wizardry's weapons each change how you move and aim. Secondary fires with movement roles (a shotgun that gives a jump, a pistol that gives bullet time; a sword that dashes) make weapon choice also a traversal choice. (IGC: "Retro Boss Rush vs Game Design Doctor [Stream Highlights]"; IGC: "an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes"; IGC: "Time Cowboy is Everything I Love About Boomer Shooters"; IGC: "Bullet Hell Level and UI Design, plus Difficult Symbolism in 'Robo-Templar'")

**A charged heavy attack creates a constant light-versus-heavy risk decision,** since a missed charge costs more. (IGC: "Twisted Tower Demo First Impressions")

**Cap the loadout and give each weapon a distinct niche.** Dead Space allows four guns (precision, crowd control, charge, raw damage), so loadout is a real choice. Voidigo allows two weapon slots and no weapon upgrades. Two weapons in a loadout collapsed Doom's preference question, so the cap must leave enough niches to choose among. (GMTK: "The Design of Dead Space - Part 1"; IGC: "Voidigo (One More Run! ep03)"; GMTK: "The 4 'P's of DOOM's Amazing Combat")

**Few buttons can hold many moves** via hold/charge, direction plus button (Devil May Cry), contextual moves (environmental finishers, backstabs) and combos. Timing-based chains (press again as the previous hit lands) reward timing over memorisation. (GMTK: "What Makes a Good Combat System?")

**Expand what your verbs touch before adding content.** In Fall Guys, "grab" works on objects, players and things overhead. Wispy Dreams' kick works on enemies, projectiles and level objects. Ask what else each verb can apply to, and what the nouns can do to each other. (IGC: "Critters Too Cute to Kick? ('Wispy Dreams' Critical Playtest)")

### Depth: the three levels of play (GMTK: "Depth, Mastery, and Vanquish")

Design for three audiences at once:
1. **Novice:** must have fun even when brute-forcing or button-mashing.
2. **Player:** discovers that mechanics combine (Vanquish's enemies with weak points on their backs demand slide, slow-motion and retreat).
3. **Master:** finds techniques beyond the tutorial that emerge from the base kit (boost-dodge cancelling, dodge offset, reload cancelling by switching weapons).

Depth means getting more from a small set of mechanics through combination, timing and positioning. Adding mechanics and unlocks is breadth, not depth. Attach a cost to power so the player alternates tempo: Vanquish's suit overheats from sliding and slow-motion, so you plan your retreat before you go in. Leave risky-but-rewarding tricks in when they can fail (Call of Duty's reload cancel cancels the reload if done too early, so it plays as skill, not exploit). Low skill floor, high skill ceiling: Bayonetta is easy to look good in but has deep optional combos (GMTK: "Who Gets to be Awesome in Games?"). Kicking each enemy once is fine for beginners; chaining enemies into each other is the expert layer (IGC: "Critters Too Cute to Kick? ('Wispy Dreams' Critical Playtest)").

### Techniques

- **Verb-and-noun matrix** (IGC: "Critters Too Cute to Kick?"): list verbs (kick, push, throw, shoot) and nouns (enemy, hazard, projectile, door, pickup). Fill every cell. Empty cells are cheap new interactions.
- **Frame budget per attack:** anticipation / contact / recovery frames, tuned per move. "Crunch" recipe: big wind-up, very fast strike, about 3 frames of hit-pause, long recovery, motion lines, flash, knockback, sound. (GMTK: "What Makes a Good Combat System?")
- **Key poses first** (GMTK: "How a Super Smash Bros. Fighter is Designed"): idle, wind-up, hit, follow-through. The wind-up must signal to both attacker and victim, the hit pose reads during hitstop, and the follow-through shows vulnerability. Keep a spreadsheet of every animation a character needs.
- **Feel test in a blank room** (GMTK: "Secrets of Game Feel and Juice"): strip out points, story, graphics, music and levels. Is hitting things still fun? Mario 64's movement was tuned in an empty room.

### Pitfalls

- **Overlapping moves.** Two attacks that solve the same situation. Fix: give each a niche and a cost, or cut one.
- **Stun-lock.** If the player can juggle anything forever, defence never matters. Fix: enemy poise or super armour, stamina to limit spam, multiple attackers, unstoppable moves, break-outs. (GMTK: "What Makes a Good Combat System?")
- **Dodge spam with long i-frames.** Voidigo's jump-dodge lets players cheese the busiest moments. Fix: shorter invulnerability, recovery, or a cost. (IGC: "Voidigo (One More Run! ep03)")
- **Auto-fire vs manual aim confusion.** Requiring players to turn toward targets to shoot, then away to dodge, needs a strong reason or it's irritating. (IGC: "Thanks for 40k Subs!!!")
- **Weapon appearance lies.** A sword-shaped item that is a ranged gun frustrated melee builders in Voidigo. (IGC: "Voidigo (One More Run! ep03)")
- **Effortless movement.** Generous air control, no fall damage and auto-grabs give little satisfaction and a low ceiling. Depth in movement comes from constraints (limited anchors, momentum, stamina); merging movement with damage merges traversal into combat. (GMTK: "Does Spidey's Web-Swinging 'Make You Feel Like Spider-Man'?"; GMTK: "Climbing in Games")

---

## 3. Resources fed by combat: risk and reward

### Principles

**Make resources come from fighting, not from crates.** Doom's enemies are walking loot crates: glory kills drop health, the chainsaw drops ammo, the flame belch drops armour. Because low health sends you *toward* enemies, the safest play is aggression. Without such incentives players default to the safest, most boring play: hiding behind walls. (GMTK: "The 4 'P's of DOOM's Amazing Combat"; GMTK: "Finding the Fun in FPS Campaigns"; GMTK: "The 100 Games That Taught Me Game Design")

**Tie health recovery to the verb you want to encourage.** Doom's glory kills, Bloodborne's rally (strike back within a short window to regain the health you just lost), Space Marine. Diablo 3 tried diluted potions, hidden enemy regen and out-of-combat regen; all failed but taught that regen made players passive, so enemies drop health orbs instead, which rewards aggression. (GMTK: "How Games Do Health"; GMTK: "5 Bits of Good Game Design from 2015"; GMTK: "How Game Designers Solved These 11 Problems")

**Put pickups on the floor in the middle of the fight, and don't vacuum them.** Hades' kill drops create a split-second choice: stay safe or dash in for the pickup. Auto-collecting loot removes the reason to go back in and encourages dull, safe kiting. (IGC: "An Indie to Rival HADES? - pro game designer reacts (feat. Some Wizards)")

**A shield or armour that regenerates unless burst inside a window forces aggression.** In Kiloton the enemy's attacks push you away while the shield pushes you in, which creates tension and prevents pure kiting. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**Turn the scarcity dial deliberately.** Scarce ammo and a tiny inventory make every shot count and the player vulnerable (Resident Evil). Abundant power makes them godlike. Dead Space 3's universal ammo (1,000+ bullets) and super-weapon crafting removed weapon switching, resource choices and fear; enemies built for tension became meaningless. Dead Space 2 shows that weak, plentiful enemies plus abundant ammo turn a tense fight into a shooting gallery. (GMTK: "The 100 Games That Taught Me Game Design"; GMTK: "The Design of Dead Space - Part 3"; GMTK: "The Design of Dead Space - Part 2")

**But don't make scarcity so strict that it consumes attention.** Doom Eternal's tight ammo and armour reliance over-weights preservation. Running out mid-dungeon with no recovery makes a player feel doomed to fluke through: put "floor chicken" (health pickups) in long dungeons. (GMTK: "The 4 'P's of DOOM's Amazing Combat"; IGC: "This Game Needs FloorChicken")

**Make resources do two jobs so the player must prioritise.** Ori's checkpoints cost the same energy as powerful attacks, so saving competes with fighting. Health as currency: trade it for boost (F-Zero), bullets (Bloodborne), doors (Isaac). Health state can change the rules (Mario's size). (GMTK: "5 Bits of Good Game Design from 2015"; GMTK: "How Games Do Health")

**Separate resources so a useful action isn't taxed by the main one.** Into the Grid pays for card draw with a different resource from card play, so drawing isn't a weak choice that costs a turn. (IGC: "Into the Grid (Cyberpunk Deckbuilder) First Impressions | Stream Highlights")

**Tie the tool change to the goal pickup.** In Epic Wizardry, collecting a progress crystal swaps your weapon. Grabbing progress might cost you the right tool, so players clear first, hold a good weapon, or choose pickup order: choices without a menu. Voidigo leaves ammo in the room where you found it, so you kite a boss to fetch ammo or pistol-whip when empty. (IGC: "an actual wizard plays Epic Wizardry..."; IGC: "Voidigo (One More Run! ep03)")

**Use a risk-reward ladder inside one mechanic.** In Downwell, stomping pays most but is riskiest; novices shoot, experts graduate to stomping. (GMTK: "The 100 Games That Taught Me Game Design")

**Choose a health model for the behaviour it creates.** Regeneration gives recklessness and momentum but erases consequences (sloppy and clean play even out). Persistent health makes every encounter matter, creates decisions and makes small lasting damage meaningful. Hybrids: segmented bars that regen to the next notch, dynamic pack drops when low (Half-Life 2), regen only the last 25%, restore after encounters. Arkham's health only regenerating after the encounter is a persistent cost that escape cannot heal. (GMTK: "How Games Do Health"; GMTK: "How do Stealth Games Deal with Detection? - School of Stealth Part 3")

**Give a non-lethal or riskier option a real payoff.** Metal Gear Solid V's Fulton lets you extract good guards to recruit them, so knocking out becomes worth the effort. (GMTK: "5 Bits of Good Game Design from 2015")

**Swing between powerless and powerful.** Pac-Man's power pellet flips hunter and prey; limit the pellets so the player spends them carefully. Dead Space uses power moments as release valves after tension. (GMTK: "What Pac-Man Brought to Game Design | Design Icons"; GMTK: "The Design of Dead Space - Part 1")

### Techniques

- **Taps, inventories, converters, drains, traders** (GMTK: "How Video Game Economies are Designed"). Map the combat economy: where resources enter (taps: kills, glory kills, pickups), where they sit (capped inventories force spending), what converts them (shops, crafting), what drains them (ammo use, damage, death loss). Put taps where you want the player to go. Check for any loop that gives free positive return.
- **Feedback-loop diagnosis** (GMTK: "How Games Use Feedback Loops"). Kill-to-heal and kill-to-refill are positive loops: doing well keeps you doing well. Make sure doing badly doesn't spiral into a death spiral; pair positive loops with dampeners (Call of Duty stopped killstreak rewards counting toward further streaks).
- **The resource question** (GMTK: "5 Bits of Good Game Design from 2015"): of every resource ask, does it reward the behaviour I want (aggression, non-lethal play, interleaving two verbs)?

### Pitfalls

- **Regen by default.** Ask what behaviour it creates first. (GMTK: "How Games Do Health")
- **Ammo only for the gun you hold, expensive locked upgrades.** Dead Space 1 players never switched guns; Dead Space 2 fixed it with cheap respec-able upgrades and ammo drops for guns you don't own. Players only use the whole arsenal if the economy pushes them to. (GMTK: "The Design of Dead Space - Part 2")
- **Pick-up dead ends.** If a section needs a secondary resource and the player can run out, they get stuck. (IGC: "Bullet Hell Level and UI Design...")
- **One build trivialises everything.** Crafting that moves decisions from battlefield to menu kills tension. (GMTK: "The Design of Dead Space - Part 3")

---

## 4. Steering behaviour: making the fun way the best way

### Principles

**Players will optimise the fun out of a game. Design pressure so the fun play is the best play.** If a loophole gives an easy win, players will use it repeatedly however tedious. The Swindle's original dominant strategy was stealing tiny amounts and leaving, thousands of times. (GMTK: "Is The Swindle the First Great Heist Game?"; GMTK: "How Game Designers Protect Players From Themselves"; GMTK: "Balatro's 'Cursed' Design Problem"; IGC: "October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies")

**Prefer incentives to punishments.** World of Warcraft's declining XP caused revolt; the same numbers framed as a rest bonus were accepted. XCOM 2's mission-failing timers felt punitive; mods removed them. Embed the encouragement in moment-to-moment mechanics (glory kills, rally, Burnout's boost from danger) rather than in fail states. Keep the unwanted tactic valid but not exclusive: cover can exist if grenades and breakable cover counter it. (GMTK: "How Game Designers Protect Players From Themselves")

**Counter kiting with a reason to go back in.** Kills that drop pickups that must be physically collected at risk; enemy shields that regenerate unless burst; enemies that punish standing at range. (IGC: "An Indie to Rival HADES?..."; IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**Pressure without an annoying countdown.** Three alternatives to a fail-state timer (GMTK: "Three Other Approaches to Turn Timers | GMTK Extra"):
1. **Escalation:** Invisible, Inc. raises a Security Level each turn, adding cameras or guards every few notches. Slowness makes the game harder and stranger, not over. Renaming "Alarm" to "Security Level" and explaining it in fiction helped.
2. **Reward speed:** Mario + Rabbids grades turns against par for coins, and gives fun fast movement so speed is natural.
3. **Expiring opportunity:** XCOM: Enemy Within's Meld canisters self-destruct; failure is a missed reward, not a failed mission.

Spelunky's ghost arrives at about 2.5 minutes to discourage dawdling but doesn't kill instantly. A roguelike needs some pressure or players scour every corner of a cleared level; instant death from a pressure timer is too harsh, so pressure should escalate rather than end the run. (GMTK: "How Game Designers Protect Players From Themselves"; GMTK: "Wait, Didn't Arkane Already Make Deathloop?") Note that playtesters often reject "annoying countdown mechanics": escalation and expiring opportunities are the safer forms.

**Use scores and grades to reward the behaviour you want.** Tony Hawk's multipliers reward combos, decay repeated tricks (so you vary) and add gap bonuses (so you move around). Devil May Cry's style rank pushes variety and never dropping combos. MGS V scores stealth without punishing other styles. Assault Android Cactus makes the core challenge (a draining battery) push everyone to frantic killing, so a novice's panic mirrors an expert's chain play. Grades must be readable: Vanquish's bare number doesn't tell players what to aim for. (GMTK: "Are Score Systems Still Relevant?"; GMTK: "Depth, Mastery, and Vanquish")

**Make the headline mechanic central everywhere, and build content that cannot be solved without it.** Nova 111 had easy combat that made the clever real-time kills optional, and no enemies that required them. (GMTK: "3 Lessons from a Real-time, Turn-based Game") Mechanics taught once and then not needed are forgotten: Time Cowboy's punch-heal was told, not onboarded, and respawns gave no reason to use it (IGC: "Time Cowboy is Everything I Love About Boomer Shooters").

**Signal importance by investment.** Mark of the Ninja stripped combat down so players understood fighting wasn't the focus. A feature's presence should match its importance. (GMTK: "How Game Designers Protect Players From Themselves")

**Adaptive counters stop one habit from winning.** MGS V puts helmets on guards after many headshots and floodlights if you always raid at night: not real learning, just threshold unlocks. (GMTK: "What Makes Good AI?"; GMTK: "The 100 Games That Taught Me Game Design")

### Degenerate strategies in roguelites (IGC: "October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies")

- **Definition:** allowed by the rules but deletes the challenge and the decisions. A broken build is fun because it is a transgression; if it happens every run, it becomes a toy.
- **Reliability is the key variable.** If the pieces are rare or the build doesn't always win, it's a clever plan, not a degenerate strategy.
- **Counter-design in content:** find the most common winning strategies in playtests and build enemies, bosses or encounters that pressure each one (Slay the Spire bosses that punish decks of many small cheap cards). Hide those counters among semi-random encounters.
- **Pool dilution:** unlock items gradually so early "best" strategies get rarer and new items tempt experimentation.
- **Wobble is healthy:** options needn't be equal; some usually good, some usually bad, but situationally different. Avoid a set you should always take.

### Pitfalls

- **Moving from discouraging to forcing.** Insta-fail on being spotted forces one style and removes exciting recoveries. (GMTK: "How Game Designers Protect Players From Themselves")
- **Negative loops that punish doing well.** They send mixed signals; hide them (RE4's dynamic difficulty) or make the counter-force a goal, not a penalty. (GMTK: "How Games Use Feedback Loops")
- **Rewarding the best players with power.** Devil May Cry's score-based currency helps those who need it least. Reward skill with harder challenges instead (Donkey Kong Country's KONG letters). (GMTK: "How Games Use Feedback Loops")
- **Scores that reward a boring exploit.** (GMTK: "Are Score Systems Still Relevant?")

---

## 5. Enemy design and rosters

### Principles

**Make enemies orthogonal: different in kind, not stronger variants.** Hitscan vs slow projectile vs melee vs charger vs tank. Each should demand a different player verb: hitscan pushes you to cover, fireballs to strafe, melee demons to back away. Then prioritising, positioning and resource spending are all tactical. Modern shooters where enemies are the same guy with more armour fail this. (GMTK: "What We Can Learn From DOOM")
- Doom 2016: the pinky is a bullfight (dodge, hit its rear), revenants fire missiles, cacodemons float close, summoners are priority targets. (GMTK: "Finding the Fun in FPS Campaigns")
- Epic Wizardry: one enemy moves toward you, one keeps away and fires spreads, one fires single shots. (IGC: "an actual wizard plays Epic Wizardry...")
- Vampire Survivors: varied speed and health with distinct looks let formations raise difficulty (slow tough ghosts mixed with easy ghouls). (IGC: "Why is Vampire Survivors RELAXING?...")

**Keep the cast small and legible.** Doom has about seven enemy types, so players can hold every behaviour in working memory. Bad North has six, each instantly legible by silhouette with a clear job (the brute-archer looks like a brute but carries a huge bow, so you learn its role seconds after being shot). The trade is breadth of content for depth of understanding. Theme can justify the small number (grounded Vikings feel complete with six; fantasy invites demands for goblins and wizards). (GMTK: "What We Can Learn From DOOM"; IGC: "Bad North (One More Run! ep01)"; IGC: "Turn-Based Monster Battling... 'Terra Dentium'")

**Give each enemy a one-sentence identity that no other enemy has.** Sakurai's test for Smash fighters: if you can't meaningfully distinguish a character from the others, cut it. Robin ("sword and magic with limited-use attacks") got in; Chrom (another swordsman) didn't. Apply the same filter to enemies. (GMTK: "How a Super Smash Bros. Fighter is Designed")

**Specialty enemies make a fight a puzzle; keep them common.** Fill the roster with generic fast zombies and combat becomes "blast whatever moves". Dead Space's exploders and infectors must die first, lurkers can be dodged. (GMTK: "The Design of Dead Space - Part 2"; GMTK: "The Design of Dead Space - Part 1")

**Make enemies interact with the player's core system.** Inventory Quest's best enemy does little damage but clogs your inventory with junk. Death Howl's rooted enemies gain block when hit; its frog pulls you. Dead Space's limbs are the weak point, so the player chooses what to cut (legs to slow, arms to disarm), and designers can build enemies with small, moving or hidden limbs. (IGC: "Dungeon Crawling, Auto-Battling, and Game Design Minimalism in 'Inventory Quest'"; IGC: "Death Howl [Demo] - First Impressions"; GMTK: "The Design of Dead Space - Part 1")

**Resistances are good if they force other moves, bad if they leave one answer.** God of War's brutes can't be parried, so you use something else. Doom Eternal's weapon-specific weak points create a single right move. Avoid enemies that can only be killed one way. (GMTK: "What Makes a Good Combat System?"; GMTK: "The 4 'P's of DOOM's Amazing Combat")

**Priority targets are good; mandatory-first targets are not.** A healer or summoner gives target priority. An enemy that *must* always die first (Eternal's Buff Totem, Archvile) is a rule, not a decision. (GMTK: "The 4 'P's of DOOM's Amazing Combat"; GMTK: "What Makes a Good Combat System?")

**Give each enemy a strength and a matching weakness, and plot them.** Plot enemies on axes such as damage vs attack speed, or range vs mobility. If they cluster, you have palette swaps. Aim for wide coverage of the possibility space. (GMTK: "What We Can Learn From DOOM")

**One enemy behaviour can set the rhythm of a whole fight.** Dead Space 2's stalkers hide behind cover and rush when they get a line, producing quiet tension that spikes into chaos. Rollerdrome keeps enemies mostly stationary so players build a mental map of threats. (GMTK: "The Design of Dead Space - Part 2"; GMTK: "You Should Play Rollerdrome")

**Build enemy difficulty gradients.** Dishonored 2's first clockwork soldier (sees behind, attacks every direction) was so overwhelming a simpler version was added for early encounters. (GMTK: "Dishonored 2 Devs Explain the Clockwork Mansion")

**Add systemic wrinkles between enemies.** Pain chance (hit an enemy mid-attack to interrupt it); infighting (lure one species into another); enemies in a line shielding each other; behavioural coupling (Halo's grunts panic when the elite dies, hunters go berserk when their partner dies). Kill-bounce interactions where destroyed enemies fly into you make success create new threats, which suits a hardcore audience. (GMTK: "What We Can Learn From DOOM"; IGC: "Bullet Hell Level and UI Design...")

**Make dead enemies useful.** Jam games turned corpses into platforms, ammo ghosts or time. (GMTK: "The Best Games from GMTK Game Jam 2017")

**Enemies can be the main character of a run-based game.** Distinctive monsters (Slay the Spire's slimes) stand for the whole game. Take a common enemy and give it one twist (a slime with many eyes). A strange alien ecosystem makes players study creatures, which is fun in itself: every creature an unknown beats slime-then-skeleton. Characterful designs between cute and cool (Metroid Prime, Shin Megami Tensei) delight because each encounter reveals a surprise. (IGC: "an actual wizard plays Epic Wizardry..."; IGC: "Alien Ecosystems, Emergent Gameplay, and Touching Balls [CleanFall Demo Highlights]"; IGC: "Into the Grid...")

**Mix familiar and new at roughly 70-80% familiar, 20-30% your own spin.** Generic fantasy enemies are comfortable but forgettable. Darkest Dungeon and FromSoftware reskin common enemy types so they feel new. (IGC: "This Game Needs FloorChicken")

**Keep a plain layer as contrast.** Voidigo's black-and-neon "void" enemies (like the Putty Patrol in Power Rangers) hold an absurd world together, supply a serious threat and make the zany enemies special. Constant spectacle becomes hard to savour; not every attack needs a bespoke animation. (IGC: "Voidigo (One More Run! ep03)")

**Fit enemies to the theme, not just to the difficulty curve.** Fort Frolic's plaster statues spawn where you aren't looking; spider splicers are heard before seen. Robo-Templar's crusading iconography implies purging disease, so robots fighting robots wastes the theme. Cute enemies that get beaten up can read as bullying unless the contrast between evil and cured states is big (Sonic frees animals from robots). Heavy gore plus goofy enemies doesn't gel. (GMTK: "Why We Remember Bioshock's Fort Frolic"; IGC: "Bullet Hell Level and UI Design..."; IGC: "Critters Too Cute to Kick?..."; IGC: "Clowns and Ghosts and Freaky Cameras!...")

**Don't make mini-boss-looking monsters into fodder, and don't make a boss a bigger copy of an earlier enemy.** Fade's first enemy looked special and then appeared four or five times as fodder. (IGC: "Indie Soulsborne 'Fade: The First Chapter'...")

**A hunter that flips the rules creates contrast.** Dead Space's regenerating hunter makes you run and hide; killing it at last is cathartic. But a persistent threat placed at the very end, after the player is over-powered, loses its menace: give it to the player while they're weak. (GMTK: "The Design of Dead Space - Part 1"; GMTK: "The Design of Dead Space - Part 2")

### Pac-Man's four ghosts (GMTK: "What Pac-Man Brought to Game Design | Design Icons")

A model for cheap, legible variety. Each ghost uses a different targeting rule in very simple code: one chases directly, one aims ahead of the player, one targets a point defined by another ghost's position, one flees when close. The result is unpredictable but learnable, and looks like coordinated teamwork (a pincer) without any coordination system. Apply it: before writing complex AI, ask whether giving each enemy type a different *target point* (where they want to be relative to the player) gets most of the variety.

### Techniques

- **Orthogonal-attribute graph** to spot redundancy (GMTK: "What We Can Learn From DOOM").
- **Rule of about seven** for a core roster (GMTK: "What We Can Learn From DOOM").
- **One-sentence identity per enemy, plus its strength and its drawback** (GMTK: "How a Super Smash Bros. Fighter is Designed").
- **Verb-forcing table:** list each enemy and the player verb it forces (strafe, close in, back off, prioritise, interrupt, parry, dodge-through). If two rows force the same verb, merge or change one.
- **Breadth-vs-depth reframe** (IGC: "Turn-Based Monster Battling... 'Terra Dentium'"): fewer, deeper units (Darkest Dungeon's 16 classes that develop over time) beat 150 similar ones.

### Pitfalls

- **Palette swaps and HP inflation.** Fix: differ in kind. (GMTK: "What We Can Learn From DOOM")
- **Shared sounds across species.** Fix: unique sound per enemy (Half-Life 2 does this well). (GMTK: "What We Can Learn From DOOM")
- **Same name for different enemies.** Kiloton used "Overseer" for enemies with different attacks. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")
- **One enemy repeated three rooms in a row.** (GMTK: "How Mega Man 11's Levels Do More With Less")
- **Enemies passing through walls the player can't.** It feels unfair. (IGC: "Alien Ecosystems... [CleanFall Demo Highlights]")

---

## 6. Telegraphs, readability and feedback

### Principles

**Telegraph every attack, longer for bigger attacks.** Use animation, sound or text. An untelegraphed screen-filling laser guarantees a first-time hit; that's tolerable only if death clearly teaches the cue. Wind-ups must read to both attacker and victim. Exaggerated anticipation and visual tells (glints) let the player react. (GMTK: "How Cuphead's Bosses (Try to) Kill You"; GMTK: "What Makes a Good Combat System?"; GMTK: "How a Super Smash Bros. Fighter is Designed")

**Reserve one visual language for danger.** Voidigo makes every enemy attack the same bright pink with spiky shapes, so the player's weapons can be as varied and colourful as you like and the screen stays readable at maximum saturation. With a strict, consistent danger colour you don't need to restrict character palettes. (IGC: "Voidigo (One More Run! ep03)")

**Make VFX do two jobs: look cool and inform.** Enemy projectiles in one colour, pulsing between yellow and white to rise in the visual hierarchy; timed bombs blinking faster near detonation; projectiles that grow from small and fade so they obscure less. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**Silhouette should predict behaviour.** Isaac and Hades enemies show what they do in their shape. Give each enemy a distinct silhouette, colour and sound so a room can be scanned at a glance. Don't add spikes that muddy a silhouette. Colour-coded vulnerability (coloured side vulnerable, silver side shielded) makes weak points readable. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)"; GMTK: "What We Can Learn From DOOM"; IGC: "Retro Boss Rush vs Game Design Doctor [Stream Highlights]")

**Use subtle animation tells to raise the skill ceiling without text.** Bad North's units tiptoe back when a landing boat is about to stun them; pikemen raise spears at an approaching boat. (IGC: "Bad North (One More Run! ep01)")

**The baseline fairness test: when hit, the player should know what they did wrong in the last few seconds.** Most deaths should feel like the player's fault, with danger visible well ahead. Where something is unavoidable (an enemy spawning on you), give a very prominent warning, and never a warning colour that blends into the level (red on a red level). (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)"; IGC: "an actual wizard plays Epic Wizardry..."; IGC: "Cosmic Outpost is a bug-blasting base-builder")

**The player should know they were hit without looking at the health bar.** Layer the feedback: heavy layered strike sounds, bigger VFX, enemy flinch and vocal reaction, player flinch and hurt sound. If a barrel makes a more impactful noise than the enemy, the enemy hit is wrong. (IGC: "Indie Soulsborne 'Fade: The First Chapter'...")

**Layer hit sounds: the weapon's impact plus a separate reaction from the target.** Spend sound effort where the core action is. (IGC: "Clowns and Ghosts and Freaky Cameras!...")

**A feature isn't finished until it has sound and in-world visual feedback,** not just a HUD bar. This also helps estimate a feature's real cost. Enemies that simply vanish when hit aren't good enough in an action game. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)"; IGC: "Thanks for 40k Subs!!!")

**Communicate armour, stun and state changes explicitly.** A depleting grey bar on a grey background isn't understood. Use high-visibility colour and a clear change when an enemy is stunned, and make it obvious what to do about it. Rare upgrade triggers and card effects need loud feedback when they fire. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)"; IGC: "Is 'Roguelike Blackjack' a Cursed Design Concept?...")

**Show state diegetically when you can.** Bad North shows squad health as the number of soldiers; buildings burn and blacken. Ball x Pit has no health bars; enemies get bloodier. (IGC: "Bad North (One More Run! ep01)"; IGC: "Ball x Pit (One More Run! ep04)")

**Under threat, warning text is two words at most.** Save longer text for safe moments. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**Keep the arena visually clear.** Decorations that look interactive but aren't (trees, mushrooms, grass) teach players to ignore or hunt; put scenery at the edges. Use line weight to signal interactivity: thick outlines on solid or interactive things, lighter lines on decoration. Let gore fade so enemies don't vanish into a gore pile. Important objects get higher internal contrast; floors are washed out. (IGC: "This Game Needs FloorChicken"; IGC: "Alien Ecosystems..."; IGC: "Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games)...")

**Distinguish characters from background by hue, not just value,** and start the game in a high-contrast area (Hades: red-and-black on green). Later areas can be murkier once players are invested. (IGC: "Let's Talk Game Design & Art!..."; IGC: "Alien Ecosystems...")

**Pick the camera for the fight.** Wide for many enemies and wide attacks; tighter for aiming; close only for deliberate one-on-one. A zoomed-out camera felt predatory; a close one made players back away from unseen hits. If a close camera must handle crowds, compensate: off-screen indicators, reduced aggression for off-screen enemies, lock-on, magnetic snapping. A tight camera locked on the player shows too little; pull back, or pull back as the player gets hurt. (GMTK: "The Challenge of Cameras"; IGC: "Clowns and Ghosts and Freaky Cameras!..."; IGC: "An Indie to Rival HADES?..."; IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

**Keep critical HUD out of corners and out of the aim zone.** Corners become dead zones on big screens. Put important timers (parry cooldown) near the centre; flash the border when a resource hits zero; use icons (hearts) for small countable resources rather than pixel numbers. Signal when a central ability's cooldown is ready (Bad North players only started using powers after several runs). (IGC: "This Game Needs FloorChicken"; IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)"; IGC: "Bullet Hell Level and UI Design..."; IGC: "Bad North (One More Run! ep01)")

**Decide how much information to reveal, on purpose.** Into the Breach shows every enemy intent, making combat a puzzle. Hiding outcomes makes play fast and suspenseful. But "hidden yet attainable" is the worst category: if a determined player can calculate it, they will, with spreadsheets and wikis. Either make it truly unknowable or show it. (GMTK: "Balatro's 'Cursed' Design Problem"; GMTK: "The 100 Games That Taught Me Game Design")

### The juice checklist (GMTK: "Secrets of Game Feel and Juice"; GMTK: "Forging God of War's Leviathan Axe")

On every hit and kill: screen shake, brief hit-pause, white flash on the enemy, knockback, a changed animation or a blood spray, a bassy, loud sound with slight randomisation, rising pitch for combos, big projectiles and explosions, persistent evidence (bodies and marks stay). God of War's axe adds a few frames where the axe sticks in the body before catching up, exaggerated enemy reactions, grunts, rumble, a visible curved return path, and different vibrations for throw, flight and catch. Double down on the core: a shooting game gets kick and fast fire; a jumping game gets a stable camera so landings read.

### Techniques

- **Squint test** (IGC: "Bullet Hell Level and UI Design..."): blur the screen. Can you still see threats, the player and pickups?
- **Palette-shift test** (IGC: "Let's Talk Game Design & Art!..."): cut floor, walls and characters onto separate layers, tint each differently and check legibility.
- **"Can I tell I got hit without the UI?" audit** (IGC: "Indie Soulsborne 'Fade'...").
- **Two-for-one VFX rule; border flash on empty resources** (IGC: "What Makes a Good Twin-Stick Shooter?").
- **Information hierarchy:** contrast, outline, colour and motion decide what players notice; draw each layer by its job, not by how it would really look (IGC: "an actual wizard plays Epic Wizardry...").

### Pitfalls

- **Contact deaths.** Dying from touching the boss feels self-inflicted rather than done to you. (IGC: "Retro Boss Rush vs Game Design Doctor [Stream Highlights]")
- **Blob melee.** Enemies with no collision or avoidance pile into an unreadable blob; make them spread out and take positions. Overwhelm is fine in a horde game, but the player must still feel in control. (IGC: "Does This Hack & Slash Make The Cut?...")
- **Ambush overuse.** Too many corner ambushes teach players to check every corner, and repeated scripted jump scares behind doors go dull. (IGC: "Indie Soulsborne 'Fade'..."; IGC: "Twisted Tower Demo First Impressions")
- **Rolls that snag on geometry.** Give rolls forgiving hitboxes so a cornered player can escape. (IGC: "Indie Soulsborne 'Fade'...")
- **Muted art direction hiding health.** Brown-on-brown health bars, grey-on-grey characters, purple-on-purple. (IGC: "Indie Soulsborne 'Fade'..."; IGC: "Let's Talk Game Design & Art!...")
- **Inconsistent rules for defensive tools.** A bomb that clears pink hazards but not orange ones without a visible reason. (IGC: "Bullet Hell Level and UI Design...")
- **Colour as the only distinguisher.** About 1 in 10 men have red-green colour blindness; add shape or pattern. (IGC: "I Playtest Your Games [Feb 2025 Discord Stream Highlights]")

---

## 7. Enemy AI

### Principles

**AI exists to create interesting play, not to be smart.** Uncharted 4's enemies spread out and move in mildly predictable ways so the player can sneak up. Perfectly optimal AI looks robotic, and AI that's too smart can leave the player idle. Chasing smartness for its own sake is a pitfall. (GMTK: "What Makes Good AI?"; GMTK: "The Genius AI Behind The Sims")

**Predictable action, unpredictable consequence.** Halo's grunts always flee when you sneak up, but where they flee to varies. Predictable doesn't mean easy: Spelunky's enemies are scripted but dangerous in groups and in combination with the level. Simple, predictable enemies are also a genre decision: Vampire Survivors needs them, and smart AI would break its calm. (GMTK: "What Makes Good AI?"; IGC: "Why is Vampire Survivors RELAXING?...")

**Perceived intelligence rises with durability and aggression, but aggression must fit the fantasy.** In a Halo test, the share of players who thought enemies were smart rose from 8% to 43% when enemies had more health and damage. Yet Doom 2016's hunting enemies made players back up, so they were told to hold ground and let the player push forward. Aggressive AI suits Alien: Isolation, not Batman. (GMTK: "What Makes Good AI?")

**Cheat invisibly in the player's favour.** Zero hit chance on the frame you pop out of cover; a cap on how many enemies shoot at once; enemies not turning around during predator sections; halved hearing when off-screen; reduced aggression for enemies the camera can't see. Bias the simulation toward what the player thinks the enemy should see or hear, not realism. (GMTK: "What Makes Good AI?"; GMTK: "How Stealth Game Guards See and Hear - School of Stealth Part 1"; GMTK: "The Challenge of Cameras")

**Show what the AI is thinking.** Barks, animation, posture (a lazing guard reads as weak, a weapon-raised guard as alert), last-seen ghosts. Distinct personalities (Pac-Man's ghosts) and noticing small things make AI seem smarter. Communicate every state change. (GMTK: "What Makes Good AI?"; GMTK: "How Stealth Game Guards See and Hear..."; GMTK: "How do Stealth Games Deal with Detection?...")

**Let AI use the game's systems.** Breath of the Wild's enemies pick up weapons, light clubs and kick bombs; BioShock's enemies head for health stations. This lets players exploit the AI indirectly. Let enemies react to more than the player (open doors, bodies, objects) so traps and distractions work. (GMTK: "What Makes Good AI?"; GMTK: "How Stealth Game Guards See and Hear...")

**Give the player tools that change enemies, not only remove them.** Hacking allegiance, decoys and releasing caged animals create more play than killing, which is the least systemic action. Rules must be consistent and universal (if one wooden thing burns, all do) or players stop experimenting. Watch for one reliable tool making clever play unnecessary (MGS V's silenced tranquilliser gun). (GMTK: "The Rise of the Systemic Game")

**React to the player.** Batman's guards grow frightened as you pick them off; Shadow of Mordor's orcs remember; MGS V counters your habits; Alien: Isolation unlocks new behaviours over time so it seems to learn. (GMTK: "What Makes Good AI?"; GMTK: "The 100 Games That Taught Me Game Design")

**Spread targeting.** If every enemy goes for the same target, results are all-or-nothing. Cosmic Outpost's bugs all attack one point, so either your guns cover it or you lose; spread targets across several points. The same applies to a melee crowd: give enemies different roles and positions. In co-op or with companions, make the AI target whoever would otherwise have nothing to do. (IGC: "Cosmic Outpost is a bug-blasting base-builder"; IGC: "Does This Hack & Slash Make The Cut?..."; GMTK: "Making It Takes Two's Best Level")

**Use graded states with recovery, not binary switches.** Stealth AI teaches a general lesson: idle, suspicious, alerted, combat, searching, back to a heightened idle. Gradual escalation with readable state gives a recoverable spectrum of mistakes. Limit alert spread to nearby enemies, or make spreading an interceptable act (an enemy runs to an alarm). Hitman 3's designers found instant-kill aggression too punishing and one target alerting all others ended missions at once, so they let guards stand down. (GMTK: "How do Stealth Games Deal with Detection? - School of Stealth Part 3"; GMTK: "The Year Stealth Games Got Serious"; GMTK: "Making Hitman 3's Best Level")

### AI architectures named in the sources

- **Finite state machine (Pac-Man):** chase, scatter, frightened. Distinct states are readable and form a rhythm; the scatter schedule shortens over the level. (GMTK: "What Pac-Man Brought to Game Design | Design Icons")
- **Utility AI (The Sims, XCOM):** list options, score each (advertised value x need multiplier x personality x distance), then pick randomly among the top few rather than the single best, so enemies feel alive and imperfect. Put the data on objects ("advertisements") so new content needs no new AI code. XCOM scores enemy tile choice on distance, flanking, cover and visibility. (GMTK: "The Genius AI Behind The Sims")
- **Goal-oriented action planning (F.E.A.R.):** give enemies a goal and let them build a plan from available actions, replanning as the world changes. Encounters feel organic. (GMTK: "Why Monolith Mattered")
- **Director (Left 4 Dead):** tracks each player's stress (damage taken, nearby kills), spawns waves, then goes quiet and adds pickups after peaks. (GMTK: "The 100 Games That Taught Me Game Design"; GMTK: "What Capcom Didn't Tell You About Resident Evil 4")
- **Nemesis-style memory (Shadow of Mordor/War):** log what the player does to each enemy (flee, wound, kill, be killed by), give non-death outcomes so enemies return, promote enemies who kill the player, define each enemy's identity first then make weapon, barks and mannerisms repeat it, keep dramatic events rare, and weight them toward enemies the player already knows. (GMTK: "How the Nemesis System Creates Stories"; GMTK: "Why Monolith Mattered")

### Pitfalls

- **Unpredictability that prevents planning.** (GMTK: "What Makes Good AI?")
- **Obviously dumb decisions that break immersion.** (GMTK: "What Makes Good AI?")
- **Being hit by something you couldn't see or hear.** (GMTK: "How Stealth Game Guards See and Hear...")
- **Every enemy rushing the same point, or a blob with no avoidance.** (IGC: "Cosmic Outpost..."; IGC: "Does This Hack & Slash Make The Cut?...")

---

## 8. Encounter design and pacing

### Principles

**An encounter is a combination of enemies plus a space.** Vary fights by mixing enemy types and arena shapes, not by adding more bodies. A small toolkit combined with architecture yields many setups. Relying on more enemies to make fights harder is a pitfall. (GMTK: "What We Can Learn From DOOM")

**Teach enemies one at a time, then combine them.** Dead Space introduces enemies singly in the first half, then mixes them endlessly in the second; variety comes from combinations, not new assets. Mega Man 11 introduces one or two signature mechanics per stage, weaves them with generic enemies, ramps complexity, then combines two mechanics the player already understands separately. (GMTK: "The Design of Dead Space - Part 1"; GMTK: "How Mega Man 11's Levels Do More With Less")

**Introduce each enemy in a safe context and demonstrate its threat first.** Half-Life 2 shows the barnacle eating something before you meet it, puts the grenade zombie behind bulletproof glass, and lets the environment teach the counter (explosive barrels nearby). Show, let the player try safely, then ramp. (GMTK: "Half-Life 2's Invisible Tutorial")

**Stage encounters in phases triggered by kills or health thresholds,** so the player isn't swamped at once but is punished for ignoring big threats. (GMTK: "The 4 'P's of DOOM's Amazing Combat")

**Design arenas for movement.** No cover system, multiple routes (ground, air, monkey bars), elevation. Verticality (double jump, quick mantling) multiplies the combinations of geometry and enemies. Cramped arenas reduce manoeuvring choices; room shape decides whether positioning matters. Rollerdrome wraps arenas in quarter-pipes so wandering off never loses the player. (GMTK: "The 4 'P's of DOOM's Amazing Combat"; GMTK: "Finding the Fun in FPS Campaigns"; GMTK: "The Design of Dead Space - Part 2"; GMTK: "You Should Play Rollerdrome")

**Give the player's best verb something to do in the arena.** A satisfying parry knockback invites hazards to knock enemies into (pools, fire). Death Howl's exploding plants reward positioning enemies in front of them; pushing enemies into water is the obvious hope. Environmental modifiers (sticky floors, dark rooms, zero-g, no oxygen) change how the same enemies feel. (IGC: "This Game Needs FloorChicken"; IGC: "Death Howl [Demo] - First Impressions"; GMTK: "The Design of Dead Space - Part 1")

**Disrupt the ideal fight on purpose.** Dark Souls constantly breaks the slow one-on-one duel with snipers, ambushes, thin walkways, traps and narrow corridors. (GMTK: "The World Design of Dark Souls | Boss Keys") Balance this against ambush overuse (section 6).

**Alternate pressure and relief.** Pac-Man's scatter phases are deliberate rest breaks; Left 4 Dead's director relaxes after peaks; Space Invaders uses a spiky staircase (harder, then eased at each new stage). Players can't sustain peak intensity, and tired players find later levels harder than the numbers say (Spelunky's second world is often the hardest). Constant pressure from the start, with shops inside combat, exhausts players: subdivide into rooms or zones where pressure stops once cleared (Isaac rooms, Hades chambers). Horror and any tension need quiet stretches to build against. (GMTK: "What Pac-Man Brought to Game Design | Design Icons"; GMTK: "The 100 Games That Taught Me Game Design"; IGC: "Tynan Sylvester - Designing Games..."; IGC: "An Indie to Rival HADES?..."; GMTK: "The Design of Dead Space - Part 2")

**Ramp within a level and across levels.** Pac-Man's ghosts speed up as dots run out and stop scattering; across levels, frightened time shortens. (GMTK: "What Pac-Man Brought to Game Design | Design Icons")

**Give two problems at once, introduced gradually.** A shoot-to-move game shines when two problems pressure the player simultaneously; Hovershot needed enemies in pairs and less empty travel. (IGC: "Thanks for 40k Subs!!!")

**Give each encounter a different type.** Fort Frolic's three targets: one hidden among statues, one a traditional battle, one a narrative trigger. (GMTK: "Why We Remember Bioshock's Fort Frolic")

**Randomise the small things if layouts are fixed.** Prey: Mooncrash randomises hazards, broken shortcuts, item and enemy placement and collapsed stairs over a known layout; familiarity plus surprise forces improvisation. (GMTK: "Wait, Didn't Arkane Already Make Deathloop?")

**Use one-level gimmicks and throw them away before they go stale.** Titanfall 2's time-travel level. Equally, don't introduce a mechanic as a one-room cameo, at the end of a level over a pit, or under high pressure. (GMTK: "Finding the Fun in FPS Campaigns"; GMTK: "How Mega Man 11's Levels Do More With Less")

**Give fights goals that structure decisions.** A "kill all enemies" counter is uninspiring when it means wandering a map, and worse as the last enemies get harder to find. Prefer verb-based goals (kick a gear into the machine). Give 2-3 competing tasks for moment-to-moment prioritisation (category quests, pickups placed high up, multiple bins). (IGC: "Clowns and Ghosts and Freaky Cameras!..."; IGC: "Critters Too Cute to Kick?..."; IGC: "Clean Twin (Indies Under the Knife)")

**Running past enemies can be allowed with a delayed cost.** In Dead Space they come back when you backtrack. (GMTK: "The Design of Dead Space - Part 1")

**Use a room-by-room beat table.** Mega Man 11's structure: introduce the gimmick, breather/checkpoint, optional "secret test" room that needs mastery, a mini-boss (revisited later with a twist), callbacks where a pattern from room 5 returns as help in room 14, finale. Reuse the stage mechanic in the boss. (GMTK: "How Mega Man 11's Levels Do More With Less")

### Onboarding combat

- **Let the player win early.** Keep difficulty low for at least the first 30 seconds; give an easy win in the first 2-3 minutes; bias a demo's first 5-10 minutes toward wins. A first boss that kills in three hits teaches nothing. Tutorial enemies should die in one or two hits. (IGC: "Thanks for 40k Subs!!!"; IGC: "an actual wizard plays Epic Wizardry..."; IGC: "Clowns and Ghosts and Freaky Cameras!..."; IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")
- **When a new area brings new enemies, start with a short easy level** so learning has its own space. (IGC: "an actual wizard plays Epic Wizardry...")
- **Show enemy variety early,** so players learn behaviours (the one that charges, the big one with the rare spin you stay away from). (IGC: "Let's Talk Game Design & Art!..."; IGC: "Indie Soulsborne 'Fade'...")
- **Early waves shouldn't overwhelm:** show horde play from the start but not as a death trap on the first attempt. (IGC: "This Game Needs FloorChicken")
- **Onboard, don't just tell:** structure play so the mechanic is needed repeatedly. (IGC: "Time Cowboy...")

### Pitfalls

- **Intensity from 11 to zero.** Collectible and platforming stretches with no enemies when the game sells run-and-gun. (GMTK: "Finding the Fun in FPS Campaigns")
- **Hyperactive pacing with no rest.** Dead Space 2 had great variety but no dread. (GMTK: "The Design of Dead Space - Part 2")
- **Purpose-free arenas.** Combat and stealth systems work best in purpose-built spaces, not random rooftops with dozens of thugs. (GMTK: "Batman Arkham Knight and the Scourge of Scale")
- **Difficulty tiers by stat inflation.** Higher tiers should be different attacks and layouts. (IGC: "What Makes a Good Twin-Stick Shooter? (Kiloton Playtest)")

---

## 9. Boss design

### Principles

**A boss tests the skill the game has been teaching, with a twist.** Wispy Dreams' first boss fires clouds you must kick back, so the kick (the core verb) is the answer. Mega Man reuses the stage's mechanic in its boss. (IGC: "Critters Too Cute to Kick?..."; GMTK: "How Mega Man 11's Levels Do More With Less")

**Make the boss attack the core system.** For every boss ask which part of the core mechanic it makes the player use differently. Inventory Quest's player is the inventory manager, so bosses should attack the inventory: slime blobs that spread across slots, items knocked out, eggs that fill slots. Each boss then becomes a new puzzle, not a stat block. (IGC: "Dungeon Crawling, Auto-Battling, and Game Design Minimalism in 'Inventory Quest'")

**Never remove the core decision in a boss fight.** Epic Wizardry's boss stops weapons cycling by pickup, which strips the player's main decision and their agency. A boss that wins on one lucky roll while the player waits feels like a slot machine. (IGC: "an actual wizard plays Epic Wizardry..."; IGC: "Dungeon Crawling... 'Inventory Quest'")

**Attacks should make the player move and use several verbs** (run, jump, dash, parry), not stand and shoot. Give each boss a different required behaviour. (GMTK: "How Cuphead's Bosses (Try to) Kill You"; IGC: "Retro Boss Rush vs Game Design Doctor [Stream Highlights]")

**Keep patterns predictable but timing uncertain.** Cuphead's mice always come in fours, never threes, so players learn and feel clever, while timing and position still need reactions. Rhythmic, predictable attacks (shockwaves at predictable times) produce skill fights without randomness. (GMTK: "How Cuphead's Bosses (Try to) Kill You"; IGC: "Retro Boss Rush vs Game Design Doctor [Stream Highlights]")

**Balance memory, reaction and execution.** A pure-memory boss (Super Meat Boy's Little Horn) tips the balance. Testing memory is poor form in a game about reactions and positioning. (GMTK: "How Cuphead's Bosses (Try to) Kill You"; IGC: "an actual wizard plays Epic Wizardry...")

**Escalate by layering, not just speeding up.** Add patterns, environmental pushes (fans, jets, moving platforms) and adds (soldiers, a shotgunner) that invalidate previous safe zones. (GMTK: "How Cuphead's Bosses (Try to) Kill You")

**Use phases that change the set-up rather than padding health.** Phases lengthen fights, give milestones, add surprise and raise stakes. Avoid giant health sponges where the player feels they merely outlasted the boss. The best fights are those where the boss won't die unless you use your mastery. Scale difficulty by damage, not health. (GMTK: "How Cuphead's Bosses (Try to) Kill You"; IGC: "Twisted Tower Demo First Impressions")

**Vary projectile paths** (straight, arc, boomerang, split, zigzag, sine, aimed, homing) and scale difficulty with speed and size. (GMTK: "How Cuphead's Bosses (Try to) Kill You")

**Randomise sub-patterns or sub-bosses from a pool** so each attempt has something new to learn. (GMTK: "How Cuphead's Bosses (Try to) Kill You")

**Show the player how close victory is.** A clear boss health bar, readable weak points (colour for vulnerable, silver for shielded), and no "random" endings. If the boss looks invulnerable, the player doesn't know what to shoot. Voidigo's health bar is locked in segments unlocked by stomping beacons around the level, which forces roaming but was called contrived. (IGC: "Does This Hack & Slash Make The Cut?..."; IGC: "Retro Boss Rush vs Game Design Doctor..."; IGC: "Bullet Hell Level and UI Design..."; IGC: "Voidigo (One More Run! ep03)")

**Give failure levers.** A failure-heavy game needs enough levers that players feel they're learning, not being told they suck. Treat each boss as a puzzle. Silksong's Last Judge was criticised for having too few counter-measures, while later bosses reward preparation. (IGC: "Retro Boss Rush vs Game Design Doctor..."; GMTK: "The World Design of Hollow Knight: Silksong")

**Foreshadow the boss so preparation becomes a meta layer.** "I'm facing the lich, so I need high strength." Hint at it early, or give the player things to do during the fight. Slay the Spire showing the act boss on the map, so the whole act becomes preparation, is a familiar example (general knowledge). (IGC: "Dungeon Crawling... 'Inventory Quest'")

**Let a boss counter the dominant build.** Slay the Spire bosses punish decks of many small cheap cards. (IGC: "October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies")

**Be kind early: short bosses and frequent checkpoints in the opening.** Players not yet attached quit fast. A good long boss belongs later. (IGC: "Bullet Hell Level and UI Design..."; IGC: "Clowns and Ghosts and Freaky Cameras!...")

**Don't make a blocking boss the only path.** Give stuck players somewhere else to go, power to find, helpers, or a skip (Silksong's Flea Caravan removes a fight; Elden Ring requires 12 of 150+ bosses). (GMTK: "The World Design of Hollow Knight: Silksong"; GMTK: "What's The Point Of Hard Games, Anyway?"; GMTK: "The World Design of Elden Ring")

**Let boss order be a choice with consequences.** Mega Man's stage select gives boss weapons that counter other bosses; Zelda's final boss can be open from the start, with everything you do preparing you for him. (GMTK: "The 100 Games That Taught Me Game Design")

**Give a boss a personality that shapes the whole fight.** Fort Frolic is a portrait of one antagonist: setting, enemies, objectives and audio all express him. Its climax inverts expectations with enemies that have almost no health, so the fight becomes a choreographed dance. Voidigo's Alan Glube is built wholly around a computer motif. (GMTK: "Why We Remember Bioshock's Fort Frolic"; IGC: "Voidigo (One More Run! ep03)")

**A boss that roams the level changes the structure.** Voidigo's boss wanders and must be hunted, so the player fights while exploring. (IGC: "Voidigo (One More Run! ep03)")

**Don't let a throw-in enemy accidentally grow into a boss.** (GMTK: "Making It Takes Two's Best Level")

### Cuphead telegraph rule (GMTK: "How Cuphead's Bosses (Try to) Kill You")

Telegraph length should scale with the attack's size and damage. An unavoidable first-time hit is acceptable only if the player has the health to survive it and the cue is clear enough to learn from.

### Pitfalls

- **Health sponges.** (GMTK: "How Cuphead's Bosses (Try to) Kill You")
- **Bosses that are bigger copies of earlier enemies.** (IGC: "Indie Soulsborne 'Fade'...")
- **Untelegraphed, screen-filling attacks with low player health.** (GMTK: "How Cuphead's Bosses (Try to) Kill You")
- **Contact damage as a major killer.** (IGC: "Retro Boss Rush vs Game Design Doctor...")
- **Long run-backs to the boss after each death, random unreadable patterns, adds that clutter safe spots.** These are the main sources of "BS" in hard games. (GMTK: "What's The Point Of Hard Games, Anyway?")
- **A first boss tuned like a mid-game boss.** (IGC: "Clowns and Ghosts and Freaky Cameras!...")

---

## 10. Difficulty, fairness and the power fantasy

### Principles

**Difficulty is a toolbox, not a dial.** Its tools include damage, checkpoints, run-backs, resource loss, boss patterns and enemy spawns. Choose difficulty for a reason: catharsis from overcoming hardship, alignment with theme, or forcing intended play. (GMTK: "What's The Point Of Hard Games, Anyway?")

**The fairness checklist.** Can the player see how to improve? Feel themselves improving? Blame their own mistakes? Retry quickly? If yes, they stay in the challenge zone for a long time. (GMTK: "What's The Point Of Hard Games, Anyway?") Failure the player can attribute to their own spacing, timing or composition makes them return. Make sure the game gave them the information first. (IGC: "Bad North (One More Run! ep01)"; IGC: "Cosmic Outpost...")

**Decide whether the power fantasy is given or earned.** Arkham's auto-snapping combat hands it over and can feel patronising; Doom Eternal makes you earn it, which is more satisfying but excludes some players. Prime expectations accordingly: don't present the player as the best hero from minute one if they must earn power. Let the power fantasy grow as the player does. (GMTK: "Who Gets to be Awesome in Games?"; GMTK: "Does Spidey's Web-Swinging 'Make You Feel Like Spider-Man'?")

**Separate complexity options from challenge options.** Difficulty sliders don't reduce the number of buttons to remember; assists do (bigger parry windows, optional counter indicators, auto-combo). Tie assists to small reward reductions to nudge players off them. (GMTK: "Who Gets to be Awesome in Games?")

**Hidden dynamic difficulty works only if hidden.** Resident Evil 4 adjusts enemy damage, aggression, rush timing, drop quality and even enemy count based on performance. Visible help offends experts and mocks strugglers, and visible DDA invites deliberate failure. The alternative is player-chosen risk: bet on a difficulty for a bigger payout. (GMTK: "What Capcom Didn't Tell You About Resident Evil 4")

**Per-run difficulty choice suits short runs,** with gently scaling rewards so the choice doesn't punish. Bad North's "learning" toggle (level restarts) let players experiment before the harsh mode. (IGC: "Voidigo (One More Run! ep03)"; IGC: "Bad North (One More Run! ep01)")

**Losing should be quick, fun and dramatic.** People don't mind losing; they hate games that take a long time to lose. Avoid the "Monopoly problem" of an unwinnable but unquittable run: give recovery mechanics or let failure resolve fast. Content variety and humour make dying show something new. Design funny ways to fail. Make defeat a big, characterful beat rather than a text screen. (IGC: "Bad North (One More Run! ep01)"; IGC: "Voidigo (One More Run! ep03)"; IGC: "Is 'Roguelike Blackjack' a Cursed Design Concept?..."; IGC: "I Think I Broke Hexagod?...")

**Failure should sting, but not enough to stop risk-taking.** Give risk a three-way outcome that always makes a story: full success, partial failure, full failure. (GMTK: "Is The Swindle the First Great Heist Game?")

**Aesthetics signal difficulty.** Cute art, soft music and rounded fonts read as relaxed; a polished pretty game isn't expected to be a rage game. Match presentation to difficulty, or subvert it deliberately. (IGC: "I Think I Broke Hexagod?..."; IGC: "Thanks for 40k Subs!!!")

**Check that a demo has peril.** If a skilled player who's poor at shooters never dies, there's no peril. (IGC: "Twisted Tower Demo First Impressions")

**Diegetic difficulty is understood instantly.** Tetris's stack and Snake's tail make the cause of difficulty visible. (GMTK: "The 100 Games That Taught Me Game Design")

### Pitfalls

- **Making it hard with spikes and full resets.** (GMTK: "What's The Point Of Hard Games, Anyway?")
- **Designing difficulty around your own mastery.** (IGC: "Thanks for 40k Subs!!!")
- **Unclear early deaths:** the player can't tell if they're weak or the game is hard. (IGC: "Death Howl [Demo] - First Impressions")
- **Sanding off everything interesting in response to complaints.** Resident Evil 3's Nemesis was reduced after Mr. X complaints and critics found it neutered. Identify the problem, not the proposed fix: perhaps the Marauder's issue is onboarding, not the enemy. (GMTK: "Should Designers Listen to Negative Feedback?")

---

## 11. Balancing options (moves, weapons, builds)

### Principles

**Balance means many distinct options that are all viable, not identical options.** Sniper vs shotgun is a more exciting choice than two assault rifles. Use a power budget: advantages cost budget, drawbacks refund it. (GMTK: "How Games Get Balanced")

**Every option counters something and is countered by something.** Rock-paper-scissors triangles are the cheap starting framework. Hard counters fully negate; soft counters give an edge and keep outcomes uncertain. Make counters fuzzy and proportional (marines usually beat hydralisks, but mass overturns it). (GMTK: "How Games Get Balanced"; IGC: "Tynan Sylvester - Designing Games...")

**Hands vs throws.** "Hands" are locked in before play (character, starting weapon); "throws" are chosen during play (moves, attacks). Throws should be unbalanced against each other so play has back-and-forth; hands must be balanced, so each needs access to every kind of throw (a character who can't block is unusable). (GMTK: "How Games Get Balanced")

**Find the one knob that matters.** Halo 3's sniper: change only time between shots (0.5 to 0.7 s), since range, damage and one-shot kill define the weapon. Dying Light's "weapons break too fast" was really "too many hits per zombie", so enemy health was lowered. Make big changes ("double it or halve it"), not 5% nerfs. (GMTK: "How Game Designers Solved These 11 Problems"; GMTK: "How Games Get Balanced")

**Buff counters instead of nerfing the dominant option.** Buffs are better received. (GMTK: "How Games Get Balanced")

**Raw win rate misleads.** Look at match-ups, win rate by skill level and pick rate (a balanced but unfun option just goes unpicked: Overwatch's Symmetra was redesigned). For a roguelite: which items did winners hold, what did early deaths pick. (GMTK: "How Games Get Balanced"; IGC: "October Patreon Q&A 1/3...")

**Every playable character should change how you play.** Give each a deliberately awkward or rule-breaking way to play, not a straight improvement (Voidigo's character who aims and takes damage with different sticks; Ball x Pit's pierce character or paddle shield). Unlocks with drawbacks act as new modes (Cult of the Lamb fleeces, FTL ships). A tank in a single-player game has little appeal as a first reward. (IGC: "Voidigo (One More Run! ep03)"; IGC: "Ball x Pit (One More Run! ep04)"; IGC: "Dungeon Crawling... 'Inventory Quest'"; IGC: "Does This Hack & Slash Make The Cut?...")

**Combat upgrades should add a toy, not a number.** A triple-shot gun or grapple beats a stat bump. Upgrades you'll eventually get anyway, in any order, aren't a choice. Rare upgrades work best when they change a rule. Passive upgrades that trigger off the few verbs the player has (jump, reload, melee hit) let few actions support many builds. (IGC: "Twisted Tower Demo First Impressions"; IGC: "Voidigo (One More Run! ep03)"; IGC: "This Game Needs FloorChicken")

### Pitfalls

- **Balancing into mediocrity** by limiting every advantage. (GMTK: "How Games Get Balanced"; GMTK: "How a Super Smash Bros. Fighter is Designed")
- **An obviously best pick** (more aces in blackjack). Choices then come from the maths, not the player's plan. (IGC: "Is 'Roguelike Blackjack' a Cursed Design Concept?...")
- **Fixing the symptom.** (GMTK: "How Game Designers Solved These 11 Problems")
- **Options that are all equally viable and indistinct,** so choice is irrelevant (Watch Dogs: Legion operatives). (GMTK: "How Watch Dogs: Legion Generates Infinite Londoners")

---

## Applying this to an action roguelite

These implications are aimed at a 3D action roguelite built around a small player kit (for example a gun plus a melee weapon), short runs, room-based encounters and a few bosses.

1. **Write the 4 Ps for your game before building enemies.** For each of priority, preference, preservation and position, name the mechanic that keeps it live. If preservation is "health pickups on a timer" and position is "anywhere is fine", the fight will collapse to dash-and-shoot. The playtest complaint "I can just dash and ignore the resources" is exactly a dead preservation question plus an over-safe defence.

2. **Make the resource loop pull the player in, not let them opt out.** If a gun has scarce ammo and melee refills it, check it with the lazy-player test: can the player dash around, plink with the gun and never melee? If yes, the loop is decorative. Fixes from the sources: pickups dropped on the floor mid-fight and not vacuumed (Hades), kills or melee hits as the main tap (Doom, Hyper Light Drifter), enemy shields that regenerate unless burst in a window (Kiloton), a dodge whose best use is at the last moment and that pays out (Rollerdrome), Bloodborne-style rally where lost health can be won back only by hitting back. The resource must be something the player feels missing within seconds, not minutes.

3. **Cap and cost the dash.** Long invulnerability on a spammable dodge lets players cheese the busiest moments (Voidigo). Give the dodge recovery, a cooldown or a resource, and make a *risky* timing of it the rewarding one.

4. **Build a roster of about six or seven enemies, each forcing a different verb.** Use a verb-forcing table: one makes you close in (shielded until meleed), one makes you back off (melee rusher), one makes you strafe (slow projectiles), one is a priority target (support or summoner), one punishes standing still (area denial), one tests the dodge timing (fast committed lunge), and one creates resource tension (drops the thing you need but is dangerous to reach). Plot them on two axes and kill any that cluster. Each gets a one-sentence identity, a silhouette that predicts behaviour, a unique sound and one strength-plus-drawback pair.

5. **Every enemy should touch the core loop.** Ask of each: how does it interact with ammo, melee refill, the dash, or the arena? An enemy that only has more HP is a palette swap. The best specials attack the core system (an enemy that steals or pollutes the player's resource, one that is immune to the gun but staggered by melee, one whose corpse becomes a hazard or a pickup). Avoid making any enemy killable only one way.

6. **Encounters are combinations plus spaces.** Introduce each enemy alone in a safe context, then mix two known enemies, then add an arena twist (hazards to knock enemies into, height, a modifier). Trigger waves by kills or thresholds so ignoring the big threat is punished. Stop pressure between rooms. Run a beat table across a biome: introduction, mix, breather, optional mastery test, mini-boss, callback, boss.

7. **Use a single reserved danger language.** In 3D at speed, one colour and shape language for all enemy attacks (and a separate one for the player) is cheaper and clearer than per-enemy palettes. Pair every attack with an anticipation pose and a sound cue; scale telegraph length to the attack's damage. Use the squint test on screenshots and the "did I know what hit me" test on every death in playtests.

8. **Spend on feel before content.** Hit-pause, flash, knockback, layered impact sound and enemy reaction on every melee hit; recoil and bassy sound on every shot. Test the kit in a grey-box room against one dummy enemy before building a level. If hitting a dummy isn't fun, more enemies won't help.

9. **Bosses: one per biome, each an exam on the core loop with a twist that attacks it.** For each boss write: what skill it tests, which part of the core system it attacks (for example a boss that forces melee by shielding against the gun, or one that floods the arena with resource-draining adds), its 3-5 attacks with telegraphs, how phases change the set-up (not just HP), and how the player sees progress. Keep the core decision alive throughout. Avoid health sponges and contact deaths. Make the first boss short and winnable on a first or second try.

10. **Let bosses counter dominant builds, and foreshadow them.** If playtests show one build always wins, make a boss or elite that pressures it, and show the boss early in the biome so preparation becomes part of the run.

11. **Pressure without a countdown.** If dawdling or kiting needs discouraging, prefer escalation (the room gets harder or stranger the longer it lasts), expiring opportunities (a reward that decays) or rewards for speed over a hard fail timer.

12. **Upgrades should change how combat plays.** Triggers off the player's few verbs ("on melee hit", "on perfect dodge", "on reload") produce many builds from a small kit. A +10% damage node is a choice but not an interesting one.

13. **Make losing quick and characterful.** A run that's clearly lost should end fast or offer a recovery route; the death moment should be a beat, not a text box.

---

## Where the sources disagree or it depends

- **Aggressive AI vs held ground.** Higher durability and aggression make enemies feel smarter (Halo), but Doom 2016 had enemies hold ground so the *player* pushes forward, and Vampire Survivors needs dumb, predictable enemies. Choose aggression to fit the fantasy: does the player push, or get pushed? (GMTK: "What Makes Good AI?"; IGC: "Why is Vampire Survivors RELAXING?...")
- **Scarcity: tension vs attention.** Scarce ammo makes every shot count (Resident Evil, Dead Space 1), but Doom Eternal shows scarcity so strict it crowds out the other three Ps. The right level depends on whether the game is about dread or about flow.
- **Parry.** GMTK treats parry as a great tool that needs limits; Joe (IGC) personally dislikes twitchy parries, especially on mouse, and insists a parry must read animation rather than proximity.
- **Information: show or hide.** Into the Breach and Slay the Spire show enemy intent and become puzzles; hidden information creates suspense and fear (Alien: Isolation). But Balatro shows that hiding calculable information just moves the work to spreadsheets. In real-time combat, telegraphs are a form of showing intent; the question is how far ahead.
- **Constant pressure vs downtime.** Vampire Survivors and Dynasty Warriors use intentional, constant overwhelm; Joe argues most action roguelites need cleared-room downtime or they exhaust players. It depends on whether the player's task is low-load (steer only) or high-load (aim, dodge, manage resources).
- **Difficulty: hidden DDA vs player choice.** RE4's hidden adjustment keeps flow and dignity; Voidigo and Bad North let players pick difficulty per run or a learning mode. Hidden DDA can feel like a cheat if discovered; visible choice can be ignored by players who'd benefit.
- **Rewarding skill with power vs with challenge.** Score currencies that buy power help those who need it least (Devil May Cry), but rewards are also what make players try deep play (Hades-style resource drops, Bloodborne rally). Moment-to-moment rewards for good play are fine; long-term power for good play snowballs.
- **Randomness in boss patterns.** Cuphead randomises sub-bosses to keep attempts fresh; GMTK's hard-games video lists random, unpredictable boss patterns as BS. The difference is input vs output: random *which pattern* with a clear telegraph is learnable; random *whether you get hit* is not.
- **Weak points.** Dead Space's limb system makes weak points a choice; Doom Eternal's weapon-specific weak points create a single right answer. A weak point should open options, not prescribe one.
- **Familiar vs strange enemies.** One source says 70-80% familiar enemies is comfortable; another says an alien ecosystem where every creature is an unknown is the fun. A strong theme can carry strangeness; a weak one needs familiar anchors.
- **Feedback chasing.** Listen to complaints to find problems, but the Marauder and Nemesis cases show that sanding off what's hard can neuter what's distinctive. Sometimes the fix is onboarding.

---

## Questions to ask of any design

1. Which of the 4 Ps (priority, preference, preservation, position) does this fight keep live, and which has collapsed?
2. What is the lazy, safe, boring way to win this encounter, and what makes it worse than the fun way?
3. Is there anything that would make the player do something other than what they're doing now?
4. Where do health, ammo and other resources come from? Do those taps sit in the danger, or can the player opt out?
5. Does each move have a niche no other move fills, and a cost that matches its strength?
6. Can you write a one-sentence identity for every enemy that no other enemy shares?
7. Which player verb does each enemy force? Do two enemies force the same one?
8. Does any enemy have only one way to be killed, or demand to always be killed first?
9. Does every enemy interact with the core loop, or does it just have more HP?
10. Can the player read every attack's wind-up, and does telegraph length scale with damage?
11. Is there a single reserved visual language for danger, and does it pass the squint test?
12. After any hit, can the player say what they did wrong in the last few seconds without looking at the HUD?
13. Does every hit have layered sound, a flash, hit-pause and an enemy reaction?
14. How does the AI cheat in the player's favour, and how does it show what it's thinking?
15. Is the encounter a new combination of known enemies and space, or just more bodies?
16. Where does pressure stop so the player can breathe?
17. What skill does this boss test, and which part of the core system does it attack?
18. Does the boss keep the core decision alive, and can the player see how close they are to winning?
19. Do boss phases change the set-up, or just add HP?
20. Is the first win available within the first few minutes, and the first boss short?
21. If one build or tactic always wins in playtests, which enemy or boss counters it?
22. Do upgrades change how combat plays, or only the numbers?
23. When the player loses, is it quick, clearly their fault and a memorable moment?

---

## Sources

- GMTK: The World Design of Hollow Knight: Silksong (https://youtu.be/l7xXW0EbK4g)
- GMTK: What's The Point Of Hard Games, Anyway? (https://youtu.be/Ip5pYl-MuYs)
- GMTK: Why Monolith Mattered (https://youtu.be/qywq_1GVIGI)
- GMTK: How a Super Smash Bros. Fighter is Designed (https://youtu.be/_TjTBE9ii8k)
- GMTK: The 100 Games That Taught Me Game Design (https://youtu.be/gWNXGfXOrro)
- GMTK: Balatro's 'Cursed' Design Problem (https://youtu.be/zk3S3o1qOHo)
- GMTK: The Genius AI Behind The Sims (https://youtu.be/9gf2MT-IOsg)
- GMTK: How To Think Like A Game Designer (https://youtu.be/iIOIT3dCy5w)
- GMTK: The World Design of Elden Ring (https://youtu.be/LvnlvB9n6ic)
- GMTK: You Should Play Rollerdrome (https://youtu.be/xDsJgB3uzPM)
- GMTK: How Game Designers Solved These 11 Problems (https://youtu.be/rJZyPdYIbZI)
- GMTK: Making Hitman 3's Best Level (https://youtu.be/lfJ-vGXX9ag)
- GMTK: How Video Game Economies are Designed (https://youtu.be/Zrf1cou_yVo)
- GMTK: Wait, Didn't Arkane Already Make Deathloop? (https://youtu.be/UXQ6uBw2ycU)
- GMTK: Making It Takes Two's Best Level (https://youtu.be/QbMF1nCiIkQ)
- GMTK: Dishonored 2 Devs Explain the Clockwork Mansion (https://youtu.be/JIZTk4QRRFE)
- GMTK: How the Nemesis System Creates Stories (https://youtu.be/Lm_AzK27mZY)
- GMTK: How Watch Dogs: Legion Generates Infinite Londoners (https://youtu.be/oYUZp4I3ksE)
- GMTK: Who Gets to be Awesome in Games? (https://youtu.be/XSvclSkmdyY)
- GMTK: How do Stealth Games Deal with Detection? - School of Stealth Part 3 (https://youtu.be/uF6c8KJuuEk)
- GMTK: Should Designers Listen to Negative Feedback? (https://youtu.be/P05ONfLOqmY)
- GMTK: The 4 "P"s of DOOM's Amazing Combat (https://youtu.be/I9ZsFT_eqXY)
- GMTK: How Stealth Game Guards See and Hear - School of Stealth Part 1 (https://youtu.be/Ay-5g36oFfc)
- GMTK: What Pac-Man Brought to Game Design | Design Icons (https://youtu.be/S4RHbnBkyh0)
- GMTK: The Challenge of Cameras (https://youtu.be/bHdi5Ar8GXw)
- GMTK: How Games Get Balanced (https://youtu.be/WXQzdXPTb2A)
- GMTK: The Year Stealth Games Got Serious (https://youtu.be/Iz-XTR3pwrE)
- GMTK: How Mega Man 11's Levels Do More With Less (https://youtu.be/nYxHMZX6lN8)
- GMTK: Does Spidey's Web-Swinging 'Make You Feel Like Spider-Man'? (https://youtu.be/DKSpE2PGJjI)
- GMTK: Forging God of War's Leviathan Axe (https://youtu.be/vwbz9gxoQFg)
- GMTK: Are Score Systems Still Relevant? (https://youtu.be/K6y9PJipfpk)
- GMTK: What Makes a Good Combat System? (https://youtu.be/8X4fx-YncqA)
- GMTK: The World Design of Dark Souls | Boss Keys (https://youtu.be/QhWdBhc3Wjc)
- GMTK: The Rise of the Systemic Game (https://youtu.be/SnpAAX9CkIc)
- GMTK: How Games Use Feedback Loops (https://youtu.be/H4kbJObhcHw)
- GMTK: How Cuphead's Bosses (Try to) Kill You (https://youtu.be/F8T6Ul4aHTI)
- GMTK: Three Other Approaches to Turn Timers | GMTK Extra (https://youtu.be/QAVf7rb0IwM)
- GMTK: How Game Designers Protect Players From Themselves (https://youtu.be/7L8vAGGitr8)
- GMTK: The Best Games from GMTK Game Jam 2017 (https://youtu.be/yDmjt-UfybM)
- GMTK: What Makes Good AI? (https://youtu.be/9bbhJi0NBkk)
- GMTK: The Design of Dead Space - Part 3 (https://youtu.be/edcBLDNR2Ig)
- GMTK: The Design of Dead Space - Part 2 (https://youtu.be/A1x6Jy2CYNo)
- GMTK: The Design of Dead Space - Part 1 (https://youtu.be/m5A0qttazXo)
- GMTK: Finding the Fun in FPS Campaigns (https://youtu.be/-Bx5t0baXhc)
- GMTK: Why We Remember Bioshock's Fort Frolic (https://youtu.be/AffpO05p4V8)
- GMTK: How Games Do Health (https://youtu.be/4AEKbBF3URE)
- GMTK: Depth, Mastery, and Vanquish (https://youtu.be/IG8LVpuzYls)
- GMTK: What We Can Learn From DOOM (https://youtu.be/yuOObGjCA7Q)
- GMTK: 5 Bits of Good Game Design from 2015 (https://youtu.be/c5EcpT3O0r8)
- GMTK: Climbing in Games (https://youtu.be/lQRr3pXxsGo)
- GMTK: 3 Lessons from a Real-time, Turn-based Game (https://youtu.be/1ythOI5yEqw)
- GMTK: Is The Swindle the First Great Heist Game? (https://youtu.be/cUbyNJKsi7E)
- GMTK: Batman Arkham Knight and the Scourge of Scale (https://youtu.be/Kvbnc-7Y0fE)
- GMTK: What Capcom Didn't Tell You About Resident Evil 4 (https://youtu.be/zFv6KAdQ5SE)
- GMTK: Secrets of Game Feel and Juice (https://youtu.be/216_5nu4aVQ)
- GMTK: Half-Life 2's Invisible Tutorial (https://youtu.be/MMggqenxuZc)
- IGC: October Patreon Q&A 1/3: Counter-Design for Degenerate Strategies (https://youtu.be/-DRkCe-6eYY)
- IGC: Ball x Pit (One More Run! ep04) (https://youtu.be/oLIDHoEVriE)
- IGC: Voidigo (One More Run! ep03) (https://youtu.be/YHGZC0tX3Tg)
- IGC: Thanks for 40k Subs!!! [and here are this week's playtests] (https://youtu.be/UFb3GEsOPr0)
- IGC: Bad North (One More Run! ep01) (https://youtu.be/KtofceAFIVc)
- IGC: Tynan Sylvester - Designing Games, A Guide to Engineering Experiences (GDL ep07) (https://youtu.be/RFSxLRBht14)
- IGC: Doc's Recommendations December 2025 (https://youtu.be/dSfGxVIS2Fs)
- IGC: Clowns and Ghosts and Freaky Cameras! [IUTK Dec 18th] (https://youtu.be/6JkczRxclog)
- IGC: Time Cowboy is Everything I Love About Boomer Shooters (https://youtu.be/_kyxiTN3ajc)
- IGC: Retro Boss Rush vs Game Design Doctor [Stream Highlights] (https://youtu.be/TbClC5MjM_o)
- IGC: Alien Ecosystems, Emergent Gameplay, and Touching Balls [CleanFall Demo Highlights] (https://youtu.be/rnI2dBzMLMk)
- IGC: Let's Talk Game Design & Art! (w/ 4 Dark Fantasy Games) | Indies Under the Knife Highlights (https://youtu.be/nqXg_zZczZw)
- IGC: I Think I Broke Hexagod? | First Impressions Stream Highlights (https://youtu.be/11dC1f_z1Mw)
- IGC: Into the Grid (Cyberpunk Deckbuilder) First Impressions | Stream Highlights (https://youtu.be/cMLPcxawku0)
- IGC: Clean Twin (Indies Under the Knife) (https://youtu.be/os3k80_zojA)
- IGC: I Playtest Your Games [Feb 2025 Discord Stream Highlights] (https://youtu.be/UALynYdUw7w)
- IGC: Indie Soulsborne "Fade: The First Chapter" - Game Design Deep-Dive (https://youtu.be/cIi-mgZUELE)
- IGC: Twisted Tower Demo First Impressions (https://youtu.be/I6dzgDQbRSQ)
- IGC: Death Howl [Demo] - First Impressions (https://youtu.be/QcO2r2FyGm8)
- IGC: Is "Roguelike Blackjack" a Cursed Design Concept? [RogueJack 21 Design Review] (https://youtu.be/ejkZmOQ5GKo)
- IGC: Cosmic Outpost is a bug-blasting base-builder (https://youtu.be/jeLIrVzEajY)
- IGC: This Game Needs FloorChicken (https://youtu.be/MvTU5qnwyOw)
- IGC: an actual wizard plays Epic Wizardry and talks game design for 35 whole minutes (https://youtu.be/YeIqoY_N8lA)
- IGC: Why is Vampire Survivors RELAXING? Flow States and Gameplay Dynamics Explained. (https://youtu.be/x92QJ69ndMU)
- IGC: Is Your RPG Actually a Single Player MMO? [GEOLAND Critical Playtest] (https://youtu.be/ZIHvL1M3rAg)
- IGC: An Indie to Rival HADES? - pro game designer reacts (feat. Some Wizards) (https://youtu.be/GwF0SSbwqjI)
- IGC: Critters Too Cute to Kick? ("Wispy Dreams" Critical Playtest) (https://youtu.be/Ip6i-YOmhJ4)
- IGC: Bullet Hell Level and UI Design, plus Difficult Symbolism in "Robo-Templar" (https://youtu.be/0YK7acjH52s)
- IGC: Does This Hack & Slash Make The Cut? (POWER CHAMPIONS Design Review) (https://youtu.be/-p2LzEPPQLk)
- IGC: Dungeon Crawling, Auto-Battling, and Game Design Minimalism in "Inventory Quest" (https://youtu.be/f-dt5oc5aPs)
- IGC: Turn-Based Monster Battling, Worldbuilding and Homage in "Terra Dentium" (https://youtu.be/hG-a_7yFaHA)
- IGC: What Makes a Good Twin-Stick Shooter? (Kiloton Playtest) (https://youtu.be/GWEY3Z4BcRQ)

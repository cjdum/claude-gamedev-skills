# 01. Reactive dialogue systems

How games make characters seem to notice what you did. The two best-documented systems (Hades and Valve's Source games) are the same idea: facts, conditions, most-specific-match wins, remember what played.

## Hades (Supergiant, 2020)

**Scale.** Kasavin has said the game holds roughly 300,000 words and more than 21,000 voiced lines; Zagreus speaks about half of them. The reason for the volume: a roguelike can be played indefinitely, and the team wanted players to stop hitting repeats. His estimate for the repeatable lines was that you'd loop the game twenty or thirty times before one came back.

**It's simple underneath.** Kasavin described the system to GameSpot as simple at heart: they kept adding new *types of condition* as the game grew. They had no visual map of how events connected, which made it hard to manage late on. Lesson: the cleverness is in the conditions and the writing, not the engine. Build a debug view of "why did this line play" early.

**"The opposite of scripted."** Kasavin's phrase (GeekDad, 2019). Gods respond to context: low health, the region you're in, which other gods you've met. The order of encounters is random, so characters comment on each other to make the world feel coherent whatever order you met them in.

**Tiers.** Fan analysis of the game's data (Christi Kerr's write-up; treat as an informed reading) describes three kinds:
- *Essential* beats, triggered by milestones or story actions, which override everything else.
- *Situational* lines tied to something the player did.
- *Evergreen* lines unrelated to any situation.
Players talk to an NPC once per encounter; after that conversation the NPC is done until next time. The system works through every unheard option before repeating, which takes tens of hours.

**Data keys.** The game's Lua data (NPCData, LootData, EnemyData, EncounterData) uses keys like `RequiredTextLines` (a line that must have played first), the false variant (a line that must *not* have played), minimum runs since any text line (a Nexus mod author found this could hold a line back up to 20 runs), and priority lists. A community dialogue browser groups each Olympian's lines into: pick-ups, duos, bought, gifts, priorities, super priorities, rejections and make-ups.

**What the boon-giver categories teach.**
- *First pick-up*: an introduction with an attitude to you.
- *Rejection / make-up*: you chose a rival's boon; the slighted god reacts, and later lines resolve the grudge. This turns a menu choice into a relationship.
- *Duo*: two gods whose powers combine talk about each other. The cast builds itself through the player's builds.
- *Priority*: story beats queue-jump so they never get buried under small talk.

**Structure in a roguelike.** Kasavin treated Early Access like a pilot episode: each update added characters and situations. Story moments come in any order, so each one must make sense on its own. Boss rematches build on what you've learned about them. The fiction supports repetition: Zagreus is immortal and time is strange in the Underworld, so being back again is the premise, not a glitch.

**Death as the narrative engine.** Dying sends you home, and home is where the story advances. Failure is rewarded with conversation. Hypnos, at the entrance, comments on what killed you: one character's job is reacting to the death.

## Left 4 Dead / Source (Valve; Elan Ruskin, GDC 2012)

Ruskin's talk, "AI-driven Dynamic Dialog through Fuzzy Pattern Matching", describes the response system in Left 4 Dead, L4D2 and Dota 2.

- **Facts.** The game keeps hundreds of facts about the world and characters: who is speaking, what just happened (the "concept"), who's nearby, health, map, what's been said.
- **Rules.** Each line has criteria. A query (concept plus current facts) is matched against all rules.
- **Most specific wins.** The rule matching the most criteria is chosen; broader rules are fallbacks. This is how a generic "reloading" line coexists with "reloading while the tank is near on the bridge map" without if/else trees.
- **Memory.** Responses can write facts back (this was said; this character has commented on that), so later rules can depend on them. Follow-up lines let characters answer each other.
- **Interruptions.** Characters can banter, but if one comes under attack the exchange breaks off sensibly. (L4D2's Ellis has long stories about his friend that others can cut short; the interruption is the joke.)
- **For writers.** The whole point was that writers can add lines without a programmer. Robert Yang's write-up adds the practical warning: when such a system behaves oddly, it's usually badly written conditions, which is a writing problem.

## Bastion's narrator (Supergiant, 2011)

- About 3,000 lines; Kasavin wrote close to 60,000 words, much of it backstory for himself. Amir Rao edited hard.
- Grew out of a goal: story without cutscenes or interrupting text.
- Rules, paraphrased from Kasavin's blog: don't restate what's on screen, add what the player can't know; keep lines short and let silence sit; respond in real time; don't break the fourth wall or tutorialise; occasionally acknowledge unusual or skilled play; never repeat a line.
- Delivery timing mattered nearly as much as the words.
- Cutting test: does the line make the play better? Hundreds were cut.

## Firewatch (Campo Santo, 2016)

The whole relationship lives in radio calls. The player can pick a reply or say nothing, and silence is a choice the other person reacts to. Vanaman, after The Walking Dead, wanted dialogue that fed the player's own story instead of only reacting to it.

## Disco Elysium (ZA/UM, 2019)

The skills are voices that chime in when passive checks pass; key information is repeated by several of them. Kurvitz wanted reading to stop feeling like reading, and took the dialogue UI's look from Twitter. The skill system had to work for ten writers at once, so voice rules were written down.

## Rules to take away

1. Facts + conditions + most specific wins + remember what played. That's the whole engine.
2. Three tiers: essential beats jump the queue; situational lines react; evergreen lines fill.
3. One conversation per encounter.
4. Write condition types that track what a *player would notice* (what killed you, whom you snubbed, what you're carrying), not raw counters.
5. Relationship mechanics (rejection and make-up, duos, gifts) generate story from menu choices.
6. A small number of honest, specific conditions beats a large number of fuzzy ones.
7. Build a tool that shows why a line played. Hades lacked one and paid for it.
8. Every line must make sense in any order. If it can't, give it `requires_heard`.
9. Lines in play must be interruptible.
10. Start small, playtest, then scale. Volume is the last step.

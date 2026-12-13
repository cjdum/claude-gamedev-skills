---
name: game-writing
description: "Use before writing, rewriting or judging any in-game text: dialogue, barks, character voices, cast bibles, story intros and cold opens, item, upgrade and boon descriptions, environmental storytelling, or the rules of a reactive dialogue system (Hades-style priorities and conditions). Also use when someone says the writing \"sucks\", \"makes no sense\", or \"sounds like AI\". Built from Supergiant (Hades, Bastion, Transistor), Valve (Left 4 Dead's rule database, Portal), Disco Elysium, Firewatch, Celeste, Undertale, Hollow Knight, Inscryption, Night in the Woods, Borderlands, Hi-Fi Rush, the Smith/Worch environmental storytelling talk, comedy-in-games talks, and game-show satire. It gives the laws, a voice-sheet template, a reactive-line template, an anti-slop checklist, before/after examples and an openings playbook, plus seven reference chapters."
---

# Game writing: the operating manual

Game text is read in pieces, out of order, often while something is trying to kill the reader. It is heard many times. Most players skip most of it. Write for that reader.

**Use it like this:**
1. Before writing anything, read §1 (the laws) and fill in §2 (a voice sheet) for every speaker.
2. Building or extending a reactive system? Use §3.
3. Writing an intro, a first meeting, or anything a new player sees? Use §6 (openings) and §7 (the cold-reader rule).
4. Before showing any line to anyone, run §4 (self-review and anti-slop). Cut first, then fix.
5. For depth, open the chapter in §8.

---

## 1. The laws

### Sense before style
1. **The player knows only what the game has shown them.** Not the bible, not the pitch, not the design doc. Before writing a line, list what a player at that point has actually seen. If a line leans on anything else, it is broken, however good it sounds.
2. **Introduce before you refer.** No name, place, event or relationship appears in a line until the player has met it on screen, in that order. "The 4:15", "the Sprawl", "my sister", "the tithe": each is a hole unless something showed it first.
3. **One name per thing, forever.** Pick one name for each person, brand and object and never vary it. Calling one character "Bruna", "Kesh", "Gravimax" and "the big one" is a thesaurus habit, and the player hears four people.
4. **Spend proper nouns like money.** Every invented name costs the reader effort. A new player can hold maybe five or six. Name only what the player must tell apart or will meet again. Everything else gets a plain description ("the medic", "the drink company").
5. **One canon.** If the intro says one thing and a line says another, the player concludes the writers don't know their own story. Fix the canon before writing a single line, and cut every line that leans on the losing version.

### People, not mouthpieces
6. **Everyone wants something right now.** A line is a person trying to get something from the listener: a laugh, a sale, a favour, respect, to be left alone. If you can't say what the speaker wants in this line, cut it.
7. **Different people, different engines.** Each character gets their own way of being funny, their own sentence shapes and their own blind spot. If you can swap the speaker labels on two lines and nothing breaks, both characters are the same character.
8. **Talk like a person under pressure, not a writer at a desk.** Real people interrupt, repeat, understate, change the subject, get one thing wrong. They do not deliver aphorisms or summarise the theme.
9. **Personality lives in what someone notices.** A medic notices the injury, a mechanic notices the gear, a salesman notices the money. Two people reacting to the same death should say different *things*, not the same thing in different words.
10. **Subtext beats statement.** Kasavin's rule for Bastion's narrator: never tell the player what they can already see; add the thing they couldn't know. "I'm worried about you" is weaker than the medic quietly ordering spare parts.

### Respect the player's time
11. **Short, then shorter.** Most lines should be one sentence. Two at most for a pick-up or bark. Write long, then cut the first sentence (it's usually throat-clearing) and the last (it's usually the explanation).
12. **Story in the background.** Doom doesn't congratulate you. Never remind the player of the premise; let them live in it. A line earns its place by making the moment better to play, not by explaining the world.
13. **Barks are feedback first.** A line during play has to be instantly readable and useful (Hocking: game dialogue is feedback, not film dialogue). One idea per bark.
14. **Never repeat inside a session if you can help it, and plan for the repeat you can't.** Hades aimed for twenty to thirty runs before a repeatable line comes back. If a pool is small, make the lines plain enough to survive hearing twice.
15. **Rare beats common.** Ten lines that only fire when something specific happened are worth more than a hundred that fire on anything. Players remember the time the game noticed.

### Comedy
16. **Laugh with the player, not at them.** Kasavin's tone rule for Hades: failure is slapstick, the hero is self-effacing but keeps going. A line that mocks the player for dying makes them feel the developer mocking them.
17. **Comedy comes from character and situation, not from joke shapes.** A joke only one specific person could make in one specific moment is a joke. A setup-and-undercut that fits anyone is a tic.
18. **Never explain the joke.** No "...which is funny because", no stapled second sentence that restates the punchline, no "Sorry. Bad time." after every gag.
19. **Play it straight.** The funniest game characters believe what they're saying (GLaDOS's polite cruelty, Handsome Jack thinking he's the hero). The character doesn't know they're in a comedy.
20. **One running gag per character, used sparingly.** A catchphrase in every line is a punctuation habit, not a personality. Repetition kills comedy (Quinn, GDC 2015).

### The world does half the work
21. **Show it in the space first.** If a prop, a poster, a ruined room or a light can carry it, don't write it. Smith and Worch: the player builds the story from staged clues, and finding it is the pleasure.
22. **Let players miss things.** Optional, discoverable story is the reward. Mandatory story is a toll.

---

## 2. The voice sheet (fill one per speaker before writing their lines)

```
NAME            One name. The only one the game ever uses.
WHO, IN ONE LINE  Job + one contradiction. ("A surgeon who rebuilds champions for TV and hates TV.")
WHAT THEY WANT   From the player, right now, in most scenes. Concrete.
WHAT THEY HIDE   One thing they won't say. Never stated; only leaks.
WHAT THEY NOTICE The first thing their eye goes to in any situation.
HOW THEY TALK    Sentence length. Register. Pet words (max 2). Words they never use.
THEIR JOKE ENGINE The one way this person is funny. (Literal-minded? Boastful? Oblivious? Petty?)
                 Must differ from every other cast member's engine.
WHAT THEY CALL THE PLAYER  One form of address. Keep it.
NEVER SAYS       5 things this person would never say. (Include the generic quip the AI would give them.)
SAMPLE LINES     6 lines: greeting, after the player dies, after a win, idle, angry, kind.
                 Read them aloud with the name covered. Can a stranger tell who it is?
```

**The cast table.** Put every speaker's "joke engine", "notices" and "sentence length" in one table. If two rows match in any column, change one. A good cast spreads out: one talks in fragments and one in long run-ons; one is literal and one is grandiose; one is warm and one is prickly.

---

## 3. The reactive-line system (Hades / Left 4 Dead pattern)

Both Hades and Valve's Source games do the same thing under the hood: the game keeps **facts** about what happened, every line carries **conditions**, and when a moment comes the system picks the **most specific line whose conditions are all true** that hasn't been heard yet, falling back to broader lines. Writers add lines without touching code.

### The line record
```
id:        tinker_died_to_charger_01
speaker:   tinker
moment:    home_greeting          # where it can play (one per moment type)
requires:  {died_to: charger, runs_min: 3}
requires_heard:     [tinker_intro]          # a previous line must have played
requires_not_heard: [tinker_charger_tip]    # mutually exclusive alternatives
min_runs_since_any: 0                        # spacing, so story beats don't crowd
once:      true          # plays at most once ever
priority:  essential | situational | evergreen
text:      ...
reply:     ...            # optional player line; then follow-ups
```

### How a line gets picked
1. Collect every line for this speaker and moment whose `requires` are all true.
2. Take the highest tier present: **essential** (story beats, first meetings, milestones; these jump the queue and play once) over **situational** (reacts to something specific: what killed you, what you carry, what you just did) over **evergreen** (fits anytime; small talk).
3. Within the tier, prefer lines never heard; among those, the most specific (most conditions) wins; break ties randomly.
4. Record that it played. If the tier is exhausted, fall to the next. If everything is exhausted, allow evergreen repeats, oldest first.
5. One conversation per encounter. Once someone has spoken, they don't speak again until the next visit.

### Hades' boon-giver line types (worth copying for any sponsor or vendor)
- **First pick-up:** who they are, in one breath, with an attitude to the player.
- **Ordinary pick-ups:** evergreen; mostly about the speaker's own life and mood, not the player's stats.
- **Priority / super-priority:** a story beat that jumps the queue.
- **Duo:** two givers whose powers combine; they talk about each other, which builds the cast for free.
- **Rejection:** you picked their rival. They react (and often punish). **Make-up:** next time, they forgive you (or don't).
- **Gift / bought:** reactions to the player giving or buying something.

### Writing for the system
- **Write lines tied to things the player noticed**, not to counters. "That charger again" lands; "You dashed 5.0 times per room" reads as telemetry.
- **Write the fallback first and make it good.** Most of the time the evergreen line is what plays.
- **Interruptible:** a line in play must be cuttable mid-sentence if combat starts (Valve). Write so the first half still makes sense.
- **Make the conditions honest.** If a line says "you've been avoiding me" the condition must actually measure avoidance. When the system misfires, it's almost always the condition, not the code.
- **Budget:** start with ~5 essential + ~10 situational + ~10 evergreen per main character, playtested, before scaling. Volume without quality multiplies slop.

---

## 4. Self-review before anyone sees it

### The sense checks (run these first)
- [ ] **Cold reader:** give the line, with only what the player has seen by then, to someone (or a fresh subagent) with no context. Ask "what does this mean, who is this, why are they saying it?" Any guess that's wrong is a rewrite.
- [ ] Every name, place and event in the line was shown on screen earlier, under that same name.
- [ ] The line agrees with the intro and with every other line that can play in the same run.
- [ ] The condition that triggers it is true whenever it plays (first-death lines never say "again").
- [ ] Out loud, it sounds like something a person would say in that situation.

### The character checks
- [ ] Cover the speaker's name. Can you tell who it is?
- [ ] Does the speaker want something in this line?
- [ ] Is the joke one only this person could make?

### The anti-slop checklist (tells of AI-written dialogue)
Strike any line that does these. Two or more on one page means rewrite the page.
- [ ] **The undercut tic:** statement, then a second sentence that takes it back. "I'll go easy on you. That's a lie." "Off the record... no." Used once by one character it's a joke; across the cast it's a machine.
- [ ] **The aphorism:** a balanced, quotable line that sounds deep and says nothing. "The first rooms are where they film you; the last are where they test you." Chiasmus, "that's the whole difference between us", "everything is X, once you Y".
- [ ] **Mystery bait:** vague hints at secrets the player can't parse. "There's a stool nobody sits on." Hints must point at something the player has seen.
- [ ] **Telemetry narration:** the character reads out the stat that triggered the line. "You use Deadeye often, and I like that."
- [ ] **Everyone sounds the same:** same length, same rhythm, same two-beat shape, same politeness.
- [ ] **Explaining the joke** or labelling the emotion ("I'm not angry, I'm concerned", "Sorry. Bad time.").
- [ ] **Rule-of-three lists** and triple escalations ("Live! In person! In my booth!") as a default rhythm.
- [ ] **Thesaurus naming:** one referent, several names.
- [ ] **Faux-specific detail:** a random sensory flourish to sound literary ("it smelled like pennies").
- [ ] **Lore drop:** a line that exists to explain the world ("My world has no oceans left").
- [ ] **Generic quip:** a line any action hero in any game could say ("Let's make this count", "Make me look good").
- [ ] **Brand-slogan voice** for characters: everyone talks like an ad.
- [ ] **Unearned twist in one line:** the big reveal stated flat ("Free to be sold. Of course it is.").
- [ ] **Exclamation marks as personality.**
- [ ] **The em-dash and the "not X, but Y" construction** used as a reflex.

**The fix is rarely a better word.** It's usually: cut the line; or replace the clever sentence with the plain thing a person would actually say; or move the information into the world.

---

## 5. Before and after (illustrations written for this skill, not for shipping)

**Telemetry narration → noticing**
- Before: "You've been using your dash a lot. I like speed."
- After: "Slow down. You'll wear a groove in my floor."

**Lore drop → a person with a problem**
- Before: "My world has no oceans left. Yours still has some."
- After: "Do you know what you people *waste* on lawns?"

**Aphorism → instruction with attitude**
- Before: "The last rooms are where they test you. The first ones are where they film you."
- After: "Take your time in the early rooms. Nobody watches those."

**Undercut tic → commitment**
- Before: "I'll go easy on you. That's a lie, but it's a nice one."
- After: "Draw."

**Mystery bait → a visible thread**
- Before: "When they switch the cameras off at night, I can still see the arena."
- After: (no line) Put a camera in the quarters with its red light on, pointed at the bed. Let the player notice it.

**Explaining the joke → letting it sit**
- Before: "Mother Lode figurines are sold out! Unrelated!"
- After: "Mother Lode figurines are sold out."

**Exclamation as personality → a sales pitch with a want**
- Before: "Welcome! Everything you see is for sale! Mostly you!"
- After: "I've got your face on a mug. Twelve salvage. Thirteen signed."

**Faux-profound first death → plain and kind**
- Before: "Rebuilt. Again. Hold still."
- After: "You died. Everyone does, the first time. Sit up slowly."

**Rival barb with unknown names → the player's own run**
- Before: "Velour's charm is nice. It won't help when something the size of a door is standing on your foot."
- After: "That pink stuff on you. Does it hit anything?"

**Generic hero quip → a person's reaction**
- Before: "Let's make this one count."
- After: "Back already? I just sat down."

---

## 6. Openings playbook

An opening must leave a stranger able to say, in their own words: **who am I, where am I, what do I want, what's stopping me.** Nothing else is required. Each extra fact makes the four harder to remember.

### Proven patterns
- **Start mid-action, explain later** (Hades, Dead Cells): the first input in seconds; the reason arrives in the first death or the first conversation. Hades states one goal (get out) and lets relationships come over many runs.
- **The wordless vision** (Hyper Light Drifter): a short cinematic shows one catastrophe and one personal stake (a world lost to light; a sick man). No text. Risk: players can't follow; use it only for mood plus one clear image.
- **The narrator who reacts** (Bastion): story arrives during play, in short lines that add what the player can't see. The opening line admits the story is hard to start, and then the ground builds under your feet.
- **The quiet arrival** (Hollow Knight): a road, a town, one old resident who talks too much. Lore stays in the world.
- **One sentence of want** (Celeste): Madeline arrives, someone tells her she isn't ready, she goes anyway. Character and goal in one exchange.
- **The essentials, then go** (Hades II): who you are, who the enemy is, who your mentor is. No history lesson.
- **The cheerful institution** (Portal): the premise is explained by a voice that is politely, bureaucratically wrong. Tone teaches the world.

### Procedure
1. Write the four answers (who, where, want, obstacle) in plain sentences a child could follow. If you can't, the story isn't ready; fix the premise, not the intro.
2. Find **one picture** for each answer. Text only where no picture can do it.
3. Follow one person, not a list of rules. A slideshow of facts ("Every world... / Win the season... / Sponsors' gear...") is a rulebook. A person waking up somewhere wrong is a story.
4. Raise one question the game will answer later (why him? who is the host really?). Don't answer it now.
5. Cut every caption whose fact the first five minutes of play will teach anyway (the gear, the death loop).
6. Show the opening to someone who has never heard the premise. Ask them the four questions. Fix what they get wrong in the pictures.
7. Check every caption against the cause and effect on screen. "Earth sent a cowboy" must match what the player saw: if aliens took him, nobody sent him.

---

## 7. Making text make sense to a player with no context

- Write a **"player has seen" list** for each moment: the people met, the names shown, the events witnessed. Lines may draw only on that list.
- Keep a **glossary of one name per thing**, and grep the script for strays.
- **Anchor every noun to something visible.** A sponsor is introduced by their face on the offer, so the line can say "my gear"; a rival sponsor is never named until the player has seen them.
- **Prefer "you" and "I" to third parties.** Lines about absent characters are where confusion breeds.
- **No pronouns without a clear antecedent in the same line.** "She threw it" is meaningless in a bark.
- **A line must make sense the first time and the tenth.** If it needs the line before it, mark the dependency in the system (`requires_heard`).
- **Plain words for mechanics.** Item and upgrade text says exactly what it does, in the same terms the game uses elsewhere; flavour goes after, if at all.

---

## 8. Reference chapters (`references/`)

| File | Use it for |
|---|---|
| `01-reactive-dialogue-systems.md` | Hades' line types and priorities, Valve's rule database, Bastion's narrator, conditions, budgets |
| `02-character-and-voice.md` | Making a cast distinct, voice sheets in depth, how specific games did it |
| `03-comedy.md` | How game comedy works and fails: Portal, Undertale, Borderlands, Hi-Fi Rush, Hades |
| `04-openings-and-exposition.md` | Intros and cold opens game by game; exposition techniques |
| `05-environmental-storytelling.md` | Smith and Worch's method, props, staging, systemic storytelling |
| `06-ai-slop-tells.md` | The full list of AI-writing tells, with diagnoses and fixes |
| `07-barks-and-game-show-satire.md` | Writing barks; satire of TV, hosts, sponsors (Running Man, Smash TV, Dungeon Crawler Carl, Fall Guys) |
| `sources.md` | Every source, with URLs |

---

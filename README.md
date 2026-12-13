<h1 align="center">Make Claude Code Think Like a Game Designer</h1>

<p align="center">
  <b>Named tests and real numbers from Hades, Doom, Slay the Spire and 395 game design videos,<br>so Claude critiques your combat, upgrades, dialogue, art and sound like a designer, not a chatbot.</b>
</p>

<p align="center">
  <img alt="Skills" src="https://img.shields.io/badge/skills-6-ff3e9a">
  <img alt="Videos distilled" src="https://img.shields.io/badge/design%20videos%20distilled-395-ffb020">
  <img alt="Reference chapters" src="https://img.shields.io/badge/reference%20chapters-50%2B-26d7e8">
  <img alt="Claude Code plugin" src="https://img.shields.io/badge/Claude%20Code-plugin-d97757">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-7a5cff">
</p>

## Install

Inside Claude Code:

```text
/plugin marketplace add cjdum/claude-gamedev-skills
/plugin install game-dev-skills@game-dev-skills
```

That's all. Claude picks the right skill from what you ask; you never name one.

<details>
<summary>Other ways to install</summary>

Copy the folders into your skills directory:

```bash
git clone https://github.com/cjdum/claude-gamedev-skills.git
```

```bash
cp -R claude-gamedev-skills/skills/* ~/.claude/skills/
```

Use `.claude/skills/` inside a project to install them for that project only. Update the plugin later with `/plugin marketplace update game-dev-skills`.

The skills are plain Markdown files, so any AI agent that can read files can use them.

</details>

## The difference, on a real question

Same question, same model (Claude Sonnet), run once without the skills and once with them. The answers are shortened here:

> *"Playtesters say my roguelike's upgrades are boring and the choices don't matter. The six upgrades are +10% damage, +15% attack speed, +20 max health, -10% dash cooldown, +5% crit, and heal 5 HP after each room. What's wrong?"*

| Without the skills | With the skills |
|---|---|
| All six are flat stat increments with no tradeoffs or synergies. | All six fail Law 1: **an upgrade must change what the player does or sees**, not just a hidden number. |
| Add drawbacks, add synergies, make some upgrades conditional. | Give each a visible rule: crits detonate, every 3rd hit knocks back, dashing through an enemy marks it. |
| | Runs the **Customer Test**: no enemy or room asks for crit or knockback, so players just pick the biggest number. Fix the rooms too. |
| | Ends with a check you can run: **watch 30 seconds after each pick. If you can't point at what changed on screen, the upgrade needs a rule.** |

The first answer is fine general advice. The second names the failure, ties upgrades to your enemies, and gives you a test you can run on Monday.

## What you can ask

```text
> Here's my game idea: a roguelike where you're a ghost possessing furniture. Pitch-check it.
> My boss fight feels unfair. Here's the attack list and a playtest log.
> Review these 12 upgrades. Players say the choices don't matter.
> Rewrite this shopkeeper's lines. They sound like AI.
> Here's a screenshot of my dungeon room. What would make it look finished?
> The sword hit sounds weak. Fix the sound design.
```

Without the skills, questions like these get vague advice ("add more variety!") and random number tweaks. With them, Claude has what a senior designer carries around: **named tests, real numbers from shipped games, checklists, and a way to turn "it feels off" into something you can measure.**

## The six skills

| Skill | Use it for | Built from |
|---|---|---|
| 🎲 [**game-design**](skills/game-design/SKILL.md) | ideas, pitches, prototypes, mechanics, levels, core loops | notes on **every** Game Maker's Toolkit video (237) and Indie Game Clinic video (158) |
| ⚔️ [**action-combat-design**](skills/action-combat-design/SKILL.md) | enemies, attack tells, encounters, the player's moves, difficulty, bosses | Hades' enemy and encounter data, Doom, Hyper Light Drifter, Halo, God of War, Dead Cells, Sekiro |
| 🔁 [**roguelike-design**](skills/roguelike-design/SKILL.md) | upgrades, rarity, synergies, shops, run structure, scaling, meta progression | Hades' boon, room and rarity data, Dead Cells, Isaac, Slay the Spire, Risk of Rain 2, Balatro |
| ✍️ [**game-writing**](skills/game-writing/SKILL.md) | dialogue, character voices, barks, intros, item text, reactive dialogue | Supergiant, Left 4 Dead's dialogue rules, Disco Elysium, Firewatch, Celeste, Undertale |
| 🌃 [**game-visual-polish**](skills/game-visual-polish/SKILL.md) | rooms, props, lighting, VFX, cutscenes, flicker and z-fighting | Hyper Light Drifter, Diablo III and Hades art talks, a rubric for judging a screenshot, Godot 4 tips |
| 🔊 [**game-audio**](skills/game-audio/SKILL.md) | sound effects, music, UI sounds, mixing, babble voices | Hades, Doom, Overwatch, Celeste, Hollow Knight, loudness specs, a script that measures sound |

**Cheap to keep installed:** together they add about 1,000 tokens to a session. A skill's full 4–7k tokens load only when your question needs it, and its deep chapters only when it needs them.

## What's different about them

**Every game idea goes through 13 tests before you see it.** One of them:

> **Lazy-player test.** For every move, resource and enemy, ask "what if I ignore it?" and "what will I spam?" If ignoring it costs nothing, it's fake. If one move answers everything, the rest is decoration.

**Combat complaints become numbers before anyone tunes anything.** "Too easy" turns into damage per move, time-to-kill and damage per room, compared with Hades' real encounter budgets.

**The writing skill knows 16 signs of AI-written dialogue** and rewrites them:

| Before | After |
|---|---|
| "Let's make this one count." | "Back already? I just sat down." |
| "Welcome! Everything you see is for sale! Mostly you!" | "I've got your face on a mug. Twelve salvage. Thirteen signed." |
| "Rebuilt. Again. Hold still." | "You died. Everyone does, the first time. Sit up slowly." |

**The audio skill measures sound, because an AI can't hear it.** [`audio_check.py`](skills/game-audio/scripts/audio_check.py) (NumPy and SciPy only) reports loudness, peaks, punch and frequency balance, and flags common faults:

```text
$ python audio_check.py files ui_beep.wav sword_hit.wav
len    pk    tp   lufs  mmax crest onset  tpk  cent  sub  low  mid pres  air tone flat sharp  flags  file
 0.40  -6.2  -6.2  -13.6 -13.6   7.2     1    5   880    0    0  100    0    0  100 0.00  0.85  BEEP,SQUASHED  ui_beep.wav
 0.40  -1.9  -1.9  -21.2 -21.2  19.4     0    4  1016   64    2   13   19    2   69 0.28  0.67  CLICK-START,BEEP  sword_hit.wav
```

A pure tone is flagged as a beep, and a hit with no fade-in as a click. It can also check whether round-robin variations sound different enough (`pool`), and compare a sound with a reference (`compare`).

## Where they came from

I wrote these while building a neon-noir action game in Godot with AI agents. They're what the agents read before designing an enemy, writing a line of dialogue, lighting a street or mixing a sound. Everything specific to that game has been taken out, so they work for any game, in any engine.

<p align="center">
  <img src="media/street_walk.webp" width="100%" alt="Walking down a painted neon street in the game these skills were built for">
</p>

<p align="center">
  <img src="media/avenue_walk.webp" width="49%" alt="Crossing an avenue past a camera shop and a bookshop">
  <img src="media/lanterns.jpg" width="49%" alt="A lantern-lit shrine on a neon street">
</p>
<p align="center">
  <img src="media/dialogue.jpg" width="49%" alt="A night-desk conversation through a hatch, with the dialogue UI">
  <img src="media/canteen.jpg" width="49%" alt="The tower's canteen">
</p>

<details>
<summary>More screenshots</summary>

<p align="center">
  <img src="media/street.jpg" width="49%" alt="A rooftop food hall under a giant noodle billboard">
  <img src="media/market.jpg" width="49%" alt="A food market under a rail bridge">
</p>
<p align="center">
  <img src="media/lift.jpg" width="49%" alt="A lift with a floor choice">
  <img src="media/report.jpg" width="49%" alt="The case report screen">
</p>

</details>

**More tools from the same game:**
- [**codex-imagegen**](https://github.com/cjdum/codex-imagegen): give Claude Code image generation, on the ChatGPT plan you already pay for. No API key.
- [**godot-ai-paintover**](https://github.com/cjdum/godot-ai-paintover): turn a grey-box level into a hand-painted one. An image model paints it, and Godot projects the paint back onto the 3D and lights it live. Every street above was made this way.
- [**godot-3d-pixel-art**](https://github.com/cjdum/godot-3d-pixel-art): make a 3D game look like crisp pixel art with no shimmer. One node.

<p align="center">
  <img src="media/pipeline.jpg" width="100%" alt="Left: flat label-colour blockout. Middle: the painted version. Right: in game with live light and reflections.">
  <br><sub>The paint-over: <b>blockout</b> → <b>painted</b> → <b>in game</b></sub>
</p>

## Sources and credit

Everything is paraphrased notes and analysis. Quotes are short and attributed, and every chapter ends with its sources and links. The video notes in `skills/game-design/references/video-notes/` summarise each video's argument and link to the original. Watch the videos: they're better than the notes. Game Maker's Toolkit is Mark Brown's channel; Indie Game Clinic is Joe Baxter-Webb's.

Game names and figures belong to their owners. This project isn't affiliated with any studio or creator cited.

If these help you, a ⭐ helps other people find them.

## License

MIT. See [LICENSE](LICENSE).

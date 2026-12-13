<p align="center">
  <img src="media/hero.jpg" alt="A neon street at night from the game these skills were built for" width="100%">
</p>

<h1 align="center">Game dev skills for AI agents</h1>

<p align="center">
  <b>Six drop-in skills that make Claude Code think like a game designer.</b><br>
  Design · Combat · Roguelike systems · Writing · Visual polish · Audio
</p>

<p align="center">
  <img alt="Skills" src="https://img.shields.io/badge/skills-6-ff3e9a">
  <img alt="Reference chapters" src="https://img.shields.io/badge/reference%20chapters-50%2B-26d7e8">
  <img alt="Videos distilled" src="https://img.shields.io/badge/design%20videos%20distilled-395-ffb020">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-7a5cff">
</p>

<p align="center"><sub>Also from this project: <a href="https://github.com/cjdum/godot-pixel-camera"><b>godot-pixel-camera</b></a>, a 3D pixel-art camera for Godot with no shimmer, and <a href="https://github.com/cjdum/godot-painted-places"><b>godot-painted-places</b></a>, the painted-street pipeline.</sub></p>

---

Ask an AI agent to "make the combat more fun" and you get vague advice and random number tweaks. These skills give it what a senior designer carries around: **named tests, exact reference data from shipped games, checklists, and a way to turn a vague playtest complaint into a measurement.**

I wrote them while building a neon-noir action game in Godot with AI agents (the screenshots on this page are from it). They're what the agents read before designing an enemy, writing a line of dialogue, lighting a street or mixing a sound. Everything specific to that game has been taken out, so they work for any game.

## What's inside

| Skill | Reach for it when you're... | Built from |
|---|---|---|
| 🎲 [`game-design`](skills/game-design/SKILL.md) | inventing, pitching, prototyping or fixing any idea, mechanic, level or core loop | notes on **every** Game Maker's Toolkit video (237) and Indie Game Clinic video (158), plus 10 chapters |
| ⚔️ [`action-combat-design`](skills/action-combat-design/SKILL.md) | building enemies, telegraphs, encounters, the player's moves, difficulty curves or bosses | Hades' enemy and encounter data, Doom 2016/Eternal, Hyper Light Drifter, Halo, Left 4 Dead, God of War, Dead Cells, Gungeon, Souls/Sekiro |
| 🔁 [`roguelike-design`](skills/roguelike-design/SKILL.md) | designing upgrades, offers, rarity, synergies, shops, run structure, scaling or meta progression | the Hades wiki's data (rooms, boons, rarity, Pact, Mirror), Dead Cells, Isaac, Slay the Spire, Risk of Rain 2, Balatro, Returnal |
| ✍️ [`game-writing`](skills/game-writing/SKILL.md) | writing or judging dialogue, barks, character voices, intros, item text or a reactive dialogue system | Supergiant, Valve's Left 4 Dead rule database, Disco Elysium, Firewatch, Celeste, Undertale, Inscryption |
| 🌃 [`game-visual-polish`](skills/game-visual-polish/SKILL.md) | building or reviewing rooms, props, lighting, VFX, cinematics, or fixing flicker and z-fighting | Hyper Light Drifter, Diablo III and Hades art talks, environmental storytelling, a rubric for judging a screenshot, Godot 4 techniques |
| 🔊 [`game-audio`](skills/game-audio/SKILL.md) | making, mixing or judging sound effects, music, UI sounds or babble voices | Hades, Doom, Overwatch, God of War, Celeste, Hollow Knight, loudness specs, and a way to judge audio by measurement when the agent can't listen |

Each skill is a short `SKILL.md` the agent reads first, plus a `references/` folder of deep chapters it opens only when needed. **Cheap to keep installed:** all six descriptions add about 1,000 tokens to a session, and a skill's 4–7k tokens load only when it fires. The skills point at each other, so install all six.

## Install (30 seconds)

**As a Claude Code plugin** (easiest to update). Run these inside Claude Code:

```text
/plugin marketplace add cjdum/game-dev-skills
/plugin install game-dev-skills@game-dev-skills
```

Update later with `/plugin marketplace update game-dev-skills`.

**Or copy the folders** into your skills directory:

```bash
git clone https://github.com/cjdum/game-dev-skills.git
```

```bash
cp -R game-dev-skills/skills/* ~/.claude/skills/
```

Use `.claude/skills/` inside a project instead to install them for that project only.

Either way, that's it: Claude Code picks the right skill from what you ask, so you never name one.

## Try it

```text
> Here's my game idea: a roguelike where you're a ghost possessing furniture. Pitch-check it.
> My boss fight feels unfair. Here's the attack list and a playtest log.
> Review these 12 upgrades. Players say the choices don't matter.
> Rewrite this shopkeeper's lines. They sound like AI.
> Here's a screenshot of my dungeon room. What would make it look finished?
> The sword hit sounds weak. Fix the sound design.
```

## A taste

**Every idea runs through 13 gates before a human sees it.** One of them:

> **Lazy-player test.** For every move, resource and enemy, ask "what if I ignore it?" and "what will I spam?" If ignoring costs nothing, it's fake. If one move answers everything, the rest is decoration.

**The writing skill knows 16 tells of AI-written dialogue** and rewrites them:

| Before (AI slop) | After |
|---|---|
| "Let's make this one count." | "Back already? I just sat down." |
| "Welcome! Everything you see is for sale! Mostly you!" | "I've got your face on a mug. Twelve salvage. Thirteen signed." |
| "Rebuilt. Again. Hold still." | "You died. Everyone does, the first time. Sit up slowly." |

**The audio skill measures sound, because an agent can't hear.** `skills/game-audio/scripts/audio_check.py` (NumPy and SciPy only) reports loudness, true peak, punch, spectrum and click or beep detection, and flags files against the skill's thresholds:

```text
$ python audio_check.py files ui_beep.wav sword_hit.wav
len    pk    tp   lufs  mmax crest onset  tpk  cent  sub  low  mid pres  air tone flat sharp  flags  file
 0.40  -6.2  -6.2  -13.6 -13.6   7.2     1    5   880    0    0  100    0    0  100 0.00  0.85  BEEP,SQUASHED  ui_beep.wav
 0.40  -1.9  -1.9  -21.2 -21.2  19.4     0    4  1016   64    2   13   19    2   69 0.28  0.67  CLICK-START,BEEP  sword_hit.wav
```

A pure tone gets flagged as a beep, and a hit with no fade-in as a click. It can also check whether the takes in a round-robin pool are different enough (`pool`), and compare a sound with a reference, band by band (`compare`).

**Combat problems become numbers before anyone tunes anything.** "Too easy" turns into damage by move, time-to-kill and the damage shape per room, compared with Hades' real encounter budgets.

## From the game they were built for

<p align="center">
  <img src="media/street_walk.webp" width="100%" alt="Walking down a painted neon street in the game">
</p>

<p align="center">
  <img src="media/avenue_walk.webp" width="49%" alt="Crossing an avenue past a camera shop and a bookshop">
  <img src="media/lanterns.jpg" width="49%" alt="A lantern-lit shrine on a neon street">
</p>
<p align="center">
  <img src="media/street.jpg" width="49%" alt="A rooftop food hall under a giant noodle billboard">
  <img src="media/market.jpg" width="49%" alt="A food market under a rail bridge">
</p>

Inside, the same look carries through: a corporate tower of offices, lifts and a canteen, with a dialogue and case-report UI built for the game.

<p align="center">
  <img src="media/dialogue.jpg" width="49%" alt="A night-desk conversation through a hatch, with the dialogue UI">
  <img src="media/lift.jpg" width="49%" alt="A lift with a floor choice">
</p>
<p align="center">
  <img src="media/canteen.jpg" width="49%" alt="The tower's canteen">
  <img src="media/report.jpg" width="49%" alt="The case report screen">
</p>

### How the streets were made

The agents lay each place out as plain shapes in flat label colours. An image model paints those shapes from the game camera with no light on the ground, and the painting is projected back onto the 3D shapes. Then everything is lit live: real lamps, glow from the painted signs, and a mirror floor for the wet-street reflections.

<p align="center">
  <img src="media/pipeline.jpg" width="100%" alt="Left: flat label-colour blockout. Middle: the painted version. Right: in game with live light and reflections.">
  <br><sub><b>Blockout</b> → <b>painted</b> → <b>in game</b>, with live light, reflections and the player</sub>
</p>

The pipeline is open source: [**godot-painted-places**](https://github.com/cjdum/godot-painted-places).

## More from this project

- [**godot-painted-places**](https://github.com/cjdum/godot-painted-places): the painted-street pipeline. An image model paints your blockout, and it is projected back onto the 3D shapes with live light and wet-floor reflections. Includes a Codex CLI image tool.
- [**godot-pixel-camera**](https://github.com/cjdum/godot-pixel-camera): the game's 3D pixel-art camera as a drop-in Godot 4 node. No shimmer, no crawl, thin lines stay whole, floating text stays sharp.

## Sources and credit

Everything is paraphrased notes and analysis. Quotes are short and attributed, and every chapter ends with its sources and links. The video notes in `skills/game-design/references/video-notes/` summarise each video's argument and link to the original. Watch the videos: they're better than the notes. Game Maker's Toolkit is Mark Brown's channel; Indie Game Clinic is Joe Baxter-Webb's.

Game names and figures belong to their owners. This project isn't affiliated with any studio or creator cited.

If these help you, a ⭐ helps other people find them.

## License

MIT. See [LICENSE](LICENSE).

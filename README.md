# Game dev skills for AI agents

Six skills that teach Claude Code (and other agents that read `SKILL.md` files) how to design, judge and fix games: ideas, combat, roguelike systems, writing, visuals and audio.

These are long, sourced manuals, not prompt one-liners. Each gives the agent laws, named tests, exact reference numbers (Hades' encounter and boon data, Doom's resource loop, Hollow Knight's audio), checklists and a way to diagnose a playtest complaint like "it's boring" or "the audio sounds awful".

They were written and used during a few months of building an action game in Godot with AI agents. The project-specific notes have been taken out; what's left is general.

## The skills

| Skill | Use it when you're | Built from |
|---|---|---|
| [`game-design`](skills/game-design/SKILL.md) | inventing, pitching, prototyping or fixing any idea, mechanic, level, tutorial or core loop | notes on every Game Maker's Toolkit video (237) and every Indie Game Clinic video (158), plus 10 chapters |
| [`action-combat-design`](skills/action-combat-design/SKILL.md) | building enemies, telegraphs, encounters, waves, the player's verbs, difficulty curves or bosses in a top-down action game | Hades' enemy and encounter data, Doom 2016/Eternal, Hyper Light Drifter, Halo, Left 4 Dead, God of War, Dead Cells, Gungeon, Souls/Sekiro |
| [`roguelike-design`](skills/roguelike-design/SKILL.md) | designing upgrades, offers, rarity, synergies, shops, run structure, scaling, Heat-style difficulty or meta progression | the Hades wiki's data (rooms, boons, rarity, Pact, Mirror), Dead Cells, Isaac, Slay the Spire, Risk of Rain 2, Balatro, Returnal |
| [`game-writing`](skills/game-writing/SKILL.md) | writing or judging dialogue, barks, voices, intros, item text or a reactive dialogue system | Supergiant, Valve's Left 4 Dead rule database, Disco Elysium, Firewatch, Celeste, Undertale, Inscryption; includes an anti-AI-slop checklist |
| [`game-visual-polish`](skills/game-visual-polish/SKILL.md) | building or reviewing rooms, props, lighting, VFX, cinematics, or fixing flicker, z-fighting and popping | art-direction talks and breakdowns (Hyper Light Drifter, Diablo III, Hades), environmental storytelling, a rubric for judging a screenshot, Godot 4 techniques |
| [`game-audio`](skills/game-audio/SKILL.md) | making, mixing or judging sound effects, music, UI sounds or babble voices | Hades, Doom, Overwatch, God of War, Celeste, Hollow Knight, loudness specs; a protocol for judging audio by measurement when the agent can't listen |

Each skill has a `SKILL.md` (the short operating manual the agent reads first) and a `references/` folder of chapters it opens when it needs depth. The skills point at each other, so install them together.

## Install

Claude Code reads skills from `~/.claude/skills/` (all projects) or `.claude/skills/` (one project).

```bash
git clone https://github.com/cjdum/game-dev-skills.git
```

```bash
cp -R game-dev-skills/skills/* ~/.claude/skills/
```

Then ask for game work as usual ("design three enemies for this room", "why does this boss feel unfair?"). Claude loads the matching skill from its description. You can also name one: "use the roguelike-design skill to review my upgrade list".

## Examples of what's inside

- **A pitch gate.** `game-design` runs every idea through 13 gates before it reaches a person, including a lazy-player test ("what's the dullest way to win?") and a one-sentence game test with competing goals.
- **Exact data to copy.** `roguelike-design` lists Hades' room types, reward odds, rarity rolls and Pact conditions, with notes on why each exists.
- **Playtest diagnosis.** `action-combat-design` turns "too easy" or "unfair" into a measurement (damage by verb, time-to-kill, damage shape per room) before anyone touches a number.
- **Anti-slop writing.** `game-writing` lists the tells of AI-written dialogue (16 of them, from telemetry narration to explaining the joke) with before/after rewrites.

## Sources and credit

All content is paraphrased notes and analysis; quotes are short and attributed. Every chapter ends with its sources, with links. The video notes in `skills/game-design/references/video-notes/` are summaries of each video's argument with a link to the original: watch the videos, they're better than the notes. Game Maker's Toolkit is Mark Brown's channel; Indie Game Clinic is Joe Baxter-Webb's.

Game names and figures belong to their owners. This project isn't affiliated with any of the studios or creators cited.

## License

MIT. See [LICENSE](LICENSE).

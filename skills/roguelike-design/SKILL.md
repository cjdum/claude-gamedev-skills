---
name: roguelike-design
description: Use when designing, judging, tuning or fixing the roguelike layer of an action roguelite (Hades-likes and similar) - upgrades and boons, givers/gods, offers and rarity, synergies and duos, shops and economies, run structure and room or event catalogs, difficulty scaling against the player's power curve, Heat/ascension systems, meta progression and replay hooks. Also use when a playtester says upgrades are boring or unimportant, choices feel fake, enemies get easy as the run goes on, runs feel the same, or nothing surprising happens. Built from Hades' wiki data (rooms, spawn rules, boon catalog, rarity, Pact, Mirror, Contractor), Dead Cells, The Binding of Isaac, Enter the Gungeon, Slay the Spire, Risk of Rain 2, Balatro and Returnal, with exact numbers, named tests and checklists.
---

# Roguelike design: the operating manual

This skill covers the layer *around* combat: what the player picks, what the run throws at them, how pressure keeps up with their power, and why they start another run. It's built from the shipped data of eight reference games (mostly read from their wikis' raw data) and developer talks and articles. Seven chapters in `references/` hold the tables; `08-sources.md` lists every source.

**Sibling skills:**
- **game-design**: laws, gates, pitching, GMTK/IGC principles. Its chapter 04 covers roguelike principles; this skill adds reference data and a Hades-like operating manual.
- **action-combat-design**: enemies, encounters, Hades' encounter generator, alive caps, telemetry for fights.
- **game-writing**: boon text, giver voices, reactive lines.

**Use it like this:**
1. **Designing an upgrade or giver:** laws 1–8, the Giver Template (§4.1), then chapters 02 and 03.
2. **Tuning difficulty or answering "too easy" or "too hard":** laws 9–14, the Gap Chart (§2), then chapter 04.
3. **Designing rooms, events or run structure:** laws 15–19, the Room-List checklist (§4.3), then chapters 01 and 05.
4. **Meta progression:** laws 20–22, then chapter 06.
5. **Diagnosing a playtest complaint:** §5, then chapter 07's audit procedure.

The default stance: **copy proven systems (Hades, Hyper Light Drifter) before inventing rules, and don't cut breadth.** This skill gives the exact systems to copy.

---

## 1. The laws

### Upgrades worth wanting
1. **An upgrade must change what the player does or sees, not just a hidden number.**
   - Hades' slot boons pair raw damage with a visible rule: Aphrodite +50% and Weak; Poseidon +30% and knockback.
   - Its pure-rule boons (Zeus' chain lightning, Ares' Doom, Dionysus' Hangover) carry *no* raw bonus.
   - Every Legendary changes a rule.
   - A "+10%" card is a formality.
2. **Builds come from families with prerequisites.** Tier-1 boons carry the giver's signature; Tier-2 amplifiers need a Tier-1 signature; Duos and Legendaries need specific picks. "I'm one card away" is the feeling that makes offers exciting.
3. **The situation must keep asking for the upgrade.** Chain lightning and damage-over-time need crowds, knockback needs walls, deflect needs bullets, crit-vs-armour needs armour. Enemy and room variety is what gives upgrades value. An upgrade family with no enemy that "buys" it is dead.
4. **Make every proc visible and audible.** Each giver has a colour, a sound, a voice and a door icon, and each proc shows a number and a status icon. If players can't say what changed after a pick, the upgrade doesn't exist.
5. **Scarcity makes commitment.**
   - Hades: one boon per slot, 2 Hammers per run, 4 Olympians per run, and Poms with falloff after level 3.
   - Gungeon: Magnificence makes a second top-tier item ~80% likely to be downgraded.
   - Dead Cells: fixed Scrolls per biome.
6. **Offer "want" and "need" side by side.** Want: the next card of a forming build. Need: health, money before a shop, an answer to a weakness. Hades puts the kind of reward on the **door** and the specific card in the **offer**, so the player chooses twice per room.
7. **Rarity raises the same effect, and rule-changers are earned.** Common to Heroic multiplies the same numbers (roughly ×1.25, ×1.5, ×2). Legendaries and Duos have their own colour and need prerequisites, so they feel earned, not lucky.
8. **A choice must cost something.** Two cards left behind, an exchange that replaces a held boon (Hades pays +1 rarity for it), a curse before a blessing (Chaos), health as a price (Isaac's Devil deals, Hades' Chaos gate, Dead Cells' cursed chest).

### Power against pressure
9. **Fun lives in the gap between player power P and game pressure D.**
   - After a spike, P should lead for a room or two so the player *feels* it, then D catches up through new threats.
   - Flat D means the player outscales and upgrades stop mattering.
   - P and D growing by the same numbers is a treadmill.
10. **Scale pressure in kind, not just in number.** New enemy kinds, elite perks, armour, compositions, hazards, simultaneity. Hades changes the roster every region and adds armoured elites late in each region. It caps raw health inflation at +30% even at max Heat.
11. **Price your difficulty levers like Supergiant did.** In the Pact, enemy speed costs 3 Heat per rank, fewer offer choices 2, enemy health and damage only 1. Speed, aggression and scarcity bite; health inflation is the weakest and least interesting lever.
12. **Hits-to-kill is the number players feel.** Set targets per enemy class and depth:
    - fodder 1–2 hits;
    - standard 5–7 at the start, 3–4 mid-run with a good build, back to 5–6 when the next tier arrives;
    - heavies 12–15 plus armour.

    Let standard enemies melt for a while after a spike, then introduce a tougher tier rather than inflating the old one.
13. **A short run must compress the build arc.** About 10 rooms is Hades' Tartarus (14 chambers), where Duos are rare. A one-biome run needs more picks per room, lower prerequisites or bigger picks, or players never see builds come together.
14. **Give strong players opt-in pressure with rewards** (Heat, Boss Cells, Ascension, stakes), and give struggling players a toggle (Hades' God Mode: 20% damage reduction, +2% per death, up to 80%). Never tune the base game for the best build.

### Variety and surprise
15. **Variety is room rules, not layouts.** Layouts fade within a few runs. Different *rules* (shop, NPC choice, trial, no-hit gate, kill race, timed chest, survival, gamble, miniboss) keep runs distinct.
16. **Inject rare rooms with five numbers:** unlock condition on the save, depth window, minimum gap, per-run cap, probability. Hades' Trial of the Gods: after 3 runs; chambers 5–33; ≥17 apart; 0–2 per run.
17. **Fixed skeleton, random flesh.** Fixed biome lengths, boss and shop positions; random contents (Hades, Dead Cells' concept graphs, Gungeon's 4–8 flows per floor). Players plan around the skeleton and get surprised by the flesh.
18. **Rooms that react to the player feel like surprises they earned.**
    - Isaac: Challenge Rooms need full health; the Devil chance rises 35% for a no-damage boss and 99% for a no-damage floor.
    - Hades: Erebus gates are opened by Heat.
    - Dead Cells: timed doors reward speed.
19. **Show the kind, hide the details.** Hades shows the reward and hides the fight (apart from a skull for hard rooms). Slay the Spire shows the room type and hides the event. A "?" or "!" door is the cheapest surprise in the genre.

### Coming back
20. **Every run should advance at least two hooks:** mastery, variety unlocks, power, story, goals.
21. **Meta should add kinds before numbers.** Hades' House Contractor adds *rooms to the run* (fountains, troves, urns, Erebus gates); keepsakes steer offers; Aspects change weapon rules. New systems keep arriving for 20–60 hours (Trials after 3 runs, Chaos after 6, the Pact after the first clear).
22. **Narrative rewards failure.** After every run, someone at home comments on what happened (weapon, god, killer, streak). Short beats per run, long chains across runs, never mid-fight.

### Process
23. **Copy a proven system whole before changing it,** and change one thing at a time. When a system feels "fake", first check what the reference game has *around* it (the rooms, enemies and visibility that make it work) before redesigning the system itself.
24. **Measure, then judge by play.** Instrument picks, damage by verb, time-to-kill, health lost and clear time by depth (Slay the Spire's team ran a metrics server from early development). Numbers say *where*; a playtester's play says *whether*.

---

## 2. Named tests

- **The Changed-What Test:** after a pick, watch 30 s of play. Name what is different on screen or in the player's actions. If nothing, the upgrade is a stat bump; give it a rule or a visible effect.
- **The Customer Test:** for each upgrade family, name the enemies and rooms that make it shine and how soon they appear. No customer means a dead card.
- **The Three-Card Test:** for an offer, name a player who'd rationally take each card. If one card always wins or one is never taken, the offer is fake.
- **The Door Test:** across 10 rooms, is the best door obvious every time? If yes, door kinds are too alike or one kind dominates.
- **The Gap Chart:** plot by room depth the player's time-to-kill for each enemy role, health lost per room, clear time and peak enemies alive. Healthy: time-to-kill dips after spikes and recovers when new tiers arrive; health lost rises or holds; late rooms aren't much shorter than early ones. Outscaling: time-to-kill falls steadily, zero-damage rooms appear in the second half, and late rooms are shorter.
- **The Verb-Share Test:** share of damage by verb (attack, special, gun/cast, dash, super). If one verb deals more than 70%, the other verbs' upgrades are dead picks. Fix the enemies before the upgrades.
- **The Build-Eligibility Sim:** simulate offers for 100 seeded runs. Count picks per run, distinct givers met, and how often a Duo or Legendary becomes *eligible* before the boss. Rarely eligible means the run is too short for builds.
- **The Five-Room Recall:** after a run, the player describes the last five rooms without naming layouts. "Killed waves" five times means sameness.
- **The Lazy-Player Test** (game-design gate 4): play only the safest way. If it wins, there's a dominant strategy.
- **The Stack Test:** take the strongest-looking upgrade every time it's offered. Does the run break? Then cap, make it one-off or make it costly.
- **The Rare-Room Rate Check:** each rare room kind should appear about once every 2–5 runs, and *some* rare kind in most runs. Six kinds at ~30% each gives ~88% of runs at least one.
- **The Eight-Second Read:** a new player reads an offer and chooses in under 8 s, then explains the pick. If not, the text is too long or the terms aren't taught.

---

## 3. Reference numbers (details in the chapters)

**Hades, run (chapter 01):**
- Tartarus about 14 chambers, Asphodel 10, Elysium about 11, then Styx (5 wings). Bosses at chambers 14, 24 and 36; up to about 73 chambers a run.
- One miniboss per region at most; a shop or free room before each boss.
- Doors: gold laurel for run power, blue for meta currency, a skull for a harder room with better rarity.
- Boon offer: 3 cards from the door's god. 5 slots, one boon each. Exchanges give +1 rarity.
- Tiers: 1, then 2 (needs a Tier 1 from that god), then 3 (Duo or Legendary).
- Rarity: Common, Rare, Epic, Heroic. Base odds often quoted as Rare 10% and Epic 5% (unverified). The Mirror adds up to +40% Rare, +20% Epic and +10% Legendary or Duo; god keepsakes +10/15/20%.
- Poms: +1 level, diminishing after level 3 (Poseidon's Special gains +28%, +20%, +14%, +10%, +7%).
- Hammers: 2 a run. Four Olympians a run. Hermes takes no slot. Chaos: a curse for a few encounters, then a blessing.

**Hades, scale (chapter 01 §5):**
- Zagreus has 50 health; the blade does 20, 25, 30 per hit.
- Thug 160 health (elite armour 480); Bloodless 310; Skull-Crusher 420 (armour 1,200).
- Megaera 4,400; Bone Hydra 6,000; Hades 17,000 per bar ×2.

**Hades boons (chapter 02):**
- Attack boons: Aphrodite +50%, Athena and Demeter +40%, Poseidon +30%, Artemis +20% with 15% crit; Zeus, Ares and Dionysus add a rule and no raw bonus.
- Special boons: Aphrodite +80%, Poseidon +70%, Athena and Demeter +60%, Artemis +40%.
- 28 Duos, one per pair of the 8 Olympians. 12 Legendaries.

**Hades Pact (chapter 01 §6):**
- 15 conditions (16 in Hell Mode), max Heat 63 (64 in Hell Mode).
- Speed costs 3 Heat per rank; health +15% and damage +20% cost 1.
- Elite perks: teleport, giant, damage, gravity, ally shield, speed, laser link, decoys, fire trail.

**Encounter generator and alive caps:** see the action-combat-design skill, chapter 02. Tartarus' alive cap starts near 2–3 and rises with depth to 8.

**Slay the Spire:**
- Card rarity: normal fights 60/37/3, elites 50/40/10, shops 54/37/9.
- Rare pity offset: −5% to +40%, +1% per Common seen.
- Elites always drop a relic. Ascension 1–20; the last steps change behaviour (harder movesets, double boss).

**Isaac:**
- Devil room 1% base, +35% for a no-damage boss, +99% for a no-damage floor.
- Sacrifice Room 1/7 (5/14 at full health). Planetarium chance grows when you skip Treasure Rooms.
- Curses change information, not stats.

**Gungeon:**
- Floor-1 boss reward D/C/B/A/S = 10/50/35/4/1%; floor 3 = 0/20/40/30/10%.
- Magnificence downgrade ~80% after 1 top item.
- Room-clear reward chance (10 + Coolness − Curse)%, ramping by 3×1.25^n per dry room.
- 4–8 flows per floor; secret rooms appear 90% of the time.

**Dead Cells:**
- Enemy tier by biome: 1–3, then 3–7, then 7–13, up to 24–27.
- Scrolls fixed per biome (2 Power at first, then up to 4 Power + 2 dual).
- Boss Cells 0–5 cut healing first. Cursed chest: one-hit death until 10 kills. Challenge Rift 20% per biome.

**Risk of Rain 2:**
- Difficulty coefficient = (playerFactor + minutes × 0.0506 × difficulty × players^0.2) × 1.15^stages.
- Each enemy level: +30% health, +20% damage. Chests 79.2/19.8/0.99%; price = base × coefficient^1.25.

**Balatro:**
- Ante targets 300, 800, 2k, 5k, 11k, 20k, 35k, 50k: exponential, which forces ×Mult synergies.
- Jokers 70/25/5% Common/Uncommon/Rare; 5 slots. Boss Blinds don't repeat until all have been seen.

**Returnal:**
- Proficiency capped per act (15, then 30). Parasites show their plus and minus up front.
- Adrenaline: kill without being hit to level up; one hit resets it.

---

## 4. Checklists

### 4.1 The Giver Template (a Hades god)
- [ ] One-sentence signature ("X makes enemies Y"), a colour, a sound, a voice, a door icon.
- [ ] Five slot boons (attack, special, cast/gun, dash, super/call) that all carry the signature.
- [ ] Raw-versus-rule trade: pure-rule givers pay little or no raw damage; pure-% givers pay the most.
- [ ] Tier-1 passives: one revenge (when hit), one defence or sustain, one economy or odd.
- [ ] 3–5 Tier-2 amplifiers that need the signature (more bounces, area, duration, potency, damage vs the status).
- [ ] One Legendary that changes a rule, gated by Tier 2.
- [ ] One Duo with *each* other main giver (n givers means n(n−1)/2 duos), needing one slot boon from each.
- [ ] A status that other givers' boons read (cross-giver vocabulary).
- [ ] The arena and enemy roster supply the situation the signature needs (crowds, walls, bullets, armour).
- [ ] Lines that react to the run (see game-writing).

### 4.2 The offer screen
- [ ] The door shows the giver or reward kind; the offer mixes kinds (build, safety, odd).
- [ ] 3 cards; the elite or skull room gives better rarity, not just more cards.
- [ ] Exchanges pay (+1 rarity, same level); at most one exchange per offer.
- [ ] Duos and Legendaries are strongly weighted when eligible.
- [ ] Rarity always visible by colour; numbers shown as differences from what you hold.
- [ ] Effects in one line in Hades' grammar; statuses as icons taught once.
- [ ] Pity rules for dry spells; a few rerolls per run as meta rewards.
- [ ] The pool narrows as the run goes (4 givers per run), so later picks deepen the build.

### 4.3 The room list
- [ ] At least 6 room *rules* besides "kill all waves" (see chapter 05's catalog).
- [ ] At least one risk door (skull, elite or miniboss) per third of the run, with better rarity.
- [ ] At least one no-fight room with a character and a 3-way choice (Sisyphus, Eurydice, Patroclus).
- [ ] A gamble (Chaos gate, shrine, cursed chest) paid in health or money.
- [ ] A room that reacts to the player's state (no-hit, speed, health).
- [ ] Each special room has unlock, depth window, gap, cap and probability written in data.
- [ ] Encounter templates per third of the run; the last third has threats the first didn't.
- [ ] A breather rule: at most 3 fights in a row without a non-fight beat.
- [ ] A shop before the boss.
- [ ] New room kinds unlocking across the first 20+ runs.

### 4.4 The run skeleton
- [ ] Fixed length, boss position, and miniboss and shop windows.
- [ ] An identity-forming pick within the first 2–3 rooms (Hades' first chamber boon, steered by keepsake).
- [ ] Expected picks per run high enough for a Duo or Legendary to be eligible in most runs (run the Build-Eligibility Sim).
- [ ] Spikes placed before tests (shop before the boss, miniboss mid-run).
- [ ] Sub-biomes or acts that change enemies and hazards, if the run is one biome.

### 4.5 The difficulty ladder
- [ ] A written target for runs-to-first-clear, measured with a bot and with playtests.
- [ ] Opt-in conditions priced by how much they change play; rewards for each step.
- [ ] Conditions mostly behavioural (speed, perks, fewer choices, timers, boss moves), few numeric.
- [ ] An accessibility toggle that grows with deaths (God Mode), not an easy mode that skips the loop.

---

## 5. Diagnosing complaints

| The player says | Likely causes | Check | Chapter |
|---|---|---|---|
| "Not interested in new upgrades" | outscaling; invisible effects; too few picks for builds; upgrades for unused verbs | Gap Chart, Verb-Share, Build-Eligibility Sim, Changed-What | 03, 04, 07 |
| "No real choice" | same-kind offers; a dominant card; doors too alike; no cost to choosing | Three-Card, Door Test, pick-rate data | 03, 07 |
| "Enemies get boring and easy" | pressure scaling in number not kind; fixed health with growing damage; low alive cap; same roster all run | Gap Chart; new kinds per third; elite perks | 04 |
| "Too hard" or "unfair" | speed without tells; off-screen hits; spikes from random mixes | deaths by room kind; tells (action-combat-design) | 04 |
| "Every room is the same" | one room rule; no injected rooms; enemy mixes that average out | Five-Room Recall; room-list checklist | 05 |
| "Systems feel fake, bland, not thought out" | the system exists but its surroundings don't feed it (no customers, no visibility, no cost, no scarcity) | Customer Test; Changed-What; law 23 | 02, 07 |
| "Upgrades too strong" | raw % stacking with no new threats; additive bonuses compounding | Gap Chart; hits-to-kill targets | 04 |
| "Why replay?" | meta adds numbers, not kinds; nothing new in runs 3–10; no story response | unlock pacing; hooks per run | 06 |

---

## 6. Questions to ask of any design

**Upgrades:**
- What does the player do differently after taking this? What do they see and hear when it fires?
- Which enemies and rooms make it shine, and do they appear in this run's next five rooms?
- What does it combine with? Can a player discover that without a hint?
- Why would someone *not* take it? What does taking it cost?

**Choice:**
- At this door, what does each option offer the player who needs, and the player who wants?
- Is the best door obvious? Is the best card obvious?

**Scaling:**
- What's new at depth N that the player hasn't answered before?
- After the best pick at room 3, how many hits does a standard enemy take at room 6? Is that the target?
- Which pressure lever did we last pull? If it was health or damage, what *kind* lever could replace it?

**Structure:**
- Where does the run test the build? Does the test pay the investment?
- What's the chance this run contains at least one rare room? Which rule controls each one?
- What does run 10 have that run 1 didn't? Run 30?

**Meta:**
- What does a failed 4-minute run give the player, in at least two hooks?

---

## 7. The chapters

| Chapter | Open when |
|---|---|
| `01-hades-run-and-rooms.md` | You need Hades' exact run structure, room kinds and spawn rules, reward kinds, rarity, Poms, Hammers, Chaos, Hermes, enemy and boss health, Pact table, Mirror, Contractor, keepsakes, unlock pacing |
| `02-hades-boon-catalog.md` | Designing a giver or boon: per-god catalogs with numbers, the raw-versus-rule exchange rate, all 28 Duos, the giver template |
| `03-upgrades-offers-economy.md` | Why upgrades excite; want versus need; offer systems and odds in Hades, Slay the Spire, Isaac, Gungeon, Dead Cells, RoR2, Balatro, Returnal; rarity, pity, spike timing; shops and currencies |
| `04-power-curve-and-scaling.md` | Difficulty against power: how each reference game scales, the ranked pressure levers, keeping upgrades strong while pressure rises, measuring outscaling |
| `05-variety-and-surprise.md` | Room and event catalogs for six games, structure patterns, injection rules, rare-event rates, the room-list checklist |
| `06-meta-progression-and-replay.md` | Hooks, Hades' meta systems, unlock pacing in six games, narrative as a hook, meta anti-patterns |
| `07-anti-patterns-and-audit.md` | Anti-pattern catalog (symptom, cause, fix, test) and a 10-step audit procedure for a Hades-like |
| `08-sources.md` | Every source with its URL, and what was and wasn't verifiable |

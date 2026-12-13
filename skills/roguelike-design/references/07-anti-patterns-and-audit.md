# Anti-patterns, and how to audit an action roguelite

Each anti-pattern below lists its symptoms (what players say and what data shows), its cause, a fix with the reference game that shows it, and a test.

## 1. Anti-patterns

### False choice
- **Symptoms:** "there's no real choice"; picks take 1–3 s, or players hesitate only because the text is confusing; pick rates for each card are near-uniform, or one card is near 100%.
- **Causes:**
  - three options of the same kind (three slot upgrades for one slot);
  - one option always best (+50% damage next to a niche trade-off);
  - options that only matter in situations the game never makes;
  - replacing something held with no gain.
- **Fixes:**
  - Mix kinds in every offer: build card, safety card, odd card.
  - Make the door the main choice (Hades: which god or reward).
  - Make exchanges pay: Hades raises rarity by one.
  - Make situations recur so niche cards aren't dead.
- **Test:** for each offer, can you name a player who'd take each card? If not, a card is fake.

### Dominant strategy
- **Symptoms:** one verb or build deals most of the damage (more than 70%); other verbs are used a few times per run; a bot or tester wins the same way every run.
- **Causes:** one verb is safest and strongest; enemies don't punish it; upgrades for other verbs are weaker or invisible.
- **Fixes:**
  - Enemies that each want a different answer (armour for breakers, flyers for ranged, crowds for area attacks, shields that turn to face you).
  - Resources linked to verbs (Hyper Light Drifter's sword hits recharge the gun).
  - Make the boring strategy merely fine, not optimal.
- **Tests:** the lazy-player test (`game-design` skill, gate 4): play only the safest way. Does it win? Also stack the strongest option and see whether it breaks the run.

### Flat power curve (outscaling)
- **Symptoms:** "enemies get super boring and easy"; late rooms shorter than early ones; zero-damage rooms in the second half; time-to-kill falling with depth while enemy kinds stay the same.
- **Cause:** pressure rises in number (damage ×1.35) but not in kind; enemy health is fixed per role at every depth; the number of enemies alive at once is too low for area, chain and status upgrades to matter.
- **Fixes:**
  - New enemy kinds and elite modifiers per third of the run (chapter 4, §3).
  - Armour that needs breaking.
  - Minibosses.
  - More enemies alive at once, with attack tokens to keep it fair.
  - Opt-in Heat.
- **Test:** chart time-to-kill, health lost and clear time by depth (chapter 4, §5).

### The stat treadmill
- **Symptoms:** "upgrades feel fake"; the player can't say what changed after a pick.
- **Cause:** most upgrades are +X% on a number the player can't see; enemies scale by the same numbers.
- **Fix:** each giver's slot boons carry a visible rule (status, knockback, deflect, chain). Legendaries change rules. Rarity scales visible numbers. Show damage numbers and status icons.
- **Test:** watch a player for 30 s after a pick and name what's different on screen.

### Invisible upgrades
- **Symptoms:** "I don't notice them"; players forget what they took.
- **Causes:** no VFX, sound or text when the effect fires; effects fire in situations the player isn't looking at; effects on verbs the player rarely uses.
- **Fixes:**
  - Every proc gets the giver's colour, a sound and a number.
  - Upgrades show on the body.
  - A visible change to the verb on the first boon (in Hades every boosted hit carries the god's colour and effect, such as lightning arcing off each Zeus strike).
  - A run-summary screen showing damage dealt by each boon.
- **Test:** mute the HUD, play a room, and ask the player to list their boons from what they saw.

### Sameness
- **Symptoms:** "every room is a box", "rooms play the same", "nothing surprising".
- **Causes:** many layouts but one room rule; enemy mixes that average out; no special rooms or events; the same NPC lines.
- **Fixes:**
  - Room kinds with different rules (chapter 5 catalog).
  - Encounter templates.
  - Injected rare rooms with spacing rules.
  - Sub-biomes with new enemies and hazards.
  - NPC rooms with 3-way choices.
- **Test:** describe the last 5 rooms of a run without naming layouts. If they all say "killed waves", it's sameness.

### Too much text
- **Symptoms:** "confusing"; long picks; players skip reading; term definitions everywhere.
- **Causes:** effects that need a paragraph; jargon; conditional chains; flavour text in the offer.
- **Fixes:**
  - One-line effects in Hades' grammar ("Your Attack inflicts Doom") with a number and a term the game teaches once.
  - Icons for statuses.
  - Numbers diffed against what you hold.
  - Show, don't tell: a preview animation of the effect.
- **Test:** can a new player read and choose in under 8 s, and explain the pick after?

### The run is too short for a build
- **Symptoms:** duos and legendaries rarely appear; builds never "come together"; upgrades feel unimportant.
- **Cause:** about 5–8 picks per run. Hades gets roughly 12–18 boons (an estimate) plus Poms, Hammers and others over about 37 chambers, and its rule-changers sit behind Tier-2 prerequisites.
- **Fixes:**
  - More picks per room early (two rewards in the first room).
  - Lower prerequisites for Tier 3.
  - Rewards in fight-free rooms.
  - Make each pick bigger.
  - Add biomes (lengthen the run).
  - Narrow the giver pool per run (Hades: 4 Olympians) so picks concentrate.
- **Test:** simulate offers for 100 seeded runs and count how often a Duo or Legendary becomes *eligible* by the boss.

### Punishing variance
- **Symptoms:** "the run was decided by room 2"; deaths cluster on one room kind; players reset runs.
- **Causes:** output randomness, unrecoverable bad offers, a death spiral (low health leads to no healing).
- **Fixes:** pity timers, rerolls (Hades' dice), need-options in offers (health), shops before bosses, guaranteed early build pick.

### Fake difficulty
- **Symptoms:** deaths come from off-screen hits, unreadable tells or the camera; "unfair".
- **Cause:** pressure raised with speed or simultaneity without readability.
- **Fixes:** tells scale with threat, attack tokens, spawn markers, camera rules. See `game-design` chapter 05 and 07.

## 2. Audit procedure for a Hades-like

1. **Write down the run's skeleton:**
   - room count;
   - door count per room and reward kinds with weights;
   - boss and miniboss positions;
   - shops and breathers;
   - picks per run (expected and range);
   - how many givers can appear per run.
2. **Diff against Hades' Tartarus** (14 chambers, roughly 5–7 boons as an estimate, 1 miniboss, 1 shop before the boss, Sisyphus, a Hammer chance, Chaos and Trial windows) and Hades' whole run. Note what's missing *by kind*.
3. **Per giver, check the template** (chapter 2, §1):
   - a one-sentence signature;
   - five slot boons that carry it;
   - revenge, defence and economy passives;
   - Tier-2 amplifiers with prerequisites;
   - a rule-changing Legendary;
   - one Duo with each other giver;
   - colour, sound, voice and door icon.
4. **For every upgrade family,** list which enemies and rooms make it valuable. Families with no "customer" are dead.
5. **Instrument a run** (or a bot). Per room, record:
   - depth, room kind, encounter template;
   - enemies spawned and alive peak;
   - health lost;
   - clear time;
   - damage by verb and by upgrade;
   - picks with options shown, time to pick, rerolls and skips.
6. **Chart against depth:**
   - time-to-kill per role;
   - health lost;
   - clear time;
   - verb share;
   - peak alive.
7. **Check the offer model:** for 100 seeded runs, count picks, distinct givers met, Duos and Legendaries eligible and taken, and exchanges offered. Look for dominant picks (rate above 60% when offered).
8. **Check room variety:** list room kinds seen per run and per 10 runs. Is there a rare kind in most runs? Are there repeats within a run?
9. **Playtest questions** (ask after a run, don't lead):
   - Which pick did you most want? Which did you regret?
   - When did you feel strongest? When did you feel in danger?
   - Which room do you remember? Which enemies made you change what you were doing?
   - What would you do differently next run?
10. **Turn findings into hypotheses with the fix copied from a reference game,** then test one change at a time.

## 3. Questions to ask of any upgrade

- What does the player do differently after taking it?
- What will they see and hear when it fires?
- Which enemies and rooms will make it shine, and how soon will they appear?
- What does it combine with? Is that discoverable without a hint?
- Why would someone *not* take it?
- At Common, is it worth a slot compared with the giver's other cards and other givers'?
- Does it scale with rarity and Poms in a way the player can read?

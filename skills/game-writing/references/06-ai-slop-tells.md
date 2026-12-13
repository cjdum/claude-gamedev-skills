# 06. The tells of AI-written dialogue, and the fixes

Readers now spot machine prose quickly, and a player who spots it stops trusting every line. Wikipedia's editors keep a field guide to signs of AI writing in articles; most of it transfers to fiction, and game dialogue has its own tells on top. Research on LLM fiction keeps finding the same things: clichés, little subtext, characters drifting into one voice, and bland comedy tropes. The individual phrase matters less than how densely the tells pile up.

## General tells (from Wikipedia's list, adapted)

| Tell | What it looks like | Fix |
|---|---|---|
| Inflated significance | "a testament to", "pivotal", "stands as" | Say the plain fact or cut it |
| Avoiding "is" | "serves as", "boasts", "features" | Use "is" |
| Negative parallelism | "It's not X, it's Y", "not just X but Y" | Say Y |
| Rule of three | lists and escalations in threes by reflex | Use one, or two, or four |
| Elegant variation | one person called by four names | One name, always |
| Vague attribution | "they say", "people talk" | Who? Or cut it |
| Promotional voice | "vibrant", "nestled", "rich" | Describe something specific |
| AI vocabulary | delve, tapestry, intricate, testament | Plain words |
| Em-dash reflex | dashes everywhere | Full stops |
| Superficial "-ing" tails | "..., highlighting the danger" | Cut the tail |

## Dialogue-specific tells

**1. The two-beat undercut.** A statement, then a second sentence that takes it back, deflates it or reveals the "real" feeling. "I've stopped counting. No, I haven't." "Not here. Totally not here. Coat rack." It's a valid joke shape; the tell is that *every* character does it. Fix: give the shape to one character at most and write the others' lines in their own shapes.

**2. The aphorism.** Balanced, quotable lines that sound deep and mean nothing: chiasmus, "that's the whole difference between us", "everything X, once you Y". Fix: ask what the speaker wants the listener to *do*, and have them say that.

**3. Mystery bait.** Vague hints at secrets: "There are shots I haven't shown anyone." "Think hard about where you go afterward." The model knows mysteries are good, so it scatters hints with no thread the player can follow. Fix: hints must point at something the player has seen, and lead somewhere they can go.

**4. Telemetry narration.** The character reads out the condition that fired the line. "You use Deadeye often, and I like that." Fix: react to what the stat *means* to this person, or tie the line to an event the player remembers.

**5. Everyone is witty, nobody is a person.** Every character is dry, sardonic, deadpan. Fix: the voice-sheet table; push the cast apart on every axis.

**6. Explaining the joke / naming the feeling.** "Unrelated!", "Sorry. Bad time.", "I'm not angry, I'm concerned." Fix: cut the second sentence.

**7. Faux-specific detail.** A random sensory flourish to sound literary ("it smelled like pennies"). Fix: details must be ones this character would notice, and ideally connect to something.

**8. Lore drops dressed as banter.** "My world has no oceans left." The line exists to explain the setting. Fix: put the fact in the world, or have the character want something that implies it.

**9. Generic quips.** Lines that fit any action game: "Make it count", "Let's dance", "Make me look good". Fix: the swap test. If a character from another game could say it, cut it.

**10. Nouns without anchors.** The model knows the bible, so lines drop names and events the player has never seen. Fix: the "player has seen" list (SKILL.md §7).

**11. Exclamation marks as personality.** Enthusiasm by punctuation. Fix: enthusiasm by what they want and do.

**12. Slogan voice.** Characters speak like ads, everyone with a tagline. Fix: slogans belong on signs. People talk.

**13. One-line twists.** Big revelations stated flat in a closing line ("Free to be sold. Of course it is."). Fix: twists are shown and discovered; a line can confirm one, never deliver one cold.

**14. Uniform length.** Every line 10–20 words, two sentences. Fix: vary it hard. Some one-word, some run-on.

**15. Perfect composure.** Nobody stammers, interrupts, is wrong, or repeats themselves. Fix: let people be messy in ways true to them.

**16. Volume over quality.** Hundreds of near-identical variants per condition. Fix: five great lines per condition beat fifty, and the variants must differ in *content*, not wording.

## A rewrite procedure for a slop-heavy script

1. **Cut first.** Delete every line that fails the cold-reader test or leans on an unseen noun. Expect to delete most.
2. **Fix the canon** and the glossary (one name per thing).
3. **Rebuild the cast table** (chapter 02) and assign each person a different engine and sentence shape.
4. **Write the fallback lines first,** five per character, read aloud with names covered.
5. **Write situational lines only for conditions a player would notice.**
6. **Run the anti-slop checklist** (SKILL.md §4) on every line.
7. **Ship small slices to the writer or designer** and keep what survives play.

## Self-test prompts

- "If I read this aloud to a friend, would they ask 'what?'"
- "Could another character say this?"
- "Is the second sentence needed?"
- "What has the player seen that makes this make sense?"
- "Does this make the game better to play, or only longer?"

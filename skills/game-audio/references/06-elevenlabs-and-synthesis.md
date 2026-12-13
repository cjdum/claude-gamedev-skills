# Chapter 6: Making the sounds: ElevenLabs prompts, Csound and NumPy

## 1. ElevenLabs Sound Effects

**API** [src: official API reference]
- `POST https://api.elevenlabs.io/v1/sound-generation`, body: `text` (required), `duration_seconds` (0.5 to 30; null lets the model choose), `prompt_influence` (0 to 1, default 0.3; higher follows the prompt more literally and varies less), `loop` (bool, v2 model only), `model_id` (`eleven_text_to_sound_v2`). Query `output_format` (default `mp3_44100_128`; `wav_44100`/`pcm_*` need a higher tier).
- Minimum duration is 0.5 s in the API (the product page says less; trust the API). For a click, ask 0.5 s and trim.
- Cost is about 40 credits per second when a duration is set. Generate candidates in batches, keep every raw file, never pay twice.

**Prompting** [src: official prompting guide; prac]
- Describe the **sound**, not the scene or the story. "A sword cuts a demon" gives a soundtrack moment; "short metallic blade slice, close-mic, dry, sharp transient, quick decay, no reverb, no music" gives a usable asset.
- The model understands production vocabulary: *one-shot, loop, impact, whoosh, foley, close-mic, dry, stem, braam, glitch, drone, riser, transient, tail, sub, punchy, crunchy, granular, analog synth, 8-bit*; and musical terms (key, BPM).
- Ask for **one layer at a time** and layer them yourself (the docs advise this for sequences). A layered sound you assemble is consistent across variants; a single prompt for "the whole gunshot" gives five unrelated gunshots.
- Always add the negatives that matter for game assets: *no reverb, no music, no voice, no background noise, single hit, isolated*.
- Name the material and the size: "small brass cartridge", "heavy steel door", "wet meat", "ceramic tile". Name the speed: "fast", "slow".
- Pattern: `[length/shape] [material/source] [action], [mic/perspective], [tone words], [negatives]`.
  - Melee body: "short heavy punch into wet meat, close-mic foley, dry, low thud with a crunchy transient, 0.3 seconds, no reverb, no music"
  - Blade transient: "short bright steel blade impact, metallic snap, close-mic, dry, very fast attack, quick decay, single hit"
  - Whoosh: "fast short whoosh of a blade through air, close-mic, dry, rising then falling, no impact, no reverb"
  - Revolver report: "single revolver gunshot, close-mic, dry, punchy crack, short, no echo, no reverb, no music"
  - Gun mechanics: "revolver hammer cock, small precise metal click, close-mic foley, dry, no reverb"
  - Enemy tell: "rising alien charge-up whine, organic and electric, 0.8 seconds, builds to a sharp peak, dry, no music"
  - Creature hurt: "short alien creature pain squeal, wet, gritty, 0.4 seconds, dry, no reverb"
  - UI: "soft futuristic UI confirm click, warm, two short rising tones, gentle attack, dry, no reverb" (then pitch to key)
  - Ambience: "loopable low industrial room tone, distant machinery hum, no tonal whine, no voices, no music", with `loop: true`
- `prompt_influence`: 0.3 to 0.5 for most; up to 0.7 when the first batch ignores a key word; lower (0.2) to get more varied takes of an ambience.
- `duration_seconds`: always set it for one-shots (a short duration forces a short sound); leave it null only for exploration.
- **Gotchas** (seen in practice): long tails and baked-in room reverb even when told "dry"; music beds or melodic tones under effects; a soft pre-roll before the transient (onset 20 to 120 ms late); takes of one prompt at very different loudness; a "beep" or tonal ring in electronic prompts; sub-only booms for words like "heavy", "deep", "bass".

**Pipeline per sound**
1. Write the spec first: role, frequency lane, length, priority, how often it plays (chapter 2).
2. Generate 4 to 6 candidates per layer. Keep raw files.
3. Condition each: trim to the transient (onset under 5 ms), DC removal, 2 ms fade-in if needed, 10 to 30 ms fade-out, cut the tail where it falls 50 dB under the peak, high-pass at the lane's floor, gentle low-pass if fizz above 10 kHz isn't wanted.
4. Measure with `scripts/audio_check.py` and **reject** by the thresholds in SKILL.md §6. Rank the survivors by distance to the reference profile for that sound family.
5. Level the chosen takes to one momentary-max within 1 dB.
6. Check the pool's similarity (`audio_check.py pool`): takes must be variations of one sound (similarity 0.6 to 0.97), not five different sounds.
7. Render the event in context (chapter 5 §4) with its neighbours before accepting.

## 2. Synthesis in Csound and NumPy

Synthesis gives exact control and perfect consistency across variants. Use it for UI, babble, sub layers, transients, tells, risers and drones; use ElevenLabs for organic material (flesh, creature voices, foley, crowds).

**Building blocks**
- Envelopes: exponential decays (`exp(-t/tau)`), tau 5 to 30 ms for clicks, 30 to 150 ms for bodies, 100 to 400 ms for subs. Attack ramps of 1 to 5 ms (never 0 samples, it clicks; never above 10 ms on an impact, it softens).
- Pitched sub: a sine starting at 90 to 150 Hz dropping to 40 to 55 Hz over 80 to 250 ms (exponential), then add its 2nd and 3rd harmonics at -10 to -14 dB (or soft-saturate with `tanh(drive*x)`) so it is audible on laptop speakers.
- Transient: 2 to 15 ms of noise, band-passed (1 to 8 kHz), sharply enveloped; or a single-cycle click filtered; mix 6 to 12 dB above the body for the first 5 ms.
- Body: a filtered noise burst (band-pass 200 Hz to 2 kHz, resonance moderate) or a pitched membrane (2 to 4 inharmonic partials, ratios like 1, 1.59, 2.14, 2.65 for a drum/plate), 30 to 150 ms.
- Metal: inharmonic partials (FM with non-integer ratio, or a modal bank with 6 to 12 partials at ratios such as 1, 2.76, 5.40, 8.93), short decays for small objects.
- Whoosh: pink or white noise through a band-pass whose centre sweeps up then down with the motion (400 Hz to 3 kHz to 600 Hz) and an amplitude envelope peaking at the fastest point; 120 to 300 ms for fast swings.
- Riser / tell: noise or saw with a rising band-pass or pitch over the wind-up length, ending exactly at the strike frame, plus a short "lock" transient at the end.
- Drones / beds: several detuned oscillators or filtered noise layers with slow random modulation (0.05 to 0.3 Hz); no single steady sine above 1 kHz; loop lengths in prime-ish ratios.
- Reverb in synthesis: keep one-shots dry; give the game one reverb send per space.

**Csound notes**: score each layer as its own instrument, render with `csound -o out.wav file.csd`, use `0dbfs = 1`, `expseg`/`transeg` for envelopes, `butbp`/`butlp`/`moogladder` for filters, `foscili` for FM, `rand`/`noise` for noise, `vco2` for band-limited saws and pulses (never naive `oscil` with a saw table at high pitch: aliasing). Render variants by changing the seed (`seed` opcode) and small parameter offsets in the score.

**NumPy/SciPy notes**: generate at 48 kHz in float64, filter with `scipy.signal.butter(..., output="sos")` + `sosfilt`, band-limit any saw/square (sum harmonics below Nyquist or use PolyBLEP), end every file with a zero sample and a fade, write 24-bit or float WAV, keep a seed per variant for reproducibility. Normalise by momentary loudness, not peak.

## 3. Music from another source (another AI model, a composer, a library)

- Treat delivered music like any asset: measure tempo, key, loudness, sections and loop points; reject what doesn't fit.
- Never cut music by script at arbitrary times: cut only at bar lines computed from the tempo and the first downbeat (verify the downbeat by onset strength), cross-fade over 1 beat or more, keep key compatibility between joined sections (same key or a related one: relative major/minor, a fifth).
- A theme should be shared across contexts (title, home, combat, boss, ending) as arrangements; disconnected tracks with no shared motif make the game's music feel random.

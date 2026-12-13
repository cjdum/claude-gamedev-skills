# 04. VFX quality and readability

**Summary.** Good game VFX first tell the player a gameplay fact (where, how big, how long, whose), then theme it, then get out of the way. Riot's VFX style guide breaks this into gameplay, value, colour, shape and timing, with the goals of clarity, less clutter, theming and surprise. Readability in a top-down game is a strict priority order enforced with value, saturation and reserved hues.

---

## 1. The League of Legends VFX style guide (paraphrased)

- **Focus:** a clear primary shape communicates the effect's purpose at a glance; secondary elements support it with lower value and saturation. Inventive effects that distract fail. Example: for an area spell, the border is the primary element because it tells the radius.
- **Scale of importance:** match size and intensity to the ability's importance so players feel build-up and payoff. A basic attack must not look like an ultimate.
- **Value range:** avoid pure black and pure white as the main body; build from the mid range. The wider an effect's value range, the more focus it pulls.
- **Glow:** pushes value range and contrast, communicates power, direction and duration, but must not drown the action.
- **Saturation:** draws attention like value does; avoid the extremes so effects don't merge with the environment or UI.
- **Complementary colours:** one dominant, one secondary. Competing colours create noise. Follow conventions players know (heal green, frost blue, fire and gunpowder orange-red).
- **Hand-made shapes:** hand-drawn and hand-painted shapes, mixing soft and hard edges, no superfluous detail, no contradictory stacked shapes.
- **Motion:** blur and smear along the path tell direction, power and travel.
- **Timing:** anticipation, payoff, then time to read it. Lead the brain with anticipation and then overload it at the moment it's waiting for.
- **Length:** if an effect feels long, it's far too long. Long effects clutter fights and hide other information.
- **Conventions:** strong verticals for knock-ups, and similar intuitive conventions, rather than reinventing per effect.

## 2. Further principles (VFX Apprentice, practitioners)
- Effects teach how to play; readability first.
- Shape is the main way an effect speaks.
- Value is the strongest tool for directing the eye; decide a "visual budget" per effect.
- Primary colour with secondary support.
- Particles should die once they've communicated, which also saves performance.
- Compose effects like posters or comic panels: guide the eye to the most important part.
- Check value contrast in greyscale before colour.
- Fill rate (overdraw) is the performance enemy; big soft translucent sprites cost more than many small ones.

## 3. The anatomy of a hit (a template)

| Phase | Frames at 60 fps | What shows |
|---|---|---|
| Anticipation | 4-12 | gathering light, a glint, a pose, a charge sound |
| Impact peak | 1-3 | the brightest, biggest frame: a white core, a flash shape, hit-stop, screenshake |
| Body | 3-8 | the coloured shape: arc, ring, beam, burst |
| Dissipation | 6-20 | smoke, embers, sparks falling with gravity, a fading decal, a light dimming |
| Residue | 0.5-5 s | scorch decal, debris on the floor, a dying glow on geometry |

- Front-load: most change happens early; ease out, never linear.
- Add a light (a short OmniLight3D pulse) so the effect lights the floor, walls and actors. This is the biggest single fix for "PNG on the ground".
- Debris and sparks should land and bounce once (particle collision), then settle.

## 4. Edgerunners and HLD vocabularies for effects

**Edgerunners / Trigger:**
- graphic flat shapes in pure accent colours;
- full-frame flashes of a solid or inverted colour on the biggest hits only (one or two frames);
- held, stepped frames (animate on twos or threes) for impacts;
- afterimage trails in shifting hues for speed moves (each ghost a different shade);
- hard speed lines and geometric shards;
- bleached, blown-out white for overload moments.

**Hyper Light Drifter:**
- crisp, pixel-shaped bursts and square particles;
- one to three colours per effect;
- strong negative space round impacts;
- magenta and cyan against dark teal or violet;
- short, punchy timing.

## 5. Readability for top-down and isometric action

**The priority order** (highest first): telegraphs and danger, the player, enemies, pickups and interactables, exits and landmark, midground props, floor and walls.

**Tools:**
- **Reserved hues:** list the hues gameplay owns (danger, the player, player power, pickups) and ban them from environment emissives and set dressing.
- **Value bands:** floor in a narrow mid-dark band; actors brighter or rimmed; telegraphs the brightest thing on screen.
- **Silhouettes by role:** each enemy role has a distinct silhouette and size class (Diablo III: classes read at a glance).
- **Rim and outline:** the player gets a unique rim or outline colour; enemies a shared enemy colour family.
- **Background suppression:** desaturate and darken the far background and void.
- **Telegraph rules:** the shape shows the exact area; it fills or tightens to show time; it never moves after it's committed.
- **Clutter caps:** limit simultaneous particles per effect; fade old decals; never let VFX cover the player's model for more than a few frames.

**Tests:**
- greyscale and squint (§7 of SKILL.md);
- drop every enemy on every floor material;
- a "max chaos" still (the most effects at once): can you find the player in under a second?

## 6. Pitfalls
- Every effect at full white and full saturation, so nothing leads.
- Additive flat circles and rings lying on the floor with no light, debris or decal.
- Upgrades that only recolour an effect.
- Enemy and player effects in the same hue.
- Effects longer than the action they describe.
- Big translucent sprites over the player during combat.
- Effects tuned at a close camera that vanish at the game camera, or effects tuned for the game camera that look like flat cards in a close-up.

## 7. Questions to ask
- What is the one gameplay fact this effect shows? Is its primary shape that fact?
- Is the peak frame the brightest frame, and does it come early?
- Does it light the world? Does anything stay behind?
- Can you tell whose effect it is from colour alone?
- Is it in proportion to its power compared with the rest of the kit?

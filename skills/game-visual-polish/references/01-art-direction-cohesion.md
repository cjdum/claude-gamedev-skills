# 01. Art direction and cohesion

**Summary.** A look is cohesive when a small set of rules (palette, value, shape, line, materials, light, motion) is applied to every asset without exception. The reference games all got there by subordinating art to gameplay, by assigning colour per area from story tone, and by picking a rendering vocabulary narrow enough that one team could apply it everywhere. Cheapness comes from breaking the rules: mixed fidelity, random hues, placeholder primitives next to finished models.

---

## 1. What the reference games actually do

### Hyper Light Drifter (Heart Machine; Alx Preston)
- **Influences:** Preston names Miyazaki, especially *Nausicaä*, as the main influence: beautiful animation and design are what make a world feel alive. Critics also see Moebius and Franco-Belgian comics. The genre feel is "ancient technology in a dying landscape".
- **Colour against decay:** the game rejects the idea that a bleak, ruined world needs greys and browns. Saturated magentas, cyans, teals and warm oranges sit on top of grim content (corpses, ruins, disease). The beauty and the horror arrive together. Preston described wanting to forge colour with dark, eerie wastes and intimidating landscapes.
- **Areas by palette:** each region owns a dominant palette (for example, a cold teal and violet north and a scorched red-orange east). You always know which area you're in from colour alone.
- **Ruins and giants as terrain:** the titans' corpses are the landscape: ribcages overgrown with moss, a hand reaching from a lake, bodies wrapped round mountains. Scale and implied history do the storytelling. There's no text.
- **Simplified geometric forms with rich asset detail:** the shapes are simple and graphic, and the surface detail inside them (cracks, vegetation, tech panels) is dense. That is the primary, secondary and tertiary hierarchy in pixel form.
- **Camera as director:** the camera pans toward points of interest without taking control, and frames each screen like a stage set.
- **Negative space:** large calm fields of a single colour (water, grass, floor) frame small, dense, high-contrast clusters. The player's eye goes to the cluster.
- **Wordless story:** NPCs "speak" in picture panels. The world, not text, carries the plot.

### Hades (Supergiant; Jen Zee, environment art Joanne Tran)
- **Design-led:** Supergiant describes itself as a game-design-led team. Early art ideas are disposable until the gameplay and narrative settle.
- **Line and shadow:** the style moved from painterly to pen and ink partly because ink was faster for a game with far more assets. Consistent contour weight; solid black shadows sculpt form (chiaroscuro), and the same black is used in environments.
- **Region palettes from story tone:** Zee and the writer define each zone's tone first, then its palette. Tartarus: cold greys into sickly greens, metal. Asphodel: crimson and purple, a burning river, arena edges falling into total black. Elysium: greens and blues, bright and Edenic, deliberately far from the regions before it. Temple of Styx: palace architecture plus Tartarus's metal.
- **Rim light that follows silhouettes:** ambient light traces the edges of characters and set pieces in bright, sometimes acidic colours. Saturated accents break up large flat areas.
- **Scale of craft:** about 1,400 environment textures, 32,000 frames of FX animation, and 68 models. Every chamber is hand-composed. Variety is a production budget, not a trick.
- **Arena edges:** play spaces float in darkness or drop away into void. Dark foreground silhouettes (pillars, chains, ledges) frame the bottom of the screen and give depth. (Observation from play, not a developer quote.)

### Cyberpunk: Edgerunners (Studio Trigger)
- **Heightened but grounded:** Trigger kept 2077's world but pushed colour and graphic shape harder. The 1980s idea of the future (high collars, chrome, odd sunglasses) runs through it.
- **Colour intensity:** reflective clothing and fluorescent buildings pop, but even ordinary hues are pushed brighter than real life. The palette is saturated pinks, cyans, yellows and deep blue-black shadows.
- **Motion as colour:** the Sandevistan scenes show every frame of slowed motion, each in a different shade, leaving rainbow afterimage trails. Old anime technique, revived.
- **Framing:** critics single out how deliberately people and things are placed in frame.
- **Graphic peaks:** for the biggest moments, the image goes flat and graphic (solid colour fields, inverted values, bleached white), then snaps back. Use this sparingly, for peaks only.

### Diablo III (Blizzard; Christian Lichtner, GDC 2012)
- Art subordinated to gameplay; every frame layered into background, midground action and foreground UI.
- The background is dimmed and stylised so it never competes with the action. High-contrast character lighting.
- Strong, exaggerated silhouettes so each class and monster reads at a glance.
- Colour schemes tied to story events.
- **An isometric camera makes depth hard to read on big creatures; fix it with contrast and stage lighting.**
- Painterly textures age better than chasing realism.

### Firewatch (Campo Santo; Jane Ng, GDC 2015)
- **Start from key art** (Olly Moss's poster) and build the 3D look outward from it.
- Layered colour planes and fog for depth. The sky is the biggest colour source.
- Simplified flat forms with strong silhouettes and abstract inner detail.
- **Texture detail as a signifier:** important, story-relevant objects get more texture detail than the rest, so detail itself tells the player what matters.

---

## 2. Writing the art bible (one page)

1. **Pillars (three words):** for example, "dying neon frontier", "graphic, crisp, alive", "beauty on top of horror".
2. **Key frames:** one painted or assembled target frame per area at the game camera, and one at a cinematic camera.
3. **Palette per area:** a dominant, a secondary, an accent and the neutrals, with hex values and the share of the frame each may take.
4. **Reserved colours:** the player's rim colour, enemy danger, player power and pickups. Environment emissives may never use them.
5. **Value map:** floor value band, wall band, actor band, sky or void band.
6. **Shape language per faction or area:** angular, rounded, long horizontals, spikes, with three silhouette examples.
7. **Line rules:** outer ink width at the game camera and at a close camera; inner lines yes or no; colour of ink (black, or tinted by area).
8. **Material library:** 8-12 shared materials with roughness and emission rules.
9. **Lighting key per area:** key colour and direction, rim colour, fog colour and density, the practical lights allowed.
10. **Texel density** and scale references (a door, a crate, the player).
11. **Motion style:** frame stepping or smooth, held poses on impacts, VFX timing rules.
12. **Do and don't strip:** six thumbnails of approved and rejected looks.

---

## 3. Making procedural and AI-assisted art cohesive

- **One shader family:** every surface goes through the same toon or ink shader with the same light bands, rim and ink. Procedural boxes and Blender models then share a look.
- **Bevel or ink every edge.** Untreated sharp boxes are the tell of placeholder art.
- **Palette lookup:** quantise or remap albedo to the area palette in the shader (a 1D ramp or LUT per area). AI images and procedural textures then land in the same colours.
- **Shared noise:** use the same world-space noise for grime, wear and colour variation on everything, so details line up across assets.
- **Match the detail level:** if the hero characters are dense Blender models and the props are boxes, either lift the props (bevels, trims, decals, kitbash pieces) or simplify the character for the game camera.
- **AI images as texture source, never as finished geometry:** use them for posters, screens, signage art and trim strips mapped onto real geometry. A billboard of an AI image standing in for a building reads as a PNG at once.
- **Style gate:** approve a sample before generating a batch, and judge samples beside the reference frames.

---

## 4. Pitfalls
- Every light a different neon hue, so nothing leads. Pick a key and an accent per area.
- Saturated albedo leaves nowhere for lighting to go. Keep albedo moderate and let light and emission carry saturation.
- Different line widths on different assets (the player has a thick ink line; the props have none).
- Accent colours that collide with gameplay colours.
- Cinematics using different shaders, post effects or lighting rules from gameplay, so the intro looks like another game.
- Restyling something already approved. Add on top.

## 5. Questions to ask
- Which three words describe this area, and does the still say them?
- Could this asset have come from the same artist as its neighbours?
- What is the dominant colour, and what percentage of the frame is accent?
- Does the greyscale still read?
- Which of our references would this frame sit beside?

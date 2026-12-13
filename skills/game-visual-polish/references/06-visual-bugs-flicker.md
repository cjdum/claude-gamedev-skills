# 06. Visual bugs: flicker, shimmer, popping and broken models (with Godot 4 fixes)

**Summary.** Most "flicker" is one of eight things: depth fighting, transparency sorting, texture aliasing, shadow instability, LOD popping, temporal ghosting, pixel-grid crawl, or a deliberate strobe someone forgot. Diagnose by symptom, reproduce with a still pair, toggle suspects one at a time, and fix the cause.

---

## 1. Method

1. **Describe it precisely:** what flickers (a surface, an edge, a whole object, the screen), when (camera moving, standing still, at a distance, on a hit), and how (stripes, sparkles, popping on and off, a steady blink).
2. **Reproduce in a scenario** that renders two consecutive frames and a moving-camera strip.
3. **Bisect:** hide half the scene, then half again. Turn off post effects one at a time (edge, pixelation, grade, glow, TAA, fog).
4. **Fix the cause.** Blur, TAA and lowering the resolution can hide problems and add new ones.
5. **Keep a regression still.**

## 2. Depth fighting (z-fighting)

- **Symptom:** two surfaces alternate in stripes or patches; worse at a distance and at grazing angles; changes as the camera moves.
- **Causes:** coplanar faces (a decal plane laid on the floor, overlapping walls, duplicate meshes, a floor overlay with a 1-3 cm offset), MultiMesh instances overlapping, a near plane that's very small.
- **Godot facts:** depth precision is limited (32-bit desktop, 24-bit mobile); precision is concentrated near the near plane.
- **Fixes:**
  - replace floor-overlay planes with Decal nodes (they project; no second surface);
  - increase the gap, scaled with camera distance (a far isometric camera needs more than a few centimetres);
  - raise `Camera3D.near` (the biggest lever), lower `far`;
  - remove duplicate geometry; jitter MultiMesh instances slightly so they don't coincide;
  - for intended overlays, use `render_priority` on transparent materials and draw them without depth write.
- **The shadow map has its own z-fighting:** two coplanar casters also fight in the shadow.

## 3. Transparency sorting

- **Symptom:** a transparent object pops in front of or behind another as the camera moves.
- **Cause:** Godot sorts transparent objects by node origin, not per pixel; no order-independent transparency.
- **Fixes:**
  - `material.render_priority` to force order between materials;
  - `VisualInstance3D.sorting_offset` to nudge an object;
  - put the node origin at the object's visual centre;
  - split mostly-opaque meshes so only the small transparent part is transparent;
  - alpha scissor (hard cut-outs) or alpha hash instead of alpha blend;
  - depth pre-pass for semi-transparent materials;
  - for distance fades, use pixel or object dither rather than alpha;
  - avoid big overlapping transparent planes (light pools, glows) on the same surface.

## 4. Texture aliasing and moiré (shimmer)

- **Symptom:** fine patterns sparkle, crawl or form moving bands as the camera moves (window grids, grates, stripes, hazard paint, distant tiles).
- **Causes:** a texture drawn smaller than its texels without mipmaps; nearest filtering when minified; procedural high-frequency patterns in shaders; a low-resolution render with sub-pixel camera motion.
- **Godot traps:** `ImageTexture.create_from_image()` on an Image without mipmaps has none; call `img.generate_mipmaps()` first. `TEXTURE_FILTER_NEAREST` has no mipmaps; use `TEXTURE_FILTER_NEAREST_WITH_MIPMAPS` (crisp up close, stable far away) or linear with mipmaps.
- **Fixes:** mipmaps; anisotropic filtering for grazing floors; fade high-frequency procedural detail by `fwidth()` or distance; TAA or FSR2 as a last step; lower pattern frequency on distant assets.

## 5. Shadow problems

- **Acne** (dark speckles and stripes on lit surfaces): bias too low. Raise `shadow_normal_bias` first, then `shadow_bias`.
- **Peter-panning** (shadows detached): bias too high. Lower bias; thicken thin casters.
- **Swimming** (shadow edges shimmer when the camera moves): directional shadow texels re-sample as the camera moves. Fixes: reduce `directional_shadow_max_distance` to what the camera sees; raise `directional_shadow/size`; set a softer filter (`soft_shadow_filter_quality` Soft Low or higher) and some blur; tweak split 1 for the play area; TAA. A fixed isometric camera can use one split with a tight max distance.
- **Hard filter:** `soft_shadow_filter_quality = 0` (hard) shows every texel step and crawls the most.
- **Cascades popping:** enable blend splits.

## 6. LOD and culling pops

- **Symptom:** objects vanish or swap detail suddenly at a distance or at screen edges.
- **Fixes:** visibility range margins (hysteresis) to stop back-and-forth popping; fade mode Self or Dependencies (alpha, costs performance) or dithered material crossfades; widen culling AABBs for vertex-shader-displaced meshes (`extra_cull_margin` or `custom_aabb`), otherwise they get culled while still on screen.

## 7. Temporal artefacts

- **TAA ghosting:** trails behind moving objects and particles; worse at low frame rates. Fixes: higher frame rate, motion vectors on custom shaders, don't use TAA for pixel-art looks; use MSAA or SMAA instead for cartoon styles (Godot's own recommendation for cartoon and competitive looks is MSAA).
- **Volumetric fog reprojection:** moving lights and FogVolumes leave trails. Lower `temporal_reprojection_amount`, set `light_volumetric_fog_energy = 0` on short-lived lights. **Thin fog volumes flicker** as the camera moves: thicken them and lower density, raise volume depth, or reduce length.

## 8. Low-resolution and pixel-art crawl

- **Symptom:** the whole scene "shifts weirdly" when the camera moves, edges swim, pixels creep.
- **Cause:** rendering at a low resolution while the camera moves by sub-pixel amounts; every frame the geometry lands on a different pixel grid.
- **Fixes:** an orthographic camera snapped to the texel grid (in the camera's own plane), rendering a slightly larger buffer and offsetting the upscaled image by the snap remainder for smooth motion. Perspective cameras can't be fully stabilised this way. Moving objects may need their own snapping. Keep textures at the same texel density as the render resolution.

## 9. Deliberate effects that read as bugs

- **Strobing emissives** (windows, signs, screens flickering every frame or at 7-10 Hz) read as rendering errors, especially across many objects at once. Keep flicker slow (under 3 Hz), rare, desynced per object, motivated by a visibly broken source, and never across a whole screen or skyline.
- **Glitch shaders** on characters or UI: keep them short and tied to an event.
- **Hit flashes** that blank the player for several frames read as the player disappearing.
- **Accessibility:** avoid full-screen flashes over 3 per second (photosensitivity guidance).

## 10. Precision and time

- **`TIME` rollover:** Godot wraps shader `TIME` at `rendering/limits/time/time_rollover_secs` (3600 s by default). Loops like `sin(TIME * k)` jump at the wrap unless their period divides the rollover. Drive long-period animation from script, or choose periods that divide 3600.
- **Large coordinates:** float precision drops far from the origin (vertex jitter, shadow flicker). Keep scenes near the origin; Godot supports a double-precision build if needed.
- **Banding:** dark gradients and fog band at 8 bits; enable `use_debanding`, add dither noise.

## 11. Broken models and "PNG" assets

| Symptom | Cause | Fix |
|---|---|---|
| The top of a head disappears when a hat is removed | The mesh has no geometry under the accessory; the accessory and scalp share vertices; a part mask hides everything above a line | Model or sculpt the crown and hair under the accessory; separate parts in the mesh; check part masks from a close camera |
| A held prop floats beside the hand | Prop tweened in world space; the arm isn't animated | Parent to the hand bone; animate the arm; hand grip pose |
| An outline or bright band is offset from the body | Hull push or width tuned for one camera distance | Scale by view depth; disable or retune in close shots |
| Cloth or hair deforms wrongly when lying down | Vertex shader assumes world-up | Compute in bone or model space |
| A building looks like a flat image | A textured box or plane with no relief; all emission, no shading; window grid wallpaper | Insets, ledges, roofs, interior mapping, lit not emissive, varied rooflines |
| A crowd looks like a backdrop | Static flat silhouettes | Instanced 3D bodies with offsets; motion; light sweeps |
| A VFX looks like a sticker on the floor | Flat additive plane with no light or residue | Add a light pulse, decal residue, debris, a rim where it meets geometry |

## 12. Questions to ask
- Does it happen with the camera still? Only moving? Only far away?
- Which post effect, when disabled, makes it stop?
- Are two surfaces within a few centimetres of each other?
- Does this texture have mipmaps?
- Is someone animating emission or visibility on purpose?
- Was this asset or shader ever looked at from this camera before?

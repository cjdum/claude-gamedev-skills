# 07. Godot 4 techniques for detail on a budget

**Summary.** With no asset packs, detail has to come from systems: projected decals, instanced scatter, shader-side wear and noise, trim textures on procedural geometry, fake interiors, light cookies, fog volumes, particles and animated shaders. Each technique below has what it's for, how to do it in Godot 4 (typed GDScript), and its pitfalls. Check every result at the game camera and, for cinematic assets, at a close camera.

---

## 1. Decals (grime, leaks, scorch, stencils, cracks, posters)

- Node: `Decal`. Size is set by `size` (Y is the projection depth; keep it short for culling). Textures: albedo (required; its alpha masks the others), normal, ORM, emission.
- `normal_fade` (0.3-0.6) stops a floor decal smearing up walls; `upper_fade` / `lower_fade` soften the projection ends.
- `distance_fade_enabled`, `distance_fade_begin`, `distance_fade_length` for performance.
- `cull_mask`: keep decals off characters (put actors on another visual layer).
- `sorting_offset` for overlap order (not strict).
- Limits: Forward+ counts decals among 512 clustered elements in view (with lights and probes); Mobile allows 8 decals per mesh. Cost is mostly screen coverage: many small decals are cheaper than a few huge ones. Global filter: Project Settings > Rendering > Textures > Decals > Filter (Nearest variants for pixel looks).
- **Use decals instead of planes laid on floors.** A plane 2 cm above the floor z-fights at a distance; a decal can't.

```gdscript
static func grime(parent: Node3D, at: Vector3, size_m: float, tex: Texture2D, tint: Color) -> Decal:
	var d := Decal.new()
	d.size = Vector3(size_m, 0.6, size_m)
	d.texture_albedo = tex
	d.modulate = tint
	d.normal_fade = 0.45
	d.upper_fade = 0.2
	d.lower_fade = 0.2
	d.cull_mask = 1          # environment layer only
	d.rotation.y = randf() * TAU
	parent.add_child(d)
	d.global_position = at
	return d
```

**Procedural decal textures:** generate masks with `FastNoiseLite` plus a radial falloff (stains), a line plus noise (leaks running down walls), stamped glyphs (stencils), or branching random walks (cracks). Always `generate_mipmaps()` on the Image.

## 2. MultiMesh scatter (bolts, cans, cables, debris, crowds, windows)

- `MultiMeshInstance3D` + `MultiMesh` with `transform_format = TRANSFORM_3D`, `use_colors = true`, `use_custom_data = true`.
- One draw call for thousands of instances, but one bounding box for all: **chunk by area** (per room quadrant or per wall) so culling works.
- Per-instance colour (`set_instance_color`) for tint; custom data (`set_instance_custom_data`) for wear, phase or a variant index the shader reads as `INSTANCE_CUSTOM`.
- Scatter rules: density by mask (edges heavy, centre light), no overlap with gameplay lanes, alignment to surface normals, random yaw, scale ±20%, clusters around anchor points rather than uniform noise.

```gdscript
static func scatter(parent: Node3D, mesh: Mesh, points: Array[Transform3D], tints: Array[Color]) -> MultiMeshInstance3D:
	var mm := MultiMesh.new()
	mm.transform_format = MultiMesh.TRANSFORM_3D
	mm.use_colors = true
	mm.use_custom_data = true
	mm.mesh = mesh
	mm.instance_count = points.size()
	for i in points.size():
		mm.set_instance_transform(i, points[i])
		mm.set_instance_color(i, tints[i % tints.size()])
		mm.set_instance_custom_data(i, Color(randf(), randf(), 0.0, 0.0))   # r = wear, g = phase
	var mmi := MultiMeshInstance3D.new()
	mmi.multimesh = mm
	parent.add_child(mmi)
	return mmi
```

**Edge-weighted points:** sample candidate points, keep each with probability rising toward walls and corners (distance to the nearest wall under 1.5 m → high), reject those inside the combat lanes, then grow clusters by adding 2-5 smaller neighbours around each kept point.

## 3. Shader-side wear, grime and variation (no textures needed)

Add to the shared toon shader so everything gets it:
- **World-space triplanar noise** to break up flat colour and tiling.
- **Height grime:** darken and desaturate near the floor (`smoothstep` on world Y).
- **Edge wear:** brighten or chip edges using a curvature mask baked into vertex colour (Blender: Dirty Vertex Colors, or a geometry-nodes curvature attribute), or approximate with `fwidth(NORMAL)` on hard-edged meshes.
- **Cavity dirt:** the inverse of the edge mask.
- **Per-object variation:** hue and value jitter from `NODE_POSITION_WORLD` or instance data.

```glsl
// fragment, inside the shared environment shader
vec3 wp = (INV_VIEW_MATRIX * vec4(VERTEX, 1.0)).xyz;
float n = texture(noise_tex, wp.xz * 0.15).r * 0.5 + texture(noise_tex, wp.xy * 0.4).r * 0.5;
float base_grime = 1.0 - smoothstep(0.0, 0.8, wp.y - floor_y);
float wear = COLOR.r;                              // baked edge mask in vertex colour
vec3 col = albedo.rgb * mix(0.85, 1.1, n);
col = mix(col, col * vec3(0.55, 0.5, 0.48), base_grime * 0.6);
col = mix(col, edge_color, step(0.65, wear + n * 0.3) * wear_amount);
ALBEDO = col;
```

Pitfalls: high-frequency noise at the game camera shimmers; keep noise scales large or fade them with distance. Keep wear subtle in the arena centre.

## 4. Trim sheets on procedural geometry

- One texture of horizontal strips: panel seams, vents, pipes, rivet rows, hazard stripes, cable bundles, signage, window frames, grilles.
- Procedural meshes (SurfaceTool) map each face's V range to one strip and tile U along its length.
- One material, one texture, endless variety; combine with decals for uniqueness.
- Make the trim sheet procedurally (Image drawing in GDScript or Python with Pillow) or paint it once in LibreSprite or Blender.

## 5. Facades that aren't flat (fixes "buildings look like PNGs")

- **Massing:** vary the roofline (setbacks, crowns, tanks, antennas, signs on brackets, AC boxes), not just height.
- **Relief:** inset windows (0.1-0.3 m) and sills, ledges every few floors, columns at corners, balconies, awnings, fire escapes. Use MultiMesh for repeated window frames and AC units.
- **Interior mapping** for windows: a shader that ray-casts into a fake box room per window cell using view direction and samples a small atlas of room interiors (lit, dark, curtains, a silhouette). Windows show depth and parallax from any angle at almost no cost.
- **Light, not just emission:** lit facades (a key and a rim) with emissive windows and signs on top. All-emissive buildings have no volume.
- **Near and far:** near buildings get real relief; far buildings can be simpler, but keep varied silhouettes and some lit signs so the skyline isn't a bar chart.

```glsl
// sketch: interior mapping for a window grid on a facade (object space, unit cells)
vec3 cell = fract(uv_pos);                     // position within the window cell, z = 0 at the glass
vec3 dir = normalize(object_view_dir);          // pointing into the building
vec3 t = (step(vec3(0.0), dir) - cell) / dir;   // distance to each back plane
float d = min(min(t.x, t.y), t.z);
vec3 hit = cell + dir * d;                      // where the ray meets a wall, floor, ceiling or back
// pick the face from which component was min and sample the room atlas with hit's other two coords
```

## 6. Light cookies (projectors)

- `SpotLight3D.light_projector` (and OmniLight with a panorama texture). The texture multiplies the light colour, so raise energy.
- Uses: window frames on floors, fan-blade shadows (rotate the light for motion), grates, foliage, neon-sign colour splashes, a rotating siren.
- Global filter: Rendering > Textures > Light Projectors > Filter.
- Cookies replace "light pool" planes: real light lights actors and props too, and never z-fights.

## 7. Fog and atmosphere

- **Global volumetric fog** (Environment): low density, area-tinted albedo and emission; lights contribute through `light_volumetric_fog_energy`.
- **FogVolume** nodes (Forward+): ground mist (box with height falloff), light shafts (cone with a light), steam columns (cylinder with a fog shader and scrolling noise).
- Flicker risk: thin volumes flicker with camera motion; make them thicker and less dense. Temporal reprojection ghosts on moving lights.
- Cheap alternative: camera-facing quads with soft noise textures (sorting issues; keep them few and far from other transparents).
- **Depth fog by colour:** distance fog tinted to the area's shadow colour separates layers in cinematics.

## 8. Particles and ambient motion

- `GPUParticles3D` for motes in light shafts, steam vents, drips, sparks from broken wiring, embers, rain, ash, insects. Use `collision` with `GPUParticlesCollisionBox3D` or `GPUParticlesCollisionHeightField3D` so debris lands. Trails for streaks.
- Cap counts per room; prefer a few emitters at edges.
- Animated props in shaders: `sin(TIME * rate + phase)` vertex sway for cables, flags and hanging signs (phase from instance data so they desync); UV scroll for belts and screens; emission blink with a slow, desynced, mostly-on pattern.
- Remember `TIME` rollover (see chapter 06).

## 9. Lighting for depth and focus

- One key direction per area, a rim in the area's accent, practical lights in frame (lamps, signs, screens).
- Light the edges and the landmark more than the floor centre; let the floor centre stay calm.
- Light the actors: a rim or a soft fill that follows the player keeps them readable on dark floors.
- Small `OmniLight3D` pulses on hits and explosions (short life, no shadows) ground VFX.
- Use `ReflectionProbe` sparingly for wet floors; screen-space reflections cost more.
- Clustered-light limits (512 elements in view with decals) matter in dense neon scenes.

## 10. Edge and ink passes

- Post-process edges (depth and normal discontinuities) give constant line width at any camera; inverted hulls give per-object control but change width with distance and can offset from the body in perspective close-ups if pushed. Pick one per camera and test both cameras.
- Ink colour tinted by area reads richer than pure black on neon scenes.

## 11. Procedural geometry hygiene

- Bevel every box edge (even 2-3 cm), or let the ink pass outline it. Untreated sharp boxes read as placeholders.
- Avoid coplanar faces between adjacent pieces; overlap or gap them.
- Keep node origins at visual centres (helps transparency sorting).
- Generate mipmaps on every generated texture; pick filter modes deliberately.
- Set `extra_cull_margin` for meshes the vertex shader moves.

## 12. Performance guardrails

- Draw calls: MultiMesh, merged static meshes and shared materials.
- Overdraw: big translucent planes and particles are the expensive part.
- Lights: no shadows on small practicals; one shadowed key.
- Decals: small and many beats huge and few.
- Measure per room with the frame-time tool, and keep a budget per pass (dressing must not cost more than a few milliseconds).

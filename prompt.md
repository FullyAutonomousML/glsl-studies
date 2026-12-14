# Procedural shader direction and GPU optimization

Use this guide with [AGENTS.md](AGENTS.md) for the repository contracts and [the study tools](tools/README.md) for assembly and tests. The film examples below describe production choices. The timings in the optimization sections are historical measurements on particular shaders and hardware.

## Start with a testable brief

Copy this into a task and fill in the brackets.

> Work on [study ID, file or shot] for [standalone WebGL2, hosted module, showcase or custom player]. Preserve [controls, public API, reference frame, sampling and timing]. The viewer should see [event] because [physical cause]. At [time and camera angle], the current result breaks the illusion through [specific defect].
>
> Capture the reference, isolate the cause with a diagnostic view, change one thing and render the same view again. Check the adjacent frames and the worst angle. For an optimization, time equivalent work on [device and backend] at [drawing-buffer size]. Return the comparison, the remaining defect and the cost or saving. Label anything unmeasured.

Choose the goal before editing. A realism pass can deliberately change the image. Identify what must stay recognizable and compare at matching times. A speed-only pass keeps the projection, materials, exposure, shadow quality, sample counts, fibre passes and supported inputs fixed. Measure mixed changes separately.

## Direct the shot before adding detail

1. **Stage the event.** Choose a real scale, gravity direction, light source and a point of interest. Draw a flat silhouette over depth. At preview size the subject, support and direction of travel should already read. Make frame zero usable. Reserve a dark opening for an explicit creative choice.
2. **Choose a lens and camera path.** Move the camera for a change of perspective. Change focal length for framing. Track a point on the subject, check the projected extremes of limbs, tails, spray and shadows across the shutter, and leave room in the direction of motion. Look for accidental tangencies at the edges. Focus a macro shot on the surface that carries the action.
3. **Make contact measurable.** Decide which points are planted and over which interval. Evaluate them against the deformed support at the same time sample. Measure relative drift, clearance and penetration in scene units and in projected pixels. Inspect the last loaded frame, release, rebound and settling. A moving shadow cannot hide a sliding foot.
4. **Choose where detail lives.** Keep pigment, scars, veins and scales in rest coordinates or stable surface charts. Put footprints and debris in the receiving surface's coordinates. Use world space for lighting and atmospheric flow. Recompute the deformed tangent frame before lighting. Reuse the deformation in depth, shadow and reflection passes.
5. **Filter by footprint.** Use geometry for silhouette and overlap, normals for resolved relief, and roughness or average coverage for unresolved variation. Fade narrow bands continuously using [projected error](showcases/camera/fn-175-projectedErrorPx.glsl) or derivatives of continuous coordinates before `fract`, cell selection or divergent branches. Do not make tiny features disappear in unison. Inspect a slow pan for crawling detail.

### Six production examples

These are techniques to adapt. Keep numbered standalone studies self-contained. Extra cameras, mesh passes, feedback and compute kernels require a suitable host.

| Film | Implementation lesson | Test that exposes a shortcut |
| --- | --- | --- |
| After Rain | Evaluate feet and near shadows on the same curved fern. Give each wing its own camber and trailing response. Refract the nearby scene through the entry and exit surfaces of a drop. | Scrub the last downstroke and first free frame. Check clearance, the fern's recoil and the inverted background as the drop neck narrows. |
| Crosswind | Integrate a unit tangent along the body. Hold the supporting span against the sand while the rest advances. Use the same deformation for pressure, displaced rims and old tracks. | Freeze the camera. Follow a planted scale against a sand grain and verify that an abandoned track stays put. |
| New Earth | Carry cooling crust in material coordinates. Share the impact position and time across spray, waves, steam and reflected light. Reuse a density and lighting field for the main view and a smaller reflection pass. | Step through the first impact. Steam must follow contact. Check the foreground wave against both the hot stream and its reflection. |
| Winter Mail | Derive wheel rotation from signed travel divided by rolling radius. Solve rod endpoints from crank positions and fixed length. Place real interior depth behind the reflecting glass. | Plot axle travel and rod length across a revolution. At grazing angles, verify that interior lamps and reflected trees move differently. |
| Umbra | Seat fragments on the rendered triangles. Give each ejected particle an age, initial velocity and acceleration. Integrate its projected path over the shutter. Filter narrow ring gaps by angular footprint. | Follow a bright speck for several frames. Check the terrain shadow and the light through the gap against the same sun direction. |
| First Song | Share wave height and slope across the surface, reflected light and caustics. Bend the body while retaining skin coordinates. Model the wet cornea, recessed iris and moving eyelid separately. | In a camera sweep, the highlight should travel while the pigment stays attached. The water should still read with fine noise disabled. |

An eye needs the right anatomy. A moth's facets and a vertebrate's wet optical surface respond differently. A pupil painted on a glossy sphere loses parallax. For water, start with [directional waves and derivatives](showcases/water/fn-205-waterWaveD.glsl), [Fresnel reflection](showcases/water/fn-206-fresnelDielectric.glsl) and attenuation over the refracted path. Add short waves only where the view resolves them. Check the horizon and a backlit crest. Add a submerged view if the shot crosses the surface. Avoid a uniform screen-space grain pattern on the surface.

### Time, exposure and continuity

- Use seconds and deterministic sample times. For a three-second loop, drive periodic terms with integer harmonics of `TAU * fract(uTime / 3.0)`. Wrap particle ages, positions, lighting and camera motion consistently. A wrapped clock alone leaves a seam in a translating field. Inspect both value and velocity across the boundary.
- In a film, derive each sample from frame index, frame rate and shutter interval. Clamp sampling to the current shot at a cut. Apply the same time to pose, lens, shadows and secondary effects. Where a thin feature moves several pixels, increase temporal samples within the same shutter interval or integrate its swept coverage analytically. Compare consecutive frames for separated dots or double edges.
- Accumulate radiance and lens samples in scene-linear light. Resolve once, then apply the chosen exposure, tone curve and output transfer once. Check the host's framebuffer conversion to avoid double encoding. Compare before and after bloom. Keep the subject legible in neutral light.
- For offline delivery, render by frame index. Key cached shots on all source dependencies, settings, seeds and frame ranges. A matching frame count cannot detect an old shader. Decode the exported file, verify timestamps, shot joins, color tags and audio sync, then inspect the most difficult frames at delivery size.

## Optimize the expensive work

First isolate the limiting pass. Compare the same scene with one costly path disabled for diagnosis, then restore it. A test at half width and height shades a quarter as many pixels. A small timing change points toward fixed cost, geometry, submission or synchronization. Follow up with pass timings before changing code.

### Distance fields and candidate searches

- **Bound before solving.** Intersect a ray with the active interval, visit the center cell first and order nearby candidates to tighten the current best distance. A lower bound must include maximum displacement, radius, motion and blend support. For a compact polynomial `smin(a,b,k)` with `k > 0`, skip `b` when its lower bound is at least `a + k`. Other blends need their own proof.
- **Keep every winner the result needs.** A bevel may depend on second and third neighbors. Keep their bounds separate from a primary wall cutoff. Preserve owner IDs through every `continue`. In [fracture](sculpt/lib/15_fracture.glsl), pruning runners-up with the wall bound once produced a maximum channel error of 219. Its bounded candidate search replaced large local arrays with a few winners and recomputed cheap sites. Inspect compiler statistics where available and measure runtime on your target.
- **Exploit conservative structure.** In [common Voronoi code](sculpt/lib/00_common.glsl), visit the inner 3 × 3 neighborhood first (3³ in 3D). Reject an outer cell of the 5 × 5 or 5³ search only if its jitter-expanded box cannot beat `rmr + 2.0 * me`, where `rmr` is nearest-site distance and `me` is the current border distance. In [coiling](materials/lib/17_coiling.glsl), the convex hull of the Bézier controls bounds the tail. Expand by strand radius. Skip the solver only when both the blend and nearest-feature tests permit it. Initialize all connected geometry outputs, including end position, parameter and tangent, even on a skip.
- **Separate distance and shading.** March, shadow and normal taps usually need distance alone. Delay IDs, tangent frames, UV derivatives and fine masks until a hit wins. See [coral](materials/lib/13_coral.glsl) and [feather](materials/lib/01_feather.glsl). Retain any field that changes displacement or coverage. Recheck zero amplitudes and solver residuals before an early exit.
- **Hoist invariants at their true lifetime.** Compute anchors that do not depend on the sample point once per ray or fragment. Include every relevant parameter in a cache key. A mutable GLSL global is private to an invocation. Cross-pixel or cross-frame reuse needs explicit host storage. Avoid lossy hash keys for geometry.
- **Protect signs and domains.** For a positive threshold, compare squared lengths to avoid a square root. If the threshold can be negative, handle that case explicitly. In exact Voronoi border math, `0.5 * (dot(r,r) - dot(mr,mr)) * inversesqrt(dot(dr,dr))` is valid for `dr = r - mr` with distinct sites. Guard coincident sites. Reuse a computed floor for the fractional part only if measurement supports the rewrite.

### Earlier optimization results

The original M4 / ANGLE Metal measurements below predate the film work. Treat each result as evidence for that specific test. Keep a rejected variant out of production even if its source looks simpler.

| Study | Change | Recorded result |
| --- | --- | --- |
| `sculpt/15` | Replace 81-element candidate arrays with bounded winners and recompute cheap sites. | 2093 → 1043 ms |
| `sculpt/04` | Prune outer Voronoi cells with the border bound. | 1.23× faster |
| `materials/17` | Use a control-point box before six samples and four Newton steps. | 1.06×–1.37× faster |
| `materials/01` | Let `featherVane_splitEx` skip gap derivatives in queries that do not use them. | 1.17× faster fibre pass |
| [Weave](sculpt/lib/10_weave.glsl) | Rewrite Gaussian and TT terms in `00_fibre.glsl`. | Reverted after a roughly 200 ms slowdown and 38–50 dB PSNR |

### Marching, volumes and numerical stability

- An SDF step needs a conservative distance in ray units. Account for nonuniform transforms and deformation. If a valid Lipschitz bound `L` is available, use `d / L` outside. A guessed multiplier cannot guarantee safety. Test overshoot at silhouettes, grazing angles and thin gaps. Keep any minimum step below half the hit tolerance as a starting guard. Refine with bisection only inside a valid sign bracket. Treat an inside start and a tangent hit separately.
- Use unit-sign tetrahedral normal weights with the epsilon applied only to sample offsets. Handle a near-zero gradient before normalization. Guard zero-length rays, near-parallel intersections, total internal reflection and denominators. In GLSL ES, `pow(x, y)` is undefined for negative `x`, even for `y = 2.0`. Use `x*x` for a square. Avoid reversed `smoothstep` edges. See [GLSL ES 3.00](https://registry.khronos.org/OpenGL/specs/es/3.0/GLSL_ES_Specification_3.00.pdf).
- On displaced fields, test soft shadows for zebra bands. A previous-height reconstruction can fail there. Compare against a simple `min(visibility, k*h/t)` march with positive `t` and a scene-scaled normal offset. Carry the winning material ID or use a scale-aware tolerance for ground ties.
- Clip volume integration to `[max(tNear,0), min(tFar,tSolid)]` along the same normalized ray. Skip empty intervals. For locally constant extinction use `Tstep = exp(-sigmaT * ds)`. Weight the local source function by `T * (1 - Tstep)`, then update `T *= Tstep`. Integrate independent emission with its correct zero-extinction limit. Check bright sources behind smoke before accepting a cutoff such as `T < 0.02`.
- Start with midpoint samples. A 48–64 step budget is a trial for bounded VFX. Tighten intervals locally around thin shells and avoid visible checkerboard jitter. Bound particle searches by the full radius plus shutter travel. A fixed neighbor ring can miss a moving particle just beyond a cell wall.

## WebGL2 and GPU execution

Keep [the gallery renderer](tools/renderer.js) as the portable baseline. These host techniques apply when a player or multi-pass renderer is part of the task.

| Bottleneck or risk | Change to try | Verification |
| --- | --- | --- |
| Startup hitch | Compile only selected programs. For a batch, submit compile and link work together. If available, poll [parallel compile completion](https://developer.mozilla.org/en-US/docs/Web/API/KHR_parallel_shader_compile) on later frames and collect logs on failure. | On completion check `LINK_STATUS`. Record cold startup separately. Keep the last good picture during loading. |
| Too many draw calls | Reuse vertex arrays, uniform locations, grids and persistent buffers. Instance repeated geometry. Cull static cells against the camera and separately against the light frustum. | A caster outside the camera can still shadow the subject. Compare a frame with culling disabled. |
| Fill rate or bandwidth | Keep silhouettes, depth and critical refraction at output resolution. Try lower resolution for smooth scattering, reflections or bloom, with depth-aware reconstruction. Probe each target format and framebuffer on creation or resize. | Compare high-contrast edges in motion. A single 3840 × 2160 RGBA16F target costs about 63.3 MiB before depth, mipmaps or extra copies. |
| GPU queue grows | Use a bounded number of frames in flight. [The gallery](tools/gallery.js) polls a fence before another animation draw. Pause hidden work and use elapsed time or the audio clock. Lower live resolution in measured steps with hysteresis. | Track frame-time percentiles and missed frames. Keep the offline export fixed. |
| Stalls during playback | Keep intermediate data on the GPU. Avoid per-frame `finish`, blocking readback and repeated state queries. For capture, rotate pixel-pack buffers, fence transfers and retrieve completed data later. | Measure readback and encode separately. See [WebGL best practices](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices). |

### Choose which work to share

Classify each pass by what invalidates its result. In a host, keep immutable geometry and mipmapped atlases across frames. Reuse slowly changing fields within an exposure only after comparing against a reference that updates them at every shutter sample. Recompute silhouette and contact when the pose changes. Three production decisions illustrate the trade.

- **After Rain** renders the distant grove once per frame. The nearby moth, fern and depth still resolve at full output size per sample.
- **New Earth** keeps the visible steam integration at UHD. Its reflection uses 1600 × 900 color and depth with 800 × 450 steam. The shared density field avoids redoing the lighting calculation at every ray step.
- **First Song** uses a quarter-width, quarter-height water-column pass in the native master. That is one sixteenth as many rays before reconstruction. The [WebGL2 renderer](https://github.com/gokayfem/first-song/blob/9cfac63a5af35364a38879f169bdafe03973b1ce/render.js) samples time once per frame. The [player](https://github.com/gokayfem/first-song/blob/9cfac63a5af35364a38879f169bdafe03973b1ce/player.js#L54-L79) scales resolution against the playback clock. Compare the two at the same time and camera before trading away another pass.

### Passes, state and optional acceleration

- Draw opaque depth and color before dependent transmission, volume and post passes. Set viewport, depth, blending and bindings per pass. Use separate read/write targets for feedback. Sample linear depth or reconstruct it using the matching projection. Clear or rebuild history after cuts, seeks, resizes or context loss.
- For temporal reuse, reproject using previous transforms including deformation and jitter. Reject out-of-bounds UVs, [depth changes](showcases/temporal/fn-289-temporalDepthValid.glsl), mismatched surface IDs and disocclusions. Reflections may need a [virtual hit](showcases/temporal/fn-286-temporalVirtualReflectionHit.glsl). Limit accepted history to a local color range. Test a moving foreground edge against a bright background for trails.
- In WebGL2 check [float color support](https://developer.mozilla.org/en-US/docs/Web/API/EXT_color_buffer_float) and framebuffer completeness. Filtering and blending have separate requirements. Preserve RGBA32F where numerical fixtures or data passes require it. An RGBA8 fallback can show a picture but masks non-finite or out-of-range values. Report unavailable tests honestly.
- When a separate host is requested, consider WebGPU compute or native Metal for shared 3D fields, mesh generation, culling and tiled work. Require a measurable benefit after transfers. For [WebGPU](https://www.w3.org/TR/webgpu/), check the secure context, adapter, device limits and required features, handle device loss and retain the WebGL2 path. Compare shader math across coordinate conventions, depth ranges, transfer curves and precision. A custom WebGL2 host can implement a grid update with fragment draws into alternating textures. Budget that bandwidth before porting a compute kernel. No compute runtime is required by a numbered fragment.

## Prove the result

1. Freeze the baseline revision, seed, uniforms, camera, resolution, sample pattern and pass order. Warm both programs. Run one GPU benchmark at a time. Alternate A/B and B/A for at least three pairs, more for short or noisy draws. Report median, spread, device, backend and exactly what the timer includes. Keep a performance patch only if the benefit repeats above the noise floor.
2. With [WebGL2 timer queries](https://registry.khronos.org/webgl/extensions/EXT_disjoint_timer_query_webgl2/), wrap GPU work in `TIME_ELAPSED_EXT`. Poll `QUERY_RESULT_AVAILABLE` later, discard affected samples on `GPU_DISJOINT_EXT` and convert nanoseconds to milliseconds. Otherwise label a synchronized draw plus one-pixel readback as wall time. CPU time around a queued draw cannot establish GPU execution time. Compare like with like.
3. At 1200 × 900, compare hero, grazing, macro, zero/off and stress views. Include shadow, fibre and receiver costs. If instrumented, compare `nonFiniteDist`, `exhaustedNear`, `exhaustedHole`, `overshoot` and `nonFiniteShade`. Those counters require a diagnostic harness. Check finite floating-point results before quantization.
4. For speed-only changes, aim for exact output. Historical review targets for rounding differences were at most 0.004% of pixels with any RGB error above 3 codes and PSNR ≥ 65 dB on 8-bit images. Inspect every difference above 10 codes and any coherent edge or flicker. Identical images have infinite PSNR. Reject regressions even when the average looks good.
5. For a realism pass, compare matched stills, short consecutive strips and normal-speed playback. Hold the camera still to distinguish shading flicker from motion. Inspect contact, shadow travel and highlights after compression. Recheck the original failure at full size. Report the visual change and cost independently.

For historical context, [the measured examples](tools/README.md#measurements) include improved shading and framing. They are useful starting points for investigation. They cannot establish a speedup for another shader, a different GPU or an unmeasured port.

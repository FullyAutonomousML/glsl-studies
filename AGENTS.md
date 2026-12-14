# Working in glsl-studies

Read [prompt.md](prompt.md) before writing or optimizing a shader. It covers camera and material choices, safe distance bounds, GPU scheduling and how to measure a change. Start with the relevant collection README, the shader header and one adjacent study. Keep the existing study ID, public controls, defaults and attribution.

## Identify the deliverable

| Target | Source and runtime | How to check it |
| --- | --- | --- |
| Numbered standalone study | `<collection>/lib/NN_name.glsl` begins with `#version 300 es`. It is the complete 4∶3 WebGL2 fragment. | Export with `tools/studies.py source`. Check the playable file and the gallery. |
| Hosted study | In `sculpt`, `materials`, `volumes` and `interfaces`, a module in `lib/` can have a complete counterpart with the same basename in `animated/`. | Check both the module assembly and the playable edition. A library edit can leave the animated copy stale. |
| [Shader Skills showcase](README.md#shader-skills-showcases) | `showcases/<group>/*.glsl` uses its own 16∶9 host and `i*` uniforms. Read the file for channels and pass order. | Compile and draw it separately. The numbered catalog checker does not traverse `showcases/`. |
| Custom player or offline film | Only when the task calls for a host. Keep host-specific code, generated buffers and encoding outside the standalone study. | Exercise the real player or decode the export. Identify which backend actually ran. |

Use [the assembler](tools/studies.py) for dependencies such as `00_common.glsl`, `00_fibre.glsl`, facet noise and the interface receiver. Preserve public `*Spec` and result structs, constructors, signatures and parameter ranges. A successful compile with a stub entry point still needs a host that calls the functions.

## Authoring rules

For a new numbered standalone study, generate all imagery procedurally. Keep it runnable as a single fragment without downloads, external textures, meshes, cubemaps, history or a required second pass. Use the following declarations for a new study. Include `uOpen` for an alternate state or cutaway.

```glsl
#version 300 es
precision highp float;
precision highp int;
uniform vec2 uResolution;
uniform float uTime;
uniform int uLightMode;
uniform int uCamMode;
uniform float uOpen; // Optional, 0 for normal and 1 for alternate
out vec4 fragColor;
```

- Use drawing-buffer pixels for `uResolution` and seconds for `uTime`. Compose a complete first frame at zero with only resolution set. Keep the 1.2 s hero framing clear at thumbnail size.
- Light modes are 0 hero, 1 neutral, 2 grazing and 3 backlit. In neutral mode, suppress glare and emission, retain depth cues and write the same scalar to all three color channels. Camera 0 is hero. Camera 1 moves in roughly 2.5× on a meaningful feature while staying clear of opaque fog and geometry.
- Read active uniforms and their types on existing programs. Use [the published defaults](tools/studies.py) for fur and fibres. Set `uLoop` to one where present for the three-second gallery loop. Keep continuous playback available where the shader provides it. Reset optional controls between test cases.
- In `vfx_*`, keep the effect and its environment as the subject. Exclude human and character silhouettes. Check that shape, self-shadow and breakup remain legible with glow disabled. Use subtle bounce and the collection’s filmic tone curve to preserve dark detail.
- For showcases set `iResolution = vec3(width, height, 1)` per pass, `iTime` in seconds and `iFrame` from zero. For [jump flood](showcases/sdf2d/fn-121-jfaStep2D.glsl), run [Buffer A](showcases/sdf2d/fn-121-jfaStep2D-buffer-a.glsl) at 256 × 256 with nearest RGBA32F. Read the previous target on `iChannel0`, write the other, then bind the fresh result to the image pass. Frame 0 seeds the field, frames 1–7 propagate it and the image shader takes the unit step. Replay from zero after a reset.

## Review changes before delivery

1. **Set the baseline.** For a visual revision, name the visible defect and choose a frame and an adjacent sequence that expose it. For an optimization, hold the image, resolution, samples, inputs and timing protocol fixed. Report any intentional quality trade separately.
2. **Check the structure.** Inspect silhouettes and depth without grade or bloom. Check contacts against the actual displaced surface, attach markings to undeformed coordinates and use the same pose for visible and shadow geometry. Verify the hardest moment in motion, including the fastest tip, the instant of contact or a reflection passing an edge.
3. **Run the relevant checks.** From a complete checkout, use the commands below. [Tool setup and coverage](tools/README.md) describe dependencies and backend differences. For documentation-only changes, verify commands, paths and links. For renderer changes, check the gallery controls, resizing, pause/resume and export as well.
4. **Inspect the result.** For every changed numbered study, inspect the 1200 × 900 hero JPEG, a six-view sheet and the motion at playback speed. For a collection, inspect the full contact sheet. Fix clipped silhouettes, seams, sliding detail, flickering highlights, flattened fog or crushed shadows, then rerender the failing views.
5. **Report evidence.** Give the files changed, tests actually run, renderer, resolution, worst remaining limitation and any untested path. Only claim a speedup when paired measurements beat run-to-run variation. Keep existing numerical tolerances across backends.

### Commands and coverage

```sh
scratch=$(mktemp -d)
python3 tools/studies.py gallery
python3 tools/studies.py source volumes/23 > "$scratch/fog.frag"
glslangValidator -S frag "$scratch/fog.frag"
python3 tools/studies.py source sculpt/13 --library > "$scratch/chisel.glsl"
python3 tools/studies.py check
python3 tools/studies.py check --webgl
python3 tools/studies.py check --render-all
```

The last three commands are cumulative. Choose the deepest applicable check. `check` validates the numbered catalog and compiles stages. `--webgl` adds the numerical fixtures and ten selected multi-mode studies. `--render-all` adds a 128 × 96 smoke frame for the remaining numbered studies. Use it for changes shared across collections. `--webgl` and `--render-all` require Playwright and Chrome locally. Keep the geometry tolerance at `2e-6` if a software backend disagrees. Log the renderer and reproduce on the supported Chrome or CI setup.

For a showcase, compile the relevant fragment with a command such as `glslangValidator -S frag showcases/camera/fn-173-thinLensRay.glsl` and exercise the required inputs in a WebGL2 host.

Full-resolution review of an edited shader is separate from the smoke test.

- Capture hero at 1.2 s, macro, grazing, backlit, neutral and the hero again at 2.2 s. Exercise zero, open and parameter extremes where supported. Include fibre, receiver and shadow passes when affected.
- Check compile/link logs, runtime errors and finite RGBA in a float target before display conversion. Match [the strict checks](tools/webgl.py) for neutral output and exposure. Fewer than 2% of pixels should have Rec. 709 weighted RGB below `4/255` and fewer than 1% should have any RGB channel ≥ `0.999`. Check neutrality before lossy encoding.
- Inspect 12 evenly spaced loop frames in `[0, 3)` and consecutive frames across the seam. Check 0 against 3 s separately and confirm real motion at 1.5 s. A film follows its own shot timing.

## Adding and publishing studies

- Preserve IDs and filenames. Add the numbered source, any matching playable edition and `previews/<collection>/NN_name.jpg` at 1200 × 900. Keep scratch scripts, review sheets, reference images, temporary videos and generated gallery files out of the commit.
- Update [README.md](README.md) totals, collection table and gallery. Match the collection title and runnable shader link. Use the 288 × 216 `readme-previews-v1` WebP in the root and the 640 × 480 `animated-previews-v1` WebP in the collection, both named `<collection>-NN.webp`. Keep three columns and at most nine studies per page. Link each additional gallery page from the collection README.
- Record provenance, mathematical methods, look references, adapted helpers and first-commit links in [credit.md](credit.md). Check [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md) for applicable licenses. Disclose external look-development references and tools in both files. Retain attribution on showcase adaptations.
- Review the staged diff and run `git diff --cached --check`. Before pushing to `origin/main`, run `git pull --rebase origin main` and recheck any affected work. Wait for explicit user visual approval before pushing new shader collections.
